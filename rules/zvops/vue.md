# Vue 前端编码规则

> 基于 gin-vue-admin 前端架构提炼的 Vue 3 编码规范，适用于 ZVOPS 前端开发。

## 技术栈

| 依赖 | 版本/说明 |
|------|----------|
| Vue 3 | Composition API (`<script setup>`) |
| Vite | 构建工具 |
| Element Plus | UI 组件库 |
| Pinia | 状态管理 |
| Vue Router | 路由（Hash 模式） |
| UnoCSS | 原子化 CSS |
| Axios | HTTP 客户端 |

## 目录结构

```
web/src/
├── api/              # API 请求封装（按模块拆分文件）
├── assets/           # 静态资源（图片、图标、字体）
├── components/       # 全局共享组件
├── core/             # 核心初始化逻辑
├── directive/        # 自定义指令（权限、点击外部等）
├── hooks/            # 组合式函数（Composables）
├── pinia/            # Pinia Store
│   └── modules/      #   按模块拆分
├── plugin/           # 前端插件模块
├── router/           # 静态路由定义
├── style/            # 全局样式
├── utils/            # 工具函数
├── view/             # 页面视图（按业务模块组织）
├── permission.js     # 路由守卫与权限控制
└── main.js           # 入口文件
```

## API 层规范

### 文件命名

每个后端模块对应一个 API 文件：`api/{module}.js`

```
api/
├── user.js           # 用户模块
├── authority.js      # 权限模块
├── menu.js           # 菜单模块
├── api.js            # API 管理模块
└── plugin/
    └── api.js        # 插件 API
```

### API 函数模板

```javascript
import service from '@/utils/request'

// @Summary 用户登录
// @Router /base/login [post]
export const login = (data) => {
  return service({
    url: '/base/login',
    method: 'post',
    data
  })
}

// @Summary 分页获取用户列表
// @Router /user/getUserList [post]
export const getUserList = (data) => {
  return service({
    url: '/user/getUserList',
    method: 'post',
    data
  })
}

// @Summary 删除用户
// @Router /user/deleteUser [delete]
export const deleteUser = (data) => {
  return service({
    url: '/user/deleteUser',
    method: 'delete',
    data
  })
}
```

**API 编写规则：**
1. 所有 API 函数统一使用 `export const` 导出
2. 函数名使用 camelCase，语义清晰：`getXxx`、`setXxx`、`deleteXxx`
3. 统一使用 `service`（来自 `@/utils/request`）发送请求
4. 注释需包含 `@Summary` 和 `@Router` 说明
5. 参数统一命名为 `data`（请求体）或无参数（GET 请求）
6. URL 路径与后端 Router 完全一致
7. HTTP 方法与后端保持一致：GET 查询、POST 创建/操作、PUT 更新、DELETE 删除

## HTTP 请求规范

### 请求配置

```javascript
// 统一封装在 utils/request.js
const service = axios.create()

// 默认超时 10 分钟
const DEFAULT_REQUEST_TIMEOUT = 1000 * 60 * 10

// 自动注入 token
config.headers = {
  'Content-Type': 'application/json',
  'x-token': userStore.token,
  'x-user-id': userStore.userInfo.ID,
  ...config.headers
}
```

**规则：**
- 请求拦截器自动注入 `x-token` 和 `x-user-id`
- 响应拦截器自动处理 `code !== 0` 的错误消息
- 401 自动跳转登录页
- 支持通过 `response.headers['new-token']` 无感刷新 token
- 禁止绕过 `request.js` 直接使用 `axios`

### 响应处理

```javascript
// 成功响应格式
{ code: 0, data: { ... }, msg: "操作成功" }

// 失败响应格式
{ code: 7, data: null, msg: "操作失败" }
```

**规则：**
- 在页面中使用 `res.code === 0` 判断成功
- 不要直接判断 `res.data`，必须检查 `code`

```javascript
const res = await getUserList({ page: 1, pageSize: 10 })
if (res.code === 0) {
  tableData.value = res.data.list
  total.value = res.data.total
}
```

