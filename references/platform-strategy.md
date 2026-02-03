# Platform Selection Strategy Reference

This document provides detailed guidance for the Platform Selector Agent on how to choose appropriate platforms for different topic types.

## Platform Pool by Category

### Tech Communities
| Platform | Best For | Search Query Pattern |
|----------|----------|---------------------|
| Hacker News | Tech products, startups, developer tools | `site:news.ycombinator.com [topic]` |
| Reddit | User experiences, opinions, discussions | `site:reddit.com [topic]` |
| Stack Overflow | Technical questions, implementation issues | `site:stackoverflow.com [topic]` |
| Dev.to | Developer tutorials, experiences | `site:dev.to [topic]` |
| GitHub | Open source projects, issues, discussions | `site:github.com [topic]` |
| Lobsters | Curated tech discussions | `site:lobste.rs [topic]` |

### Social Media
| Platform | Best For | Search Query Pattern |
|----------|----------|---------------------|
| Twitter/X | KOL opinions, real-time discussions | `site:twitter.com [topic]` |
| LinkedIn | Professional perspectives, B2B | `site:linkedin.com [topic]` |
| Threads | Emerging discussions | `site:threads.net [topic]` |
| Mastodon | Tech community, FOSS | `site:mastodon.social [topic]` |
| Bluesky | Tech early adopters | `site:bsky.app [topic]` |

### Product Reviews
| Platform | Best For | Search Query Pattern |
|----------|----------|---------------------|
| Product Hunt | New product launches, early feedback | `site:producthunt.com [topic]` |
| G2 | Enterprise software reviews | `site:g2.com [topic]` |
| Capterra | Business software comparisons | `site:capterra.com [topic]` |
| AlternativeTo | Finding alternatives | `site:alternativeto.net [topic]` |

### Tech Media
| Platform | Best For | Search Query Pattern |
|----------|----------|---------------------|
| TechCrunch | Startup news, funding | `site:techcrunch.com [topic]` |
| The Verge | Consumer tech, reviews | `site:theverge.com [topic]` |
| Wired | Tech culture, analysis | `site:wired.com [topic]` |
| Ars Technica | Deep tech analysis | `site:arstechnica.com [topic]` |

### Academic/Research
| Platform | Best For | Search Query Pattern |
|----------|----------|---------------------|
| arXiv | AI/ML papers, research | `site:arxiv.org [topic]` |
| Google Scholar | Academic citations | Scholar-specific search |
| Papers With Code | ML implementations | `site:paperswithcode.com [topic]` |

### Investment/Business
| Platform | Best For | Search Query Pattern |
|----------|----------|---------------------|
| Crunchbase | Funding, company info | `site:crunchbase.com [topic]` |
| AngelList | Startup info | `site:angel.co [topic]` |

### Design
| Platform | Best For | Search Query Pattern |
|----------|----------|---------------------|
| Dribbble | Design tools, UI/UX | `site:dribbble.com [topic]` |
| Behance | Design portfolios | `site:behance.net [topic]` |
| Figma Community | UI components, templates | `site:figma.com [topic]` |

### Video
| Platform | Best For | Search Query Pattern |
|----------|----------|---------------------|
| YouTube | Reviews, tutorials, demos | `site:youtube.com [topic]` |

## Topic Type to Platform Mapping

### Developer Tools / IDE
**Primary:** Hacker News, Reddit (r/programming, r/vscode), GitHub, Twitter
**Secondary:** Dev.to, YouTube, Product Hunt
**Skip:** Dribbble, Investment platforms (unless funding-related)

### AI/ML Products
**Primary:** Twitter, Reddit (r/MachineLearning, r/LocalLLaMA), Hacker News, arXiv
**Secondary:** YouTube, Papers With Code
**Skip:** Design platforms, general consumer review sites

### Consumer Products
**Primary:** Reddit (relevant subs), Twitter, YouTube, Product Hunt
**Secondary:** The Verge, tech media
**Skip:** Academic platforms, B2B review sites

