# ssh-deploy

Capistrano-style, release-directory deploy over SSH. The workflow builds the site on the GitHub runner, then this action rsyncs the build into a fresh timestamped folder on the server, links persistent shared files into it, atomically flips a `current` symlink, and prunes old releases. Everything runs from the Actions log; there are no server-side git hooks.

```
uses: moderntribe/actions/deploy/ssh-deploy@v1
```

Files in this directory:

| File | Runs | Purpose |
| --- | --- | --- |
| `action.yml` | Runner | Composite action: SSH setup, preview, rsync, orchestration, post-deploy, health check |
| `finalize-release.sh` | Server | Links shared items, runs verify, promotes the release, flips `current`, rotates |
| `rollback.sh` | Server | Repoints `current` at an older release |
| `examples/deploy.yml` | n/a | Template for the consuming project's deploy workflow |
| `examples/rollback.yml` | n/a | Template for the consuming project's rollback workflow |
| `examples/deploy-exclude.txt` | n/a | Template rsync exclude list (`.deploy/deploy-exclude.txt`) |
| `examples/local-config-deployssh.php` | n/a | Template server-side WordPress config seeded to `shared/local-config.php` (`.deploy/config/`) |

The two scripts are copied to `<deploy-path>/` on the server by every deploy, so the server always has the version matching the action tag in use.

## Server layout

```
<deploy-path>/
├── current -> releases/2026-10-02_18-58-31   # relative symlink, flipped atomically
├── releases/
│   ├── 2026-10-02_18-58-31/                  # one folder per deploy (UTC timestamp id)
│   │   └── REVISION                          # commit SHA the release was built from
│   └── 2026-10-01_09-12-44/
├── shared/                                   # persistent files, survive every deploy
│   ├── uploads/
│   └── local-config.php
├── finalize-release.sh                       # shipped by the action
└── rollback.sh                               # shipped by the action
```

Point the web server's document root at `<deploy-path>/current`.

## Setup checklist

### Server (once per environment)

- SSH user can write to `<deploy-path>` (the action creates `releases/` and `shared/` itself).
- GNU coreutils and `rsync` installed (the scripts use `mv -T` and `ln -sr`). Bash required.
- The CI public key is in the SSH user's `authorized_keys`. Use a dedicated, **passphrase-less** key.
- Any `verify-command` / `post-deploy-command` tools (e.g. `wp`) are on the SSH user's non-interactive `PATH`.
- Every `shared-items` source already exists under `shared/`, **except** `uploads` (auto-created) and anything covered by `shared-seeds`. A missing source aborts the deploy.
- First deploy of an existing site: move its live uploads/config into `shared/` beforehand so they are not lost.

### GitHub environments

Create one GitHub **Environment** per target (e.g. `Production`, `Staging`) so secrets are scoped per site. The deploy job reads these from the environment:

| Name | Type | Required | Description |
| --- | --- | --- | --- |
| `SSH_HOST` | secret | yes | Server hostname or IP |
| `SSH_USER` | secret | yes | SSH user |
| `SSH_KEY` | secret | yes | Private key (full PEM, passphrase-less) |
| `DEPLOY_PATH` | secret | yes | Absolute path holding `current/`, `releases/`, `shared/` |
| `SSH_PORT` | secret | no | Defaults to `22` in the examples |
| `SSH_KNOWN_HOSTS` | variable | strongly recommended | Pinned host key line(s). Required by the rollback example |
| `HEALTH_CHECK_URL` | variable | no | Public URL to probe after deploy; empty skips the check |
| `SITE_URL` | variable | no | Link shown in the Slack message |
| `SLACK_WEBHOOK` | secret | no | Only for the notify job |

Generate the pinned host key and store the output as `SSH_KNOWN_HOSTS`. Use `[host]:port` form for a non-22 port:

```bash
ssh-keyscan -t ed25519 your.server.example
```

Without it the action warns and trusts whatever answers on every run (`ssh-keyscan`), so a spoofed server would be accepted.

Project-specific secrets for the build job (e.g. composer credentials) live on the same environment but must **not** be passed to the deploy job's steps; see Security notes.