## View 层规范

### 页面组织

```
view/
├── login/                    # 登录页
│   └── index.vue
├── dashboard/                # 仪表盘
│   ├── index.vue
│   └── components/           # 页面级私有组件
├── superAdmin/               # 超级管理
│   ├── user/
│   │   └── user.vue
│   ├── authority/
│   ├── menu/
│   └── index.vue
└── layout/                   # 布局组件
    ├── index.vue
    ├── aside/
    ├── header/
    └── tabs/
```

**规则：**
- 每个业务模块一个目录
- 页面入口文件为 `index.vue`
- 页面级私有组件放在 `components/` 子目录
- 布局组件独立在 `layout/` 目录

### 组件编写模板（`<script setup>`）

```vue
<template>
  <div>
    <!-- 搜索区域 -->
    <div class="gva-search-box">
      <el-form ref="searchForm" :inline="true" :model="searchInfo">
        <el-form-item label="用户名">
          <el-input v-model="searchInfo.username" placeholder="用户名" />
        </el-form-item>
        <el-form-item>
          <el-button type="primary" icon="search" @click="onSubmit">查询</el-button>
          <el-button icon="refresh" @click="onReset">重置</el-button>
        </el-form-item>
      </el-form>
    </div>

    <!-- 表格区域 -->
    <div class="gva-table-box">
      <div class="gva-btn-list">
        <el-button type="primary" icon="plus" @click="addUser">新增用户</el-button>
      </div>
      <el-table :data="tableData" row-key="ID">
        <el-table-column align="left" label="ID" min-width="50" prop="ID" />
        <el-table-column align="left" label="用户名" min-width="150" prop="userName" />
        <el-table-column label="操作" min-width="200" fixed="right">
          <template #default="scope">
            <el-button type="primary" link icon="edit" @click="openEdit(scope.row)">编辑</el-button>
            <el-button type="primary" link icon="delete" @click="deleteUserFunc(scope.row)">删除</el-button>
          </template>
        </el-table-column>
      </el-table>
      <div class="gva-pagination">
        <el-pagination
          :current-page="page"
          :page-size="pageSize"
          :page-sizes="[10, 30, 50, 100]"
          :total="total"
          layout="total, sizes, prev, pager, next, jumper"
          @current-change="handleCurrentChange"
          @size-change="handleSizeChange"
        />
      </div>
    </div>
  </div>
</template>

<script setup>
  import { getUserList, deleteUser } from '@/api/user'
  import { ref } from 'vue'
  import { ElMessage, ElMessageBox } from 'element-plus'

  defineOptions({
    name: 'User'
  })

  // 搜索
  const searchInfo = ref({ username: '' })
  const onSubmit = () => {
    page.value = 1
    getTableData()
  }
  const onReset = () => {
    searchInfo.value = { username: '' }
    getTableData()
  }

  // 分页
  const page = ref(1)
  const total = ref(0)
  const pageSize = ref(10)
  const tableData = ref([])

  const handleSizeChange = (val) => {
    pageSize.value = val
    getTableData()
  }
  const handleCurrentChange = (val) => {
    page.value = val
    getTableData()
  }

  // 获取表格数据
  const getTableData = async () => {
    const table = await getUserList({
      page: page.value,
      pageSize: pageSize.value,
      ...searchInfo.value
    })
    if (table.code === 0) {
      tableData.value = table.data.list
      total.value = table.data.total
      page.value = table.data.page
      pageSize.value = table.data.pageSize
    }
  }

  // 删除
  const deleteUserFunc = async (row) => {
    ElMessageBox.confirm('确定要删除吗?', '提示', {
      confirmButtonText: '确定',
      cancelButtonText: '取消',
      type: 'warning'
    }).then(async () => {
      const res = await deleteUser({ id: row.ID })
      if (res.code === 0) {
        ElMessage.success('删除成功')
        await getTableData()
      }
    })
  }

  // 初始化
  getTableData()
</script>
```

### 组件编写规则

