# Gin 后端编码规则

> 基于 gin-vue-admin 项目架构提炼的 Gin 框架编码规范，适用于 ZVOPS 后端开发。

## 架构分层

```
server/
├── api/v1/{module}/       # API 层：请求处理，参数校验，调用 Service
├── service/{module}/      # Service 层：业务逻辑，数据库操作
├── model/{module}/        # Model 层：数据模型定义
│   ├── request/           #   请求 DTO（入参结构体）
│   └── response/          # 响应 DTO（出参结构体）
├── router/{module}/       # Router 层：路由注册与中间件绑定
├── middleware/             # 中间件：JWT、Casbin、CORS、限流等
├── config/                # 配置结构体定义
├── global/                # 全局变量（DB、Redis、Logger 等）
├── initialize/            # 系统初始化流程
├── utils/                 # 工具函数
├── plugin/                # 插件模块
└── source/                # 初始化数据源
```

**请求流转路径：** Router → Middleware → API → Service → Model(GORM)

## 模块组织规范

### enter.go 模式

每个模块层级使用 `enter.go` 声明 Group 结构体，通过结构体嵌入聚合子模块：

```go
// api/v1/enter.go
type ApiGroup struct {
    SystemApiGroup  system.ApiGroup
    ExampleApiGroup example.ApiGroup
}

var ApiGroupApp = new(ApiGroup)
```

**规则：**
- 每个包目录必须有 `enter.go` 作为模块入口
- Group 结构体以 `{Module}Group` 命名（如 `ApiGroup`、`ServiceGroup`、`RouterGroup`）
- 顶层暴露一个 `XxxApp` 单例变量
- 子模块通过嵌入父 Group 访问（如 `service.ServiceGroupApp.SystemServiceGroup.UserService`）

### 模块内 enter.go

```go
// api/v1/system/enter.go
type ApiGroup struct {
    UserApi
    AuthorityApi
    MenuApi
    // ...其他 API 结构体
}
```

**规则：**
- 子模块 `enter.go` 将所有同层结构体聚合为一个 Group
- API 层通过包级变量注入 Service 依赖，而非构造函数注入

```go
// api/v1/system/enter.go
var (
    userService      = service.ServiceGroupApp.SystemServiceGroup.UserService
    authorityService = service.ServiceGroupApp.SystemServiceGroup.AuthorityService
)
```

## API 层规范

### API 结构体定义

```go
type UserApi struct{}  // 空结构体，方法接收者
```

**规则：**
- API 结构体以 `{Entity}Api` 命名
- 不持有状态，所有依赖通过 enter.go 包级变量获取
- 方法签名必须是 `func (api *XxxApi) MethodName(c *gin.Context)`

### Handler 方法模板

```go
// @Tags      SysUser
// @Summary   分页获取用户列表
// @Security  ApiKeyAuth
// @accept    application/json
// @Produce   application/json
// @Param     data  body  systemReq.GetUserList  true  "页码, 每页大小"
// @Success   200  {object}  response.Response{data=response.PageResult,msg=string}
// @Router    /user/getUserList [post]
func (u *UserApi) GetUserList(c *gin.Context) {
    var pageInfo systemReq.GetUserList
    err := c.ShouldBindJSON(&pageInfo)
    if err != nil {
        response.FailWithMessage(err.Error(), c)
        return
    }
    err = utils.Verify(pageInfo, utils.PageInfoVerify)
    if err != nil {
        response.FailWithMessage(err.Error(), c)
        return
    }
    list, total, err := userService.GetUserInfoList(pageInfo)
    if err != nil {
        global.GVA_LOG.Error("获取失败!", zap.Error(err))
        response.FailWithMessage("获取失败", c)
        return
    }
    response.OkWithDetailed(response.PageResult{
        List:     list,
        Total:    total,
        Page:     pageInfo.Page,
        PageSize: pageInfo.PageSize,
    }, "获取成功", c)
}
```

**Handler 编写规则：**
1. 必须包含 Swagger 注释（`@Tags`、`@Summary`、`@Router` 等）
2. 三步模式：绑定参数 → 校验参数 → 调用 Service
3. 每个错误分支必须 `return`，不得 fall-through
4. 错误日志使用 `global.GVA_LOG.Error(msg, zap.Error(err))`
5. 不在 API 层写业务逻辑，仅做参数绑定和校验

### 参数绑定

```go
// JSON body
err := c.ShouldBindJSON(&req)

// Query 参数
// 使用 c.ShouldBindQuery(&req)
```

### 参数校验

```go
// 使用 utils.Verify + 预定义校验规则
err := utils.Verify(req, utils.PageInfoVerify)
```

## Service 层规范

### Service 结构体定义

```go
type UserService struct{}
var UserServiceApp = new(UserService)
```

**规则：**
- Service 结构体以 `{Entity}Service` 命名
- 包级单例变量以 `{Entity}ServiceApp` 命名
- 方法为值接收者或指针接收者均可，保持同模块一致

### Service 方法模板

