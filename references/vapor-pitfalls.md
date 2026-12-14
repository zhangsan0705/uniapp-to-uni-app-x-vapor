# 蒸汽模式坑位细节与实测边界

## 官方变更细节（doc.dcloud.net.cn/uni-app-x/app-vapor.html，核验于 2026-12-14）

### CSS

- 运行时不支持复杂关系选择器，只支持简单 class 选择器和分组选择器。BEM 命名替代层级表达；scss 为编译时方案不受影响。
- 样式隔离仅支持策略 2.0。组件默认 `isolated`：页面和全局 css 的同名 class 默认都不能影响组件样式。在 `<script setup>` 的 `defineOptions` 中可改为 `app` 或 `app-and-page`。

### 组件

- 布尔属性规范化：scroll-view、swiper 等部分组件布尔属性默认值从 true 改为 false。
- list-view：
  - 支持 vue 实例与 DOM 全面复用，无需再手写复用/分批加载模板。
  - list-item 的 `v-for` 必须有 `:key`，否则无法复用。
  - 仅 list-view 下第一个带 `:key` 的 list-item v-for 支持复用；第 2 组起不复用。
  - list-item 与 list-view 必须在同一个 uvue 文件内，不能包成子组件。
  - 不满足复用条件的 list-item 会被编译为普通 view。
  - 横向滚动与 list-item 的 margin 有限制，见官方 list-view 文档「蒸汽模式 list-view 调整及注意事项」。
- swiper：默认高度 150px；`auto-height` 撑开；`indicator-class`/`indicator-active-class` 或 `v-slot:indicator` 自定义指示器；swiper-item 的 position 固定为 absolute。
- view/text/image 新增 `flatten` 拍平属性。
- 不再支持 uts 兼容模式组件，仅 uts 标准模式（native-view）。

### 脚本与原生

- 蒸汽模式页面驱动从 uts 改为 js 引擎；VDOM 模式的 uts 页面可通过 uts2js 跑在蒸汽模式。
- Android uvue 页面不能直接调用原生 API，`utsAndroid` 在 uvue 页面下也不可用，需挪到 uts 插件。
- Android 原生插件通信走 codegen（HBuilderX 5.25+），无序列化。
- arraybuffer 跨语言共享内存，高频原生数据（如蓝牙）可直接读取。

### 编译与热更新

- 字节码需 HBuilderX 5.11+，性能比机器码低约 3%，编译大幅提速；正常项目用字节码。
- wgt 热更新：Android/iOS 字节码 + HBuilderX 5.31+ 支持；**鸿蒙不支持**。
- `compilerRuleVersion`：5.32+ 为 1，5.36+ 为 2；与基座不一致时 `uni.installWgt` 校验失败。运行调试基座与云打包基座需同为 5.36（字节码规则 2 时）。
- Android 蒸汽默认 target 36，老插件不支持时报错，可升级插件或调低 target。
- 性能验证必须 release 包；反复差量编译可能打断鸿蒙 deveco Build（`ninja: error: failed recompaction: Permission denied` 时重跑一次）。

## 实测边界坑（来自真实项目 uni-app x 迁移经验，蒸汽模式下需逐条复验）

- 后代/子代选择器在 App 端实际失效（与官方"运行时仅简单选择器"一致），样式要落到具体 class。
- `linear-gradient` 带 `deg` 角度的写法在 App 端有兼容问题，改用方向关键字（to right 等）或复验。
- `gap` 在部分端不支持，间距用 margin/padding 显式写。
- `background-image` 本地背景图在 App 端有兼容限制，用 image 组件绝对定位铺底替代。
- scroll-x 相关旧写法废弃，横向滚动按新组件属性写。
- scroll-view 内子元素负 margin 可能被裁剪，改用 padding 布局。
- `<script setup lang="ts">` 中可选 props 组件需 `withDefaults(defineProps<...>(), {...})` 给默认值，否则运行时取值异常。
