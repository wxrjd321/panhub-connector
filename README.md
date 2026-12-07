# PanHub 账户连接器

让外部 AI 在用户授权后读取 PanHub 账户、管理网站。独立系统，不依赖钉钉等第三方平台，无需开放平台登记。

## 组件
- 连接器 `panhub`：远程 MCP（streamable-http），地址 `https://dev.hm84.de5.net/mcp`
- 技能 `panhub`：指导 AI 生成限时授权链接、换取 token、调用工具

## 首次使用（推荐：AI 发限时链接）

1. 用户让外部 AI 操作 PanHub 账户。
2. AI 调用 `create_auth_link` 生成一条 10 分钟有效的授权链接，发给用户。
3. 用户打开链接 → 登录 → 点「同意授权」。
4. 用户回复一句"好了"，AI 调用 `exchange_auth_code` 用 code 自动换取 token。
5. AI 用 token 调用 `get_account` / `list_sites` / `publish_site` 等工具。

用户全程不用复制 token。授权链接 10 分钟有效、code 一次性；token 有效期 30 天。

## 手动模式（备用）

用户也可以直接打开 `https://dev.hm84.de5.net/connector/` 一键登录授权拿到 token，粘贴到连接器配置里。

## 工具
`create_auth_link`、`exchange_auth_code`（这两个无需 token）、`get_account`、`update_profile`、`list_sites`、`publish_site`、`rename_site`、`delete_site`（这六个需 token）。

## 与云端授权版的区别
`panhub-connector`（云端授权）有标准 OAuth 授权界面，但必须先在 WorkBuddy 开放平台登记；本版用限时授权链接实现同等体验，无需登记。