```go
func (s *UserService) GetUserInfoList(info systemReq.GetUserList) (list interface{}, total int64, err error) {
    limit := info.PageSize
    offset := info.PageSize * (info.Page - 1)
    db := global.GVA_DB.Model(&system.SysUser{})

    // 条件过滤
    if info.NickName != "" {
        db = db.Where("nick_name LIKE ?", "%"+info.NickName+"%")
    }

    err = db.Count(&total).Error
    if err != nil {
        return
    }

    err = db.Limit(limit).Offset(offset).Order("id desc").Find(&userList).Error
    return userList, total, err
}
```

**Service 编写规则：**
1. 直接使用 `global.GVA_DB` 操作数据库，不通过 Repository 抽象
2. 分页查询：计算 offset/limit，先 Count 再 Find
3. 条件过滤使用链式 `db = db.Where(...)` 模式
4. 写操作使用事务 `global.GVA_DB.Transaction(func(tx *gorm.DB) error { ... })`
5. 密码处理使用 `utils.BcryptHash()` 和 `utils.BcryptCheck()`
6. 错误返回使用 `errors.New()` 或 `fmt.Errorf()`

### 事务使用

```go
func (s *UserService) DeleteUser(id int) (err error) {
    return global.GVA_DB.Transaction(func(tx *gorm.DB) error {
        if err := tx.Where("id = ?", id).Delete(&system.SysUser{}).Error; err != nil {
            return err
        }
        if err := tx.Delete(&[]system.SysUserAuthority{}, "sys_user_id = ?", id).Error; err != nil {
            return err
        }
        return nil
    })
}
```

**规则：**
- 涉及多表写入必须使用事务
- 事务内使用 `tx` 而非 `global.GVA_DB`
- 返回 `nil` 提交事务，返回 `error` 回滚

## Model 层规范

### 数据模型

```go
type SysUser struct {
    global.GVA_MODEL                                                           // 内嵌基础模型
    UUID        uuid.UUID      `json:"uuid" gorm:"index;comment:用户UUID"`
    Username    string         `json:"userName" gorm:"index;comment:用户登录名"`
    Password    string         `json:"-"  gorm:"comment:用户登录密码"`               // json:"-" 隐藏敏感字段
    NickName    string         `json:"nickName" gorm:"default:系统用户;comment:用户昵称"`
    AuthorityId uint           `json:"authorityId" gorm:"default:888;comment:用户角色ID"`
    Authority   SysAuthority   `json:"authority" gorm:"foreignKey:AuthorityId;references:AuthorityId"`
    Authorities []SysAuthority `json:"authorities" gorm:"many2many:sys_user_authority;"`
}

func (SysUser) TableName() string {
    return "sys_users"
}
```

**Model 编写规则：**
1. 所有模型内嵌 `global.GVA_MODEL`（提供 ID、CreatedAt、UpdatedAt、DeletedAt）
2. 必须实现 `TableName()` 方法，返回蛇形复数表名
3. struct tag 顺序：`json` → `form` → `gorm`
4. 敏感字段使用 `json:"-"` 隐藏
5. GORM tag 使用分号分隔多个选项，必须包含 `comment`
6. 系统模型以 `Sys` 前缀命名（如 `SysUser`、`SysAuthority`）
7. 业务模型不加前缀，直接以实体名命名
8. 关联关系通过 GORM tag 声明：`foreignKey`、`many2many`

### 基础模型

```go
type GVA_MODEL struct {
    ID        uint           `gorm:"primarykey" json:"ID"`
    CreatedAt time.Time
    UpdatedAt time.Time
    DeletedAt gorm.DeletedAt `gorm:"index" json:"-"`
}
```

### Request DTO

```go
// model/system/request/sys_user.go
type GetUserList struct {
    PageInfo   // 内嵌分页基础结构
    Username string `json:"username" form:"username"`
    NickName string `json:"nickName" form:"nickName"`
    OrderKey string `json:"orderKey" form:"orderKey"`
    Desc     bool   `json:"desc" form:"desc"`
}
```

**规则：**
- 请求 DTO 放在 `model/{module}/request/` 目录
- 分页请求内嵌 `request.PageInfo`
- 字段同时标注 `json` 和 `form` tag
- 以操作命名（如 `GetUserList`、`ChangePasswordReq`）

### Response DTO

```go
// model/system/response/sys_user.go
type LoginResponse struct {
    User      system.SysUser `json:"user"`
    Token     string         `json:"token"`
    ExpiresAt int64          `json:"expiresAt"`
}
```

**规则：**
- 响应 DTO 放在 `model/{module}/response/` 目录
- 仅包含 `json` tag
- 以操作 + Response 命名

### 通用请求/响应

```go
// model/common/request/common.go
type PageInfo struct {
    Page     int    `json:"page" form:"page"`
    PageSize int    `json:"pageSize" form:"pageSize"`
    Keyword  string `json:"keyword" form:"keyword"`
}

type GetById struct {
    ID int `json:"id" form:"id"`
}

// model/common/response/response.go
type Response struct {
    Code int         `json:"code"`
    Data interface{} `json:"data"`
    Msg  string      `json:"msg"`
}
```

## Router 层规范

### 路由注册

