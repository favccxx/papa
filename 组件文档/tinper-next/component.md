---
tags:
  - TinperNext
---

> 本文档用于描述组件站点菜单/组件元信息的结构与内容：按“分类→ 组件列表”组织。

---

### 基础 General

| 中文名 | 英文名 | 包名(component) | 负责人 | 邮箱 | 详情页(url) | 简介(info) |
| --- | --- | --- | --- | --- | --- | --- |
| 按钮 | Button | wui-button | 张熠辉 | zhangyhak@yonyou.com | `/detail/component/wui-button` | 按钮组件通过点击执行一个具体的行为或动作。 |
| 按钮组 | ButtonGroup | wui-button-group | 张熠辉 | zhangyhak@yonyou.com | `/detail/component/wui-button-group` | 按钮组组件是多个按钮组合容器 |
| 图标 | Icon | wui-icon | 张熠辉 | zhangyhak@yonyou.com | `/detail/component/wui-icon` | 可以快速选择想用的字体图标，几百种图标随意选择 |

---

### 布局 Layout

| 中文名 | 英文名 | 包名(component) | 负责人 | 邮箱 | 详情页(url) | 简介(info) |
| --- | --- | --- | --- | --- | --- | --- |
| 分割线 | Divider | wui-divider | 龚宇靖 | gongyuj@yonyou.com | `/detail/component/wui-divider` |  |
| 栅格布局 | Layout | wui-layout | 李芸芸 | liyuny@yonyou.com | `/detail/component/wui-layout` | <!--Layout--><br/>协助进行页面级整体布局。 |
| 间距 | Space | wui-space | 李芸芸 | liyuny@yonyou.com | `/detail/component/wui-space` | 设置组件之间的间距。 |

---

### 数据录入 DataEntry

| 中文名 | 英文名 | 包名(component) | 负责人 | 邮箱 | 详情页(url) | 简介(info) |
| --- | --- | --- | --- | --- | --- | --- |
| 自动完成 | AutoComplete | wui-autocomplete | 马俊超 | majunch@yonyou.com | `/detail/component/wui-autocomplete` | 根据用户的输入，进行自动匹配显示列表，用户可以进行按需选择自己需要的内容 |
| 级联菜单 | Cascader | wui-cascader | 刘向阳 | lixyang@yonyou.com | `/detail/component/wui-cascader` | 级联选择框。 |
| 多选 | Checkbox | wui-checkbox | 龚宇靖 | gongyuj@yonyou.com | `/detail/component/wui-checkbox` | 代替原生checkbox，从选中选择多个值 |
| 日期 | DatePicker | wui-datepicker | 刘向阳 | lixyang@yonyou.com | `/detail/component/wui-datepicker` | 日期选择框 |
| 表单 | Form | wui-form | 龚宇靖 | gongyuj@yonyou.com | `/detail/component/wui-form` | 需要校验表单数据，提交表单数据时 |
| 输入框 | Input | wui-input | 龚宇靖 | gongyuj@yonyou.com | `/detail/component/wui-input` | 用来代替原生 html 的 input, textarea |
| 输入框组 | InputGroup | wui-input-group | 龚宇靖 | gongyuj@yonyou.com | `/detail/component/wui-input-group` | InputGroup<br/>是包装 Input,InputGroupButton,InputGroupAddon 的元素，实际应用中 InputGroupAddon,InputGroupButton 被集成到 InputGroup 中使用，格式如：InputGroup.Addon,InputGroup.Button |
| 数字框 | InputNumber | wui-input-number | 龚宇靖 | gongyuj@yonyou.com | `/detail/component/wui-input-number` | 数字输入框 |
| 单选 | Radio | wui-radio | 龚宇靖 | gongyuj@yonyou.com | `/detail/component/wui-radio` | 表单中的单选框，代替原生radio |
| 评分 | Rate | wui-rate | 殷熙睿 | yinxirui@yonyou.com | `/detail/component/wui-rate` | 评分组件，对产品的评价评分 |
| 下拉框 | Select | wui-select | 李芸芸 | liyuny@yonyou.com | `/detail/component/wui-select` | 下拉弹出菜单，代替原生的选择器。支持多选、级联、搜索过滤单选和搜索过滤多选与自动填充选择。<br/><br/>## 组件特性<br/><br/>- 支持单选、多选、标签模式<br/>- 支持搜索过滤<br/>- 支持自定义选项<br/>- 支持键盘操作<br/>- 支持虚拟滚动<br/>- 支持可调整大小 |
| 滑块 | Slider | wui-slider | 殷熙睿 | yinxirui@yonyou.com | `/detail/component/wui-slider` | 滑动型输入器，展示当前值和可选范围 |
| 开关 | Switch | wui-switch | 殷熙睿 | yinxirui@yonyou.com | `/detail/component/wui-switch` | 切换开关交互来源于表示用户用于打开或关闭选项的物理开关。 |
| 时间 | TimePicker | wui-timepicker | 刘向阳 | lixyang@yonyou.com | `/detail/component/wui-timepicker` | 时间输入框 |
| 穿梭框 | Transfer | wui-transfer | 马俊超 | majunch@yonyou.com | `/detail/component/wui-transfer` | 两框之间的元素迁移，非常直观且有效，一个或多个元素选择后点击方向按钮转到另一列框中。左栏是“源”，右边是“目标” |
| 树选择 | TreeSelect | wui-treeselect | 李芸芸 | liyuny@yonyou.com | `/detail/component/wui-treeselect` | 类似 Select 的选择控件，可选择的数据结构是一个树形结构时，可以使用 TreeSelect，例如公司层级、学科系统、分类目录等等。<br/><br/>## 组件特性<br/><br/>- 支持单选、多选<br/>- 支持树形数据展示<br/>- 支持搜索过滤<br/>- 支持异步加载<br/>- 支持自定义节点<br/>- 支持虚拟滚动<br/>- 支持可调整大小 |
| 上传 | Upload | wui-upload | 李芸芸 | liyuny@yonyou.com | `/detail/component/wui-upload` | Upload可以将资源（web page,text,picture,video...）传到远程服务器 |

