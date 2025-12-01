# 爬虫项目说明

## 简介

本项目包含多个爬虫脚本，用于抓取 AI 相关网站的最新内容，统一保存到 Excel 文件中。

## 使用方法

### 运行所有爬虫

```bash
cd spiders
python3 main.py
```

### 运行单个爬虫

```bash
python3 reddit_scraper.py      # Reddit
python3 youtube_scraper.py     # YouTube
python3 techcrunch_ai.py       # TechCrunch
# ... 其他脚本类似
```

## 爬虫列表

| 脚本 | 来源 |
|------|------|
| `reddit_scraper.py` | Reddit (MachineLearning, OpenAI, ChatGPT 等) |
| `youtube_scraper.py` | YouTube (Two Minute Papers, Andrej Karpathy 等) |
| `techcrunch_ai.py` | TechCrunch AI |
| `venturebeat_ai.py` | VentureBeat AI |
| `technologyreview_ai.py` | MIT Technology Review |
| `arstechnica_ai.py` | Ars Technica |
| `arxiv_cs_ai.py` | arXiv cs.AI |
| `huggingface_trending.py` | Hugging Face Trending Papers |
| `hn_frontpage.py` | Hacker News |
| `github_trending.py` | GitHub Trending |
| `bensbites_feed.py` | Ben's Bites |
| `news.aibase.cn.py` | AIBase 新闻 |

## 输出格式

所有数据统一保存到 `posts.xlsx`，包含以下字段：

- `title`: 标题（原文）
- `title_zh`: 标题（中文翻译，英文自动翻译）
- `time`: 发布时间（格式：YYYY-MM-DD HH:MM:SS）
- `link`: 文章链接（绝对链接）
- `views`: 浏览量（如有）

## 特性

- ✅ 自动去重：基于链接去重，避免重复数据
- ✅ 自动翻译：英文标题自动翻译为中文
- ✅ 时间标准化：统一时间格式
- ✅ 错误处理：单个爬虫失败不影响其他

## 依赖

```bash
pip install requests beautifulsoup4 pandas openpyxl deep-translator
```

