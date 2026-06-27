# Element Plus 编码规则

> 基于 ruoyi-vue-pro (yudao-ui-admin-vue3) 项目架构提炼的 Element Plus 编码规范，适用于 ZVOPS 前端开发。

## 技术栈

| 依赖 | 版本/说明 |
|------|----------|
| Vue 3.5 | Composition API (`<script setup>`) + TypeScript |
| Element Plus 2.x | UI 组件库 |
| Vite 5 | 构建工具 |
| Pinia 2 | 状态管理 |
| Vue Router 4 | 路由（History 模式） |
| UnoCSS | 原子化 CSS |
| Axios | HTTP 客户端 |
| vue-i18n | 国际化 |
| dayjs | 日期处理 |
| lodash-es | 工具函数 |

## 目录结构

```
src/
├── api/                 # API 请求封装（按模块拆分目录）
│   └── {module}/
│       └── index.ts     # 模块 API + VO 类型定义
├── assets/              # 静态资源
├── components/          # 全局共享组件
│   ├── ContentWrap/     #   内容卡片容器
│   ├── Dialog/          #   弹窗封装
│   ├── Form/            #   动态表单（Schema 驱动）
│   ├── Search/          #   搜索组件
│   ├── Table/           #   动态表格（Schema 驱动）
│   ├── Pagination/      #   分页封装
│   ├── DictTag/         #   字典标签
│   └── Icon/            #   图标组件
├── config/
│   └── axios/           # Axios 实例配置
├── hooks/
│   ├── event/           #   DOM 事件 Hook
│   └── web/
│       ├── useTable.ts       # 表格逻辑封装
│       ├── useForm.ts        # 表单逻辑封装
│       ├── useCrudSchemas.ts # CRUD Schema 统一管理
│       ├── useMessage.ts     # 消息弹窗封装
│       ├── useValidator.ts   # 表单验证规则
│       └── useI18n.ts        # 国际化
├── layout/              # 布局组件
├── plugins/
│   └── elementPlus/     # Element Plus 按需导入配置
├── router/              # 路由定义
├── store/modules/       # Pinia Store
├── styles/              # 全局样式
├── types/               # 全局类型定义
│   ├── form.d.ts        #   表单 Schema 类型
│   ├── table.d.ts       #   表格 Schema 类型
│   └── components.d.ts  #   组件类型声明
├── utils/               # 工具函数
│   ├── dict.ts          #   字典工具
│   ├── formatTime.ts    #   时间格式化
│   ├── download.ts      #   下载工具
│   ├── constants.ts     #   通用枚举
│   └── permission.ts    #   权限检查
└── views/               # 页面视图（按业务模块组织）
```

## API 层规范

### 文件命名与结构

每个后端模块对应一个目录，包含 `index.ts`：

```typescript
// api/system/user/index.ts
import request from '@/config/axios'

// VO 类型定义（与后端对应）
export interface UserVO {
  id: number
  username: string
  nickname: string
  deptId: number
  mobile: string
  email: string
  status: number
  createTime: Date
}

// 分页查询
export const getUserPage = (params: PageParam) => {
  return request.get({ url: '/system/user/page', params })
}

// 详情查询
export const getUser = (id: number) => {
  return request.get({ url: '/system/user/get?id=' + id })
}

// 新增
export const createUser = (data: UserVO) => {
  return request.post({ url: '/system/user/create', data })
}

// 修改
export const updateUser = (data: UserVO) => {
  return request.put({ url: '/system/user/update', data })
}

// 删除
export const deleteUser = (id: number) => {
  return request.delete({ url: '/system/user/delete?id=' + id })
}

// 导出
export const exportUser = (params: any) => {
  return request.download({ url: '/system/user/export-excel', params })
}
```

**API 编写规则：**
1. 每个模块的 VO 类型定义在 API 文件头部
2. 函数使用 `export const` + 箭头函数
3. 使用封装的 `request` 对象调用（`request.get/post/put/delete/download`）
4. URL 路径使用 RESTful 风格：`/{module}/{entity}/{action}`
5. 查询参数用 `params`，请求体用 `data`
6. 分页查询返回 `{ list: T[], total: number }`

## CRUD 页面模式