---

### 视图 View

| 中文名 | 英文名 | 包名(component) | 负责人 | 邮箱 | 详情页(url) | 简介(info) |
| --- | --- | --- | --- | --- | --- | --- |
| 头像 | Avatar | wui-avatar | 张熠辉 | zhangyhak@yonyou.com | `/detail/component/wui-avatar` | 用来代表用户或事物，支持图片、图标或字符展示 |
| 标记 | Badge | wui-badge | 马俊超 | majunch@yonyou.com | `/detail/component/wui-badge` | 用来醒目的展示新的或未读的信息条目 |
| 日历 | Calendar | wui-calendar | 李芸芸 | liyuny@yonyou.com | `/detail/component/wui-calendar` | 当数据是日期或按照日期划分时，例如日程、课表、价格日历等，农历等。可以选择日历 |
| 卡片 | Card | wui-card | 殷熙睿 | yinxirui@yonyou.com | `/detail/component/wui-card` | 最基础的卡片容器，可承载文字、列表、图片、段落，常用于后台概览页面 |
| 走马灯 | Carousel | wui-carousel | 张熠辉 | zhangyhak@yonyou.com | `/detail/component/wui-carousel` | 一组轮播的区域，基于 react-slick 实现。 |
| 折叠 | Collapse | wui-collapse | 殷熙睿 | yinxirui@yonyou.com | `/detail/component/wui-collapse` | 带有折叠效果的展示板。 |
| 图片查看器 | Image | wui-image | 李芸芸 | liyuny@yonyou.com | `/detail/component/wui-image` | 图片查看器 |
| 列表 | List | wui-list | 李芸芸 | liyuny@yonyou.com | `/detail/component/wui-list` | 最基础的列表展示，可承载文字、列表、图片、段落，常用于后台数据展示页面。 |
| 进度条 | Progress | wui-progress | 张熠辉 | zhangyhak@yonyou.com | `/detail/component/wui-progress` | 记录进度或动态的显示进度变化。 |
| 表格 | Table | wui-table | 马俊超 | majunch@yonyou.com | `/detail/component/wui-table` | 提供基本的表格功能展示数据 |
| 标签 | Tag | wui-tag | 马俊超 | majunch@yonyou.com | `/detail/component/wui-tag` | 标签组件是一种进行标记和分类的小标签。 |
| 时间轴 | Timeline | wui-timeline | 龚宇靖 | gongyuj@yonyou.com | `/detail/component/wui-timeline` | 常用于当一系列的信息按时间排序的时候或者做个可视化的连接 |
| 树形控件 | Tree | wui-tree | 李芸芸 | liyuny@yonyou.com | `/detail/component/wui-tree` | 文件夹、组织架构、生物分类、国家地区等等，世间万物的大多数结构都是树形结构。使用树控件可以完整展现其中的层级关系，并具有展开收起选择等交互功能 |
| 排版 | Typography | wui-typography | 龚宇靖 | gongyuj@yonyou.com | `/detail/component/wui-typography` | 用于展示标题、段落、文本内容 |

