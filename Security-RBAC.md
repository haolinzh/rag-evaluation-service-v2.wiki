# 安全与权限

## 四级安全闸门

问答前依次执行，任一闸门触发即拒答：

| 层级 | 机制 | 拒答原因 |
|---|---|---|
| 1 | 提示注入防御 | `REFUSE_SAFETY_VIOLATION` |
| 2 | 关键词黑名单 | `REFUSE_SAFETY_VIOLATION` |
| 3 | 相似度阈值（召回置信度不足） | `REFUSE_LOW_CONFIDENCE` |
| 4 | 越界检测（问题超出知识库范围） | `REFUSE_OUT_OF_SCOPE` |

相关阈值（`safety.*`）均可在系统配置热更新；越界检测可临时关闭用于对比调试。

## PII 脱敏

星号中段掩码，**按序匹配**（先身份证再手机号，避免手机号误匹配身份证号）：

| 类型 | 原文 | 脱敏后 |
|---|---|---|
| 身份证 | `110101199001011234` | `110101********1234` |
| 手机号 | `13812345678` | `138****5678` |
| 邮箱 | `test@example.com` | `t***@example.com` |

脱敏发生在两处：**落库前**（`question` / `answer` / `prompt` 字段）与**返回前端前**。回答中的脱敏次数记录到 `piiRedactions` 字段。

## RBAC 三层模型

```
用户 (AppUser)  N:M  角色 (Role)  N:M  权限 (Permission)
```

* 权限目录代码固定，角色可在 UI 编辑并分配给用户。
* 内置角色：管理员（全部权限）、普通员工。
* 自助注册固定分配「普通员工」角色，防提权。

## 鉴权机制

* 密码 BCrypt 哈希存储。
* 登录签发 Bearer Token，无状态会话。
* `@PreAuthorize` 方法级权限校验。
* 未认证返回 `401`，无权限返回 `403`。

## 文档四档可见性

文档归属作者（部门），可见性分四档：

| 可见性 | 谁能看 |
|---|---|
| `PUBLIC` | 有 `document:read:public` 权限者 |
| `DEPARTMENT` | 同部门 + `document:read:department` |
| `EXECUTIVE` | 有 `document:read:executive` 权限者 |
| `PRIVATE` | 作者本人 + `document:read:private` + 高管 `document:read:any` 穿透 |

判定逻辑集中在 `AuthorizationService`（`canView` / `canManage` / `hasPermission`），纯函数、可单测。

## 请求日志归属

* 每次问答记录 `ownerId` / `ownerUsername`。
* 登录用户默认仅见自己的日志，`log:view` 权限者可见全部。
