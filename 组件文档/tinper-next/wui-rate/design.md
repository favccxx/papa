---
tags:
  - TinperNext
  - rate组件
---
# 一、使用场景
##### 以下场景使用
- 用户满意度：在电商平台、应用商店或酒店预订网站等，用于收集用户对产品、服务或住宿的满意度；
- 评价系统：在内容平台或社交媒体，允许用户对文章、视频或帖子的质量进行评分；
- 工作评估：在企业内部用于评估员工的工作表现或项目成果；
- 个性化推荐：在推荐系统中，根据用户对不同项的评分，提供个性化的内容或产品推荐；
- 市场调研：在调研问卷中，用于快速收集大量用户的意见和偏好。

##### 以下场景请勿使用
- 非量化反馈：当需要用户提供详细或非量化的反馈时，仅使用评分组件可能不够，可能需要辅以开放性文本框；
- 紧急或严重问题：对于需要详细说明的紧急或严重问题，应避免仅使用评分组件，而应提供更详细的报告机制；
- 专业咨询：在需要专业意见的领域，如法律或医疗咨询，使用评分可能无法充分反映服务的质量；
- 单次事件评价：对于单次发生的、复杂或多维度的事件，简单的评分可能无法全面反映用户的感受；
- 缺乏足够选项：如果评分选项太少，用户可能觉得无法准确表达自己的评价，导致评价系统失去意义；
- 替代方案更合适：在某些情况下，其他反馈机制可能更适合，如直接的反馈表单或满意度调查。

# 二、样式规则
## 2.1 数据结构
- 图标（必有）：用于可视化表示评分等级的元素。通常采用统一的设计风格，以确保用户界面的一致性和美观性。常见图标类型包括星星、心形、表情等；
- 评分值（可选）：用于表示用户评分的具体数值。它是一个关键的数据点，反映了用户对某个对象（如产品、服务或内容）的评价
![](https://ncc-pub-ublim.oss-cn-beijing.aliyuncs.com/help/yondesign/imgs/1715045040285_评分-1.png)

## 2.2 组件状态
评分的状态包含：默认、悬停、点击、只读，只读时禁止鼠标交互。
![](https://ncc-pub-ublim.oss-cn-beijing.aliyuncs.com/help/yondesign/imgs/1715045062248_评分-2.png)

## 2.3 自适应规则
图标个体宽度固定，组件的总宽度会根据配置的图标个数发生变化，高度固定。
![](https://ncc-pub-ublim.oss-cn-beijing.aliyuncs.com/help/yondesign/imgs/1715045073642_评分-3.png)

# 四、扩展规则
## 4.1 图标可配置
允许用户自定义评分组件中使用的图标，如将星级图标替换为其他形状或表情符号，以适应不同的应用场景和品牌形象。（配置API：character）
![](https://ncc-pub-ublim.oss-cn-beijing.aliyuncs.com/help/yondesign/imgs/1715045087556_评分-4.png)

## 4.2 文案可配置
用户可以根据需要更改评分组件旁边的提示文案或辅助说明，提供更具体的指导或反馈。（配置API：onChange和onHoverChange的使用）
![](https://ncc-pub-ublim.oss-cn-beijing.aliyuncs.com/help/yondesign/imgs/1715045127193_评分-5.png)

## 4.3 颜色可配置
评分组件中图标的颜色可以根据设计需求进行自定义，如更改星级图标的填充颜色以符合品牌色调。（配置API：style）
![](https://ncc-pub-ublim.oss-cn-beijing.aliyuncs.com/help/yondesign/imgs/1715045141411_评分-6.png)

## 4.4 评分图形数量可配置
可以根据需求设置评分组件中的图形数量，如5星、10星或基于其他标准的评价系统。（配置API：count）
![](https://ncc-pub-ublim.oss-cn-beijing.aliyuncs.com/help/yondesign/imgs/1715045153276_评分-7.png)

## 4.5 选中区域可配置
可以自定义评分组件中选中区域的表现，例如，可以选择半星评分或仅允许完整的星级选择。（配置API：allowHalf）
![](https://ncc-pub-ublim.oss-cn-beijing.aliyuncs.com/help/yondesign/imgs/1715045162279_评分-8.png)

## 4.6 搭配输入框使用
评分组件可以与输入框结合，允许用户在提供评分的同时，输入具体的评价或建议。
![](https://ncc-pub-ublim.oss-cn-beijing.aliyuncs.com/help/yondesign/imgs/1715045171372_评分-9.png)

## 4.7 搭配tootips使用
当用户悬停在评分组件的图标上时，可以显示一个tooltip，提供关于该评分选项的额外信息或使用提示。
![](https://ncc-pub-ublim.oss-cn-beijing.aliyuncs.com/help/yondesign/imgs/1715045181682_评分-10.png)