---

### 导航 Navigation

| 中文名 | 英文名 | 包名(component) | 负责人 | 邮箱 | 详情页(url) | 简介(info) |
| --- | --- | --- | --- | --- | --- | --- |
| 固钉 | Affix | wui-affix | 张熠辉 | zhangyhak@yonyou.com | `/detail/component/wui-affix` | 将页面元素钉在可视范围 |
| 锚点 | Anchor | wui-anchor | 张熠辉 | zhangyhak@yonyou.com | `/detail/component/wui-anchor` | 网站导航可以使用 |
| 回到顶部 | Backtop | wui-backtop | 张熠辉 | zhangyhak@yonyou.com | `/detail/component/wui-backtop` | 页面滚动到指定部位，返回到最上边或者指定位置时 |
| 面包屑 | Breadcrumb | wui-breadcrumb | 马俊超 | majunch@yonyou.com | `/detail/component/wui-breadcrumb` | `Breadcrumb` 常用来指定当前页面位置，添加类`active`类激活Breadcrumb.Item. |
| 下拉按钮 | Dropdown | wui-dropdown | 李芸芸 | liyuny@yonyou.com | `/detail/component/wui-dropdown` | 以条形菜单栏和菜单栏中每个菜单项的弹出菜单窗口两部分组成，一般作为应用系统的主菜单使用。 |
| 菜单 | Menu | wui-menu | 张熠辉 | zhangyhak@yonyou.com | `/detail/component/wui-menu` | 菜单对于网站来说很重要，它帮助用户快速地从一个站点跳转到另一个站点。侧导航提供网站的多层次结构 |
| 分页 | Pagination | wui-pagination | 刘向阳 | lixyang@yonyou.com | `/detail/component/wui-pagination` | 用于内容过多，分页显示内容 |
| 步骤条 | Steps | wui-steps | 李芸芸 | liyuny@yonyou.com | `/detail/component/wui-steps` | 当任务复杂或具有子任务的系列一定的序列，我们可以将它分解成几个步骤，让事情变得更容易 |
| 页签 | Tabs | wui-tabs | 龚宇靖 | gongyuj@yonyou.com | `/detail/component/wui-tabs` | 分隔内容上有关联但属于不同类别的数据集合。 |

---

### 反馈 Feedback

