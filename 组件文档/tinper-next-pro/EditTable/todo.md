---
tags:
  - TinperNextPro
  - EditTable组件
---
# EditTable 编辑表格

### api命名


- 高阶组件嵌套的大数据

tinper 底层内部定api规则，内部嵌套


- 暴露方法命名

数据：data
新增：add
编辑：edit
删除：delete

键：keys
数据：data


获取选中行key: getSelectedRowKeys
获取选中行的数据：getSelectedRowData
设置选中： setSelectedRowKeys
获取当前表格数据：getDataSource
清除选中项：clearSelectedRowKeys
删除数据：deleteData



1，支持基础扩展类型
2，| operationItems   | 操作列按钮配置  如果有 deleteInfo配置，默认操作列中存在删除按钮      | [object,string]  object:{text:'buttonName'//按钮名称,event:onClick//点击事件, otherProps:{}//button的其他配置},string类型只支持'delete'  | -           | 1.0  |
| operationType    | 操作列类型  'button'/'link'/function(operationItems,record)=>{ReactNode}参数1：处理后的操作配置参数2：当前行数据                       | string /function                  | 'button'        | 1.0  |
| operationTypeProps  | 操作列的其他配置 {maxCount:3,//配置操作列最多显示数量，超出在更多的下拉中进行显示}                 | object                  |    {maxCount:3}      | 1.0  |
operationClick
3,编辑触发方式.click/trigger
4,editAbled ,支持function

5，请求json格式，返回格式


1，文档格式整理
2, 确认最后一列宽度
3，分页



#### 0825

- 默认展开受大数据组件影响
- isBigData影响数据复制
- 树形数据上移下移
- 校验逻辑



### 
- 编辑行这行的数据应该缓存一份，还要有一份数据应该实时绑定
  · 缓存新数据，绑定旧数据
    · 
  · 缓存旧数据，绑定新数据


1, 树形数据编辑的样式问题 //  需要tinper支持属性，加入类名
2, 编辑表格返回最新数据 // 1
3, 校验返回再校验 ===> 外部校验
4, 新增行加了大数据的一些特性，整个表格渲染报错
5, 取消，判断新增还是旧有的，新增的话直接删除
6, 增加添加子节点功能 // 1
7, rowActiveKey 样式背景确认  // tinper已支持
8, 正则
9, 取消时报错信息清除 // 1
10, 新增直接保存验证问题
11, 新增行给默认值    // TODO
12, 增加错误提示，不要重复写逻辑，调用自身方法
13, 参数option传递，声明类型, callback
14, 校验优先级问题，串行
15, callback没调用的异常处理
16, 强管控 vs 弱管控，不校验通过也可保存
17, 二次校验
18, 新增验证是否存在相同的key


场景1，saveRowData({a:1,b:2,c:3,d:4}) =>1\2\3\4 // 单行整体更新
saveRowData({a:1,b:2}) => 1\2\null\null


saveRowData({a:1,b:2,c:3,d:4}) =>1\2\3\4
场景2: saveMutilCell({a:7,b:8}) =>7\8\3\4// 单行局部更新

场景3: 更新指定列的全部单元格数据
场景4: 更新单个单元格
场景4: 更新指定列部分单元格

右键菜单（支持定制内置选择 + 额外传入）=> 参考operationItems
1，置顶（树形本级）
2，置底（树形本级）
3，向上填充 => n行(最大行数验证) 
4，向下填充 => n行(最大行数验证) 



// 编辑态 -> 查看态 ，验证 + 更新（内部）

popMenu
### 校验

- 编辑表格不做强校验，可以保存不符合规则的数据，需要实时给出错误提示
- onchang改变的数据还是需要缓存一份数据, 取消时候需要还原
  




### 联调
- 新增取消没有删除 // 1
- 验证支持promise
- 验证信息里面行从不合法改合法没有删除干净 // 1
- 新增数据编辑状态下无法删除这条数据 // 1
- treedata 的 patternMsg 未生效 // 1
- getAddRowKeys不生效 // 1
- 编辑表格的行拖动后，表的数据没变化
- hover触发编辑保存问题







### 0920

- 下拉组件：column配置标志字段，'label' | 'value', 内部知道data传进来的是value还是lable
- hoverContent全部固定，样式问题 => 限制不让全固定
- 错误提示样式优化
- data => 空 => data




### 可以编辑rowKey
- 编辑时候需要内部查重，不能出现相同的值
- 内部缓存一份修改之前的数据的rowKey，便于对应查找，这个状态应该在编辑是出现，没有编辑的时候置为null
- 内部所有的缓存新增/编辑/删除的key都要注意替换编辑后的rowKey
- 内部缓存的错误提示信息的key的信息注意替换

编辑过程中对源数据的key进行校验，才可以实时提醒，保存替换的过程中如果改变的数据的key和源数据的key不一致，替换内部缓存key信息和验证错误的key信息