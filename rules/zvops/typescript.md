# TypeScript 编码规范

> 基于 RuoYi-Cloud-Vue3 TypeScript 分支 (Vue 3.5 + Pinia 3 + TypeScript 5.6) 提炼的 TypeScript 编码规范。

## 1. 编译器配置 (tsconfig.json)

```jsonc
{
  "compilerOptions": {
    "target": "esnext",
    "module": "esnext",
    "moduleResolution": "bundler",
    "strict": true,
    "skipLibCheck": true,
    "forceConsistentCasingInFileNames": true,
    "allowSyntheticDefaultImports": true,
    "esModuleInterop": true,
    "resolveJsonModule": true,
    "noEmit": true,
    "sourceMap": true,
    "types": ["node", "vite/client", "element-plus/global"]
  },
  "include": ["src/**/*.ts", "src/**/*.vue", "vite/**/*.ts", "vite.config.ts"],
  "exclude": ["node_modules", "dist", "src/**/*.js"]
}
```

**关键规则：**
- `strict: true` — 启用所有严格类型检查
- `noEmit: true` — 仅类型检查，由 Vite 负责编译
- `moduleResolution: "bundler"` — 与 Vite 配合的模块解析策略
- `exclude` 中排除 `src/**/*.js`，确保仓库纯净 TypeScript

## 2. 类型文件组织

### 2.1 目录结构

```
src/types/
├── index.ts                    # 统一导出入口 (re-export)
└── api/                        # 按业务域拆分类型
    ├── common.ts               # 通用响应类型
    ├── login.ts                # 登录相关类型
    └── system/                 # 系统管理模块
        ├── user.ts
        ├── role.ts
        ├── dept.ts
        └── post.ts
```

### 2.2 通用类型定义 (common.ts)

```typescript
/** API 通用响应类型 */
export interface AjaxResult<T = any> {
  code: number
  msg: string
  data?: T
}

/** API 表格响应类型 */
export interface TableDataInfo<T = any> {
  code: number
  msg: string
  total: number
  rows: T[]
}

/** 分页参数 */
export interface PageDomain {
  pageNum?: number
  pageSize?: number
  orderByColumn?: string
  isAsc?: string
}

/** 实体基类 */
export interface BaseEntity {
  searchValue?: string
  createBy?: string
  createTime?: string
  updateBy?: string
  updateTime?: string
  remark?: string
  params?: Record<string, any>
}

/** 树选择结构 */
export interface TreeSelect {
  id?: number
  label?: string
  disabled: boolean
  children: TreeSelect[]
}
```

### 2.3 业务域类型示例

```typescript
import type { PageDomain, AjaxResult, BaseEntity } from "../common"

/** 查询参数 — 继承分页参数 */
export interface UserQueryParams extends PageDomain {
  userName?: string
  phonenumber?: string
  status?: '0' | '1'
  deptId?: number
}

/** 实体 — 继承基类 */
export interface SysUser extends BaseEntity {
  userId?: number
  userName?: string
  nickName?: string
  status?: '0' | '1'
  dept?: SysDept
  roles?: SysRole[]
}

/** 表单提交结果 — 扩展 AjaxResult */
export interface UserFormDataResult extends AjaxResult {
  data?: SysUser
  posts: SysPost[]
  roles: SysRole[]
}
```

**类型组织原则：**
- 通用类型放 `common.ts`，业务类型按模块拆分
- 查询参数、表单实体、响应结果各自独立定义接口
- 善用泛型 `AjaxResult<T>` 和 `TableDataInfo<T>` 减少重复
- 使用字面量联合类型约束枚举值 (`'0' | '1'`)

## 3. API 层规范

### 3.1 API 文件结构

```
src/api/
├── login.ts
├── menu.ts
└── system/
    ├── user.ts
    ├── role.ts
    └── dict/
        └── data.ts
```

### 3.2 API 函数写法

```typescript
import request from '@/utils/request'
import type { SysUser, UserQueryParams, AjaxResult, TableDataInfo } from '@/types'

// 查询列表 — 返回 TableDataInfo
export function listUser(query: UserQueryParams): Promise<TableDataInfo<SysUser[]>> {
  return request({
    url: '/system/user/list',
    method: 'get',
    params: query
  })
}

// 查询详情 — 返回 AjaxResult
export function getUser(userId?: number): Promise<AjaxResult<SysUser>> {
  return request({
    url: '/system/user/' + parseStrEmpty(userId),
    method: 'get'
  })
}

// 新增 — 返回 AjaxResult
export function addUser(data: SysUser): Promise<AjaxResult> {
  return request({
    url: '/system/user',
    method: 'post',
    data
  })
}

// 修改 — PUT 方法
export function updateUser(data: SysUser): Promise<AjaxResult> {
  return request({
    url: '/system/user',
    method: 'put',
    data
  })
}

// 删除 — 支持单个或批量
export function delUser(userId: number | number[]): Promise<AjaxResult> {
  return request({
    url: '/system/user/' + userId,
    method: 'delete'
  })
}
```

