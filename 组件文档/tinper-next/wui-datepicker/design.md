---
tags:
  - TinperNext
  - datepicker组件
---
# 一、使用场景
#### 以下场景使用
- 单一日期选择：需要用户输入或选择一个具体的日期，如生日、纪念日、预约日期等；
- 日期范围选择：用户需要选择一个起始日期和结束日期，如旅行日期、事件持续时间等。

#### 以下场景请勿使用
- 用户无需选择日期：如果用户的操作与日期无关，或日期不是必要信息，就无需使用日期选择器；
- 需要选择或输入时间时，请使用[时间选择器](https://yondesign.yonyou.com/website/#/detail/component/wui-timepicker/bip "时间选择器")；
- 如果需要保持日历持续可见或日期需要添加活动或事件信息时，请使用[日历](https://yondesign.yonyou.com/website/#/detail/component/wui-calendar/other "日历")；
<br>

# 二、样式规则
## 2.1 数据结构
![](https://ncc-pub-ublim.oss-cn-beijing.aliyuncs.com/help/yondesign/imgs/1722502391130_日期-1.png)
#### 1）触发器（必有）
- 默认触发器提供占位文案，例如：YYYY-MM-DD（具体显示内容，根据日期面板类型决定）；
- 若触发器允许手动输入，则左侧为内容输入区，输入内容后自动补充分隔符；右侧图标为选择器按钮，点击后显示日期面板；
- 若触发器不允许手动输入，则整体均为选择热区，点击触发器任意位置即显示日期面板。

#### 2）导航区（从左至右）（必有）
- 默认定位至当日所在年月面板+初始时间（可选），可切换年月日；
- 双箭头（左）：选择上一个年份，例如当前是2024年5月，点击后面板变为2023年5月；
- 单箭头（左）：选择上一个月份，例如当前是2024年5月，点击后面板变为2024年4月；
- 年月下拉：上下滚动左侧可切换年份；上下滚动右侧可切换月份，共12个月可选择；
- 双箭头（右）：选择下一个年份，例如当前是2024年5月，点击后面板变为2025年5月；
- 单箭头（右）：选择下一个月份，例如当前是2024年5月，点击后面板变为2024年6月；

#### 3）日期时间面板（必有）
- 展示年/月/日数据，用户可在此面板选择日期时间；
- 今日：默认定位至今日，今日与其他日期差异化显示；
- 非本月：非本月日期颜色变灰，降低视觉重量，点击后面板切换至选中日期所在月份；

#### 4）按钮区（可选）
- 按需配置。默认日期选择无按钮区；日期区间选择、日期时间选择、日期时间区间选择有按钮区；
- 快捷选择：可根据需要配置例如「近三天、近一周、今天、明天、至过去、至未来」等快捷选择按钮；
- 确定：当用户点击「确定」是，日期面板关闭，所选日期时间显示在触发器中，点击面板外区域等同确定；
- 取消：当用户点击「取消」时，本次录入字段取消，回到上一次操作

## 2.2 组件类型
![](https://ncc-pub-ublim.oss-cn-beijing.aliyuncs.com/help/yondesign/imgs/1722502405152_日期-2.png)
### 2.2.1 日期选择器
![](https://ncc-pub-ublim.oss-cn-beijing.aliyuncs.com/help/yondesign/imgs/1722502413442_日期-3.png)
### 2.2.2 日期区间选择器
![](https://ncc-pub-ublim.oss-cn-beijing.aliyuncs.com/help/yondesign/imgs/1722502422626_日期-4.png)
### 2.2.3 日期时间选择器
![](https://ncc-pub-ublim.oss-cn-beijing.aliyuncs.com/help/yondesign/imgs/1722502430520_日期-5.png)
### 2.2.4 日期时间区间选择器
![](https://ncc-pub-ublim.oss-cn-beijing.aliyuncs.com/help/yondesign/imgs/1722502437582_日期-6.png)
## 2.3 内容显示区
![](https://ncc-pub-ublim.oss-cn-beijing.aliyuncs.com/help/photo/9e0d8f6d-a15e-4404-b231-abf02fbe9842.png)
## 2.4 交互规则
![](https://ncc-pub-ublim.oss-cn-beijing.aliyuncs.com/help/yondesign/imgs/1722502451847_日期-8.png)
# 三、扩展规则
## 3.1 日期&区间精度可配置
![](https://ncc-pub-ublim.oss-cn-beijing.aliyuncs.com/help/yondesign/imgs/1722502461503_日期-9.png)
![](https://ncc-pub-ublim.oss-cn-beijing.aliyuncs.com/help/yondesign/imgs/1722502469035_日期-10.png)
## 3.2 快捷选择功能可配置
可根据需求扩展，可配置昨天、明天、上周、上月、去年等，点击后以「今日」为基础，自动选择对应的时间段并关闭面板
![](https://ncc-pub-ublim.oss-cn-beijing.aliyuncs.com/help/yondesign/imgs/1722502475727_日期-11.png)
## 3.3 选择范围可配置
- 禁止选择部分日期和时间：初始状态即设置好需要被禁用的日期和时间，操作面板时该日期为禁用状态；
- 限制动态的日期区间选择：适用于区间选择，默认全部日期均可被选择，选择开始时间后，限制结束时间的可选范围；

![](https://ncc-pub-ublim.oss-cn-beijing.aliyuncs.com/help/yondesign/imgs/1722502488042_日期-12.png)
## 3.4 日期格式可配置
- 年月日顺序可配置：默认为年月日，可配置为月日年获日月年，满足国际化需求
- 分割符可配置：默认为“-”，可配置为“/”、“*”等

![](https://ncc-pub-ublim.oss-cn-beijing.aliyuncs.com/help/yondesign/imgs/1722502497999_日期-13.png)

<code>最近更新时间：2024-08-01 ｜ 撰稿人：yaohrong</code>
