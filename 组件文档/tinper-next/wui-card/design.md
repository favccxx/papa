---
tags:
  - TinperNext
  - card组件
---
## 用途
最基础的卡片容器，可承载文字、图片、标签、组件等。

## 构成

<img src="https://iuap-aiplatform-picdoc.oss-cn-beijing.aliyuncs.com/help/yondesign/imgs/1630045174292_01@2x.png" width = "342"/>

1. 标题
2. 标签（可选）：右上角角标，档案类型卡片建议为类型标签如：租户级；单据类型卡片建议为状态标签如：审核中
3. 内容区域（可选）：内容区域容纳的组件、布局可根据业务需要进行配置
4. 操作按钮（可选）：鼠标悬停显示操作按钮

## 尺寸信息

<img src="https://iuap-aiplatform-picdoc.oss-cn-beijing.aliyuncs.com/help/yondesign/imgs/1630045290739_02@2x.png" width = "906"/>

## 适配规则
【以200px卡片在1440*900设计稿适配为例】
1、卡片与卡片之间的间距为上下左右16px
2、卡片距外容器边距24px
3、卡片采用响应式布局，容器宽度/200所得整数，为容器容纳卡片的个数
4、卡片宽度随外容器宽度变化伸缩
5、除卡片外的其它间距固定
6、卡片内元素间距固定不变，
7、卡片内元素居左对齐

## 状态信息

<img src="https://iuap-aiplatform-picdoc.oss-cn-beijing.aliyuncs.com/help/yondesign/imgs/1630045357129_03@2x.png" width = "982"/>

## 按钮与标题

<img src="https://iuap-aiplatform-picdoc.oss-cn-beijing.aliyuncs.com/help/yondesign/imgs/1630045477169_04@2x.png" width = "343"/>

【方案要点】
1、操作按钮左右padding8px根据内容扩展，max-width:120px，按钮个数自适应
2、按钮组整体居于卡片居中对齐
3、根据业务决定按钮的顺序排列，卡片承载不下，收纳在“…”更多中
4、点击“…”展开下拉面板，按钮过多时建议用横线进行分组
5、标题文字：14px，颜色：#333333，文字过长超出省略，hover有tips提示
6、根据业务决定标题是否为超链接点击进入浏览态


## 启用/停用

<img src="https://iuap-aiplatform-picdoc.oss-cn-beijing.aliyuncs.com/help/yondesign/imgs/1630045546053_05@2x.png" width = "200"/>

## 标签

<img src="https://iuap-aiplatform-picdoc.oss-cn-beijing.aliyuncs.com/help/yondesign/imgs/1630045607304_06@2x.png" width = "952"/>

## 拖拽&选择

<img src="https://iuap-aiplatform-picdoc.oss-cn-beijing.aliyuncs.com/help/yondesign/imgs/1630045670884_07@2x.png" width = "574"/>



## 新增

<img src="https://iuap-aiplatform-picdoc.oss-cn-beijing.aliyuncs.com/help/yondesign/imgs/1630045745786_08@2x.png" width = "203"/>

## 多语言

<img src="https://iuap-aiplatform-picdoc.oss-cn-beijing.aliyuncs.com/help/yondesign/imgs/1630045786568_09@2x.png" width = "278"/>







