# 字解读网站技术架构文档

## 1. 架构概览

基于 Cloudflare 生态的全栈无服务器架构，充分利用 Edge 计算能力实现低延迟全球访问。

```
┌─────────────────────────────────────────────────────────────────────┐
│                         用户访问层                                   │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐              │
│  │   Browser    │  │  Mobile Web  │  │    Bot       │              │
│  │  Chrome/etc  │  │  Safari/etc  │  │  Search Engine│              │
│  └──────┬───────┘  └──────┬───────┘  └──────┬───────┘              │
└─────────┼────────────────┼────────────────┼────────────────────────┘
          │                │                │
          ▼                ▼                ▼
┌─────────────────────────────────────────────────────────────────────┐
│                      Cloudflare 边缘网络                             │
│  ┌─────────────────────────────────────────────────────────────┐   │
│  │                    Cloudflare CDN                           │   │
│  │  • 静态资源缓存 (CSS/JS/Font)                                │   │
│  │  • 边缘缓存策略                                             │   │
│  │  • DDoS 防护                                               │   │
│  └─────────────────────────────────────────────────────────────┘   │
└─────────────────────────────────────────────────────────────────────┘
          │
          ▼
┌─────────────────────────────────────────────────────────────────────┐
│                      应用服务层 (Edge)                               │
│                                                                     │
│  ┌─────────────────────┐  ┌─────────────────────┐                  │
│  │   Cloudflare Pages  │  │  Cloudflare Workers │                  │
│  │     (Next.js 15)    │  │    (Hono API)       │                  │
│  │                     │  │                     │                  │
│  │  • SSR/SSG 渲染     │  │  • REST API         │                  │
│  │  • 客户端路由       │  │  • 业务逻辑         │                  │
│  │  • 组件交互         │  │  • 数据聚合         │                  │
│  └─────────────────────┘  └─────────────────────┘                  │
│                                                                     │
│  ┌─────────────────────────────────────────────────────────────┐   │
│  │              Cloudflare AI Gateway                          │   │
│  │  • 统一 AI 接口管理                                          │   │
│  │  • 请求路由 (Claude/DeepSeek)                                │   │
│  │  • 用量监控与限流                                            │   │
│  └─────────────────────────────────────────────────────────────┘   │
└─────────────────────────────────────────────────────────────────────┘
          │
          ▼
┌─────────────────────────────────────────────────────────────────────┐
│                      数据存储层                                      │
│                                                                     │
│  ┌─────────────────┐  ┌─────────────────┐  ┌─────────────────┐    │
│  │  Cloudflare D1  │  │  Cloudflare KV  │  │  Cloudflare R2  │    │
│  │   (SQLite)      │  │  (Key-Value)    │  │  (对象存储)      │    │
│  │                 │  │                 │  │                 │    │
│  │  • 汉字基础数据  │  │  • 搜索结果缓存  │  │  • 字体文件      │    │
│  │  • 用户信息     │  │  • AI 解读缓存   │  │  • 字源图片      │    │
│  │  • 组词/成语    │  │  • 热门汉字      │  │  • 静态资源      │    │
│  │  • FTS 全文搜索 │  │  • Rate Limit   │  │  • 备份数据      │    │
│  └─────────────────┘  └─────────────────┘  └─────────────────┘    │
└─────────────────────────────────────────────────────────────────────┘
```

---

## 2. 技术选型详解

### 2.1 前端技术栈

| 技术 | 版本 | 用途 |
|------|------|------|
| Next.js | 15.x | React 框架，App Router |
| React | 19.x | UI 库 |
| TypeScript | 5.x | 类型系统 |
| Tailwind CSS | 4.x | 原子化 CSS |
| shadcn/ui | latest | 组件库 |
| @chinese-fonts | latest | 中文网字字体 |

### 2.2 后端技术栈

| 技术 | 版本 | 用途 |
|------|------|------|
| Hono | 4.x | Edge 框架 |
| TypeScript | 5.x | 类型系统 |
| Wrangler | 3.x | Cloudflare CLI |

### 2.3 数据存储

| 服务 | 用途 | 选择理由 |
|------|------|----------|
| D1 | 主数据库 | Edge 原生 SQLite，零延迟 |
| KV | 缓存层 | 全球分发，超低延迟 |
| R2 | 对象存储 | S3 兼容，无 egress 费用 |

### 2.4 AI 服务

