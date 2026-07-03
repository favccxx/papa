---
tags:
  - TinperNext
  - checkbox组件
---
# 一、使用场景
##### 以下场景使用
- 多选项选择：当需要用户从多个选项中选择一个或多个时，使用checkbox是合适的；
- 独立选项：每个checkbox选项应该是互相独立的，表示用户可以单独选择或取消选择；
- 状态切换：checkbox常用于表示一个选项的开关状态，如“我同意服务条款”。

##### 以下场景请勿使用
- 单选选择：如果只需要选择一个选项，使用单选按钮[（radio）](https://yondesign.yonyou.com/website/#/detail/component/wui-radio/bip "（radio）")更为合适；
- 选项多于5个且无需平铺展示所有选项时，建议使用下拉框[（select）](https://yondesign.yonyou.com/website/#/detail/component/wui-select/bip "（select）")；
- 需要为“是/否”或“开/关”类型的决策提供两个选项时，建议使用开关[（switch）](https://yondesign.yonyou.com/website/#/detail/component/wui-switch/other "（switch）")。

# 二、样式规则
## 2.1 数据结构
### 2.1.1 多选框
用户可以勾选任意数量的选项。适用于表单、问卷调查、偏好设置、选项内容较长的场景。
![](https://ncc-pub-ublim.oss-cn-beijing.aliyuncs.com/help/yondesign/imgs/1714115082998_多选-1.png)

### 2.1.2 多选按钮（暂未实现）
适用于有宽度限制且选项内容较少时使用，例如查询区、表单头部等场景。仅用于水平布局。
![](https://ncc-pub-ublim.oss-cn-beijing.aliyuncs.com/help/yondesign/imgs/1714115091980_多选-2.png)

## 2.2 组件状态
多选框常见的3种状态为：未选中、选中和半选状态，半选状态多用于表格、树、级联等场景中。
![](https://ncc-pub-ublim.oss-cn-beijing.aliyuncs.com/help/yondesign/imgs/1714115101335_多选-3.png)

## 2.3 极值规则
- **多选框-单个选项** ：默认不限制最大宽度，若超出父级容器则被截断，显示「…」，鼠标悬停时显示全部内容；
- **多选框-成组极值** ：当选项数量超出父级容器后，显示下拉按钮，点击下拉可查看剩余选项内容；【需自行扩展下拉按钮】
- **多选按钮-单个选项** ：最多可显示8个字，超出后显示「…」，鼠标悬停时显示全部内容；
- **多选按钮-成组极值** ：当选项数量超出父级容器后，显示下拉按钮，点击下拉可查看剩余选项内容；【需自行扩展下拉按钮】<br>

![](https://ncc-pub-ublim.oss-cn-beijing.aliyuncs.com/help/yondesign/imgs/1714115110370_多选-4.png)

## 2.4 自适应规则
- 多选框：宽度可根据标签内容自适应，高度固定；
- 多选按钮：宽度可根据标签内容自适应，保持左右内边距8px，高度固定。<br>

![](https://ncc-pub-ublim.oss-cn-beijing.aliyuncs.com/help/yondesign/imgs/1714115120010_多选-5.png)

# 三、布局规则
## 3.1 水平布局
- 空间限制：当垂直空间受限，但水平空间较为充足时，水平布局可以有效地利用空间；
- 快速浏览：如果用户需要快速浏览和选择多个选项，水平布局可以提供更好的视觉效果，用户可以一目了然地看到所有选项；
- 紧凑的表单：在需要节省空间的紧凑表单中，水平布局可以减少页面的滚动，使得表单更加紧凑；
- 简单的选择：当选项之间没有明显的层次或顺序要求，且用户可以轻松地区分每个选项时；
- 阅读习惯：对于大多数西方语言，水平布局符合人们从左到右的阅读习惯。<br>

![](https://ncc-pub-ublim.oss-cn-beijing.aliyuncs.com/help/yondesign/imgs/1714115127584_多选-6.png)

## 3.2 垂直布局
- 大量选项：当有较多选项需要展示时，垂直布局可以更好地组织这些选项，避免拥挤；
- 清晰的层级：如果选项之间存在某种层级关系或顺序，垂直布局可以帮助用户理解这种结构；
- 有限的水平空间：在水平空间受限的情况下，垂直布局可以避免选项之间的间距过小，提高可读性；
- 详细的说明：如果每个选项都需要额外的描述或辅助文本，垂直布局可以为每个选项提供足够的空间；
- 垂直布局仅适用于多选框类型。<br>

![](https://ncc-pub-ublim.oss-cn-beijing.aliyuncs.com/help/yondesign/imgs/1714115134565_多选-7.png)

# 四、扩展规则
## 4.1 搭配 Typography 组件使用（需自行组合使用）
多选框大部分场景下需要搭配 label 使用，领域可根据需要自行组合，或使用表单组件均可。
![](https://ncc-pub-ublim.oss-cn-beijing.aliyuncs.com/help/yondesign/imgs/1714115144993_多选-8.png)

## 4.2 外部控制
允许外部元素，例如按钮、多选框，控制内部的多选选项组。
![](https://ncc-pub-ublim.oss-cn-beijing.aliyuncs.com/help/yondesign/imgs/1714115153892_多选-9.png)

## 4.3 带有描述信息的复选框（需自行扩展）
checkbox下方或旁边可以包含辅助文本，为用户选择提供额外的上下文或说明；
可以选择给单个选项添加辅助文本，或给成组信息添加辅助文本。
![](https://ncc-pub-ublim.oss-cn-beijing.aliyuncs.com/help/yondesign/imgs/1714115162353_多选-10.png)

## 4.4 搭配帮助提示（仅使用表单时支持）
checkbox旁边可以放置问号图标或其他帮助提示标识，用户悬停或点击时显示更多信息，帮助用户理解选项含义
![](https://ncc-pub-ublim.oss-cn-beijing.aliyuncs.com/help/yondesign/imgs/1714115170330_多选-11.png)

## 4.5 搭配图片使用
通过多选框+图片相结合的展示方式，更容易理解自己正在选择什么。例如看到同事照片和信息的多选框，可以更清楚明确的分配任务。
![](https://ncc-pub-ublim.oss-cn-beijing.aliyuncs.com/help/yondesign/imgs/1714115178112_多选-12.png)

## 4.6 控制其他内容的显隐（需自行扩展）
在表单中，checkbox的选择可以控制其他表单项的显示或隐藏，实现条件渲染。例如，如果用户选择了特定的选项，表单可以展开更多相关字段。
![](https://ncc-pub-ublim.oss-cn-beijing.aliyuncs.com/help/yondesign/imgs/1714115185759_多选-13.png)

# 相似组件
| 组件名  |  何时使用 |
| ------------ | ------------ |
| [单选](https://yondesign.yonyou.com/website/#/detail/component/wui-radio/bip "单选")  | 当用户需要从一组互斥选项中选择一个时，单选按钮是合适的选择  |
| [下拉框](https://yondesign.yonyou.com/website/#/detail/component/wui-select/bip "下拉框")  | 适用于用户需要从预定义的列表中选择一个选项，尤其是当选项数量较多时  |
| [开关](https://yondesign.yonyou.com/website/#/detail/component/wui-switch/other "开关")  | 用于表示一个功能的开启或关闭状态，常用于设置中快速切换选项  |
| [排版](https://yondesign.yonyou.com/website/#/detail/component/wui-typography/bip "排版")  | 作为文本使用，可与表单类组件搭配使用，也可单独使用  |

<code>最近更新时间：2024-04-26 ｜ 撰稿人：yaohrong</code>

