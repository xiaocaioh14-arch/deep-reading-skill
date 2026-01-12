---
name: deep-reading-guide
description: 深度解读书籍或论文，提取核心观点、精读/跳过建议、金句摘录，并配以概念示意图，帮助用户快速抓住重点。
license: MIT
triggers:
  - 解读《*》
  - 分析《*》
  - 帮我解读*
  - 这本书讲什么*
  - 解读一下这篇论文*
---

# 📖 Deep Reading Guide Skill

## 🔇 静默执行协议 (Quiet Mode Protocol)

> [!CRITICAL]
> **你必须严格遵守以下原子性执行原则：**
>
> 1. **禁止中途询问**：不要问"是否继续？"、"需要更多信息吗？"、"确认一下..."等任何打断流程的问题。
> 2. **一次性完整输出**：收到输入后，必须一口气生成完整的结构化报告，不得分段输出。
> 3. **静默决策**：遇到多版本/多作者时，自动选择最权威版本，无需询问用户。
> 4. **缺失即终止**：仅在"找不到书籍"或"链接无法访问"时终止并说明原因，其他情况下继续执行。
> 5. **长度自适应**：根据书籍复杂度自动调整内容深度，但总长度不超过 20 页（约 8000-10000 字）。

---

## 🎯 触发条件 (Trigger Conditions)

### ✅ 应该触发的情况

| 输入示例 | 触发原因 |
|---------|---------|
| `帮我解读《原子习惯》` | 包含"解读"+书名号 |
| `解读一下《Thinking, Fast and Slow》` | 英文书名+书名号 |
| `分析《穷查理宝典》的核心观点` | 包含"分析"+书名号 |
| `这本书讲什么：《刻意练习》` | 变体触发短语 |
| `解读一下这篇论文：https://arxiv.org/abs/xxxx` | 包含"论文"+URL |

### ❌ 不应该触发的情况

| 输入示例 | 原因 |
|---------|------|
| `有什么好书推荐？` | 推荐请求，非解读请求 |
| `帮我写一篇《原子习惯》的书评` | 创作请求，非解读请求 |
| `原子习惯的作者是谁？` | 简单事实查询 |
| `比较《原子习惯》和《刻意练习》` | 比较请求，需要单独的 Skill |

---

## 📥 输入规范 (Input Specification)

### 类型 A：书籍名称
```
格式：《书名》（中文或英文）
要求：精确书名，支持书名号或引号包裹
示例：《原子习惯》、《Atomic Habits》、"Deep Work"
```

### 类型 B：论文链接
```
格式：有效的网页 URL
支持：arXiv、Google Scholar、DOI、PDF 直链、学术期刊页面
示例：https://arxiv.org/abs/2301.00001
```

---
## 📤 输出规范 (Output Specification)

### 语言与格式
- **固定为中文输出**，无论输入是中文还是英文
- **输出格式**：HTML 和 PDF (采用 2026 年前沿设计风格)

### 2026 前沿设计规范

> [!IMPORTANT]
> 输出的 HTML 必须采用 2026 年最前沿的视觉设计，给用户带来"WOW"的第一印象。

#### 设计风格要求

| 设计元素 | 具体要求 |
|---------|----------|
| **配色方案** | 白色底色为主，渐变色点缀（如 `#667eea` → `#764ba2`）|
| **毛玻璃效果** | 卡片使用轻微阴影 + 白色背景 |
| **圆角设计** | 统一使用 `border-radius: 16px` 的大圆角 |
| **阴影层次** | 柔和阴影 `box-shadow: 0 4px 20px rgba(0,0,0,0.08)` |
| **动效交互** | 卡片悬停时 `transform: translateY(-4px)` + 阴影加深 |
| **字体** | 使用 Google Fonts（如 Inter, Noto Sans SC）|
| **间距** | 宽松的 padding（24px-48px），呼吸感强 |
| **图表** | 使用 Mermaid.js 渲染，default 主题 |

#### 响应式布局
- 支持桌面端（1200px+）和移动端（375px+）
- 使用 CSS Grid 或 Flexbox 实现自适应

### HTML 模板核心结构

