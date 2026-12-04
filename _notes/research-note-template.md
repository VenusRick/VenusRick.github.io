---
title: "研究文档编写模板（示例）"
date: 2026-12-04
category: "Guide"
tags: [Template, Markdown]
summary: "演示如何在 _notes/ 目录下组织个人研究文档，支持分类索引、LaTeX 公式、表格与代码高亮；不需要时可直接删除本文件。"
---

这篇文档放在仓库的 `_notes/` 目录下，用来验证站点渲染并作为你后续写研究文档的最小模板。

## 1. 新增文档方式

在 `_notes/` 下新建任意 `.md` 文件（支持再建子文件夹，如 `_notes/papers/xxx.md`），顶部写上 Front Matter：

```yaml
---
title: "文档标题"
date: 2026-12-04
category: "Paper Reading"
tags: [Encrypted Traffic, Survey]
summary: "一句话概括文档核心内容，会显示在首页和归档列表。"
---
```

保存后执行 `git add . && git commit -m "add note" && git push`，1~2 分钟内就会自动出现在首页的 **Research Notes** 和 `/notes/` 分类目录里。

## 2. 数学公式测试（MathJax）

行内公式示例：给定流序列 $X = \{x_1, x_2, \dots, x_T\}$，交叉熵损失记为 $\mathcal{L}_{\text{CE}}$。

块级公式示例：

$$
\mathcal{L}(\theta) = -\frac{1}{N} \sum_{i=1}^{N} \sum_{c=1}^{C} y_{i,c} \log p_\theta(c \mid x_i)
$$

## 3. 表格与代码测试

| 维度 | 说明 | 备注 |
| :--- | :--- | :--- |
| 文本与目录 | 标准 GFM Markdown | 支持子目录自动映射 URL |
| 图片资源 | 放进 `images/notes/` | 用 `![说明](/images/notes/demo.png)` 引用 |
| 公式渲染 | MathJax 3 | 支持 `$...$` 与 `$$...$$` |

```python
def hello_research(topic: str) -> str:
    return f"Organizing research notes on: {topic}"
```
