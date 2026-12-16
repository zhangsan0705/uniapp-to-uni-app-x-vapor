# uni-app to uni-app x (Vapor Mode) Agent Skill

[![Agent Skills](https://img.shields.io/badge/Agent%20Skills-Compatible-blue)](https://github.com)
[![uni-app x](https://img.shields.io/badge/uni--app%20x-Vapor%20Mode-green)]()
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)

这是一个专门用于**将传统 uni-app / uni-app x VDOM 模式项目迁移到蒸汽模式（Vapor Mode）**的 Agent Skill。它为 AI 编程助手提供标准化的迁移工作流、版本基线、硬约束规则、高频坑速查表和逐项检查清单。

事实核验日期：2026-12-16，来源为 DCloud 官方文档 [app-vapor.html](https://doc.dcloud.net.cn/uni-app-x/app-vapor.html) 与 [uniapptox.html（uni-app 升 uni-app x 指南）](https://doc.dcloud.net.cn/uni-app-x/uniapptox.html)。蒸汽模式版本迭代较快，使用前建议对照官方文档复核版本号。

## 核心特性

- **官方口径版本基线**：各平台 HBuilderX 最低版本、最低 OS、字节码/wgt 热更新/`compilerRuleVersion` 兼容规则。
- **对齐官方 14 步的分阶段工作流**：源端预改造 → 组合式改造 → 构造 uni-app x 工程 → 二次适配 → 原生插件/UTS → 脚本语言与模式切换 → 验收，每阶段给出可执行动作。
- **官方推荐的迁移顺序**：先在 VDOM 模式下完成选择器、样式隔离 2.0、原生 API、选项式四项预改造，再切蒸汽模式。
- **蒸汽模式行为变化清单**：布尔属性默认值翻转、list-view 复用规则、swiper 默认高度、样式隔离 2.0 等切完才暴露的坑。
- **高频坑速查表**：症状 → 原因 → 处理，便于 AI 快速定位。
- **实测边界坑**：来自真实项目迁移的 App 端兼容问题（渐变角度、gap、背景图、负 margin 等），标注需复验。
- **理性判断**：包含"何时不该迁移"的决策条件。

## 目录结构

```text
uniapp-to-uni-app-x-vapor/
├── SKILL.md                      # Skill 主文件（frontmatter + 工作流 + 硬约束 + 坑速查）
├── README.md                     # 本介绍文件（含安装指南）
└── references/
    ├── migration-checklist.md    # 迁移检查清单（按阶段逐项核对）
    └── vapor-pitfalls.md         # 官方变更细节 + 实测边界坑
```

## 安装

### Qoder（CN 版 / 国际版）

**方式一：界面上传（推荐）**

1. 把整个目录打包成 ZIP（注意压缩包根层就是 `SKILL.md`，不要多套一层目录）。
2. Qoder 中打开 **Extensions → Skills → Add Skills → Upload Skill**，选择该 ZIP（也支持 `.skill` 或单个 `SKILL.md` 文件；文件夹不能直接上传）。
3. 安装后在新任务的输入框输入 `/`，确认 `uniapp-to-uni-app-x-vapor` 出现在建议列表。

**方式二：手动放置目录**

把整个目录复制到用户级 Skill 目录，重启或刷新后生效：

```text
C:\Users\<用户名>\.qoder-cn\skills\uniapp-to-uni-app-x-vapor\SKILL.md
```

也可放到项目级目录 `.qoder/skills/`（仅当前项目可用），或跨 Agent 通用目录 `~/.agents/skills/`。

### Claude Code

**个人级（所有项目可用）**

```bash
# Windows (PowerShell)
New-Item -ItemType Directory -Force "$env:USERPROFILE\.claude\skills" | Out-Null
Copy-Item -Recurse .\uniapp-to-uni-app-x-vapor "$env:USERPROFILE\.claude\skills\"
```

```bash
# macOS / Linux
cp -r uniapp-to-uni-app-x-vapor ~/.claude/skills/
```

**项目级（随仓库共享给团队）**

```bash
mkdir -p .claude/skills
cp -r uniapp-to-uni-app-x-vapor .claude/skills/
```

Claude Code 会扫描 `SKILL.md` 的 frontmatter（`name` + `description`），任务匹配描述时自动加载，也可显式输入 `/uniapp-to-uni-app-x-vapor` 调用。

### Claude 桌面版 / Claude.ai（网页版）

1. 把目录打包成 ZIP（根层含 `SKILL.md`）。
2. 设置 → **Capabilities（功能）→ Skills → Upload skill** 上传 ZIP，开启开关。
3. 在对话中直接描述迁移任务即可触发，无需斜杠命令。

### 其他 Agent（Cursor / Codex / 通用 CLI）

没有原生 Skill 机制的 Agent，把本目录放进仓库（如 `skills/uniapp-to-uni-app-x-vapor/`），并在 `AGENTS.md`/`CLAUDE.md` 中加一行引用：

```markdown
- 处理 uni-app 迁移/蒸汽模式相关任务时，先阅读 skills/uniapp-to-uni-app-x-vapor/SKILL.md 并遵循其中工作流。
```

## 使用建议

- 评估阶段：直接让 Agent「按这个 skill 帮我评估迁移工作量」，它会走第 1 步盘点并给出分阶段计划。
- 执行阶段：结合 `references/migration-checklist.md` 逐阶段勾选验收。
- 排错阶段：让 Agent 对照「高频坑速查表」和 `references/vapor-pitfalls.md` 定位。

## License

MIT