1. **必须使用 `<script setup>`** 语法，禁止 Options API
2. **必须声明 `defineOptions({ name: 'XxxName' })`** 用于调试标识
3. **CRUD 页面固定结构：**
   - 搜索区域（`gva-search-box`）
   - 操作按钮 + 表格（`gva-table-box`）
   - 分页（`gva-pagination`）
   - 弹窗/抽屉（`el-dialog` / `el-drawer`）
4. **表单验证** 使用 Element Plus 的 `rules` + `ref` 模式：
   ```javascript
   const rules = ref({
     userName: [
       { required: true, message: '请输入用户名', trigger: 'blur' },
       { min: 5, message: '最低5位字符', trigger: 'blur' }
     ]
   })
   ```
5. **删除操作** 必须二次确认（`ElMessageBox.confirm`）
6. **成功/失败提示** 使用 `ElMessage`
7. **数据加载** 使用 `async/await` + `res.code === 0` 判断
8. **深拷贝编辑对象**：`JSON.parse(JSON.stringify(row))` 避免响应式污染

### 样式约定

- 搜索区域：`gva-search-box`
- 表格区域：`gva-table-box`
- 按钮列表：`gva-btn-list`
- 分页区域：`gva-pagination`
- 弹窗页脚：`dialog-footer`

## 状态管理规范

### Pinia Store 模板

```javascript
// pinia/modules/user.js
import { defineStore } from 'pinia'
import { ref, computed } from 'vue'

export const useUserStore = defineStore('user', () => {
  // 状态
  const userInfo = ref({ uuid: '', nickName: '', headerImg: '' })
  const token = ref('')

  // 计算属性
  const currentToken = computed(() => token.value)

  // 方法
  const setUserInfo = (val) => {
    userInfo.value = val
  }

  const setToken = (val) => {
    token.value = val
  }

  // 异步方法
  const LoginIn = async (loginInfo) => {
    try {
      const res = await login(loginInfo)
      if (res.code !== 0) return false
      setUserInfo(res.data.user)
      setToken(res.data.token)
      return true
    } catch (error) {
      console.error('LoginIn error:', error)
      return false
    }
  }

  // 暴露
  return {
    userInfo,
    token: currentToken,
    setUserInfo,
    setToken,
    LoginIn
  }
})
```

**Store 编写规则：**
1. 使用 Composition API 风格（`defineStore` + setup 函数）
2. 文件放在 `pinia/modules/` 目录
3. 导出名为 `use{Module}Store`（如 `useUserStore`、`useRouterStore`）
4. 状态使用 `ref()`，计算属性使用 `computed()`
5. 异步操作使用 `async/await` + `try/catch`
6. 持久化状态使用 `@vueuse/core` 的 `useStorage`

### Store 使用

```javascript
import { useUserStore } from '@/pinia/modules/user'

const userStore = useUserStore()
userStore.token          // 访问状态
await userStore.LoginIn(info)  // 调用方法
```

## 路由规范

### 静态路由

```javascript
// router/index.js
const routes = [
  { path: '/', redirect: '/login' },
  { path: '/init', name: 'Init', component: () => import('@/view/init/index.vue') },
  { path: '/login', name: 'Login', component: () => import('@/view/login/index.vue') },
  { path: '/:catchAll(.*)', component: () => import('@/view/error/index.vue') }
]

const router = createRouter({
  history: createWebHashHistory(),
  routes
})
```

**规则：**
- 使用 Hash 模式（`createWebHashHistory`）
- 静态路由仅定义登录、初始化、404 等基础页面
- 业务路由通过后端接口动态注册（`router.addRoute()`）
- 路由懒加载使用 `() => import(...)` 语法

### 路由守卫

```javascript
// permission.js
const WHITE_LIST = ['Login', 'Init']

router.beforeEach(async (to, from) => {
  Nprogress.start()
  // 白名单直接放行
  if (WHITE_LIST.includes(to.name)) return true
  // 需要登录验证 token
  if (token) {
    if (!routerStore.asyncRouterFlag) {
      await setupRouter(userStore)
      return to
    }
    return true
  }
  // 未登录跳转登录页
  return { name: 'Login', query: { redirect: to.fullPath } }
})
```

