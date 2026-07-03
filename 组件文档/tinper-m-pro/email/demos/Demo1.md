---
tags:
  - TinperMPro
  - email组件
---
# Email 邮箱

## 特殊场景

Email组件特殊场景使用示例

```tsx
import React from 'react'
import { Email } from 'TneTinperMProForDev'
import './demo.less'

const dataSource = [
  {
    type: '@yonyou.com'
  }, {
    type: '@qq.com',
  }, {
    type: '@163.com',
  }
]

export default function Demo1() {
  return (
    <div className="email-demo">
      <h3>禁用</h3>
      <Email defaultValue="zhangchongw@123321.com" disabled />

      <h3>带可选后缀禁用</h3>
      <Email defaultValue="zhangchongw" disabled showDomain dataSource={dataSource} />

      <h3>带可选后缀只读</h3>
      <Email defaultValue="zhangchongw" readOnly showDomain dataSource={dataSource} />

      <h3>可点击只读</h3>
      <Email defaultValue="zhangchongw@123321.com" readOnly onEmailClick={(a, b) => console.log("11112", a, b)} />

      <h3>浏览态(showDomain)</h3>
      <Email defaultValue="zhangchongw" browser showDomain dataSource={dataSource} />
      <h3>浏览态</h3>
      <Email defaultValue="zhangchongw@123321.com" browser />

    </div>
  )
}
```

```less
.email-demo {
    .mui-email {
        padding: .12rem .32rem;
    }
    .mui-component-browser {
        padding: .12rem .32rem;
    }
}
```

