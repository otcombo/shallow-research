# Report Template Examples

This document provides example report structures for different topic types.

## Example 1: Developer Tool (Cursor IDE)

```markdown
# Cursor IDE 调研报告

**调研时间**: 2024-01-15
**覆盖平台**: Hacker News, Reddit, Twitter, GitHub
**时间范围**: 最近1个月

---

## 核心定义

Cursor 是一款基于 VSCode 的 AI 代码编辑器，集成了 GPT-4 和 Claude 等大语言模型，提供智能代码补全、代码生成、代码解释等功能。由 Anysphere 公司开发，定位为"AI-first"的开发工具。

## 多方声音

### 支持者观点

> "Cursor has completely changed my workflow. The AI suggestions are actually useful, unlike basic autocomplete."
> — @developer_jane on Twitter (1.2k likes)

- 代码补全质量明显优于 GitHub Copilot
- 上下文理解能力强，能理解整个项目
- 与 VSCode 生态兼容，迁移成本低

### 批评者观点

> "I'm concerned about sending all my code to their servers. For enterprise work, this is a non-starter."
> — HN user 'securityminded' (234 points)

- 代码隐私问题是最大顾虑
- Pro 版定价较高 ($20/月)
- 对大型项目的性能有待提升

### 中立观点

- 适合个人开发者和小团队
- 企业用户需要评估安全合规性
- 作为 VSCode + Copilot 的替代方案值得尝试

## 核心争议

| 争议点 | 支持方观点 | 反对方观点 |
|--------|-----------|-----------|
| 代码隐私 | 公司承诺不训练用户代码 | 数据仍需上传到服务器 |
| 定价策略 | 功能值这个价格 | 比 Copilot 贵且功能重叠 |
| VSCode 兼容性 | 几乎完全兼容 | 部分插件有兼容问题 |

## 竞品对比

| 特性 | Cursor | VSCode + Copilot | Windsurf | Zed |
|------|--------|------------------|----------|-----|
| AI 补全 | ⭐⭐⭐⭐⭐ | ⭐⭐⭐⭐ | ⭐⭐⭐⭐ | ⭐⭐⭐ |
| 上下文理解 | ⭐⭐⭐⭐⭐ | ⭐⭐⭐ | ⭐⭐⭐⭐ | ⭐⭐ |
| 性能 | ⭐⭐⭐ | ⭐⭐⭐⭐ | ⭐⭐⭐⭐ | ⭐⭐⭐⭐⭐ |
| 价格 | $20/月 | $10/月 | $15/月 | 免费 |
| 生态兼容 | VSCode | VSCode | 独立 | 独立 |

## 决策参考

### 适合使用的场景
- 个人开发者或小型团队
- 非敏感代码项目
- 重度依赖 AI 辅助编程
- 已熟悉 VSCode 生态

### 不适合使用的场景
- 严格的数据合规要求
- 企业敏感代码
- 预算有限的团队
- 网络环境不稳定

---

## 信息来源

| 平台 | 来源数 | 主要类型 |
|------|--------|---------|
| Hacker News | 8 | 技术讨论 |
| Reddit | 12 | 用户体验 |
| Twitter | 15 | KOL评价 |
| GitHub | 5 | Issue反馈 |

## 信息可信度评估

- **高可信度**: Hacker News 的技术讨论、GitHub Issues
- **中可信度**: Reddit 用户体验分享、Twitter 开发者评价
- **需验证**: 匿名评论、无详细说明的简短评价

---

*报告生成时间: 2024-01-15 14:30 UTC*
```

## Example 2: Startup (OpenAI)

```markdown
# OpenAI 调研报告

**调研时间**: 2024-01-15
**覆盖平台**: Twitter, Hacker News, Reddit, TechCrunch, Crunchbase
**时间范围**: 最近3个月

---

## 核心定义

OpenAI 是一家人工智能研究公司，成立于2015年，总部位于旧金山。最初为非营利组织，后转型为"有限盈利"公司。核心产品包括 GPT 系列大语言模型、ChatGPT、DALL-E 图像生成模型等。

## 多方声音

### 支持者观点

> "OpenAI has done more to advance AI capabilities in the last 2 years than the entire field did in the previous decade."
> — @AIresearcher (verified, 50k followers)

### 批评者观点

> "The shift from non-profit to 'capped-profit' represents a fundamental betrayal of their original mission."
> — Former board member in NYT interview

### 中立观点

- 技术实力毋庸置疑
- 商业化与安全使命之间存在张力
- 行业影响力巨大，需要更多透明度

## 时间线变化

| 时间 | 事件 | 舆论变化 |
|------|------|---------|
| 2023-11 | Sam Altman 被解雇又回归 | 公司治理问题引发关注 |
| 2023-12 | NYT 版权诉讼 | 训练数据合法性受质疑 |
| 2024-01 | GPT Store 发布 | 商业化步伐加快 |

## 投资视角

| 指标 | 数据 |
|------|------|
| 估值 | ~$90B (2024年1月) |
| 总融资 | ~$11B |
| 主要投资者 | Microsoft ($10B+) |
| 年收入 | ~$1.6B (2023年估计) |
| 员工数 | ~770人 |

## 核心争议

| 争议点 | 正方 | 反方 |
|--------|------|------|
| AI 安全 | 有专门的安全团队 | 快速发布优先于安全 |
| 公司治理 | 已重组董事会 | 结构性问题未解决 |
| 版权问题 | 合理使用原则 | 未经授权使用数据 |

---

## 信息来源

| 平台 | 来源数 | 主要类型 |
|------|--------|---------|
| Twitter | 25 | KOL观点、官方动态 |
| Hacker News | 15 | 技术讨论 |
| TechCrunch | 10 | 新闻报道 |
| Crunchbase | 1 | 投资数据 |

## 信息可信度评估

- **高可信度**: 官方公告、主流媒体报道、Crunchbase 数据
- **中可信度**: 行业专家分析、员工社交媒体发言
- **需验证**: 未具名消息源、传言

---

*报告生成时间: 2024-01-15 14:30 UTC*
```

