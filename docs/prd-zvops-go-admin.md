# ZVOPS 后台管理系统 产品需求文档 (PRD)

> 版本: v1.0
> 日期: 2026-04-23
> 技术栈: Go + Kratos + Gin + GORM + Consul + TiKV + JuiceFS
> 前端: Vue 3.5 + Element Plus 2.x + TypeScript 5.6 + Vite 6.4 + Pinia 3
> 参考: RuoYi-Cloud 微服务架构 + 蓝鲸智云产品体系

---

## 1. 产品概述

### 1.1 产品定位

ZVOPS 是面向中大型企业的运维管理平台，融合 RuoYi-Cloud 的权限体系与蓝鲸智云的运维能力，提供统一的用户管理、权限控制、配置管理、作业执行和工作流编排能力。

### 1.2 核心价值

- **统一权限**: RBAC + 组织架构混合模型，支持三级管理员体系
- **灵活配置**: 自定义模型 + 业务拓扑，适应不同业务场景
- **高效运维**: 脚本执行 + 作业编排 + 定时任务一站式管理
- **标准流程**: 可视化工作流 + 审批集成，规范化运维操作
- **Go 性能**: 高并发、低资源占用，单机万级 QPS

### 1.3 目标用户

| 角色 | 职责 | 典型操作 |
|------|------|----------|
| 超级管理员 | 平台初始化、全局配置 | 系统设置、管理员分配 |
| 系统管理员 | 模块级管理 | 用户审批、权限分配、模型管理 |
| 层级管理员 | 部门/业务范围管理 | 本部门用户管理、业务配置 |
| 普通用户 | 日常运维操作 | 执行作业、查看配置、提交工单 |
| 审计员 | 操作审计与合规 | 查看日志、导出报表 |

---

## 2. 技术架构

### 2.1 整体架构

```
                          ┌─────────────────┐
                          │   Nginx / CDN    │
                          └────────┬────────┘
                                   │
                    ┌──────────────┴──────────────┐
                    │                             │
              ┌─────┴─────┐               ┌───────┴───────┐
              │  Vue 3 SPA │               │  Static Assets │
              │  :80/:443  │               │   JuiceFS/Nginx│
              └─────┬──────┘               └───────────────┘
                    │ HTTP/HTTPS
              ┌─────┴──────┐
              │  API Gateway│  zvops-gateway [:8080]
              │  (Kratos)   │  路由/限流/认证/日志
              └─────┬──────┘
                    │ gRPC
        ┌───────────┼───────────┬───────────┬───────────┐
        │           │           │           │           │
   ┌────┴────┐ ┌───┴───┐ ┌────┴────┐ ┌────┴────┐ ┌───┴───┐
   │  Auth   │ │System │ │  CMDB   │ │  Job    │ │ SOPS  │
   │ [:9200] │ │[:9201]│ │ [:9202] │ │ [:9203] │ │[:9204]│
   └────┬────┘ └───┬───┘ └────┬────┘ └────┬────┘ └───┬───┘
        │          │          │           │          │
        └──────────┴──────────┴─────┬─────┴──────────┘
                                   │
                    ┌──────────────┬┴┬──────────────┐
                    │              │ │              │
              ┌─────┴────┐  ┌─────┴────┐   ┌──────┴───┐
              │  MySQL   │  │  TiKV    │   │ JuiceFS  │
              │  主数据库  │  │ 缓存/KV  │   │ 文件存储  │
              └──────────┘  └──────────┘   └──────────┘
                    │              │              │
              ┌─────┴──────────────┴──────────────┴─────┐
              │              Consul (注册/配置中心)         │
              └──────────────────────────────────────────┘
```

### 2.2 技术选型

| 层级 | 技术 | 版本 | 用途 |
|------|------|------|------|
| 微服务框架 | Go-Kratos | 2.x | 服务治理、gRPC+HTTP 双协议 |
| HTTP 框架 | Gin | 1.x | HTTP 路由、中间件、请求处理 |
| ORM | GORM | 2.x | 数据库操作、模型映射、迁移 |
| 注册配置中心 | Consul | 1.x | 服务注册与发现、KV 配置、健康检查 |
| 缓存/KV | TiKV | 7.x | 分布式键值存储，替代 Redis |
| 对象存储 | JuiceFS | 1.x | 分布式文件系统，替代 MinIO |
| 关系数据库 | MySQL | 8.x | 主数据存储 |
| 认证 | JWT + OAuth2 | - | 无状态令牌 + 第三方登录 |
| 通信协议 | gRPC + HTTP | - | 内部服务 gRPC，对外 HTTP |
| 前端 | Vue 3 + Element Plus | 3.5/2.x | 管理后台 UI |
| 构建工具 | Vite | 6.x | 前端构建与开发 |
| 包管理 | pnpm | 9.x | 前端依赖管理 |

### 2.3 微服务划分

| 服务 | 端口 | 职责 | 依赖 |
|------|------|------|------|
| zvops-gateway | :8080 | API 网关，路由分发、认证校验、限流熔断 | Consul, Auth |
| zvops-auth | :9200 | 认证中心，登录/登出、令牌管理、OAuth2 | System, Consul |
| zvops-system | :9201 | 用户/组织/权限/字典/配置/日志 | MySQL, TiKV, Consul |
| zvops-cmdb | :9202 | 自定义模型/业务拓扑/数据审计 | MySQL, Consul |
| zvops-job | :9203 | 脚本管理/作业编排/定时任务/文件分发 | MySQL, TiKV, Consul |
| zvops-sops | :9204 | 流程编排/模板管理/审批集成 | MySQL, Consul |
| zvops-file | :9300 | 文件服务，上传/下载/预览 | JuiceFS, Consul |
| zvops-common | - | 共享库（错误码、工具函数、中间件） | - |
| zvops-api | - | Proto 定义 + 生成的 gRPC/HTTP 客户端 | - |

### 2.4 服务间通信

- **内部调用**: gRPC (Go-Kratos 原生支持)
- **对外接口**: HTTP RESTful (Gin 路由)
- **双协议**: Kratos 通过 `proto` 定义同时生成 gRPC 和 HTTP 代码
- **服务发现**: Consul 服务注册 + DNS/HTTP 查询
- **链路追踪**: OpenTelemetry + Jaeger

---

## 3. 子系统详细设计

### 3.1 用户管理子系统

> 参考: 蓝鲸用户管理 (BK-User) + RuoYi 用户管理

#### 3.1.1 功能清单

