# Vite 构建配置规范

> 基于 RuoYi-Cloud-Vue3 TypeScript 分支 (Vite 6.4 + Vue 3.5) 提炼的 Vite 构建配置规范。

## 1. 基础配置模板 (vite.config.ts)

```typescript
import { defineConfig, loadEnv } from 'vite'
import path from 'path'
import createVitePlugins from './vite/plugins'

const baseUrl = 'http://localhost:8080'

export default defineConfig(({ mode, command }) => {
  const env = loadEnv(mode, process.cwd())
  const { VITE_APP_ENV } = env
  return {
    base: VITE_APP_ENV === 'production' ? '/' : '/',
    plugins: createVitePlugins(env, command === 'build'),
    resolve: {
      alias: {
        '~': path.resolve(__dirname, './'),
        '@': path.resolve(__dirname, './src')
      },
      extensions: ['.mjs', '.js', '.ts', '.jsx', '.tsx', '.json', '.vue']
    },
    build: {
      sourcemap: command === 'build' ? false : 'inline',
      outDir: 'dist',
      assetsDir: 'assets',
      chunkSizeWarningLimit: 2000,
      rollupOptions: {
        output: {
          chunkFileNames: 'static/js/[name]-[hash].js',
          entryFileNames: 'static/js/[name]-[hash].js',
          assetFileNames: 'static/[ext]/[name]-[hash].[ext]'
        }
      }
    },
    server: {
      port: 80,
      host: true,
      open: true,
      proxy: {
        '/dev-api': {
          target: baseUrl,
          changeOrigin: true,
          rewrite: (p) => p.replace(/^\/dev-api/, '')
        }
      }
    },
    css: {
      postcss: {
        plugins: [
          {
            postcssPlugin: 'internal:charset-removal',
            AtRule: {
              charset: (atRule: any) => {
                if (atRule.name === 'charset') {
                  atRule.remove()
                }
              }
            }
          }
        ]
      }
    }
  }
})
```

**配置要点：**
- 使用 `defineConfig` 结合函数式配置，接收 `mode` 和 `command` 参数
- 通过 `loadEnv` 加载环境变量，而非直接硬编码
- `plugins` 由独立模块统一管理
- `command === 'build'` 区分构建和开发模式

## 2. 插件管理 (vite/plugins/)

### 2.1 插件索引文件 (index.ts)

```typescript
import vue from '@vitejs/plugin-vue'
import createAutoImport from './auto-import'
import createSvgIcon from './svg-icon'
import createCompression from './compression'
import createSetupExtend from './setup-extend'
import { PluginOption } from 'vite'

export default function createVitePlugins(
  viteEnv: Record<string, string>,
  isBuild = false
): PluginOption[] {
  const vitePlugins: PluginOption[] = [vue()]

  // 开发 + 生产环境插件
  vitePlugins.push(createAutoImport())
  vitePlugins.push(createSetupExtend())
  vitePlugins.push(createSvgIcon(isBuild))

  // 仅生产环境插件
  isBuild && vitePlugins.push(...createCompression(viteEnv))

  return vitePlugins
}
```

**插件管理规则：**
- 每个插件独立文件，文件名即插件用途
- 统一通过 `index.ts` 聚合并导出
- `isBuild` 参数控制生产环境专用插件
- `viteEnv` 传递环境变量给需要配置的插件
- 返回类型标注 `PluginOption[]`

### 2.2 Auto Import (auto-import.ts)

```typescript
import autoImport from 'unplugin-auto-import/vite'

export default function createAutoImport() {
  return autoImport({
    imports: [
      'vue',           // ref, reactive, computed, watch 等
      'vue-router',    // useRoute, useRouter 等
      'pinia',         // defineStore, storeToRefs 等
      {
        '@/utils/dict': ['useDict'],
        '@/utils/ruoyi': ['selectDictLabel']
      }
    ],
    dts: true  // 自动生成 auto-imports.d.ts
  })
}
```

**作用：** 自动导入 Vue/Router/Pinia API，组件中无需手动 import。

### 2.3 SVG Icons (svg-icon.ts)

