---
name: uniapp-to-uni-app-x-vapor
description: |
  将传统 uni-app 或 uni-app x VDOM 模式项目迁移到 uni-app x 蒸汽模式（Vapor Mode）。
  适用于升级老项目、评估迁移工作量、解决迁移中的样式/组件/插件兼容问题、或从 VDOM 模式切蒸汽模式的场景。
  触发词：uni-app 迁移、uni-app x、蒸汽模式、Vapor、VUE3-VAPOR、uvue、uts 插件替换、VDOM 转蒸汽。
license: MIT
metadata:
  author: community
  version: "1.1"
  fact-check-date: 2026-12-14
  fact-check-source: https://doc.dcloud.net.cn/uni-app-x/app-vapor.html
---

# uni-app 迁移到 uni-app x 蒸汽模式

## 何时不该迁移

- 项目已进入平稳维护期且无新功能需求：冻结版本、仅关注新系统兼容性，可能比迁移更划算。
- 强依赖 `nativeplugins` 原生插件且插件市场无对应 uts 插件：先确认替代方案再立项。
- 目标设备是老旧工业/专用设备：蒸汽模式最低 OS 版本比 VDOM 模式高（Android 6.0+、iOS 15+、鸿蒙 API 20+/鸿蒙6.0+），先核对设备系统版本。
- 样式迁移是工作量被低估最多的部分：业务逻辑可批量改写，样式必须逐页回归。

## 版本与兼容性基线（官方口径）

| 平台 | 蒸汽模式所需 HBuilderX | 最低 OS |
| --- | --- | --- |
| 鸿蒙 | 5.0+ | API 20+（鸿蒙 6.0+） |
| iOS | 5.11+ | iOS 15+ |
| Android | 5.21+ | Android 6.0+（默认 target 36） |
| Web | 5.41+ | — |

- 小程序没有蒸汽模式概念；目前蒸汽模式编译到小程序/Web 时以 VDOM 模式运行。
- 视图层编译目标：机器码（编译慢）与字节码（HBuilderX 5.11+，性能低约 3%，正常情况用字节码）。Android/iOS 字节码 + HBuilderX 5.31+ 支持 wgt 热更新，**鸿蒙不支持 wgt 热更新**。
- `compilerRuleVersion` 校验字节码与基座兼容性：5.32+ 为 1，5.36+ 为 2。两端版本不一致时 wgt 安装失败，运行调试基座与云打包基座必须同版本。

## 核心约束（硬规则）

1. **仅支持组合式 API（`<script setup>`）**，选项式 API 全部改写；**不再支持 mixin**，拆为 composables。
2. **文字必须包裹在 `<text>` 组件中**，样式不再从父级继承。
3. **CSS 运行时只支持简单 class 选择器和分组选择器**，不支持复杂关系选择器。替代方案：BEM 命名（`.parent .child` → `.parent__child`）。scss 是编译时方案，仍可使用。
4. **样式隔离仅支持策略 2.0**：组件默认 `styleIsolation: isolated`，外部同名 class 默认不影响组件样式。需要时在 `defineOptions` 中改为 `app` 或 `app-and-page`。三方组件需核对其新版是否支持策略 2.0（官方 uni-ui x 支持）。
5. **状态管理从 Vuex 迁移到 Pinia**。
6. **`nativeplugins` 目录废弃**，仅支持 `uni_modules` 下的 uts 插件；不再支持 uts 兼容模式组件，仅支持 uts 标准模式（native-view）。
7. **Android 的 uvue 页面中不能直接调用原生 API，相关调用必须挪到 uts 插件中**——注意 `utsAndroid` 在 uvue 页面下同样不可用。
8. **条件编译只需一个条件：`// #ifdef VUE3-VAPOR`**（用于插件同时兼容 VDOM/蒸汽模式）。
9. 迁移是大型工程，**分阶段改造、分阶段验收，不要一次性全量切换**。

## 工作流

### 第 1 步：评估与决策

1. 盘点项目现状：Vue 2 还是 Vue 3、选项式占比、Vuex/Pinia、`nativeplugins` 依赖清单、uni-ui 版本、目标设备最低 OS。
2. 对照「何时不该迁移」判断是否立项；立项则按页面/模块拆分阶段，先做 1-2 个典型页面试点。

### 第 2 步：VDOM 模式下的预改造（官方推荐顺序，切蒸汽之前完成）

