# OpenDev JS SDK（公开发布）

OpenDev 浏览器端 SDK 的公开分发仓库。仓库只包含发布产物（编译后的 `dist`）、文档与许可协议，不包含源代码。

| 包 | 说明 | 全局对象 |
|----|------|----------|
| `@zinben-opendev/opendev-account` | 账号 / SSO / OAuth 嵌入 | `window.OpenDevAccount` |
| `@zinben-opendev/opendev-payment` | 收银台 checkout / 订单状态 | `OpenDevPayment` |

## 安装方式

### 1. 浏览器 script 标签（推荐，无需安装）

```html
<script src="https://accounts.zinben.com/oauth/js/opendev-account-sdk.js"></script>
<script src="https://zinben.com/payment/js/opendev-payment-sdk.js"></script>
```

### 2. npm 安装 Release 中的 tarball（无需 Token）

每个版本在 [Releases](https://github.com/zinben-opendev/opendev-js-sdk/releases) 中提供 `.tgz`。把对应版本的地址填入：

```bash
npm i https://github.com/zinben-opendev/opendev-js-sdk/releases/download/account-v1.1.26/zinben-opendev-opendev-account-1.1.26.tgz
npm i https://github.com/zinben-opendev/opendev-js-sdk/releases/download/payment-v1.2.2/zinben-opendev-opendev-payment-1.2.2.tgz
```

版本号与 tag 对应关系：`account-vX.Y.Z`、`payment-vX.Y.Z`。

## 许可

[MIT](LICENSE)。SDK 需配合 OpenDev 服务使用，服务的使用受 OpenDev 服务条款约束。

## 支持

接入文档与 API 说明：<https://opendev.zinben.com/docs>