```typescript
import { createSvgIconsPlugin } from 'vite-plugin-svg-icons'
import path from 'path'

export default function createSvgIcon(isBuild: boolean) {
  return createSvgIconsPlugin({
    iconDirs: [path.resolve(process.cwd(), 'src/assets/icons/svg')],
    symbolId: 'icon-[dir]-[name]',
    svgoOptions: isBuild  // 生产环境启用 SVG 优化
  })
}
```

### 2.4 Compression (compression.ts)

```typescript
import { PluginOption } from 'vite'
import compression from 'vite-plugin-compression'

export default function createCompression(env: Record<string, string>) {
  const { VITE_BUILD_COMPRESS } = env
  const plugin: PluginOption[] = []
  if (VITE_BUILD_COMPRESS) {
    const compressList = VITE_BUILD_COMPRESS.split(',')
    if (compressList.includes('gzip')) {
      plugin.push(compression({ ext: '.gz', deleteOriginFile: false }))
    }
    if (compressList.includes('brotli')) {
      plugin.push(compression({ ext: '.br', algorithm: 'brotliCompress', deleteOriginFile: false }))
    }
  }
  return plugin
}
```

**压缩规则：**
- 通过 `VITE_BUILD_COMPRESS` 环境变量控制
- 支持 `gzip` 和 `brotli` 两种压缩方式
- `deleteOriginFile: false` 保留原始文件

### 2.5 Setup Extend (setup-extend.ts)

```typescript
import setupExtend from 'unplugin-vue-setup-extend-plus/vite'

export default function createSetupExtend() {
  return setupExtend({})
}
```

**作用：** 支持 `<script setup lang="ts" name="ComponentName">` 中指定组件名。

## 3. 环境变量管理

### 3.1 文件结构

```
├── .env.development    # 开发环境
├── .env.production     # 生产环境
└── .env.staging        # 预发布环境
```

### 3.2 环境变量规范

```bash
# .env.development
VITE_APP_TITLE = 若依管理系统
VITE_APP_ENV = 'development'
VITE_APP_BASE_API = '/dev-api'

# .env.production
VITE_APP_TITLE = 若依管理系统
VITE_APP_ENV = 'production'
VITE_APP_BASE_API = '/prod-api'
VITE_BUILD_COMPRESS = gzip

# .env.staging
VITE_APP_TITLE = 若依管理系统
VITE_APP_ENV = 'staging'
VITE_APP_BASE_API = '/stage-api'
VITE_BUILD_COMPRESS = gzip
```

**环境变量规则：**
- 所有自定义变量必须以 `VITE_` 前缀（Vite 仅暴露此前缀的变量）
- 每个环境文件必须包含 `VITE_APP_ENV` 标识当前环境
- `VITE_BUILD_COMPRESS` 仅在需要压缩的环境设置
- 通过 `import.meta.env.VITE_XXX` 在代码中访问

### 3.3 代码中访问环境变量

```typescript
const baseUrl = import.meta.env.VITE_APP_BASE_API
const title = import.meta.env.VITE_APP_TITLE
```

## 4. 路径别名与模块解析

```typescript
resolve: {
  alias: {
    '~': path.resolve(__dirname, './'),
    '@': path.resolve(__dirname, './src')
  },
  extensions: ['.mjs', '.js', '.ts', '.jsx', '.tsx', '.json', '.vue']
}
```

| 别名 | 指向 | 用途 |
|------|------|------|
| `@` | `./src` | 源码目录引用 |
| `~` | `./` | 项目根目录引用 |

**解析顺序：** `.mjs` > `.js` > `.ts` > `.jsx` > `.tsx` > `.json` > `.vue`

## 5. 构建输出配置

```typescript
build: {
  sourcemap: command === 'build' ? false : 'inline',
  outDir: 'dist',
  assetsDir: 'assets',
  chunkSizeWarningLimit: 2000,
  rollupOptions: {
    output: {
      chunkFileNames: 'static/js/[name]-[hash].js',
      entryFileNames: 'static/js/[name]-[hash].js',
      assetFileNames: 'static/[ext]/[name]-[hash].[ext]'
    }
  }
}
```

**构建规则：**
- 生产环境关闭 sourcemap，开发环境使用 inline sourcemap
- 输出目录固定为 `dist`
- JS 文件输出到 `static/js/`
- 其他资源按扩展名输出到 `static/[ext]/`
- 文件名格式：`[name]-[hash].[ext]`，确保缓存有效性
- `chunkSizeWarningLimit: 2000` (KB)，超出此值会警告

