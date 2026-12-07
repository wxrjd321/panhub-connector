---
name: panhub
description: 通过 PanHub 连接器读取账户、管理用户发布的网站。当用户说"查看我的 PanHub 账户""我发布了哪些网站""帮我发布一个网页到 PanHub""把我的网站改名/删掉""改一下我的昵称"时使用。依赖 panhub 连接器；首次或 token 失效时，用 create_auth_link 生成限时授权链接发给用户，用户同意后用 exchange_auth_code 换取 token。
---

# PanHub 账户管理

通过 `panhub` 连接器的 MCP 工具操作账户。本连接器是独立系统，与钉钉等第三方无关。所有操作作用于**已授权的那个账户**，不要猜测用户名。

## 首次授权：发限时链接给用户（关键流程）

当任何工具返回"缺少 access_token""access_token 无效或已过期"时，按下面两步走，**不要让用户自己去复制 token**：

1. 调用 `create_auth_link`（无需 token），可选参数 `scope`、`client_id`。
   返回 `{ok:true, code, auth_url, scope, expires_in}`。
   `auth_url` 是 10 分钟有效的授权链接。
2. 把 `auth_url` 发给用户，说："请打开这个链接登录并同意授权，完成后告诉我。"
3. 用户回复同意后，调用 `exchange_auth_code`（无需 token），参数 `code` 就是第 1 步返回的 code。
   - 返回 `ok:true` + `access_token` → 拿到 token，用它调用下面的受控工具。
   - 返回 `pending: true` → 用户还没点同意，请提示用户先打开链接完成授权。
   - 返回 error → 链接过期或无效，重新走第 1 步生成新链接。
4. code 是一次性的，换过一次就作废。token 有效期 30 天。

**拿到 token 后**：后续每个受控工具调用时，把 token 放进 `Authorization: Bearer <token>` 请求头（若当前运行环境按连接器配置自动注入 token，则无需手动传）。若工具报 token 失效，回到第 1 步重新授权。

## 工具

| 工具 | 用途 | 需要 token | 权限 |
|---|---|---|---|
| `create_auth_link` | 生成限时授权链接发给用户 | 否 | — |
| `exchange_auth_code` | 用用户同意后的 code 换 token | 否 | — |
| `get_account` | 读账户信息（用户名、ID、昵称、邮箱、网站数） | 是 | account:read |
| `update_profile` | 修改昵称 | 是 | account:write |
| `list_sites` | 列出我已发布的网站 | 是 | sites:read |
| `publish_site` | 发布或更新网站 | 是 | sites:write |
| `rename_site` | 重命名网站 | 是 | sites:write |
| `delete_site` | 删除网站 | 是 | sites:write |

## 使用规则

- 工具返回的是 JSON 文本（content[0].text），先解析再转述给用户。
- `isError:true` 或 `ok:false` 表示失败，按 `error` 字段说明原因，**不要盲目重试**。
- 出现"未授权 xxx 权限"→ 重新调 `create_auth_link` 并在 `scope` 里带上该权限，让用户重新授权。
- 删除网站不可逆，执行前先向用户确认网站 ID 和标题。

## 典型流程

**查看账户**：拿到 token → `get_account` → 转述用户名/昵称/UID/网站数。

**发布网页**：
1. 读取用户要发布的 HTML，转成 base64。
2. `publish_site`，参数：`id`（小写字母数字连字符，≤24）、`title`、`files`（`[{path:"index.html", data:"<base64>", type:"text/html"}]`，必须含 index.html）。
3. 成功后把返回的 `url` 交给用户。

**改名 / 删除**：先 `list_sites` 找到目标 `id`，再 `rename_site` 或 `delete_site`。删除前确认。

## 边界

- 只能操作当前 token 对应账户自己的网站，工具自动按 owner 隔离。
- 单站最多 80 文件、总量 20MB、单文件 10MB。
- 授权链接 10 分钟内有效且一次性；过期就重新生成，不要反复用旧链接。
