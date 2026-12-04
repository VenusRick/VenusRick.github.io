---
title: "Research Note Template (Example)"
date: 2026-12-04
category: "Guide"
tags: [Template, Markdown]
summary: "A starter template showing how to organize personal research notes under _notes/ with categories, LaTeX math, tables, and syntax-highlighted code."
---

This sample document lives under `_notes/` to verify page rendering and provide a minimal template for future research notes. Delete this file whenever you no longer need it.

## 1. Adding a New Note

Create any `.md` file inside `_notes/` (subdirectories such as `_notes/papers/example.md` are supported) and add a YAML front matter block at the top:

```yaml
---
title: "Note Title"
date: 2026-12-04
category: "Paper Reading"
tags: [Encrypted Traffic, Survey]
summary: "One-line summary shown on the homepage and archive list."
---
```

Run `git add . && git commit -m "add note" && git push`, and the note appears automatically under **Research Notes** on the homepage and on `/notes/`.

## 2. Math Equations (MathJax)

Inline math: given a packet flow sequence $X = \{x_1, x_2, \dots, x_T\}$, the cross-entropy loss is denoted by $\mathcal{L}_{\text{CE}}$.

Block equation:

$$
\mathcal{L}(\theta) = -\frac{1}{N} \sum_{i=1}^{N} \sum_{c=1}^{C} y_{i,c} \log p_\theta(c \mid x_i)
$$

## 3. Tables and Code Blocks

| Component | Usage | Notes |
| :--- | :--- | :--- |
| Text & Folders | Standard GFM Markdown | Subfolders map directly to URLs |
| Images | Place under `images/notes/` | Reference as `![caption](/images/notes/demo.png)` |
| Equations | MathJax 3 | Supports `$...$` and `$$...$$` |

```python
def summarize_topic(topic: str) -> str:
    return f"Research note on {topic}"
```