**API 层规则：**
- 每个函数必须声明返回类型 `Promise<T>`
- 使用 `import type` 导入类型，避免运行时引入
- RESTful 风格：GET 查询、POST 新增、PUT 修改、DELETE 删除
- 查询参数用 `params`，提交数据用 `data`

## 4. Store (Pinia) 规范

### 4.1 Store 文件结构

```
src/store/
├── index.ts               # createPinia()
└── modules/
    ├── app.ts
    ├── user.ts
    ├── settings.ts
    ├── dict.ts
    ├── permission.ts
    └── tagsView.ts
```

### 4.2 Store 定义模式

```typescript
import { defineStore } from 'pinia'

interface UserState {
  token: string | undefined
  name: string
  roles: string[]
  permissions: string[]
}

const useUserStore = defineStore('user', {
  state: (): UserState => ({
    token: getToken(),
    name: '',
    roles: [],
    permissions: []
  }),
  actions: {
    login(userInfo: { username: string; password: string; code: string; uuid: string }) {
      // ...
    },
    logOut(): Promise<void> {
      return new Promise((resolve, reject) => {
        // ...
      })
    }
  }
})

export default useUserStore
```

**Store 规则：**
- 定义 `interface State` 并在 `state()` 返回类型中标注
- Store 命名：`use[模块名]Store`
- 使用 Options API 风格 (state/actions/getters)，不用 Setup 风格
- 每个 Store 独立文件，默认导出 `useXxxStore` 函数
- 配合 `unplugin-auto-import` 无需手动 import `defineStore`

### 4.3 State 类型注解模式

```typescript
// 简单接口
interface AppState {
  sidebar: { opened: boolean; withoutAnimation: boolean; hide: boolean }
  device: string
  size: string
}

state: (): AppState => ({ ... })

// 使用 as 类型断言
state: () => ({
  routes: [] as any[],
  addRoutes: [] as any[]
})
```

## 5. Vue 组件规范

### 5.1 `<script setup lang="ts">`

```vue
<script setup lang="ts" name="User">
import type { SysUser, UserQueryParams } from '@/types/api/system/user'

const router = useRouter()
const { proxy } = getCurrentInstance()
const { sys_normal_disable } = useDict("sys_normal_disable")

const loading = ref<boolean>(true)
const total = ref<number>(0)
const userList = ref<SysUser[]>([])

const data = reactive({
  form: {} as SysUser,
  queryParams: {
    pageNum: 1,
    pageSize: 10,
  } as UserQueryParams,
  rules: {
    userName: [{ required: true, message: "用户名称不能为空", trigger: "blur" }]
  }
})

const { queryParams, form, rules } = toRefs(data)

function getList(): void {
  loading.value = true
  listUser(queryParams.value).then(res => {
    userList.value = res.rows
    total.value = res.total
    loading.value = false
  })
}

onMounted(() => {
  getList()
})
</script>
```

**组件规则：**
- 必须使用 `<script setup lang="ts">`
- 组件名称通过 `name` 属性指定（需 `unplugin-vue-setup-extend-plus`）
- `ref<T>()` 必须声明泛型类型
- `reactive()` 内对象用 `as Type` 断言
- 函数参数和返回值必须声明类型
- 配合 `unplugin-auto-import` 无需手动 import ref/reactive/computed 等

### 5.2 Props 定义

```typescript
const props = defineProps({
  total: {
    required: true,
    type: Number
  },
  limit: {
    type: Number,
    default: 20
  },
  data: {
    type: Array as PropType<SysUser[]>,
    default: () => []
  }
})
```

### 5.3 Emits 定义

```typescript
const emit = defineEmits<{
  (e: 'update:page', val: number): void
  (e: 'update:limit', val: number): void
  (e: 'pagination', obj: { page: number; limit: number }): void
}>()
```

## 6. 工具函数规范

### 6.1 纯函数模式