| 中文名 | 英文名 | 包名(component) | 负责人 | 邮箱 | 详情页(url) | 简介(info) |
| --- | --- | --- | --- | --- | --- | --- |
| 平面提示 | Alert | wui-alert | 龚宇靖 | gongyuj@yonyou.com | `/detail/component/wui-alert` | 平面提示又称为警告提示，一般会在页面顶部挤占式常驻，多用于危险、警告、紧急等负面情绪当中，需要用户手动点击关闭或不可关闭，不会自动消失,若需背景颜色加深需加`dark`类。 |
| 抽屉 | Drawer | wui-drawer | 殷熙睿 | yinxirui@yonyou.com | `/detail/component/wui-drawer` | 抽屉组件，可以从上下左右这些侧面弹出一个层，显示特定的内容 |
| 空状态 | Empty | wui-empty | 张熠辉 | zhangyhak@yonyou.com | `/detail/component/wui-empty` | 空状态时的展示占位图、当目前没有数据时，用于显式的用户提示。 |
| 异常提示 | ErrorMessage | wui-error-message | 殷熙睿 | yinxirui@yonyou.com | `/detail/component/wui-error-message` | 基于Message组件封装的异常信息提示组件, 用于运行失败时展示异常信息 |
| 消息提醒 | Message | wui-message | 刘向阳 | lixyang@yonyou.com | `/detail/component/wui-message` | 在用户执行操作时，不会中断当前用户操作的前提下，会在全局提示一条反馈的消息。使用频率较高 |
| 模态框 | Modal | wui-modal | 刘向阳 | lixyang@yonyou.com | `/detail/component/wui-modal` | 模态框（Modal）是覆盖在父窗体上的子窗体，位于页面最上层。通常，目的是显示来自一个单独的源的内容，可以在不离开父窗体的情况下有一些互动，子窗体可提供信息、交互，如查看、创建、编辑、向导等 |
| 通知 | Notification | wui-notification | 刘向阳 | lixyang@yonyou.com | `/detail/component/wui-notification` | Notification通知不同于操作类型的信息反馈，是一种主动推送的信息，悬浮面上的提醒，一般用于多个消息同时呈现。 |
| 气泡弹窗 | Popconfirm | wui-popconfirm | 刘向阳 | lixyang@yonyou.com | `/detail/component/wui-popconfirm` | 目标元素的操作需要用户进一步的确认时，在目标元素附近弹出浮层提示，询问用户 |
| 气泡卡片 | Popover | wui-popover | 刘向阳 | lixyang@yonyou.com | `/detail/component/wui-popover` | 点击元素弹出气泡弹出框。<br/><br/>## 何时使用<br/><br/>当目标元素有进一步的描述和相关操作时，可以收纳到卡片中，根据用户的操作行为进行展现。<br/><br/>和 `Tooltip` 的区别是，用户可以对浮层上的元素进行操作，因此它可以承载更复杂的内容，比如链接或按钮等。 |
| 骨架屏 | Skeleton | wui-skeleton | 殷熙睿 | yinxirui@yonyou.com | `/detail/component/wui-skeleton` | 在需要等待加载内容的位置提供一个占位图形组合。 |
| svg图标 | Svgicon | wui-svgicon | 张熠辉 | zhangyhak@yonyou.com | `/detail/component/wui-svgicon` | ## 何时使用<br/><br/>SVG 图标 |
| 文字提示 | Tooltip | wui-tooltip | 刘向阳 | lixyang@yonyou.com | `/detail/component/wui-tooltip` | 需要简单的文字提示 |

---

### 工具 Tool

| 中文名 | 英文名 | 包名(component) | 负责人 | 邮箱 | 详情页(url) | 简介(info) |
| --- | --- | --- | --- | --- | --- | --- |
| 剪贴板 | Clipboard | wui-clipboard | 马俊超 | majunch@yonyou.com | `/detail/component/wui-clipboard` | 剪贴页面内容 |
| 取色器 | ColorPicker | wui-colorpicker | 殷熙睿 | yinxirui@yonyou.com | `/detail/component/wui-colorpicker` | 提供预制色块的取色板 |
| 多语 | Locale | wui-locale | 马俊超 | majunch@yonyou.com | `/detail/component/wui-locale` | Locale组件，在使用时，需要将你的App跟组件包裹起来。这样才能影响到所有使用的组件。 |
| 全局化配置 | ConfigProvider | wui-provider | 刘向阳 | lixyang@yonyou.com | `/detail/component/wui-provider` | ConfigProvider 组件，在使用时，需要将你的 App 跟组件包裹起来。这样才能影响到所有使用的子组件。 |


