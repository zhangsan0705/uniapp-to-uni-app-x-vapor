---
name: uniapp-to-uni-app-x-vapor
description: |
  将传统 uni-app 项目迁移到 uni-app x 蒸汽模式（Vapor Mode）。适用于需要升级老项目、解决迁移中的样式/状态管理/插件兼容问题、或评估迁移工作量的场景。
  触发词：uni-app 迁移、uni-app x、蒸汽模式、Vapor、VUE3-VAPOR、uni-app 升级、uvue、uts 插件替换。
license: MIT
compatibility: Requires HBuilderX 5.21+ (Android) / 5.11+ (iOS) / 5.0+ (鸿蒙) for Vapor Mode
metadata:
  author: community
  version: "1.0"
---

# uni-app 迁移到 uni-app x 蒸汽模式

## 核心原则

- **蒸汽模式仅支持 Vue 3 组合式 API（`<script setup>`）**，选项式 API 必须全部改写[citation:8]。
- **文字必须包裹在 `<text>` 组件中**，样式不再从父级继承[citation:3]。
- **布局只用 Flex**，`block`、`grid` 不可用；单位只用 `px`、`rpx`、`%`[citation:3][citation:12]。
- **状态管理从 Vuex 迁移到 Pinia**[citation:3][citation:12]。
- **`nativeplugins` 目录废弃**，仅支持 `uni_modules` 下的 uts 插件[citation:3][citation:7]。
- **迁移是大型工程**，建议分阶段改造、分阶段验收，不要一次性全量切换[citation:12]。

## 工作流

### 第 1 步：评估与准备

1. 确认项目当前状态：Vue 2 还是 Vue 3、是否使用选项式 API、是否依赖 `nativeplugins`、是否使用 `uni-ui`。
2. 在 HBuilderX 中新建一个 **uni-app x 项目**，选择**蒸汽模式**。保留原项目的 `appid` 和包名，在 `manifest.json` 源码视图中改回原 `appid`[citation:3]。
3. 检查 `manifest.json` 中是否出现 `"uni-app-x": {}` 节点，这是项目类型标记[citation:7]。

### 第 2 步：代码层迁移（按优先级）

1. **Vue 2 → Vue 3 组合式**：将选项式 `data`/`methods`/`computed` 改写为 `<script setup>`。组合式中没有 `this`，改用 `getCurrentInstance()!.proxy!`[citation:3]。
2. **状态管理**：Vuex 替换为 Pinia。检查所有 `getCurrentPages()` 获取 `page.$vm` 访问其他页面数据的代码，改用 Pinia 或事件通信重构[citation:3]。
3. **样式改造**：
   - 所有文字包裹 `<text>`，移除对父级样式继承的依赖[citation:3]。
   - 复杂选择器、伪元素（App 端不支持）改用简单 class 或 unicode 直显字体图标[citation:3]。
   - 单位统一为 `px`/`rpx`/`%`。
4. **API 调整**：
   - `getApp()` 返回 `UniApp` 对象[citation:3]。
   - 地图组件：uni-app x 仅内置腾讯地图，高德需用 `uni-amap`，百度需搜插件市场[citation:3]。
   - `movable-view` 不再支持，用 `touchmove` + `UniElement.style.setProperty('transform', ...)` 替代[citation:3]。

### 第 3 步：插件与生态替换

1. **原生插件**：`nativeplugins` 目录不迁移。在插件市场寻找同款 **uts 插件**替代；没有则用 uni-agent 或手动封装 uts 原生插件[citation:3]。
2. **uni-ui**：升级到支持蒸汽模式的版本（参考官方 uni-ui x 文档）[citation:3]。
3. **uni_modules**：`uni-id-pages-x`、`uni-pay-x`、`uni-starter-x` 等升级到支持蒸汽模式的最新版[citation:3]。

### 第 4 步：蒸汽模式专项检查

1. **Android 限制**：uvue 页面中不能直接调用原生 API，相关调用必须挪到 uts 插件中（如 `utsAndroid`）[citation:9]。
2. **mixin 不再支持**：将 mixin 逻辑拆解为组合式函数（composables）[citation:9]。
3. **最低系统版本**：Android 6.0+、iOS 15+、鸿蒙 API 20+（鸿蒙 6.0+）。如面向老旧工业设备，需核对兼容性[citation:9]。
4. **条件编译**：蒸汽模式使用 `// #ifdef VUE3-VAPOR` 作为条件[citation:8]。

### 第 5 步：切换与验收

1. 在 `manifest.json` 可视化界面中勾选**蒸汽模式**[citation:8]。
2. 逐页回归测试，重点关注：文字渲染、Flex 布局、列表滚动、表单输入、原生插件调用。
3. 检查 `getCurrentPages()` 相关代码是否已全部重构，避免 `page.vm` 访问失败[citation:3]。

## 约束

- **绝不**在蒸汽模式下使用选项式 API 或 Vue 2 语法。
- **绝不**将文字直接放在 `view` 中而不包裹 `<text>`。
- **绝不**在 uvue 页面中直接调用 Android 原生 API。
- **绝不**一次性全量切换，必须分页面/分模块验收。
- **绝不**忽略最低系统版本要求，面向老旧设备时需先评估。

## 提示

- 如果项目已进入平稳维护期且无新功能需求，**冻结版本、仅关注新系统兼容性**可能比强行迁移更划算[citation:12]。
- 迁移过程中优先使用 DCloud 官方 AI 工具 **uni-agent**，它对 uni-app x 的规则最熟悉[citation:3]。
- 样式迁移是最容易被低估的工作量：业务逻辑可批量改写，但样式必须逐页回归[citation:12]。
- 详细迁移检查清单见 `references/migration-checklist.md`。