### 页面组织

```
views/{module}/{entity}/
├── index.vue            # 列表页（搜索 + 表格 + 分页）
├── {Entity}Form.vue     # 新增/编辑表单弹窗
├── {Entity}ImportForm.vue  # 导入弹窗（可选）
└── components/          # 页面级私有组件
```

### 列表页模板

```vue
<template>
  <!-- 搜索区域 -->
  <ContentWrap>
    <el-form class="-mb-15px" :model="queryParams" ref="queryFormRef"
             :inline="true" label-width="68px">
      <el-form-item label="名称" prop="name">
        <el-input v-model="queryParams.name" placeholder="请输入名称"
                  clearable @keyup.enter="handleQuery" class="!w-240px" />
      </el-form-item>
      <el-form-item label="状态" prop="status">
        <el-select v-model="queryParams.status" placeholder="请选择状态"
                   clearable class="!w-240px">
          <el-option v-for="dict in getIntDictOptions(DICT_TYPE.COMMON_STATUS)"
                     :key="dict.value" :label="dict.label" :value="dict.value" />
        </el-select>
      </el-form-item>
      <el-form-item label="创建时间" prop="createTime">
        <el-date-picker v-model="queryParams.createTime"
                        value-format="YYYY-MM-DD HH:mm:ss" type="datetimerange"
                        start-placeholder="开始日期" end-placeholder="结束日期"
                        class="!w-240px" />
      </el-form-item>
      <el-form-item>
        <el-button @click="handleQuery"><Icon icon="ep:search" />搜索</el-button>
        <el-button @click="resetQuery"><Icon icon="ep:refresh" />重置</el-button>
        <el-button type="primary" plain @click="openForm('create')"
                   v-hasPermi="['system:user:create']">
          <Icon icon="ep:plus" /> 新增
        </el-button>
        <el-button type="success" plain @click="handleExport"
                   :loading="exportLoading" v-hasPermi="['system:user:export']">
          <Icon icon="ep:download" />导出
        </el-button>
      </el-form-item>
    </el-form>
  </ContentWrap>

  <!-- 表格区域 -->
  <ContentWrap>
    <el-table v-loading="loading" :data="list">
      <el-table-column label="编号" align="center" prop="id" />
      <el-table-column label="名称" align="center" prop="name" />
      <el-table-column label="状态" key="status">
        <template #default="scope">
          <el-switch v-model="scope.row.status" :active-value="0" :inactive-value="1"
                     @change="handleStatusChange(scope.row)" />
        </template>
      </el-table-column>
      <el-table-column label="创建时间" align="center" prop="createTime"
                       :formatter="dateFormatter" width="180" />
      <el-table-column label="操作" align="center" width="160">
        <template #default="scope">
          <el-button type="primary" link @click="openForm('update', scope.row.id)"
                     v-hasPermi="['system:user:update']">
            <Icon icon="ep:edit" />修改
          </el-button>
          <el-button type="danger" link @click="handleDelete(scope.row.id)"
                     v-hasPermi="['system:user:delete']">
            <Icon icon="ep:delete" />删除
          </el-button>
        </template>
      </el-table-column>
    </el-table>
    <Pagination :total="total" v-model:page="queryParams.pageNo"
                v-model:limit="queryParams.pageSize" @pagination="getList" />
  </ContentWrap>

  <!-- 表单弹窗 -->
  <EntityForm ref="formRef" @success="getList" />
</template>

<script lang="ts" setup>
import { DICT_TYPE, getIntDictOptions } from '@/utils/dict'
import { dateFormatter } from '@/utils/formatTime'
import download from '@/utils/download'
import * as EntityApi from '@/api/module/entity'
import EntityForm from './EntityForm.vue'

defineOptions({ name: 'ModuleEntity' })

const message = useMessage()
const { t } = useI18n()

const loading = ref(true)
const total = ref(0)
const list = ref([])
const queryParams = reactive({
  pageNo: 1,
  pageSize: 10,
  name: undefined,
  status: undefined,
  createTime: []
})
const queryFormRef = ref()

/** 查询列表 */
const getList = async () => {
  loading.value = true
  try {
    const data = await EntityApi.getEntityPage(queryParams)
    list.value = data.list
    total.value = data.total
  } finally {
    loading.value = false
  }
}

/** 搜索 */
const handleQuery = () => {
  queryParams.pageNo = 1
  getList()
}

/** 重置 */
const resetQuery = () => {
  queryFormRef.value?.resetFields()
  handleQuery()
}

/** 新增/修改 */
const formRef = ref()
const openForm = (type: string, id?: number) => {
  formRef.value.open(type, id)
}

/** 删除 */
const handleDelete = async (id: number) => {
  try {
    await message.delConfirm()
    await EntityApi.deleteEntity(id)
    message.success(t('common.delSuccess'))
    await getList()
  } catch {}
}

/** 导出 */
const exportLoading = ref(false)
const handleExport = async () => {
  try {
    await message.exportConfirm()
    exportLoading.value = true
    const data = await EntityApi.exportEntity(queryParams)
    download.excel(data, '数据.xls')
  } catch {} finally {
    exportLoading.value = false
  }
}

onMounted(() => getList())
</script>
```

