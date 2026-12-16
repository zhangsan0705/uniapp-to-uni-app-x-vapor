---
name: uniapp-to-uni-app-x-vapor
description: |
  将传统 uni-app（Vue2 / Vue3）或 uni-app x VDOM 模式项目迁移到 uni-app x 蒸汽模式（Vapor Mode）。
  适用于升级老项目、评估迁移工作量、执行分阶段迁移、解决迁移中的样式 / 组件 / 插件 / 生命周期 / 类型兼容问题，或从 VDOM 模式切蒸汽模式的场景。
  触发词：uni-app 迁移、uni-app 转 uni-app x、蒸汽模式、Vapor、VUE3-VAPOR、uvue、uts 插件替换、VDOM 转蒸汽、组合式改造、样式隔离 2.0。
license: MIT
metadata:
  author: community
  version: "1.2"
  fact-check-date: 2026-12-16
  fact-check-source: https://doc.dcloud.net.cn/uni-app-x/app-vapor.html ; https://doc.dcloud.net.cn/uni-app-x/uniapptox.html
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
| Web | 5.41+（当前编译到 Web 仍以 VDOM 运行） | — |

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
9. 迁移是大型工程，**分阶段改造、分阶段验收，不要一次性全量切换**；建议每一步单独起一个会话，需要交接的结论写进 md。
10. **页面生命周期改名**：选项式 `onShow`/`onHide` → 组合式 `onPageShow`/`onPageHide`；`beforeUnmount`/`mounted`/`unmounted` → `onBeforeUnmount`/`onMounted`/`onUnmounted`；`created` 的逻辑放到 `<script setup>` 顶层直接执行。
11. **生命周期与常用 Vue API 自动引入**，不要显式 `import`；尤其不要把 uni 生命周期（如 `onShow`）从 `'vue'` 导入。
12. **数值 / 布尔 / 对象 / 数组型属性一律用绑定**（`:prop="值"`），不要用静态字符串，否则原生层会类型转换失败。
13. **`App.uvue` 两个变化**：应用退出改用 `onLastPageBackPress` 生命周期控制；uni-app x 不提供原生隐私弹框，需自建 uvue 页面并通过 `dialogPage` 弹出。

## 迁移工作流（对齐官方 14 步升级指南）

### 阶段 1：评估与决策

1. 盘点项目现状：Vue 2 还是 Vue 3、选项式占比、Vuex/Pinia、`nativeplugins` 依赖清单、uni-ui 版本、目标设备最低 OS。
2. 对照「何时不该迁移」判断是否立项；立项则按页面/模块拆分阶段，先做 1-2 个典型页面试点，改动前保留原始行为与数据基线。

### 阶段 2：源端预改造（仍在 uni-app 下验证，对应官方第 1~3 步）

1. **布局改 flex**：全部改用 flex 布局，不用 block / grid（已是 nvue 可跳过），做完先在 uni-app 下验证。
2. **文字层级**：文字严格包裹在 `<text>` 中，样式不从父级继承（web 的文字继承特性在 uni-app x 失效）。
3. **收敛 CSS**：复杂关系选择器改简单 class 写法；单位只用 px / rpx / %（line-height 可用 em）；去掉不支持的 @rule、伪元素字体图标改 unicode 直显、去掉不支持的 css 方法与属性值。

### 阶段 3：组合式改造（仍在源端验证，对应官方第 4 步）

1. **选项式 → 组合式**（蒸汽模式不支持选项式，Vue 官方限制）。
2. **Vuex → Pinia**；去掉 `mixin`（拆为 composable）。
3. **无 `this`**：确需实例时用 `getCurrentInstance()!.proxy!`。
4. **重构 `getCurrentPages()` 后访问 `page.$vm` 的代码**，改用 Pinia 或事件通信；否则切蒸汽后 `page.vm` 访问失败。
5. **生命周期改名**：`onShow`/`onHide` → `onPageShow`/`onPageHide`；`beforeUnmount`/`mounted`/`unmounted` → `onBeforeUnmount`/`onMounted`/`onUnmounted`；`created` → `<script setup>` 顶层。不要显式 import 这些生命周期。
6. **uniCloud.mixinDatacom → 组合式 API**：`const props = defineProps({ ...uniCloud.datacomProps })` 展开内置 props，`const datacom = uniCloud.useDatacom(props)` 创建实例，调 `datacom.easyGet({})`，模板改用 `datacom.resData`/`datacom.loading`/`datacom.errorMessage`（模板中不用 `.value`）。注意 `uniCloud.useDatacom` 需 HBuilderX 5.32+ 且项目已关联服务空间。