| 功能模块 | 功能项 | 优先级 | 说明 |
|----------|--------|--------|------|
| 用户管理 | 用户 CRUD | P0 | 新增/编辑/删除/查看用户信息 |
| | 用户导入导出 | P1 | Excel 批量导入导出用户数据 |
| | 用户状态管理 | P0 | 启用/禁用/解锁/强制下线 |
| | 密码管理 | P0 | 修改密码/重置密码/密码策略配置 |
| | 在线用户 | P1 | 查看在线用户列表，支持强制下线 |
| 组织管理 | 多级组织架构 | P0 | 支持无限层级的部门/组织树 |
| | 组织排序 | P1 | 拖拽排序组织节点 |
| | 组织人员管理 | P0 | 组织下的人员添加/移除 |
| 外部集成 | LDAP/AD 同步 | P1 | 定期同步 LDAP/AD 目录信息 |
| | 第三方登录 | P2 | OAuth2.0 对接企业微信/钉钉/飞书 |
| 个人中心 | 个人信息 | P0 | 查看/编辑个人资料 |
| | 安全设置 | P0 | 修改密码、绑定邮箱/手机 |
| | 操作日志 | P1 | 查看个人操作历史 |

#### 3.1.2 数据模型

```protobuf
message SysUser {
  int64  user_id      = 1;
  int64  dept_id      = 2;
  string user_name    = 3;
  string nick_name    = 4;
  string user_type    = 5;   // 用户类型 (00系统 01普通)
  string email        = 6;
  string phonenumber  = 7;
  string sex          = 8;   // 性别 (0男 1女 2未知)
  string avatar       = 9;
  string status       = 10;  // 状态 (0正常 1停用)
  string login_ip     = 11;
  string login_date   = 12;
  int64  create_by    = 13;
  string create_time  = 14;
  int64  update_by    = 15;
  string update_time  = 16;
  string remark       = 17;
  SysDept dept        = 18;
  repeated SysRole roles = 19;
}

message SysDept {
  int64  dept_id     = 1;
  int64  parent_id   = 2;
  string ancestors   = 3;  // 祖级列表 (0,100,101)
  string dept_name   = 4;
  int32  order_num   = 5;
  string leader      = 6;
  string status      = 7;
  repeated SysDept children = 8;
}
```

#### 3.1.3 API 接口

| 方法 | 路径 | 说明 |
|------|------|------|
| GET | /system/user/list | 查询用户列表（分页） |
| GET | /system/user/{userId} | 查询用户详情 |
| POST | /system/user | 新增用户 |
| PUT | /system/user | 修改用户 |
| DELETE | /system/user/{userIds} | 删除用户（支持批量） |
| PUT | /system/user/profile | 修改个人信息 |
| PUT | /system/user/profile/password | 修改密码 |
| PUT | /system/user/status | 修改用户状态 |
| GET | /system/user/profile | 获取个人信息 |
| POST | /system/user/import | 导入用户 |
| GET | /system/user/export | 导出用户 |
| GET | /system/dept/list | 查询部门列表 |
| GET | /system/dept/{deptId} | 查询部门详情 |
| POST | /system/dept | 新增部门 |
| PUT | /system/dept | 修改部门 |
| DELETE | /system/dept/{deptId} | 删除部门 |

---

### 3.2 权限中心子系统

> 参考: 蓝鲸权限中心 (BK-IAM) + RuoYi 权限管理

#### 3.2.1 功能清单

| 功能模块 | 功能项 | 优先级 | 说明 |
|----------|--------|--------|------|
| 角色管理 | 角色 CRUD | P0 | 新增/编辑/删除/查看角色 |
| | 角色数据权限 | P0 | 分配角色的数据范围 |
| | 角色成员管理 | P0 | 为角色分配用户 |
| 菜单管理 | 菜单 CRUD | P0 | 新增/编辑/删除菜单/按钮权限 |
| | 菜单排序 | P0 | 拖拽调整菜单层级和排序 |
| | 路由动态生成 | P0 | 根据角色权限动态生成前端路由 |
| 权限控制 | 功能权限 | P0 | 菜单/按钮级别的访问控制 |
| | 数据权限 | P0 | 全部/自定义/本部门/本部门及以下/仅本人 |
| | 接口权限 | P1 | API 级别的访问控制 |
| 三级管理 | 超级管理员 | P0 | 全局最高权限，平台初始化 |
| | 系统管理员 | P0 | 模块级管理权限 |
| | 层级管理员 | P1 | 部门/业务范围内的管理权限 |
| 审批流 | 权限申请 | P2 | 用户申请角色，管理员审批 |
| | 审批记录 | P2 | 查看权限变更审批历史 |

#### 3.2.2 权限模型

```
RBAC + 组织架构混合模型:

  用户 (SysUser)
    ├── N:M ── 角色 (SysRole)
    │           ├── N:M ── 菜单/按钮 (SysMenu)
    │           └── 数据范围 (data_scope)
    │               ├── 1 = 全部数据权限
    │               ├── 2 = 自定义数据权限
    │               ├── 3 = 本部门数据权限
    │               ├── 4 = 本部门及以下数据权限
    │               └── 5 = 仅本人数据权限
    └── N:1 ── 部门 (SysDept)
                └── 层级管理员作用域
```

#### 3.2.3 数据模型

```protobuf
message SysRole {
  int64  role_id      = 1;
  string role_name    = 2;
  string role_key     = 3;   // 权限字符
  int32  role_sort    = 4;
  string data_scope   = 5;   // 数据范围
  string status       = 6;
  int64  create_by    = 7;
  string create_time  = 8;
  string remark       = 9;
  repeated SysUser users = 10;
}

message SysMenu {
  int64  menu_id      = 1;
  string menu_name    = 2;
  int64  parent_id    = 3;
  int32  order_num    = 4;
  string path         = 5;   // 路由地址
  string component    = 6;   // 组件路径
  string query        = 7;   // 路由参数
  string is_frame     = 8;   // 是否外链 (0是 1否)
  string is_cache     = 9;   // 是否缓存 (0缓存 1不缓存)
  string menu_type    = 10;  // 类型 (M目录 C菜单 F按钮)
  string visible      = 11;  // 显示状态
  string status       = 12;
  string perms        = 13;  // 权限标识
  string icon         = 14;  // 菜单图标
}
```

#### 3.2.4 API 接口

| 方法 | 路径 | 说明 |
|------|------|------|
| GET | /system/role/list | 查询角色列表（分页） |
| GET | /system/role/{roleId} | 查询角色详情 |
| POST | /system/role | 新增角色 |
| PUT | /system/role | 修改角色 |
| DELETE | /system/role/{roleIds} | 删除角色 |
| PUT | /system/role/dataScope | 修改数据权限 |
| GET | /system/menu/list | 查询菜单列表 |
| GET | /system/menu/{menuId} | 查询菜单详情 |
| POST | /system/menu | 新增菜单 |
| PUT | /system/menu | 修改菜单 |
| DELETE | /system/menu/{menuId} | 删除菜单 |
| GET | /system/menu/roleMenuTreeselect/{roleId} | 获取角色菜单树 |
| GET | /system/menu/treeselect | 获取菜单树 |

