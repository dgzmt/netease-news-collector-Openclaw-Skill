# 📰 NetEase News Collector Skill

[![Version](https://img.shields.io/badge/version-1.0.0-blue.svg)](https://github.com/dgzmt/netease-news-collector-Openclaw-Skill)
[![License](https://img.shields.io/badge/license-MIT-green.svg)](LICENSE)

A universal AI assistant Skill for collecting trending news from NetEase News across multiple categories. Compatible with Trae IDE, OpenClaw, VS Code, OpenCode, and any other coding tools that support the Skill protocol.

## ✨ Features

- 📰 **6 News Categories**: News, Entertainment, Sports, Technology, Finance, Gaming
- 📊 **Structured Output**: Markdown tables + detailed summaries + clickable links
- ⏰ **Timestamp Tracking**: Auto-records collection time (MM/DD/YYYY, HH:mm, CST)
- 🔗 **Source Links**: Direct links to original news articles
- 🌐 **Bilingual Support**: Supports both Chinese and English category names

## 📁 Project Structure

```
.
├── .trae/
│   └── skills/
│       └── netease-news-collector/
│           └── SKILL.md          # Core Skill definition file
├── netease_news_sample_20260329.md   # Sample output file
├── netease_news_test_20260329.md     # Test report file
├── README.md                     # Chinese documentation
└── README_EN.md                  # English documentation (this file)
```

## 🚀 Usage

### 1. Install the Skill

#### Trae IDE
Copy the `.trae/skills/netease-news-collector/` directory to your Trae workspace's `.trae/skills/` directory.

#### OpenClaw / VS Code / OpenCode / Other Tools
Import the `SKILL.md` file content into your AI assistant's Skill system, or follow the Skill configuration method for your specific tool.

### 2. Use the Skill

Simply type your request in your AI assistant (Trae, OpenClaw, VS Code, OpenCode, etc.), for example:

```
Get me technology news
```

Or in Chinese:

```
获取科技类新闻
```

### 3. Output Format

The Skill returns formatted Markdown content:

```markdown
## 📱 Technology News (Top 10)

> 📅 Collection Time: 03/29/2026, 19:15, CST

| No. | Title | Source | Time |
| :--- | :--- | :--- | :--- |
| 1 | **News Title** | Source | 2026-03-29 |

#### 🔍 Detailed Summary
1. **News Title**: Summary content...
   - **Source Link**: [Read More](https://...)
```

## 📋 Supported Categories

| Category | ID | Icon |
|----------|-----|------|
| News | BBM54PGAwangning | 📰 |
| Entertainment | BA10TA81wangning | 🎬 |
| Sports | BA8E6OEOwangning | 🏆 |
| Technology | BA8D4A3Rwangning | 💻 |
| Finance | BA8EE5GMwangning | 🏦 |
| Gaming | BA8FF5PRwangning | 🎮 |

## ⚙️ Configuration

### API Configuration
- **Base URL**: `https://3g.163.com/touch/reconstruct/article/list/`
- **Data Format**: JSONP (Callback: `artiList`)
- **Default Count**: 10 items (when not specified)

### Custom Count

You can specify the number of news items in your request:

```
Get me top 5 sports news
```

This will construct the URL: `https://3g.163.com/touch/reconstruct/article/list/BA8E6OEOwangning/0-5.html`

## 📝 Version History

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2026-03-29 | Initial release - Support for 6 news categories with default 10 items per request |

## 🤝 Contributing

Contributions are welcome! Please feel free to submit Issues and Pull Requests.

1. Fork this repository
2. Create your feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 🙏 Acknowledgments

- Data Source: [NetEase News](https://3g.163.com/)
- Development Environment: [Trae IDE](https://www.trae.ai/)

---

<p align="center">Made with ❤️ for news enthusiasts</p>
