---
tags:
  - TinperNext
  - notification组件
---
# 一、使用场景
#### 以下场景使用
用于系统级通知，需要吸引用户关注但又不强制用户去处理的场景。

#### 相似组件
| 组件名称  | 何时使用  |
| ------------ | ------------ |
| [警告提示](https://yondesign.yonyou.com/website/#/detail/component/wui-alert/bip "警告提示")  | 用于承载需要用户注意的信息  |
| [消息提醒](https://yondesign.yonyou.com/website/#/detail/component/wui-message/other "消息提醒")  | 在完成某个独立页面的；在一个操作区域或一系列操作完成之后的总体反馈来某个操作点之后的反馈  |
| [模态框](https://yondesign.yonyou.com/website/#/detail/component/wui-modal/other "模态框")  | 需要中断用户操作时，建议使用弹出框  |
<br>
<br>
<br>
<br>

# 二、样式规则
## 2.1、布局结构
### 2.1.1、布局
通知组件一般位于页面左上、左下、右上、右下4个位置。
<br>

![](https://ncc-pub-ublim.oss-cn-beijing.aliyuncs.com/help/yondesign/imgs/1679397732258_通知-1.png)
<br>

### 2.1.2、结构
① 标题（必有）：传递核心信息，为用户提供通知的快速概览或直接结果；
② 通知文本（可选）：用于描述额外的细节或可操作的步骤，通知的正文可包含链接，这些链接可定向到后续步骤中；
③ 关闭按钮（可选）：关闭通知提醒框；
④ 图标（可选）：辅助解释通知类型，让用户更快速、直观地理解信息；
⑤ 容器（必有）：用于承载通知提醒框。
<br>

![](https://ncc-pub-ublim.oss-cn-beijing.aliyuncs.com/help/yondesign/imgs/1679397779590_通知-2.png)
<br>

## 2.2、组件类型
分为 4 种不同的类型，分别为：普通提示（Normal）、成功提示（Success）、警示提示（ Warning）、失败提示（ Error）。
<br>

![](https://ncc-pub-ublim.oss-cn-beijing.aliyuncs.com/help/yondesign/imgs/1679397803246_通知-3.png)
<br>
<br>
<br>
<br>

# 三、交互规则
仅用于通知，无需用户处理。
<br>

![](https://ncc-pub-ublim.oss-cn-beijing.aliyuncs.com/help/yondesign/imgs/1679397830684_通知-4.png)
<br>

用户可以自行选择关闭，也可由系统在延时3s后自动关闭。
<br>

![](https://ncc-pub-ublim.oss-cn-beijing.aliyuncs.com/help/yondesign/imgs/1679397822841_通知-5.png)

# 四、拓展规则
## 4.1、图标可配置
带图标：常用来显示「成功、错误、消息、警告」类的系统消息，其中图标也支持自定义。
<br>

![](https://ncc-pub-ublim.oss-cn-beijing.aliyuncs.com/help/yondesign/imgs/1679397869711_通知-6.png)

## 4.2、位置可配置
带行动按钮：行动按钮允许用户处理通知，或将他们导航到包含更多详细信息的页面。
<br>

![](https://ncc-pub-ublim.oss-cn-beijing.aliyuncs.com/help/yondesign/imgs/1679397897831_通知-7.png)

# 五、文案指南
通知提醒框为内容提供的空间有限，因此内容也必须简短明了。用户应该能够快速浏览通知，了解情况，并知道下一步该做什么。
#### ① 标题
标题应该简短并且具有描述性，解释最重要的信息。如果可能，建议仅使用标题传达主要信息。仅当标题是一个完整的句子时才使用句号。
#### ② 正文内容
简明扼要，避免重复或改写标题。将内容限制为一两个短句。通过故障排除操作，或后续步骤来解释如何解决问题，可以在通知正文中包含将用户重定向到后续步骤的链接。
