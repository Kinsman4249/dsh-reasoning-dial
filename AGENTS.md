# AGENTS.md

dsh-reasoning-dial is a pinned copy of upstream npm package dsh-reasoning-dial@0.4.1; the local package name is `@Kinsman4249/dsh-reasoning-dial`.
Upstream source repo: https://github.com/Alice-Marx/dsh-reasoning-dial.
Baseline tag: upstream/0.4.1.

Commands:
  pnpm install
  pnpm test
  node --test test/plugin.test.mjs

Install into DSH:
  dsh plugin --profile <profile> add ~/github/dsh-reasoning-dial
  or plugin_manager install_bundle with the absolute repo path.

Do not auto-update from npm. Refresh only when a DSH update causes an incompatibility:
  scripts/refresh-npm.sh <new-version>
  reapply patches/*.patch (none yet)
  pnpm install
  pnpm test
  update compatibility fields
  commit and tag the new baseline

Supply chain:
- Pin exact versions; keep pnpm-lock.yaml.
- Review install/build scripts and all third-party code for malicious code
  before the first run.
- Check the code for malware every time a new version is downloaded from npm,
  git, or any other source, before running it.
- Never run an automatic latest update.

Boundaries:
- Keep AGENTS.md, UPSTREAM.md, patches/, scripts/ repo-owned.
- Keep LICENSE and upstream attribution.
- Local changes: package renamed to `@Kinsman4249/dsh-reasoning-dial`, README rewritten in English (README.zh.md removed), icon.svg added, and pinned-copy docs plus refresh script added.
