# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## 仓库概述

这是用友 Tinper UI 组件库的**文档仓库**，不是代码仓库。包含四个组件库的 API 文档和使用说明：

| 目录 | 组件库 | 包名 | 定位 |
|------|--------|------|------|
| `tinper-next/` | TinperNext | `@tinper/next-ui` | PC 端基础组件库 (React 18) |
| `tinper-next-pro/` | TinperNextPro | `tne-tinpernextpro-fe` | PC 端高级业务组件库 |
| `tinper-m/` | TinperM | `@tinper/m` | 移动端基础组件库 |
| `tinper-m-pro/` | TinperM-Pro | `@tinper/m-pro` 或 `tne-tinpermpro-fe` | 移动端高级业务组件库 |

## 文档结构

每个组件目录包含：
- `README.md` - 组件介绍和使用示例
- `API.md` - 组件属性、方法、CSS 变量等 API 文档

根目录文档：
- `quickstart.md` - 快速开始指南
- `theme.md` - 主题定制说明
- `component.md` - 组件列表

## 关键信息

### 安装方式
所有组件库仅支持通过 **ynpm** 从用友内网私有仓库安装：
```bash
npm install ynpm-tool -g
ynpm install @tinper/next-ui --save
```

### 导入方式
```tsx
// PC 端基础组件
import { Button, Table, Form } from '@tinper/next-ui';
import '@tinper/next-ui/dist/tinper-next.css';

// PC 端高级组件
import { DataForm, EditTable, SearchForm } from 'tne-tinpernextpro-fe';

// 移动端基础组件
import { Button, Input } from '@tinper/m';

// 移动端高级组件
import { Table } from '@tinper/m-pro';
```

### 主要组件

**PC 端 (@tinper/next-ui)**：Button, Input, Select, Table, Form, Modal, DatePicker, Tree, Upload 等 60+ 组件

**PC 端高级 (tne-tinpernextpro-fe)**：
- `DataForm` - 数据表单，支持 20+ 种表单控件
- `SearchForm` - 查询表单，支持展开/折叠
- `EditTable` - 编辑表格，支持行内编辑
- `RefTable` - 参照表格，穿梭选择

**移动端 (@tinper/m)**：Button, Input, Picker, DatePicker, Dialog, Toast, Tabs 等 80+ 组件

### CSS 变量前缀
- PC 端：`--wui-` (如 `--wui-primary-color`)
- 移动端：`--ynfm-` (如 `--ynfm-color-bg-fill-btn-primary`)

### 移动端适配
TinperM 使用 rem 单位，基准：屏幕宽度 375px，根节点 font-size 50px (1rem = 50px)