---

### 3.3 配置管理子系统 (CMDB)

> 参考: 蓝鲸配置平台 (BK-CMDB) + RuoYi 系统配置

#### 3.3.1 功能清单

| 功能模块 | 功能项 | 优先级 | 说明 |
|----------|--------|--------|------|
| 字典管理 | 字典类型 CRUD | P0 | 管理字典分类 |
| | 字典数据 CRUD | P0 | 管理字典键值对 |
| 参数配置 | 系统参数管理 | P0 | 系统级配置参数的增删改查 |
| | 参数分组 | P1 | 按模块分组管理参数 |
| 自定义模型 | 模型定义 | P1 | 自定义对象模型（字段/关系/校验规则） |
| | 模型实例 | P1 | 基于模型创建和管理数据实例 |
| | 模型关系 | P2 | 定义模型间的关联关系 |
| 业务拓扑 | 拓扑树管理 | P2 | 业务-集群-模块-主机层级拓扑 |
| | 拓扑可视化 | P2 | 拓扑关系图形化展示 |
| 数据审计 | 变更记录 | P1 | 所有配置变更的完整审计追踪 |
| | 数据快照 | P2 | 配置数据的历史快照与对比 |
| 通知管理 | 通知渠道 | P1 | 邮件/短信/企业微信通知配置 |
| | 通知模板 | P1 | 通知消息模板管理 |
| 日志管理 | 操作日志 | P0 | 记录所有用户操作行为 |
| | 登录日志 | P0 | 记录所有登录/登出事件 |

#### 3.3.2 数据模型

```protobuf
message SysDictType {
  int64  dict_id     = 1;
  string dict_name   = 2;
  string dict_type   = 3;  // 字典类型 (唯一标识)
  string status      = 4;
  string create_by   = 5;
  string create_time = 6;
  string remark      = 7;
}

message SysDictData {
  int64  dict_code   = 1;
  int64  dict_sort   = 2;
  string dict_label  = 3;
  string dict_value  = 4;
  string dict_type   = 5;
  string css_class   = 6;
  string list_class  = 7;
  string is_default  = 8;  // 是否默认 (Y/N)
  string status      = 9;
  string create_by   = 10;
  string create_time = 11;
  string remark      = 12;
}

message SysConfig {
  int64  config_id   = 1;
  string config_name = 2;
  string config_key  = 3;
  string config_value = 4;
  string config_type = 5;  // 系统/内置 (Y/N)
  string create_by   = 6;
  string create_time = 7;
  string remark      = 8;
}

message SysOperLog {
  int64  oper_id       = 1;
  string title         = 2;
  int32  business_type = 3;  // 0其它 1新增 2修改 3删除
  string method        = 4;
  string request_method = 5;
  int64  oper_user_id  = 6;
  string oper_url      = 7;
  string oper_ip       = 8;
  string oper_param    = 9;
  string json_result   = 10;
  int32  status        = 11; // 0正常 1异常
  string error_msg     = 12;
  string oper_time     = 13;
}

message SysLoginLog {
  int64  info_id       = 1;
  string user_name     = 2;
  string ipaddr        = 3;
  string login_location = 4;
  string browser       = 5;
  string os            = 6;
  int32  status        = 7;  // 0成功 1失败
  string msg           = 8;
  string login_time    = 9;
}
```

#### 3.3.3 API 接口

| 方法 | 路径 | 说明 |
|------|------|------|
| GET | /system/dict/type/list | 查询字典类型列表 |
| GET | /system/dict/type/{dictId} | 查询字典类型详情 |
| POST | /system/dict/type | 新增字典类型 |
| PUT | /system/dict/type | 修改字典类型 |
| DELETE | /system/dict/type/{dictIds} | 删除字典类型 |
| GET | /system/dict/data/list | 查询字典数据列表 |
| GET | /system/dict/data/{dictCode} | 查询字典数据详情 |
| POST | /system/dict/data | 新增字典数据 |
| PUT | /system/dict/data | 修改字典数据 |
| DELETE | /system/dict/data/{dictCodes} | 删除字典数据 |
| GET | /system/dict/data/type/{dictType} | 根据类型查询字典数据 |
| GET | /system/config/list | 查询参数列表 |
| GET | /system/config/{configId} | 查询参数详情 |
| POST | /system/config | 新增参数 |
| PUT | /system/config | 修改参数 |
| DELETE | /system/config/{configIds} | 删除参数 |
| GET | /system/config/configKey/{configKey} | 根据键名查询参数值 |
| GET | /system/operlog/list | 查询操作日志列表 |
| DELETE | /system/operlog/{operIds} | 删除操作日志 |
| POST | /system/operlog/clean | 清空操作日志 |
| GET | /system/loginlog/list | 查询登录日志列表 |
| DELETE | /system/loginlog/{infoIds} | 删除登录日志 |
| POST | /system/loginlog/clean | 清空登录日志 |

---

### 3.4 作业管理子系统

> 参考: 蓝鲸作业平台 (BK-JOB) + RuoYi 定时任务

#### 3.4.1 功能清单

| 功能模块 | 功能项 | 优先级 | 说明 |
|----------|--------|--------|------|
| 脚本管理 | 脚本 CRUD | P0 | 新增/编辑/删除/查看脚本 |
| | 脚本版本 | P1 | 脚本多版本管理，支持回滚 |
| | 脚本在线调试 | P1 | 在线执行脚本并查看输出 |
| | 脚本标签 | P1 | 脚本分类标签管理 |
| 作业编排 | 作业模板 CRUD | P0 | 定义作业步骤和执行顺序 |
| | 步骤类型 | P0 | 脚本执行/文件分发/人工确认 |
| | 全局变量 | P1 | 作业级别变量定义和传递 |
| | 作业执行 | P0 | 触发作业并查看执行进度 |
| | 执行历史 | P0 | 查看历史执行记录和日志 |
| 定时任务 | Cron 任务管理 | P0 | 创建/编辑/删除/暂停定时任务 |
| | 执行记录 | P0 | 定时任务执行日志查看 |
| | 任务告警 | P1 | 任务执行失败通知 |
| 文件分发 | 上传文件 | P1 | 上传文件到 JuiceFS |
| | 分发到目标 | P1 | 将文件分发到指定主机 |
| | 下载文件 | P1 | 从目标主机拉取文件 |

