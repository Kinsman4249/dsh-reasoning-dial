# Changelog

## [Unreleased]

## [0.8.0] - 2026-12-31

### Changed

- Local package version now tracks release tags (0.7.1 for v0.7.1); release workflow validates and stamps npm plugin versions.

## [0.7.1] - 2026-12-29

### Changed

- Regression-tested on DSH 0.4.0-rc.2 macOS desktop on 2026-12-29 and added the rc.2 row to the README DSH compatibility table.

## [0.7.0] - 2026-12-29

### Added

- locale display metadata (`locale/en.json`, `locale/zh.json`) and package exports/files for `locale/*.json`.

## [0.6.6] - 2026-12-28

## [0.6.5] - 2026-12-27

## [0.6.4] - 2026-12-27

### Changed

- Updated README.md compatibility and verification claims to personal testing only: DSH 0.4.0-rc.1 macOS desktop and 0.3.0-rc.5 macOS desktop/Linux web; removed upstream 0.2.3-alpha.x and 0.2.2-rc.5 test claims from the compatibility table and labeled upstream verification separately.
- Updated LICENSE copyright holder and package.json author to Kinsman4249/Ethan Antonio while preserving upstream attribution.

## [0.6.3] - 2026-12-27

### Changed

- Added a `## Pinning for cybersecurity` note to README.md explaining that upstream npm package dsh-reasoning-dial@0.4.1 is pinned for cybersecurity reasons, the automated tooling chain checks downloaded upstream code, and upstream behavior is unchanged.
- Genericized README install directions with direct GitHub and local-clone options using `<profile>` and `<path-to-repo>` placeholders.

## [0.6.2] - 2026-12-27

### Changed

- Added upstream attribution link to README.md naming Alice-Marx/dsh-reasoning-dial and npm package dsh-reasoning-dial@0.4.1.

## [0.6.1] - 2026-12-27

### Changed

- Added a `## DSH compatibility` table to README.md mapping tested DSH versions to release/branch and verification notes.

## [0.6.0] - 2026-12-27

### Changed

- Added template scaffolding: `.github/workflows/release.yml` (bundles `.tar.gz` and `.zip` release assets), `lint-ascii.yml`, issue templates, PR template, `.gitattributes`, `CONTRIBUTING.md`, `CODE_OF_CONDUCT.md`, and `SECURITY.md`.

## [0.5.1] - 2026-12-27

### Changed

- Added a "Changes in this fork" section to README.md highlighting the package rename, English-only rewrite, icon addition, pinned-copy changes, and release history.

## [0.5.0] - 2026-12-27

### Changed

- Renamed the package to `@Kinsman4249/dsh-reasoning-dial`; updated the bundle row, package metadata, and README install instructions.
- Rewrote README.md in English-only direct voice and removed README.zh.md.
- Normalized changelog em dashes to ASCII hyphens.
- Added an `## [Unreleased]` heading to CHANGELOG.md so the release notes can be integrated.

### Added

- Added icon.svg and wired icon metadata and exports.

## 0.4.1

### Fixed

- `reasoning_patch` 与 `reasoning_declare` 附带的可粘贴 YAML 里 `off` 档输出未加
  引号：YAML 1.1 把裸 `off`/`on`/`yes`/`no` 解析成布尔，`off: null` 落进
  patch 文件后键变成 `false`，off 档静默丢失。现对 YAML 布尔拼写统一加单引号
  （`'off': null`）。

## 0.4.0

合并 0.3.1 的 rc.5 适配并补核对 `0.2.3-alpha.x` 宿主；无行为变更，
沿用 0.3.1 的依赖面决定（不声明 `dsh-*` peer、schemastery 走 `dependencies`）。

### Verified

- 对照 `@deepseek-ai/dsh-settings@0.2.3-alpha.2` 源码：
  `describe()/mutate()/update()/replace()`、`SETTINGS_CONFLICT`、
  `applies: 'live'` 与 rc.5 一致。
- 对照 `@deepseek-ai/dsh-llm@0.2.3-alpha.2`：`listProviders()/listModels()/
  resolveModelInfo()` 与 `reasoning.efforts[].id` 形状未变。
- 对照 `@deepseek-ai/dsh-llm-pi-ai@0.2.3-alpha.2`：`reasoningEfforts` 声明与
  校验规则未变（alpha 仅改了图片预算与凭据处理）。
- 对照 `@deepseek-ai/dsh-tools@0.2.3-alpha.2`：`tools.register(ToolDefinition)`
  契约未变。
- `npm test` 15 条用例全绿。

## 0.3.1

支持 dsh 0.2.2-rc.5 宿主。

### Fixed

- `reasoning_probe` 读取流式响应的结束原因时用了 `finishReason` 字段名，而宿主的
  `finish` 事件字段是 `reason` -- 探测结果里 `finish` 永远显示 `unknown`。
  新宿主的 `reason` 是 `{kind, failure?}` 对象：现在取 `kind` 写入结果，
  `error`/`aborted` 计为该档请求失败（不再被当成成功参与两档对比），
  旧字符串字段继续兜底。

### Changed

