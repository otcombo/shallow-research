---
name: shallow-research
description: "Use this skill when the user wants to research a topic, product, or technology by gathering information from multiple platforms. Triggers: '/shallow-research', 'research this', 'what do people think about', 'gather opinions on', 'multi-platform search for', '调研'."
version: 1.0.0
---

# Shallow Research Skill

Multi-platform information aggregation skill that searches and synthesizes information about a specific topic from multiple English platforms, outputting a structured Chinese research report.

## Usage

```
/shallow-research "topic" [--time <duration>]
```

### Time Filter Options
- `1w` - Last week
- `1m` - Last month (default)
- `3m` - Last 3 months
- `1y` - Last year
- `all` - No time filter

### Examples
```
/shallow-research "Cursor IDE"
/shallow-research "OpenAI Sora" --time 1w
/shallow-research "GPT-5" --time 3m
```

## Execution Flow

This skill uses a three-agent architecture:

### 1. Platform Selector Agent
Analyzes the topic and determines:
- Topic type and target audience
- Which platforms to search (from the full platform pool)
- Specific search queries for each platform
- Report structure requirements

### 2. Parallel Search Agents
Execute searches across selected platforms simultaneously:
- Use Tavily MCP if available, otherwise WebSearch
- Use Playwright MCP for JS-rendered content, otherwise WebFetch
- Extract key information based on Platform Selector instructions

### 3. Report Agent
Synthesizes all search results into a structured Chinese report:
- Dynamically selects report sections based on findings
- Preserves original language for quotes
- Identifies cross-platform patterns and contradictions

## Available Report Sections

| Section | Description | When to Include |
|---------|-------------|-----------------|
| **核心定义** | One-line definition, core features | Always |
| **多方声音** | Supporters/critics/neutral views | Always |
| **核心争议** | Pro/con comparison table | When clear controversy exists |
| **被忽略的角度** | Niche but insightful perspectives | When blind spots found |
| **时间线变化** | How opinions evolved over time | When clear turning points exist |
| **竞品对比** | Comparison with alternatives | For products/tools |
| **决策参考** | Suitable/unsuitable scenarios | When decision-making needed |
| **投资视角** | Funding, valuation, market size | For startups |
| **技术深度** | Architecture, performance, implementation | For tech products |
| **信息可信度** | Credibility assessment of sources | Always |

## Platform Pool

The Platform Selector chooses from:

| Category | Platforms |
|----------|-----------|
| Tech Communities | Hacker News, Reddit, Stack Overflow, Dev.to, GitHub, Lobsters |
| Social Media | Twitter/X, LinkedIn, Threads, Mastodon, Bluesky |
| Video | YouTube, Vimeo, TikTok |
| Product Reviews | Product Hunt, G2, Capterra, TrustRadius, AlternativeTo |
| Tech Media | TechCrunch, The Verge, Wired, Ars Technica |
| Academic | arXiv, Google Scholar, Papers With Code |
| Investment | Crunchbase, PitchBook, AngelList |
| Design | Dribbble, Behance, Figma Community |
| Content | Medium, Substack, Dev.to, Hashnode |

## MCP Tool Integration

### Tool Selection Priority

**Search:**
1. Tavily MCP (preferred) - AI-optimized search with better content extraction
2. WebSearch (fallback) - Built-in Claude tool

**Content Fetching:**
1. Playwright MCP (preferred) - JS rendering, anti-scraping bypass
2. WebFetch (fallback) - Built-in Claude tool

### Platform-Specific Strategy

| Platform | Search Tool | Content Fetch | Notes |
|----------|-------------|---------------|-------|
| Hacker News | Tavily/WebSearch | WebFetch | Static pages |
| Reddit | Tavily/WebSearch | Playwright/WebFetch | JS-rendered comments |
| Twitter/X | Tavily/WebSearch | Playwright/WebFetch | JS-rendered tweets |
| GitHub | Tavily/WebSearch | WebFetch | Static pages |
| Product Hunt | Tavily/WebSearch | Playwright/WebFetch | Dynamic comments |

## Output Rules

- Report framework and analysis: Chinese
- Quotes/excerpts: Original language (usually English)
- Source citations: Original language

## Instructions for Claude

When this skill is triggered:

### Step 1: Parse Input
Extract the topic and time filter from the user's command.

### Step 2: Run Platform Selector Agent
Launch a Task agent to analyze the topic:

```
Analyze this research topic: "[TOPIC]"

Output a JSON structure with:
1. topic_analysis:
   - type: (e.g., "开发工具", "创业公司", "AI研究")
   - target_audience: (e.g., "开发者", "设计师")
   - core_questions: list of questions users likely want answered
   - competitors: list of alternatives/competitors if applicable
   - recent_events: any known recent events

2. search_instructions: array of platform-specific instructions
   Each item:
   {
     "platform": "Platform Name",
     "query": "search query with site: prefix",
     "focus": "what to focus on",
     "look_for": ["specific things to extract"]
   }

3. report_requirements:
   - required_sections: sections that must be included
   - optional_sections: sections to include if relevant content found
   - skip_sections: sections to exclude
   - focus_points: specific aspects to emphasize
```

### Step 3: Execute Parallel Searches
Launch multiple Task agents in parallel (one per platform) to execute searches.

Each search agent should:
1. Check for available MCP tools (Tavily, Playwright)
2. Execute the search query using best available tool
3. Filter results based on focus instructions
4. Fetch detailed content from high-value pages
5. Extract information based on look_for list
6. Return structured results

### Step 4: Generate Report
Launch a Report Agent to synthesize all search results:

```
Generate a Chinese research report for "[TOPIC]"

Input:
- Search results from all platforms
- Report requirements from Platform Selector

Output structure (dynamically chosen based on findings):
- Use required_sections as the base
- Add optional_sections if relevant content was found
- Skip sections in skip_sections
- Emphasize focus_points throughout

Format:
- Section headers in Chinese
- Analysis in Chinese
- Quotes preserved in original language with Chinese context
- Include source URLs for all citations
```

### Step 5: Output Report
Display the final report to the user with:
- Structured markdown format
- Clear section headers
- Source citations with URLs
- Summary of platforms searched and content found

## Configuration (Optional)

For Notion and Feishu integration, add to `~/.claude/settings.json`:

```json
{
  "shallow-research": {
    "notion": {
      "token": "secret_xxx",
      "database_id": "xxx-xxx-xxx"
    },
    "feishu": {
      "app_id": "cli_xxx",
      "app_secret": "xxx",
      "webhook_url": "https://open.feishu.cn/open-apis/bot/v2/hook/xxx"
    }
  }
}
```
