# 迁移检查清单

## 决策与准备
- [ ] 已对照「何时不该迁移」确认立项合理
- [ ] 目标设备最低 OS 核对通过（Android 6+/iOS 15+/鸿蒙 API 20+）
- [ ] HBuilderX 版本满足：鸿蒙 5.0+/iOS 5.11+/Android 5.21+/Web 5.41+
- [ ] `nativeplugins` 依赖清单已列出，且逐项找到 uts 插件替代方案
- [ ] 迁移按页面/模块分阶段，先有 1-2 个试点页

## VDOM 模式预改造（切蒸汽前）
- [ ] 复杂关系选择器已改为简单 class/分组选择器（BEM）
- [ ] 样式隔离策略 2.0 已开启并适配；三方组件已核对支持策略 2.0
- [ ] Android 原生 API 调用（含 utsAndroid）已挪入 uts 插件
- [ ] 选项式代码已改写为 `<script setup>` 组合式
- [ ] 废弃组件已替换：uni-loading→loading、uni-popup→page-container

## 代码层
- [ ] Vuex 已替换为 Pinia
- [ ] `getCurrentPages()` 中 `page.$vm` 访问已重构
- [ ] `getApp()` 返回值适配（UniApp 对象）
- [ ] 所有文字包裹在 `<text>` 中
- [ ] 布局单位统一为 px/rpx/%
- [ ] 地图组件已替换（腾讯内置 / uni-amap / 百度 uts 插件）
- [ ] `movable-view` 已替换为 touchmove + transform 方案

## 组件专项（蒸汽模式行为变化）
- [ ] scroll-view/swiper 等布尔属性默认值（true→false）已逐个核对
- [ ] list-view 复用规则满足：`:key` 存在、list-item 与 list-view 同文件、仅第一组 v-for 复用
- [ ] swiper 默认高度 150px 已处理（auto-height）
- [ ] uts 组件均为标准模式（native-view）

## 项目配置
- [ ] manifest.json 可视化界面已勾选蒸汽模式（`"uni-app-x": {"vapor": true}`）
- [ ] `styleIsolationVersion: "2"` 已配置
- [ ] 视图层编译目标已选（字节码，HBuilderX 5.11+）
- [ ] 条件编译使用 `VUE3-VAPOR`

## 发布与热更新
- [ ] wgt 热更新：HBuilderX ≥5.31（Android/iOS）；鸿蒙走整包
- [ ] `compilerRuleVersion` 与基座一致（5.32+→1，5.36+→2）
- [ ] 老旧原生插件 target 36 兼容性已核对

## 验收
- [ ] 逐页回归：文字渲染正常
- [ ] 逐页回归：样式隔离与选择器渲染正常
- [ ] 逐页回归：列表滚动流畅（list-view 复用生效）
- [ ] 逐页回归：表单输入正常
- [ ] 逐页回归：原生插件调用正常
- [ ] 性能测试使用 release 正式包（Android 必须 release）
