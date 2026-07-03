---
tags:
  - TinperNext
  - timepicker组件
---
## 用途

当用户需要输入一个时间，可以点击输入框，在弹出的时间选择面板上操作。时间选择面板仅支持 24 小时制。

## 构成


<img src="https://iuap-aiplatform-picdoc.oss-cn-beijing.aliyuncs.com/help/yondesign/imgs/1629718690804_01@2x.png" width = "510"/>

1. 触发器：触发时间选择面板、显示已选时间
2. 时间选择面板：不同单位的时间以列区分，各列可独立滚动与选择
3. 当前已选时间
4. 时间备选项

## 元素布局

<img src="https://iuap-aiplatform-picdoc.oss-cn-beijing.aliyuncs.com/help/yondesign/imgs/1629718902156_02@2x.png" width = "487"/>

## 交互说明

1. 所有时间选项都有：默认（normal）、悬停（Hover）、选中（active）
触发器有：默认（normal）、悬停（Hover）、激活（active）、禁用（disabled），各状态效果同输入框。其中激活态展开时间选择面板

<img src="https://iuap-aiplatform-picdoc.oss-cn-beijing.aliyuncs.com/help/yondesign/imgs/1629719033413_03@2x.png" width = "280"/>


2. 时间面板展开：点击触发器展开
3. 时间面板收起：有两种方式收起，同时将收起时的时间值返回触发器
	a）点击触发器收起时间面板
	b）点击时间面板范围外的页面
3. 选择时间：点击时间面板中的时间进行选择，每个时间单位的时刻分别选择与提交，触发器内实时显示已选中时间
4. 清除时间：有两种方式清除时间
	a）点击触发器中的清除按钮
	b）在触发器中，使用键盘手动清除时间
5. 遵循表单的验证规则来为用户提供错误反馈

