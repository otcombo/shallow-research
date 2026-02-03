# Shallow Research Skill

A multi-platform information aggregation skill for Claude Code that searches and synthesizes information about a specific topic from multiple English platforms, outputting a structured Chinese research report.

## Features

- **Multi-platform Search**: Aggregates information from Hacker News, Reddit, Twitter, GitHub, YouTube, Product Hunt, TechCrunch, arXiv, and more
- **Three-Agent Architecture**: Platform Selector → Parallel Search Agents → Report Agent
- **Dynamic Report Structure**: Automatically selects relevant sections based on topic type
- **Bilingual Output**: Chinese analysis with original English quotes preserved
- **MCP Integration**: Supports Tavily and Playwright MCP for enhanced search capabilities
- **Time Filtering**: Filter results by time range (1w, 1m, 3m, 1y, all)

## Installation

Copy the `shallow-research` folder to your Claude Code skills directory:

```bash
cp -r shallow-research ~/.claude/skills/
```

## Usage

```bash
/shallow-research "Cursor IDE"
/shallow-research "OpenAI Sora" --time 1w
/shallow-research "GPT-5" --time 3m
```

### Time Filter Options

| Option | Description |
|--------|-------------|
| `1w` | Last week |
| `1m` | Last month (default) |
| `3m` | Last 3 months |
| `1y` | Last year |
| `all` | No time filter |

## Report Sections

The skill dynamically selects from these sections based on topic:

| Section | Chinese | Description |
|---------|---------|-------------|
| Core Definition | 核心定义 | One-line definition and core features |
| Multiple Voices | 多方声音 | Supporters, critics, and neutral views |
| Core Controversy | 核心争议 | Pro/con comparison table |
| Overlooked Angles | 被忽略的角度 | Niche but insightful perspectives |
| Timeline Changes | 时间线变化 | How opinions evolved over time |
| Competitor Comparison | 竞品对比 | Comparison with alternatives |
| Decision Reference | 决策参考 | Suitable/unsuitable scenarios |
| Investment Perspective | 投资视角 | Funding, valuation, market size |
| Technical Depth | 技术深度 | Architecture, performance details |
| Source Credibility | 信息可信度 | Assessment of source reliability |

## Platform Selection

The Platform Selector Agent chooses platforms based on topic type:

| Topic Type | Primary Platforms |
|------------|-------------------|
| Developer Tools | Hacker News, Reddit, GitHub, Twitter |
| AI/ML | Twitter, Reddit r/MachineLearning, arXiv, HN |
| Startups | Hacker News, Twitter, TechCrunch, Crunchbase |
| Design Tools | Dribbble, Behance, Twitter, Reddit |
| Consumer Products | Reddit, Twitter, YouTube, Product Hunt |

## Optional Integrations

### Notion Integration

Save reports to a Notion database. Add to `~/.claude/settings.json`:

```json
{
  "shallow-research": {
    "notion": {
      "token": "secret_xxx",
      "database_id": "xxx-xxx-xxx"
    }
  }
}
```

### Feishu Integration

Receive notifications via Feishu bot. Add to `~/.claude/settings.json`:

```json
{
  "shallow-research": {
    "feishu": {
      "app_id": "cli_xxx",
      "app_secret": "xxx",
      "webhook_url": "https://open.feishu.cn/open-apis/bot/v2/hook/xxx"
    }
  }
}
```

## File Structure

```
shallow-research/
├── SKILL.md                 # Main skill definition
├── README.md                # This file
└── references/
    ├── platform-strategy.md # Platform selection guidance
    ├── execution-guide.md   # Step-by-step execution instructions
    └── report-templates.md  # Example reports and templates
```

## License

MIT
