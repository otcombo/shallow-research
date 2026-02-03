# Execution Guide for Shallow Research

This document provides detailed execution instructions for each phase of the shallow research process.

## Phase 1: Input Parsing

Parse the user's command to extract:
- **Topic**: The subject to research (required)
- **Time Filter**: Duration for time-based filtering (optional, default: 1m)

### Time Filter Mapping
| Input | Search Modifier |
|-------|----------------|
| `1w` | Results from last 7 days |
| `1m` | Results from last 30 days |
| `3m` | Results from last 90 days |
| `1y` | Results from last 365 days |
| `all` | No time restriction |

## Phase 2: Platform Selector Agent

### Agent Prompt Template

```
You are the Platform Selector Agent for a multi-platform research task.

TOPIC: "[TOPIC]"
TIME RANGE: [TIME_FILTER]

Your job is to analyze this topic and produce a comprehensive research plan.

## Analysis Steps

1. **Topic Classification**
   - What type of topic is this? (developer tool, consumer product, startup, AI research, etc.)
   - Who is the target audience?
   - What questions would someone researching this want answered?

2. **Platform Selection**
   - Which platforms are most likely to have relevant discussions?
   - Consider: tech communities, social media, review sites, news sites
   - Select 4-6 platforms based on topic relevance

3. **Search Strategy**
   - What specific queries will find the best content?
   - What aspects should each platform search focus on?
   - What signals indicate high-value content?

4. **Report Structure**
   - Which report sections are essential for this topic?
   - Which sections might be relevant if content is found?
   - Which sections should be skipped?

## Output Format (JSON)

{
  "topic_analysis": {
    "type": "topic type in Chinese",
    "target_audience": "target audience in Chinese",
    "core_questions": ["question 1", "question 2", ...],
    "competitors": ["competitor 1", "competitor 2", ...] or null,
    "recent_events": ["event 1", ...] or null
  },
  "search_instructions": [
    {
      "platform": "Platform Name",
      "query": "site:domain.com search terms",
      "focus": "what to focus on in Chinese",
      "look_for": ["item 1", "item 2", ...],
      "subreddits": ["r/sub1", "r/sub2"] // only for Reddit
    }
  ],
  "report_requirements": {
    "required_sections": ["核心定义", "多方声音", ...],
    "optional_sections": ["核心争议", ...],
    "skip_sections": ["投资视角", ...],
    "focus_points": ["focus point 1", "focus point 2", ...]
  },
  "parallel_config": {
    "max_agents": 5,
    "reason": "explanation for agent count"
  }
}
```

## Phase 3: Parallel Search Agents

Launch search agents in parallel using the Task tool with subagent_type "general-purpose".

### Search Agent Prompt Template

```
You are a Search Agent for platform: [PLATFORM_NAME]

TOPIC: "[TOPIC]"
TIME RANGE: [TIME_FILTER]

SEARCH INSTRUCTIONS:
- Query: [QUERY]
- Focus: [FOCUS]
- Look for: [LOOK_FOR_LIST]
[- Subreddits: [SUBREDDITS]] // if Reddit

## Execution Steps

1. **Search**
   - Execute the search query using WebSearch
   - Filter results to match the time range
   - Identify 5-10 most relevant results

2. **Deep Fetch** (for top 3-5 results)
   - Use WebFetch to get detailed content
   - Extract quotes, statistics, and key points
   - Note engagement metrics if visible

3. **Information Extraction**
   Based on "look_for" list, extract:
   - Factual information
   - User opinions (preserve original language)
   - Engagement signals (upvotes, likes, etc.)
   - Any controversy or debate

## Output Format (JSON)

{
  "platform": "[PLATFORM_NAME]",
  "search_summary": {
    "query_used": "actual query",
    "results_found": number,
    "time_range_applied": "filter description"
  },
  "findings": [
    {
      "source_url": "URL",
      "source_title": "title",
      "source_type": "discussion/article/review/etc",
      "date": "YYYY-MM-DD or approximate",
      "engagement": {
        "metric_name": value
      },
      "key_points": ["point 1", "point 2"],
      "quotes": [
        {
          "text": "original language quote",
          "author": "username or attribution",
          "context": "brief context in Chinese"
        }
      ],
      "sentiment": "positive/negative/neutral/mixed"
    }
  ],
  "platform_summary": {
    "overall_sentiment": "description in Chinese",
    "key_themes": ["theme 1", "theme 2"],
    "notable_voices": ["voice 1", "voice 2"],
    "controversies": ["controversy 1"] or null
  }
}
```

## Phase 4: Report Agent

After all search agents complete, launch the Report Agent.

### Report Agent Prompt Template

```
You are the Report Agent for a multi-platform research synthesis.

TOPIC: "[TOPIC]"

## Input Data

### Platform Selector Requirements
[INSERT REPORT_REQUIREMENTS FROM PHASE 2]

### Search Results
[INSERT ALL SEARCH AGENT OUTPUTS]

## Your Task

Synthesize all search results into a comprehensive Chinese research report.

## Report Guidelines

1. **Language Rules**
   - All section headers and analysis: Chinese
   - All quotes and excerpts: Preserve original language (usually English)
   - Source citations: Original language with Chinese context

2. **Section Selection**
   - Include all "required_sections"
   - Include "optional_sections" only if relevant content was found
   - Skip all "skip_sections"
   - Emphasize all "focus_points" throughout

3. **Content Quality**
   - Cross-reference information across platforms
   - Highlight contradictions or debates
   - Note credibility of sources
   - Include specific quotes to support points

4. **Citation Format**
   - Always include source URL
   - Note the platform and approximate date
   - Indicate engagement metrics when available

## Output Format

# [TOPIC] 调研报告

**调研时间**: [DATE]
**覆盖平台**: [LIST OF PLATFORMS]
**时间范围**: [TIME_FILTER]

---

## 核心定义
[One paragraph definition and core features]

## 多方声音

### 支持者观点
[Positive perspectives with quotes]

### 批评者观点
[Negative perspectives with quotes]

### 中立观点
[Balanced perspectives]

## [OTHER SECTIONS AS DETERMINED BY REQUIREMENTS]

---

## 信息来源

| 平台 | 来源数 | 主要类型 |
|------|--------|---------|
| ... | ... | ... |

## 信息可信度评估
[Assessment of source credibility]

---

*报告生成时间: [TIMESTAMP]*
```

## Phase 5: Output Delivery

### Standard Output (CLI)
Display the complete report in markdown format.

### With Notion Integration (if configured)
1. Create new page in configured database
2. Set properties:
   - Title: `[TOPIC] 浅度调研 - [DATE]`
   - Status: 完成
   - Date: Current date
   - Source count: Number of sources
3. Add report content as page body

### With Feishu Integration (if configured)
1. Send summary card to webhook
2. Include Notion link if available
3. Card format:
```json
{
  "msg_type": "interactive",
  "card": {
    "header": {
      "title": {"content": "🔍 [TOPIC] 调研完成", "tag": "plain_text"}
    },
    "elements": [
      {"tag": "div", "text": {"content": "[SUMMARY]", "tag": "plain_text"}},
      {"tag": "action", "actions": [
        {"tag": "button", "text": {"content": "查看完整报告", "tag": "plain_text"}, "url": "[NOTION_URL]"}
      ]}
    ]
  }
}
```

## Error Handling

### Search Failures
- If a platform search fails, note it in the report
- Continue with other platforms
- Minimum 2 successful platforms required

### Empty Results
- If no results found for a platform, skip it
- If all platforms return empty, report to user

### Time Range Issues
- If time-filtered results are insufficient, expand range
- Note the actual range used in the report
