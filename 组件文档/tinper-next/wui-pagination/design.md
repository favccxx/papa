---
tags:
  - TinperNext
  - pagination组件
---
## 1、何时使用<br>
在有大量内容展现需要进行分页加载处理的时候。<br>
## 2、构成<br>
<img src="https://ncc-pub-ublim.oss-cn-beijing.aliyuncs.com/help/yondesign/imgs/1646382465443_编组1.png" width = "510"/><br>
1）总信息数（可选）<br>
2）上下翻页+页码<br>
3）单页展示数设置（可选）<br>
4）快速跳转（可选）<br>
## 3、分类<br>
### 3.1、常规翻页器（数据量大时）<br>
<img src="https://ncc-pub-ublim.oss-cn-beijing.aliyuncs.com/help/yondesign/imgs/1646382610275_编组 2.png" width = "510"/><br>
### 3.2、简单翻页器（数据量小时，可置于局部模块内）<br>
<img src="https://ncc-pub-ublim.oss-cn-beijing.aliyuncs.com/help/yondesign/imgs/1649817711073_编组 11.png" width = "183"/><br>
### 3.3、极简翻页器（数据量非常大时，提升数据加载性能）<br>
<img src="https://ncc-pub-ublim.oss-cn-beijing.aliyuncs.com/help/yondesign/imgs/1649817432231_编组 4.png" width = "183"/><br>
## 4、交互规则<br>
### 4.1、常规翻页器规则<br>
1）当页面数 <= 8 时，直接铺开，无需省略;<br>
2）当页面数 > 8 时，默认展示前 6 页及最后 1 页，中间用…省略;<br>
3）切换到中间页码时，展示第 1 页、最后 1 页，及当前页的前后 2 页;<br>
<img src="https://ncc-pub-ublim.oss-cn-beijing.aliyuncs.com/help/yondesign/imgs/1646382837220_编组 4.png" width = "548"/><br>
### 4.2、简单/极简翻页器规则
1）点击上一页/下一页逐页切换<br>
2）输入页码，刷新列表进入指定页<br>
<img src="https://ncc-pub-ublim.oss-cn-beijing.aliyuncs.com/help/yondesign/imgs/1649817640022_编组 10.png" width = "400"/>
### 4.3、展示数设置规则<br>
1）每页默认显示20条<br>
2）用户设置后每页显示的数据量后，自动保存，下次进入该页面仍然显示上一次设置的条目数<br>
3）下拉列表中条数超过4个时，显示滚动条<br>
<img src="https://ncc-pub-ublim.oss-cn-beijing.aliyuncs.com/help/yondesign/imgs/1646383115965_编组 6.png" width = "512"/><br>
### 4.4、跳转页<br>
1）输入具体页码，enter 或输入框失焦后直接跳转<br>
2）仅允许输入可用页码的数字<br>
## 5、样式规则<br>
尺寸<br>
<img src="https://ncc-pub-ublim.oss-cn-beijing.aliyuncs.com/help/yondesign/imgs/1646882061813_编组 9.png" width = "510"/><br>
状态<br>
<img src="https://ncc-pub-ublim.oss-cn-beijing.aliyuncs.com/help/yondesign/imgs/1646383619405_编组7.png" width = "512"/><br>
