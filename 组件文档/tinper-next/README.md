---
tags:
  - TinperNext
---
# @tinper/next-ui - 企业级 React UI 组件库

> **TinperNext** | **tinper-Next** | **@tinper/next-ui** —— 同一个组件库的不同称呼
>
> 基于 React 18 的企业级 UI 组件库，支持按需加载、TypeScript 和 AI 代码生成场景

**官方包名称**: `@tinper/next-ui`

---

## 组件库说明

### 名称释义

本组件库有多个称呼，但它们**指向同一个组件库**：

| 名称 | 说明 | 使用场景 |
|------|------|---------|
| **@tinper/next-ui** | 官方 npm 包名称 | 安装、导入时使用 |
| **TinperNext** | 品牌名称 | 文档、宣传时使用 |
| **tinper-Next** | 项目代号 | 内部开发时使用 |

**统一使用官方包名**: 在代码中统一使用 `@tinper/next-ui`

```javascript
// ✅ 正确 - 使用官方包名
import { Button } from '@tinper/next-ui';

// ❌ 错误 - 不存在的包名
import { Button } from 'tinper-next';
import { Button } from 'TinperNext';
```

### 安装限制

> 🔒 **仅限内网安装**: 本组件库仅通过 **ynpm** 安装，npm 公共仓库无法访问

**原因说明**:
- 组件库发布在**用友内部私有 npm 仓库**
- 包含企业级功能和定制化业务组件
- 需要通过 ynpm 工具访问内部仓库

---

## 核心特性

- **React 18** - 最新 React 版本，完整 TypeScript 支持
- **按需加载** - 支持 Tree Shaking，自动引入组件样式
- **1600+ API** - 覆盖 20+ 行业复杂业务场景
- **多语支持** - 数十个国际化语言支持
- **多主题** - 可定制多个主题
- **AI 友好** - 结构化文档，适合 AI 理解和代码生成

---

## 快速开始

### 方式一： cdn 资源引入

> ⚠️ **重要提示**: 测试/日常/预发资源只支持用友内网访问，专属云资源只支持客户现场环境

支持项目通过index.html 文件以 `<link>` / `<script>` 标签分别引入 tinper-next 的css 和 js 资源

#### 映射地址:（公有云）
> **提示**: 公有云线上环境统一引入, 本地项目调试使用可参考环境资源

公有云各环境使用tag方式指定环境最新版本，tag映射表如下
| 测试 | 日常 |预发 | 核心1 | 核心2/核心3/核心4/商开/海外环境 |
| --- | --- | --- | --- | -- |
| snapshot | alpha | beta | rc1 | release |


```
各环境域名如下：
static-dev-test.yonyoucloud.com（测试-用友内网）
static-dev-daily.yonyoucloud.com（日常-用友内网）
static-dev-pre.yonyoucloud.com（预发-用友内网）
static-dc-core1.yonyoucloud.com（核心1）
design.yonyoucloud.com（核心2）
static-dc-core3.yonyoucloud.com（核心3）
static-dc-core4.yonyoucloud.com（核心4）
static-dc-commldev.yonyoucloud.com（商开）
static-dc-sg.yonyoucloud.com（海外）

引入方式：
<link href="https://${domain.url}/static/ucf/iuap-tinper.next-fe/${tag}/tinper-next.css" type="text/css" rel="stylesheet" />
<script src="https://${domain.url}/static/ucf/iuap-tinper.next-fe/${tag}/tinper-next.min.js"></script>
```

#### 映射地址:（专属云）

```
引入方式：
<link href="https://${domain.url}/iuap-tinper/ucf-wh/next/tinper-next.css" type="text/css" rel="stylesheet" />
<script src="https://${domain.url}/iuap-tinper/ucf-wh/next/tinper-next.min.js"></script>

```

并且，在你的webpack处，配置

```
externals: {
   '@tinper/next-ui': 'TinperNext'
}
```


资源引入后，项目中可直接使用组件

```
import React,{ Component } from 'react';
import { Button } from '@tinper/next-ui';


class Example extends Component{
  constructor(props) {
   super(props);
  }

  render(){
    return (
    <Button>
      hello world
    </Button>)
  }
}

export default Example；

```



### 方式二： npm包

> ⚠️ **重要提示**: 本组件库仅支持通过 **ynpm** 安装，不支持使用 npm 直接安装

**安装步骤：**

```bash
# 1. 首先全局安装 ynpm 工具
npm install ynpm-tool -g

# 2. 使用 ynpm 安装组件库（官方包名称）
ynpm install @tinper/next-ui --save
```

**为什么必须使用 ynpm？**

- 本组件库发布在用友内部私有 npm 仓库
- npm 默认连接的是公共 npm 仓库，无法访问内部包
- ynpm 工具自动配置内部仓库地址，确保正确安装

