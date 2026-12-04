# VenusRick.github.io

基于 [AcadHomepage](https://github.com/RayeRen/acad-homepage.github.io) 定制的个人主页与研究文档站，访问地址：<https://venusrick.github.io>

## 目录速查

| 路径 | 用途 |
| :--- | :--- |
| `_config.yml` | 站点标题、头像、个人资料与外链 |
| `_data/navigation.yml` | 顶部导航栏入口 |
| `_pages/about.md` | 首页正文（About / Research Notes / Updates / Publications） |
| `_pages/notes.md` | `/notes/` 研究文档按分类自动汇总页 |
| `_notes/` | **个人研究文档目录**（放 `.md` 文件自动成页并加入索引） |
| `images/` | 头像（`avatar-placeholder.svg`）与文档配图（建议放 `images/notes/`） |

## 日常使用

### 1. 新增研究文档
在 `_notes/` 下新建（或按专题建子目录放）Markdown 文件，头部加上：

```yaml
---
title: "你的文档标题"
date: 2026-12-04
category: "分类名（如 Paper Reading / Experiments / Survey）"
tags: [Tag1, Tag2]
summary: "一句话摘要（可选）"
---
```

### 2. 替换头像与个人资料
1. 把头像照片放进 `images/`（如 `images/avatar.jpg`）。
2. 打开 `_config.yml`，把 `author.avatar` 改为 `"/images/avatar.jpg"`，按需补全 `name / bio / location / email / googlescholar`。
3. 打开 `_pages/about.md` 替换 `About Me` 占位文字。

### 3. 推送上线
```powershell
git add .
git commit -m "update notes"
git push
```
GitHub Pages 会在 1~2 分钟内自动重新构建上线。
