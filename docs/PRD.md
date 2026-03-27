# 字解读网站产品需求文档 (PRD)

## 1. 产品概述

### 1.1 产品名称
**字解** (字解读网站)

### 1.2 产品定位
一个专注于汉字深度解读的在线平台，利用 AI 技术为用户提供富有文化内涵的汉字解析，后续扩展支持英文单词解读。

### 1.3 目标用户
- **主要用户**：对中国汉字文化感兴趣的学习者、教育工作者、文字爱好者
- **次要用户**：海外中文学习者、文化研究者
- **潜在用户**：家长（辅导孩子学习汉字）、设计师（寻找文字灵感）

### 1.4 核心价值主张
- **深度**：不仅提供字典式释义，更提供文化内涵和现代应用场景
- **AI 驱动**：利用大语言模型生成个性化、多角度的文字解读
- **视觉呈现**：优美的字形展示和字源演变可视化
- **学习友好**：提供记忆技巧和学习路径建议

---

## 2. 功能需求

### 2.1 核心功能模块

#### 2.1.1 搜索系统

| 功能点 | 优先级 | 描述 |
|--------|--------|------|
| 单字搜索 | P0 | 输入单个汉字，快速查找 |
| 拼音搜索 | P0 | 输入拼音（支持声调/无声调），返回对应汉字 |
| 部首搜索 | P1 | 按部首分类浏览汉字 |
| 笔画搜索 | P1 | 按笔画数筛选汉字 |
| 搜索建议 | P0 | 输入时实时联想提示 |
| 搜索历史 | P1 | 记录用户最近搜索 |
| 热门搜索 | P1 | 展示 trending 汉字 |

**详细需求：**
- 搜索框支持拼音自动转汉字（输入 "hao" 提示 "好、号、浩..."）
- 容错处理：繁体自动转简体、常见错别字纠正
- 搜索响应时间 < 200ms

#### 2.1.2 汉字详情页

| 功能点 | 优先级 | 描述 |
|--------|--------|------|
| 基础信息展示 | P0 | 字形、拼音、部首、笔画、结构 |
| AI 深度解读 | P0 | 字义、文化内涵、使用场景 |
| 组词示例 | P0 | 常用词语、成语 |
| 例句展示 | P0 | 实际使用场景例句 |
| 字源演变 | P1 | 甲骨文→金文→小篆→隶书→楷书 |
| 笔顺动画 | P1 | 汉字书写顺序动画 |
| 同音字 | P2 | 相同读音的不同汉字 |
| 形近字 | P2 | 字形相似的汉字对比 |

**AI 解读内容结构：**
```typescript
interface AIInterpretation {
  basic: {
    literalMeaning: string;      // 字面意思
    extendedMeanings: string[];  // 引申义列表
    emotionalConnotation: string; // 感情色彩
  };
  cultural: {
    origin: string;              // 字源起源
    evolution: string;           // 演变简述
    philosophy: string;          // 哲学内涵
    literature: string[];        // 文学典故
  };
  modern: {
    commonUsage: string[];       // 常用场景
    formalContexts: string[];    // 正式场合
    informalContexts: string[];  // 非正式场合
    avoidContexts: string[];     // 慎用场景
  };
  crossCultural: {
    westernEquivalent: string;   // 西方对应概念
    translationNotes: string;    // 翻译注意点
  };
  learning: {
    difficulty: 'easy' | 'medium' | 'hard';
    prerequisites: string[];     // 先学字
    relatedCharacters: string[]; // 相关字
    memoryTips: string[];        // 记忆技巧
  };
}
```

#### 2.1.3 用户系统

| 功能点 | 优先级 | 描述 |
|--------|--------|------|
| 用户注册/登录 | P1 | 邮箱、手机、第三方登录 |
| 收藏功能 | P1 | 收藏感兴趣的汉字 |
| 学习列表 | P2 | 自定义学习计划 |
| 浏览历史 | P1 | 查看历史记录 |
| 个人设置 | P2 | 偏好设置、账号管理 |

#### 2.1.4 内容发现

| 功能点 | 优先级 | 描述 |
|--------|--------|------|
| 每日一字 | P1 | 每日推荐一个汉字深度解读 |
| 随机发现 | P2 | 随机展示有趣汉字 |
| 主题集合 | P2 | 按主题组织的汉字集合 |
| 难度分级 | P2 | 按难度筛选汉字 |

---

## 3. 非功能需求

### 3.1 性能需求

| 指标 | 目标值 | 说明 |
|------|--------|------|
| 首屏加载时间 | < 1.5s | Lighthouse Performance > 90 |
| 搜索响应时间 | < 200ms | 从输入到结果展示 |
| 页面切换 | < 100ms | 客户端路由切换 |
| AI 解读生成 | < 3s | 首次生成，后续缓存 |
| TTFB | < 100ms | Time To First Byte |
| 并发支持 | 10,000 QPS | 高峰期流量承载 |