#### 3.4.2 数据模型

```protobuf
message JobScript {
  int64  script_id    = 1;
  string script_name  = 2;
  string script_type  = 3;   // Shell/Python/PowerShell/SQL
  string content      = 4;
  string description  = 5;
  string tags         = 6;
  int32  version      = 7;
  string status       = 8;   // 草稿/已发布/已禁用
  int64  create_by    = 9;
  string create_time  = 10;
  string update_time  = 11;
}

message JobTemplate {
  int64  job_id       = 1;
  string job_name     = 2;
  string description  = 3;
  repeated JobStep steps = 4;
  map<string, string> global_vars = 5;
  string status       = 6;
  int64  create_by    = 7;
  string create_time  = 8;
  string update_time  = 9;
}

message JobStep {
  int64  step_id      = 1;
  string step_name    = 2;
  string step_type    = 3;   // SCRIPT/FILE/DISPATCH/MANUAL_CONFIRM
  string script_id    = 4;
  string content      = 5;   // 步骤内容 (JSON)
  int32  timeout      = 6;
  int32  order_num    = 7;
  string on_fail      = 8;   // STOP/SKIP/RETRY
  int32  retry_count  = 9;
}

message SysJob {
  int64  job_id       = 1;
  string job_name     = 2;
  string job_group    = 3;
  string invoke_target = 4;
  string cron_expression = 5;
  string misfire_policy = 6;  // 立即/忽略/下次
  string concurrent   = 7;   // 0允许 1禁止
  string status       = 8;
  string create_by    = 9;
  string create_time  = 10;
}

message JobExecution {
  int64  exec_id      = 1;
  int64  job_id       = 2;
  string trigger_type = 3;   // MANUAL/SCHEDULE/API
  string status       = 4;   // PENDING/RUNNING/SUCCESS/FAILED/CANCELED
  string start_time   = 5;
  string end_time     = 6;
  string result       = 7;   // 执行结果 (JSON)
  int64  operator     = 8;
}
```

#### 3.4.3 API 接口

| 方法 | 路径 | 说明 |
|------|------|------|
| GET | /job/script/list | 查询脚本列表 |
| GET | /job/script/{scriptId} | 查询脚本详情 |
| POST | /job/script | 新增脚本 |
| PUT | /job/script | 修改脚本 |
| DELETE | /job/script/{scriptIds} | 删除脚本 |
| POST | /job/script/debug | 在线调试脚本 |
| GET | /job/template/list | 查询作业模板列表 |
| GET | /job/template/{jobId} | 查询作业模板详情 |
| POST | /job/template | 新增作业模板 |
| PUT | /job/template | 修改作业模板 |
| DELETE | /job/template/{jobIds} | 删除作业模板 |
| POST | /job/template/{jobId}/execute | 执行作业 |
| GET | /job/execution/{execId} | 查询执行详情 |
| GET | /job/execution/{execId}/log | 查询执行日志 |
| POST | /job/execution/{execId}/cancel | 取消执行 |
| GET | /job/execution/list | 查询执行历史 |
| GET | /monitor/job/list | 查询定时任务列表 |
| GET | /monitor/job/{jobId} | 查询定时任务详情 |
| POST | /monitor/job | 新增定时任务 |
| PUT | /monitor/job | 修改定时任务 |
| DELETE | /monitor/job/{jobIds} | 删除定时任务 |
| PUT | /monitor/job/changeStatus | 修改任务状态 |
| POST | /monitor/job/run | 立即执行任务 |

---

### 3.5 标准作业流程子系统 (SOPS)

> 参考: 蓝鲸标准运维 (BK-SOPS) + RuoYi 流程管理

#### 3.5.1 功能清单

| 功能模块 | 功能项 | 优先级 | 说明 |
|----------|--------|--------|------|
| 流程设计 | 流程模板 CRUD | P0 | 创建/编辑/删除/查看流程模板 |
| | 可视化编排 | P0 | 拖拽式流程节点编排 |
| | 节点类型 | P0 | 任务节点/网关节点/子流程/并行/条件 |
| | 流程变量 | P0 | 流程级别输入/输出变量 |
| | 流程导入导出 | P1 | JSON 格式导入导出流程定义 |
| 流程执行 | 发起流程 | P0 | 选择模板 + 填写变量发起执行 |
| | 执行监控 | P0 | 实时查看流程执行状态 |
| | 暂停/恢复/取消 | P1 | 流程执行过程控制 |
| | 重试失败节点 | P1 | 失败节点重试执行 |
| 审批集成 | 审批节点 | P0 | 流程中嵌入审批环节 |
| | 审批通知 | P1 | 待审批任务消息通知 |
| | 审批记录 | P0 | 审批意见和操作记录 |
| 模板管理 | 模板分类 | P1 | 流程模板按业务/类型分类 |
| | 模板收藏 | P2 | 常用模板快速收藏 |
| | 模板权限 | P1 | 模板级别的使用权限控制 |

#### 3.5.2 数据模型

```protobuf
message SopsTemplate {
  int64  template_id   = 1;
  string template_name = 2;
  string category      = 3;
  string description   = 4;
  string definition    = 5;   // 流程定义 (JSON)
  repeated SopsVar variables = 6;
  string status        = 7;   // 草稿/已发布/已禁用
  int64  create_by     = 8;
  string create_time   = 9;
  string update_time   = 10;
}

message SopsVar {
  string key           = 1;
  string name          = 2;
  string var_type      = 3;   // STRING/NUMBER/LIST/MAP
  string default_value = 4;
  bool   required      = 5;
  string description   = 6;
}

message SopsExecution {
  int64  exec_id       = 1;
  int64  template_id   = 2;
  string exec_name     = 3;
  string status        = 4;   // PENDING/RUNNING/SUSPENDED/SUCCESS/FAILED/CANCELED
  map<string, string> inputs = 5;
  string current_node  = 6;
  string start_time    = 7;
  string end_time      = 8;
  int64  operator      = 9;
}

message SopsNode {
  string node_id       = 1;
  string node_name     = 2;
  string node_type     = 3;   // TASK/GATEWAY/SUB_PROCESS/PARALLEL/CONDITION/APPROVAL
  string config        = 4;   // 节点配置 (JSON)
  repeated string next_nodes = 5;
  int32  timeout       = 6;
  string on_fail       = 7;
}

message SopsApproval {
  int64  approval_id   = 1;
  int64  exec_id       = 2;
  string node_id       = 3;
  int64  approver_id   = 4;
  string status        = 5;   // PENDING/APPROVED/REJECTED
  string comment       = 6;
  string approve_time  = 7;
}
```

