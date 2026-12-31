---
title: 官网功能边界与数量必须对照参照仓库源码核实
date: 2026-12-31
tags: [source-of-truth, metadata, documentation, shellcove, verification]
files: ["shellcove/**/*.html", "codebaby/**/*.html", "**/desktop.html", "**/support.html", "**/privacy.html"]
applies_when: ["依据产品仓库更新官网页面文案", "核对模块数、工具覆盖面、设置项数或系统最低版本", "审查官网功能清单与限制边界"]
rules: [R-e540]
---

## 原以为 → 实际
原以为参照产品仓库的商店 `metadata`、设计文档（`product.md` / `architecture.md`）或工具数量摘要，就能准确写出官网功能边界与数字。

实际跨仓库的 `fastlane/metadata` 与设计文档经常滞后于代码实现，且不能由数量反推覆盖范围：以 `shellcove`（`v2.6.17` / `424440a3`）为例，`apps/ios/fastlane/metadata/*/description.txt` 仍写「三大核心模块」与 `macOS 13`，`docs/design/architecture.md` 仍写 `15 个工具`；而源码实际为 Mac 6 模块（`apps/mac/src/module.rs`）、`macOS 14.0+`（`apps/mac/resources/Info.plist`）、14 项设置（`apps/mac/src/settings.rs`），以及 `crates/cli/src/mcp.rs` 中共 **21 个** stdio MCP 工具（覆盖工作区 2、运行时与模型发现 3、项目 1、智能体 1、团队 1、蓝图模板 2、任务 5、资料库 6），其中自动化与终端均为 0 个。官网文案此前因概括「21 个工具覆盖自动化与终端」而在独立审查中触发 Important 缺陷。

## 做法
1. **区分事实源优先级（`R-e540`）**：
   - 当参照仓库的 `metadata` / `docs/design/` 与源码冲突时，一律以源码实现为准（例如 `Info.plist` / `project.yml` 定系统版本、模块/页签枚举定导航结构、实际工具注册函数定能力清单）。
2. **逐项枚举而非凭摘要推断**：
   - 写具体数字或能力覆盖面时（如 MCP 工具数、快捷指令动作名、设置分组数、受限边界），直接读取源码定义逐条清点并记录 `file:line`，不在文案中补写未在定义里出现的模块或能力。
3. **将真实边界写进验证脚本**：
   - 在静态验收脚本中同时校验「应包含的真实范围」与「禁止误称的能力词」，避免只断言数字（如只检查 `"21"`）漏掉语义越界。

## 证据
- `/opt/projects/shellcove/crates/cli/src/mcp.rs:1232-1555`（`tool_definitions()` 实测 21 个工具，无 `automation` / `terminal`）
- `/opt/projects/shellcove/docs/design/architecture.md:223,430`（文档滞后仍写 `15 个工具`）
- `/opt/projects/shellcove/apps/ios/fastlane/metadata/zh-Hans/description.txt:6,22`（商店描述滞后仍写「三大核心模块」「macOS 13」）
- commit `dac3b64`（修正 `shellcove/desktop.html` MCP 工具覆盖范围描述与 `shellcove/privacy.html` 快捷指令动作名）
