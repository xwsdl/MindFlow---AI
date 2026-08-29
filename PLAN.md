# MindFlow (智流) — AI 智能知识库平台

## 项目概述

一个 AI 驱动的个人知识管理平台，用户可以上传文档、笔记，通过 RAG 技术实现基于个人知识库的智能问答。系统能理解文档内容，提供精准回答并标注信息来源。

### 简历定位

> **MindFlow — AI 智能知识库平台**
> 基于 Vue 3 + Nest.js 的前后端分离 AI 全栈应用，采用 RAG（检索增强生成）架构，
> 实现文档上传、向量检索、AI 智能问答。前端使用 Vue 3 + TypeScript + Pinia，
> 后端基于 Nest.js 构建模块化 RESTful API，集成 OpenAI Embeddings + pgvector 实现语义搜索，
> 通过 SSE 实现 AI 流式响应，采用 JWT + Passport 实现认证鉴权。
> 独立完成从架构设计到部署上线的全流程开发。

---

## 技术栈

### 前端 (client/)
| 技术 | 用途 |
|------|------|
| **Vue 3** (Composition API + `<script setup>`) | 前端框架 |
| **TypeScript** | 类型安全 |
| **Vite** | 构建工具 |
| **Vue Router 4** | 路由管理 |
| **Pinia** | 状态管理 |
| **Element Plus** | UI 组件库 |
| **Tailwind CSS** | 原子化样式 |
| **Axios** | HTTP 请求 |
| **markdown-it** | Markdown 渲染 |
| **highlight.js** | 代码高亮 |

### 后端 (server/)
| 技术 | 用途 |
|------|------|
| **Nest.js** | Node.js 后端框架 |
| **TypeScript** | 类型安全 |
| **Prisma ORM** | 数据库 ORM |
| **PostgreSQL 16** | 关系型数据库 |
| **pgvector** | 向量检索扩展 |
| **Passport.js + JWT** | 认证鉴权 |
| **bcrypt** | 密码哈希 |
| **Multer** | 文件上传 |
| **pdf-parse** | PDF 文本提取 |
| **OpenAI SDK** | AI 能力 (Embeddings + Chat) |
| **class-validator** | DTO 参数校验 |
| **Swagger (@nestjs/swagger)** | API 文档 |

### 基础设施
| 技术 | 用途 |
|------|------|
| **Docker + Docker Compose** | 容器化 (PostgreSQL + pgvector) |
| **Nginx** | 反向代理 (生产环境) |

---

## 数据库设计 (Prisma Schema)

```prisma
generator client {
  provider        = "prisma-client-js"
  previewFeatures = ["postgresqlExtensions"]
}

datasource db {
  provider   = "postgresql"
  url        = env("DATABASE_URL")
  extensions = [vector]
}

/// 用户
model User {
  id            String         @id @default(cuid())
  name          String?
  email         String         @unique
  password      String         // bcrypt hash
  avatar        String?
  documents     Document[]
  conversations Conversation[]
  createdAt     DateTime       @default(now())
  updatedAt     DateTime       @updatedAt
}

/// 文档
model Document {
  id        String          @id @default(cuid())
  title     String
  content   String          // 提取后的纯文本
  fileType  String          // pdf | txt | md
  fileName  String          // 原始文件名
  fileSize  Int
  summary   String?         // AI 生成的摘要
  status    DocStatus       @default(PROCESSING)
  userId    String
  user      User            @relation(fields: [userId], references: [id])
  chunks    DocumentChunk[]
  tags      Tag[]
  createdAt DateTime        @default(now())
  updatedAt DateTime        @updatedAt

  @@index([userId])
}

/// 文档分块 (含向量)
model DocumentChunk {
  id         String   @id @default(cuid())
  content    String
  embedding  Unsupported("vector(1536)")?
  chunkIndex Int
  documentId String
  document   Document @relation(fields: [documentId], references: [id], onDelete: Cascade)
  createdAt  DateTime @default(now())

  @@index([documentId])
}

/// 对话
model Conversation {
  id        String    @id @default(cuid())
  title     String?
  userId    String
  user      User      @relation(fields: [userId], references: [id])
  messages  Message[]
  createdAt DateTime  @default(now())
  updatedAt DateTime  @updatedAt

  @@index([userId])
}

/// 消息
model Message {
  id             String       @id @default(cuid())
  content        String
  role           MessageRole
  sources        Json?        // 来源引用
  conversationId String
  conversation   Conversation @relation(fields: [conversationId], references: [id], onDelete: Cascade)
  createdAt      DateTime     @default(now())

  @@index([conversationId])
}

/// 标签
model Tag {
  id        String     @id @default(cuid())
  name      String     @unique
  color     String?
  documents Document[]
}

enum DocStatus {
  PROCESSING
  READY
  ERROR
}

enum MessageRole {
  user
  assistant
  system
}
```

---