### 表单弹窗模板

```vue
<template>
  <Dialog v-model="dialogVisible" :title="dialogTitle">
    <el-form ref="formRef" v-loading="formLoading" :model="formData"
             :rules="formRules" label-width="80px">
      <el-row>
        <el-col :span="12">
          <el-form-item label="名称" prop="name">
            <el-input v-model="formData.name" placeholder="请输入名称" />
          </el-form-item>
        </el-col>
        <el-col :span="12">
          <el-form-item label="状态" prop="status">
            <el-select v-model="formData.status" placeholder="请选择">
              <el-option v-for="dict in getIntDictOptions(DICT_TYPE.COMMON_STATUS)"
                         :key="dict.value" :label="dict.label" :value="dict.value" />
            </el-select>
          </el-form-item>
        </el-col>
      </el-row>
    </el-form>
    <template #footer>
      <el-button :disabled="formLoading" type="primary" @click="submitForm">确 定</el-button>
      <el-button @click="dialogVisible = false">取 消</el-button>
    </template>
  </Dialog>
</template>

<script lang="ts" setup>
import { FormRules } from 'element-plus'
import * as EntityApi from '@/api/module/entity'

defineOptions({ name: 'ModuleEntityForm' })

const { t } = useI18n()
const message = useMessage()

const dialogVisible = ref(false)
const dialogTitle = ref('')
const formLoading = ref(false)
const formType = ref('')
const formData = ref({
  id: undefined,
  name: '',
  status: 0
})
const formRules = reactive<FormRules>({
  name: [{ required: true, message: '名称不能为空', trigger: 'blur' }]
})
const formRef = ref()

/** 打开弹窗 */
const open = async (type: string, id?: number) => {
  dialogVisible.value = true
  dialogTitle.value = t('action.' + type)
  formType.value = type
  resetForm()
  if (id) {
    formLoading.value = true
    try {
      formData.value = await EntityApi.getEntity(id)
    } finally {
      formLoading.value = false
    }
  }
}
defineExpose({ open })

/** 提交表单 */
const emit = defineEmits(['success'])
const submitForm = async () => {
  if (!formRef) return
  const valid = await formRef.value.validate()
  if (!valid) return
  formLoading.value = true
  try {
    const data = formData.value as unknown as EntityApi.EntityVO
    if (formType.value === 'create') {
      await EntityApi.createEntity(data)
      message.success(t('common.createSuccess'))
    } else {
      await EntityApi.updateEntity(data)
      message.success(t('common.updateSuccess'))
    }
    dialogVisible.value = false
    emit('success')
  } finally {
    formLoading.value = false
  }
}

/** 重置表单 */
const resetForm = () => {
  formData.value = { id: undefined, name: '', status: 0 }
  formRef.value?.resetFields()
}
</script>
```

## 核心封装组件

### Dialog 弹窗

基于 `ElDialog` 封装，提供全屏切换和滚动支持：

```vue
<Dialog v-model="dialogVisible" :title="dialogTitle" width="40%"
        :scroll="true" :max-height="400">
  <!-- 表单内容 -->
  <template #footer>
    <el-button @click="dialogVisible = false">取 消</el-button>
    <el-button type="primary" @click="submitForm">确 定</el-button>
  </template>
</Dialog>
```

