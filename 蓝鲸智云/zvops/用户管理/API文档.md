# API文档

## 接口概览

用户管理模块提供RESTful API接口，支持用户信息查询、部门信息查询等操作。

### 接口列表

| 接口名称 | 方法 | 路径 | 说明 |
|----------|------|------|------|
| 查询用户列表 | GET | /api/c/compapi/v2/usermanage/list_users/ | 分页查询用户 |
| 查询单个用户 | GET | /api/c/compapi/v2/usermanage/retrieve_user/ | 按ID/用户名查询 |
| 查询部门列表 | GET | /api/c/compapi/v2/usermanage/list_departments/ | 分页查询部门 |
| 查询单个部门 | GET | /api/c/compapi/v2/usermanage/retrieve_department/ | 按ID查询部门 |
| 查询部门用户 | GET | /api/c/compapi/v2/usermanage/list_department_profiles/ | 查询部门下用户 |
| 查询用户部门 | GET | /api/c/compapi/v2/usermanage/list_profile_departments/ | 查询用户所属部门 |
| 获取用户信息 | GET | /api/c/compapi/v2/bk_login/get_user/ | 获取当前用户信息 |

---

## 通用参数

所有接口都需要携带以下认证参数：

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| bk_app_code | string | 是 | 应用ID |
| bk_app_secret | string | 是 | 应用密钥 |
| bk_token | string | 否 | 用户登录态（与bk_username二选一） |
| bk_username | string | 否 | 用户名（免登录态验证白名单应用使用） |

---

## 用户接口

### 查询用户列表

**接口：** `GET /api/c/compapi/v2/usermanage/list_users/`

**请求参数：**

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| lookup_field | string | 否 | 查找字段，默认username |
| page | int | 否 | 页码 |
| page_size | int | 否 | 每页数量 |
| fields | string | 否 | 返回字段，如"username,id" |
| exact_lookups | string | 否 | 精确查找，如"jack,pony" |
| fuzzy_lookups | string | 否 | 模糊查找 |

**请求示例：**
```json
{
  "bk_app_code": "xxx",
  "bk_app_secret": "xxx",
  "bk_token": "xxx",
  "lookup_field": "username",
  "page": 1,
  "page_size": 10,
  "fields": "username,id,departments,leader,extras"
}
```

**响应示例：**
```json
{
  "result": true,
  "code": 0,
  "message": "Success",
  "data": [
    {
      "id": 1,
      "username": "admin",
      "departments": [],
      "extras": {},
      "leader": []
    }
  ]
}
```

---

### 查询单个用户

**接口：** `GET /api/c/compapi/v2/usermanage/retrieve_user/`

**请求参数：**

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| id | string | 是 | 用户标识（username或id） |
| lookup_field | string | 否 | 查询字段，默认username |
| fields | string | 否 | 返回字段 |

**请求示例：**
```json
{
  "bk_app_code": "xxx",
  "bk_app_secret": "xxx",
  "bk_token": "xxx",
  "id": "admin",
  "lookup_field": "username",
  "fields": "username,id,display_name,email,phone"
}
```

**响应示例：**
```json
{
  "result": true,
  "code": 0,
  "message": "Success",
  "data": {
    "id": 1,
    "username": "admin",
    "display_name": "管理员",
    "email": "admin@company.com",
    "phone": "13800138000",
    "departments": [],
    "extras": {},
    "leader": []
  }
}
```

---

## 部门接口

### 查询部门列表

**接口：** `GET /api/c/compapi/v2/usermanage/list_departments/`

**请求参数：**

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| lookup_field | string | 否 | 查找字段，默认id |
| page | int | 否 | 页码 |
| page_size | int | 否 | 每页数量 |
| fields | string | 否 | 返回字段 |
| exact_lookups | string | 否 | 精确查找 |
| fuzzy_lookups | string | 否 | 模糊查找 |

**响应示例：**
```json
{
  "result": true,
  "code": 0,
  "message": "Success",
  "data": [
    {
      "id": 1,
      "name": "总公司",
      "has_children": true,
      "full_name": "总公司",
      "children": [],
      "parent": null
    }
  ]
}
```

---

### 查询单个部门

**接口：** `GET /api/c/compapi/v2/usermanage/retrieve_department/`

**请求参数：**

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| id | string | 是 | 部门ID |
| fields | string | 否 | 返回字段 |

---

### 查询部门用户

**接口：** `GET /api/c/compapi/v2/usermanage/list_department_profiles/`

**请求参数：**

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| id | string | 是 | 部门ID |
| lookup_field | string | 否 | 查询字段，默认id |
| recursive | bool | 否 | 是否级联查询子部门用户 |

---

### 查询用户部门

**接口：** `GET /api/c/compapi/v2/usermanage/list_profile_departments/`

**请求参数：**

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| id | string | 是 | 用户ID |
| lookup_field | string | 否 | 查询字段，默认username |
| with_family | bool | 否 | 是否返回部门树 |

---

## 登录接口

### 获取用户信息

**接口：** `GET /api/c/compapi/v2/bk_login/get_user/`

**请求参数：**

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| bk_app_code | string | 是 | 应用ID |
| bk_app_secret | string | 是 | 应用密钥 |
| bk_token | string | 是 | 登录态Token |

**响应示例：**
```json
{
  "result": true,
  "code": 0,
  "message": "OK",
  "data": {
    "bk_username": "admin",
    "qq": "12345",
    "bk_role": 1,
    "language": "zh-cn",
    "phone": "13800138000",
    "wx_userid": "",
    "email": "admin@company.com",
    "chname": "管理员",
    "time_zone": "Asia/Shanghai"
  }
}
```

---

## 响应格式

### 成功响应

```json
{
  "result": true,
  "code": 0,
  "message": "Success",
  "data": { ... }
}
```

### 失败响应

```json
{
  "result": false,
  "code": 1200,
  "message": "错误信息",
  "data": null
}
```

---

## 错误码说明

| 错误码 | 说明 |
|--------|------|
| 0 | 成功 |
| 1200 | 认证失败 |
| 1300 | 参数错误 |
| 1400 | 资源不存在 |
| 1500 | 服务器内部错误 |

---

> 最近更新时间：2026-03-24