#### 3.5.3 API 接口

| 方法 | 路径 | 说明 |
|------|------|------|
| GET | /sops/template/list | 查询流程模板列表 |
| GET | /sops/template/{templateId} | 查询模板详情 |
| POST | /sops/template | 新增模板 |
| PUT | /sops/template | 修改模板 |
| DELETE | /sops/template/{templateIds} | 删除模板 |
| POST | /sops/template/{templateId}/publish | 发布模板 |
| POST | /sops/execution/start | 发起流程执行 |
| GET | /sops/execution/{execId} | 查询执行详情 |
| GET | /sops/execution/{execId}/nodes | 查询执行节点状态 |
| POST | /sops/execution/{execId}/suspend | 暂停执行 |
| POST | /sops/execution/{execId}/resume | 恢复执行 |
| POST | /sops/execution/{execId}/cancel | 取消执行 |
| POST | /sops/execution/{execId}/retry/{nodeId} | 重试节点 |
| GET | /sops/execution/list | 查询执行历史 |
| POST | /sops/approval/{approvalId}/approve | 审批通过 |
| POST | /sops/approval/{approvalId}/reject | 审批拒绝 |
| GET | /sops/approval/pending | 查询待审批列表 |

---

### 3.6 基础设施服务

#### 3.6.1 API 网关 (zvops-gateway)

| 功能 | 说明 |
|------|------|
| 路由分发 | 根据请求路径分发到对应微服务 |
| 认证校验 | JWT Token 验证，提取用户信息注入请求头 |
| 限流熔断 | 基于令牌桶的请求限流，基于错误率的熔断 |
| 统一日志 | 记录请求/响应日志 |
| CORS | 处理跨域请求 |
| 请求压缩 | gzip 压缩响应 |

#### 3.6.2 认证中心 (zvops-auth)

| 功能模块 | 功能项 | 说明 |
|----------|--------|------|
| 登录认证 | 账号密码登录 | 支持验证码 |
| | 短信/邮箱验证码登录 | P1 |
| | 第三方 OAuth2 登录 | P2 |
| | LDAP/AD 登录 | P1 |
| 令牌管理 | JWT 签发 | Access Token + Refresh Token |
| | Token 刷新 | Refresh Token 换取新 Access Token |
| | Token 吊销 | 登出时将 Token 加入黑名单 (TiKV) |
| 验证码 | 图形验证码 | 数字/字母混合验证码 |
| | 短信验证码 | P1 |
| 安全策略 | 登录失败锁定 | 连续失败 N 次后锁定账户 |
| | 密码强度校验 | 长度/复杂度/历史密码检查 |
| | 登录设备管理 | P1，记录和管理登录设备 |

#### 3.6.3 文件服务 (zvops-file)

| 功能 | 说明 |
|------|------|
| 文件上传 | 支持单文件/分片上传到 JuiceFS |
| 文件下载 | 支持断点续传 |
| 文件预览 | 图片/PDF 在线预览 |
| 文件管理 | 文件列表/删除/目录管理 |
| 权限控制 | 文件级别的访问权限 |

#### 3.6.4 代码生成器

| 功能 | 说明 |
|------|------|
| 表导入 | 从 MySQL 表结构生成 Go 代码 |
| 模板管理 | 自定义代码生成模板 |
| 生成选项 | 选择生成 API/Service/Repository/Proto/Frontend |
| 预览下载 | 在线预览生成代码，打包下载 |

#### 3.6.5 监控服务

| 功能 | 说明 |
|------|------|
| 服务监控 | 查看各微服务运行状态、Go 运行时指标 |
| 服务器监控 | CPU/内存/磁盘/网络指标采集 |
| 缓存监控 | TiKV 连接池、命中率、操作统计 |
| 数据库监控 | MySQL 连接池、慢查询、锁等待 |

#### 3.6.6 通知服务

| 通知渠道 | 说明 |
|----------|------|
| 站内消息 | 系统通知、待办提醒 |
| 邮件通知 | SMTP 邮件发送 |
| 企业微信 | 企业微信机器人/应用消息 |
| 钉钉 | 钉钉机器人/工作通知 |
| 飞书 | 飞书机器人/消息卡片 |

---

## 4. 前端设计

### 4.1 技术规范

| 项目 | 技术 | 版本 |
|------|------|------|
| 框架 | Vue | 3.5.x |
| UI 库 | Element Plus | 2.x |
| 状态管理 | Pinia | 3.x |
| 路由 | Vue Router | 4.x |
| HTTP 客户端 | Axios | 1.x |
| 构建工具 | Vite | 6.4.x |
| 语言 | TypeScript | 5.6.x |
| 图表 | ECharts | 5.x |

### 4.2 页面结构

```
src/
├── api/                    # API 接口层
│   ├── login.ts
│   ├── system/             # 系统管理 API
│   │   ├── user.ts
│   │   ├── role.ts
│   │   ├── menu.ts
│   │   ├── dept.ts
│   │   ├── dict.ts
│   │   ├── config.ts
│   │   └── log.ts
│   ├── monitor/            # 监控 API
│   ├── job/                # 作业管理 API
│   ├── sops/               # 流程编排 API
│   └── cmdb/               # 配置管理 API
├── views/
│   ├── login.vue           # 登录页
│   ├── index.vue           # 首页 Dashboard
│   ├── system/             # 系统管理页面
│   │   ├── user/
│   │   ├── role/
│   │   ├── menu/
│   │   ├── dept/
│   │   ├── dict/
│   │   ├── config/
│   │   └── log/
│   ├── monitor/            # 监控中心页面
│   ├── job/                # 作业管理页面
│   │   ├── script/
│   │   ├── template/
│   │   └── execution/
│   ├── sops/               # 流程编排页面
│   │   ├── template/
│   │   ├── execution/
│   │   └── approval/
│   └── cmdb/               # 配置管理页面
├── components/             # 公共组件
├── layout/                 # 布局组件
├── router/                 # 路由配置
├── store/                  # Pinia Store
├── utils/                  # 工具函数
├── types/                  # TypeScript 类型定义
│   └── api/
│       ├── common.ts
│       ├── login.ts
│       ├── system/
│       │   ├── user.ts
│       │   ├── role.ts
│       │   ├── menu.ts
│       │   └── ...
│       ├── job/
│       ├── sops/
│       └── cmdb/
└── assets/                 # 静态资源
```

### 4.3 核心页面

