---
title: 文档中心 | 蓝鲸智云
source: https://bk.tencent.com/docs/markdown/ZH/IAM/IntegrateGuide/Reference/API/11-Admin/03-ListGroupOfSubjectJoined.md
author:
published:
created: 2026-03-26
description:
tags:
---
---
## 超级管理类 API

### 查询 Subject 加入的用户组列表

---

#### URL

ESB API

> GET /api/c/compapi/v 2/iam/admin/subjects/{subject\_type}/{subject\_id}/groups/

APIGateway 2.0 API

> GET /api/v 1/open/admin/subjects/{subject\_type}/{subject\_id}/groups/

> `特别说明` : ESB API 与 APIGateway 2.0 API 说明

#### Parameters

- 通用参数

| 字段 | 类型 | 是否必须 | 描述 |
| --- | --- | --- | --- |
| bk\_app\_code | string | 是 | 应用 ID |
| bk\_app\_secret | string | 是 | 安全密钥(应用 TOKEN)，可以通过 蓝鲸智云开发者中心 -> 点击应用 ID -> 基本信息 获取 |
| bk\_token | string | 否 | 当前用户登录态，bk\_token 与 bk\_username 必须一个有效，bk\_token 可以通过 Cookie 获取 |
| bk\_username | string | 否 | 当前用户用户名，仅仅在 ESB 里配置免登录态验证白名单中的应用，才可以用此字段指定当前用户 |

- 接口参数

| 字段 | 类型 | 是否必须 | 位置 | 描述 |
| --- | --- | --- | --- | --- |
| subject\_type | string | 是 | path | Subject 类型，user 表示用户，department 表示部门 |
| subject\_id | string | 是 | path | 部门 ID 或用户名 |

#### Request

```bash
Get /api/c/compapi/v2/iam/admin/subjects/user/admin/groups/
```

#### Response

| 字段 | 类型 | 描述 |
| --- | --- | --- |
| id | int | 用户组 ID |
| name | string | 用户组名称 |
| expired\_at | int | 过期时间戳(单位秒)，即用户或部门在 expired\_at 后将不具有该用户组的相关权限，其中值为 4102444800 表示永久 |

> Status: 200 OK

```json
{
  "code": 0,
  "message": "ok",
  "data": [
     {
       "id": 1,
       "name": "test1",
       "expired_at": 1619587562
     },
     {
       "id": 2,
       "name": "test2",
       "expired_at": 1619587562
     },
     {
       "id": 2,
       "name": "test2",
       "expired_at": 1619587562
     }
  ]
}
```