### 3.2 可用性需求

| 指标 | 目标值 |
|------|--------|
| 系统可用性 | 99.9% |
| 故障恢复时间 | < 5分钟 |
| 数据备份 | 每日自动备份 |

### 3.3 安全需求

- **HTTPS**：全站强制 HTTPS
- **CORS**：严格的跨域策略
- **Rate Limiting**：API 限流防护
- **输入验证**：防 XSS、SQL 注入
- **AI 内容审核**：敏感内容过滤

### 3.4 SEO 需求

- 每个汉字独立 URL（如 `/zi/好`）
- 生成完整的 meta tags、Open Graph
- 支持搜索引擎爬虫
- 生成 Sitemap
- 结构化数据 (Schema.org)

### 3.5 兼容性需求

| 平台 | 支持版本 |
|------|----------|
| Chrome | 最新 2 个版本 |
| Firefox | 最新 2 个版本 |
| Safari | 最新 2 个版本 |
| Edge | 最新 2 个版本 |
| 移动端 | iOS Safari, Chrome Mobile |

---

## 4. 技术架构

### 4.1 Cloudflare 部署架构

```
┌─────────────────────────────────────────────────────────────┐
│                     Cloudflare 生态                          │
├─────────────────────────────────────────────────────────────┤
│  ┌─────────────────┐  ┌─────────────────┐  ┌───────────────┐ │
│  │  Cloudflare     │  │  Cloudflare     │  │  Cloudflare   │ │
│  │  Pages          │  │  Workers        │  │  AI Gateway   │ │
│  │  (前端)          │  │  (API 服务)      │  │  (AI 路由)     │ │
│  │                 │  │                 │  │               │ │
│  │  • Next.js SSR  │  │  • Hono 框架     │  │  • Claude     │ │
│  │  • SSG 预渲染    │  │  • API 路由      │  │  • DeepSeek   │ │
│  │  • Edge 缓存    │  │  • Edge 计算     │  │  • 负载均衡   │ │
│  └─────────────────┘  └─────────────────┘  └───────────────┘ │
├─────────────────────────────────────────────────────────────┤
│  ┌─────────────────┐  ┌─────────────────┐  ┌───────────────┐ │
│  │  Cloudflare     │  │  Cloudflare     │  │  Cloudflare   │ │
│  │  D1 (SQLite)    │  │  KV (缓存)       │  │  R2 (存储)     │ │
│  │                 │  │                 │  │               │ │
│  │  • 汉字基础数据  │  │  • 搜索结果缓存  │  │  • 字体文件    │ │
│  │  • 用户信息     │  │  • AI 解读缓存   │  │  • 字源图片    │ │
│  │  • 收藏/历史    │  │  • 会话管理      │  │  • 静态资源    │ │
│  └─────────────────┘  └─────────────────┘  └───────────────┘ │
└─────────────────────────────────────────────────────────────┘
```

### 4.2 技术栈选型

| 层级 | 技术 | 说明 |
|------|------|------|
| **前端框架** | Next.js 15 (App Router) | React 框架，支持 SSR/SSG |
| **UI 组件** | shadcn/ui + Tailwind CSS | 无样式依赖的组件库 |
| **字体** | @chinese-fonts | 中文网字计划字体 |
| **后端框架** | Hono | 轻量 Edge 框架，Cloudflare 原生支持 |
| **数据库** | Cloudflare D1 | SQLite，Edge 原生支持 |
| **缓存** | Cloudflare KV | Key-Value 存储，全球分发 |
| **文件存储** | Cloudflare R2 | S3 兼容对象存储 |
| **AI 服务** | Cloudflare AI Gateway | 统一 AI 接口管理 |
| **搜索** | D1 Full-text Search | SQLite FTS 扩展 |

### 4.3 数据存储设计

#### D1 数据库 Schema

```sql
-- 汉字表
CREATE TABLE characters (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    char TEXT UNIQUE NOT NULL,
    pinyin TEXT,                    -- JSON 数组 ["hǎo", "hào"]
    strokes INTEGER,
    radical TEXT,
    structure TEXT,
    unicode TEXT,
    frequency_rank INTEGER,
    ai_interpretation TEXT,         -- JSON 格式
    created_at DATETIME DEFAULT CURRENT_TIMESTAMP
);

-- 字词关系表
CREATE TABLE character_words (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    character_id INTEGER,
    word TEXT,
    pinyin TEXT,
    meaning TEXT,
    example TEXT,
    word_type TEXT,
    FOREIGN KEY (character_id) REFERENCES characters(id)
);

-- 用户表
CREATE TABLE users (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    email TEXT UNIQUE,
    nickname TEXT,
    avatar_url TEXT,
    created_at DATETIME DEFAULT CURRENT_TIMESTAMP
);

-- 收藏表
CREATE TABLE favorites (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    user_id INTEGER,
    character_id INTEGER,
    notes TEXT,
    created_at DATETIME DEFAULT CURRENT_TIMESTAMP,
    UNIQUE(user_id, character_id)
);

-- 搜索历史表
CREATE TABLE search_history (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    user_id INTEGER,
    query TEXT,
    created_at DATETIME DEFAULT CURRENT_TIMESTAMP
);
```

