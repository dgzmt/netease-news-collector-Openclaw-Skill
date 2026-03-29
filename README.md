# 📰 NetEase News Collector Skill

[![Version](https://img.shields.io/badge/version-1.0.0-blue.svg)](https://github.com/yourusername/netease-news-collector)
[![License](https://img.shields.io/badge/license-MIT-green.svg)](LICENSE)

一个通用的 AI 助手 Skill，用于采集网易新闻各分类的热门资讯。兼容 Trae IDE、OpenClaw、VS Code、OpenCode 及其他支持 Skill 协议的代码工具。

## ✨ 功能特性

- 📰 **6大新闻分类**：新闻、娱乐、体育、科技、财经、游戏
- 📊 **结构化输出**：Markdown 表格 + 详细摘要 + 可点击链接
- ⏰ **时间戳记录**：自动记录采集时间 (MM/DD/YYYY, HH:mm, CST)
- 🔗 **原文链接**：提供可直接访问的新闻原文链接
- 🌐 **双语支持**：支持中英文分类名称

## 📁 项目结构

```
.
├── .trae/
│   └── skills/
│       └── netease-news-collector/
│           └── SKILL.md          # Skill 核心定义文件
├── netease_news_sample_20260329.md   # 采集样本文件
├── netease_news_test_20260329.md     # 测试报告文件
└── README.md                     # 本文件
```

## 🚀 使用方法

### 1. 安装 Skill

#### Trae IDE
将 `.trae/skills/netease-news-collector/` 目录复制到您的 Trae 工作区的 `.trae/skills/` 目录下。

#### OpenClaw / VS Code / OpenCode / 其他工具
将 `SKILL.md` 文件内容导入到您的 AI 助手的 Skill 系统中，或按照对应工具的 Skill 配置方式进行安装。

### 2. 使用 Skill

在您的 AI 助手（Trae、OpenClaw、VS Code、OpenCode 等）中直接输入指令，例如：

```
获取科技类新闻
```

或

```
Get me top 5 sports news
```

### 3. 输出格式

Skill 将返回格式化的 Markdown 内容：

```markdown
## 📱 科技新闻 (Top 10)

> 📅 收集时间: 03/29/2026, 19:15, CST

| 序号 | 标题 | 来源 | 时间 |
| :--- | :--- | :--- | :--- |
| 1 | **新闻标题** | 来源 | 2026-03-29 |

#### 🔍 详细摘要
1. **新闻标题**：摘要内容...
   - **原文链接**: [点击阅读](https://...)
```

## 📋 支持的分类

| 分类 | ID | 图标 |
|------|-----|------|
| 新闻 | BBM54PGAwangning | 📰 |
| 娱乐 | BA10TA81wangning | 🎬 |
| 体育 | BA8E6OEOwangning | 🏆 |
| 科技 | BA8D4A3Rwangning | 💻 |
| 财经 | BA8EE5GMwangning | 🏦 |
| 游戏 | BA8FF5PRwangning | 🎮 |

## ⚙️ 配置说明

### API 配置
- **基础地址**: `https://3g.163.com/touch/reconstruct/article/list/`
- **数据格式**: JSONP (Callback: `artiList`)
- **默认数量**: 10 条（当未指定数量时）

### 自定义数量

您可以在请求中指定数量：

```
获取科技类前5条新闻
```

这将构建 URL：`https://3g.163.com/touch/reconstruct/article/list/BA8D4A3Rwangning/0-5.html`

## 📝 版本历史

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2026-03-29 | 初始版本 - 支持6大分类新闻采集，默认10条/请求 |

## 🤝 贡献指南

欢迎提交 Issue 和 Pull Request！

1. Fork 本仓库
2. 创建您的特性分支 (`git checkout -b feature/AmazingFeature`)
3. 提交您的更改 (`git commit -m 'Add some AmazingFeature'`)
4. 推送到分支 (`git push origin feature/AmazingFeature`)
5. 打开一个 Pull Request

## 📄 许可证

本项目采用 MIT 许可证 - 查看 [LICENSE](LICENSE) 文件了解详情。

## 🙏 致谢

- 数据来源：[网易新闻](https://3g.163.com/)
- 开发环境：[Trae IDE](https://www.trae.ai/)

---

<p align="center">Made with ❤️ for news enthusiasts</p>