| 模型 | 用途 | 成本 |
|------|------|------|
| Claude 3.5 Sonnet | 主要生成模型 | $3/1M input, $15/1M output |
| DeepSeek-V3 | 备用模型 | 更低成本 |

---

## 3. 数据模型设计

### 3.1 D1 数据库 Schema

```sql
-- 汉字主表
CREATE TABLE characters (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    char TEXT UNIQUE NOT NULL,              -- 汉字字符
    simplified TEXT,                        -- 简体形式
    traditional TEXT,                       -- 繁体形式
    pinyin TEXT,                            -- JSON 数组 ["hǎo", "hào"]
    strokes INTEGER,                        -- 笔画数
    radical TEXT,                           -- 部首
    radical_strokes INTEGER,                -- 部首笔画数
    structure TEXT,                         -- 结构：左右/上下/独体/包围
    unicode TEXT,                           -- Unicode 编码
    wubi TEXT,                              -- 五笔编码
    frequency_rank INTEGER,                 -- 常用度排名
    ai_interpretation TEXT,                 -- JSON 格式 AI 解读
    is_common BOOLEAN DEFAULT 1,            -- 是否常用字
    created_at DATETIME DEFAULT CURRENT_TIMESTAMP,
    updated_at DATETIME DEFAULT CURRENT_TIMESTAMP
);

-- 字词关系表
CREATE TABLE character_words (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    character_id INTEGER NOT NULL,
    word TEXT NOT NULL,                     -- 词语/成语
    pinyin TEXT,                            -- 拼音
    meaning TEXT,                           -- 释义
    example TEXT,                           -- 例句
    word_type TEXT,                         -- 类型：word/idiom
    frequency INTEGER DEFAULT 0,            -- 使用频率
    FOREIGN KEY (character_id) REFERENCES characters(id)
);

-- 部首表
CREATE TABLE radicals (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    radical TEXT UNIQUE NOT NULL,           -- 部首字符
    name TEXT,                              -- 部首名称
    strokes INTEGER,                        -- 部首笔画
    meaning TEXT,                           -- 含义
    example_chars TEXT                      -- 例字
);

-- 搜索历史表 (匿名)
CREATE TABLE search_history (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    query TEXT NOT NULL,                    -- 搜索内容
    query_type TEXT,                        -- char/pinyin/radical
    ip_hash TEXT,                           -- IP 哈希（隐私保护）
    results_count INTEGER,
    created_at DATETIME DEFAULT CURRENT_TIMESTAMP
);

-- 每日一字表
CREATE TABLE daily_characters (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    character_id INTEGER NOT NULL,
    date TEXT UNIQUE NOT NULL,              -- YYYY-MM-DD
    highlight TEXT,                         -- 推荐理由
    FOREIGN KEY (character_id) REFERENCES characters(id)
);

-- 全文搜索索引
CREATE VIRTUAL TABLE characters_fts USING fts5(
    char,
    pinyin,
    meaning,
    content='characters',
    content_rowid='id'
);

-- 触发器：同步 FTS 索引
CREATE TRIGGER characters_ai AFTER INSERT ON characters BEGIN
    INSERT INTO characters_fts(rowid, char, pinyin, meaning)
    VALUES (new.id, new.char, new.pinyin,
            json_extract(new.ai_interpretation, '$.basic.literalMeaning'));
END;

CREATE TRIGGER characters_au AFTER UPDATE ON characters BEGIN
    UPDATE characters_fts SET
        char = new.char,
        pinyin = new.pinyin,
        meaning = json_extract(new.ai_interpretation, '$.basic.literalMeaning')
    WHERE rowid = new.id;
END;

CREATE TRIGGER characters_ad AFTER DELETE ON characters BEGIN
    DELETE FROM characters_fts WHERE rowid = old.id;
END;
```

### 3.2 KV 缓存设计

| Key 模式 | 值类型 | TTL | 说明 |
|----------|--------|-----|------|
| `char:{char}` | JSON | 24h | 汉字完整数据 |
| `char:{char}:ai` | JSON | 永久 | AI 解读内容 |
| `search:{hash}` | JSON | 1h | 搜索结果 |
| `hot:chars` | JSON | 10min | 热门汉字列表 |
| `daily:{date}` | JSON | 24h | 每日一字 |
| `stats:search:{date}` | Counter | 7d | 搜索统计 |

### 3.3 数据示例

