---
tags:
  - TinperNext
  - cascader组件
---
# 一、使用场景
##### 以下场景使用
- 当数据集具有明显的层级结构时；
- 当用户需要通过多个步骤来精确地选择一个选项时；
- 当需要减少用户一次性面对的选项数量，以避免信息过载时。

##### 以下场景请勿使用
- 当选项数量较少，且没有层级关系时；
- 当用户需要快速浏览所有选项时；
- 大数据量，需要滚动十几屏以上才能看全所有数据，建议使用级联分组。

# 二、布局结构
级联选择器构成包含：1）选择器（必有）；2）下拉面板（必有），承载选项列表及层级展示区。
![](https://ncc-pub-ublim.oss-cn-beijing.aliyuncs.com/help/yondesign/imgs/1714025062271_级联-1.png)

# 三、菜单层级
建议层级不要超过4级，过深的层级不利于数据查看与选择。如果层级过深建议使用[树选择组件](https://yondesign.yonyou.com/website/#/detail/component/wui-treeselect/bip "树选择组件")。
![](https://ncc-pub-ublim.oss-cn-beijing.aliyuncs.com/help/yondesign/imgs/1714025083344_级联-2.png)

# 四、组件状态
## 4.1 选择器
详细的组件状态规范可查看[输入框组件](https://yondesign.yonyou.com/website/#/detail/component/wui-input/design "输入框组件")设计指南
![](https://ncc-pub-ublim.oss-cn-beijing.aliyuncs.com/help/yondesign/imgs/1714025154667_级联-3.png)

## 4.2 下拉面板
![](https://ncc-pub-ublim.oss-cn-beijing.aliyuncs.com/help/yondesign/imgs/1714025167061_级联-4.png)

# 五、自适应规则
面板最小宽度为120px，最大宽度为180px，在这个范围内面板宽度可根据内容宽度自适应变化。最大最小宽度可根据业务需求自定义修改。
![](https://ncc-pub-ublim.oss-cn-beijing.aliyuncs.com/help/yondesign/imgs/1714025182564_级联-5.png)

# 六、数据规则
## 6.1 选择框
- 单选模式下，文字超出内容区则截断处理显示「…」，鼠标在输入框内悬停时，显示全部信息；
- 多选模式下，单个tag文字超出8个字（字数可根据业务修改）截断处理，显示7+「…」，鼠标在该标签处悬停时显示该tag的全部信息；
- 多选模式下，tag数量超出输入框后，最后一个tag显示剩余数量，悬停时显示输入框内全部信息；
- 最后一个tag内容可自定义修改，例如「+2」改为「more」。

![](https://ncc-pub-ublim.oss-cn-beijing.aliyuncs.com/help/yondesign/imgs/1714025231889_级联-6.png)

## 6.2 下拉面板
下拉面板中的选项不允许折行，超出显示区域后显示「…」，鼠标悬停时显示全部信息
![](https://ncc-pub-ublim.oss-cn-beijing.aliyuncs.com/help/yondesign/imgs/1714025242007_级联-7.png)

# 七、交互规则
## 7.1 单选
- 点击选择框打开下拉面板；
- 点击父级，逐级展开子级面板；
- 点击末级数据时选择框内回显全部内容并收起下拉面板；

![](https://ncc-pub-ublim.oss-cn-beijing.aliyuncs.com/help/yondesign/imgs/1714025260289_级联-8.png)

## 7.2 多选
- 点击选择框打开下拉面板；
- 点击父级，逐级展开子级面板；
- 点击父级的多选框，同时选中父级+该父级下所有子级；
- 父级内的子级没有全部选中时，父级为半选状态；
- 选完末级数据后，点击面板外其他区域，收起下拉面板，并回显标签至选择框中。

![](https://ncc-pub-ublim.oss-cn-beijing.aliyuncs.com/help/yondesign/imgs/1714025283889_级联-9.png)

# 八、扩展规则
## 8.1 自定义图标
- 自定义选择框后缀图标参数：suffixIcon；
- 自定义次级菜单展开图标参数：expandIcon；
- 无特殊情况不建议使用。

![](https://ncc-pub-ublim.oss-cn-beijing.aliyuncs.com/help/yondesign/imgs/1714025303583_级联-10.png)

## 8.2 搜索
- 在选择框中显示搜索框API参数：showSearch；类型：boolean；
- 关键词匹配逻辑，可根据业务需要选择任意一级，层级中匹配到多个关键词，根据层级分别显示。

![](https://ncc-pub-ublim.oss-cn-beijing.aliyuncs.com/help/yondesign/imgs/1714025322469_级联-11.png)

## 8.3选择框内容回填时机
- 默认交互：选择末级数据后，所选数据才会回显到选择框里；
- 配置项：通过API参数「changeOnSelect」，空值选择每级菜单时选择框中的选项值都会发生变化。

![](https://ncc-pub-ublim.oss-cn-beijing.aliyuncs.com/help/yondesign/imgs/1714025337580_级联-12.png)

## 8.4 次级菜单的展开方式
- 默认交互：点击选项区域展开次级菜单；
- 配置项：可通过API参数「expandTrigger=hover」配置为鼠标移入选项区域即展开次级菜单

![](https://ncc-pub-ublim.oss-cn-beijing.aliyuncs.com/help/yondesign/imgs/1714025353553_级联-13.png)

## 8.5 分隔符自定义
- 默认样式：默认分隔符为「/」；
- 配置项：可通过API参数「separator」配置为其他符号。

![](https://ncc-pub-ublim.oss-cn-beijing.aliyuncs.com/help/yondesign/imgs/1714025371541_级联-14.png)

## 8.6 多选
- 可通过API参数「multiple」配置checkbox，支持多选节点；
- 可通过API参数「showCheckedStrategy」控制父子级菜单之间的联动关系；

![](https://ncc-pub-ublim.oss-cn-beijing.aliyuncs.com/help/yondesign/imgs/1714025388033_级联-15.png)

## 8.7 禁用父级，可展开子级
禁用数据时允许仅禁用checkbox，下级可点开查看；父级禁用后所有子级均被禁用。
![](https://ncc-pub-ublim.oss-cn-beijing.aliyuncs.com/help/yondesign/imgs/1714025406361_级联-16.png)

# 相似组件
| 组件名  | 何时使用  |
| ------------ | ------------ |
| [级联分组](https://yondesign.yonyou.com/website/index.html#/pro/component/GroupCascader/examples "级联分组")  | 数据量较多，需要将数据平铺及分组  |
| [树选择](https://yondesign.yonyou.com/website/index.html#/detail/component/wui-treeselect/bip "树选择")  | 用于承载有父子关系的结构化内容，提供内容层级的展示  |
| [输入框](https://yondesign.yonyou.com/website/index.html#/detail/component/wui-input/bip "输入框")  | 基础的表单录入组件  |

<code>最近更新时间：2024-04-25 ｜ 撰稿人：yaohrong</code>
