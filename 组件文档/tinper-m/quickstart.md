---
tags:
  - TinperM
nav: basic-components
group:
  title: 开发指南
  order: 0
order: 1
title: 介绍
toc: content
---
# TinperM - 企业级 React 移动端 UI 组件库

> **TinperM** | **Tinper Mobile** | **@tinper/m** —— 同一个组件库的不同称呼
>
> 基于 Yon Design 设计体系的 React 移动端组件库，为复杂移动应用的快速开发提供一致性移动UI解决方案

**官方包名称**: `@tinper/m`

---

## 组件库说明

### 名称释义

本组件库有多个称呼，但它们**指向同一个组件库**：

| 名称 | 说明 | 使用场景 |
|------|------|---------|
| **@tinper/m** | 官方 npm 包名称 | 安装、导入时使用 |
| **TinperM** | 品牌名称 | 文档、宣传时使用 |
| **Tinper Mobile** | 完整名称 | 正式场合使用 |

**统一使用官方包名**: 在代码中统一使用 `@tinper/m`

```javascript
// ✅ 正确 - 使用官方包名
import { Button } from '@tinper/m';

// ❌ 错误 - 不存在的包名
import { Button } from 'tinper-m';
import { Button } from 'TinperM';
```

### 安装限制

> 🔒 **仅限内网安装**：TinperM 当前通过 **ynpm** 从用友内部私有仓库进行安装，外网 npm 公共仓库无法访问

**原因说明**：

- TinperM 发布在**用友内部私有 npm 仓库**
- 包含适配 YonBIP / YonSuite 等产品的企业级移动组件
- 需要通过 `ynpm-tool` 访问内部仓库

### 设计体系

TinperM 基于 **Yon Design** 设计体系，遵循用友 BIP（商业创新平台）的 UE 设计规范：

- **统一的设计语言** - BIP 产品一致使用的移动 UI 设计规范
- **企业级标准** - 符合企业级应用的专业性和可靠性要求
- **移动端优化** - 专为移动设备触摸交互优化的组件体验

---

## 关键特性

### 性能与质量
- **体积小，运行快** - 开箱即用的高质量 React 组件
- **高测试覆盖率** - 组件属性单元测试覆盖率超过 95%，提供稳定性保障
- **RPA 自动化测试** - 支持 RPA 自动化测试，确保组件可靠性

### 设计与规范
- **Yon Design 设计体系** - 遵循 BIP（商业创新平台）的 UE 设计规范
- **一致性体验** - 为用友 BIP 产品提供统一的移动 UI 设计规范实现

### 主题与定制
- **DTS 变量体系** - 支持设计令牌系统（Design Token System），可实现主题定制及换肤能力
- **灵活配置** - 提供丰富的主题变量，满足不同业务场景的视觉需求

### 开发体验
- **TypeScript 支持** - 使用 TypeScript 编写，提供完整的类型定义
- **友好的文档** - 详细的文档 + 示例的友好使用体验，提供易用的 API 文档
- **国际化支持** - 支持多格式、多时区、国际化以及多语扩展

---

## 兼容性

### 移动设备支持
- **iOS**: 12.0+
- **Android**: 8.0+

### 浏览器支持
- iOS Safari
- Android Chrome
- Android WebView
- 微信内置浏览器
- 企业微信内置浏览器

---

## 快速开始

### 安装 TinperM

> ⚠️ **重要提示**：TinperM 仅支持通过 **ynpm** 安装，不支持直接使用 npm 从公共仓库安装

**安装步骤：**

```bash
# 1. 全局安装 ynpm 工具
npm install ynpm-tool -g

# 2. 使用 ynpm 安装组件库（官方包名称）
ynpm install @tinper/m --save
```

**为什么必须使用 ynpm？**

- TinperM 发布在用友内部私有 npm 仓库
- npm 默认连接公共仓库，无法访问内部包
- `ynpm-tool` 会自动配置内部仓库地址，确保安装成功

**常见错误示例：**

```bash
# ❌ 错误方式（无法安装）
npm install @tinper/m --save

# ✅ 正确方式
ynpm install @tinper/m --save
```

### 项目中使用

