# TinperNext 常见问题问答

本文档用于 RAG 检索训练，帮助模型理解如何使用 TinperNext (@tinper/next-ui) 进行开发。

---

## Q1: TinperNext 如何安装和引入？

**来源**: `tinper-next/README.md`

TinperNext 仅支持通过 **ynpm** 从用友内网私有仓库安装，npm 公共仓库无法访问。

**安装步骤：**

```bash
# 1. 首先全局安装 ynpm 工具
npm install ynpm-tool -g

# 2. 使用 ynpm 安装组件库
ynpm install @tinper/next-ui --save
```

**使用方式：**

```tsx
import { Button, Input, Form } from '@tinper/next-ui';
import '@tinper/next-ui/dist/tinper-next.css';

function App() {
  return (
    <div>
      <Button type="primary">Primary Button</Button>
      <Input placeholder="Please input" />
    </div>
  );
}
```

**注意**：
- 官方包名为 `@tinper/next-ui`，不要使用 `tinper-next` 或 `TinperNext`
- 需要手动导入全量 CSS 文件

---

## Q2: TinperNext 的图标 (Icon) 如何使用？

**来源**: `tinper-next/README.md`, `tinper-next/wui-icon/api.md`

TinperNext 组件库已**内置完整的字体图标资源**，无需额外安装，直接使用 `Icon` 组件即可。

```tsx
import { Icon, Button, Input } from '@tinper/next-ui';

function IconExample() {
  return (
    <div>
      {/* 基础用法 */}
      <Icon type="uf-search" />
      <Icon type="uf-close" />
      <Icon type="uf-add" />

      {/* 自定义样式 */}
      <Icon type="uf-edit" style={{ fontSize: 20, color: '#1890ff' }} />
      <Icon type="uf-delete" className="custom-icon" />

      {/* 与其他组件结合使用 */}
      <Input
        prefix={<Icon type="uf-search" />}
        placeholder="搜索..."
      />
      <Button>
        <Icon type="uf-add" /> 新增
      </Button>
    </div>
  );
}
```

**Icon API：**

| 参数 | 说明 | 类型 | 默认值 |
| --- | --- | --- | --- |
| type | 字体类名，以 `uf-` 开头 | string | - |
| fontName | 字体库名 | string | "uf" |
| rotate | 图标旋转角度 | number | - |
| style | 自定义样式 | object | - |
| className | 自定义类名 | string | - |

---

## Q3: TinperNext 如何进行主题定制？

**来源**: `tinper-next/README.md`, `tinper-next/theme.md`

TinperNext 支持通过 **ConfigProvider** 组件或 **CSS 变量** 两种方式进行主题定制。

### 方式一：使用 ConfigProvider

```tsx
import { ConfigProvider } from '@tinper/next-ui';

<ConfigProvider theme={{ primaryColor: '#1890ff' }}>
  <App />
</ConfigProvider>
```

### 方式二：使用 CSS 变量（推荐用于深度定制）

```css
:root {
  /* 主色调 */
  --wui-primary-color: #1890ff;
  --wui-primary-color-hover: #40a9ff;

  /* 基础颜色 */
  --wui-base-text-color: #111;
  --wui-base-bg-color: #fff;
  --wui-base-border-color: #d9d9d9;

  /* 状态色 */
  --wui-success-color: #18b681;
  --wui-warning-color: #ffa600;
  --wui-danger-color: #ff5735;
  --wui-info-color: #588ce9;

  /* 按钮样式 */
  --wui-button-default-height: 32px;
  --wui-button-border-radius: 6px;

  /* 输入框样式 */
  --wui-input-border-radius: 6px;
  --wui-input-border-color-focus: #1890ff;
}
```

**常用全局变量：**

| 变量名称 | 说明 | 默认值 |
|---------|------|--------|
| `--wui-primary-color` | 主色调 | `rgb(238, 34, 51)` |
| `--wui-success-color` | 成功色 | `#18b681` |
| `--wui-warning-color` | 警告色 | `#ffa600` |
| `--wui-danger-color` | 危险色 | `#ff5735` |
| `--wui-info-color` | 信息色 | `#588ce9` |

---

## Q4: TinperNext 如何配置多语言/国际化？

**来源**: `tinper-next/README.md`, `tinper-next/component.md`

使用 `ConfigProvider` 组件配置 `locale` 属性：

```tsx
import { ConfigProvider } from '@tinper/next-ui';

<ConfigProvider locale="zh-cn">
  <App />
</ConfigProvider>
```

**支持的语言**：
- `zh-cn` - 简体中文
- `en-us` - 英文
- `zh-tw` - 繁体中文
- `vi-vn` - 越南语
- `id-id` - 印尼语

同时组件已全量接入翻译工作台多语，支持使用翻译工作台多语资源。

---

## Q5: TinperNext Form 表单如何使用？

**来源**: `tinper-next/wui-form/api.md`

### 基本用法