## 6. 开发服务器配置

```typescript
server: {
  port: 80,
  host: true,
  open: true,
  proxy: {
    '/dev-api': {
      target: 'http://localhost:8080',
      changeOrigin: true,
      rewrite: (p) => p.replace(/^\/dev-api/, '')
    }
  }
}
```

**代理规则：**
- 前端请求 `/dev-api/xxx` 代理到 `http://localhost:8080/xxx`
- `changeOrigin: true` 修改请求头中的 Host
- `rewrite` 移除路径前缀
- 不同环境使用不同的前缀：`/dev-api`、`/prod-api`、`/stage-api`

## 7. CSS 处理配置

```typescript
css: {
  postcss: {
    plugins: [
      {
        postcssPlugin: 'internal:charset-removal',
        AtRule: {
          charset: (atRule: any) => {
            if (atRule.name === 'charset') {
              atRule.remove()
            }
          }
        }
      }
    ]
  }
}
```

**说明：** 自动移除 CSS 中的 `@charset` 声明，避免与 Vite 内联样式冲突。使用 `sass-embedded` 作为 SCSS 编译器。

## 8. NPM Scripts 规范

```json
{
  "scripts": {
    "dev": "vite",
    "build:prod": "vite build",
    "build:stage": "vite build --mode staging",
    "preview": "vite preview"
  }
}
```

| 命令 | 用途 | 环境 |
|------|------|------|
| `dev` | 启动开发服务器 | development |
| `build:prod` | 生产构建 | production |
| `build:stage` | 预发布构建 | staging |
| `preview` | 预览构建产物 | - |

**规则：**
- `build:prod` 是默认生产构建命令
- `build:stage` 通过 `--mode staging` 指定预发布环境
- 不使用 `build` 直接命名，避免歧义

## 9. 依赖版本规范

### 9.1 核心依赖 (dependencies)

```json
{
  "vue": "3.5.x",
  "vue-router": "4.x",
  "pinia": "3.x",
  "element-plus": "2.x",
  "axios": "1.x",
  "@vueuse/core": "14.x",
  "js-cookie": "3.x",
  "file-saver": "2.x",
  "nprogress": "0.2.x",
  "echarts": "5.x"
}
```

### 9.2 开发依赖 (devDependencies)

```json
{
  "typescript": "5.6.x",
  "vite": "6.x",
  "@vitejs/plugin-vue": "5.x",
  "vue-tsc": "2.x",
  "unplugin-auto-import": "0.18.x",
  "unplugin-vue-setup-extend-plus": "1.x",
  "vite-plugin-compression": "0.5.x",
  "vite-plugin-svg-icons": "2.x",
  "sass-embedded": "1.x"
}
```

**版本管理规则：**
- 锁定具体小版本号，避免自动升级引入破坏性变更
- 构建工具、编译器放 `devDependencies`
- 运行时库放 `dependencies`
- 使用 `vue-tsc` 进行构建前类型检查

## 10. 插件开发规范

创建新的 Vite 插件时遵循以下模式：

```typescript
// vite/plugins/xxx-plugin.ts
import { PluginOption } from 'vite'

export default function createXxxPlugin(options?: Record<string, any>): PluginOption {
  return {
    name: 'vite-plugin-xxx',
    // 插件钩子实现...
  }
}
```

**插件开发规则：**
- 每个插件独立文件，默认导出工厂函数
- 工厂函数返回 `PluginOption` 类型
- 在 `vite/plugins/index.ts` 中注册
- 布尔参数 `isBuild` 控制仅生产环境启用的插件
- 环境变量参数 `viteEnv` 传递给需要环境配置的插件

## 11. 禁止事项

- **禁止** 将 `dependencies` 中的包移到 `devDependencies`（反之亦然）
- **禁止** 修改 `chunkSizeWarningLimit` 超过 3000 KB
- **禁止** 在生产构建中开启 sourcemap
- **禁止** 硬编码后端接口地址，必须通过环境变量配置
- **禁止** 在 `vite.config.ts` 中直接写业务逻辑，复杂配置拆分到 `vite/plugins/`
- **禁止** 使用 CommonJS 语法 (`require`, `module.exports`)，必须使用 ESM
- **禁止** 在 `resolve.extensions` 中移除 `.ts` 和 `.vue`