```go
type UserRouter struct{}

func (s *UserRouter) InitUserRouter(Router *gin.RouterGroup) {
    userRouter := Router.Group("user").Use(middleware.OperationRecord())
    userRouterWithoutRecord := Router.Group("user")
    {
        userRouter.POST("admin_register", baseApi.Register)
        userRouter.DELETE("deleteUser", baseApi.DeleteUser)
        userRouter.PUT("setUserInfo", baseApi.SetUserInfo)
    }
    {
        userRouterWithoutRecord.POST("getUserList", baseApi.GetUserList)
        userRouterWithoutRecord.GET("getUserInfo", baseApi.GetUserInfo)
    }
}
```

**Router 编写规则：**
1. 路由结构体以 `{Entity}Router` 命名
2. 初始化方法签名为 `func (r *XxxRouter) InitXxxRouter(Router *gin.RouterGroup)`
3. 需要操作记录的路由使用 `middleware.OperationRecord()` 中间件
4. 只读操作使用独立的无记录路由组
5. 路由路径使用 camelCase
6. 通过 enter.go 包级变量引用 API 实例

### 路由分组

```go
// initialize/router.go
PublicGroup := Router.Group(global.GVA_CONFIG.System.RouterPrefix)
PrivateGroup := Router.Group(global.GVA_CONFIG.System.RouterPrefix)
PrivateGroup.Use(middleware.JWTAuth()).Use(middleware.CasbinHandler())
```

**规则：**
- 公开路由（登录、验证码、初始化）放入 `PublicGroup`
- 需鉴权的路由放入 `PrivateGroup`
- PrivateGroup 自动应用 JWT + Casbin 中间件

## Middleware 规范

```go
func JWTAuth() gin.HandlerFunc {
    return func(c *gin.Context) {
        token := utils.GetToken(c)
        if token == "" {
            response.NoAuth("未登录或非法访问", c)
            c.Abort()
            return
        }
        // ... 业务逻辑
        c.Next()
    }
}
```

**规则：**
- 中间件函数返回 `gin.HandlerFunc`
- 鉴权失败调用 `c.Abort()` 终止请求链
- 使用 `c.Set(key, value)` 向下游传递数据
- 使用 `c.Get(key)` 获取上游数据

## Response 响应规范

```go
// 成功响应
response.OkWithMessage("操作成功", c)
response.OkWithDetailed(data, "获取成功", c)

// 失败响应
response.FailWithMessage("操作失败", c)
response.NoAuth("未登录", c)  // 401

// 分页响应
response.OkWithDetailed(response.PageResult{
    List:     list,
    Total:    total,
    Page:     pageInfo.Page,
    PageSize: pageInfo.PageSize,
}, "获取成功", c)
```

**规则：**
- 所有 API 必须使用统一的 `response` 包返回，禁止直接 `c.JSON()`
- 成功 code = 0，失败 code = 7
- 中文消息，面向用户友好

## 全局变量规范

```go
// global/global.go
var (
    GVA_DB     *gorm.DB              // 数据库
    GVA_REDIS  redis.UniversalClient // Redis
    GVA_CONFIG config.Server         // 配置
    GVA_VP     *viper.Viper          // Viper
    GVA_LOG    *zap.Logger           // 日志
    BlackCache local_cache.Cache     // 缓存
)
```

**规则：**
- 全局变量以 `GVA_` 前缀命名（项目约定）
- 在 `global/global.go` 中集中声明
- 通过 `global.GVA_Xxx` 访问，不使用依赖注入框架

## 初始化流程

```go
// main.go
func main() {
    initializeSystem()
    core.RunServer()
}

func initializeSystem() {
    global.GVA_VP = core.Viper()       // 1. 配置
    initialize.OtherInit()               // 2. 其他初始化
    global.GVA_LOG = core.Zap()         // 3. 日志
    global.GVA_DB = initialize.Gorm()   // 4. 数据库
    initialize.Timer()                   // 5. 定时器
    initialize.DBList()                  // 6. 多数据库
    initialize.RegisterTables()          // 7. 数据表
}
```

## 命名约定总结

| 类别 | 命名规则 | 示例 |
|------|---------|------|
| API 结构体 | PascalCase + Api 后缀 | `UserApi` |
| Service 结构体 | PascalCase + Service 后缀 | `UserService` |
| Service 单例 | PascalCase + ServiceApp | `UserServiceApp` |
| Router 结构体 | PascalCase + Router 后缀 | `UserRouter` |
| 系统模型 | Sys 前缀 + PascalCase | `SysUser` |
| 表名 | 蛇形复数 | `sys_users` |
| Request DTO | 操作名 + Req | `ChangePasswordReq` |
| Response DTO | 操作名 + Response | `LoginResponse` |
| 全局变量 | GVA_ 前缀 + 大写 | `GVA_DB` |
| 路由路径 | camelCase | `getUserList` |
| 配置结构体 | PascalCase | `Captcha`、`Redis` |
| 中间件函数 | PascalCase | `JWTAuth`、`CasbinHandler` |
| 工具函数 | PascalCase | `BcryptHash` |