**Props：**
| 属性 | 类型 | 默认值 | 说明 |
|------|------|--------|------|
| modelValue | boolean | false | 控制显隐（v-model） |
| title | string | 'Dialog' | 弹窗标题 |
| width | string/number | '40%' | 弹窗宽度 |
| fullscreen | boolean | true | 是否显示全屏按钮 |
| scroll | boolean | false | 是否启用内容滚动 |
| maxHeight | string/number | '400px' | 滚动区域最大高度 |

**规则：**
- 必须设置 `destroy-on-close` 和 `draggable`
- 新增/编辑表单统一使用 Dialog 弹窗，不使用抽屉
- 关闭时自动重置表单

### ContentWrap 内容容器

基于 `ElCard` 封装，统一页面内容区块：

```vue
<ContentWrap title="用户管理" message="系统用户的管理与配置">
  <template #header>
    <!-- 自定义头部操作 -->
  </template>
  <!-- 内容 -->
</ContentWrap>
```

**规则：**
- 每个独立内容区块（搜索、表格）使用一个 ContentWrap 包裹
- `mb-15px` 自动处理底部间距
- 搜索区域的 `class="-mb-15px"` 降低与 ContentWrap 的底部空隙

### Pagination 分页

独立封装的分页组件：

```vue
<Pagination :total="total" v-model:page="queryParams.pageNo"
            v-model:limit="queryParams.pageSize" @pagination="getList" />
```

**规则：**
- 分页参数命名：`pageNo`（页码）+ `pageSize`（每页条数）
- 使用 `@pagination` 事件统一处理页码和每页条数变化
- 默认分页大小为 10

## Schema 驱动模式

### useCrudSchemas 统一定义

通过 `useCrudSchemas` 一次性定义搜索、表格、表单、详情的 Schema：

```typescript
const crudSchemas = reactive<CrudSchema[]>([
  {
    field: 'id',
    label: '编号',
    isSearch: false,    // 搜索不显示
    isForm: false,      // 表单不显示
    table: { width: 80 }
  },
  {
    field: 'name',
    label: '名称',
    isSearch: true,     // 搜索显示
    search: { component: 'Input' },
    form: { component: 'Input', componentProps: { placeholder: '请输入名称' } }
  },
  {
    field: 'status',
    label: '状态',
    dictType: DICT_TYPE.COMMON_STATUS,
    dictClass: 'number',
    isSearch: true,
    search: { component: 'Select' }
  },
  {
    field: 'createTime',
    label: '创建时间',
    isSearch: true,
    search: { component: 'DatePicker', componentProps: { type: 'datetimerange' } },
    formatter: 'formatDate',
    form: { show: false }
  },
  {
    field: 'action',
    label: '操作',
    isForm: false,
    isSearch: false,
    table: { width: 160, fixed: 'right' }
  }
])

const { allSchemas } = useCrudSchemas(crudSchemas)
// allSchemas.searchSchema   → 传给 Search 组件
// allSchemas.tableColumns   → 传给 Table 组件
// allSchemas.formSchema     → 传给 Form 组件
// allSchemas.detailSchema   → 传给 Descriptions 组件
```

**CrudSchema 字段：**
| 属性 | 类型 | 说明 |
|------|------|------|
| field | string | 字段名（必填） |
| label | string | 标签文本 |
| isSearch | boolean | 是否在搜索中显示 |
| isTable | boolean | 是否在表格中显示（默认 true） |
| isForm | boolean | 是否在表单中显示（默认 true） |
| isDetail | boolean | 是否在详情中显示（默认 true） |
| dictType | string | 关联字典类型 |
| dictClass | 'string'\|'number'\|'boolean' | 字典值类型 |
| search | CrudSearchParams | 搜索配置 |
| table | CrudTableParams | 表格配置 |
| form | CrudFormParams | 表单配置 |
| detail | CrudDescriptionsParams | 详情配置 |

**规则：**
- 优先使用 Schema 驱动模式，避免重复定义搜索/表格/表单字段
- 字典字段通过 `dictType` 自动渲染为 Select/DictTag
- 操作列固定在右侧：`table: { fixed: 'right' }`