| 页面 | 路径 | 功能 |
|------|------|------|
| 登录 | /login | 账号密码 + 验证码登录 |
| 首页 | /index | 数据概览、快捷操作、待办事项 |
| 用户管理 | /system/user | 用户列表 CRUD、分配角色、导入导出 |
| 角色管理 | /system/role | 角色列表 CRUD、权限分配 |
| 菜单管理 | /system/menu | 菜单树形结构管理 |
| 部门管理 | /system/dept | 组织架构树形管理 |
| 字典管理 | /system/dict | 字典类型 + 字典数据管理 |
| 参数设置 | /system/config | 系统参数配置 |
| 操作日志 | /monitor/operlog | 操作日志查询 |
| 登录日志 | /monitor/loginlog | 登录日志查询 |
| 脚本管理 | /job/script | 脚本 CRUD + 在线调试 |
| 作业编排 | /job/template | 作业模板 CRUD + 执行 |
| 定时任务 | /monitor/job | Cron 任务管理 |
| 流程设计 | /sops/template | 可视化流程编排 |
| 流程执行 | /sops/execution | 流程执行监控 |
| 审批中心 | /sops/approval | 待审批/已审批 |
| 代码生成 | /tool/gen | 代码生成器 |
| 服务监控 | /monitor/server | 服务器状态监控 |

---

## 5. 非功能性需求

### 5.1 性能要求

| 指标 | 目标值 | 说明 |
|------|--------|------|
| API 平均响应时间 | < 100ms | 简单查询接口 |
| API P99 响应时间 | < 500ms | 复杂查询/聚合接口 |
| 并发用户数 | >= 1000 | 同时在线操作用户 |
| 系统吞吐量 | >= 5000 QPS | 网关层总吞吐 |
| 页面首屏加载 | < 2s | 内网环境 |
| 文件上传 | 50MB/s+ | JuiceFS 写入性能 |

### 5.2 可用性要求

| 指标 | 目标值 |
|------|--------|
| 系统可用性 | 99.9% (年停机 < 8.76h) |
| RPO (恢复点目标) | < 5min |
| RTO (恢复时间目标) | < 15min |
| 数据备份 | 每日全量 + 实时增量 |

### 5.3 安全要求

| 要求 | 实现方式 |
|------|----------|
| 传输加密 | HTTPS/TLS 1.3 |
| 认证机制 | JWT + OAuth2.0 |
| 密码存储 | bcrypt 加盐哈希 |
| SQL 注入防护 | GORM 参数化查询 |
| XSS 防护 | 输入过滤 + CSP 策略 |
| CSRF 防护 | SameSite Cookie + Token |
| 敏感数据脱敏 | 日志中手机号/身份证号脱敏 |
| 操作审计 | 关键操作全量日志记录 |
| 权限校验 | 每个接口强制鉴权中间件 |
| 速率限制 | 令牌桶限流，防暴力破解 |

### 5.4 可扩展性

| 维度 | 策略 |
|------|------|
| 水平扩展 | 无状态服务 + Consul 负载均衡 |
| 数据库扩展 | 读写分离 + 分库分表预留 |
| 缓存扩展 | TiKV 原生分布式 |
| 存储扩展 | JuiceFS 分布式文件系统 |
| 功能扩展 | 微服务架构，新增服务独立部署 |

---

## 6. 数据库设计

### 6.1 核心表

#### sys_user (用户表)

| 字段 | 类型 | 说明 |
|------|------|------|
| user_id | bigint PK | 用户ID |
| dept_id | bigint FK | 部门ID |
| user_name | varchar(30) UNIQUE | 用户账号 |
| nick_name | varchar(30) | 用户昵称 |
| user_type | varchar(2) | 用户类型 |
| email | varchar(50) | 邮箱 |
| phonenumber | varchar(11) | 手机号 |
| sex | char(1) | 性别 |
| avatar | varchar(100) | 头像路径 |
| password | varchar(100) | 密码 (bcrypt) |
| status | char(1) | 状态 |
| login_ip | varchar(128) | 最后登录IP |
| login_date | datetime | 最后登录时间 |
| create_by | bigint | 创建者 |
| create_time | datetime | 创建时间 |
| update_by | bigint | 更新者 |
| update_time | datetime | 更新时间 |
| remark | varchar(500) | 备注 |

#### sys_role (角色表)

| 字段 | 类型 | 说明 |
|------|------|------|
| role_id | bigint PK | 角色ID |
| role_name | varchar(30) | 角色名称 |
| role_key | varchar(100) | 权限字符 |
| role_sort | int | 显示顺序 |
| data_scope | char(1) | 数据范围 |
| status | char(1) | 状态 |
| create_by | bigint | 创建者 |
| create_time | datetime | 创建时间 |
| update_by | bigint | 更新者 |
| update_time | datetime | 更新时间 |
| remark | varchar(500) | 备注 |

#### sys_menu (菜单表)

| 字段 | 类型 | 说明 |
|------|------|------|
| menu_id | bigint PK | 菜单ID |
| menu_name | varchar(50) | 菜单名称 |
| parent_id | bigint | 父菜单ID |
| order_num | int | 显示顺序 |
| path | varchar(200) | 路由地址 |
| component | varchar(255) | 组件路径 |
| query | varchar(255) | 路由参数 |
| is_frame | char(1) | 是否外链 |
| is_cache | char(1) | 是否缓存 |
| menu_type | char(1) | 类型 (M/C/F) |
| visible | char(1) | 显示状态 |
| status | char(1) | 状态 |
| perms | varchar(100) | 权限标识 |
| icon | varchar(100) | 菜单图标 |
| create_by | bigint | 创建者 |
| create_time | datetime | 创建时间 |
| update_by | bigint | 更新者 |
| update_time | datetime | 更新时间 |
| remark | varchar(500) | 备注 |

#### sys_dept (部门表)

| 字段 | 类型 | 说明 |
|------|------|------|
| dept_id | bigint PK | 部门ID |
| parent_id | bigint | 父部门ID |
| ancestors | varchar(255) | 祖级列表 |
| dept_name | varchar(30) | 部门名称 |
| order_num | int | 显示顺序 |
| leader | varchar(20) | 负责人 |
| status | char(1) | 状态 |
| create_by | bigint | 创建者 |
| create_time | datetime | 创建时间 |
| update_by | bigint | 更新者 |
| update_time | datetime | 更新时间 |

#### sys_user_role (用户角色关联表)

| 字段 | 类型 | 说明 |
|------|------|------|
| user_id | bigint FK | 用户ID |
| role_id | bigint FK | 角色ID |

#### sys_role_menu (角色菜单关联表)

| 字段 | 类型 | 说明 |
|------|------|------|
| role_id | bigint FK | 角色ID |
| menu_id | bigint FK | 菜单ID |

#### sys_role_dept (角色部门关联表)