```json
// KV: char:好
{
  "char": "好",
  "pinyin": ["hǎo", "hào"],
  "strokes": 6,
  "radical": "女",
  "structure": "左右",
  "frequencyRank": 125,
  "words": [
    {"word": "友好", "pinyin": "yǒu hǎo", "meaning": "朋友间的和睦"},
    {"word": "好事", "pinyin": "hǎo shì", "meaning": "有益的事情"}
  ],
  "idioms": [
    {"word": "好事多磨", "meaning": "好事情在实现前常遇挫折"}
  ]
}

// KV: char:好:ai
{
  "basic": {
    "literalMeaning": "优点多、令人满意",
    "extendedMeanings": ["友爱、和睦", "完成、完善", "容易"],
    "emotionalConnotation": "积极正面"
  },
  "cultural": {
    "origin": "从女从子，象征生育美好",
    "evolution": "甲骨文 → 金文 → 小篆 → 隶书 → 楷书",
    "philosophy": "体现对和谐美满生活的向往"
  },
  "modern": {
    "commonUsage": ["问候", "评价", "表达赞同"],
    "formalContexts": ["好评", "好事", "良好"],
    "informalContexts": ["好呀", "好嘞", "好家伙"],
    "avoidContexts": ["正式批评时避免使用'不好'"]
  },
  "learning": {
    "difficulty": "easy",
    "prerequisites": [],
    "relatedCharacters": ["女", "子", "如"],
    "memoryTips": ["女子有子即为好", "好字表示美好、善良"]
  },
  "generatedAt": "2026-03-27T10:30:00Z",
  "model": "claude-3-5-sonnet-20241022"
}
```

---

## 4. API 设计

### 4.1 路由结构

```typescript
// worker/src/index.ts
import { Hono } from 'hono'
import { characters } from './routes/characters'
import { search } from './routes/search'
import { daily } from './routes/daily'

const app = new Hono<{ Bindings: Bindings }>()

// 健康检查
app.get('/health', (c) => c.json({ status: 'ok', timestamp: Date.now() }))

// API 路由
app.route('/api/characters', characters)
app.route('/api/search', search)
app.route('/api/daily', daily)

export default app
```

### 4.2 接口详情

#### GET /api/characters/:char
获取汉字详情

**参数**
- `char` - URL 参数，单个汉字

**响应**
```json
{
  "success": true,
  "data": {
    "char": "好",
    "pinyin": ["hǎo", "hào"],
    "strokes": 6,
    "radical": "女",
    "structure": "左右",
    "frequencyRank": 125,
    "hasAIInterpretation": true
  }
}
```

#### GET /api/characters/:char/interpretation
获取 AI 解读（按需生成）

**缓存策略**
1. 检查 KV `char:{char}:ai`，存在则返回
2. 调用 Claude API 生成
3. 存入 KV（永久缓存）
4. 返回结果

**响应**
```json
{
  "success": true,
  "data": {
    "basic": { ... },
    "cultural": { ... },
    "modern": { ... },
    "learning": { ... }
  },
  "cached": false,
  "generatedAt": "2026-03-27T10:30:00Z"
}
```

#### GET /api/search?q={query}
搜索汉字

**参数**
- `q` - 搜索关键词（汉字或拼音）
- `limit` - 返回数量，默认 10

**响应**
```json
{
  "success": true,
  "data": {
    "query": "hao",
    "type": "pinyin",
    "count": 5,
    "results": [
      {
        "char": "好",
        "pinyin": ["hǎo", "hào"],
        "literalMeaning": "优点多、令人满意",
        "strokes": 6,
        "radical": "女"
      }
    ]
  }
}
```

#### GET /api/characters/hot
获取热门汉字

**响应**
```json
{
  "success": true,
  "data": [
    {"char": "爱", "searchCount": 1523},
    {"char": "好", "searchCount": 1289},
    {"char": "中", "searchCount": 1156}
  ]
}
```

#### GET /api/daily
获取每日一字

**响应**
```json
{
  "success": true,
  "data": {
    "date": "2026-03-27",
    "char": "龙",
    "pinyin": ["lóng"],
    "highlight": "中华民族的象征，代表着力量与吉祥",
    "literalMeaning": "传说中的神异动物"
  }
}
```

---

## 5. AI 集成方案

### 5.1 Prompt 设计

```typescript
// prompts/character-interpretation.ts
export const characterInterpretationPrompt = (char: string) => `
你是一位精通汉字文化的学者。请对汉字"${char}"进行深度解读。

请以 JSON 格式输出以下内容：

