---
tags:
  - TinperNext
  - table组件
---
#### 目录：</br>
##### 一、何时使用</br>
##### 二、构成</br>
##### 三、尺寸/布局/对齐方式</br>
##### 四、表格的类型</br>

- 4.1 常规表格
- 4.2 树状表
- 4.3 嵌套表（父子表）
- 4.4 合并单元格（二维表）
- 4.5 复合单元格
- 4.6 多实体单元格

</br>

##### 五、交互基础特性</br>
##### 六、基础视觉样式</br>
##### 七、其他扩展属性</br>

</br>



------------



</br>
</br>

# 一、何时使用
表格是用以展示大量结构化数据的方式，支持分页，允许用户水平、垂直两个方向上滚动，可批量、快速地处理数据。 表格支持扩展功能，可根据业务需求进行配置，如：复选、行操作、抽屉式操作、排序等。

</br></br></br></br>

# 二、构成

<img src="https://ncc-pub-ublim.oss-cn-beijing.aliyuncs.com/help/yondesign/imgs/1640228839909_编组 46.png" width = "800"/>

</br>
</br>

## 2.1 表头构成及样式
表头由表格边缘线(1px+1px)、表头内容区(28px)EFF1F6、表头分割线构成，总高度为30px，常规态背景色为#EFF1F6。

<img src="https://ncc-pub-ublim.oss-cn-beijing.aliyuncs.com/help/yondesign/imgs/1655208233084_表头.png" width = "1000"/>

</br></br></br></br>

## 2.2 表体构成及样式
表体由内容区(34px)和分割线(1px)构成，高度为35px，常规态背景色为#FFF。


<img src="https://ncc-pub-ublim.oss-cn-beijing.aliyuncs.com/help/yondesign/imgs/1640229454254_编组 13.png" width = "600"/>

</br></br></br></br>

# 三、尺寸/布局/对齐方式
## 3.1 表格组件的整体尺寸
##### 宽度：
一般默认占满整个外层容器的宽度
</br>

##### 高度：
1、动态高度，即表格高度会根据浏览器的高度进行动态计算（可配置）；</br>
2、固定高度，表格高度会随着内容区高度撑高，最小高度为3行内容的高度，最大高度为15行的高度。

</br></br></br>

## 3.2 表格内容尺寸
表头、表体宽度：占满整个表格容器的宽度。</br>
表头高度：常规表格、树状表、父子表为30px，二维表高度不做限制，根据内容高度自动撑高。</br>
表体高度：常规列表的表体行高度为35px（34px背景+1px分割线）。</br>
（可配置为不限制高度的表格，根据内容组件的最大高度自动撑高。）

</br></br></br>

## 3.3 对齐方式
文本单元格: <b>左对齐</b>；</br>数值单元格: <b>右对齐</b>；</br>日期单元格: <b>左对齐</b>。

</br></br></br></br>

# 四、表格的类型
#### 4.1 常规表格：
具有基本的表格功能，数据结构单一，用于常规业务场景中的列表页及卡片页的数据浏览和编辑。

</br>

##### 表格浏览态：
用于列表页、卡片页浏览态的数据查看


<img src="https://ncc-pub-ublim.oss-cn-beijing.aliyuncs.com/help/yondesign/imgs/1640251807479_编组 60.png" width = "1087"/>

</br></br></br>

##### 表格编辑态：
用于卡片页表格数据的录入和编辑


<img src="https://ncc-pub-ublim.oss-cn-beijing.aliyuncs.com/help/yondesign/imgs/1640251863980_编组 62.png" width = "1087"/>

</br></br></br>


#### 4.2 树状表：
用于树形结构数据的展示，典型场景为【数字化建模-组织】。


<img src="https://ncc-pub-ublim.oss-cn-beijing.aliyuncs.com/help/yondesign/imgs/1640229804953_层级选择 2.png" width = "1000"/>

</br></br></br>


