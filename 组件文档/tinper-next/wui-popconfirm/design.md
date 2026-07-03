---
tags:
  - TinperNext
  - popconfirm组件
---
## 用途

目标元素的操作需要用户进一步的确认时，在目标元素附近弹出浮层提示，询问用户。与模态框相比，气泡对话框的交互形式更轻量。一般只用于简单的信息确认或选择

## 构成


<img src="https://iuap-aiplatform-picdoc.oss-cn-beijing.aliyuncs.com/help/yondesign/imgs/1629655411769_01@2x.png" width = "354"/>

1. 容器
2. 描述
3. 操作：必须存在“确认”和“取消”两个操作，保证逻辑的完整性，按钮文案可根据场景自定义

## 元素布局

根据触发器位置等，气泡弹窗有上、下、左、右四个弹出方向可供选择



<img src="https://iuap-aiplatform-picdoc.oss-cn-beijing.aliyuncs.com/help/yondesign/imgs/1629655473622_02@2x.png" width = "968"/>

## 交互说明

1. 出现：点击控件（click）出现
2. 消失：
	a）点击页面其他区域，气泡消失，无任何数据交付
	b）点击任意操作按钮，气泡消失，页面内开始发送请求








