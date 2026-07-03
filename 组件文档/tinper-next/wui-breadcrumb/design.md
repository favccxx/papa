---
tags:
  - TinperNext
  - breadcrumb组件
---
<h1 id='1'>一、何时使用</h1>

当系统拥有超过两级以上的层级结构时；
当需要告知用户“你在哪里”时；
当需要向上导航的功能时。

<br><br><br>

------------

<br><br><br>








<h1 id='2'>二、注意事项</h1>

该特性需要领域开发调用tinper基础弹窗组件，自行处理（框架层暂时不支持配置面包屑组件）。<br>

<br><br><br>

------------

<br><br><br>









<h1 id='3'>三、布局</h1>

## 3.1 面包屑在页面中

<br>

1、当页面中使用面包屑时，面包屑的层级应该位于最高层级。<br>
2、面包屑不能与【返回】按钮同时存在。<br>
3、面包屑可以与操作按钮位于同一行中。<br>

<img src="https://ncc-pub-ublim.oss-cn-beijing.aliyuncs.com/help/yondesign/imgs/1660184129907_编组 11.png" width = "40%"/><br>


<br>

## 3.2 面包屑在弹窗中

当多个弹窗之间有层级结构时，可以用面包屑告知用户当前位置。<br>面包屑在弹窗中有两种用法：

<br>

### 3.2.1 面包屑在弹窗标题区

当弹窗内容可以形成一个整体容器时，此时为了节省垂直空间，可以将面包屑放置于弹窗标题位置。<br>
( MDF框架目前暂未支持配置，领域有需求可以提出，或者自行搭建和调用 ) <br>

<img src="https://ncc-pub-ublim.oss-cn-beijing.aliyuncs.com/help/yondesign/imgs/1660184210834_编组 3备份.png" width = "40%"/><br>

<br>

### 3.2.2 面包屑在弹窗内容区

当弹窗内容的左上角有空间时，建议将面包屑放置于此处，而不占用标题区域，以减少留白。<br>

<img src="https://ncc-pub-ublim.oss-cn-beijing.aliyuncs.com/help/yondesign/imgs/1660184245806_编组 3备份 2.png" width = "40%"/>

<br><br><br>

------------

<br><br><br>









<h1 id='4'>四、交互规则</h1>

1、面包屑的选中态始终为最末级。<br>
2、鼠标点击其他层级后，页面实时跳转。跳转后，同时当前页面的导航变为最末级导航。<br>

<img src="https://ncc-pub-ublim.oss-cn-beijing.aliyuncs.com/help/yondesign/imgs/1660184301470_编组 12.png" width = "70%"/><br>

<br><br><br>

------------

<br><br><br>









<h1 id='5'>五、样式规则</h1>

## 5.1 基础样式

<img src="https://ncc-pub-ublim.oss-cn-beijing.aliyuncs.com/help/yondesign/imgs/1660184322536_编组 13.png" width = "50%"/><br>

<br>

## 5.2 极值

当面包屑用于页面中时，面包屑的父级容器宽度可能比较小，与它同行的还有一些其他组件，并且宽度不是固定值，此时面包屑会针对父级容器的宽度进行自适应。<br>

<img src="https://ncc-pub-ublim.oss-cn-beijing.aliyuncs.com/help/yondesign/imgs/1660184364716_面包屑极值.png" width = "65%"/><br>

<br>

### 5.2.1 规则：

1、计算当前面包屑跟上级容器的宽度差，当宽度不足以承载最后一个末级节点时，会收起部分节点；<br>
2、收起前面的节点到“更多”里，展示末级节点，悬停“更多”图标后后再展开被收起的相应节点；<br>
3、节点被收起后，在下拉弹窗中，层级高的节点在上面，层级低的节点在下面。<br>





