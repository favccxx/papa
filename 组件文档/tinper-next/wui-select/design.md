---
tags:
  - TinperNext
  - select组件
---
# 何时使用
需要在有限的空间展示一定数量的单维度选项，并从中选取单个或多个选项时。

一般来说，15个以内的选项建议使用下拉菜单，15个以上的选项建议使用参照弹窗。下拉选择控件不支持数据搜索和筛选。

# 构成

1. 触发器
2. 选项列表

<img src="https://ncc-pub-ublim.oss-cn-beijing.aliyuncs.com/help/yondesign/imgs/1646124305672_编组 24.png" width = "404"/>



# 分类
### 01 单选选择器
在多项数据中选择单项，一般用于表单填写场景、查询场景中。

<img src="https://ncc-pub-ublim.oss-cn-beijing.aliyuncs.com/help/yondesign/imgs/1646124633188_编组.png" width = "348"/>


### 02 多选选择器
在多项数据中选择单项，一般用于表单填写场景、查询场景中。

<img src="https://ncc-pub-ublim.oss-cn-beijing.aliyuncs.com/help/yondesign/imgs/1646124712815_编组 2.png" width = "348"/>

# 交互规则

1. 整个触发器均为交互反馈的热区，鼠标点击触发器后，打开选项列表弹层；鼠标失焦后，收起选项列表弹层。

1. 选择数据后，鼠标再次悬停触发器时，默认显示全删按钮（可通过API配置不显示）。

1. 默认允许通过键盘输入文字进行关键字匹配。



# 样式规则

<img src="https://ncc-pub-ublim.oss-cn-beijing.aliyuncs.com/help/yondesign/imgs/1646799167316_编组 12.png" width = "880"/>


# 极值处理
#### 01 标签内容极值
1. 标签本身不限制长度，若超出容器最大宽度时，显示省略号“…”。
2. 当选项（标签）数量超过容器宽度时，需要将隐藏的选项以【+n】的标签形式展示在右侧（n=被隐藏的标签数量），点击该标签可触发下拉列表。

<img src="https://ncc-pub-ublim.oss-cn-beijing.aliyuncs.com/help/yondesign/imgs/1646124876605_编组 4.png" width = "339"/>
<img src="https://ncc-pub-ublim.oss-cn-beijing.aliyuncs.com/help/yondesign/imgs/1646124940187_编组 5.png" width = "339"/>

#### 02 已选标签显示极值

在参照多选中，当已选择标签的数量较多时，容器仅显示一排标签，剩余选项以【+n】的标签形式替代

<img src="https://ncc-pub-ublim.oss-cn-beijing.aliyuncs.com/help/yondesign/imgs/1646795927842_编组.png" width = "333"/>

</br></br>

##### a 编辑态交互规则：

</br>
<img src="https://ncc-pub-ublim.oss-cn-beijing.aliyuncs.com/help/yondesign/imgs/1649829184020_1.png" width = "600"/></br>
</br>
1、在选取数据后，参照录入框中将会出现已选数据的标签。（标签排列顺序与点击顺序一致。）</br>
2、当标签数量超过录入框时，仅显示一排标签，剩余标签以【+n】的形式替代，并排列在右侧（n=被隐藏的标签数量）。</br>
</br>
<img src="https://ncc-pub-ublim.oss-cn-beijing.aliyuncs.com/help/yondesign/imgs/1649829214654_2.png" width = "600"/></br>
</br>
3、当鼠标点击【+n】标签时，可在提示框中编辑隐藏数据。提示框的宽度与录入框一致，高度最高为480px。（该功能预计530实现）

</br>

##### b 浏览态展示规则：

</br>

当鼠标悬停于【+n】标签处，则可在提示框中浏览被隐藏的数据。
</br>
<img src="https://ncc-pub-ublim.oss-cn-beijing.aliyuncs.com/help/yondesign/imgs/1649829232346_3.png" width = "600"/></br>
