---
tags:
  - TinperNext
  - message组件
---
# 一、使用场景
#### 以下场景使用
◇ 在完成某个独立页面后，需要反馈时；<br>
◇ 在某个操作区域或系列操作完成后，需要总体反馈时。<br>

#### 相似组件
| 组件名称  |  何时使用 |
| ------------ | ------------ |
| [警告提示](https://yondesign.yonyou.com/website/#/detail/component/wui-alert/bip "警告提示")  | 用于承载需要用户注意的信息；  |
| [通知](https://yondesign.yonyou.com/website/#/detail/component/wui-notification/other "通知")  | 在完成某个独立页面的；在一个操作区域或一系列操作完成之后的总体反馈来某个操作点之后的反馈  |
| [模态框](https://yondesign.yonyou.com/website/#/detail/component/wui-modal/other "模态框")  | 需要中断用户操作时，建议使用弹出框  |<br>

<br>


# 二、样式规则
## 2.1、布局结构
### 2.1.1、布局
提示组件位于页面顶部页签区居中显示。
![](https://ncc-pub-ublim.oss-cn-beijing.aliyuncs.com/help/yondesign/imgs/1679046929263_消息提醒-1.png)
<br>

### 2.1.2、结构
① 图标（可选）：可提供成功、警告和错误等图标，与文本搭配使用；<br>
② 文本（必选）：提供成功、警告和错误等反馈信息，允许增加文字链接；<br>
③ 按钮（可选）：根据业务需要，选择是否有关闭按钮。<br>
![](https://ncc-pub-ublim.oss-cn-beijing.aliyuncs.com/help/yondesign/imgs/1679046938033_消息提醒-2.png)
<br>

## 2.2、组件类型
根据通知等级，全局提示可分为 4 种不同的类型，分别为：普通提示（Normal）、成功提示（Success）、警示提示（ Warning）、失败提示（ Error）。<br>
◇ 普通提示：用于传达辅助类信息；<br>
◇ 成功提示：用于传达成功、积极的信息；<br>
◇ 警告提示：用于传达提醒与警示信息；<br>
◇ 失败提示：用于传达错误、失败等严重信息。<br>
![](https://ncc-pub-ublim.oss-cn-beijing.aliyuncs.com/help/yondesign/imgs/1679046946165_消息提醒-3.png)
<br>

## 2.3、自适应规则
宽度、高度根据内容自适应。
![](https://ncc-pub-ublim.oss-cn-beijing.aliyuncs.com/help/yondesign/imgs/1679046955776_消息提醒-4.png)<br>
<br>

建议最大高度为240px，超出后滚动显示内容。
![](https://ncc-pub-ublim.oss-cn-beijing.aliyuncs.com/help/yondesign/imgs/1679046963783_消息提醒-5.png)
<br>
<br>
<br>
<br>

# 三、交互规则
从页面顶部向下弹出，默认 3s 后自动消失
![](https://ncc-pub-ublim.oss-cn-beijing.aliyuncs.com/help/yondesign/imgs/1679046971253_消息提醒-6.png)<br>
<br>

配置关闭图标，点击图标后立即消失
![](https://ncc-pub-ublim.oss-cn-beijing.aliyuncs.com/help/yondesign/imgs/1679046979583_消息提醒-7.png)<br>
<br>

多条消息堆叠时，依次关闭（待补充）
<br>
<br>
<br>
<br>

# 四、拓展规则
## 4.1、颜色可配置
背景颜色、文字颜色可根据需要进行配置，系统提供了成功、警告、错误、通知 4 种颜色。
![](https://ncc-pub-ublim.oss-cn-beijing.aliyuncs.com/help/yondesign/imgs/1679046987344_消息提醒-9.png)
<br>

## 4.2、图标可配置
提供4种预置图标，如不满足业务需求，可自定义图标样式。
![](https://ncc-pub-ublim.oss-cn-beijing.aliyuncs.com/help/yondesign/imgs/1679046995337_消息提醒-10.png)
<br>

## 4.3、手动关闭可配置
可配置手动关闭按钮，配置后消息提示不会自动消失。
![](https://ncc-pub-ublim.oss-cn-beijing.aliyuncs.com/help/yondesign/imgs/1679047003192_消息提醒-11.png)
<br>

## 4.4、显示时间可配置
显示时间可根据需要进行配置，默认 3s 后自动消失。
<br>

## 4.5、内容折叠可配置
显示时间可根据需要进行配置，默认 3s 后自动消失。
![](https://ncc-pub-ublim.oss-cn-beijing.aliyuncs.com/help/yondesign/imgs/1679047010764_消息提醒-12.png)
<br>
<br>
<br>
<br>

# 五、文案指南
◇ 文案应该清晰的描述现状，解释原因，并给出明确的操作指引；<br>
◇ 描述文案应当采用易于用户阅读的结构化表达形式，避免长篇大论；<br>
◇ 允许在描述中使用文本链接。<br>

