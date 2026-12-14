# 迁移检查清单

## 项目配置
- [ ] 新建 uni-app x 蒸汽模式项目
- [ ] 保留原 appid 和包名
- [ ] manifest.json 中存在 `"uni-app-x": {}` 节点
- [ ] 可视化界面已勾选蒸汽模式

## 代码层
- [ ] 所有页面改为 `<script setup>` 组合式 API
- [ ] Vuex 已替换为 Pinia
- [ ] `getCurrentPages()` 中 `page.$vm` 访问已重构
- [ ] 所有文字包裹在 `<text>` 中
- [ ] 布局仅使用 Flex，单位仅用 px/rpx/%
- [ ] 复杂选择器和伪元素已处理
- [ ] `getApp()` 返回值适配
- [ ] 地图组件已替换为对应方案
- [ ] `movable-view` 已替换为 transform 方案

## 插件与生态
- [ ] nativeplugins 已全部移除
- [ ] 所需原生能力已找到 uts 插件替代
- [ ] uni-ui 已升级到蒸汽模式兼容版本
- [ ] uni_modules 相关库已升级

## 蒸汽模式专项
- [ ] Android 原生 API 调用已挪至 uts 插件
- [ ] mixin 已拆解为 composables
- [ ] 最低系统版本已核对（Android 6+/iOS 15+/鸿蒙 API 20+）
- [ ] 条件编译使用 `VUE3-VAPOR`

## 验收
- [ ] 逐页回归：文字渲染正常
- [ ] 逐页回归：Flex 布局正常
- [ ] 逐页回归：列表滚动流畅
- [ ] 逐页回归：表单输入正常
- [ ] 逐页回归：原生插件调用正常