### 阶段 4：构造 uni-app x 工程（对应官方第 5 步）

1. 新建 uni-app x 工程并选择蒸汽模式；可沿用原 appid / 包名（在 manifest 源码视图改）。
2. 按新规范重填 manifest；三方 SDK key 在包名 / 签名不变时可复用；云端证书在 appid / 账户不变时可复用。
3. 把页面、组件、uni_modules、静态资源复制过来；**不要带 `nativeplugins`**；原插件需换新或先 mock。
4. 所有 `vue` / `nvue` 页面组件批量重命名为 `uvue`。
5. `pages.json` 可直接沿用（结构一致，但不再支持 plus，多了新的页面 style / tabbar 属性）。
6. 把 `index.html`（站点图标、PWA 设置）、`main.js`（全局方法）、`app.vue` 的内容挑选复制到新工程对应文件（`App.uvue`）。
7. 处理 `App.uvue` 两个变化：应用退出用 `onLastPageBackPress`；隐私协议自建 uvue 页面 + `dialogPage`（参考 hello uni-app x 的 `App.uvue onLaunch` 中 `uni.getPrivacySetting`）。
8. 若曾有 web / 微信小程序，先运行到 uni-app x 的 Web 与微信小程序验证，注意其 web / 小程序开发注意事项。

### 阶段 5：uni-app x 环境二次适配（对应官方第 6~11 步）

1. **再次适配 CSS**：样式重置、样式隔离 2.0（uni-app 下不存在，需重做），并核对阶段 2 的遗漏；读控制台 css 告警逐条改简单实现。
2. **暗黑模式**：按 uni-app x 的 theme-change 文档适配（与 uni-app 有差异）。
3. **UniApp 对象重构**：`getApp()` 返回 `UniApp` 对象，Vue 实例经 `vm` 提供；`App.uvue` 全局方法调用改为 `getApp().vm?.methodName()`（ts 需 `?`，js 去掉 `?`）；`globalData` 仍走 `getApp().globalData`。
4. **去掉 plus**：代码里的 plus 按「plus 替代」指南迁移；pages.json 里的 plus 改用 uni-ui x 的 `uni-nav-bar` / `uni-tab-bar`；`subNVue` 改 `dialogPage`；`app-plus` 条件编译建议改为 `app`（也支持独立的 `app-android`/`app-ios`/`app-harmony`）。
5. **内置组件替换**：nvue 的 list / recycle-list → `list-view`、waterfall → `waterflow`、cell → `list-item`/`flow-item`、barcode → `camera`（`mode="scanCode"`）、refresh → uni-ui x 的 `uni-refresh-box`；vue 页面用 v-for 构造的长列表（原 scroll-view）→ `list-view` 并在 `list-item` 上 v-for；css sticky → `sticky-header`/`sticky-section`；video 的 flv / rtmp / rtsp → `live-player`；canvas 仅支持微信新版（W3C 对齐）规范；map 仅内置腾讯地图（高德用 `uni-amap`、百度在插件市场找）；`movable-view` 不再支持，改用 `touchmove` + `UniElement.style.setProperty('transform', ...)`（兼容小程序）。
6. **升级或替换前端库**：uni ui → uni-ui x；其他组件库确认作者是否提供 uni-app x 版，否则用 uni-ui x 重构；uni_modules 升级到支持蒸汽模式的最新版（uni-id-pages-x、uni-pay-x、uni-starter-x、升级中心等）。
7. **wxs / renderjs → UNIElement API**（含 moveable 拖动场景）；App 平台不再支持 wxs / renderjs。

### 阶段 6：原生插件与 UTS（对应官方第 12~13 步）

1. **先 mock** 掉 App 原生插件（非 uts）的输入输出，验证前面步骤；同时核对组件库是否适配样式隔离 2.0。
2. **替换 App 原生插件与 uts 兼容模式组件**：uts API 插件可在 uni-app x 下直接复用；App 原生插件需在插件市场找 uts 替代或重写；优先用更丰富的内置 API（如内置扫码）；uts 兼容模式组件不能跑蒸汽模式，需换 uts 标准模式（native-view）组件。
3. 完成后在 iOS 与鸿蒙上继续验证。注意 uni-app 的 Android 整个应用只有一个 activity、每个 page 是 view，而 uni-app x 的 Android 每个页面是一个 activity，部分 uts 插件未区分该差异。

