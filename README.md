# 字解 (WordSite)

AI 驱动的汉字深度解读平台，基于 Cloudflare Edge 架构构建。

## 项目简介

字解是一个专注于汉字文化的在线学习平台，利用 AI 技术为用户提供富有洞察力的汉字解析，包括字义解读、文化内涵、现代应用场景和学习建议。

## 技术架构

- **前端**: Next.js 15 + TypeScript + Tailwind CSS
- **后端**: Cloudflare Workers (Hono)
- **数据库**: Cloudflare D1 (SQLite)
- **缓存**: Cloudflare KV
- **存储**: Cloudflare R2
- **AI**: Claude API / DeepSeek

## 项目结构

```
project/
├── apps/
│   └── web/              # Next.js 前端应用
├── packages/
│   ├── shared-types/     # 共享类型定义
│   └── ui/              # 共享 UI 组件
├── worker/              # Cloudflare Worker API
├── data/                # 数据文件
├── infra/               # 基础设施配置
└── docs/                # 文档
    ├── PRD.md          # 产品需求文档
    ├── MVP.md          # MVP 需求文档
    └── ARCHITECTURE.md # 技术架构文档
```

## 快速开始

### 环境要求
- Node.js 20+
- pnpm (推荐)

### 安装依赖
```bash
pnpm install
```

### 开发模式
```bash
# 前端
cd apps/web && pnpm dev

# Worker API
cd worker && pnpm dev
```

### 部署
```bash
# 部署 Worker
cd worker && wrangler deploy

# 部署前端
cd apps/web && wrangler pages deploy
```

## 文档

- [产品需求文档](./docs/PRD.md)
- [MVP 需求文档](./docs/MVP.md)
- [技术架构文档](./docs/ARCHITECTURE.md)

## 许可证

MIT
