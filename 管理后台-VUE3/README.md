# IM Admin - Vue 管理后台

## 概述

IM Admin 是基于 Vue 3 + TypeScript + Vite + Element Plus 开发的即时通讯管理后台，用于管理用户、群组、消息等系统数据。

---

## 目录

- [环境要求](#环境要求)
- [开发环境搭建](#开发环境搭建)
- [快速开始](#快速开始)
- [项目结构](#项目结构)
- [环境配置](#环境配置)
- [运行应用](#运行应用)
- [编译发布](#编译发布)
- [Nginx部署配置](#nginx部署配置)
- [开发指南](#开发指南)
- [常见问题](#常见问题)

---

## 环境要求

| 工具 | 版本要求 | 说明 |
|------|----------|------|
| Node.js | >= 16.0.0 | JavaScript 运行时 |
| npm | >= 8.0.0 | 包管理器 |
| pnpm | >= 7.0.0 | 推荐的包管理器 |
| VS Code | 最新版 | 推荐的IDE |
| Git | 最新版 | 版本控制 |

---

## 开发环境搭建

### Windows 环境搭建

#### 1. 安装 Node.js

```powershell
# 方式一：官网下载安装包 (推荐)
# 访问 https://nodejs.org/
# 下载 LTS 版本 (长期支持版)
# 双击安装，按照向导完成

# 方式二：使用 Chocolatey
choco install nodejs-lts

# 方式三：使用 Scoop
scoop install nodejs-lts

# 方式四：使用 nvm-windows (推荐，可管理多版本)
# 1. 下载 nvm-windows: https://github.com/coreybutler/nvm-windows/releases
# 2. 安装 nvm-setup.exe
# 3. 安装 Node.js
nvm install 18.17.0
nvm use 18.17.0
```

#### 2. 验证安装

```powershell
node -v
# v18.17.0 或更高

npm -v
# 9.6.7 或更高
```

#### 3. 安装 pnpm (推荐)

```powershell
# 使用 npm 安装
npm install -g pnpm

# 验证
pnpm -v
```

#### 4. 配置 npm 镜像 (国内用户)

```powershell
# 使用淘宝镜像
npm config set registry https://registry.npmmirror.com

# 或使用 pnpm
pnpm config set registry https://registry.npmmirror.com

# 验证配置
npm config get registry
```

### macOS 环境搭建

#### 1. 安装 Homebrew (如果没有)

```bash
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
```

#### 2. 安装 Node.js

```bash
# 方式一：使用 Homebrew
brew install node

# 方式二：使用 nvm (推荐，可管理多版本)
brew install nvm

# 配置 nvm (添加到 ~/.zshrc 或 ~/.bash_profile)
export NVM_DIR="$HOME/.nvm"
[ -s "/opt/homebrew/opt/nvm/nvm.sh" ] && \. "/opt/homebrew/opt/nvm/nvm.sh"

# 重新加载配置
source ~/.zshrc

# 安装 Node.js
nvm install 18
nvm use 18
nvm alias default 18
```

#### 3. 安装 pnpm

```bash
brew install pnpm
# 或
npm install -g pnpm
```

### Linux (Ubuntu/Debian) 环境搭建

#### 1. 安装 Node.js

```bash
# 方式一：使用 NodeSource 仓库 (推荐)
curl -fsSL https://deb.nodesource.com/setup_18.x | sudo -E bash -
sudo apt install -y nodejs

# 方式二：使用 nvm (推荐，可管理多版本)
curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.39.0/install.sh | bash

# 重新加载配置
source ~/.bashrc

# 安装 Node.js
nvm install 18
nvm use 18
nvm alias default 18
```

#### 2. 安装 pnpm

```bash
npm install -g pnpm
```

### IDE 配置

#### VS Code (推荐)

安装以下扩展：

1. **Vue - Official** (原 Volar) - Vue 3 官方支持
2. **TypeScript Vue Plugin** - Vue TypeScript 支持
3. **ESLint** - 代码检查
4. **Prettier** - 代码格式化
5. **Path Intellisense** - 路径自动补全
6. **Auto Import** - 自动导入

VS Code 配置 (`.vscode/settings.json`):

```json
{
  "editor.formatOnSave": true,
  "editor.defaultFormatter": "esbenp.prettier-vscode",
  "editor.codeActionsOnSave": {
    "source.fixAll.eslint": true
  },
  "typescript.tsdk": "node_modules/typescript/lib"
}
```

---

## 快速开始

### 1. 进入项目目录

```bash
cd im/admin
```

### 2. 安装依赖

```bash
# 使用 pnpm (推荐)
pnpm install

# 或使用 npm
npm install

# 或使用 yarn
yarn install
```

### 3. 启动开发服务器

```bash
# 使用 pnpm
pnpm dev

# 或使用 npm
npm run dev

# 或使用 yarn
yarn dev
```

### 4. 访问应用

打开浏览器访问: http://localhost:5173

---

## 项目结构

```
admin/
├── public/                 # 静态资源 (不会被编译)
│   └── favicon.ico
│
├── src/
│   ├── api/               # API 接口
│   │   ├── request.ts     # Axios 封装
│   │   ├── auth.ts        # 认证接口
│   │   ├── user.ts        # 用户接口
│   │   └── ...
│   │
│   ├── assets/            # 静态资源 (会被编译)
│   │   ├── images/
│   │   └── styles/
│   │
│   ├── components/        # 通用组件
│   │   ├── Layout/        # 布局组件
│   │   └── ...
│   │
│   ├── config/            # 配置
│   │   └── env.ts         # 环境配置
│   │
│   ├── hooks/             # 组合式函数
│   │   └── useTable.ts
│   │
│   ├── router/            # 路由配置
│   │   └── index.ts
│   │
│   ├── stores/            # Pinia 状态管理
│   │   ├── user.ts        # 用户状态
│   │   └── ...
│   │
│   ├── types/             # TypeScript 类型定义
│   │   └── ...
│   │
│   ├── utils/             # 工具函数
│   │   └── ...
│   │
│   ├── views/             # 页面组件
│   │   ├── login/         # 登录页
│   │   ├── dashboard/     # 仪表盘
│   │   ├── user/          # 用户管理
│   │   └── ...
│   │
│   ├── App.vue            # 根组件
│   ├── main.ts            # 入口文件
│   └── vite-env.d.ts      # Vite 类型声明
│
├── .env.development       # 开发环境配置
├── .env.production        # 生产环境配置
├── index.html             # HTML 模板
├── package.json           # 项目配置
├── tsconfig.json          # TypeScript 配置
├── vite.config.ts         # Vite 配置
└── README.md              # 项目说明
```

---

## 环境配置

### 配置文件

| 文件 | 说明 | 加载时机 |
|------|------|----------|
| `.env` | 所有环境通用 | 始终加载 |
| `.env.development` | 开发环境 | `npm run dev` |
| `.env.production` | 生产环境 | `npm run build` |
| `.env.local` | 本地覆盖 | 始终加载 (优先级最高) |

### 开发环境配置

`.env.development`:

```bash
# 应用名称
VITE_APP_NAME=IM管理后台(开发)

# API 地址
VITE_API_BASE_URL=http://127.0.0.1:8080

# API 前缀 (管理端使用 /admin)
VITE_API_PREFIX=/admin

# WebSocket 地址
VITE_WS_URL=ws://127.0.0.1:8080/ws

# 调试模式
VITE_DEBUG=true

# 请求超时 (毫秒)
VITE_TIMEOUT=30000

# Mock 数据
VITE_USE_MOCK=false
```

### 生产环境配置

`.env.production`:

```bash
# 应用名称
VITE_APP_NAME=IM管理后台

# API 地址 (修改为实际地址)
VITE_API_BASE_URL=https://api.example.com

# API 前缀
VITE_API_PREFIX=/admin

# WebSocket 地址 (修改为实际地址)
VITE_WS_URL=wss://api.example.com/ws

# 调试模式
VITE_DEBUG=false

# 请求超时 (毫秒)
VITE_TIMEOUT=15000

# Mock 数据
VITE_USE_MOCK=false
```

### 使用环境变量

```typescript
import { envConfig } from '@/config/env'

// 使用配置
console.log(envConfig.appName)      // 应用名称
console.log(envConfig.apiBaseUrl)   // http://127.0.0.1:8080
console.log(envConfig.fullApiUrl)   // http://127.0.0.1:8080/admin
console.log(envConfig.wsUrl)        // ws://127.0.0.1:8080/ws
console.log(envConfig.timeout)      // 30000
console.log(envConfig.debug)        // true

// 环境判断
if (envConfig.isDev) {
  console.log('开发环境')
}

if (envConfig.isProd) {
  console.log('生产环境')
}

// 直接访问 Vite 环境变量
console.log(import.meta.env.VITE_APP_NAME)
console.log(import.meta.env.MODE)  // 'development' 或 'production'
```

### 本地配置覆盖

创建 `.env.local` 文件 (不提交到 Git):

```bash
# 覆盖 API 地址 (连接到本地其他端口的服务)
VITE_API_BASE_URL=http://192.168.1.100:8080
```

---

## 运行应用

### 开发模式

```bash
# 启动开发服务器 (默认端口 5173)
pnpm dev

# 指定端口
pnpm dev --port 3000

# 指定 host (允许局域网访问)
pnpm dev --host 0.0.0.0

# 自动打开浏览器
pnpm dev --open
```

访问地址:
- 本机: http://localhost:5173
- 局域网: http://192.168.x.x:5173

### 类型检查

```bash
# 运行 TypeScript 类型检查
pnpm type-check

# 或
npm run type-check
```

### 代码检查

```bash
# ESLint 检查
pnpm lint

# ESLint 修复
pnpm lint --fix
```

### 代码格式化

```bash
# Prettier 格式化
pnpm format
```

---

## 编译发布

### 构建生产版本

```bash
# 构建
pnpm build

# 或
npm run build

# 构建输出目录: dist/
```

### 预览构建结果

```bash
# 本地预览构建后的文件
pnpm preview

# 访问 http://localhost:4173
```

### 构建分析

```bash
# 安装分析工具
pnpm add -D rollup-plugin-visualizer

# 在 vite.config.ts 中配置
import { visualizer } from 'rollup-plugin-visualizer'

export default defineConfig({
  plugins: [
    vue(),
    visualizer({
      open: true,
      gzipSize: true,
      brotliSize: true,
    }),
  ],
})

# 构建后会自动打开分析报告
pnpm build
```

### 构建输出

```
dist/
├── assets/
│   ├── index-xxx.js       # 主 JS 文件
│   ├── index-xxx.css      # 主 CSS 文件
│   └── vendor-xxx.js      # 第三方库
├── favicon.ico
└── index.html
```

---

## Nginx部署配置

### 基础配置

```nginx
# /etc/nginx/sites-available/im-admin
server {
    listen 80;
    server_name admin.example.com;

    # 项目根目录
    root /var/www/im-admin;
    index index.html;

    # 启用 gzip 压缩
    gzip on;
    gzip_vary on;
    gzip_min_length 1024;
    gzip_proxied any;
    gzip_types text/plain text/css text/javascript application/javascript application/json image/svg+xml;

    # 静态资源缓存
    location ~* \.(js|css|png|jpg|jpeg|gif|ico|svg|woff|woff2|ttf|eot)$ {
        expires 1y;
        add_header Cache-Control "public, immutable";
    }

    # index.html 不缓存 (确保更新及时)
    location = /index.html {
        add_header Cache-Control "no-cache, no-store, must-revalidate";
        add_header Pragma "no-cache";
        add_header Expires "0";
    }

    # Vue Router history 模式支持
    location / {
        try_files $uri $uri/ /index.html;
    }

    # API 代理
    location /admin/ {
        proxy_pass http://127.0.0.1:8080;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;

        # 超时设置
        proxy_connect_timeout 30s;
        proxy_send_timeout 60s;
        proxy_read_timeout 60s;
    }

    # WebSocket 代理
    location /ws {
        proxy_pass http://127.0.0.1:8080;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection "upgrade";
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;

        # WebSocket 超时设置
        proxy_read_timeout 86400s;
        proxy_send_timeout 86400s;
    }

    # 禁止访问隐藏文件
    location ~ /\. {
        deny all;
    }
}
```

### HTTPS 配置

```nginx
# /etc/nginx/sites-available/im-admin-ssl
server {
    listen 80;
    server_name admin.example.com;

    # HTTP 重定向到 HTTPS
    return 301 https://$server_name$request_uri;
}

server {
    listen 443 ssl http2;
    server_name admin.example.com;

    # SSL 证书配置
    ssl_certificate /etc/letsencrypt/live/admin.example.com/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/admin.example.com/privkey.pem;

    # SSL 安全配置
    ssl_protocols TLSv1.2 TLSv1.3;
    ssl_ciphers ECDHE-ECDSA-AES128-GCM-SHA256:ECDHE-RSA-AES128-GCM-SHA256:ECDHE-ECDSA-AES256-GCM-SHA384:ECDHE-RSA-AES256-GCM-SHA384;
    ssl_prefer_server_ciphers off;
    ssl_session_cache shared:SSL:10m;
    ssl_session_timeout 1d;
    ssl_session_tickets off;

    # HSTS
    add_header Strict-Transport-Security "max-age=31536000; includeSubDomains" always;

    # 安全头
    add_header X-Frame-Options "SAMEORIGIN" always;
    add_header X-Content-Type-Options "nosniff" always;
    add_header X-XSS-Protection "1; mode=block" always;

    # 项目根目录
    root /var/www/im-admin;
    index index.html;

    # gzip 压缩
    gzip on;
    gzip_vary on;
    gzip_min_length 1024;
    gzip_proxied any;
    gzip_types text/plain text/css text/javascript application/javascript application/json image/svg+xml;

    # 静态资源缓存
    location ~* \.(js|css|png|jpg|jpeg|gif|ico|svg|woff|woff2|ttf|eot)$ {
        expires 1y;
        add_header Cache-Control "public, immutable";
    }

    location = /index.html {
        add_header Cache-Control "no-cache, no-store, must-revalidate";
    }

    # Vue Router history 模式
    location / {
        try_files $uri $uri/ /index.html;
    }

    # API 代理 (HTTPS)
    location /admin/ {
        proxy_pass http://127.0.0.1:8080;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }

    # WebSocket 代理 (WSS)
    location /ws {
        proxy_pass http://127.0.0.1:8080;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection "upgrade";
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_read_timeout 86400s;
        proxy_send_timeout 86400s;
    }
}
```

### 部署步骤

```bash
# 1. 本地构建
pnpm build

# 2. 上传到服务器
# 方式一：使用 scp
scp -r dist/* user@server:/var/www/im-admin/

# 方式二：使用 rsync (推荐，增量同步)
rsync -avz --delete dist/ user@server:/var/www/im-admin/

# 3. 在服务器上配置 Nginx
sudo nano /etc/nginx/sites-available/im-admin

# 4. 创建符号链接
sudo ln -s /etc/nginx/sites-available/im-admin /etc/nginx/sites-enabled/

# 5. 测试 Nginx 配置
sudo nginx -t

# 6. 重载 Nginx
sudo systemctl reload nginx

# 7. 配置 SSL 证书 (使用 Certbot)
sudo apt install certbot python3-certbot-nginx
sudo certbot --nginx -d admin.example.com
```

### 自动化部署脚本

创建 `deploy.sh`:

```bash
#!/bin/bash

# 配置
SERVER="user@your-server.com"
REMOTE_PATH="/var/www/im-admin"

echo "开始构建..."
pnpm build

if [ $? -ne 0 ]; then
    echo "构建失败!"
    exit 1
fi

echo "上传文件..."
rsync -avz --delete dist/ $SERVER:$REMOTE_PATH/

if [ $? -ne 0 ]; then
    echo "上传失败!"
    exit 1
fi

echo "部署完成!"
```

使用:

```bash
chmod +x deploy.sh
./deploy.sh
```

---

## 开发指南

### 添加新页面

1. 创建页面组件:

```vue
<!-- src/views/example/index.vue -->
<template>
  <div class="example-page">
    <h1>示例页面</h1>
  </div>
</template>

<script setup lang="ts">
// 页面逻辑
</script>

<style scoped>
.example-page {
  padding: 20px;
}
</style>
```

2. 添加路由:

```typescript
// src/router/index.ts
{
  path: '/example',
  name: 'Example',
  component: () => import('@/views/example/index.vue'),
  meta: { title: '示例页面', requiresAuth: true }
}
```

### 添加 API 接口

```typescript
// src/api/example.ts
import { get, post, put, del } from './request'

// 定义类型
interface ExampleItem {
  id: number
  name: string
}

interface ExampleListParams {
  page: number
  page_size: number
  keyword?: string
}

// 获取列表
export function getExampleList(params: ExampleListParams) {
  return get<{ list: ExampleItem[], total: number }>('/example/list', params)
}

// 获取详情
export function getExampleDetail(id: number) {
  return get<ExampleItem>(`/example/${id}`)
}

// 创建
export function createExample(data: Omit<ExampleItem, 'id'>) {
  return post<ExampleItem>('/example', data)
}

// 更新
export function updateExample(id: number, data: Partial<ExampleItem>) {
  return put<ExampleItem>(`/example/${id}`, data)
}

// 删除
export function deleteExample(id: number) {
  return del(`/example/${id}`)
}
```

### 使用 Pinia 状态管理

```typescript
// src/stores/example.ts
import { defineStore } from 'pinia'
import { ref, computed } from 'vue'
import { getExampleList } from '@/api/example'

export const useExampleStore = defineStore('example', () => {
  // 状态
  const list = ref<ExampleItem[]>([])
  const loading = ref(false)

  // 计算属性
  const count = computed(() => list.value.length)

  // 方法
  async function fetchList(params: ExampleListParams) {
    loading.value = true
    try {
      const res = await getExampleList(params)
      list.value = res.data.list
    } finally {
      loading.value = false
    }
  }

  return { list, loading, count, fetchList }
})
```

### 在组件中使用

```vue
<template>
  <div>
    <el-table :data="store.list" v-loading="store.loading">
      <el-table-column prop="id" label="ID" />
      <el-table-column prop="name" label="名称" />
    </el-table>
  </div>
</template>

<script setup lang="ts">
import { onMounted } from 'vue'
import { useExampleStore } from '@/stores/example'

const store = useExampleStore()

onMounted(() => {
  store.fetchList({ page: 1, page_size: 20 })
})
</script>
```

---

## 常见问题

### 1. 依赖安装失败

**问题**：npm/pnpm install 失败

```bash
# 清除缓存
npm cache clean --force
# 或
pnpm store prune

# 删除 node_modules 重新安装
rm -rf node_modules
rm -rf pnpm-lock.yaml  # 或 package-lock.json
pnpm install
```

**问题**：网络问题 (国内用户)

```bash
# 设置镜像
pnpm config set registry https://registry.npmmirror.com

# 或使用 .npmrc 文件
echo "registry=https://registry.npmmirror.com" > .npmrc
```

### 2. TypeScript 类型错误

**问题**：找不到模块

```typescript
// 在 vite-env.d.ts 中添加声明
declare module '*.vue' {
  import type { DefineComponent } from 'vue'
  const component: DefineComponent<{}, {}, any>
  export default component
}
```

**问题**：@ 别名报错

确保 `tsconfig.json` 配置正确:

```json
{
  "compilerOptions": {
    "baseUrl": ".",
    "paths": {
      "@/*": ["src/*"]
    }
  }
}
```

### 3. 热更新不生效

```bash
# 检查 vite.config.ts 配置
export default defineConfig({
  server: {
    watch: {
      usePolling: true  // Windows 环境可能需要
    }
  }
})
```

### 4. 跨域问题 (CORS)

开发环境配置代理 (`vite.config.ts`):

```typescript
export default defineConfig({
  server: {
    proxy: {
      '/admin': {
        target: 'http://127.0.0.1:8080',
        changeOrigin: true,
      },
      '/ws': {
        target: 'ws://127.0.0.1:8080',
        ws: true,
      },
    },
  },
})
```

### 5. 构建后白屏

**问题**：路由问题

确保 Nginx 配置了 history 模式:

```nginx
location / {
    try_files $uri $uri/ /index.html;
}
```

**问题**：资源路径问题

检查 `vite.config.ts`:

```typescript
export default defineConfig({
  base: '/',  // 确保路径正确
})
```

### 6. Element Plus 按需导入

```bash
# 安装自动导入插件
pnpm add -D unplugin-vue-components unplugin-auto-import
```

配置 `vite.config.ts`:

```typescript
import AutoImport from 'unplugin-auto-import/vite'
import Components from 'unplugin-vue-components/vite'
import { ElementPlusResolver } from 'unplugin-vue-components/resolvers'

export default defineConfig({
  plugins: [
    vue(),
    AutoImport({
      resolvers: [ElementPlusResolver()],
    }),
    Components({
      resolvers: [ElementPlusResolver()],
    }),
  ],
})
```

### 7. 图标使用

```bash
# 安装 Element Plus 图标
pnpm add @element-plus/icons-vue
```

使用:

```vue
<template>
  <el-icon><Search /></el-icon>
</template>

<script setup lang="ts">
import { Search } from '@element-plus/icons-vue'
</script>
```

### 8. 环境变量未生效

- 确保变量名以 `VITE_` 开头
- 修改 `.env` 文件后需要重启开发服务器
- 在代码中使用 `import.meta.env.VITE_XXX` 访问

---

## 技术栈说明

| 技术 | 版本 | 说明 |
|------|------|------|
| Vue | 3.x | 前端框架 |
| TypeScript | 5.x | 类型系统 |
| Vite | 5.x | 构建工具 |
| Vue Router | 4.x | 路由管理 |
| Pinia | 2.x | 状态管理 |
| Element Plus | 2.x | UI 组件库 |
| Axios | 1.x | HTTP 客户端 |