## 后端模块架构

```
┌──────────────────────────────────────────────────┐
│                   Nest.js App                     │
│  ┌─────────────────────────────────────────────┐  │
│  │             CommonModule                     │  │
│  │  Guards · Interceptors · Decorators · Filters│  │
│  └─────────────────────────────────────────────┘  │
│  ┌──────────┐ ┌──────────┐ ┌──────────┐ ┌──────┐ │
│  │AuthModule│ │DocModule │ │RAGModule │ │ChatMod│ │
│  │          │ │          │ │          │ │       │ │
│  │ register │ │ CRUD     │ │ chunker  │ │ SSE   │ │
│  │ login    │ │ upload   │ │ embedder │ │ stream│ │
│  │ JWT      │ │ parse    │ │ retriever│ │ cite  │ │
│  │ Passport │ │ search   │ │ pipeline │ │ history│ │
│  └──────────┘ └──────────┘ └──────────┘ └──────┘ │
│  ┌─────────────────────────────────────────────┐  │
│  │            PrismaModule (ORM)                │  │
│  └─────────────────────────────────────────────┘  │
└──────────────────────────────────────────────────┘
         ↕
  PostgreSQL 16 + pgvector
```

---

## 项目目录结构

```
mindflow/
├── client/                          # Vue 3 前端
│   ├── src/
│   │   ├── api/                     # API 请求封装
│   │   │   ├── request.ts           # Axios 实例 + 拦截器
│   │   │   ├── auth.ts
│   │   │   ├── documents.ts
│   │   │   └── chat.ts
│   │   ├── assets/styles/           # 全局样式
│   │   ├── components/
│   │   │   ├── ui/                  # 通用 UI
│   │   │   ├── chat/                # 聊天组件
│   │   │   │   ├── ChatInput.vue
│   │   │   │   ├── ChatMessage.vue
│   │   │   │   ├── ChatPanel.vue
│   │   │   │   └── SourceCitation.vue
│   │   │   ├── documents/           # 文档组件
│   │   │   │   ├── DocumentCard.vue
│   │   │   │   ├── DocumentList.vue
│   │   │   │   ├── UploadDropzone.vue
│   │   │   │   └── DocumentViewer.vue
│   │   │   └── layout/              # 布局
│   │   │       ├── AppSidebar.vue
│   │   │       ├── AppHeader.vue
│   │   │       └── AppLayout.vue
│   │   ├── composables/             # 组合式函数
│   │   │   ├── useAuth.ts
│   │   │   ├── useChat.ts
│   │   │   ├── useDocuments.ts
│   │   │   └── useUpload.ts
│   │   ├── router/index.ts
│   │   ├── stores/                  # Pinia
│   │   │   ├── auth.ts
│   │   │   ├── documents.ts
│   │   │   └── chat.ts
│   │   ├── types/index.ts
│   │   ├── utils/index.ts
│   │   ├── views/                   # 页面
│   │   │   ├── auth/
│   │   │   │   ├── LoginView.vue
│   │   │   │   └── RegisterView.vue
│   │   │   ├── dashboard/
│   │   │   │   └── DashboardView.vue
│   │   │   ├── documents/
│   │   │   │   ├── DocumentsView.vue
│   │   │   │   ├── DocumentDetailView.vue
│   │   │   │   └── UploadView.vue
│   │   │   ├── chat/
│   │   │   │   ├── ChatView.vue
│   │   │   │   └── ChatHistoryView.vue
│   │   │   ├── settings/
│   │   │   │   └── SettingsView.vue
│   │   │   └── LandingView.vue
│   │   ├── App.vue
│   │   └── main.ts
│   ├── index.html
│   ├── package.json
│   ├── vite.config.ts
│   ├── tailwind.config.js
│   └── tsconfig.json
│
├── server/                          # Nest.js 后端
│   ├── prisma/
│   │   ├── schema.prisma
│   │   ├── seed.ts
│   │   └── migrations/
│   ├── src/
│   │   ├── main.ts                  # 入口 (Swagger + CORS + ValidationPipe)
│   │   ├── app.module.ts            # 根模块
│   │   ├── common/
│   │   │   ├── decorators/current-user.decorator.ts
│   │   │   ├── guards/jwt-auth.guard.ts
│   │   │   ├── interceptors/transform.interceptor.ts
│   │   │   └── filters/http-exception.filter.ts
│   │   ├── modules/
│   │   │   ├── prisma/
│   │   │   │   ├── prisma.module.ts
│   │   │   │   └── prisma.service.ts
│   │   │   ├── auth/
│   │   │   │   ├── auth.module.ts
│   │   │   │   ├── auth.controller.ts
│   │   │   │   ├── auth.service.ts
│   │   │   │   ├── strategies/jwt.strategy.ts
│   │   │   │   └── dto/ (login.dto.ts, register.dto.ts)
│   │   │   ├── documents/
│   │   │   │   ├── documents.module.ts
│   │   │   │   ├── documents.controller.ts
│   │   │   │   ├── documents.service.ts
│   │   │   │   └── dto/
│   │   │   ├── rag/
│   │   │   │   ├── rag.module.ts
│   │   │   │   ├── rag.service.ts
│   │   │   │   ├── chunker.service.ts
│   │   │   │   ├── embedder.service.ts
│   │   │   │   └── retriever.service.ts
│   │   │   └── chat/
│   │   │       ├── chat.module.ts
│   │   │       ├── chat.controller.ts
│   │   │       ├── chat.service.ts
│   │   │       └── dto/
│   │   └── config/configuration.ts
│   ├── package.json
│   ├── tsconfig.json
│   ├── nest-cli.json
│   └── Dockerfile
│
├── docker-compose.yml               # 开发环境 (PostgreSQL + pgvector)
├── docker-compose.prod.yml          # 生产环境
├── nginx/nginx.conf                 # Nginx 配置
├── .env.example
└── README.md
```

