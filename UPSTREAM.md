# Upstream

- Package: `dsh-reasoning-dial` (upstream); local package: `@Kinsman4249/dsh-reasoning-dial`
- Pinned version: `0.4.1`
- Upstream source: https://github.com/Alice-Marx/dsh-reasoning-dial
- Baseline tag: `upstream/0.4.1`
- Pristine tarball: `dsh-reasoning-dial-0.4.1.tgz`
- npm shasum: `6b2b13a2f61a8213f65536e908857c1fed425081`
- npm integrity:
  `sha512-Tmt9ixyFvDI4y[...]+UydlDxgs3pcg==`
- Local changes: package renamed to `@Kinsman4249/dsh-reasoning-dial`, README rewritten in English (README.zh.md removed), icon.svg added, and pinned-copy docs plus refresh script added.

Refresh only when a DSH update causes an incompatibility:

1. Download the new package with `npm pack dsh-reasoning-dial@<version>`.
2. Extract it and replace package files while keeping `AGENTS.md`,
   `UPSTREAM.md`, `patches/`, and `scripts/`.
3. Commit the new baseline and tag it `upstream/<version>`.
4. Reapply `patches/*.patch` (none yet).
5. Run `pnpm install` and `pnpm test`.
6. Update compatibility fields and `UPSTREAM.md`, then commit/push.

Retain upstream `LICENSE` and attribution.
