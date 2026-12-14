# uni-app to uni-app x (Vapor Mode) Agent Skill

[![Agent Skills](https://img.shields.io/badge/Agent%20Skills-Compatible-blue)](https://github.com)
[![uni-app x](https://img.shields.io/badge/uni--app%20x-Vapor%20Mode-green)]()
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)

---

## 中文介绍

### 简介
这是一个专门用于**将传统 uni-app 项目迁移到 uni-app x 蒸汽模式（Vapor Mode）**的 Agent Skill。它为 AI 编程助手（如 Claude Code、Cursor 等）提供标准化的迁移工作流、规则约束和检查清单，帮助开发者高效完成跨代升级，避免踩坑。

### 核心特性
- **分阶段工作流**：覆盖评估准备、代码改造、插件替换、蒸汽模式专项检查、验收全流程。
- **强约束规则**：内置 uni-app x 蒸汽模式关键限制（组合式 API、`<text>` 包裹、Flex 布局、Pinia、uts 插件等）。
- **踩坑防御**：针对 `getCurrentPages` 访问 `page.$vm`、`movable-view` 移除、Android 原生 API 限制等高频痛点给出替代方案。
- **按需加载**：主 `SKILL.md` 控制上下文体积，详细检查清单放在 `references/` 中按需读取。
- **实用建议**：包含“何时不该迁移”的理性判断，避免盲目重写。

### 适用场景
- 老项目升级评估与工作量拆解
- Vue 2 / 选项式 API 向 Vue 3 组合式 API 改造
- Vuex → Pinia 状态管理迁移
- `nativeplugins` 废弃后的 uts 插件替代方案
- 蒸汽模式样式/布局/API 兼容问题排查
- 逐页回归测试与验收清单核对

### 目录结构
```text
uniapp-to-uni-app-x-vapor/
├── SKILL.md                      # Skill 主文件（含 frontmatter 与工作流）
├── README.md                     # 本介绍文件
└── references/
    └── migration-checklist.md    # 详细迁移检查清单