---

## 实施计划 (3 周)

### 第一周：基础搭建 + 核心 CRUD

**Day 1-2: 项目初始化**
- 创建 client/ (Vue 3 + Vite + TS) 和 server/ (Nest.js) 目录
- 前端安装: tailwindcss, element-plus, vue-router, pinia, axios
- 后端安装: prisma, @nestjs/swagger, passport, class-validator
- Docker Compose 配置 PostgreSQL + pgvector
- 编写 Prisma Schema → `prisma migrate dev`
- 前后端目录结构搭建

**Day 3-4: 认证系统**
- 后端 AuthModule: 注册 (POST /auth/register) / 登录 (POST /auth/login) / 获取用户 (GET /auth/profile)
- JwtStrategy + JwtAuthGuard + CurrentUser Decorator
- 前端 LoginView / RegisterView 页面
- Pinia auth store + Axios 拦截器 (自动附加 Token)
- 路由守卫

**Day 5-7: 文档管理**
- 后端 DocumentsModule: CRUD API + 文件上传 (Multer) + PDF 提取
- 前端 DashboardView: 文档卡片列表 + 搜索 + 分页
- 前端 UploadView: 拖拽上传组件
- 前端 DocumentDetailView: 文档内容查看

### 第二周：AI 能力集成

**Day 8-9: RAG 管道**
- 后端 RAGModule:
  - ChunkerService: 递归字符分块 (chunk 500字, overlap 50字)
  - EmbedderService: OpenAI text-embedding-3-small API
  - RetrieverService: pgvector 余弦相似度检索
  - RagService: Pipeline 编排 (文档上传时自动触发)
- SQL: `CREATE INDEX ON document_chunks USING ivfflat (embedding vector_cosine_ops)`

**Day 10-12: AI 对话**
- 后端 ChatModule:
  - POST /chat/conversations — 创建对话
  - GET /chat/conversations — 对话列表
  - GET /chat/conversations/:id — 对话详情 + 消息
  - SSE /chat/stream?conversationId=xxx — 流式 AI 响应
- RAG 增强: 检索 top-5 相关 chunk → 注入 system prompt → GPT-4o 流式生成
- 来源引用: 返回 [{chunkId, documentTitle, content, similarity}]
- 前端 ChatView: EventSource SSE 接收 + 流式打字 + SourceCitation

**Day 13-14: 文档智能**
- 文档上传后自动 AI 摘要
- Swagger API 文档 (/api/docs)
- 前端知识库统计面板

### 第三周：体验打磨 + 部署

**Day 15-17: UI/UX**
- 暗色/亮色主题 (Element Plus 暗色 + Tailwind dark:)
- 移动端响应式
- 骨架屏加载
- 页面过渡动画
- Toast 通知 + 空状态

**Day 18-19: Landing Page + 文档**
- LandingView 产品介绍页
- README.md (技术说明 + 截图 + 启动指南)

**Day 20-21: 部署**
- 前后端 Dockerfile
- docker-compose.prod.yml + Nginx
- 功能回归测试
- 上线部署

---

## 简历写法

> **MindFlow — AI 智能知识库平台** | 全栈独立开发
> *Vue 3, Nest.js, TypeScript, PostgreSQL, pgvector, OpenAI, Prisma, Docker*
>
> - 前后端分离架构，前端 Vue 3 + Pinia + Element Plus，后端 Nest.js 模块化 API
> - 实现完整 RAG 管道：文档上传 → 分块 → Embedding → pgvector 存储 → 语义检索 → AI 生成
> - SSE 流式 AI 对话，支持多轮上下文与来源引用标注，首 Token 延迟 < 500ms
> - Nest.js 自定义 Guard / Interceptor / Decorator 统一认证鉴权与响应规范
> - Docker Compose 容器化开发与部署，Swagger 自动生成 API 文档
