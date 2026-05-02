---
type: index
updated: 2026-05-01
---

# 知识索引

> 这是 vault 的总索引。**Dataview 插件**会把下面的查询块自动渲染成实时表格。
> 没装 Dataview 时下方仅显示原始代码块。

## 静态知识 · 分类总览

| 分类 | 入口 |
| --- | --- |
| Java | [[static/Java/_index]] |
| 数据库与缓存 | [[static/数据库与缓存/_index]] |
| 分布式与大数据 | [[static/分布式与大数据/_index]] |
| 计算机网络 | [[static/计算机网络/_index]] |
| 操作系统 | [[static/操作系统/_index]] |
| 设计模式 | [[static/设计模式/_index]] |
| 工具与开发 | [[static/工具与开发/_index]] |
| 软件工程基础 | [[static/软件工程基础/_index]] |

## 静态知识 · 自动汇总（Dataview）

```dataview
TABLE category, status, updated
FROM "static"
WHERE type = "static"
SORT category ASC, updated DESC
```

## 进行中的学习笔记（dynamic/notes）

```dataview
TABLE status, updated
FROM "dynamic/notes"
WHERE promoted = false
SORT updated DESC
```

## 待整合的随笔（dynamic/daily）

```dataview
LIST
FROM "dynamic/daily"
WHERE promoted = false
SORT date DESC
```

## 最近更新（任意类型）

```dataview
TABLE type, file.mtime AS "修改时间"
FROM "static" OR "dynamic"
SORT file.mtime DESC
LIMIT 15
```

## 说明

- **随笔（daily）**：放在 `dynamic/daily/`，按日期命名（如 `2026-05-01.md`），用 `templates/daily.md`，frontmatter `subtype: daily`、`promoted: false`。
- **学习笔记（note）**：放在 `dynamic/notes/`，按主题命名（如 `Harness Engineering学习笔记.md`），用 `templates/note.md`，长期增改，frontmatter `subtype: note`、`status: in-progress`。
- **静态笔记**：放在 `static/<分类>/`，结构化整理，frontmatter `type: static`。
- **整合流程（promote）**：用 `/promote` skill。dynamic 原文件**永不删除**，被搬走的内容原地留 `→ [[目标]]` 链接。