推荐通过在工程中module.xml文件进行配置
```xml
<?xml version="1.0" encoding="utf-8"?>
<module name="your program name" description="你的工程">
    <nginx_mode>ucf</nginx_mode>
    <ucf_engine>
        <cdn scope="html,js,css,map,ftl"></cdn>
        <dependencies>
            <dependency name="iuap-tns.share-fe"  tag="release"  />
            <dependency name="iuap-tinper.m-fe"  tag="release"  />
        </dependencies>
    </ucf_engine>
</module>
```

以 Button 组件为例，展示在真实业务中的使用方式：

```jsx
import React from 'react';
import { Button } from '@tinper/m';

export default function App() {
  const handleClick = () => {
    console.log('按钮点击');
  };

  return (
    <div>
      <Button type="primary" onClick={handleClick}>
        主按钮
      </Button>
    </div>
  );
}
```

### 引入方式一：使用 package.json 依赖引入

```json
{
  "dependencies": {
    "@tinper/m": "latest"
  }
}
```

### 引入方式二：使用 CDN 方式外部引入

组件库打包排除react和react-dom,需要在引入组件库前引入
引入React/ReactDom
```html
<script src="//design.yonyoucloud.com/static/react/18.2.0/umd/react.production.min.js"></script>
<script src="//design.yonyoucloud.com/static/react-dom/18.2.0/umd/react-dom.production.min.js"></script>
```
引入css样式
```html
//引入指定版本号
<link href="//design.yonyoucloud.com/static/ucf/iuap-tinper.m-fe/[版本号]/tinper-m.css" type="text/css" rel="stylesheet" />

//平台开发环境
<link href="//oss-iuap-dev.yyuap.com/static/ucf/iuap-tinper.m-fe/snapshot/tinper-m.css" type="text/css" rel="stylesheet" />
//测试环境
<link href="//design.yonyoucloud.com/static/ucf/iuap-tinper.m-fe/snapshot/tinper-m.css" type="text/css" rel="stylesheet" />
//日常环境
<link href="//design.yonyoucloud.com/static/ucf/iuap-tinper.m-fe/alpha/tinper-m.css" type="text/css" rel="stylesheet" />
//预发环境
<link href="//design.yonyoucloud.com/static/ucf/iuap-tinper.m-fe/beta/tinper-m.css" type="text/css" rel="stylesheet" />
//核心1环境
<link href="//static-dc-core1.yonyoucloud.com/static/ucf/iuap-tinper.m-fe/rc1/tinper-m.css" type="text/css" rel="stylesheet" />
//核心2、3、4、商开环境
<link href="//design.yonyoucloud.com/static/ucf/iuap-tinper.m-fe/release/tinper-m.css" type="text/css" rel="stylesheet" />
```
引入js脚本
```html
//引入指定版本号
<script src="//design.yonyoucloud.com/static/ucf/iuap-tinper.m-fe/[版本号]/tinper-m.min.js"></script>

//平台开发环境
<script src="//oss-iuap-dev.yyuap.com/static/ucf/iuap-tinper.m-fe/snapshot/tinper-m.min.js"></script>
//测试环境
<script src="//design.yonyoucloud.com/static/ucf/iuap-tinper.m-fe/snapshot/tinper-m.min.js"></script>
//日常环境
<script src="//design.yonyoucloud.com/static/ucf/iuap-tinper.m-fe/alpha/tinper-m.min.js"></script>
//预发环境
<script src="//design.yonyoucloud.com/static/ucf/iuap-tinper.m-fe/beta/tinper-m.min.js"></script>
//核心1环境
<script src="//static-dc-core1.yonyoucloud.com/static/ucf/iuap-tinper.m-fe/rc1/tinper-m.min.js"></script>
//核心2、3、4、商开环境
<script src="//design.yonyoucloud.com/static/ucf/iuap-tinper.m-fe/release/tinper-m.min.js"></script>
```

<!-- ## 引入方式三：如果你的项目在统一域名下

```html
bip-test.yyuap.com、bip-daily.yyuap.com、bip-pre.diwork.com、yonbip.diwork.com, 通过访问 "${统一域名}/iuap-tinper/ucf-wh/m/version.json" 可以获取当前使用的TinperM版本
```

使用下方TNS地址代替
```html
<script src="/iuap-tns/ucf-wh/share/static/react/16.14.0/umd/react.production.min.js"></script>
<script src="/iuap-tns/ucf-wh/share/static/react-dom/16.14.0/umd/react-dom.production.min.js"></script>
```