```typescript
// 每个函数声明参数类型和返回类型
export function parseTime(time: any, pattern?: string): string | null { ... }

export function handleTree(data: any[], id?: string, parentId?: string, children?: string): any[] { ... }

export function tansParams(params: Record<string, any>): string { ... }
```

### 6.2 接口驱动的服务对象

```typescript
interface CacheInterface {
  set(key: string, value: string): void
  get(key: string): string | null
  setJSON(key: string, jsonValue: any): void
  getJSON(key: string): any
  remove(key: string): void
}

const sessionCache: CacheInterface = {
  set(key: string, value: string) { ... },
  get(key: string): string | null { ... },
  // ...
}

export default { session: sessionCache, local: localCache }
```

### 6.3 工具函数规则

- 纯函数必须声明所有参数和返回类型
- 工具对象用 `interface` 定义方法签名再实现
- 使用 `Record<string, any>` 作为通用键值类型
- 可空参数用 `?` 可选标记，返回值用 `| null` 或 `| undefined`
- 避免使用 `any`，除非确实需要 (如 request interceptor config)

## 7. 插件层规范

### 7.1 插件注册

```typescript
import { App } from 'vue'
import tab from './tab'
import auth from './auth'

export default function installPlugins(app: App): void {
  app.config.globalProperties.$tab = tab
  app.config.globalProperties.$auth = auth
}
```

### 7.2 自定义指令

```typescript
import { DirectiveBinding } from 'vue'

export default {
  mounted(el: HTMLElement, binding: DirectiveBinding, vnode: any) {
    const { value } = binding
    // ...
  }
}
```

## 8. 类型导入规则

```typescript
// 使用 import type 进行纯类型导入
import type { SysUser, AjaxResult } from '@/types'

// 混合导入时分离类型和值
import request from '@/utils/request'
import type { SysUser, UserQueryParams } from '@/types/api/system/user'

// 从自动生成的类型文件导入
import type { CaptchaInfoResult } from '@/types/api/login'
```

**规则：**
- 类型导入统一用 `import type { ... }`
- 类型导入和值导入分两行
- 类型文件路径使用 `@/types/...` 别名

## 9. 路由类型安全

```typescript
import { createWebHistory, createRouter, RouteRecordRaw } from 'vue-router'

export const constantRoutes: RouteRecordRaw[] = [
  {
    path: '/login',
    component: () => import('@/views/login.vue'),
    hidden: true
  }
]

const router = createRouter({
  history: createWebHistory(),
  routes: constantRoutes,
  scrollBehavior(to, from, savedPosition) {
    if (savedPosition) return savedPosition
    return { top: 0 }
  }
})
```

## 10. 环境变量类型

```typescript
// vite-env.d.ts 中声明
/// <reference types="vite/client" />

interface ImportMetaEnv {
  readonly VITE_APP_TITLE: string
  readonly VITE_APP_ENV: string
  readonly VITE_APP_BASE_API: string
  readonly VITE_BUILD_COMPRESS?: string
}

interface ImportMeta {
  readonly env: ImportMetaEnv
}
```

## 11. 禁止事项

- **禁止** 使用 `@ts-ignore`（仅在不可避免的全局属性场景可用，需加注释说明）
- **禁止** 在 `.ts` 文件中使用 `any` 作为参数类型（仅限 interceptor 等确实无法确定类型的场景）
- **禁止** 在 `src/` 目录下创建 `.js` 文件
- **禁止** 省略导出函数的返回类型声明
- **禁止** 使用 `// @ts-nocheck`
- **禁止** 类型断言 `as` 滥用 — 仅限 `reactive()` 初始化和确实已知类型的场景

## 12. 命名规范

| 分类 | 规则 | 示例 |
|------|------|------|
| 接口 | PascalCase，I 前缀仅用于避免冲突 | `SysUser`, `AjaxResult` |
| 类型别名 | PascalCase | `PageDomain`, `UserQueryParams` |
| 泛型参数 | 单大写字母或 PascalCase | `T`, `TData` |
| 枚举值 | PascalCase | `ErrorCode.NotFound` |
| Store | use + 模块名 + Store | `useUserStore` |
| API 函数 | 动词 + 名词 | `listUser`, `addUser`, `delUser` |
| 工具函数 | camelCase | `parseTime`, `handleTree` |
| 常量 | UPPER_SNAKE_CASE | `TokenKey`, `BASE_URL` |
| 组件文件 | PascalCase 或 kebab-case | `index.vue`, `authRole.vue` |