#### KV 缓存策略

| Key 模式 | 用途 | TTL |
|----------|------|-----|
| `char:{char}` | 汉字完整数据 | 24h |
| `search:{query}` | 搜索结果 | 1h |
| `ai:{char}` | AI 解读内容 | 永久 |
| `hot:chars` | 热门汉字 | 10min |
| `daily:{date}` | 每日一字 | 24h |

---

## 5. 页面设计

### 5.1 页面清单

| 页面 | 路径 | 说明 |
|------|------|------|
| 首页 | `/` | 搜索入口、每日一字、热门汉字 |
| 搜索结果 | `/search?q={query}` | 搜索结果列表 |
| 汉字详情 | `/zi/{char}` | 单个汉字完整解读 |
| 部首列表 | `/radicals` | 部首分类浏览 |
| 收藏页 | `/favorites` | 用户收藏列表 |
| 历史页 | `/history` | 搜索历史 |
| 关于页 | `/about` | 项目介绍 |

### 5.2 首页设计要点

- 大型搜索框居中（视觉焦点）
- 背景使用优雅的汉字书法元素
- 展示「每日一字」卡片
- 热门搜索标签云
- 简洁的导航栏

### 5.3 汉字详情页设计要点

- 左侧：大字展示 + 基础信息
- 中部：AI 解读内容（分区块）
- 右侧：字源演变图、组词示例
- 底部：相关推荐

---

## 6. AI 集成策略

### 6.1 AI 使用场景

| 场景 | 模型 | 说明 |
|------|------|------|
| 汉字解读生成 | Claude 3.5 Sonnet | 主要生成模型 |
| 备用解读 | DeepSeek-V3 | 成本更低的备选 |
| 搜索联想 | - | 本地实现，无需 AI |

### 6.2 AI 内容生成策略

1. **预生成**：常用 500 字预先生成 AI 解读
2. **按需生成**：非常用字用户请求时生成并缓存
3. **缓存优先**：已生成内容直接返回，不再调用 AI
4. **降级策略**：AI 失败时展示基础字典信息

### 6.3 Prompt 设计

见技术文档 `docs/AI_PROMPT.md`

---

## 7. 项目规划

### 7.1 开发阶段

| 阶段 | 周期 | 目标 |
|------|------|------|
| **Phase 1: MVP** | 6-8 周 | 核心功能上线，支持 3500 常用字 |
| **Phase 2: 增强** | 4-6 周 | 用户系统、每日一字、字源演变 |
| **Phase 3: 扩展** | 6-8 周 | 英文单词支持 |
| **Phase 4: 高级** | 4-6 周 | 学习路径、社区功能 |

### 7.2 成功指标

| 指标 | MVP 目标 | 6 个月目标 |
|------|----------|-----------|
| 日活用户 (DAU) | 100 | 10,000 |
| 月活用户 (MAU) | 500 | 50,000 |
| 平均停留时间 | 2 分钟 | 5 分钟 |
| 搜索成功率 | 95% | 98% |
| 页面加载时间 | < 1.5s | < 1s |

---

## 8. 风险与应对

| 风险 | 影响 | 概率 | 应对措施 |
|------|------|------|----------|
| AI 成本过高 | 高 | 中 | 缓存策略 +  cheaper 模型降级 |
| 汉字字体版权 | 中 | 低 | 使用开源中文字体 |
| AI 内容不准确 | 高 | 中 | 专家审核 + 用户反馈 |
| 竞品竞争 | 中 | 高 | 差异化 AI 解读 + 用户体验 |
| Cloudflare 限制 | 中 | 低 | 监控用量 + 备用方案 |

---

## 9. 附录

### 9.1 术语表

| 术语 | 说明 |
|------|------|
| 部首 | 汉字的构字部件，用于字典分类 |
| 笔画 | 汉字书写的基本线条单位 |
| 甲骨文 | 商朝刻在龟甲兽骨上的文字 |
| 金文 | 商周时期铸刻在青铜器上的文字 |
| 小篆 | 秦朝统一的标准字体 |

### 9.2 参考资源

- [汉字部首表](https://zh.wikipedia.org/wiki/部首)
- [通用规范汉字表](http://www.gov.cn/zwgk/2013-08/19/content_2469793.htm)
- [Unihan Database](https://www.unicode.org/charts/unihan.html)

---

**文档版本**：v1.0
**创建日期**：2026-03-27
**最后更新**：2026-03-27
**文档状态**：初稿
