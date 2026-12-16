# 迁移检查清单

> 按官方 14 步升级指南分阶段核对；每一步建议单独起一个会话。

## 阶段 1 · 决策与准备
- [ ] 已对照「何时不该迁移」确认立项合理
- [ ] 目标设备最低 OS 核对通过（Android 6+/iOS 15+/鸿蒙 API 20+）
- [ ] HBuilderX 版本满足：鸿蒙 5.0+/iOS 5.11+/Android 5.21+/Web 5.41+
- [ ] `nativeplugins` 依赖清单已列出，且逐项找到 uts 插件替代方案
- [ ] 迁移按页面/模块分阶段，先有 1-2 个试点页
- [ ] 已保留原始行为与数据基线（源端自动化测试可回放）

## 阶段 2 · 源端预改造（仍在 uni-app 下验证）
- [ ] 布局已全部改为 flex，不使用 block / grid（nvue 可跳过）
- [ ] 所有文字包裹在 `<text>` 中，样式不依赖父级继承
- [ ] 复杂关系选择器已改为简单 class/分组选择器（BEM）
- [ ] 布局单位统一为 px / rpx / %（line-height 可用 em）
- [ ] 不支持的 @rule、伪元素字体图标（改 unicode 直显）、css 方法与属性值已处理

## 阶段 3 · 组合式改造（仍在源端验证）
- [ ] 选项式代码已改写为 `<script setup>` 组合式
- [ ] Vuex 已替换为 Pinia；`mixin` 已拆为 composable
- [ ] 确需实例处改用 `getCurrentInstance()!.proxy!`（无 `this`）
- [ ] `getCurrentPages()` 中 `page.$vm` 访问已重构（改 Pinia/事件通信）
- [ ] 页面生命周期已改名：`onShow/onHide → onPageShow/onPageHide`；`beforeUnmount/mounted/unmounted → onBeforeUnmount/onMounted/onUnmounted`；`created → <script setup>` 顶层
- [ ] 未显式 `import` uni 生命周期与常用 vue API；未从 `'vue'` 导入 `onShow` 等
- [ ] `uniCloud.mixinDatacom` 已改用 `useDatacom`（HBuilderX 5.32+ 且已关联服务空间）

## 阶段 4 · 构造 uni-app x 工程
- [ ] 已新建 uni-app x 工程并选择蒸汽模式
- [ ] manifest 已按新规范重填；三方 SDK key / 云端证书按前提复用
- [ ] 页面/组件/uni_modules/静态资源已复制；未带 `nativeplugins`
- [ ] `vue`/`nvue` 页面组件已重命名为 `uvue`
- [ ] `pages.json` 已迁移（无 plus；新页面 style / tabbar 属性已核对）
- [ ] `index.html`/`main.js`/`app.vue` 内容已迁入对应新文件
- [ ] `App.uvue`：已实现 `onLastPageBackPress`；隐私协议已改 `dialogPage` + 自建 uvue 页面
- [ ] 已先运行到 Web / 微信小程序验证

## 阶段 5 · uni-app x 二次适配
- [ ] CSS 样式重置（css reset）已在 uni-app x 环境处理
- [ ] 样式隔离策略 2.0 已适配；三方组件已核对支持策略 2.0
- [ ] 控制台 css 告警已逐条处理
- [ ] 暗黑模式已按 theme-change 文档适配
- [ ] `getApp()` 用法已适配；全局方法改 `getApp().vm?.methodName()`
- [ ] plus / subNVue / `app-plus` 已替换或改写
- [ ] 内置组件已替换（list→list-view、sticky→sticky-header/section、video flv→live-player、map、movable-view→transform 等）
- [ ] 前端库已升级或替换（uni ui→uni-ui x；其它组件库确认有无 uni-app x 版）
- [ ] wxs / renderjs 已改用 UNIElement API

## 阶段 6 · 原生插件与 UTS
- [ ] App 原生插件输入输出已先 mock，并通过前面步骤验证
- [ ] 组件库样式隔离 2.0 支持已核对
- [ ] App 原生插件已替换为 uts 插件或重写；优先用内置 API
- [ ] uts 组件均为标准模式（native-view），无兼容模式组件
- [ ] iOS / 鸿蒙已继续验证；已核对插件对「每页一 activity」差异的适配

## 阶段 7 · 脚本语言与模式切换
- [ ] uts/js/ts 差异已处理（推荐直接用 HBuilderX 5.31+ 跳过）
- [ ] manifest.json 可视化界面已勾选蒸汽模式（`"uni-app-x": {"vapor": true}`）
- [ ] `styleIsolationVersion: "2"` 已配置
- [ ] 视图层编译目标已选（字节码，HBuilderX 5.11+）
- [ ] 条件编译使用 `VUE3-VAPOR`
- [ ] 打开蒸汽模式后已立即编译首个目标平台

## 阶段 8 · 验收与发布
- [ ] 逐页回归：文字渲染正常
- [ ] 逐页回归：样式隔离与选择器渲染正常
- [ ] 逐页回归：列表滚动流畅（list-view 复用生效）
- [ ] 逐页回归：表单输入正常
- [ ] 逐页回归：原生插件调用正常
- [ ] 逐页回归：路由与返回正常
- [ ] 性能测试使用 release 正式包（Android 必须 release）
- [ ] wgt 热更新：HBuilderX ≥5.31（Android/iOS）；鸿蒙走整包
- [ ] `compilerRuleVersion` 与基座一致（5.32+→1，5.36+→2）
- [ ] 老旧原生插件 target 36 兼容性已核对