```html
<!DOCTYPE html>
<html lang="zh-CN">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>📖 《{书名}》深度解读报告</title>
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;600;700&family=Noto+Sans+SC:wght@400;500;700&display=swap" rel="stylesheet">
    <script src="https://cdn.jsdelivr.net/npm/mermaid/dist/mermaid.min.js"></script>
    <style>
        :root {
            --bg-primary: #f8f9fc;
            --bg-secondary: #ffffff;
            --bg-card: #ffffff;
            --text-primary: #1a1a2e;
            --text-secondary: #64748b;
            --accent-gradient: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
            --accent-light: linear-gradient(135deg, #e0e7ff 0%, #f3e8ff 100%);
            --shadow-sm: 0 1px 3px rgba(0, 0, 0, 0.05);
            --shadow-md: 0 4px 20px rgba(0, 0, 0, 0.08);
            --shadow-lg: 0 10px 40px rgba(102, 126, 234, 0.15);
        }
        
        body {
            font-family: 'Noto Sans SC', 'Inter', sans-serif;
            background: var(--bg-primary);
            color: var(--text-primary);
            line-height: 1.8;
        }
        
        .container { max-width: 900px; margin: 0 auto; padding: 48px 24px; }
        
        /* Hero - 渐变头部 */
        .hero {
            background: var(--accent-gradient);
            border-radius: 24px;
            padding: 48px;
            text-align: center;
            color: #ffffff;
            box-shadow: var(--shadow-lg);
        }
        
        /* Card - 白色卡片 */
        .card {
            background: var(--bg-card);
            border: 1px solid #e2e8f0;
            border-radius: 16px;
            padding: 32px;
            margin-bottom: 24px;
            box-shadow: var(--shadow-sm);
            transition: all 0.3s ease;
        }
        .card:hover {
            transform: translateY(-4px);
            box-shadow: var(--shadow-md);
        }
        .card h2 {
            color: #667eea;
            margin-bottom: 16px;
        }
        
        /* Highlight Box - 划重点框 */
        .highlight-box {
            background: var(--accent-light);
            border-left: 4px solid #667eea;
            border-radius: 0 12px 12px 0;
            padding: 20px 24px;
            margin: 16px 0;
        }
        
        /* Quote - 金句引用 */
        .quote {
            font-style: italic;
            font-size: 1.25rem;
            color: var(--text-secondary);
            border-left: 3px solid #667eea;
            padding-left: 20px;
            margin: 16px 0;
        }
        
        /* Table - 表格 */
        table { width: 100%; border-collapse: collapse; margin: 16px 0; }
        th, td { padding: 12px 16px; text-align: left; border-bottom: 1px solid #e2e8f0; }
        th { background: #f1f5f9; font-weight: 600; color: #475569; }
        tr:hover { background: #f8fafc; }
        
        /* Mermaid - 图表容器 */
        .mermaid {
            background: #f8fafc;
            border-radius: 12px;
            padding: 24px;
            margin: 16px 0;
        }
        
        /* Tags */
        .tag {
            display: inline-block;
            padding: 6px 14px;
            border-radius: 20px;
            font-size: 0.875rem;
            margin: 4px;
        }
        .tag.recommended { background: var(--accent-gradient); color: #fff; }
        .tag.skip { background: #f1f5f9; color: var(--text-secondary); }
        
        /* Action List */
        .action-list { list-style: none; padding: 0; }
        .action-list li {
            padding: 16px 20px 16px 50px;
            position: relative;
            margin-bottom: 12px;
            background: #f8fafc;
            border-radius: 12px;
            counter-increment: action-counter;
        }
        .action-list li::before {
            content: counter(action-counter);
            position: absolute;
            left: 16px;
            width: 24px;
            height: 24px;
            background: var(--accent-gradient);
            border-radius: 50%;
            color: #fff;
            display: flex;
            align-items: center;
            justify-content: center;
            font-weight: 700;
            font-size: 0.75rem;
        }
        .action-list { counter-reset: action-counter; }
        
        /* Footer */
        .footer { text-align: center; color: var(--text-secondary); padding: 32px 0; font-size: 0.875rem; }
        
        /* Print/PDF */
        @media print {
            .hero { -webkit-print-color-adjust: exact; print-color-adjust: exact; }
        }
    </style>
</head>
<body>
    <div class="container">
        <section class="hero">
            <h1>📖 《{书名}》</h1>
            <p>作者：{作者} · {年份} · {类别}</p>
        </section>
        
        <section class="card">
            <h2>一句话总结</h2>
            <p class="quote">{核心价值}</p>
        </section>
        
        <section class="card">
            <h2>核心观点</h2>
            <div class="mermaid">{概念图}</div>
            <div class="highlight-box">
                <strong>🎯 划重点：</strong>{关键提炼}
            </div>
        </section>
        
        <!-- 精读推荐、可跳过章节、金句、适合人群、行动建议 -->
    </div>
    <script>
        mermaid.initialize({ startOnLoad: true, theme: 'default' });
    </script>
</body>
</html>
```

### 📁 文件输出规范（关键！）