### Startups
**Primary:** Hacker News, Twitter, TechCrunch, Crunchbase
**Secondary:** Reddit, LinkedIn
**Skip:** Consumer review sites

### Design Tools
**Primary:** Dribbble, Behance, Twitter, Reddit (r/UI_Design)
**Secondary:** YouTube, Figma Community
**Skip:** Academic platforms, Investment platforms

### Open Source Projects
**Primary:** GitHub, Hacker News, Reddit
**Secondary:** Twitter, Dev.to
**Skip:** Consumer review sites, Investment platforms

### Games
**Primary:** Reddit (r/gaming, game-specific subs), Steam, YouTube
**Secondary:** Twitter, Metacritic
**Skip:** B2B platforms, Academic platforms

## Subreddit Recommendations

| Topic Type | Recommended Subreddits |
|------------|----------------------|
| Developer Tools | r/programming, r/webdev, r/coding |
| AI/ML | r/MachineLearning, r/artificial, r/LocalLLaMA, r/ChatGPT |
| Design | r/UI_Design, r/userexperience, r/web_design |
| Startups | r/startups, r/entrepreneur |
| Gaming | r/gaming, r/pcgaming, game-specific subs |
| Productivity | r/productivity, r/selfhosted |
| Security | r/netsec, r/cybersecurity |

## Priority Signals by Platform

### Hacker News
- Comments with 50+ points
- Founder/creator responses
- Multiple front-page appearances
- Detailed technical discussions

### Reddit
- High upvote count (relative to subreddit)
- Detailed experience posts
- Official AMAs
- Cross-posted discussions

### Twitter
- Verified accounts
- High engagement (likes, retweets, replies)
- Thread discussions
- Official company accounts

### GitHub
- High-star repositories
- Active issue discussions
- Recent commits/activity
- Detailed README and docs

### Product Hunt
- Hunter reputation
- Vote count and ranking
- Maker responses
- Detailed reviews

## Content Extraction Guidelines

### What to Extract
1. **Factual Information**
   - Official features and specifications
   - Pricing and availability
   - Technical requirements

2. **Opinions and Experiences**
   - User testimonials (positive and negative)
   - Expert reviews
   - Comparison insights

3. **Controversy and Debates**
   - Privacy concerns
   - Pricing disputes
   - Quality issues
   - Competitor comparisons

4. **Trends and Changes**
   - Opinion shifts over time
   - Major updates or pivots
   - Community sentiment changes

### Quality Indicators
- Source credibility (verified accounts, known experts)
- Engagement metrics (upvotes, likes, comments)
- Recency (within specified time range)
- Depth of analysis (detailed vs. superficial)
- Cross-platform consistency (or interesting contradictions)

## MCP Tool Usage

### When to Use Tavily MCP
- Available and configured
- Need AI-optimized search results
- Searching across multiple domains
- Need content summarization

### When to Use Playwright MCP
- JavaScript-rendered content (Twitter, Reddit)
- Need to bypass anti-scraping measures
- Interactive content (expandable threads)
- Dynamic loading content

### When to Use WebFetch (Fallback)
- Static HTML pages (Hacker News, GitHub)
- MCP tools unavailable
- Simple content extraction

### Platform-Specific Tool Recommendations

| Platform | Preferred Search | Preferred Fetch | Notes |
|----------|-----------------|-----------------|-------|
| Hacker News | Tavily/WebSearch | WebFetch | Static HTML |
| Reddit | Tavily/WebSearch | Playwright | JS comments |
| Twitter | Tavily/WebSearch | Playwright | JS threads |
| GitHub | Tavily/WebSearch | WebFetch | Static pages |
| YouTube | Tavily/WebSearch | WebFetch | Metadata only |
| Product Hunt | Tavily/WebSearch | Playwright | Dynamic reviews |
| Dev.to | Tavily/WebSearch | WebFetch | Static articles |
| Medium | Tavily/WebSearch | WebFetch | Static articles |