{
  "basic": {
    "literalMeaning": "字面意思（50字以内）",
    "extendedMeanings": ["引申义1", "引申义2", "引申义3"],
    "emotionalConnotation": "感情色彩描述"
  },
  "cultural": {
    "origin": "字源起源（100字以内）",
    "evolution": "字形演变简述",
    "philosophy": "哲学/文化内涵",
    "literature": ["文学典故1", "文学典故2"]
  },
  "modern": {
    "commonUsage": ["常用场景1", "常用场景2"],
    "formalContexts": ["正式场合用法"],
    "informalContexts": ["非正式场合用法"],
    "avoidContexts": ["慎用场景"]
  },
  "crossCultural": {
    "westernEquivalent": "西方文化中的对应概念",
    "translationNotes": "翻译时的注意点"
  },
  "learning": {
    "difficulty": "easy|medium|hard",
    "prerequisites": ["建议先学的字"],
    "relatedCharacters": ["相关字"],
    "memoryTips": ["记忆技巧"]
  }
}

要求：
1. 内容要准确、有深度，适合普通读者理解
2. 体现汉字文化之美
3. 提供实用的学习建议
4. 总字数控制在800字以内
5. 必须是合法的 JSON 格式
`
```

### 5.2 AI 服务实现

```typescript
// worker/src/services/ai.ts
import { Anthropic } from '@anthropic-ai/sdk'

export class AIService {
  private client: Anthropic

  constructor(apiKey: string) {
    this.client = new Anthropic({ apiKey })
  }

  async generateInterpretation(char: string): Promise<AIInterpretation> {
    const response = await this.client.messages.create({
      model: 'claude-3-5-sonnet-20241022',
      max_tokens: 2000,
      temperature: 0.7,
      messages: [{
        role: 'user',
        content: characterInterpretationPrompt(char)
      }]
    })

    const content = response.content[0].type === 'text'
      ? response.content[0].text
      : ''

    // 解析 JSON
    try {
      const jsonMatch = content.match(/\{[\s\S]*\}/)
      if (jsonMatch) {
        return JSON.parse(jsonMatch[0])
      }
      throw new Error('Invalid JSON response')
    } catch (e) {
      // 降级处理：返回基础信息
      return this.getFallbackInterpretation(char)
    }
  }

  private getFallbackInterpretation(char: string): AIInterpretation {
    return {
      basic: {
        literalMeaning: `${char}字的基本含义`,
        extendedMeanings: ['含义待补充'],
        emotionalConnotation: '中性'
      },
      cultural: {
        origin: '字源信息整理中',
        evolution: '演变历史待补充',
        philosophy: '文化内涵整理中',
        literature: []
      },
      modern: {
        commonUsage: ['日常使用'],
        formalContexts: [],
        informalContexts: [],
        avoidContexts: []
      },
      crossCultural: {
        westernEquivalent: '',
        translationNotes: ''
      },
      learning: {
        difficulty: 'medium',
        prerequisites: [],
        relatedCharacters: [],
        memoryTips: ['多写多记']
      }
    }
  }
}
```

### 5.3 成本优化策略

| 策略 | 实现 | 预期节省 |
|------|------|----------|
| KV 缓存 | 已生成内容永久缓存 | 80% |
| 预生成 | 常用 500 字提前生成 | 20% |
| 批量生成 | 非高峰时段批量处理 | 10% |
| 模型降级 | 失败时使用 DeepSeek | 50% |

---

## 6. 性能优化

### 6.1 缓存策略

```typescript
// worker/src/middleware/cache.ts
import { MiddlewareHandler } from 'hono'

export const cacheMiddleware = (ttl: number): MiddlewareHandler => {
  return async (c, next) => {
    const cacheKey = `cache:${c.req.url}`
    const cached = await c.env.KV.get(cacheKey)

    if (cached) {
      return c.json(JSON.parse(cached))
    }

    await next()

    if (c.res.status === 200) {
      const body = await c.res.clone().json()
      await c.env.KV.put(cacheKey, JSON.stringify(body), {
        expirationTtl: ttl
      })
    }
  }
}
```

### 6.2 数据库优化

```sql
-- 核心索引
CREATE INDEX idx_char_pinyin ON characters(pinyin);
CREATE INDEX idx_char_radical ON characters(radical);
CREATE INDEX idx_char_frequency ON characters(frequency_rank);
CREATE INDEX idx_char_common ON characters(is_common);

-- 字词关联索引
CREATE INDEX idx_word_char ON character_words(character_id);
CREATE INDEX idx_word_type ON character_words(word_type);
```

### 6.3 前端优化