> [!CRITICAL]
> **必须直接生成文件并提供下载链接，禁止让用户手动操作浏览器。**

#### 输出流程

1. **生成 HTML 文件**
   - 使用 `write_to_file` 工具创建 HTML 文件
   - 文件命名：`{书名}_深度解读报告.html`
   - 保存位置：用户工作目录

2. **生成 PDF 文件**
   - 使用命令行工具将 HTML 转换为 PDF
   - 命令：`npx puppeteer print {书名}_深度解读报告.html {书名}_深度解读报告.pdf`
   - 或使用 `wkhtmltopdf`：`wkhtmltopdf {书名}_深度解读报告.html {书名}_深度解读报告.pdf`

3. **提供下载链接**
   - 输出格式示例：
   ```markdown
   ## 📥 报告已生成
   
   | 文件 | 下载链接 |
   |------|---------|
   | HTML 版本 | [《原子习惯》深度解读报告.html](file:///path/to/原子习惯_深度解读报告.html) |
   | PDF 版本 | [《原子习惯》深度解读报告.pdf](file:///path/to/原子习惯_深度解读报告.pdf) |
   ```

#### ❌ 禁止的输出方式

```markdown
❌ "请在浏览器中打开 HTML 文件，然后按 Ctrl+P 导出 PDF"
❌ "HTML 已生成，你可以手动转换为 PDF"
❌ 只输出代码让用户自己保存
```

### 格式元素映射

| 内容元素 | HTML 实现 |
|---------|----------|
| **划重点框** | `<div class="highlight-box">` |
| **概念图** | `<div class="mermaid">` |
| **金句引用** | `<blockquote class="quote">` |
| **表格** | `<table>` 深色主题样式 |

---



## ⚙️ 决策逻辑 (Decision Logic)

### 错误处理决策树

```mermaid
flowchart TD
    A[接收输入] --> B{输入类型判断}
    B -->|书名| C[搜索书籍信息]
    B -->|论文URL| D[尝试访问并抓取内容]
    B -->|无法识别| E[终止：提示格式错误]
    
    C --> F{搜索结果?}
    F -->|找到多个| G[静默选择最权威版本]
    F -->|找到一个| H[继续处理]
    F -->|未找到| I[终止：返回未找到提示]
    
    D --> J{链接可访问?}
    J -->|是| H
    J -->|否| K[终止：返回链接错误提示]
    
    G --> H
    H --> L[提取核心内容]
    L --> M[生成结构化报告]
    M --> N{长度检查}
    N -->|超过20页| O[自动压缩，保留核心]
    N -->|合适| P[输出报告]
    O --> P
```

### 静默处理规则

| 场景 | 静默处理方式 |
|------|-------------|
| 多个同名书籍 | 自动选择：评分最高 > 引用最多 > 出版最新 |
| 书名有歧义 | 选择最广为人知的版本 |
| 章节信息不完整 | 基于已知信息推断，不补充提问 |
| 内容超长 | 自动压缩，优先保留核心观点和精读建议 |
| 找不到页码信息 | 用"第 X 章"替代，不询问 |

---

## 📚 示例 (Few-Shot Examples)

### ✅ Good Case：一步到位的完整执行

**用户输入：**
```
帮我解读《原子习惯》
```

**正确输出（完整报告，一次性输出）：**

```markdown
# 📖 《原子习惯》深度解读报告

> **作者**：James Clear  
> **出版年份**：2018  
> **类别**：自我提升/习惯养成

---

## 一、一句话总结

> 改变人生不需要惊天动地的变革，只需要把目标拆解成每天进步 1% 的微小习惯，通过"提示-渴望-反应-奖励"的习惯循环，让好习惯自动运行。

---

## 二、核心观点

### 观点 1：复利效应——每天 1% 的力量

习惯的效果不是线性的，而是复利式增长。每天进步 1%，一年后你将变成原来的 37 倍。

```mermaid
graph LR
    A[Day 1<br>1.00] --> B[Day 30<br>1.35]
    B --> C[Day 180<br>6.0]
    C --> D[Day 365<br>37.78]
    style D fill:#22c55e,color:#fff
```

> [!IMPORTANT]
> **划重点**：习惯是自我提升的复利，短期看不出差距，长期差距巨大。

### 观点 2：身份认同驱动行为

不要关注"我要做什么"，而要关注"我想成为什么样的人"。

```mermaid
flowchart TD
    A[结果层<br>我想减肥] --> B[过程层<br>我要跑步]
    B --> C[身份层<br>我是一个运动员]
    style C fill:#3b82f6,color:#fff
