---
name: panhub
description: 通过 PanHub 连接器读取账户、管理用户发布的网站。当用户说"查看我的 PanHub 账户""我发布了哪些网站""帮我发布一个网页到 PanHub""把我的网站改名/删掉""改一下我的昵称"时使用。依赖 panhub 连接器；若工具返回"access_token 无效/已过期"或"缺少 access_token"，停止重试并提示用户去 https://dev.hm84.de5.net/oauth/ 重新登录获取 token 并更新连接器配置。
---

# PanHub 账户管理

通过 `panhub` 连接器的 MCP 工具操作当前授权账户（token 版，token 在连接器配置里填写）。所有操作作用于**已授权的那个账户**，不要猜测用户名。

## 工具

| 工具 | 用途 | 需要的权限 |
|---|---|---|
| `get_account` | 读取账户信息（用户名、ID、昵称、邮箱、网站数） | account:read |
| `update_profile` | 修改昵称 | account:write |
| `list_sites` | 列出我已发布的网站 | sites:read |
| `publish_site` | 发布或更新网站 | sites:write |
| `rename_site` | 重命名网站 | sites:write |
| `delete_site` | 删除网站 | sites:write |

## 使用规则

- 工具返回的是 JSON 文本（content[0].text），先解析再转述给用户。
- `isError: true` 或返回里 `ok:false` 表示业务失败，按 `error` 字段说明原因，**不要重试**。
- 出现"access_token 无效或已过期""缺少 access_token"→ 立即停止，告诉用户：去 `https://dev.hm84.de5.net/oauth/` 登录并同意授权，把新的 access_token 填进本连接器的 token 配置，然后重试。
- 出现"未授权 xxx 权限"→ 告诉用户重新授权时勾选该权限，**不要**自行绕过。
- 删除网站不可逆，执行前先向用户确认网站 ID 和标题。

## 典型流程

**查看账户**：`get_account` → 转述用户名/昵称/UID/网站数。

**发布网页**：
1. 读取用户要发布的 HTML，转成 base64。
2. `publish_site`，参数：`id`（小写字母数字连字符，≤24）、`title`、`files`（`[{path:"index.html", data:"<base64>", type:"text/html"}]`，必须含 index.html）。
3. 成功后把返回的 `url` 交给用户。

**改名 / 删除**：先 `list_sites` 找到目标 `id`，再 `rename_site` 或 `delete_site`。删除前确认。

## 边界

- 只能操作当前 token 对应账户自己的网站，工具自动按 owner 隔离。
- 单站最多 80 文件、总量 20MB、单文件 10MB。
- 本连接器是 PanHub 独立系统，与钉钉等第三方平台无关。
