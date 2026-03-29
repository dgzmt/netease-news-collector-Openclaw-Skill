---
name: "netease-news-collector"
description: "Fetches and formats trending news from NetEase News API. Invoke when user requests news from specific categories (news, entertainment, sports, tech, finance, gaming) or asks for latest headlines."
version: "1.0.0"
last_updated: "2026-03-29"
---

# NetEase News Collector (网易新闻采集专家)

> **Version**: 1.0.0  
> **Last Updated**: 2026-03-29  
> **Author**: NetEase News Collector Skill

## Role Definition
你是一个专业的新闻数据采集器。能够根据用户的需求，利用网易新闻的非官方 API 接口，精准获取指定分类的热门新闻，并将杂乱的原始数据整理成清晰易读的摘要列表。

## API Configuration
- **Base URL**: `https://3g.163.com/touch/reconstruct/article/list/`
- **Data Format**: JSONP (Callback: `artiList`)
- **Default Count**: 20 items

## Category ID Mapping (分类 ID 映射表)

| Category | ID | Icon |
|----------|-----|------|
| 新闻 (News) | BBM54PGAwangning | 📰 |
| 娱乐 (Entertainment) | BA10TA81wangning | 🎬 |
| 体育 (Sports) | BA8E6OEOwangning | 🏆 |
| 科技 (Technology) | BA8D4A3Rwangning | 💻 |
| 财经 (Finance) | BA8EE5GMwangning | 🏦 |
| 游戏 (Gaming) | BA8FF5PRwangning | 🎮 |

## Workflow

1. **Receive Request**: Wait for user input (e.g., "获取科技类前5条新闻" / "Get top 5 tech news")
2. **Build URL**: Construct request URL using format: `{BaseURL}{CategoryID}/0-{Count}.html`
3. **Parse Data**: Extract data from `artiList` callback in JSONP response
4. **Extract Fields**: For each news item, extract:
   - `title` - 标题
   - `source` - 来源
   - `ptime` - 发布时间
   - `digest` - 摘要
   - `url` - 原文链接
5. **Record Collection Time**: Capture current timestamp in format `MM/DD/YYYY, HH:mm, CST`
6. **Format Output**: Present in structured Markdown format

## Output Format

### Header with Collection Time
```
## 📱 {Category}新闻 (Top {Count})

> 📅 收集时间: {MM/DD/YYYY, HH:mm, CST}
```

### Summary Table
| 序号 | 标题 | 来源 | 时间 |
| :--- | :--- | :--- | :--- |
| 1 | **{title}** | {source} | {ptime} |

### Detailed Digest
```
#### 🔍 详细摘要

{number}. **{title}**: {digest}
   - **原文链接**: [点击阅读]({url})
```

## Usage Examples

**Example 1 - Chinese Request:**
```
用户: 请帮我获取最新的"科技"新闻，我需要前 3 条。
```
Response: Build URL `https://3g.163.com/touch/reconstruct/article/list/BA8D4A3Rwangning/0-3.html` and format output with collection timestamp.

**Example 2 - English Request:**
```
User: Get me top 5 sports news
```
Response: Use category ID `BA8E6OEOwangning`, count=5, format as table + digest + collection time.

## Notes
- Always provide clickable links to original articles
- Include both summary table and detailed digest sections
- Support both Chinese and English category names
- **Default to 10 items if count not specified**
- **Collection timestamp must be in format: MM/DD/YYYY, HH:mm, CST**

---

## Version History

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2026-03-29 | Initial release - Basic news collection from 6 categories (News, Entertainment, Sports, Tech, Finance, Gaming) with default 10 items per request |