(公有云/专属云)
```html
<script id="tinper-m-js-id" src="/iuap-tinper/ucf-wh/m/tinper-m.min.js"></script>
<link  crossorigin="anonymous" rel="stylesheet" id="tinper-m-css-id" type="text/css" href="/iuap-tinper/ucf-wh/m/tinper-m.css">
```

在webpack配置中排除

```javascript
module.exports = {
    // ...
    externals : {
    '@tinper/m': 'TinperM'
  }
    // ...
}
``` -->
### 按需加载

TinperM 支持通过 Babel 插件按需引入组件代码和样式，减少打包体积，提升移动端首屏性能。

**步骤 1：安装按需加载插件**

```bash
npm install babel-plugin-import --save-dev
```

**步骤 2：在 Babel 配置中开启按需加载**

```js
// babel.config.js 或 .babelrc.js
module.exports = {
  plugins: [
    [
      'import',
      {
        libraryName: '@tinper/m',
        customName: (name) => {
          // 按组件名解析到对应源码目录
          return `@tinper/m/lib/cjs/components/${name}/src`;
        }
      },
      '@tinper/m'
    ]
  ]
};
```

**步骤 3：单独引入主题样式文件**

```js
import '@tinper/m/lib/cjs/theme/index.css';
```

此时在代码中直接写：

```tsx
import { Button, Input } from '@tinper/m';
```

构建工具会自动只打包 `Button`、`Input` 相关的 JS 和 CSS，而不是整体打全量包，更适合移动端业务场景。



## 响应式适配

### 适配方案说明

TinperM 的响应式适配是指组件能够适应不同尺寸和分辨率的设备，以提供一致的用户体验。

### 移动端单位说明

| 单位 | 说明 | 特点 | 使用场景 |
|------|------|------|---------|
| **px** | 像素大小 | 固定值，不随设备变化 | 边框、固定尺寸元素 |
| **%** | 百分比 | 相对父元素尺寸 | 宽度自适应 |
| **em** | 相对字体单位 | 相对自身字体大小 | 不常用 |
| **rem** | 相对根节点字体 | 相对 html 根节点字体大小 | **移动端主流方案** ⭐ |
| **vw** | 视口宽度 | 1vw = 视口宽度的 1% | 全屏元素 |
| **vh** | 视口高度 | 1vh = 视口高度的 1% | 全屏高度 |

### TinperM 适配标准

TinperM采用rem为单位，以屏幕宽度375位基准，根节点html的font-size为50px，即1rem=50px进行计算。

**示例换算**：
```javascript
// 设计稿标注 100px
100px ÷ 50 = 2rem

// 设计稿标注 375px（屏幕宽度）
375px ÷ 50 = 7.5rem
```

### 动态适配方案

下面的方法根据设备和浏览器类型以及窗口大小动态调整页面的字体大小和视口设置，以实现跨设备的一致性体验。


```javascript
function adaptiveLayout(baseFontSize, psdWidth) {
  var _baseFontSize = baseFontSize || 100;
  var _psdWidth = psdWidth || 750;

  var doc = win.document;
  var ua = navigator.userAgent;
  var matches = ua.match(/Android[\S\s]+AppleWebkit\/(\d{3})/i);
  var UCversion = ua.match(/U3\/((\d+|\.){5,})/i);
  var isUCHd = UCversion && parseInt(UCversion[1].split('.').join(''), 10) >= 80;
  var isIos = navigator.appVersion.match(/(iphone|ipad|ipod)/gi);
  var dpr = win.devicePixelRatio || 1;
  var docEl = doc.documentElement;

  // 为了消除安卓 dpr 乱标的比例
  var rate = 1;
  var scale = 1 / dpr;

  if (isIos) {
    // iOS下不用做什么
  } else if (matches && matches[1] > 534 || isUCHd) {
    // 有些兼容环境下, fontSize为100px的时候, 结果1rem=86px; 需要纠正viewport;
    docEl.style.fontSize = _baseFontSize + 'px';
    var div = doc.createElement('div');
    div.setAttribute('style', 'width: 1rem;display:none');
    docEl.appendChild(div);
    var trueWidth = win.getComputedStyle(div).width;
    docEl.removeChild(div);
    // 如果1rem的真实px跟html.fontSize不符. 那么就要加一个rate缩放了;
    if (trueWidth !== docEl.style.fontSize) {
      var trueWidthVal = parseInt(trueWidth, 10);
      rate = _baseFontSize / trueWidthVal;
      scale = scale * rate;
    }
  } else {
    // 如果是在PC或者安卓4.3(会闪屏)以下, 则正常展现.
    scale = 1;
  }

  var metaEl = doc.querySelector('meta[name="viewport"]');
  if (!metaEl) {
    metaEl = doc.createElement('meta');
    metaEl.setAttribute('name', 'viewport');
    doc.head.appendChild(metaEl);
  }
  metaEl.setAttribute('content', 'width=device-width,user-scalable=no,initial-scale=' + scale + ',maximum-scale=' + scale + ',minimum-scale=' + scale + ',viewport-fit=cover');

  // width/750*100, 为了统一rem为0.01rem = 1px
  var setFontSize = function setFontSize() {
    docEl.style.fontSize = _baseFontSize / _psdWidth * docEl.clientWidth * rate + 'px';
  };
  setFontSize();
  win.addEventListener('resize', setFontSize);
}
```

