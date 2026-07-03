---
tags:
  - TinperNext
  - tag组件
---
<h1 id='1'>一、何时使用</h1>
1. 用于不同数据类型、状态的分类。
2. 用于标记某项需要被强调的数据。
3. 用于进行所选数据的快速交互行为（例如删除、排序等）。

<br><br><br>

------------

<br><br><br>







<h1 id='2'>二、构成</h1>


标签由外层容器、文本构成，可编辑标签需要在右侧增加删除icon，需要进行功能扩展的标签，可在文本左侧添加滴定仪icon、图片等（该模式暂不支持，领域需自行开发）。
<br>

<img src="https://ncc-pub-ublim.oss-cn-beijing.aliyuncs.com/help/yondesign/imgs/1641798565261_编组 24.png" width = "260"/>


<br><br><br>

------------

<br><br><br>






<h1 id='3'>三、分类</h1>

共有3种类型：<br>

1. 状态标签
2. 强调标签
3. 可编辑标签

<br>

## 3.1 状态标签

### 3.1.1 使用场景：
该类型标签用于 <u>表格</u> 内，作为一列字段出现，可用来区分不同单据的业务状态。<br>
这种标签的样式不强烈，当一列字段都存在彩色标签时，可以保证识别度的同时，不过分强调标签列的存在。<br>

<br>

### 3.1.2 配置方式：

1. 领域产品/UE需要根据单据状态选择不同的颜色；1. 领域产品/UE需要根据单据状态选择不同的颜色；

2. 开发同事拿到产品的色彩配置规则后,参照羽雀文档中的配置方法进行对接[https://www.yuque.com/yonbip/extend/guzry3](https://www.yuque.com/yonbip/extend/guzry3 "https://www.yuque.com/yonbip/extend/guzry3")

<br>

<img src="https://ncc-pub-ublim.oss-cn-beijing.aliyuncs.com/help/yondesign/imgs/1641798648733_编组 25.png" width = "375"/>


<br>

### 3.1.3 样式规则：

字号12px；行高12px；文字颜色#333；左右边距4px；圆角2px



<img src="https://ncc-pub-ublim.oss-cn-beijing.aliyuncs.com/help/yondesign/imgs/1641798792650_编组 26.png" width = "235"/>

<br><br><br>



## 3.2 强调标签


### 3.2.1 使用场景：


可在任意场景中使用(包括列表、表单、卡片等)：<br>

1. 可用于该条数据的强调和标记；
2. 可用于数据的类型区分（非业务状态，业务状态用业务标签）；
3. 可用于信息的层级区分，例如需要用打标签的方式强化该字段的信息层级；

这种标签的样式较为强烈，当标签数量多时，会造成一定程度的信息干扰。设计师根据业务需要进行选择。<br>

<br>


### 3.2.2 色彩使用规则：

1、被强调的字段没有状态等特殊语义，颜色可以根据页面视觉要求自由选取<br>
2、被强调的字段带有状态、流程等含义，需要通过颜色进行区分，色彩使用规则可参照[业务标签]进行选取。<br>

<br>

<b>共提供5种色彩</b>：

<img src="https://ncc-pub-ublim.oss-cn-beijing.aliyuncs.com/help/yondesign/imgs/1641799334179_编组 28.png" width = "65%"/><br>

<br>

### 3.2.3 样式规则：
字号12px；行高12px；文字颜色为辅助色；背景色T=10%的辅助色；描边1px；左右边距4px；圆角4px<br>

<img src="https://ncc-pub-ublim.oss-cn-beijing.aliyuncs.com/help/yondesign/imgs/1641799393729_编组 29.png" width = "65%"/><br>
<br><br>

## 3.3 可编辑标签



### 3.3.1 使用场景：
用于数据多选，用标签的形式进行数据展示


<img src="https://ncc-pub-ublim.oss-cn-beijing.aliyuncs.com/help/yondesign/imgs/1646797592809_编组 24.png" width = "720"/>

<br>
<br>



### 3.3.2 极值处理：

1、标签本身不限制长度，若超出容器最大宽度时，显示省略号“…”。<br>
2、当选项（标签）数量超过容器宽度时，需要将隐藏的选项以【…】的标签形式展示在右侧，点击该标签可触发下拉列表。<br>
3、极值处理的规范请见：[《下拉框 > 设计指南 > 极值处理》](selecthttps://bip-pre.diwork.com/iuap-yondesign/ucf-wh/website/index.html#/detail/component/wui-select/bip?tab=component "《下拉框 > 设计指南 > 极值处理》")selecthttps://bip-pre.diwork.com/iuap-yondesign/ucf-wh/website/index.html#/detail/component/wui-select/bip?tab=component<br>

<br>
<br>

### 3.3.3 样式规则：

字号12px；行高12px；文字颜色#333；背景色#F7F9FD；描边1px；描边颜色#DBE0E5；左右边距8px；圆角2px。



<img src="https://ncc-pub-ublim.oss-cn-beijing.aliyuncs.com/help/yondesign/imgs/1646797624560_编组 23.png" width = "85%"/>


<br>