| 字段 | 类型 | 说明 |
|------|------|------|
| role_id | bigint FK | 角色ID |
| dept_id | bigint FK | 部门ID |

#### sys_dict_type / sys_dict_data (字典表)

标准字典类型 + 字典数据键值对设计，参照 RuoYi 原始结构。

#### sys_config (参数配置表)

| 字段 | 类型 | 说明 |
|------|------|------|
| config_id | bigint PK | 参数ID |
| config_name | varchar(100) | 参数名称 |
| config_key | varchar(100) UNIQUE | 参数键名 |
| config_value | varchar(500) | 参数键值 |
| config_type | char(1) | 系统/内置 |
| create_by | bigint | 创建者 |
| create_time | datetime | 创建时间 |
| update_by | bigint | 更新者 |
| update_time | datetime | 更新时间 |
| remark | varchar(500) | 备注 |

#### sys_oper_log (操作日志表)

| 字段 | 类型 | 说明 |
|------|------|------|
| oper_id | bigint PK | 日志ID |
| title | varchar(50) | 模块标题 |
| business_type | int | 业务类型 |
| method | varchar(200) | 方法名 |
| request_method | varchar(10) | 请求方式 |
| oper_user_id | bigint | 操作者ID |
| oper_user_name | varchar(50) | 操作者名称 |
| oper_url | varchar(255) | 请求URL |
| oper_ip | varchar(128) | 操作IP |
| oper_param | text | 请求参数 |
| json_result | text | 返回结果 |
| status | int | 操作状态 |
| error_msg | text | 错误消息 |
| oper_time | datetime | 操作时间 |

#### sys_login_log (登录日志表)

| 字段 | 类型 | 说明 |
|------|------|------|
| info_id | bigint PK | 日志ID |
| user_name | varchar(50) | 用户账号 |
| ipaddr | varchar(128) | 登录IP |
| login_location | varchar(255) | 登录地点 |
| browser | varchar(50) | 浏览器 |
| os | varchar(50) | 操作系统 |
| status | int | 登录状态 |
| msg | varchar(255) | 提示消息 |
| login_time | datetime | 登录时间 |

### 6.2 作业管理表

#### job_script (脚本表)

| 字段 | 类型 | 说明 |
|------|------|------|
| script_id | bigint PK | 脚本ID |
| script_name | varchar(100) | 脚本名称 |
| script_type | varchar(20) | 脚本类型 |
| content | longtext | 脚本内容 |
| description | varchar(500) | 描述 |
| tags | varchar(255) | 标签 |
| version | int | 版本号 |
| status | char(1) | 状态 |
| create_by | bigint | 创建者 |
| create_time | datetime | 创建时间 |
| update_by | bigint | 更新者 |
| update_time | datetime | 更新时间 |

#### job_template (作业模板表)

| 字段 | 类型 | 说明 |
|------|------|------|
| job_id | bigint PK | 作业ID |
| job_name | varchar(100) | 作业名称 |
| description | varchar(500) | 描述 |
| steps | json | 步骤定义 |
| global_vars | json | 全局变量 |
| status | char(1) | 状态 |
| create_by | bigint | 创建者 |
| create_time | datetime | 创建时间 |
| update_by | bigint | 更新者 |
| update_time | datetime | 更新时间 |

#### job_execution (执行记录表)

| 字段 | 类型 | 说明 |
|------|------|------|
| exec_id | bigint PK | 执行ID |
| job_id | bigint FK | 作业ID |
| trigger_type | varchar(20) | 触发类型 |
| status | varchar(20) | 执行状态 |
| result | json | 执行结果 |
| start_time | datetime | 开始时间 |
| end_time | datetime | 结束时间 |
| operator | bigint | 操作者 |

#### sys_job (定时任务表)

| 字段 | 类型 | 说明 |
|------|------|------|
| job_id | bigint PK | 任务ID |
| job_name | varchar(64) | 任务名称 |
| job_group | varchar(64) | 任务组名 |
| invoke_target | varchar(500) | 调用目标 |
| cron_expression | varchar(255) | Cron 表达式 |
| misfire_policy | varchar(20) | 执行策略 |
| concurrent | char(1) | 是否并发 |
| status | char(1) | 状态 |

### 6.3 流程编排表

#### sops_template (流程模板表)

| 字段 | 类型 | 说明 |
|------|------|------|
| template_id | bigint PK | 模板ID |
| template_name | varchar(100) | 模板名称 |
| category | varchar(50) | 分类 |
| description | varchar(500) | 描述 |
| definition | json | 流程定义 |
| variables | json | 流程变量 |
| status | char(1) | 状态 |
| create_by | bigint | 创建者 |
| create_time | datetime | 创建时间 |
| update_by | bigint | 更新者 |
| update_time | datetime | 更新时间 |

#### sops_execution (流程执行表)

| 字段 | 类型 | 说明 |
|------|------|------|
| exec_id | bigint PK | 执行ID |
| template_id | bigint FK | 模板ID |
| exec_name | varchar(100) | 执行名称 |
| status | varchar(20) | 执行状态 |
| inputs | json | 输入变量 |
| current_node | varchar(50) | 当前节点 |
| start_time | datetime | 开始时间 |
| end_time | datetime | 结束时间 |
| operator | bigint | 操作者 |

#### sops_approval (审批记录表)

| 字段 | 类型 | 说明 |
|------|------|------|
| approval_id | bigint PK | 审批ID |
| exec_id | bigint FK | 执行ID |
| node_id | varchar(50) | 节点ID |
| approver_id | bigint | 审批人ID |
| status | varchar(20) | 审批状态 |
| comment | varchar(500) | 审批意见 |
| approve_time | datetime | 审批时间 |

---

## 7. 项目结构

### 7.1 后端 Go 项目结构

