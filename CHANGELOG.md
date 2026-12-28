# 更新日志

本文件记录技能仓库的版本变化，格式参考 [Keep a Changelog](https://keepachangelog.com/zh-CN/1.1.0/)。标签用技能自身版本，括号里是对应的 SandFly 版本与脚本 API 版本。

## [v2.0.0] - 2026-12-28（SandFly 27.0 / 脚本 API v10）

同步 SandFly 27.0。这是 0.8.0 之后的首个正式版，脚本 API 从 v6 升到 v10，宏也多了文件夹等大功能，技能主版本号随之升到 2.0.0。API v2–v10 只添加、不改旧调用，已有脚本在 27.0 上照常运行；用到新 API 时按文档的 *Version N* 标注填 `minApiVersion`。

### 新增

- 脚本 API v7：命令字段 `overKeyboard`（命令经 Commands 分配时可在屏幕盲文键盘上运行、触摸穿透到下层应用）；设置类型 `type = 'command'`（让用户在命令列表里选一个 SandFly 命令）；`sf.system.shizuku()` 探测 Shizuku 是否可用（`'ready'`/`'not running'`/`'not allowed'`）。
- 脚本 API v8：带动作的阅读控件（manifest `readingControls` + `sf.onReadingControl`，需 `input` 权限、Android 11+）；新权限 `files` 与 `sf.files.read/write/list/delete` 读写共享存储文本文件（需用户给 SandFly「所有文件访问」、Android 11+，Google Play 版没有）；规则 `steps` 可用 `{ command = id }` 运行 SandFly 命令；`sf.macros.run(file, values, opts)` 的 `opts.ifNoneRunning`（已有宏运行时不打断）；表单 `activity = true` 独立窗口（最近应用中有条目，只能由用户操作触发，带 `apps` 的脚本不能用）。
- 脚本 API v9：`sf.onAudioDevice` 音频设备连接/断开钩子（无权限，息屏也可运行）；数学与科学 API——`sf.math.*`（LaTeX/化学/单位解析、朗读、Nemeth/UEB 盲文）、`sf.science.*`（DNA/RNA/蛋白质序列）、`sf.chart.*` 与 `item:math()`/`item:chart()`（图表解析、摘要、探索）。
- 脚本 API v10：`sf.onFocus(filter, fn)` / `sf.onActions(filter, fn)` 按项目 id 过滤（`id`/`idContains`），不匹配的项目 SandFly 根本不调用脚本；传给这些钩子的 item 字段改为首次访问时现取。
- 新手势名：按住手势 `holdThen…` 及半屏/四分之一屏变体 `holdInTopHalf…` 等、`backDoubleTap`/`backTripleTap`/`backQuadrupleTap`、`shake`。这些不由 API 版本把关，用到时需提醒用户升级到 SandFly 27.0。
- 宏：文件夹（`folder` 字段，文件夹本身是命令、执行时打开菜单）；音频设备连接/断开自动运行（`onConnect`/`onDisconnect` 字段，运行带 `{audio.device}` 等值）；Ask AI 步骤（`do` 步骤 `ask_ai`，回答存为值，需当前 AI 服务）；静默停止（`silentStop`，找不到项目或等待超时不朗读）；为当前应用添加宏；手表上宏可用（需要手机版的步骤不提供）。`repeat_while` 循环内找项目失败且条件已不满足时改为正常结束循环。
- SandFly 目录：脚本和宏可上传到目录、从目录安装；首个上传某 manifest `id` 的账号拥有该 id，每次上传版本必须更高，只有开发者签名的版本自动更新已安装副本。技能的交付与发布步骤已写明这条路。

### 变更

- `references/api.md`、`references/macros.md`、`references/item-files.md` 更新为官方文档在 v27.0 标签的完整副本。官方条目文件参考已正式列出 `do` 步骤（含 `ask_ai`）和 `focus_inside`/`value` 条件测试，原技能补充相应删减，只保留官方未覆盖的三点。
- SKILL.md 全面更新：版本声明、权限表（新增 `files`）、API 速查（钩子 19 个）、陷阱清单、交付/安装/发布步骤、版本兼容性。README 同步更新版本与要求。
- 行为变化（旧脚本要注意）：脚本手势按用户「手势顺序」排位，默认在当前手势方案之后，不再无条件抢先于 SandFly（按键仍优先）；Android 13+ 上按住手势触发的触摸延后到手指抬起后，手指停留 10 秒则不触摸；`sf.ui.choose` 与表单列表上限 500 → 5000；系统日志 tag 由 `BacktalkScript` 改为 `SandFlyScript`。
- 示例与上游 v27.0 逐字比对无变化，不改；`app-tweaks.lua` 明确标注为本技能自编示例（非官方）。

## [v1.1.0] - 2026-12-15（SandFly 0.8.0 / 脚本 API v6）

同步 SandFly 0.8.0。脚本 API 版本仍为 6，与 0.7.0 相同，已有脚本无需改 `minApiVersion` / `testedApiVersion`。

### 新增

- SandFly 0.8.0 脚本入口：脚本页面 **View code** 查看 `main.lua`、**Edit code** 编辑已安装脚本的代码（保留开关、权限、手势、按键、设置和存储数据，`id` 必须不变，新增权限先弹安装对话框，zip 其他文件不变；脚本生成器做的脚本不显示 Edit code），以及设置 → 脚本 → **New script from code** 粘贴完整 `main.lua` 安装（`id` 相同则更新已有脚本）。技能的交付步骤已写明这几条路，小改动可让用户用 Edit code 粘贴完整新代码。
- 手势名新增 `tripleTap`、`quadrupleTap`（单指三击、四击）。注意 API 版本未提升，`minApiVersion` 挡不住旧版 SandFly，用到时需提醒用户升级到 0.8.0。

### 变更

- `references/api.md` 更新为官方 `docs/scripting.md` 在 v0.8.0 标签的完整副本。除上述入口和手势外，官方文档还有几处细节变化：文字识别新增西里尔字母（需先下载模型）、`sf.keys.passAll` 在锁屏也不再透传按键、`sf.commands.run` 的 `system` 权限范围包括结束通话命令、重新加载脚本可走 Edit code。
- SKILL.md、README.md 的同步版本更新为 SandFly 0.8.0 / 脚本 API v6，同步日期 2026-12-15。

### 未变化

- 宏文档（用户指南 16-macros）与条目文件格式（docs/reference/item-files.md）在 v0.7.0 与 v0.8.0 之间逐字相同，`references/macros.md`、`references/item-files.md` 本次不改。

## [v1.0.0] - 2026-11-24（SandFly 0.7.0 / 脚本 API v6）

首个发布版：技能同步至 SandFly 0.7.0 / 脚本 API v6，包含六步编写工作流、官方脚本 API 文档副本、宏与条目文件格式参考和官方示例。