### useTable Hook

封装表格数据加载、分页、删除、导出逻辑：

```typescript
const { register, tableObject, methods } = useTable({
  getListApi: EntityApi.getEntityPage,
  delListApi: EntityApi.deleteEntity,
  exportListApi: EntityApi.exportEntity
})

// tableObject: { pageSize, currentPage, total, tableList, params, loading, ... }
// methods: { getList, setSearchParams, delList, exportList, setProps, setColumn }

// 搜索回调
const handleSearch = (data: Recordable) => {
  methods.setSearchParams(data)
}
```

### useForm Hook

封装表单注册和数据获取：

```typescript
const { register, elFormRef, methods } = useForm()

// methods: { setProps, setValues, getFormData, setSchema, addSchema, delSchema }

// 提交时获取表单数据
const submitForm = async () => {
  const valid = await elFormRef.value?.validate()
  if (!valid) return
  const data = await methods.getFormData()
  await EntityApi.createEntity(data)
}
```

## 字典数据规范

### 使用方式

```typescript
import { DICT_TYPE, getIntDictOptions, getDictLabel } from '@/utils/dict'

// 在模板中使用字典选项
<el-select v-model="formData.status">
  <el-option v-for="dict in getIntDictOptions(DICT_TYPE.COMMON_STATUS)"
             :key="dict.value" :label="dict.label" :value="dict.value" />
</el-select>

// 获取字典标签文本
const label = getDictLabel(DICT_TYPE.COMMON_STATUS, row.status)
```

**规则：**
1. 所有字典类型定义在 `DICT_TYPE` 枚举中，按模块分组
2. 根据值类型选择获取函数：
   - `getDictOptions` → 值为 string
   - `getIntDictOptions` → 值为 number
   - `getBoolDictOptions` → 值为 boolean
3. 字典数据通过 Pinia Store 缓存，首次使用时自动加载
4. 表格中字典字段使用 `<DictTag>` 组件渲染彩色标签

### 枚举常量

```typescript
// utils/constants.ts
export const CommonStatusEnum = {
  ENABLE: 0,
  DISABLE: 1
} as const
```

**规则：**
- 状态类枚举定义在 `utils/constants.ts`
- 配合字典类型一起使用

## 消息与确认规范

### useMessage Hook

```typescript
const message = useMessage()

message.success('操作成功')           // 成功提示
message.error('操作失败')             // 错误提示
await message.delConfirm()            // 删除确认
await message.exportConfirm()         // 导出确认
await message.confirm('确定执行？')   // 通用确认
const result = await message.prompt('请输入新密码', '重置密码') // 输入弹窗
```

**规则：**
- 统一使用 `useMessage()` 而非直接调用 `ElMessage`/`ElMessageBox`
- 删除操作必须调用 `message.delConfirm()` 二次确认
- 导出操作必须调用 `message.exportConfirm()` 二次确认
- 成功/失败消息使用 `message.success()`/`message.error()`

## 权限指令

### v-hasPermi

```vue
<el-button v-hasPermi="['system:user:create']" @click="openForm('create')">新增</el-button>
<el-button v-hasPermi="['system:user:delete']" @click="handleDelete(row.id)">删除</el-button>
```

### checkPermi 函数

用于 JS 逻辑中的权限判断：

```vue
<el-switch :disabled="!checkPermi(['system:user:update'])" />
```

**规则：**
- 按钮/操作使用 `v-hasPermi` 指令控制显示
- 组件属性中的权限判断使用 `checkPermi()` 函数
- 权限编码格式：`{module}:{entity}:{action}`

## 表单验证规范

### 验证规则定义

```typescript
import { FormRules } from 'element-plus'

const formRules = reactive<FormRules>({
  username: [
    { required: true, message: '用户名称不能为空', trigger: 'blur' }
  ],
  email: [
    { type: 'email', message: '请输入正确的邮箱地址', trigger: ['blur', 'change'] }
  ],
  mobile: [
    { pattern: /^1[3-9]\d{9}$/, message: '请输入正确的手机号码', trigger: 'blur' }
  ],
  sort: [
    { type: 'number', min: 0, max: 999, message: '排序值范围 0-999', trigger: 'blur' }
  ]
})
```