### Repo files

- `exclude-file`: an rsync exclude list (relative to the runner, e.g. `site/.deploy/deploy-exclude.txt`) for files that should never reach the server. Start from `examples/deploy-exclude.txt` (copy to `.deploy/deploy-exclude.txt`). It excludes dev/build tooling, `/local-config.*`, uploads and AI tooling, and is itself excluded via `.deploy`.
- Seed templates for any `shared-seeds` (e.g. `.deploy/config/local-config-deployssh.php`). Start from `examples/local-config-deployssh.php` (copy to `.deploy/config/`). On the first deploy it is seeded to `shared/local-config.php` and symlinked into each release; fill in `DB_*` and the salts on the server afterward. The live copy is never overwritten. It assumes the WordPress project's `wp-config` defines `tribe_getenv()` and loads `local-config.php`.
- Copy `examples/deploy.yml` and `examples/rollback.yml` to `.github/workflows/` and edit the `EDIT:` markers.

## Inputs

| Input | Required | Default | Description |
| --- | --- | --- | --- |
| `ssh-host` | yes | | Server hostname or IP |
| `ssh-user` | yes | | SSH user |
| `ssh-key` | yes | | SSH private key |
| `ssh-port` | no | `22` | SSH port |
| `known-hosts` | no | `""` | Pinned `known_hosts` line(s). When empty, the key is scanned on each run (warns) |
| `deploy-path` | yes | | Absolute server path holding `current/`, `releases/`, `shared/` |
| `source-dir` | no | `.` | Runner directory containing the built files |
| `exclude-file` | no | `""` | rsync exclude file on the runner |
| `shared-items` | no | `""` | Newline-separated `src:dest`. `src` is relative to `<deploy-path>/shared`, `dest` relative to the release root. `dest` is replaced with a symlink to `src` |
| `shared-seeds` | no | `""` | Newline-separated `dest:src`. Copies runner file `src` to `shared/<dest>` **only if it does not exist** (first deploy). Never overwrites operator edits. Seeded files are mode 640 |
| `verify-command` | no | `""` | Shell run **on the server inside the new release** before the flip. Non-zero exit aborts; `current` is untouched |
| `post-deploy-command` | no | `""` | Shell run on the server in `current` after the flip. Failure only warns |
| `health-check-url` | no | `""` | URL requested from the runner after go-live; must return 2xx (redirects followed). Empty skips |
| `health-check-timeout` | no | `60` | Seconds to keep retrying the health check |
| `health-check-on-failure` | no | `fail` | `fail`: leave new release live, fail the job. `rollback`: repoint `current` to the previous release, rerun `post-deploy-command`, then fail |
| `keep-releases` | no | `2` | Releases to retain |

**Output:** `release-id`, the timestamp id (`YYYY-MM-DD_HH-MM-SS`, UTC) of the deployed release.

Multi-line commands (`verify-command`, `post-deploy-command`) are base64-encoded across SSH, so quotes and newlines are safe. They run under `bash -e`.

## What happens on a deploy

### Runner (`action.yml`)

1. **Setup SSH key**: runs `utils/ssh-agent`, which installs the key at `~/.ssh/id_rsa` and starts an agent. Only scans `known_hosts` here if no pinned key was given.
2. **Pin host key**: writes `known-hosts` as-is, or falls back to `ssh-keyscan` with a warning. Fails if no key is obtained. All later SSH uses `StrictHostKeyChecking=yes`.
3. **Generate release id**: UTC timestamp, exposed as the `release-id` output.
4. **Ensure base dirs**: `mkdir -p releases shared` on the server.
5. **Preview changes**: `rsync --dry-run --checksum --delete` against `current/`, writing a count (and the first 200 paths) of added/changed/removed files to the job summary. Shared-item destinations are excluded from the removal list. Skipped on first deploy. Informational only.
6. **Rsync build**: `rsync -rlpz --checksum --delete` into `releases/<id>.tmp/` with `--link-dest=current/`, so unchanged files are hardlinked instead of copied. Building into `.tmp` means an interrupted deploy never leaves something that looks like a release.
7. **Ship scripts**: `scp` `finalize-release.sh` and `rollback.sh` to `<deploy-path>/`.
8. **Seed shared files** (if `shared-seeds`): per entry, writes the file only if absent (noclobber, umask 027). Existing files are left alone. Runs before finalize so link targets exist.
9. **Note live release** (if `health-check-url`): records which release `current` points at, as the rollback target.
10. **Finalize**: runs `finalize-release.sh` on the server (below). `shared-items` goes via stdin; the rest via arguments.
11. **Post-deploy command** (if set): runs in `current/`. Failure is a warning, never a job failure.
12. **Health check** (if `health-check-url`): validates inputs, then polls (max 15s per request, 5s between tries) until 2xx or timeout. On failure with `rollback` and a known previous release: runs `rollback.sh`, reruns `post-deploy-command`, and fails the job. With `fail`, or no previous release (first deploy), the new release stays live and the job fails.
13. **Deployed**: writes a final line to the job summary.