```
zvops/
├── cmd/
│   ├── gateway/
│   │   └── main.go
│   ├── auth/
│   │   └── main.go
│   ├── system/
│   │   └── main.go
│   ├── cmdb/
│   │   └── main.go
│   ├── job/
│   │   └── main.go
│   ├── sops/
│   │   └── main.go
│   └── file/
│       └── main.go
├── configs/
│   ├── gateway.yaml
│   ├── auth.yaml
│   ├── system.yaml
│   ├── cmdb.yaml
│   ├── job.yaml
│   ├── sops.yaml
│   └── file.yaml
├── api/                          # Proto 定义
│   ├── auth/v1/
│   ├── system/v1/
│   ├── cmdb/v1/
│   ├── job/v1/
│   ├── sops/v1/
│   └── file/v1/
├── internal/                     # 各服务内部实现
│   ├── gateway/
│   │   ├── server/
│   │   ├── service/
│   │   └── conf/
│   ├── auth/
│   │   ├── server/
│   │   ├── service/
│   │   ├── repo/
│   │   └── conf/
│   ├── system/
│   │   ├── server/
│   │   ├── service/
│   │   ├── repo/
│   │   ├── model/
│   │   └── conf/
│   ├── cmdb/
│   ├── job/
│   ├── sops/
│   └── file/
├── pkg/                          # 共享包
│   ├── middleware/               # 中间件 (认证/日志/限流)
│   ├── errors/                   # 统一错误码
│   ├── response/                 # 统一响应格式
│   ├── jwt/                      # JWT 工具
│   ├── tiKV/                     # TiKV 客户端封装
│   ├── consul/                   # Consul 客户端封装
│   ├── log/                      # 日志封装
│   └── utils/                    # 通用工具
├── migrations/                   # 数据库迁移脚本
├── deployments/
│   ├── docker-compose.yaml
│   ├── Dockerfile
│   └── k8s/
├── docs/
├── scripts/
├── go.mod
├── go.sum
├── Makefile
└── README.md
```

### 7.2 前端项目结构

```
zvops-ui/
├── public/
├── src/
│   ├── api/
│   ├── assets/
│   ├── components/
│   ├── layout/
│   ├── router/
│   ├── store/
│   ├── types/
│   ├── utils/
│   ├── views/
│   ├── App.vue
│   └── main.ts
├── vite/
│   ├── plugins/
│   │   ├── index.ts
│   │   ├── auto-import.ts
│   │   ├── svg-icon.ts
│   │   ├── compression.ts
│   │   └── setup-extend.ts
│   └── env.d.ts
├── .env.development
├── .env.production
├── .env.staging
├── tsconfig.json
├── vite.config.ts
├── package.json
└── pnpm-lock.yaml
```

---

## 8. 开发计划

### 8.1 阶段划分

| 阶段 | 内容 | 工期 | 优先级 |
|------|------|------|--------|
| P0 - 基础框架 | 项目脚手架 + Kratos 脚手架 + Consul 集成 + 数据库初始化 | 2 周 | 必须 |
| P1 - 核心功能 | 认证中心 + 用户管理 + 权限管理 + 字典/参数 | 4 周 | 必须 |
| P2 - 运维能力 | 作业管理 + 定时任务 + 文件服务 | 3 周 | 必须 |
| P3 - 流程能力 | 流程编排 + 审批集成 + 通知服务 | 3 周 | 高 |
| P4 - 增强功能 | CMDB 自定义模型 + 代码生成器 + 监控服务 | 3 周 | 中 |
| P5 - 企业特性 | LDAP/AD 集成 + OAuth2 第三方登录 + 审批流 | 2 周 | 中 |

### 8.2 里程碑

| 里程碑 | 阶段 | 交付物 |
|--------|------|--------|
| M1: Alpha | P0 + P1 | 可登录、用户管理、权限控制 |
| M2: Beta | P2 | 作业执行、定时任务、文件管理 |
| M3: RC1 | P3 | 流程编排、审批流程 |
| M4: RC2 | P4 | CMDB、代码生成、监控 |
| M5: Release | P5 | 全功能发布版 |

---

## 9. 开发规范

### 9.1 Go 后端规范

- 使用 Go-Kratos 官方项目布局
- Proto 文件统一管理在 `api/` 目录
- 每个 service 独立部署，拥有独立的 `cmd/` 入口
- 使用 Wire 依赖注入
- 统一错误码体系 (pkg/errors/)
- 数据库操作通过 GORM Repository 模式
- 日志使用 Kratos 内置 log + OpenTelemetry
- 配置使用 Consul KV + 本地 YAML
- 单元测试覆盖率 >= 80%

### 9.2 前端规范

- 遵循 `rules/zvops/typescript.md` TypeScript 编码规范
- 遵循 `rules/zvops/vite.md` Vite 构建配置规范
- 遵循 `rules/zvops/element.md` Element Plus 使用规范
- 遵循 `rules/zvops/vue.md` Vue 组件编码规范

---

## 10. 部署架构

### 10.1 开发环境

```yaml
# docker-compose.yaml (开发环境)
services:
  mysql:
    image: mysql:8.0
    ports: ["3306:3306"]
  tikv:
    image: pingcap/tikv:latest
    ports: ["2379:2379"]
  consul:
    image: hashicorp/consul:latest
    ports: ["8500:8500"]
  juicefs:
    image: juicedata/juicefs:latest
  minio:
    image: minio/minio:latest
    ports: ["9000:9000"]
```

### 10.2 生产环境

- Kubernetes 编排，每个服务独立 Deployment + Service
- Consul 集群 3 节点
- MySQL 主从复制
- TiKV 集群 3 节点
- JuiceFS + S3/对象存储后端
- Nginx Ingress Controller 网关层
- Prometheus + Grafana 监控
- OpenTelemetry + Jaeger 链路追踪

---

## 附录 A: RuoYi-Cloud 模块对照

| RuoYi 模块 | ZVOPS 服务 | 技术变更 |
|-------------|-----------|----------|
| ruoyi-gateway | zvops-gateway | Spring Cloud Gateway → Kratos HTTP |
| ruoyi-auth | zvops-auth | Spring Security → Gin JWT Middleware |
| ruoyi-system | zvops-system | MyBatis Plus → GORM |
| ruoyi-gen | zvops-system (代码生成) | Velocity → Go Template |
| ruoyi-job | zvops-job | Quartz → Go Cron + 自研调度 |
| ruoyi-file | zvops-file | MinIO → JuiceFS |
| ruoyi-common | zvops-common + pkg/ | Java Utils → Go Utils |
| ruoyi-api | zvops-api + api/ | Feign → gRPC Client |
| Nacos | Consul | 注册/配置中心替换 |
| Redis | TiKV | 缓存/KV 存储替换 |
| Spring Cloud | Go-Kratos | 微服务框架替换 |

## 附录 B: 蓝鲸智云产品功能映射

| 蓝鲸产品 | ZVOPS 模块 | 借鉴内容 |
|----------|-----------|----------|
| BK-User | 用户管理子系统 | 多级组织架构、LDAP/AD 同步、密码策略 |
| BK-IAM | 权限中心子系统 | 三级管理员体系、RBAC+组织混合模型 |
| BK-CMDB | 配置管理子系统 | 自定义模型、业务拓扑、数据审计 |
| BK-JOB | 作业管理子系统 | 脚本管理、作业编排、文件分发 |
| BK-SOPS | 流程编排子系统 | 可视化流程设计、审批集成 |