1. 把复杂关系选择器改写成简单 class/分组选择器，逐页确认渲染正常。
2. 在 manifest.json 打开样式隔离策略 2.0 并完成适配；三方组件核对是否支持策略 2.0。
3. 把 Android 原生 API 调用（含 `utsAndroid` 用法）挪进 uts 插件。
4. 把选项式代码批量翻译为组合式（无 `this`；确需实例时用 `getCurrentInstance()!.proxy!`）。
5. 废弃组件替换：早期 `uni-loading` → 内置 `loading` 组件；`uni-popup` → 内置 `page-container`。

### 第 3 步：代码层迁移

1. **Vuex → Pinia**。
2. **重构所有 `getCurrentPages()` 后访问 `page.$vm` 的代码**，改用 Pinia 或事件通信；否则切蒸汽后 `page.vm` 访问失败。
3. `getApp()` 返回 `UniApp` 对象，适配用法。
4. 地图组件：uni-app x 仅内置腾讯地图；高德用 `uni-amap`，百度在插件市场找 uts 插件。
5. `movable-view` 不再支持：用 `touchmove` + `UniElement.style.setProperty('transform', ...)` 替代。

### 第 4 步：组件专项检查（切蒸汽后行为变化点）

1. **布尔属性规范化**：scroll-view、swiper 等部分组件的布尔属性默认值从 true 改为 false，逐个核对。
2. **list-view 复用规则**：list-item 的 `v-for` 必须带 `:key`；仅 list-view 下第一个带 `:key` 的 v-for 支持复用；list-item 与 list-view 必须写在同一个 uvue 文件内（不要包成子组件）；不满足条件的 list-item 会被编译为普通 view。
3. **swiper**：默认高度 150px，需内容撑开用 `auto-height`；支持 `indicator-class`/`<template v-slot:indicator>` 自定义指示器。
4. 新增 `flatten` 拍平属性可用于 view/text/image，性能敏感节点可显式开启。
5. 老旧原生插件若不支持 target 36 会报错：升级插件，或在 manifest 中调低 Android target。

### 第 5 步：切换与验收

1. 在 manifest.json 可视化界面首页勾选**蒸汽模式**（源码视图中对应 `"uni-app-x": { "vapor": true }`，按需配置 `styleIsolationVersion: "2"`、`vapor-render-target` 等）。
2. 逐页回归：文字渲染、CSS 选择器与样式隔离、布尔属性、列表滚动（list-view 复用）、表单输入、原生插件调用。
3. **性能测试必须用 release 正式包**（Android 必须 release 包；鸿蒙可选 release 方式运行）。debug 运行模式性能不代表真实水平。
4. 涉及 wgt 热更新的项目：确认 HBuilderX ≥5.31（Android/iOS），并核对 `compilerRuleVersion` 与基座一致；鸿蒙无 wgt 热更新。

## 高频坑速查

| 症状 | 原因 | 处理 |
| --- | --- | --- |
| 组件样式被外部覆盖失效 / 或反过来不受页面样式影响 | 样式隔离策略 2.0 默认 isolated | defineOptions 中按需改 styleIsolation |
| 嵌套选择器（`.a .b`、伪元素）不生效 | 运行时只支持简单/分组选择器 | BEM 改名；scss 编译期嵌套可用 |
| scroll-view/swiper 行为突变 | 布尔属性默认值 true→false | 显式声明所需属性 |
| 长列表不复用、内存高 | list-item 缺 `:key` 或被包成子组件 | 按复用规则改写 |
| wgt 安装失败 | compilerRuleVersion 与基座不一致 | 基座与打包 HBuilderX 版本对齐 |
| wgt 更新鸿蒙无效 | 鸿蒙不支持 wgt 热更新 | 鸿蒙走整包更新 |
| Android 真机编译极慢 | 机器码模式 | 切字节码（5.11+） |
| `page.$vm` 取不到数据 | 蒸汽模式页面驱动改为 js | 改 Pinia/事件通信 |
| 旧插件 target 36 报错 | Android 默认 target 36 | 升级插件或调低 target |

## 提示

- 优先使用 DCloud 官方 AI 工具 **uni-agent**（内置 VDOM→蒸汽升级 skill），对 uni-app x 规则最熟悉。
- VDOM 模式下 uts 编写的页面可通过 uts2js 运行在蒸汽模式，不必强转 js。
- 详细逐项核对用 `references/migration-checklist.md`；坑位细节与实测边界见 `references/vapor-pitfalls.md`。
