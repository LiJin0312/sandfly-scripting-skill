# 更新日志

本文件记录技能仓库的版本变化，格式参考 [Keep a Changelog](https://keepachangelog.com/zh-CN/1.1.0/)。标签用技能自身版本，括号里是对应的 SandFly 版本与脚本 API 版本。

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