## Example 3: AI Research Topic (GPT-5 Rumors)

```markdown
# GPT-5 传闻调研报告

**调研时间**: 2024-01-15
**覆盖平台**: Twitter, Reddit r/MachineLearning, Hacker News, arXiv
**时间范围**: 最近1个月

---

## 核心定义

GPT-5 是 OpenAI 下一代大语言模型的代号，目前尚未正式发布。社区对其性能、架构和发布时间存在大量猜测和讨论。

## 多方声音

### 支持者观点（期待派）

> "Based on the trajectory from GPT-3 to GPT-4, GPT-5 could be genuinely transformative for reasoning tasks."
> — @AIexpert (ML researcher, verified)

### 批评者观点（怀疑派）

> "We're hitting diminishing returns on scaling. GPT-5 won't be the leap people expect."
> — r/MachineLearning top comment (800 upvotes)

### 中立观点

- 性能提升不会像 3→4 那样显著
- 可能更侧重于效率和专业化
- 发布时间取决于多种因素

## 被忽略的角度

1. **监管压力**: EU AI Act 可能影响发布策略
2. **竞争格局**: Anthropic、Google 的进展可能迫使提前发布
3. **成本考量**: 训练成本可能影响商业可行性

## 技术深度

### 社区猜测的可能改进方向

| 方向 | 证据/来源 | 可能性 |
|------|----------|--------|
| 更长上下文 | GPT-4 Turbo 已达 128k | 高 |
| 多模态增强 | DALL-E 3、Vision 整合趋势 | 高 |
| 推理能力 | Sam Altman 多次暗示 | 中 |
| 实时学习 | 技术挑战大 | 低 |

---

## 信息来源

| 平台 | 来源数 | 主要类型 |
|------|--------|---------|
| Twitter | 20 | KOL分析、传闻 |
| Reddit | 18 | 社区讨论 |
| Hacker News | 8 | 技术分析 |
| arXiv | 3 | 相关研究 |

## 信息可信度评估

- **高可信度**: OpenAI 官方声明（目前无）
- **中可信度**: 知名 AI 研究者分析
- **低可信度**: 匿名"内部消息"、无依据的时间线预测

⚠️ **注意**: 本报告基于公开传闻和社区讨论，不代表官方信息。

---

*报告生成时间: 2024-01-15 14:30 UTC*
```

## Section Templates

### 核心定义
```markdown
## 核心定义

[一段话描述，包含:]
- 是什么（产品/公司/技术）
- 核心功能/业务
- 创建者/所属公司
- 目标用户/市场定位
```

### 多方声音
```markdown
## 多方声音

### 支持者观点
> "[Original quote]"
> — [Attribution] ([engagement metrics])

[Summary points in Chinese]

### 批评者观点
> "[Original quote]"
> — [Attribution] ([engagement metrics])

[Summary points in Chinese]

### 中立观点
[Balanced perspectives]
```

### 核心争议
```markdown
## 核心争议

| 争议点 | 支持方观点 | 反对方观点 |
|--------|-----------|-----------|
| [Issue 1] | [Pro argument] | [Con argument] |
| [Issue 2] | [Pro argument] | [Con argument] |
```

### 竞品对比
```markdown
## 竞品对比

| 特性 | [Subject] | [Competitor 1] | [Competitor 2] |
|------|-----------|----------------|----------------|
| [Feature 1] | [Rating/Value] | [Rating/Value] | [Rating/Value] |
| [Feature 2] | [Rating/Value] | [Rating/Value] | [Rating/Value] |
```

### 决策参考
```markdown
## 决策参考

### 适合使用的场景
- [Scenario 1]
- [Scenario 2]

### 不适合使用的场景
- [Scenario 1]
- [Scenario 2]
```

### 投资视角
```markdown
## 投资视角

| 指标 | 数据 |
|------|------|
| 估值 | [Value] |
| 总融资 | [Amount] |
| 主要投资者 | [Names] |
| 年收入 | [Revenue] |
```

### 时间线变化
```markdown
## 时间线变化

| 时间 | 事件 | 舆论变化 |
|------|------|---------|
| [Date] | [Event] | [Sentiment shift] |
```

### 信息可信度
```markdown
## 信息可信度评估

- **高可信度**: [Sources]
- **中可信度**: [Sources]
- **需验证**: [Sources]
```