**规则：**
- 白名单路由定义在 `WHITE_LIST` 数组中
- 动态路由只初始化一次（通过 `asyncRouterFlag` 控制）
- 未登录跳转时携带 `redirect` 参数以便登录后回跳
- 使用 NProgress 显示路由切换进度条

## 组件规范

### 全局共享组件

```
components/
├── customPic/           # 图片展示
│   └── index.vue
├── warningBar/          # 警告栏
│   └── warningBar.vue
├── selectImage/         # 图片选择
│   └── selectImage.vue
├── upload/              # 上传组件
│   ├── common.vue
│   ├── image.vue
│   └── cropper.vue
└── exportExcel/         # 导出
    ├── exportExcel.vue
    ├── exportTemplate.vue
    └── importExcel.vue
```

**规则：**
- 组件目录名使用 camelCase
- 组件文件名使用对应功能名 + `.vue`
- 全局组件通过 `defineOptions({ name: 'XxxName' })` 设置名称
- 子组件导入使用 `@/components/` 别名

### Hooks（组合式函数）

```javascript
// hooks/responsive.js - 响应式布局
// hooks/charts.js - 图表相关
```

**规则：**
- 以 `use` 前缀命名导出函数
- 放在 `hooks/` 目录

## 命名约定总结

| 类别 | 命名规则 | 示例 |
|------|---------|------|
| API 文件 | camelCase，与后端模块对应 | `user.js`、`authority.js` |
| API 函数 | camelCase | `getUserList`、`setUserInfo` |
| 页面目录 | camelCase | `superAdmin/`、`systemTools/` |
| 页面组件 | camelCase 或 index.vue | `user.vue`、`index.vue` |
| 共享组件目录 | camelCase | `customPic/`、`selectImage/` |
| Store 文件 | camelCase | `user.js`、`router.js` |
| Store 导出 | use{Module}Store | `useUserStore` |
| 组合式函数 | use{Feature} | `useWindowsResize` |
| 路由 name | PascalCase | `Login`、`Init` |
| 路由 path | camelCase 或 kebab-case | `/login`、`/getUserList` |
| ref 变量 | camelCase | `tableData`、`searchInfo` |
| 事件处理函数 | 动词+名词 / on 前缀 | `onSubmit`、`handleSizeChange`、`deleteUserFunc` |
| 常量 | UPPER_SNAKE_CASE | `DEFAULT_REQUEST_TIMEOUT`、`WHITE_LIST` |
| CSS 类名 | gva- 前缀 + kebab-case | `gva-search-box`、`gva-table-box` |

## 表格页面 CRUD 模式

所有管理页面遵循统一模式：

```
┌─────────────────────────────────────┐
│ gva-search-box (搜索表单)            │
│  [输入框] [输入框] [查询] [重置]       │
├─────────────────────────────────────┤
│ gva-table-box                       │
│ gva-btn-list                        │
│  [新增] [批量删除]                     │
│ ┌─────────────────────────────────┐ │
│ │ el-table (数据表格)               │ │
│ └─────────────────────────────────┘ │
│ gva-pagination (分页)                │
├─────────────────────────────────────┤
│ el-dialog / el-drawer (编辑弹窗)     │
│  el-form (表单)                      │
│  [取消] [确定]                        │
└─────────────────────────────────────┘
```

## 禁止事项

1. **禁止** 直接使用 `axios` 发送请求，必须通过 `@/utils/request`
2. **禁止** 在组件内硬编码 API URL
3. **禁止** 使用 Options API（`data()`、`methods`、`computed`）
4. **禁止** 直接修改 props，通过 emit 或 v-model 通信
5. **禁止** 在模板中使用复杂表达式，提取为 computed 或方法
6. **禁止** 在 Pinia Store 外部管理登录状态（token、userInfo）
7. **禁止** 忽略 API 返回的 `code` 字段，必须判断 `res.code === 0`