**常见问题：**

```bash
# ❌ 错误方式（无法安装）
npm install @tinper/next-ui --save

# ✅ 正确方式
ynpm install @tinper/next-ui --save
```

### 使用方式


```tsx
// ✅ 需手动导入全量CSS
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


## 常见场景示例

### 1. 登录表单

```tsx
import { Form, Input, Button, Card } from '@tinper/next-ui';

function LoginPage() {
  const [form] = Form.useForm();

  return (
    <Card title="登录">
      <Form form={form} layout="vertical" onFinish={(values) => console.log(values)}>
        <Form.Item label="用户名" name="username" rules={[{ required: true }]}>
          <Input />
        </Form.Item>
        <Form.Item label="密码" name="password" rules={[{ required: true }]}>
          <Input.Password />
        </Form.Item>
        <Form.Item>
          <Button type="primary" htmlType="submit" block>登录</Button>
        </Form.Item>
      </Form>
    </Card>
  );
}
```

### 2. 数据表格（CRUD）

```tsx
import { Table, Button, Space } from '@tinper/next-ui';
import type { ColumnType } from '@tinper/next-ui';

interface DataType {
  key: string;
  name: string;
  age: number;
}

function UserTable() {
  const columns: ColumnType<DataType>[] = [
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

  return <Table columns={columns} dataSource={data} />;
}
```

### 3. 复杂表单

```tsx
import { Form, Input, Select, DatePicker, Row, Col, Button } from '@tinper/next-ui';

function EmployeeForm() {
  return (
    <Form layout="vertical" onFinish={(values) => console.log(values)}>
      <Row gutter={16}>
        <Col span={12}>
          <Form.Item label="姓名" name="name" rules={[{ required: true }]}>
            <Input />
          </Form.Item>
        </Col>
        <Col span={12}>
          <Form.Item label="部门" name="dept" rules={[{ required: true }]}>
            <Select options={[
              { label: '技术部', value: 'tech' },
              { label: '产品部', value: 'product' }
            ]} />
          </Form.Item>
        </Col>
      </Row>
      <Form.Item label="入职日期" name="date">
        <DatePicker style={{ width: '100%' }} />
      </Form.Item>
      <Form.Item>
        <Button type="primary" htmlType="submit">提交</Button>
      </Form.Item>
    </Form>
  );
}
```

### 4. 字体图标使用

> ✨ **内置图标资源**: tinper-next 组件库已内置完整的字体图标资源，无需额外安装或引入，直接使用 `Icon` 组件即可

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

---

## TypeScript 支持

完整的类型定义，支持智能提示和类型检查：

```tsx
import type {
  ButtonProps,
  FormInstance,
  ColumnType,
  TableProps
} from '@tinper/next-ui';

// 使用类型定义
const columns: ColumnType<DataType>[] = [...];
const [form] = Form.useForm<FormInstance>();
```

**常用类型**：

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

## 全局配置

### 主题定制

tinper-next 支持灵活的样式定制，可以通过 **ConfigProvider** 组件或 **CSS 变量** 两种方式进行主题定制。

#### 方式一：使用 ConfigProvider（推荐用于简单场景）

```tsx
import { ConfigProvider } from '@tinper/next-ui';

<ConfigProvider theme={{ primaryColor: '#1890ff' }}>
  <App />
</ConfigProvider>
```

#### 方式二：使用 CSS 变量（推荐用于深度定制）

通过 CSS 变量可以定制全局样式和组件样式，这是更灵活和强大的定制方式。

**基础用法**：

```css
/* 在你的全局样式文件中 */
:root {
  /* 主色调 */
  --wui-primary-color: #1890ff;
  --wui-primary-color-hover: #40a9ff;
  
  /* 基础颜色 */
  --wui-base-text-color: #111;
  --wui-base-bg-color: #fff;
  --wui-base-border-color: #d9d9d9;
  
  /* 成功/警告/危险/信息色 */
  --wui-success-color: #18b681;
  --wui-warning-color: #ffa600;
  --wui-danger-color: #ff5735;
  --wui-info-color: #588ce9;
}
```

**完整示例**：

```tsx
// App.css
:root {
  /* 全局主色调定制 */
  --wui-primary-color: #1890ff;
  --wui-primary-color-hover: #40a9ff;
  
  /* 按钮样式定制 */
  --wui-button-default-height: 32px;
  --wui-button-border-radius: 6px;
  
  /* 输入框样式定制 */
  --wui-input-border-radius: 6px;
  --wui-input-border-color-focus: #1890ff;
  
  /* 表格样式定制 */
  --wui-table-head-bg-color: #f5f5f5;
  --wui-table-border-color: #e8e8e8;
}

// App.tsx
import { Button, Input, Table } from '@tinper/next-ui';
import './App.css';

function App() {
  return (
    <div>
      <Button type="primary">按钮</Button>
      <Input placeholder="输入框" />
    </div>
  );
}
```

**常用全局变量**：

| 变量名称 | 说明 | 默认值 |
|---------|------|--------|
| `--wui-primary-color` | 主色调 | `rgb(238, 34, 51)` |
| `--wui-success-color` | 成功色 | `#18b681` |
| `--wui-warning-color` | 警告色 | `#ffa600` |
| `--wui-danger-color` | 危险色 | `#ff5735` |
| `--wui-info-color` | 信息色 | `#588ce9` |
| `--wui-base-text-color` | 基础文本色 | `#111` |
| `--wui-base-bg-color` | 基础背景色 | `#fff` |
| `--wui-base-border-color` | 基础边框色 | `#d9d9d9` |

**组件级变量定制**：

```css
/* 只定制特定组件的样式 */
:root {
  /* Button 组件 */
  --wui-button-default-height: 36px;
  --wui-button-border-radius: 8px;
  
  /* Input 组件 */
  --wui-input-font-size: 14px;
  --wui-input-border-radius: 8px;
  
  /* Table 组件 */
  --wui-table-header-font-size: 14px;
  --wui-table-body-font-size: 13px;
}
```

> 📖 **完整变量列表**：更多 CSS 变量说明请参考 [主题定制文档](./theme.md)，包含所有全局变量和组件变量的详细说明。

### 全球化-多语

```tsx
import { ConfigProvider } from '@tinper/next-ui';

<ConfigProvider locale={'zh-cn'}>
  <App />
</ConfigProvider>
```

**支持的语言**：tinper-next 本地已内置 `zh-cn`（简体中文）、`en-us`（英文）、 `zh-tw`（繁体）、 `vi-vn`（越南语）、 `id-id`（印尼语）五种语言。同时组件已全量接入翻译工作台多语，多语内容支持使用翻译工作台多语资源。

> 📖 **完整示例**：更多配置方式（包括全局配置 locale、支持非内置语言配置等）请参考 [ConfigProvider 组件文档](https://yondesign.yonyoucloud.com/website/#/detail/component/wui-provider/other)。

---

## 组件通用属性

大多数组件支持：
- `className` - 自定义类名
- `style` - 自定义样式

表单控件通用属性：
- `value` / `defaultValue` - 组件值
- `onChange` - 值变化回调
- `disabled` - 禁用状态
- `size` - 组件尺寸 ('large' | 'middle' | 'small')

---

## 浏览器兼容性

- Chrome >= 68
- Firefox >= 78
- Safari >= 14.1
- Edge >= 90

---

## 常见问题 FAQ

### Q1: TinperNext、tinper-Next、@tinper/next-ui 是同一个组件库吗？

**A**: 是的，它们是同一个组件库的不同称呼：
- **@tinper/next-ui** - 官方 npm 包名称（代码中使用）
- **TinperNext** - 品牌名称（对外宣传使用）
- **tinper-Next** - 项目代号（内部开发使用）

在代码中请统一使用: `import { Button } from '@tinper/next-ui'`

### Q2: 为什么不能使用 npm 安装？

**A**: 本组件库发布在用友内部私有 npm 仓库，npm 公共仓库无法访问。必须使用 ynpm 工具:

```bash
# ❌ 无法安装
npm install @tinper/next-ui

# ✅ 正确方式
npm install ynpm-tool -g    # 先安装 ynpm
ynpm install @tinper/next-ui  # 使用 ynpm 安装
```

### Q3: 安装时提示 "404 Not Found" 怎么办？

**A**: 这说明你使用了 npm 而不是 ynpm。请确保：
1. 已安装 ynpm 工具: `npm install ynpm-tool -g`
2. 使用 ynpm 安装: `ynpm install @tinper/next-ui`
3. 如果还有问题，检查是否在用友内网环境

### Q4: 可以在外网环境使用吗？

**A**: 不可以。本组件库仅限用友内部使用，需要：
- 连接用友内网
- 使用 ynpm 工具安装
- 外网环境无法访问内部私有仓库

### Q5: 如何确认安装的是否为官方版本？

**A**: 检查 package.json 中的包名称:

```json
{
  "dependencies": {
    "@tinper/next-ui": "^15.4.0"  // ✅ 正确的包名
  }
}
```

如果包名不是 `@tinper/next-ui`，说明安装了错误的包。

---

## 问题反馈

- **Jira**: https://gfjira.yyrd.com (项目: QDJCJS)
- **邮箱**: majunch@yonyou.com

---

**重要提醒**：
- 📦 官方包名: `@tinper/next-ui`
- 🔧 安装方式: 仅支持 `ynpm install @tinper/next-ui`
- 🚫 不支持: npm 公共仓库无法访问
