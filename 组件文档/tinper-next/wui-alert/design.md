---
tags:
  - TinperNext
  - alert组件
---
# 一、使用场景
#### 以下场景使用
◇ 当某个页面需要向用户显示警告的信息时；<br>
◇ 在页面中以挤占形态始终展现，不会自动消失，用户可以点击关闭。
<br>

#### 相似组件
| 组件名称  |  何时使用 |
| ------------ | ------------ |
| [通知](https://yondesign.yonyou.com/website/#/detail/component/wui-notification/other "通知")  | 需要提醒用户来自系统的消息，且不打断用户；带有解释描述的提醒内容；需要用户进行相关交互时；  |
| [消息提醒](https://yondesign.yonyou.com/website/#/detail/component/wui-message/other "消息提醒")  | 在完成某个独立页面的；在一个操作区域或一系列操作完成之后的总体反馈来某个操作点之后的反馈；  |<br>
<br>
<br>


# 二、样式规则
## 2.1、布局结构
### 2.1.1、布局
布局 ：可放于“页面、对话框、抽屉、弹窗”等多种容器中，一般展示在容器顶部。<br>
![](https://ncc-pub-ublim.oss-cn-beijing.aliyuncs.com/help/yondesign/imgs/1679455966789_警告提示-1.png)

### 2.1.2、结构
◇ 图标（可选）：可以在警告提示的文字前添加图标，用来明确当前信息状态；<br>
◇ 提示文字（必选） ：提示的内容，建议不要超过1行；<br>
◇ 辅助性文字（可选） ：当内容比较长时，可通过辅助性文字进行补充提示；<br>
◇ 链接（可选） ：可以在警告提示的文字后添加链接；<br>
◇ 叉号（可选） ：点击后关闭警告提示；<br>
◇ 折叠（可选） ：辅助性文字太多时，配置折叠功能，收起后仅展示提示文字（该功能由MDF支持）；
<br>
![](https://ncc-pub-ublim.oss-cn-beijing.aliyuncs.com/help/yondesign/imgs/1679455976809_警告提示-2.png)
<br>

## 2.2、极值规则
![](https://ncc-pub-ublim.oss-cn-beijing.aliyuncs.com/help/yondesign/imgs/1679035102452_警告提示-2.png)
<br>

## 2.3、组件类型
共有四种样式：成功、常规、警告、错误，可根据不同场景配置。<br>

◇ 成功提示：绿色，用于传达成功、积极的信息；<br>
◇ 常规提示：蓝色，用于传达加载、帮助、指南、辅助类信息；<br>
◇ 警示提示：黄色，用于传达提醒与警示信息；<br>
◇ 危险提示：红色，用于传达错误、失败等严重信息。<br>
![](https://ncc-pub-ublim.oss-cn-beijing.aliyuncs.com/help/yondesign/imgs/1679035146015_警告提示-3.png)

<br>
<br>

# 三、交互规则
配置关闭图标：点击关闭图标后Alert组件消失，其他内容上移；
![](https://ncc-pub-ublim.oss-cn-beijing.aliyuncs.com/help/yondesign/imgs/1679035172182_警告提示-4.png)

<br>
<br>

# 四、拓展规则
## 4.1、颜色可配置
背景颜色、文字颜色可根据需要进行配置，系统提供了成功、警告、错误、通知 4 种颜色。
![](https://ncc-pub-ublim.oss-cn-beijing.aliyuncs.com/help/yondesign/imgs/1679456038231_警告提示-6.png)
<br>

## 4.2、图标可配置
提供4种预置图标，如不满足业务需求，可自定义图标样式或去掉图标。
![](https://ncc-pub-ublim.oss-cn-beijing.aliyuncs.com/help/yondesign/imgs/1679456077145_警告提示-7.png)
<br>

## 4.3、行动按钮可配置
可根据业务需求配置行动按钮：文字链接、主按钮、二级按钮，数量建议控制在3个以内。
![](https://ncc-pub-ublim.oss-cn-beijing.aliyuncs.com/help/yondesign/imgs/1679456062514_警告提示-8.png)
<br>

## 4.4、关闭方式可配置
默认不可关闭，可根据业务需求配置关闭按钮
![](https://ncc-pub-ublim.oss-cn-beijing.aliyuncs.com/help/yondesign/imgs/1679456115885_警告提示-9.png)
<br>

## 4.5、折叠功能可配置
信息较多时，可配置折叠按钮，收起后仅展示标题。
![](https://ncc-pub-ublim.oss-cn-beijing.aliyuncs.com/help/yondesign/imgs/1679456134614_警告提示-10.png)
<br>








