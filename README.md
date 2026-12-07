# PanHub 账户连接器（Token 版）

免开放平台登记版：去授权页登录拿到 access_token，填入连接器配置即可让 AI 读取账户、管理网站。独立系统，不依赖钉钉等第三方平台。

## 组件
- 连接器 `panhub`：远程 MCP（streamable-http），地址 `https://dev.hm84.de5.net/mcp`，token 授权（Authorization: Bearer <token>）。
- 技能 `panhub`：指导何时/如何调用账户/网站工具，以及 token 失效时如何提示用户。

## 首次使用（3 步）
1. 打开 `https://dev.hm84.de5.net/oauth/`。
2. 登录开发者账户 → 同意授权 → 页面给出 access_token（64 位十六进制串，有效期 30 天）。
3. 连接 `panhub` 连接器时，把该 token 粘贴到弹出表单的 `access_token` 字段。

不需要在 WorkBuddy 开放平台登记任何配置。

## 工具
`get_account`、`update_profile`、`list_sites`、`publish_site`、`rename_site`、`delete_site`。

## 与云端版的区别
`panhub-connector`（云端授权）有真正的网页授权界面、登录态全程复用，但必须先在开放平台登记；本版无需登记，代价是用户要手动复制一次 token。
