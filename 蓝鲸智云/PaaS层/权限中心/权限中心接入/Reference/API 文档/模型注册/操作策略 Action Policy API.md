---
title: 文档中心 | 蓝鲸智云
source: https://bk.tencent.com/docs/markdown/ZH/IAM/IntegrateGuide/Reference/API/02-Model/20-ActionPolicy.md
author:
published:
created: 2026-03-28
description:
tags:
---

## 操作策略 Action Policy API

### 1\. 删除 action 对应的所有权限策略

**重要说明：**

- 删除成功后，将会删除 Action 相关权限，该删除操作不可逆，请谨慎调用
- 该接口只是发起删除的异步任务，并标记 Action 相关策略已删除，然后定期进行实际硬删除，接口调用成功后, 则认为其策略已被删除, 可以继续调用删除 Action 接口对 Action 进行删除

**版本依赖说明：**

#### URL

> DELETE /api/v 1/model/systems/{system\_id}/actions/{action\_id}/policies

#### Parameters

| 字段 | 类型 | 是否必须 | 位置 | 描述 |
| --- | --- | --- | --- | --- |
| system\_id | string | 是 | path | 系统 ID |
| action\_id | string | 是 | path | 操作 ID |

#### Response

```json
{
    "code": 0,
    "message": "",
    "data": {}
}
```
