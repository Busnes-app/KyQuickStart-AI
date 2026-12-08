# Changelog

Releases are source only and tagged `vX.Y.Z` on `master`. There is no built artifact: you run
a clone, and `./kyqs-ai` offers to fast-forward it at start. A run records the checkout's
`git describe --tags` in `launch.txt`.

## Unreleased

- Launcher links. The agent now gives every KyIdentity client its launch URL with
  `apply-setup --launch-url` and verifies it. KyIdentity no longer links a launcher card to a
  redirect URI outside the issuer's registrable domain, so an app on another domain without a
  launch URL would have no working card.

- Post-quantum TLS under the strong profiles. `KYQS_STRONG_KUBE_TLS=1` now needs a standard
  Go 1.25+ kubectl (was 1.24+), and release checks run `gh` only when its binary is the GitHub
  CLI built with Go 1.25 or later (a launcher or proxy installed as `gh` is refused): under `GODEBUG=fips140=on` Go 1.24 drops hybrid X25519MLKEM768 key exchange,
  Go 1.25 keeps it. **Upgrade impact:** a Go 1.24 kubectl is refused in the strong profile
  (kubectl 1.35+ is Go 1.25); with an older `gh` the launcher says so and skips the update
  check instead of running it.

- Hostile-review fixes. The agent no longer builds `handover.txt` (every password) in its own
  folder: it checks secret locations with `test -s`, and Claude Code hands-off denies Read on
  that sheet, `~/.ssh` and `~/.kube`. `revoke kube-<name>` and `add-cluster` refuse an admin
  kubeconfig for a different cluster instead of reporting success or moving the target. tmux
  sessions keep `KYQS_*`, `GODEBUG`, `XDG_STATE_HOME` and `PATH` when a tmux server is already
  running, and the dashboard pane opens on tmux before 3.1. `put-secret` makes an existing file
  0600 and refuses a multi-line paste instead of passing its other lines to your shell. A
  resumed run gets its own ssh-agent whenever it has its own `kyquickstart`, a failed agent
  start no longer falls back to yours, and a `kyquickstart` in `~/.local/bin` is found off PATH.
  A failing agent or printer no longer skips the handover and revoke reminders; a cancelled
  setup form leaves no run behind; one launcher per run; `upgrade` takes a relative run path
  and does not record a same-version upgrade. `add-host` fails when kyops cannot use Docker,
  `revoke-host.sh` ends kyops's sessions, `prepare-host.sh` works without per-user groups,
  `redact` masks credentials in URLs, and the setup form offers a new NPM on Docker targets.

- On a Kubernetes-only site, the setup form and the agent no longer send you to `put-secret`
  (which takes no `kube-*` target) for the Cloudflare DNS token. The agent gives you the
  `kubectl` command that stores it as KyQuickStart's `kyq-edge/cloudflare-dns` Secret from a
  hidden prompt.
- Hostile-review pass 4. Claude Code gets the Read denies (handover sheets, `~/.ssh`,
  `~/.kube`, kubeconfigs) in supervised mode too. A failed handover rebuild keeps the last good sheet. `bin/redact` masks a quoted value whole,
  spaces and commas included. A second `revoke kube-<name>` after `remove-cluster` still
  refuses another cluster. `upgrade` keeps its downgrade guard when the run's `kyquickstart`
  is missing. When tmux cannot start a session (an unknown `TERM`), the launcher carries on
  without it, and an ssh-agent that refuses added keys gets a clear message. The setup form
  refuses a relay username with spaces, which KyQuickStart refuses too, and the agent asks for
  the relay's security and sender address instead of guessing them.
- Hostile-review pass 2. `revoke kube-<name>` with no registration (after `remove-cluster`,
  or a mistyped name) refuses when the cluster has no such ServiceAccount, instead of reporting
  success, and says which cluster it revoked on. `put-secret` refuses a directory instead of
  making it 0600, and loads the key into ssh-agent first, as `handover` does for server secrets. Ctrl-C in the
  setup form removes the unstarted run, like `q`. The run's own ssh-agent keeps the key for
  the whole run instead of 12 hours. The tmux session gets this shell's environment (API keys,
  proxy settings) even when a tmux server is already running, and no longer picks up a stale
  `KYQS_*` setting from it. Claude hands-off also denies Read on older runs' `handover.txt` and
  every registered kubeconfig. A newer release installed in `~/.local/bin` beside a read-only
  system copy is the one used. `add-host` refuses to move an alias to another port, a failing pager no
  longer skips the closing reminders, a revoked server no longer asks for the key, and
  `revoke kyq-<name>` works for a server named `<name>`.

- `./kyqs-ai upgrade [run-dir]` upgrades an installed suite. It downloads the newest
  `kyquickstart` release into the run (the latest one by default), refreshes the run's prompt
  and helpers, records both versions in `launch.txt`, and starts the run's agent on the new
  `PROMPT.md` section 12: it shows the per-app plan, asks once about upgrades without a
  backup, copies the plan back from KyYard if needed, then upgrades and verifies. It refuses a
  run with no installed plan and an older `kyquickstart` than the run's. Before, `resume` kept
  the run's old binary, so asking the agent to upgrade changed nothing.