### Server (`finalize-release.sh <deploy-path> <release-id> <keep> [revision] [verify-b64] [protect-id]`)

1. Checks `releases/<id>.tmp` exists and the final folder does not. Removes stale `*.tmp` folders from earlier failed deploys.
2. For each `src:dest` in `shared-items`: rejects absolute paths and `..`; creates `shared/uploads` if missing (the only auto-created source), otherwise errors if the source is missing; replaces `dest` in the release with a **relative** symlink to `shared/<src>`.
3. Writes the commit SHA to `REVISION`.
4. Runs `verify-command` inside the `.tmp` release. On failure it exits, leaves `current` untouched, and keeps the `.tmp` folder for inspection (the next deploy cleans it).
5. Renames `<id>.tmp` to `<id>`.
6. Atomic flip: `ln -srfn` to `current.tmp`, then `mv -Tf` over `current`.
7. Rotates: keeps the newest `keep` releases by name (timestamp) order. Never prunes the live release or the protected rollback target.

### Server (`rollback.sh <deploy-path> [release-id]`)

1. Lists releases (newest last, `*` marks current, with the short commit SHA from `REVISION`).
2. Target is `release-id` if given (validated format, must exist, must not already be current); otherwise the release immediately older than `current`.
3. Atomically repoints `current` (same `current.tmp` + `mv -Tf` flip). It does not touch the database, shared files, or caches.

## Rolling back manually

Use the `rollback.yml` workflow (blank `release-id` means the previous release), or by hand:

```bash
ssh user@host "bash <deploy-path>/rollback.sh <deploy-path> [release-id]"
```

Only `keep-releases` releases exist to roll back to. Flush caches afterwards if newer code cached data older code cannot read (the example workflow does this).

## Security notes

- Split **build** and **deploy** into separate jobs (as the examples do). The build job installs third-party packages and must never reference the SSH secrets. The deploy job only unpacks an artifact. Keep the Slack webhook in its own job too.
- Pin `known-hosts`. Pin the action to a tag or SHA, not a moving branch.
- Use a `concurrency` group per environment (shared between deploy and rollback) with `cancel-in-progress: false` so deploys and rollbacks serialize. The scripts assume this: stale `.tmp` cleanup is only safe when no other deploy is running.
- Tar the build for the artifact: `upload-artifact` drops symlinks and file modes.
- `ssh-agent` currently hardcodes `/home/runner`, so use GitHub-hosted Ubuntu runners.

## Troubleshooting

| Symptom | Cause |
| --- | --- |
| `Host key verification failed` | `SSH_KNOWN_HOSTS` is stale/wrong, or lacks the `[host]:port` form for a non-22 port |
| `shared source ... missing` | A `shared-items` source is not under `shared/` and not seeded. Create or seed it |
| `release ... already exists` | Re-run collided with the same-second release id; rerun |
| Deploy failed at verify | `current` is unchanged. Inspect `releases/<id>.tmp` on the server |
| Health check failed, no rollback | `health-check-on-failure` is `fail`, or this was the first deploy |
| `mv: invalid option -- 'T'` | Server lacks GNU coreutils (e.g. BSD/macOS) |
