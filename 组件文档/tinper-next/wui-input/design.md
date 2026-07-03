---
tags:
  - TinperNext
  - input组件
---
# 一、布局结构
默认的输入框组件只包含占位符+输入框，其他内容&功能为扩展样式
![](https://ncc-pub-ublim.oss-cn-beijing.aliyuncs.com/help/yondesign/imgs/1700133495890_输入框-1.png)

## 1.1 容器（必要项）
- 定义：用户可以输入数据的交互区域，通常采用文本、数字或日期的形式。
- 目的：它是用户交互并输入所需输入的主要空间。
- 设计技巧：1）提供足够的宽度和高度，以便舒适的输入输入；2）使用适当的验证状态（例如，边框、颜色、工具提示）来指示输入错误或成功。
## 1.2 标签（必要项）
- 定义：显示在输入字段附近的文本或视觉描述，提供有关目的或预期输入的清晰说明或提示。
- 目的：它是用户交互并输入所需输入的主要空间。‘
- 设计技巧：1）可以左右布局，也可以上下布局；2）上下布局多用于字段长度不可控时，例如多语场景；
## 1.3 占位符（建议有）
- 定义：输入框中显示的临时文本，以向用户提示输入框预期的内容或格式。它通常显示为浅灰色的文本，并在用户开始输入时自动清除。
- 目的：向用户提供关于输入框期望内容的提示，例如示例文本、格式要求或范围值。帮助用户更好地理解需要提供的信息，并填写正确的数据
- 设计技巧：1）易于区分。确保占位符文本与实际用户输入的文本有明显的区别；2）消失机制。在用户开始输入时自动消失，确保不会干扰或阻碍输入；3）文案不与标签重复，如有需要则进行详细说明
![](https://ncc-pub-ublim.oss-cn-beijing.aliyuncs.com/help/yondesign/imgs/1700131967438_输入框-2.png)

## 1.4 帮助/提示文本（可选）
- 定义：对输入字段的补充信息或指导，用来帮助用户正确的输入数据，具体位置不限，可以显示在输入框右侧或下方，也可以以图标的方式显示在输入框右侧；
- 目的：帮助或提示文本可以提供与输入相关的建议、提示或解释，帮助用户准确地完成输入。
- 设计技巧：1）可以仅显示图标，悬停时显示内容；也可以把帮助内容平铺在右侧或下方；2）帮助信息可以一直存在，也可以只出现在“正在输入”或“完成输入”的状态；3）对于整体录入项的说明放在label后方，对输入框中的内容解释说明 放在输入框后方或下方
![](https://ncc-pub-ublim.oss-cn-beijing.aliyuncs.com/help/yondesign/imgs/1700132012184_输入框-3.png)

## 1.5 前缀图标（可选）
- 定义：用来描述输入框中可输入的内容及格式（如：账号、密码）；
- 目的：可以提供额外的上下文，代表不同的输入类型，或提供与输入字段相关的补充操作。
- 设计技巧：1）使用清晰且可识别的图标来有效传达其预期含义；2）利用颜色或大小变化来指示不同的状态或相互作用。

## 1.6 后缀图标（可选）
- 定义：根据业务场景决定，点击后触发不同的功能。例如：搜索、清除、下拉、参照等；
- 目的：触发操作类功能
- 设计技巧：1）考虑使用工具提示或微交互来提供与图标相关的附加信息或功能；2）利用颜色或大小变化来指示不同的状态或相互作用。

## 1.7 前置、后置标签（可选）
- 定义：在输入框前后添加的预置内容，常用于固定格式的内容。例如：邮箱、网址、计数单位
- 目的：减少用户的手动录入，避免出错；
- 设计技巧：1）标签效果与输入后的文本样式相同；2）与输入内容直接增加分割线，区分预置内容与输入内容；

## 1.8 重置控制（建议有）
- 定义：通常放在输入字段右侧的小按钮或图标，通常由“X”符号表示，可以显示在最右侧/其他图标交替出现/显示在其他功能图标的左侧；
- 目的：清除按钮允许用户快速删除他们在输入字段中输入的内容，从而更容易重新开始或进行更正。
- 设计技巧：1）包含一个清除按钮。允许用户删除或重置输入；2）使用视觉提示（例如颜色变化或悬停效果）来指示交互性；3）按下清除按钮后提供清晰的反馈或确认。

# 二、输入状态
输入框状态分为：默认态，悬停态，聚焦态，只读态，禁用态，浏览态，报错，警告，成功。
![](https://ncc-pub-ublim.oss-cn-beijing.aliyuncs.com/help/yondesign/imgs/1700132048161_输入框-4.png)

## 2.1 默认状态
输入组件首次加载或未发生用户交互时的初始外观和行为，考虑使用占位符文本来提供预期输入格式的示例或描述。
## 2.2 悬停状态
当用户将光标悬停在输入组件上时发生的视觉变化，通过更改边框颜色来增强悬停状态；也可在鼠标悬停时提供工具提示或附加信息，为用户提供上下文或指导。
![](https://ncc-pub-ublim.oss-cn-beijing.aliyuncs.com/help/yondesign/imgs/1700132062668_输入框-5.png)

## 2.3 聚焦状态
当用户单击或点击输入字段时，会进入聚焦状态。通过边框颜色变化与周围环境增加对比度，也可以考虑增加文本的字重来提高可读性和焦点。
## 2.4 只读状态
系统预置且不可修改的字段，或关联组件带出的字段不可修改时，为只读态。只读态不允许编辑，但是可以复制输入框中的内容。
![](https://ncc-pub-ublim.oss-cn-beijing.aliyuncs.com/help/yondesign/imgs/1700132080333_输入框-6.png)

## 2.5 禁用状态
禁止用户在字段内编辑或输入数据。最好能提供工具提示或悬停文本来解释输入字段被禁用的原因或提供有关如何启用它的指导，考虑调整光标以指示该字段不可单击或不可编辑。
![](https://ncc-pub-ublim.oss-cn-beijing.aliyuncs.com/help/yondesign/imgs/1700132093336_输入框-7.png)

## 2.6 浏览态
一般用于详情页的数据展示
## 2.7 报错状态
当用户提供无效或不正确的信息时，就会出现错误状态。在输入字段附近用图标或符号示意，显示简洁明确的错误消息，指定问题并提供纠正指导
![](https://ncc-pub-ublim.oss-cn-beijing.aliyuncs.com/help/yondesign/imgs/1700132110369_输入框-8.png)

## 2.8 警告状态（未使用）
当用户提供无效或不正确的信息时，就会出现错误状态。在输入字段附近用图标或符号示意，显示简洁明确的错误消息，指定问题并提供纠正指导
![](https://ncc-pub-ublim.oss-cn-beijing.aliyuncs.com/help/yondesign/imgs/1700132133449_输入框-9.png)

## 2.8 成功状态（未使用）
向用户传达他们的输入或操作已成功完成或处理，在输入字段附近使用简短的成功消息来提供确认和成就感。

# 三、样式扩展
## 3.1 背景色
重新设计输入背景的目的是增强视觉吸引力并使其与界面的整体设计主题保持一致。
![](https://ncc-pub-ublim.oss-cn-beijing.aliyuncs.com/help/yondesign/imgs/1700132146581_输入框-10.png)

## 3.2 边框
可通过API/DTS调整边框的样式
![](https://ncc-pub-ublim.oss-cn-beijing.aliyuncs.com/help/yondesign/imgs/1700132157361_输入框-11.png)

## 3.3 圆角
通过DTS可以控制容器圆角大小，但是要注意过大的圆角半径值会降低输入字段形状的清晰度，可能会影响用户对输入交互区域的识别。
![](https://ncc-pub-ublim.oss-cn-beijing.aliyuncs.com/help/yondesign/imgs/1700132167400_输入框-12.png)

## 3.4 图标
自定义图标可以为用户提供直观的视觉提示，改善沟通和对预期输入目的或操作的理解。通过提供一目了然的上下文和功能来简化用户交互、提高效率并减少认知负荷。
![](https://ncc-pub-ublim.oss-cn-beijing.aliyuncs.com/help/yondesign/imgs/1700132179645_输入框-13.png)

## 3.5 标签
优化标签定位有助于最大化可用空间，特别是在布局受限或较小的屏幕上。上下布局适用于多语场景。
![](https://ncc-pub-ublim.oss-cn-beijing.aliyuncs.com/help/yondesign/imgs/1700132194297_输入框-14.png)

# 四、功能扩展
## 4.1 搜索输入
搜索输入帮助用户能够搜索系统或网站内的特定内容。
![](https://ncc-pub-ublim.oss-cn-beijing.aliyuncs.com/help/yondesign/imgs/1700132206624_输入框-15.png)

## 4.2 密码输入
允许用户安全地输入密码或 PIN 等敏感信息
![](https://ncc-pub-ublim.oss-cn-beijing.aliyuncs.com/help/yondesign/imgs/1700132217230_输入框-16.png)

## 4.3 数字框
方便数字数据输入与增量和减量功能。详情可查看：[数字框](https://yondesign.yonyou.com/website/#/detail/component/wui-input-number/bip "数字框")
![](https://ncc-pub-ublim.oss-cn-beijing.aliyuncs.com/help/yondesign/imgs/1700132239460_输入框-17.png)

## 4.4 下拉框
显示选项列表，元素可展开以显示可用选项。详情可查看：[下拉框](https://yondesign.yonyou.com/website/#/detail/component/wui-select/bip "下拉框")
![](https://ncc-pub-ublim.oss-cn-beijing.aliyuncs.com/help/yondesign/imgs/1700132250839_输入框-18.png)

## 4.5 时间
使用户能够输入特定时间，例如用于安排或创建事件。详情可查看：[时间选择器](https://yondesign.yonyou.com/website/#/detail/component/wui-timepicker/bip "时间选择器")
![](https://ncc-pub-ublim.oss-cn-beijing.aliyuncs.com/help/yondesign/imgs/1700132265303_输入框-19.png)

## 4.6 日期
允许用户输入日期，例如预约或输入出生日期。详情可查看：[日期选择器](https://yondesign.yonyou.com/website/#/detail/component/wui-datepicker/bip "日期选择器")
![](https://ncc-pub-ublim.oss-cn-beijing.aliyuncs.com/help/yondesign/imgs/1700132275091_输入框-20.png)

## 4.7 多行文本
允许用户输入段落性文字，并可对输入字符做控制。
![](https://ncc-pub-ublim.oss-cn-beijing.aliyuncs.com/help/yondesign/imgs/1700132285322_输入框-21.png)
