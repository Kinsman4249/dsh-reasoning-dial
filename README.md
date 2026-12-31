# dsh-reasoning-dial

Give any custom API model a reasoning-level dial. See [Changelog](./CHANGELOG.md).

Package name: `@Kinsman4249/dsh-reasoning-dial` (upstream package `dsh-reasoning-dial`). Upstream source: [Alice-Marx/dsh-reasoning-dial](https://github.com/Alice-Marx/dsh-reasoning-dial); this repo is a pinned copy of npm package `dsh-reasoning-dial@0.4.1`.

## Changes in this fork

- Package renamed to `@Kinsman4249/dsh-reasoning-dial`; bundle row, package metadata, and install docs updated.
- README rewritten English-only in direct practical voice; README.zh.md removed.
- Added icon.svg and wired icon metadata and exports.
- Pinned-copy docs and refresh script added; upstream behavior stays at 0.4.1.
- Release history and tags are in [CHANGELOG.md](CHANGELOG.md).

## Pinning for cybersecurity

This repo keeps upstream npm package `dsh-reasoning-dial@0.4.1` pinned (upstream package version `0.4.1`) for cybersecurity reasons. The automated tooling chain checks downloaded upstream code to prevent upstream attacks, and the local repo keeps the reviewed version fixed. Upstream behavior is unchanged.

## DSH compatibility

Tested DeepSeek Harness versions and the release/branch to use for each:

| DSH version | Release/branch to use | Verification notes |
|---|---|---|
| `0.4.0-rc.2` | `main`, release `v0.7.1` (package `0.7.1`) | macOS desktop 2026-12-29: 15 tests pass; live `reasoning_scan` reports 8 models across 2 providers with declared levels; row active |
| `0.4.0-rc.1` | `main`, release `v0.6.0` (package `0.4.1`) | macOS desktop: installed in desktop profile; `reasoning_scan` verified model efforts; 15 tests pass |
| `0.3.0-rc.5` | `main` (package `0.4.1`) | macOS desktop and Linux web: `reasoning_scan` verified model efforts; Linux web 15 tests pass |

## The problem

DeepSeek Harness ships an Off / Low / Medium / High / XHigh / Max reasoning dial, but it only shows up for models whose catalog entry declares `reasoningEfforts`. Built-in routes (DeepSeek and the `opencode-go` catalog) declare it. A custom API provider you add yourself - StepFun `step-3.x` / `step-5`, a reseller key, or any OpenAI-compatible gateway - usually doesn't, so:

- the model picker shows no reasoning-level control at all;
- you can't change the level, and the model silently runs at its own default.

This plugin treats the dial as ordinary settings data instead of a built-in capability:

| Where | What it decides |
|---|---|
| `llm-pi-ai.providers.<name>.models[].reasoningEfforts` | which levels this model offers (this is what makes the dropdown appear) |
| `agent-default-model.reasoningEffort` | the level currently in effect |

## What 0.3.0 fixes

Upstream 0.3.1 was verified compatible with the **dsh 0.2.2-rc.5** host. No `dsh-*` peers are declared, so rc.5's version gate has nothing to reject. It also fixes `reasoning_probe` reading the finish event's `reason` field. This is an upstream claim; personal fork testing is listed in DSH compatibility above.

0.2.x couldn't write at all on a current host. `dsh-settings` changed its service generation: it no longer exposes `get()/read()`, and instead publishes `describe() -> [{ ns, revision, value, user, base, applies }]` with `mutate()/update()/replace()` for writes. 0.2.x probed `get || read` to decide whether the service existed, concluded "no settings service", and every `reasoning_declare` call failed. A third-party Step key never got `reasoningEfforts` and never got a dial.

0.3.0:

1. Both host generations: `describe()` first, `get()/read()` as a fallback, and the probe result is reported as `settingsAccess`, so the next host change shows up as a diagnostic instead of a silent "no dial".
2. Write path: `mutate()` path-ops first, nested `update()` patch as fallback, and one automatic retry on `SETTINGS_CONFLICT` after re-reading the revision.
3. `off` semantics: writes `off: null` ("supported, send nothing") instead of `off: "off"`, which would put `reasoning_effort: "off"` on the wire.
4. Read-back verification: after a write, the namespace and the host's `resolveModelInfo` are read again, reporting `dialEfforts` (what the picker actually renders) and `hostEfforts`.
5. `reasoning_patch`: renders paste-ready `cordis.patch.yml` YAML without writing. A failing `reasoning_declare` returns the same snippet.
6. Batch and dry run: `models: [...]` and `dryRun: true`.
7. Default ladder narrowed to `off,low,medium,high`: `xhigh`/`max` appear only when you name them (host rule), so providers that never heard of `Max` don't get a fake option.

## What 0.4.0 adds

Upstream 0.4.0 consolidates 0.3.1's rc.5 adaptation and also verifies the **0.2.3-alpha.x** host generation: `describe()`/`mutate()`, `resolveModelInfo()`, the `reasoningEfforts` rules, and `tools.register(ToolDefinition)` are all unchanged there. No behavioral changes. The dependency surface stays as 0.3.1 decided: no `dsh-*` peers, so the host's version gate has nothing to reject, and schemastery is a real `dependencies` entry. Those are upstream verification claims; personal fork testing is listed in DSH compatibility above.

## Install

### Direct from GitHub (no clone needed)

- **UI**: Settings -> Plugins -> Add plugin -> Git repository, paste `https://github.com/Kinsman4249/dsh-reasoning-dial.git`.
- **CLI**: `dsh plugin --profile <profile> add git+https://github.com/Kinsman4249/dsh-reasoning-dial.git`.

### From a local clone

```bash
git clone https://github.com/Kinsman4249/dsh-reasoning-dial.git <path-to-repo>
dsh plugin --profile <profile> add <path-to-repo>
```

**Manual**: copy or link it into `<profile>/node_modules/`, add `"@Kinsman4249/dsh-reasoning-dial"` to `dsh.profile.bundles` and to `dependencies`.

Then confirm the `reasoning-dial` row is enabled under Settings -> Plugins.

## Tools

### `reasoning_scan` - diagnose

Lists every model in every custom provider with its state: `inherit` (not declared - this is why the dropdown is missing), `absent`, `none`, or `levels`. Each model also reports `source` (`declared` / `catalog` / `none`), `dialEfforts` (what the picker will render), `hostEfforts`, `api`, and `apiKeyEnv`. Top-level `settingsAccess` and `layers[].settingsVia / settingsError` answer "why can't it write". It's read-only and makes no network calls.

### `reasoning_declare` - the main operation

    {
      "provider": "stepfun",
      "model": "step-3.7-flash",
      "mode": "levels",                    // levels | none | inherit
      "levels": ["off", "low", "medium", "high"],
      "wire": { "high": "high" },          // optional per-level wire spelling
      "dryRun": false                      // optional: report only, write nothing
    }

- `mode=levels`: declare the offered levels; the dropdown appears.
- `mode=none`: declare a non-reasoning model (`reasoningEfforts: false`).
- `mode=inherit`: drop the declaration and fall back to the catalog.
- `models: ["a","b"]`: declare several models at once.
- `wire`: level -> wire value. The default is the level name itself (OpenAI style); override it for a gateway that wants something else. `wire: { "off": "none" }` sends `reasoning_effort: "none"` for Off, while the default `off: null` sends no field at all.

### `reasoning_select` - pick the active level

    { "provider": "stepfun", "model": "step-3.7-flash", "effort": "high" }

`effort` is one of `off / minimal / low / medium / high / xhigh / max`, or `inherit` to unset the field. The chosen level is checked against the host's supported list; an unsupported one returns a `warning`.

### `reasoning_probe` - does the provider honor it?

Sends one minimal prompt at two levels and compares the results. This separates "declared but ignored" from "actually effective". It sends real requests; disable it with `allowProbe: false`.

### `reasoning_patch` - YAML only

Renders the `reasoningEfforts` block for manual `cordis.patch.yml` editing. Writes nothing.

## Settings

| Key | Default | Meaning |
|---|---|---|
| `namespaces` | `llm-pi-ai` | comma-separated settings namespaces that hold custom providers |
| `levels` | `off,low,medium,high` | default ladder (`xhigh`/`max` must be named) |
| `wireMode` | `identity` | level -> wire default: `identity` or `lower` |
| `autoDeclare` | `false` | backfill the default ladder at boot for undeclared models |
| `allowProbe` | `true` | allow `reasoning_probe` to send real requests |
| `agentTools` | `true` | register the tools |
| `readProfileConfig` | `true` | fall back to parsing the profile `cordis.patch.yml` when settings can't answer |

## Typical flow

    1. reasoning_scan                       # what is inherit, and is settingsAccess sane
    2. reasoning_declare provider=stepfun model=step-3.7-flash
    3. refresh the model picker              # patchReload: live applies without a restart
    4. reasoning_select effort=high
    5. reasoning_probe                       # optional: is the level really honored

### StepFun note (measured)

`api.stepfun.com` (`step_plan/v1` and `v1` alike) accepts `reasoning_effort` without validating the enum - any string returns 200 - and its models think by default (responses always carry `reasoning_content`). So the dial appears, selects and never errors, but the effect on thinking depth isn't stable (low vs high reasoning length is noise-level). Whether `Off` really stops thinking is decided by the provider; use `reasoning_probe` to observe it rather than treating the dial as a switch.

## Tests

    npm test        # = node --test test/plugin.test.mjs

`test/plugin.test.mjs` runs everything against a mock host: both settings generations (`describe()` and `get()`), `SETTINGS_CONFLICT` retry, `update()` fallback, `dryRun`, batch declaration, `off: null` semantics, `xhigh/max` visibility, selection verification, and `unset`. No running Harness required.

## Limits

1. A declaration is a claim about the wire, not magic. The plugin only writes settings; it can't make a provider support a parameter. If the gateway ignores `reasoning_effort`, the dial appears but does nothing - verify with `reasoning_probe`.
2. Writes go through the host settings service, which lands in the profile `cordis.patch.yml` via the host `configEditor`. `settingsAccess` reports the interface it found; if a future host changes it again, the tools say which method is missing instead of failing silently.
3. Write granularity: a path-op replaces a whole array, so each save rewrites that provider's entire `models` array. The plugin reads, patches and writes back, preserving fields it doesn't understand.
4. No credential is read or changed; nothing outside the configured namespaces is written.

## License

MIT

## Local pinned copy

This repo is the Kinsman4249 pinned copy of npm package `dsh-reasoning-dial@0.4.1`. The pristine package commit is tagged `upstream/0.4.1`.

Install it as a local DSH bundle:

Use the direct GitHub or local-clone commands in Install above.

Refresh only when a DSH update causes an incompatibility; see `UPSTREAM.md`.