```tsx
import { Form, Input, Button } from '@tinper/next-ui';

function LoginForm() {
  const [form] = Form.useForm();

  const onFinish = (values) => {
    console.log('表单数据:', values);
  };

  return (
    <Form form={form} layout="vertical" onFinish={onFinish}>
      <Form.Item label="用户名" name="username" rules={[{ required: true }]}>
        <Input />
      </Form.Item>
      <Form.Item label="密码" name="password" rules={[{ required: true }]}>
        <Input.Password />
      </Form.Item>
      <Form.Item>
        <Button type="primary" htmlType="submit">登录</Button>
      </Form.Item>
    </Form>
  );
}
```

### Form 常用属性

| 参数 | 说明 | 类型 | 默认值 |
| --- | --- | --- | --- |
| form | 经 `Form.useForm()` 创建的 form 控制实例 | FormInstance | - |
| initialValues | 表单默认值，只有初始化以及重置时生效 | object | - |
| layout | 表单布局 | `horizontal` \| `vertical` \| `inline` | `horizontal` |
| labelCol | label 标签布局 | object | - |
| wrapperCol | 输入控件布局样式 | object | - |
| onFinish | 提交表单且数据验证成功后回调 | function(values) | - |
| onFinishFailed | 提交表单且数据验证失败后回调 | function | - |

### Form.Item 常用属性

| 参数 | 说明 | 类型 | 默认值 |
| --- | --- | --- | --- |
| name | 字段名 | string | - |
| label | 标签文本 | ReactNode | - |
| rules | 校验规则 | array | - |
| required | 必填样式 | boolean | false |
| hidden | 是否隐藏字段 | boolean \| 'visible' \| 'hidden' \| 'destroy' | false |

### FormInstance 方法

| 方法 | 说明 |
| --- | --- |
| getFieldsValue | 获取一组字段值 |
| setFieldsValue | 设置表单值 |
| validateFields | 触发表单验证 |
| resetFields | 重置表单到 initialValues |
| scrollToField | 滚动到对应字段位置 |

---

## Q6: TinperNext Table 表格如何使用？

**来源**: `tinper-next/wui-table/api.md`

### 基本用法

```tsx
import { Table, Button, Space } from '@tinper/next-ui';

function UserTable() {
  const columns = [
    { title: '姓名', dataIndex: 'name', key: 'name' },
    { title: '年龄', dataIndex: 'age', key: 'age' },
    {
      title: '操作',
      key: 'action',
      render: (_, record) => (
        <Space>
          <Button type="link">编辑</Button>
          <Button type="link" danger>删除</Button>
        </Space>
      ),
    },
  ];

  const data = [
    { key: '1', name: '张三', age: 32 },
    { key: '2', name: '李四', age: 28 },
  ];

  return <Table columns={columns} data={data} />;
}
```

### Table 常用属性

| 参数 | 说明 | 类型 | 默认值 |
| --- | --- | --- | --- |
| data | 表格数据（key值必需） | array | [] |
| columns | 列配置 | array | - |
| rowKey | 行数据唯一标识 | string \| function | 'key' |
| bordered | 是否展示边框 | boolean | false |
| scroll | 横向或纵向滚动 | `{ x: number, y: number }` | {} |
| pagination | 分页器配置 | object \| false | false |
| loading | 加载状态 | boolean \| object | false |
| rowSelection | 行选择配置 | object | - |
| fillSpace | 自动填满父级剩余空间 | boolean | false |
| stripeLine | 斑马线 | boolean | false |

### Column 常用属性

| 参数 | 说明 | 类型 | 默认值 |
| --- | --- | --- | --- |
| title | 列标题 | ReactNode | - |
| dataIndex | 数据字段 | string | - |
| key | 列的键 | string | - |
| width | 列宽度 | string \| number | - |
| fixed | 固定列 | true \| 'left' \| 'right' | - |
| sorter | 排序方法 | function \| 'string' \| 'number' \| 'date' | - |
| render | 自定义渲染 | function(text, record, index) | - |
| filterType | 过滤类型 | 'text' \| 'dropdown' \| 'date' \| 'number' | 'text' |

---

## Q7: TinperNext 有哪些组件分类？

**来源**: `tinper-next/component.md`

TinperNext 组件按功能分为以下几类：

### 基础 (General)
- Button 按钮
- ButtonGroup 按钮组
- Icon 图标

### 布局 (Layout)
- Divider 分割线
- Layout 栅格布局
- Space 间距

### 数据录入 (DataEntry)
- Input 输入框
- InputNumber 数字框
- Select 下拉框
- Cascader 级联菜单
- DatePicker 日期选择
- TimePicker 时间选择
- Checkbox 多选
- Radio 单选
- Switch 开关
- Upload 上传
- Form 表单
- TreeSelect 树选择
- Transfer 穿梭框
- AutoComplete 自动完成