- `peerDependencies`：`cordis` 放宽为 `~4.0.4 || ~4.1.0`。刻意不声明
  `@deepseek-ai/dsh-*` peer--rc.5 的 `evaluatePluginCompatibility` 会拿每个
  `dsh-*` peer 范围和运行时版本比对，一旦列表漏掉某个版本（如 0.1.7-rc.2、
  0.2.2-rc.4）宿主就会直接拒绝安装；不声明则恒通过，和 0.3.0 行为一致。
  插件本就靠 feature-detect 适配两代宿主并优雅降级，不靠版本门。
- `@deepseek-ai/schemastery` 从 peer 依赖改为 `^3.18.4` 普通依赖：profile 的
  `autoInstallPeers: false` 不会安装 peer，静态 `import` 在全新
  `dsh plugin add` 下会解析不到而终止整个插件。

### Compatibility

- 已对照 0.2.2-rc.5 的 `dsh-settings`（`describe()/mutate()/update()/replace()`）、
  `dsh-llm`（`resolveModelInfo/stream`，`finish` 事件字段名 `reason`）、
  `dsh-tools`（`register` 签名）与 `llm-pi-ai` / `agent-default-model` 的
  `reasoningEfforts` 语义逐一核对，行为一致。

## 0.3.0

修复「第三方 API key（StepFun / 自建网关等）接进来后，推理等级拨盘完全不出现」的根因，
并把声明结果变成可验证的。

### Fixed

- **新宿主上完全无法写入**。`dsh-settings` 的服务代际已换成
  `describe() / mutate() / update() / replace()`，不再提供 `get() / read()`。
  0.2.x 以 `get||read` 判定可读，于是把 settings 服务判成「不存在」，
  `reasoning_declare` 永远返回「宿主没有暴露可读写的 settings 服务」，
  自定义 provider 永远拿不到 `reasoningEfforts`。
  现在 `describe()` 优先、旧 `get()/read()` 兜底，工具输出里直接报告探测形状。
- **写入路径**：优先 `mutate()` 的 path-op，没有 `mutate` 时退回 `update()` 的嵌套 patch；
  遇到 `SETTINGS_CONFLICT`（宿主 revision 已被别处改动）自动重读 revision 重试一次。
- **`off` 档语义**：默认写 `off: null`（宿主读作「支持，且不发送任何字段」），
  不再写 `off: "off"`（那会让线上真的收到 `reasoning_effort: "off"`）。
- **`dialEfforts` 计算**：按宿主 `resolveModelReasoning` + pi-ai
  `getSupportedThinkingLevels` 的实际规则推导--未写出的档位会被钉成 `null`（不可选），
  只有 `off: null` 例外，`xhigh`/`max` 必须显式写出才出现。
- **patch 缓存**：写入后立刻失效，避免下一次 scan 读到旧 YAML。

### Added

- `reasoning_scan` 输出 `settingsAccess`、`layers[].settingsVia / settingsRevision /
  settingsApplies / settingsError`，以及每个模型的 `source`（declared / catalog / none）、
  `api`、`apiKeyEnv`、`dialEfforts`。
- `reasoning_declare` 支持 `models: string[]` 批量声明与 `dryRun: true` 预演；
  失败结果附带可直接粘贴的 `cordis.patch.yml` YAML 片段。
- 新工具 `reasoning_patch`：只生成 YAML，不写任何设置。
- `reasoning_select` 写后回读校验，档位不被模型支持时给出 `warning`；
  `effort=inherit` 走 `unset` 而不是写占位值。
- `test/plugin.test.mjs`：15 条用例，mock 宿主的 `describe()` / `get()` 两代接口，
  覆盖写入、冲突重试、`update()` 兜底、批量、预演、`off` 语义、`xhigh/max` 可见性、
  选档校验与 `unset`。`npm test` 即可跑。

### Changed

- 默认阶梯从 `off,low,medium,high,max` 收敛为 `off,low,medium,high`：`max` 只在显式声明时
  出现，避免给不认这一档的供应商造出一个假选项。
- `wireMode` 去掉 `none`（它会产出空字符串，宿主直接拒收）；要「不发送字段」请用
  `reasoningEfforts: false`（`mode=none`）或 `off: null`。
- `package.json` 增加 `scripts.test`。

### Compatibility

- 宿主 `dsh-settings` 两代接口都能跑；旧宿主走 `get()/read() + update()` 路径。
- 只在 `llm-pi-ai`（可配置多个）与 `agent-default-model` 两个命名空间内读写，
  不触碰凭据，不改 `providers` 里未识别的字段（整体读改写，其余字段原样保留）。

## 0.2.1

- 从 profile 的 `cordis.patch.yml` 读取自定义 provider 目录，修复「只声明在 patch 里的
  provider 一个都扫不到」。

## 0.2.0

- 首个公开版本：`reasoning_scan` / `reasoning_declare` / `reasoning_select` /
  `reasoning_probe`，把 `reasoningEfforts` 当成普通设置数据读写。

## Local pinned copy

- 2026-12-25: Created the Kinsman4249 pinned copy of npm package
  `dsh-reasoning-dial@0.4.1`; baseline tag `upstream/0.4.1`. No local changes yet.
