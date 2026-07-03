---
tags:
  - TinperNext
  - calendar组件
---
# 一、使用场景

当需要从“日期或时间”维度进行数据展示时，可以使用日历组件。<br>

<br>

#### BIP中已有的业务场景：
1、人力排版场景：给员工设置工作日和假期的场景。<br>
2、资产巡检排班：工班长根据排班规则，生成一段时间的实际的排班信息。<br><br>

以资产为例：<br>
<img src="https://ncc-pub-ublim.oss-cn-beijing.aliyuncs.com/help/yondesign/imgs/1665659709555_巡检排班-查看详情.png" width = "70%"/><br>

<br><br><br>

------------

<br><br><br>

# 二、类型

## 2.1 按维度划分

### 2.1.1 年维度

可以选择月：<br>

<img src="https://ncc-pub-ublim.oss-cn-beijing.aliyuncs.com/help/yondesign/imgs/1665643754036_年维度.png" width = "50%"/><br>

<br>

### 2.1.2 月维度

可以选择日：<br>

<img src="https://ncc-pub-ublim.oss-cn-beijing.aliyuncs.com/help/yondesign/imgs/1665643934279_月维度.png" width = "50%"/><br>

<br>

### 2.1.3 日维度

可以选择时间段：<br>

<img src="https://ncc-pub-ublim.oss-cn-beijing.aliyuncs.com/help/yondesign/imgs/1665651694943_日维度-示意图.png" width = "80%"/><br>

<br><br><br>

------------

<br><br><br>


# 三、布局

## 3.1 组件布局

1、头部区域<br>
2、星期区域<br>
3、日期区域<br>

<img src="https://ncc-pub-ublim.oss-cn-beijing.aliyuncs.com/help/yondesign/imgs/1665641417738_分区.png" width = "70%"/><br>

## 3.1.1  头部区域可以自行定义

<img src="https://ncc-pub-ublim.oss-cn-beijing.aliyuncs.com/help/yondesign/imgs/1665642558383_头部区域可以自定义.png" width = "40%"/><br>

<br>

## 3.2 日期格子布局

1、整体分为：<br>
（1）<b>标题区：</b>展示日期/月份、操作区；<br>
°  ① 首月月份标记；<br>° ② 选择器；<br>° ③ 日期+备注（备注问题根据领域需求可自定义，建议不要超过两个字）<br>
（2）<b>内容区：</b><br>
° 可根据需求自由定制内容的展示，通过扩展实现，一般为当日任务的展示；<br>

<img src="https://ncc-pub-ublim.oss-cn-beijing.aliyuncs.com/help/yondesign/imgs/1665643127133_分区-格子.png" width = "40%"/><br>

<br><br><br>

------------

<br><br><br>

# 三、基础样式

## 3.1 月维度
<img src="https://ncc-pub-ublim.oss-cn-beijing.aliyuncs.com/help/yondesign/imgs/1665644894020_基础样式.png" width = "100%"/><br>

<br>

## 3.2 日维度

<img src="https://ncc-pub-ublim.oss-cn-beijing.aliyuncs.com/help/yondesign/imgs/1665651765309_日维度.png" width = "100%"/><br><br>

### 3.2.1 全天任务的展示方式

全天的任务始终置顶，该区域高度自适应。最高为74px，显示3条，多的条数出滚动条。<br>

<br>

### 3.2.2 任务容器的宽度计算规则

任务的宽度根据任务的数量进行百分比计算；<br>

#### 字符显示：
任务文字很多的时候，根据容器高度和宽度自适应，直到容器显示不下时，显示省略号；<br>
当宽度不足以显示5个字，显示4个字+“…”；当宽度不足以显示2个字时，显示“…”，当宽度小于28px时，不显示文字。<br>

<br>

### 3.2.3 时间精度显示：
显示最小精度为15min；<br>
例如：<br>
1、时间为 <font color="purple" >16:37-17:37</font> 时，按照 <font color="purple" >16:30-17:30</font> 的精度显示；<br>
2、时间为 <font color="purple" >16:08-17:08</font> 时，按照 <font color="purple" >16:15-17:15</font> 的精度显示；<br>
3、7分、8分为分割线，一个小时分为4段：7的话就是四舍；8的话就是五入；<br>



<br><br><br>

------------

<br><br><br>

# 四、基础交互

<br><br><br>

------------

<br><br><br>

# 五、扩展能力