- `kyquickstart` updates need the GitHub CLI `gh`, logged in; the curl fallback is gone. `gh`
  runs under `GODEBUG=fips140=on`, and a download is installed only if its build attestation
  comes from `release-image.yml` at that exact release tag on a GitHub-hosted runner, so an
  older genuine binary cannot be passed off as new. See `docs/STRONG-UPDATES.md`.
- Four-part release versions (`0.4.2.10`) now compare correctly; `0.4.2.9` was not offered
  `0.4.2.10` before.

- Select `KYQS_STRONG_KUBE_TLS=1` to require verified, strong peer certificates
  for launcher-owned Kubernetes onboarding and revocation. The profile needs
  a standard Go 1.24+ kubectl release build; existing strong credentials and
  ServiceAccount permissions are retained. See `docs/STRONG-KUBERNETES-TLS.md`
  for client-credential review and independent transport requirements.
- Refuse insecure/non-HTTPS kubeconfigs before strong-profile onboarding or
  revocation; a CLI false flag alone does not override an insecure kubeconfig.
  Both admin operations also require verified HTTPS in compatibility mode and
  refuse failed local inspection; runtime startup errors retain their diagnostics.
  Check the actual client under its selected crypto mode and use the pinned
  qualified client for real-cluster CI.
- Native TLS regressions check weak leaf/intermediate/root refusal before
  administrative HTTP, with strong and ordinary trust-failure controls.

## 0.6.0 — 2026-10-26

### Changed

- Launcher and remote helpers require OpenSSH 9.1+ and RSA-2048 endpoint keys, exclude
  obsolete negotiation algorithms and bypass existing control masters. A reviewed SSH
  profile can retain strong administrator certificates while excluding weak CAs. Existing
  keys, server pins and application data are retained; see `docs/STRONG-SSH.md` before upgrading.
- `add-cluster <name> <admin-kubeconfig>` now creates a ServiceAccount `kyqs-ai/kyqs-ai-<name>`
  bound to the permissions `kyquickstart preflight` checks, plus `pods/log`, and hands the
  agent only its kubeconfig. Before, the agent's kubeconfig was the one you gave, often
  cluster-admin. Clusters added by 0.5.0 show as not ready until you run `add-cluster` again.
- `revoke kube-<name> <admin-kubeconfig>` deletes that ServiceAccount and its rights. `kubectl`
  is needed for both.
- `put-secret` strips leading and trailing whitespace and blank lines, and refuses an empty
  secret. A pasted leading blank line had broken `Authorization: Bearer $(cat file)`.
- The prompt checks digest pinning by comparing each container's image ID with the pinned
  reference's (`docker ps` shows only the tag on Docker 29), and checks shell-less images
  (KyNotes, MAS) from outside.

## 0.5.0 — 2026-10-23

First release, after five complete install runs.

### What it does

- `./kyqs-ai` installs the Ky suite with the AI coding agent you already use: Claude Code,
  Codex CLI, Gemini CLI or opencode. The agent plans and diagnoses, and KyQuickStart's
  `kyquickstart` binary deploys and operates every catalog product on Docker (Compose over
  SSH) or Kubernetes.
- Targets: this computer (`add-local`), servers over SSH (`add-host`) and Kubernetes clusters
  (`add-cluster`).
- A setup form, one question per screen with tick lists and a review screen, replaces the
  chat interview. The answers go to `interview.yaml`.
- A live status board (`./kyqs-ai dashboard`, or a tmux side pane on every run) shows phases,
  apps, recent events, a **NEEDS YOU** banner and a quiet-for-10-minutes warning.
- At the end, `bin/handover` builds a 0600 sheet of URLs, administrator and everyday logins,
  read straight from the servers after the agent exits. The run also leaves `feedback.md`,
  `install-guide-draft.md`, `state.md` and the `kyq/` plan for later operations.
- With your approval of each redacted issue, the agent files the Ky product problems it found
  as GitHub issues.
- At start, the launcher offers to update itself (`git pull --ff-only`) and to download the
  latest `kyquickstart` release. The download must match GitHub's published digest and, with
  `gh`, the release's build attestation.

### Security model

- The agent logs in to servers as `kyops`: key-only (`restrict`), no password, no `sudo`, owner
  of `/srv/ky`. Being in the `docker` group makes it root-equivalent, which the README says.
  `./kyqs-ai revoke <name>` removes its access and leaves apps and data in place.
- Host keys are pinned per server, and a changed key is refused. Each run gets its own
  ssh-agent holding only the KyQuickStart AI key.
- Secrets are generated on the servers and moved by pipe. You supply your own secrets with
  `put-secret`. The agent's logs pass through a redaction filter.
- Hands-off mode (Claude Code, Codex) pre-approves the commands an install uses. The README
  lists exactly what it allows. Supervised mode asks before each command.

### Known limitations

- No third-party app has completed suite admission, so each one is labelled a test install.
- The launcher tests use stub Docker, agent and `kyquickstart` commands. Product deployment,
  lifecycle and restore are tested in KyQuickStart (`make e2e`).
- "Ask before anything destructive" is a prompt instruction. No tool enforces it.
- Podman is not supported. Docker Engine with the compose plugin must already be installed.