### 视图 (View)
- Table 表格
- Tree 树形控件
- Card 卡片
- Avatar 头像
- Badge 标记
- Tag 标签
- Calendar 日历
- Carousel 走马灯
- Collapse 折叠
- List 列表
- Progress 进度条
- Timeline 时间轴
- Image 图片查看器

### 导航 (Navigation)
- Menu 菜单
- Tabs 页签
- Breadcrumb 面包屑
- Pagination 分页
- Steps 步骤条
- Dropdown 下拉按钮
- Affix 固钉
- Anchor 锚点
- Backtop 回到顶部

### 反馈 (Feedback)
- Modal 模态框
- Message 消息提醒
- Notification 通知
- Alert 平面提示
- Drawer 抽屉
- Popconfirm 气泡弹窗
- Popover 气泡卡片
- Tooltip 文字提示
- Skeleton 骨架屏
- Empty 空状态

### 工具 (Tool)
- ConfigProvider 全局配置
- Locale 多语
- Clipboard 剪贴板
- ColorPicker 取色器

---

## Q8: TinperNext 如何使用 CDN 方式引入？

**来源**: `tinper-next/README.md`

### 引入方式

```html
<!-- 引入 CSS -->
<link href="https://${domain.url}/static/ucf/iuap-tinper.next-fe/${tag}/tinper-next.css" type="text/css" rel="stylesheet" />

<!-- 引入 JS -->
<script src="https://${domain.url}/static/ucf/iuap-tinper.next-fe/${tag}/tinper-next.min.js"></script>
```

### 环境域名

| 环境 | 域名 | tag |
|------|------|-----|
| 测试 | static-dev-test.yonyoucloud.com | snapshot |
| 日常 | static-dev-daily.yonyoucloud.com | alpha |
| 预发 | static-dev-pre.yonyoucloud.com | beta |
| 核心1 | static-dc-core1.yonyoucloud.com | rc1 |
| 核心2/3/4/商开/海外 | design.yonyoucloud.com | release |

### Webpack 配置

```javascript
module.exports = {
  externals: {
    '@tinper/next-ui': 'TinperNext'
  }
}
```

**注意**：测试/日常/预发资源只支持用友内网访问。

---

## Q9: TinperNext TypeScript 类型如何使用？

**来源**: `tinper-next/README.md`

TinperNext 提供完整的类型定义，支持智能提示和类型检查：

```tsx
import type {
  ButtonProps,
  FormInstance,
  ColumnType,
  TableProps
} from '@tinper/next-ui';

// 使用类型定义
interface DataType {
  key: string;
  name: string;
  age: number;
}

const columns: ColumnType<DataType>[] = [
  { title: '姓名', dataIndex: 'name', key: 'name' },
  { title: '年龄', dataIndex: 'age', key: 'age' },
];

const [form] = Form.useForm<FormInstance>();
```

**常用类型导入**：

```typescript
// 基础组件
import type { ButtonProps, InputProps, SelectProps } from '@tinper/next-ui';

// 表单组件
import type { FormProps, FormInstance, FormItemProps } from '@tinper/next-ui';

// 表格组件
import type { TableProps, ColumnType } from '@tinper/next-ui';

// 布局组件
import type { RowProps, ColProps, SpaceProps } from '@tinper/next-ui';
```

---

## Q10: TinperNext 表单校验如何配置？

**来源**: `tinper-next/wui-form/api.md`

### 基本校验规则

```tsx
<Form.Item
  name="username"
  label="用户名"
  rules={[
    { required: true, message: '请输入用户名' },
    { min: 3, max: 20, message: '用户名长度为3-20个字符' },
    { pattern: /^[a-zA-Z0-9_]+$/, message: '只能包含字母、数字和下划线' }
  ]}
>
  <Input />
</Form.Item>
```

### 自定义校验

```tsx
<Form.Item
  name="password"
  label="密码"
  rules={[
    { required: true, message: '请输入密码' },
    {
      validator: async (_, value) => {
        if (value && value.length < 6) {
          throw new Error('密码至少6位');
        }
      }
    }
  ]}
>
  <Input.Password />
</Form.Item>
```

### 自定义校验提示模板

```tsx
const validateMessages = {
  required: "'${name}' 是必填字段",
  types: {
    email: "'${name}' 不是有效的邮箱格式",
    number: "'${name}' 不是有效的数字",
  },
  number: {
    range: "'${name}' 必须在 ${min} 和 ${max} 之间",
  },
};

<Form validateMessages={validateMessages}>
  ...
</Form>
```

### 手动触发校验

```tsx
const [form] = Form.useForm();

// 校验全部字段
form.validateFields().then(values => {
  console.log('校验通过:', values);
}).catch(errorInfo => {
  console.log('校验失败:', errorInfo);
});

// 校验指定字段
form.validateFields(['username', 'password']);
```

### 提交失败滚动到第一个错误字段

```tsx
<Form scrollToFirstError>
  ...
</Form>
```