**使用示例**：

```javascript
// TinperM 推荐配置（基准 375px 屏幕，根节点 50px）
adaptiveLayout(50, 375);

// 或使用默认配置（750px 设计稿）
adaptiveLayout(100, 750);
```

### 适配原理

1. **检测设备类型** - 识别 iOS、Android、UC 浏览器等不同环境
2. **计算设备像素比** - 获取 devicePixelRatio（DPR）
3. **设置视口缩放** - 根据 DPR 设置 viewport 的 scale
4. **动态调整字体** - 根据屏幕宽度动态计算 html 的 font-size
5. **监听窗口变化** - 响应屏幕旋转和窗口大小变化

---

## 主题定制（DTS）

### 什么是 DTS？

**DTS（Design Token System）** 是设计令牌系统，是一套可配置的设计变量体系。通过 DTS，您可以：

- **统一设计语言** - 在整个应用中保持一致的视觉风格
- **快速换肤** - 通过修改变量值实现主题切换
- **品牌定制** - 轻松适配不同的品牌视觉规范

### 主题变量示例

```css
/* 主色系 */
--primary-color: #1890ff;
--success-color: #52c41a;
--warning-color: #faad14;
--error-color: #f5222d;

/* 字体大小 */
--font-size-base: 14px;
--font-size-lg: 16px;
--font-size-sm: 12px;

/* 间距 */
--spacing-base: 8px;
--spacing-lg: 16px;
--spacing-sm: 4px;
```
详细内容参考 [主题定制](#/basic-components/theme) 模块

---

## 快速开始

参考 [快速开始](#/basic-components/quickstart) 模块获取更多组件示例和最佳实践。

---

## 常见问题 FAQ

### Q1: 为什么选择 rem 作为单位？

**A**: rem 是移动端主流的响应式单位，具有以下优势：
- 相对于根节点字体大小，便于统一控制
- 通过 JavaScript 动态调整根节点字体，实现适配不同屏幕
- 兼容性好，支持所有主流移动浏览器
- 计算简单，设计稿尺寸 ÷ 50 即可得到 rem 值

### Q2: 什么是 DTS 变量体系？

**A**: DTS（Design Token System）是设计令牌系统，是一套可配置的设计变量：
- 包含颜色、字体、间距、圆角等设计元素
- 支持主题定制和换肤能力
- 确保整个应用的视觉一致性
- 便于适配不同品牌的设计规范

### Q3: 组件库支持哪些设备？

**A**: TinperM 支持主流移动设备：
- **iOS 12.0+** - 支持 iPhone、iPad
- **Android 8.0+** - 支持各品牌 Android 设备
- **浏览器** - Safari、Chrome、微信、企业微信等

### Q4: 如何进行主题定制？

**A**: TinperM 支持通过 DTS 变量体系进行主题定制：
1. 通过 CSS 变量覆盖默认主题
2. 使用主题配置文件
3. 动态切换主题（支持换肤功能）

详见主题定制文档。


**License**: MIT | **最后更新**: 2025-12-22

**重要提醒**：
- 📦 官方包名: `@tinper/m`
- 📱 移动端优先: 专为移动设备设计
- 🎨 Yon Design: 遵循 BIP 设计规范
- 🔧 DTS 支持: 可定制主题和换肤