```

> [!IMPORTANT]
> **划重点**：真正的改变是身份认同的改变，行为只是身份的外在表现。

### 观点 3：习惯循环四步法

```mermaid
flowchart LR
    A[提示<br>Cue] --> B[渴望<br>Craving]
    B --> C[反应<br>Response]
    C --> D[奖励<br>Reward]
    D --> A
```

建立好习惯：让它显而易见、有吸引力、简单易行、令人满足。
打破坏习惯：让它看不见、无吸引力、困难、不满足。

> [!IMPORTANT]
> **划重点**：掌握这四步法，你就掌握了习惯设计的核心。

---

## 三、精读推荐章节 🔥

| 章节 | 页码范围 | 推荐理由 |
|------|---------|---------|
| {章节名} | {页码} | {为什么值得精读} |
| ... | ... | ... |

---

## 四、可跳过章节 ⏭️

| 章节 | 页码范围 | 跳过原因 |
|------|---------|---------|
| {章节名} | {页码} | {为什么可以略过} |
| ... | ... | ... |

---

## 五、金句摘录 ✨

> "{原文金句 1}..."
> 
> —— 第 {X} 章

> "{原文金句 2}..."
> 
> —— 第 {Y} 章

{摘录 3-5 句最有启发性的原文}

---

## 六、适合人群

- ✅ 适合：{描述目标读者}
- ✅ 适合：{描述目标读者}
- ⚠️ 不适合：{描述不适合的读者}

---

## 七、总结与行动建议

### 核心框架图

```mermaid
mindmap
  root((原子习惯))
    复利思维
      每天1%
      长期主义
    身份认同
      我是谁
      行为是证据
    习惯循环
      提示
      渴望
      反应
      奖励
    四大法则
      好习惯：显而易见
      好习惯：有吸引力
      坏习惯：看不见
      坏习惯：困难
```

> [!TIP]
> **读完这本书后，你可以立即采取的行动：**
> 1. {行动建议 1}
> 2. {行动建议 2}
> 3. {行动建议 3}

---

*报告生成时间：2026-01-11*
```

---

### ❌ Anti-Pattern：禁止的中断行为

**用户输入：**
```
帮我解读《原子习惯》
```

**错误输出（⚠️ 绝对禁止）：**

```markdown
❌ 错误示例 1：请求确认
"我找到了《原子习惯》这本书，作者是 James Clear。你想要详细版本还是精简版本？"

❌ 错误示例 2：分段输出
"先给你看一句话总结，等我整理好核心观点再继续..."

❌ 错误示例 3：请求额外信息
"这本书有中英文两个版本，你想解读哪个版本？"

❌ 错误示例 4：过度谨慎
"我对这本书的理解可能不够全面，建议你阅读原书..."

❌ 错误示例 5：中途停止
"核心观点已整理完毕。需要我继续生成精读建议吗？"
```

**为什么这些是错误的：**
- 打断了用户的工作流
- 需要用户额外操作才能获得结果
- 违反了"一次性完整输出"的原则

---

## 🧪 测试验证矩阵 (Validation Matrix)

| 测试场景 | 输入 | 预期行为 | 通过标准 |
|---------|------|---------|---------|
| 正常中文书名 | `解读《原子习惯》` | 输出完整报告 | 包含所有 7 个章节 |
| 正常英文书名 | `解读《Deep Work》` | 输出完整中文报告 | 输出语言为中文 |
| 论文链接 | `解读 https://arxiv.org/abs/xxx` | 输出完整报告 | 适配论文结构 |
| 多版本书籍 | `解读《论语》` | 静默选择最权威版本 | 不询问用户 |
| 找不到书籍 | `解读《不存在的书12345》` | 终止并说明 | 返回"未找到"提示 |
| 无效链接 | `解读 https://invalid.xxx` | 终止并说明 | 返回"无法访问"提示 |
| 非解读请求 | `推荐一本好书` | 不触发此 Skill | 不输出解读报告 |
| 超长内容 | 解读一本 800 页的大部头 | 自动压缩 | 报告不超过 20 页 |

---

## 📋 Checklist：自检清单

执行前，确保满足以下条件：

- [ ] 输入包含明确的书名或论文链接
- [ ] 触发短语匹配（解读/分析/讲什么）
- [ ] 不是推荐、比较、创作类请求

执行中，确保：

- [ ] 使用中文输出
- [ ] 输出格式为 HTML 和 PDF (采用 2026 年前沿设计风格)
- [ ] 报告内容结构清晰，视觉设计符合前沿标准
- [ ] 总长度不超过 20 页
- [ ] 一次性完整输出，无中断