### 阶段 7：脚本语言与模式切换（对应官方第 14 步 + 切换）

1. **uts / js / ts 差异**：HBuilderX 5.31 以前蒸汽模式统一按 uts2js 编译，script 的 `lang` 需置空、外部文件后缀需为 uts；5.31+ 支持独立设置 uts / js / ts，推荐直接用 5.31+ 跳过此步。
2. **开启蒸汽模式**：manifest.json 可视化界面首页勾选蒸汽模式（源码视图对应 `"uni-app-x": { "vapor": true }`），按需配置 `styleIsolationVersion: "2"` 与视图层编译目标；不要照搬普通 Vue Vapor 教程去改 `main.uts`。随后立即编译首个目标平台。

### 阶段 8：验收与发布

1. 逐页回归：文字渲染、CSS 选择器与样式隔离、布尔属性、列表滚动（list-view 复用）、表单输入、原生插件调用、路由与返回。
2. **性能测试必须用 release 正式包**（Android 必须 release 包；鸿蒙可选 release 方式运行），debug 运行模式性能不代表真实水平。
3. 涉及 wgt 热更新：确认 HBuilderX ≥5.31（Android/iOS），核对 `compilerRuleVersion` 与基座一致；鸿蒙无 wgt 热更新，走整包更新。

## 高频坑速查

| 症状 | 原因 | 处理 |
| --- | --- | --- |
| 控制台 `Unhandled error during execution of async component loader` + `does not provide an export named 'onShow'` | 组合式中把 uni 生命周期从 `'vue'` 导入（vue 无此导出） | 页面生命周期改用 `onPageShow`/`onPageHide`，且不要显式 import（会自动引入） |
| 原生崩溃 `ClassCastException: java.lang.String cannot be cast to java.lang.Number`，伴随 `Invalid prop: type check failed` | 静态字符串传给 Number 型属性（如 `cursor-spacing="35"`） | 数值/布尔/对象/数组属性一律用 `:prop="值"` 绑定 |
| 选项式 `onShow`/`onHide` 切组合式后不触发 | 组合式生命周期名不同 | 改为 `onPageShow`/`onPageHide` |
| 组件样式被外部覆盖失效 / 或反过来不受页面样式影响 | 样式隔离策略 2.0 默认 isolated | defineOptions 中按需改 styleIsolation |
| 嵌套选择器（`.a .b`、伪元素）不生效 | 运行时只支持简单/分组选择器 | BEM 改名；scss 编译期嵌套可用 |
| scroll-view/swiper 行为突变 | 布尔属性默认值 true→false | 显式声明所需属性 |
| 长列表不复用、内存高 | list-item 缺 `:key` 或被包成子组件 | 按复用规则改写 |
| Android 页面里调用原生 API 报错 | 蒸汽逻辑层为 JS | 挪到 uts 插件（`utsAndroid` 也不可用） |
| uts 插件在 Android 行为异常 | uni-app 单 activity / uni-app x 每页一 activity | 插件区分页面 activity |
| wgt 安装失败 | compilerRuleVersion 与基座不一致 | 基座与打包 HBuilderX 版本对齐 |
| wgt 更新鸿蒙无效 | 鸿蒙不支持 wgt 热更新 | 鸿蒙走整包更新 |
| Android 真机编译极慢 | 机器码模式 | 切字节码（5.11+） |
| `page.$vm` 取不到数据 | 蒸汽模式页面驱动改为 js | 改 Pinia/事件通信 |
| 旧插件 target 36 报错 | Android 默认 target 36 | 升级插件或调低 target |

## 分会话执行建议

整个升级过程不可能在一个会话内完成。官方指南的十几个步骤，每一步都建议新起一个会话；需要传给下一个会话的内容，先让 AI 总结成 md，下一会话按需读取。建议先在源端补齐可回放的自动化测试，改造 uni-app x 时继续复用这些测试，可极大提升效率。

## 提示

- 优先使用 DCloud 官方 AI 工具 **uni-agent**（内置 VDOM→蒸汽升级 skill），对 uni-app x 规则最熟悉。
- VDOM 模式下 uts 编写的页面可通过 uts2js 运行在蒸汽模式，不必强转 js。
- 详细逐项核对用 `references/migration-checklist.md`；坑位细节与实测边界见 `references/vapor-pitfalls.md`。