#### 4.3 嵌套表（父子表）：
表格可嵌套，子表用于展示父表每行数据更详细的信息
> 注意：子表格的数据量不宜过大，建议在10条以内，超过10条不建议用嵌套表。理由：子表数量过大时，影响用户浏览主表数据。

配置方式：[49、嵌套表](https://www.yuque.com/yonbip/web/pn6sce#y11Pq "49、嵌套表") </br>

<img src="https://ncc-pub-ublim.oss-cn-beijing.aliyuncs.com/help/yondesign/imgs/1651894610649_编组 6.png" width = "1024"/>

</br></br></br>

#### 4.4 合并单元格（二维表）
可以将 <font color="red"><b>两个相同字段 </b></font> 的单元格进行合并，用来展示维度较复杂的数据。
表头合并单元格：最多可以5层数据。


<img src="https://ncc-pub-ublim.oss-cn-beijing.aliyuncs.com/help/yondesign/imgs/1640229943345_表头分组 2.png" width = "1000"/>

</br></br></br>

#### 4.5 复合单元格
可以将该表格中的多列单元格的字段合并展示在一列单元格中。建议合并的字段是业务上有相关性的字段。</br><font color="red">可以配置为标准复合单元格的前提为：合并前的表格为常规表格中的实体数据</font>。</br>具体样式和详细规则请见：<font color="red">七、其他扩展属性 > 7.8 复合单元格</font> 。

<img src="https://ncc-pub-ublim.oss-cn-beijing.aliyuncs.com/help/yondesign/imgs/1651470226202_复合单元格-规范.png" width = "1500"/>

</br></br></br>

#### 4.6 多实体单元格




</br></br></br></br>

# 五、交互基础特性

## 5.1 表头、表尾固定
表格到达最大高度时，会出现滚动条，可滚动区域仅针对表体，表头和表尾区域时固定的。

<img src="https://ncc-pub-ublim.oss-cn-beijing.aliyuncs.com/help/yondesign/imgs/1651470400775_编组 29.png" width = "1000"/>

</br></br>

## 5.2 列宽

##### 5.2.1 列宽取值规则：

<img src="https://ncc-pub-ublim.oss-cn-beijing.aliyuncs.com/help/yondesign/imgs/1651464179560_列宽自适应规则 取固定值.png" width = "800"/>

</br>

##### 5.2.2 列宽自适应功能：
指的是列表宽度会跟随当前页数据的宽度进行自动适应，无需手动拖动每列的宽度。</br>
</br>
列宽自适应的规则如下：

1. 用户通过点击列表设置中的 [重置列宽] 进行列宽的自适应操作，重置后的列宽宽度会储存在服务器中，下次登录便是储存后的列宽，不受登录设备影响。
2. 列宽数值取本页该列数据的 <font color="orange">倒数第2长</font> 的宽度<font color="grey">（去掉最大值）</font>，如果该列数据宽度均小于标题宽度，则取标题的宽度，最小列宽56px；最大列宽不做限制；
3. 列宽自适应的方式有两种：
（1）用户可通过双击列表表头字段使该列列宽自适应；
（2）可通过右侧列表设置右下角点击【列宽自适应】按钮，进行全量数据的列宽自适应。

</br>

<img src="https://ncc-pub-ublim.oss-cn-beijing.aliyuncs.com/help/yondesign/imgs/1651465611239_列宽自适应规则 取固定值备份.png" width = "1000"/>

</br></br>

## 5.3 列表设置


1. 用户可以在表头右侧弹窗中进行列表项的显隐、排序等用户级设置
2. 定位：输入字段后，匹配到的字段标蓝，背景色#FFF7E8；同时默认定位到匹配到的第一项。
3. 查看已选：勾住已选后，过滤已被选中的项目
4. 拖放模式：用户可以通过鼠标拖动进行快速排序。</br>（1）拖动时,列表即时生效；</br>（2）移动时，允许用户一定程度的横向拖动；</br>（3）移动时，移到的位置出现灰色虚线边框；


<img src="https://ncc-pub-ublim.oss-cn-beijing.aliyuncs.com/help/yondesign/imgs/1640231033787_编组 30.png" width = "1000"/>

</br>
</br>


## 5.4 单/复选

#### 复选：
可根据业务需求，在表格中配置复选框，行区域均为可选中热区。卡片页中，鼠标单击整行区域，均可被选中；参照弹窗中，鼠标双击整行区域，该行数据被选中，其数据并被带入至输入框中。

<img src="https://ncc-pub-ublim.oss-cn-beijing.aliyuncs.com/help/yondesign/imgs/1640240216713_编组 32.png" width = "1000"/>

</br>
</br>


#### 单选：
可根据业务需求，在表格中配置单选框，行区域均为可选中热区。卡片页中，鼠标单击整行区域，均可被选中；参照弹窗中，鼠标双击整行区域，该行数据被选中，其数据并被带入至输入框中。

<img src="https://ncc-pub-ublim.oss-cn-beijing.aliyuncs.com/help/yondesign/imgs/1640240261967_编组 3.2.png" width = "1000"/>

</br>
</br>


## 5.3 序号

##### 作用：
序号可以帮助用户快速定位或暂时记忆数据的位置，可根据业务场景进行选择性配置，一般的列表页、卡片页表格默认均有序号，参照弹窗中均没有序号。</br>
##### 原则：
序号的数值表示当前数据所在表格的顺位，不会随数据排序发生错乱，不会跟某行数据进行绑定。</br>
##### 位置：
需要放置于单/复选框的右侧，数据内容的左侧，序号左侧的列自动锁定（无法解锁）。</br>
##### 建议：
若表格配置了拖拽排序【其他扩展属性-04拖拽排序】，建议不同时配置序号，可能会引起系统bug。</br>

<img src="https://ncc-pub-ublim.oss-cn-beijing.aliyuncs.com/help/yondesign/imgs/1640240327786_编组 48.png" width = "1000"/>

</br>
</br>
</br>

## 5.6 行操作 

### 5.6.1 浏览态表格行操作
表格浏览态的行操作按钮为悬停按钮，鼠标悬停后在右侧出现。

</br>

#### 按钮规则：
##### 显示规则及对齐方式：
表体列表行上（鼠标经过时显示），右对齐；</br>
##### 排版规则：
按照单据的【业务处理】、【编辑】的顺序从左至右依次显示（不分组）；</br>
##### 显示数量：
卡片浏览态 <font color="red"><b>≤ 5个</b></font> ，多余 <font color="red"><b>5个</b></font> 的操作显示在【更多】按钮中。</br>
</br>

<img src="https://ncc-pub-ublim.oss-cn-beijing.aliyuncs.com/help/yondesign/imgs/1640240495160_编组 49.png" width = "360"/>

</br>
</br>

<img src="https://ncc-pub-ublim.oss-cn-beijing.aliyuncs.com/help/yondesign/imgs/1640240541741_操作按钮 2.png" width = "1000"/>

</br>
</br>
</br>

### 5.6.2 编辑态表格行操作
表格编辑态的行操作按钮为右侧常驻按钮，鼠标悬停出现下拉面板。

</br>

#### 按钮规则：

</br>

##### 显示规则及对齐方式：
表体列表行上固定占位显示，右对齐，鼠标经过按钮热区后，按钮变为悬停态，同时展开下拉面板，进行操作和选择；</br>
##### 排版规则：
按照单据的【业务处理】、【编辑】的顺序从上至下依次显示（不分组）；</br>
##### 显示数量：
不限制显示数量,当行操作按钮只有一个时,按钮铺开展示,样式为蓝色链接文字样式；</br>
##### 样式规则：
按钮常规态描边#D9D9D9，背景#FFF，icon颜色#999；按钮悬停态/按下态描边#505766，背景颜色#FFF，icon颜色#505766。</br></br>

<img src="https://ncc-pub-ublim.oss-cn-beijing.aliyuncs.com/help/yondesign/imgs/1640240610517_编组 50.png" width = "860"/>

</br>
</br>
</br>

## 5.7 表头工具

</br>

### 5.7.1 筛选工具

</br>

##### 使用场景：
用于列表数据的快速筛选，是一个轻量级的列表工具。</br>

##### 筛选范围：
查询到的全量数据。</br>

<img src="https://ncc-pub-ublim.oss-cn-beijing.aliyuncs.com/help/yondesign/imgs/1651468503645_表格筛选.png" width = "1600"/>

</br></br>

##### 查看已选：
点击 [已选]，右侧会出现扩展区域，其中显示已经被选择的数据项。</br>


##### 数据加载规则：
懒加载，第一次仅加载前20条数据<font color="grey">（筛选值的排序规则与表格数据一致）</font>，鼠标点击向下箭头，再次加载20条数据。</br>

##### 互斥规则：

1. 点击列筛选后，再点击搜索，筛选条件清空，不提示。
2. 点击列筛选后，切换树的节点，筛选条件清空，不提示。
3. 点击列筛选后，切换显示条件，筛选条件清空，不提示。
4. 点击列筛选后，切换分页器，筛选条件不清空。
5. 点击列筛选后，在UI模版中设置隐藏该列，筛选条件清空，并在点击确定的时候进行判断，若有筛选项被隐藏，则出现二次确认弹窗，文案为：“您隐藏的[字段名称][字段名称]中存在筛选项，隐藏后筛选将被清空，确定继续？”。
6. 点击列筛选后，在列表设置中设置隐藏该列，筛选条件清空，并在点击隐藏时候进行判断，若有筛选项被隐藏，则出现警告提示（Alert）【黄色】，文案为：“筛选项已被清空”。



<img src="https://ncc-pub-ublim.oss-cn-beijing.aliyuncs.com/help/yondesign/imgs/1640240884931_160高 2.png" width = "320"/>

</br>

<img src="https://ncc-pub-ublim.oss-cn-beijing.aliyuncs.com/help/yondesign/imgs/1640245075297_可关闭.png" width = "180"/>

</br>
</br>

##### 容器宽度及滚动条：
1. 容器宽度固定为240px，最小高度96px，最大高度430px。
2. 文字很多不折行也不显示省略号，容器底部出滚动条，通过拖动滚动条查看全部信息。

</br>

<img src="https://ncc-pub-ublim.oss-cn-beijing.aliyuncs.com/help/yondesign/imgs/1640245156815_编组 53.png" width = "720"/>

</br></br>


##### 扩展功能（暂未实现）：

1. 支持显示项目条数：</br>支持在每条数据的后面显示该条数据条目数量，文字颜色#666。
2. 单条目快速筛选：</br>鼠标悬停在该条数据时，右侧出现【仅筛选此项】按钮，点击该按钮，执行仅筛选此项并即时生效，直接收起弹窗。
3. 全选能力优化：</br>(1). 全选放在全部数据的顶部，并与搜索框一起，始终吸顶; </br>(2). 全部的右侧增加【清除筛选】按钮，点击该按钮，该列数据即清空筛选项，并直接收起弹窗，实时生效;</br>(3). 清除筛选按钮是固定按钮（始终显示，不是悬停按钮）。

4. 高级筛选能力：</br>点击【文字筛选】/【数值筛选】按钮进入高级筛选模式，该模式支持运用公式进行数据的多维复杂筛选。

</br>
</br>


### 5.7.2 排序工具


##### 使用场景：
用于列表数据的快速排序。</br>
##### 排序范围：
查询到的全量数据。</br></br>

<img src="https://ncc-pub-ublim.oss-cn-beijing.aliyuncs.com/help/yondesign/imgs/1640245249593_编组 54.png" width = "800"/>

</br></br></br>

### 5.7.3 定位工具


##### 使用场景：
通过关键字匹配进行列表数据的定位。</br>

##### 定位范围：
本页数据。</br>



<img src="https://ncc-pub-ublim.oss-cn-beijing.aliyuncs.com/help/yondesign/imgs/1640245327935_浏览态列表表头竖线（终稿）备份 7.png" width = "800"/>

</br></br></br>


### 5.7.4 锁定工具
##### 使用场景：
将某些列进行位置固定（不随滚动条移动），方便进行数据的比对。</br>
##### 样式规则：
锁定后，该列右侧边界会出现投影，投影色值：#000 T=5%——#000 T=0%。

</br></br>

### 5.7.5 表头工具样式规则

##### 图标间距：
icon尺寸为16px，icon间的间距为2px</br>

<img src="https://ncc-pub-ublim.oss-cn-beijing.aliyuncs.com/help/yondesign/imgs/1651469787526_图标间距.png" width = "420"/>

</br>
</br>


##### 图标状态：
icon区分【操作前悬停态】、【操作后悬停态】、【操作前常态】、【操作后常态】</br>

<img src="https://ncc-pub-ublim.oss-cn-beijing.aliyuncs.com/help/yondesign/imgs/1651469812730_图标状态.png" width = "480"/></br>
<img src="https://ncc-pub-ublim.oss-cn-beijing.aliyuncs.com/help/yondesign/imgs/1651469834091_图标.png" width = "480"/>


</br></br></br>

## 5.8 右键功能

1. 当界面到达一定复杂度时，把常用的辅助操作放置于右键的下拉弹窗中，可以提升产品简介度，同时将常用辅助功能提高层级，降低用户操作成本。
2. 列表页和卡片页的表格均支持右键功能。
3. 右键的功能是【行操作按钮功能】+【复制文本】，其中复制文本在行操作按钮的下方位置，领域可根据业务场景进行扩展。<font color="grey">表格浏览态暂时未实现第3条功能，仅有【复制文本】按钮。计划730实现。</font>

</br>

配置方式：[37、表格支持右键](https://www.yuque.com/yonbip/web/pn6sce#y11Pq "37、表格支持右键")

<img src="https://ncc-pub-ublim.oss-cn-beijing.aliyuncs.com/help/yondesign/imgs/1651467235840_表格右键.png" width = "560"/>

</br></br></br>

## 5.9 表格全选功能


##### 功能概述：
表格中表头左侧的复选框，其操作对象仅为当前页数据，因性能问题无法对所查全量数据进行全部选择。</br>表格全选功能，通过往后台传条件，进行所查全量数据的选择。

</br>

##### 交互规则：
1. 数据全选按钮旁边有下拉按钮，鼠标点击后，在下拉菜单中进行操作。
2. 下拉列表中有[全选]、[反选]、[全部取消] 三个选项，操作对象均为所有被查询出的数据。
3. 根据当前选择数据的状态进行判断，不可操作的选项无法点击。

</br>

<img src="https://ncc-pub-ublim.oss-cn-beijing.aliyuncs.com/help/yondesign/imgs/1651466899093_全选操作.png" width = "1200"/>

</br></br></br></br>

# 六、基础视觉样式

### 6.1 字号、颜色

#### 文字
表头文字：13px；加粗；行高20px；#333
表体文字：13px；常规；行高20px；#333

</br>

#### 颜色
表头：</br>#F7F9FD
</br>表体：</br>常规态 #FFF；</br>数据选中态 #E9F0FA；</br>鼠标悬停态(常规) #F0F0F0；鼠标悬停态(选中) #DBE0E5；</br>小计栏 #FFFBF3；</br>合计栏 #FDF3E1。


<img src="https://ncc-pub-ublim.oss-cn-beijing.aliyuncs.com/help/yondesign/imgs/1640247157130_编组 16.png" width = "1000"/>

</br>
</br>
</br>


### 6.2 滚动条

滚动条的3种状态：

<img src="https://ncc-pub-ublim.oss-cn-beijing.aliyuncs.com/help/yondesign/imgs/1640247287265_编组 17...png" width = "1020"/>

</br>
</br>


##### 页面滚动条 ：
针对整个页面内容的滚动条，当页面为流式布局时，会出现页面滚动条。


显隐机制：</br>始终显示，不受鼠标焦点位置控制。


<img src="https://ncc-pub-ublim.oss-cn-beijing.aliyuncs.com/help/yondesign/imgs/1640247378990_编组 18.png" width = "1000"/>

</br>
</br>


##### 容器滚动条 ：
针对单个容器的滚动条 ，多运用在列表当中。


显隐机制：</br>鼠标位置落在容器区域内时出现

</br>

<img src="https://ncc-pub-ublim.oss-cn-beijing.aliyuncs.com/help/yondesign/imgs/1647941113116_编组 12.png" width = "1000"/>


</br></br></br></br>

# 七、其他扩展属性

### 7.1 合并单元格

1. 支持合并同类项。
2. 合并后，若鼠标悬停在合并的单元格上，则该单元格涉及到的行都会变为悬停色。
3. 若鼠标悬停的位置涉及到了合并的单元格，则该单元格整体变为悬停色，该行变为悬停色。


<img src="https://ncc-pub-ublim.oss-cn-beijing.aliyuncs.com/help/yondesign/imgs/1640247540957_编组 20...png" width = "1000"/>

</br></br></br>


### 7.2 行变色

表格行数据中，可支持将超过一定数值或处于临界值的行数据的背景变色，用于强调数据状态，其中变色机制为业务所写，目前支持两种状态的预置颜色：红色（#FDE8E9）为错误态颜色，黄色（#FFFEE5）为警示态颜色。另外表格支持自定义颜色，具体色值由领域自行设定。


<img src="https://ncc-pub-ublim.oss-cn-beijing.aliyuncs.com/help/yondesign/imgs/1640247703925_编组 21.png" width = "997"/>

</br>
</br>

### 7.3 竖向分割线、斑马线

表格支持配置竖向分割线，22年0430后，用户可以从个人中心-换肤中开启竖向分割线及斑马线。开启后，全部列表均生效（仅MDD框架节点）。

<img src="https://ncc-pub-ublim.oss-cn-beijing.aliyuncs.com/help/yondesign/imgs/1640247792779_标准 2.png" width = "1000"/>

</br>
</br>
</br>

### 7.4 拖拽排序

<img src="https://ncc-pub-ublim.oss-cn-beijing.aliyuncs.com/help/yondesign/imgs/1640247866100_标准 3.png" width = "1000"/></br>

对于有排序需求的表格，可以在最左侧配置排序功能，鼠标悬停在排序icon的热区时，鼠标会变成十字形，拖拽位置即可排序。</br>
> 注意：排序功能尽量不要和固定序号同时出现，可能会导致系统错误。

</br>

##### 配置方式：
[48、编辑态表格支持拖拽排序](https://www.yuque.com/yonbip/web/pn6sce#y11Pq "48、编辑态表格支持拖拽排序")

</br>

##### 样板节点：

日常环境：[https://u8c-daily.yyuap.com/](https://u8c-daily.yyuap.com/  "https://u8c-daily.yyuap.com/")</br>
账号：wanrr@yonyou.com</br>
密码：Ylh16888</br>
租户：财务新架构预置数据测试租户</br>
功能入口：应收核销方案、应付核销方案两个节点的编辑态

</br></br></br>

### 7.5 拖动查看合计（尚未实现）

列表页支持拖动数值项单元格，可将所框选的数据进行求和。

<img src="https://ncc-pub-ublim.oss-cn-beijing.aliyuncs.com/help/yondesign/imgs/1640247940007_编组 22.png" width = "1275"/>

</br>

##### 交互规则：
1. 识别鼠标拖动行为，拖动选中多行（数量大于1），鼠标经过的区域被选中，此时在列表下方，【查看已选】右侧显示选中单元格数据的合计。
2. 鼠标点击除选中外任何区域，之前的选中区域立即消失，同时，底部合计数据也会消失。
3. 仅能选中单列数据的单元格，不支持跨列合计。

</br>

##### 样式规则：
颜色为#FDF3E1，并且选中区域整体显示2px的外框，颜色为#FFA600。

</br>

##### 快捷键：
1. 支持「shift」跨行选择（用户不用一下一下的点）
2. 支持「Ctrl」隔行选择

</br></br></br>

### 7.6 子表高度自适应


##### 概述：
单据卡片页中的子表高度根据主表的高度进行动态变化（子表高度=卡片容器高度-按钮区高度-主表高度）</br>仅针对标准主子表结构。

##### 优势：
1. 子表滚动条滚动条吸底，用户在拖动横向滚动条的时候，不用先拖动页面滚动条。
2. 不会出现页面滚动条，解决页面多滚动条的问题。

##### 注意：
<font color="red">该特性仅适用于标准主子表单据（单主表+单子表、单主表+多子表并列）流式布局页面不需要配置此特性</font>。

##### 备注：
1. 子表高度最小为10行，如果【页面高度】-【主表高度】> 10行，则子表高度自适应；如果【页面高度】-【主表高度】< 10行，则子表高度不自适应；
2. 当主表高度过大时，该特性失效，子表高度最大为15行的高度(该特性只要适配了就会自动生效);


<img src="https://ncc-pub-ublim.oss-cn-beijing.aliyuncs.com/help/yondesign/imgs/1640248133683_编组 24.png" width = "880"/>

</br></br>

##### 配置方式及文档：
配置文档链接：[42、子表高度自适应](https://www.yuque.com/yonbip/web/pn6sce#y11Pq "42、子表高度自适应")</br>
配置方式：</br>
<img src="https://ncc-pub-ublim.oss-cn-beijing.aliyuncs.com/help/yondesign/imgs/1648191083076_截屏2022-03-25 下午2.47.18.png" width = "800"/>

</br>

样板功能点：</br>资产云 > 资产服务 > 全员资产应用 > 全员资产 > 转移申请</br>地址：https://u8c-daily.yyuap.com/</br>账号密码：17515129039/chichi0910/0209日常旗舰资产服务

</br></br></br>

### 7.7 表头折行显示
当表头文字 <font color="red"><b>普遍过多</b></font> 时，表头可以配置为折行显示，最多折两行。</br>

配置方式：[35、表头折行显示](https://www.yuque.com/yonbip/web/pn6sce#y11Pq "35、表头折行显示")

</br></br></br>

### 7.8 复合单元格

#### 注意：
各领域在选择组件的时候，产品、UE需要先与开发明确要做的数据是否可以配置为复合单元格，可以配置为标准复合单元格的前提为：合并前的表格为常规表格中的实体数据。

</br>

#### 基础样式：

<img src="https://ncc-pub-ublim.oss-cn-beijing.aliyuncs.com/help/yondesign/imgs/1651904094757_复合单元格-规范.png" width = "1454"/>

</br></br>

#### 结构分区：

<img src="https://ncc-pub-ublim.oss-cn-beijing.aliyuncs.com/help/yondesign/imgs/1651904103975_复合单元格-样式.png" width = "1170"/>

</br></br>

##### 单元格标题：

用户可配置标题名称，如果不配置，则取主信息的标题。</br>样式：字号：14px；颜色：#111；字重：加粗；</br>

</br>

##### 主信息：


</br>

正文文字：</br>字号：12px；颜色：#111；字重：常规；</br>label文字：</br>字号：12px；颜色：#666；字重：常规；</br>

</br>

##### 辅信息：

样式：</br>
正文文字：字号：12px；颜色：#111；字重：常规；</br>label文字：字号：12px；颜色：#666；字重：常规；</br>

</br>

关键信息可标红：</br>若有需求，可将第一个字段正文进行标红处理。</br>
<font color="red">注意</font>：
1. 一个单元格中<font color="red">只允许一个正文字段标红</font>。
2. 配置人员需要将被标红的字段放在第一位，并选择标红样式（具体设置的方式请咨询高级设计器的负责人：UE张冲）。

</br></br>