```typescript
// next.config.js
const nextConfig = {
  // SSG 配置
  generateStaticParams: async () => {
    // 预渲染常用 500 字
    const commonChars = await fetchCommonCharacters()
    return commonChars.map(char => ({ char }))
  },

  // 图片优化
  images: {
    domains: ['r2.wordsite.com'],
    formats: ['image/webp', 'image/avif'],
  },

  // 压缩
  compress: true,

  // 实验性功能
  experimental: {
    optimizePackageImports: ['@chinese-fonts'],
  },
}
```

---
## 7. 安全设计

### 7.1 API 安全

| 措施 | 实现 |
|------|------|
| Rate Limiting | Cloudflare Rate Limiting |
| CORS | 严格的白名单策略 |
| 输入验证 | Zod schema validation |
| SQL 注入防护 | 参数化查询 |
| XSS 防护 | 输出转义 |

### 7.2 数据安全

| 措施 | 实现 |
|------|------|
| HTTPS | 强制 HTTPS |
| 数据加密 | D1 自动加密 |
| 隐私保护 | IP 哈希化存储 |
| 访问控制 | R2 私有 bucket |

---

## 8. 监控与日志

### 8.1 监控指标

| 指标 | 工具 | 告警阈值 |
|------|------|----------|
| 错误率 | Cloudflare Analytics | > 1% |
| 响应时间 | Cloudflare Analytics | > 500ms |
| AI 调用成功率 | 自定义 | < 95% |
| 缓存命中率 | KV Analytics | < 80% |

### 8.2 日志配置

```typescript
// worker/src/middleware/logger.ts
export const loggerMiddleware: MiddlewareHandler = async (c, next) => {
  const start = Date.now()

  await next()

  const duration = Date.now() - start

  console.log(JSON.stringify({
    timestamp: new Date().toISOString(),
    method: c.req.method,
    path: c.req.path,
    status: c.res.status,
    duration,
    cf: {
      country: c.req.raw.cf?.country,
      colo: c.req.raw.cf?.colo,
    }
  }))
}
```

---

## 9. 部署配置

### 9.1 Wrangler 配置

```toml
# worker/wrangler.toml
name = "wordsite-api"
main = "src/index.ts"
compatibility_date = "2024-01-01"

# 环境变量
[vars]
ENVIRONMENT = "production"
AI_MODEL = "claude-3-5-sonnet-20241022"

# D1 数据库
[[d1_databases]]
binding = "DB"
database_name = "wordsite-db"
database_id = "your-database-id"

# KV 命名空间
[[kv_namespaces]]
binding = "CACHE"
id = "your-kv-id"

# R2 存储
[[r2_buckets]]
binding = "STORAGE"
bucket_name = "wordsite-storage"

# 密钥
[secrets]
ANTHROPIC_API_KEY = ""
DEEPSEEK_API_KEY = ""
```

### 9.2 GitHub Actions 工作流

```yaml
# .github/workflows/deploy.yml
name: Deploy

on:
  push:
    branches: [main]

jobs:
  deploy:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      - name: Setup Node.js
        uses: actions/setup-node@v4
        with:
          node-version: '20'

      - name: Install dependencies
        run: npm ci

      - name: Run tests
        run: npm test

      - name: Deploy Worker
        run: cd worker && npx wrangler deploy
        env:
          CLOUDFLARE_API_TOKEN: ${{ secrets.CF_API_TOKEN }}

      - name: Deploy Pages
        run: cd apps/web && npx wrangler pages deploy
        env:
          CLOUDFLARE_API_TOKEN: ${{ secrets.CF_API_TOKEN }}
```

---

## 10. 成本估算

### 10.1 Cloudflare 免费额度

| 服务 | 免费额度 | 预估使用 |
|------|----------|----------|
| Workers | 100,000/天 | 50,000/天 |
| KV | 1GB 存储 | 500MB |
| D1 | 5M 行/天 | 1M 行/天 |
| R2 | 10GB/月 | 2GB/月 |

### 10.2 付费估算（月）

| 项目 | 费用 | 说明 |
|------|------|------|
| Workers (Pro) | $5 | 超出免费额度 |
| D1 | $0 | 免费额度内 |
| KV | $0 | 免费额度内 |
| R2 | $0 | 免费额度内 |
| AI API | $50 | 按使用量 |
| **总计** | **~$55** | 1000 日活 |

---

**文档版本**：v1.0
**创建日期**：2026-03-27
**对应 PRD**：v1.0
**对应 MVP**：v1.0