**规则：**
1. 验证规则使用 `reactive<FormRules>({})` 定义
2. 必填字段使用 `required: true`
3. 格式验证使用 `type` 或 `pattern`
4. 触发时机：输入类用 `blur`，选择类用 `change`
5. 校验在提交前调用：`await formRef.value.validate()`

## 布局规范

### 搜索表单布局

```vue
<el-form :inline="true" label-width="68px">
  <!-- 输入框统一宽度 -->
  <el-input class="!w-240px" />
  <el-select class="!w-240px" />
  <el-date-picker class="!w-240px" />
</el-form>
```

### 弹窗表单布局

使用 `el-row` + `el-col` 两列布局：

```vue
<el-row>
  <el-col :span="12">
    <el-form-item label="字段A" prop="fieldA">...</el-form-item>
  </el-col>
  <el-col :span="12">
    <el-form-item label="字段B" prop="fieldB">...</el-form-item>
  </el-col>
</el-row>
```

### 表格列对齐

```vue
<el-table-column label="名称" align="center" prop="name" />
```

**规则：**
- 文本列默认 `align="center"`
- 长文本列添加 `:show-overflow-tooltip="true"`
- 时间列固定 `width="180"`
- 操作列固定 `width="160"` 并 `fixed="right"`

## 命名约定

| 类别 | 命名规则 | 示例 |
|------|---------|------|
| API 文件 | 按模块目录 + index.ts | `api/system/user/index.ts` |
| VO 接口 | PascalCase + VO 后缀 | `UserVO`、`RoleVO` |
| API 函数 | 动词 + 实体名 | `getUserPage`、`createUser` |
| 页面目录 | camelCase | `views/system/user/` |
| 列表页 | index.vue | `views/system/user/index.vue` |
| 表单弹窗 | PascalCase + Form | `UserForm.vue` |
| 导入弹窗 | PascalCase + ImportForm | `UserImportForm.vue` |
| defineOptions | PascalCase | `{ name: 'SystemUserForm' }` |
| 查询参数 | queryParams（reactive） | `queryParams.pageNo` |
| 表单数据 | formData（ref） | `formData.value.name` |
| 表单引用 | formRef | `formRef.value.validate()` |
| 状态变量 | 布尔 ref | `loading`、`formLoading` |
| 事件处理 | handle + 动词 | `handleQuery`、`handleDelete` |
| 弹窗控制 | open + 名词 | `openForm`、`openDetail` |
| 字典类型 | UPPER_SNAKE_CASE | `DICT_TYPE.COMMON_STATUS` |
| 权限编码 | module:entity:action | `system:user:create` |

## 组件编写规则

1. **必须使用 `<script lang="ts" setup>`** 语法
2. **必须声明 `defineOptions({ name: 'XxxName' })`**
3. **弹窗组件** 通过 `defineExpose({ open })` 暴露打开方法
4. **弹窗组件** 通过 `emit('success')` 通知父组件刷新列表
5. **数据加载** 使用 `async/await` + `try/finally` 模式
6. **loading 管理**：列表 `loading`、表单 `formLoading`、导出 `exportLoading`
7. **错误处理**：使用 `try {} catch {}` 吞取消操作异常，`finally` 保证 loading 重置
8. **国际化**：使用 `useI18n()` 的 `t()` 函数处理通用文本
9. **图标**：使用 `<Icon icon="ep:xxx" />` 格式（Element Plus 图标集）

## 禁止事项

1. **禁止** 直接使用 `axios`，必须通过 `@/config/axios` 封装的 `request`
2. **禁止** 使用 Options API（`data()`、`methods`、`computed`）
3. **禁止** 绕过 `useMessage()` 直接调用 `ElMessageBox.confirm`
4. **禁止** 硬编码字典选项，必须使用字典工具
5. **禁止** 硬编码权限字符串，必须使用 `v-hasPermi` 指令
6. **禁止** 删除/导出操作缺少二次确认
7. **禁止** 在表格列中写复杂模板，应提取为独立组件或使用 formatter
8. **禁止** 使用 `any` 作为 API 返回类型，必须定义 VO 接口
