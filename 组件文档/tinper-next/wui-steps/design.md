---
tags:
  - TinperNext
  - steps组件
---
# 何时使用

当任务复杂或者存在先后关系时，将其分解成一系列步骤，从而简化任务。一共有3种步骤条类型，对应的应用场景为：

1. 点状步骤条：用于标准的主子结构单据界面。
2. 面性步骤条：用于多表格流式布局，数据结构相对较复杂的界面。
3. 数字步骤条：用于引导性录入的场景，帮助用户明确填报步骤。

<br>


# 布局规则
横向步骤条位于所指示容器顶部，始终吸顶，始终保持居中。
纵向步骤条位于页面左侧

<img src="https://ncc-pub-ublim.oss-cn-beijing.aliyuncs.com/help/yondesign/imgs/1645767478942_步骤条 steps.webp" width = "960"/>

<br>


# 分类

## 01 点状步骤条

<br>

#### 基础步骤条

<img src="https://ncc-pub-ublim.oss-cn-beijing.aliyuncs.com/help/yondesign/imgs/1645767801505_2.webp" width = "914"/>

<br>

#### 含图标步骤条

图标在左，业务术语在右。

<img src="https://ncc-pub-ublim.oss-cn-beijing.aliyuncs.com/help/yondesign/imgs/1645768086140_3.webp" width = "400"/>

<br>

#### 辅助信息

<img src="https://ncc-pub-ublim.oss-cn-beijing.aliyuncs.com/help/yondesign/imgs/1645768192944_4.webp" width = "914"/>

<br>

#### 样式规则

间距：文字与图标的间距：4px，图标尺寸：16px。已完成的连接线为实线，未完成的连接线为虚线。步骤宽度根据字符长度自适应。


<img src="https://ncc-pub-ublim.oss-cn-beijing.aliyuncs.com/help/yondesign/imgs/1645768790621_5.webp" width = "400"/>

<br>

<img src="https://ncc-pub-ublim.oss-cn-beijing.aliyuncs.com/help/yondesign/imgs/1645768877434_6.webp" width = "400"/>

<br>

<img src="https://ncc-pub-ublim.oss-cn-beijing.aliyuncs.com/help/yondesign/imgs/1645768926063_7.webp" width = "130"/>

<br>
<br>

##### 鼠标悬停态：文字颜色变为功能色（除未开始的步骤）

<img src="https://ncc-pub-ublim.oss-cn-beijing.aliyuncs.com/help/yondesign/imgs/1645769066609_8.webp" width = "720"/>

<br>


##### 鼠标焦点态：文字颜色变为功能色（除未开始的步骤），背景变为功能色叠加10%的透明度。

<img src="https://ncc-pub-ublim.oss-cn-beijing.aliyuncs.com/help/yondesign/imgs/1645769126580_9.webp" width = "720"/>

<br>
<br>


#### 极值

##### 步骤数量极值

当步骤条超出首屏（整个页面or区域页面宽度），超出的步数显示更多图标，点击图标下拉展示其他步骤，例如：一共可以显示8步，共有10步，选择第8步显示后8步，前面两步收起至【更多】中，点击【更多】弹出下拉菜单。


<img src="https://ncc-pub-ublim.oss-cn-beijing.aliyuncs.com/help/yondesign/imgs/1645769233016_10.webp" width = "640"/>

<br>


##### 单个步骤容器极值

横向：

单个步骤宽度最长160px，中文只支持展示一行，其他语言支持两行。超出显示“…”，鼠标悬停出现文字提示（展示全部内容，浮层仅对斩断内容生效）。

纵向：

每个步骤宽度最长120px，支持展示两行。

<img src="https://ncc-pub-ublim.oss-cn-beijing.aliyuncs.com/help/yondesign/imgs/1645769421063_11.webp" width = "605"/>

<br>

#### 多语展示

<img src="https://ncc-pub-ublim.oss-cn-beijing.aliyuncs.com/help/yondesign/imgs/1645769488413_12.webp" width = "603"/>

<br>
<br>

## 02 数字步骤条

#### 基础步骤条


<img src="https://ncc-pub-ublim.oss-cn-beijing.aliyuncs.com/help/yondesign/imgs/1645769600715_13.webp" width = "998"/>

<br>


#### 样式规则

<br>

在容器中的间距：左右间距最小24px，高度最小12px，最大不做规范限制。

图标与文字的间距：8px，图标大小：32px。

文字样式：14px；常规；

尺寸：宽度自适应，高度固定72px。

<img src="https://ncc-pub-ublim.oss-cn-beijing.aliyuncs.com/help/yondesign/imgs/1645769729844_14.webp" width = "1100"/>

<br>

#### 适配方式

步骤宽度会根据容器宽度自适应。

<br>

#### 极值

步骤最小宽度160px，最大宽度400px，字符超出容器后显示“…”。

<img src="https://ncc-pub-ublim.oss-cn-beijing.aliyuncs.com/help/yondesign/imgs/1645769820725_15.webp" width = "420"/>

<br>
<br>

## 03 面性步骤条

#### 基础步骤条

<img src="https://ncc-pub-ublim.oss-cn-beijing.aliyuncs.com/help/yondesign/imgs/1645769942189_16.webp" width = "986"/>

<br>
<br>
<br>


#### 辅助信息步骤条

解释说明文字不折行，多于容器显示“…”

<img src="https://ncc-pub-ublim.oss-cn-beijing.aliyuncs.com/help/yondesign/imgs/1645770016485_17.webp" width = "986"/>

<br>


#### 样式规则

容器左右边距最小24px，上下最小边距12px，步骤间距：-4px。

圆角：4px，图标：12px，步骤名称与顺序图标间距：8px，步骤名称与状态图标间距：4px，步骤条高度：36px。

<img src="https://ncc-pub-ublim.oss-cn-beijing.aliyuncs.com/help/yondesign/imgs/1645770115383_18.webp" width = "1064"/>


<br>
<br>


#### 适配方式

步骤宽度会根据容器宽度自适应。

<br>
<br>

#### 极值

##### 最小值

单个步骤的最小值为160px，显示不下的文字显示“…”。
步骤条总宽度达到最大值之后（每个步骤的最小值压缩到到最小的160px后，步骤条总体宽度仍然超过外层容器宽度），显示不下的步骤会以【更多】的方式显示。
> “更多”特性暂未实现（影响性能）。

<br>

<img src="https://ncc-pub-ublim.oss-cn-beijing.aliyuncs.com/help/yondesign/imgs/1646826628161_编组 6.png" width = "1000"/>

<br>
<br>
<br>

##### 最大值

单个步骤的最大值为480px。
若无法占满外层容器，则在容器内居中显示。步骤条宽度达到最小值后（每个步骤的最大值拉伸到最大的480px后，步骤条总体宽度仍然不能占满外层容器宽度），不继续缩小。

<img src="https://ncc-pub-ublim.oss-cn-beijing.aliyuncs.com/help/yondesign/imgs/1646826684003_编组 7.png" width = "1200"/>

<br>
<br>

## 状态展示


<img src="https://ncc-pub-ublim.oss-cn-beijing.aliyuncs.com/help/yondesign/imgs/1645771822288_21.webp" width = "1042"/>

<br><br><br><br>

配置文档：
https://www.yuque.com/yonbip/web/fq85qx 
