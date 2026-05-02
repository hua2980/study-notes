# 学习笔记 Vault

这是一个 [Obsidian](https://obsidian.md) vault。用 Obsidian 打开本目录即可。

## 结构

```
学习笔记/
├── INDEX.md              # 总索引（Dataview 自动汇总）
├── dynamic/              # 动态笔记
│   ├── daily/            #   随笔/日记（按日期命名，用 templates/daily.md）
│   └── notes/            #   进行中的学习笔记（按主题命名，用 templates/note.md）
├── static/               # 静态知识（按主题分类，结构化整理）
│   ├── Java/
│   ├── 数据库与缓存/
│   ├── 分布式与大数据/
│   ├── 计算机网络/
│   ├── 操作系统/
│   ├── 设计模式/
│   ├── 工具与开发/
│   └── 软件工程基础/
└── templates/            # Templater 模板（daily / note / static）
```

## 起步清单（Obsidian 设置）

1. 安装并打开 Obsidian → "Open folder as vault" → 选本目录
2. **Settings → Community plugins → Browse**，安装：
   - **Dataview**（让 `INDEX.md` 的查询块生效）
   - **Templater**（让 `templates/` 里的 `<% %>` 占位符生效）
3. **Settings → Daily notes**：
   - New file location: `dynamic/daily`
   - Date format: `YYYY-MM-DD`
   - Template file location: `templates/daily`
4. **Settings → Templater**：
   - Template folder location: `templates`
   - 新建学习笔记时手动套 `templates/note.md`（Cmd+P → "Templater: Insert template"）

完成后 `Cmd+P` → "Daily note" 就能生成今天的 dynamic 笔记。

## 工作流

- **随手记 / 日记** → 写到当天的 `dynamic/daily/YYYY-MM-DD.md`
- **进行中的学习笔记** → 写到 `dynamic/notes/<主题>.md`，长期增改，逐步成熟
- **整理沉淀（promote）** → 用 Claude Code 的 `/promote` skill：
  - 五步流程：定范围 → 找相似已有知识 → 出整合方案 → 用户确认 → 执行 → 出报告
  - 两种模式：**整篇升格**（dynamic 整体变成新 static 文件）/ **分段拆分**（段落分别去到多个 static）
  - dynamic 原文件**永远保留**作为时间线溯源，被搬走内容原地留 `→ [[目标]]` 链接
- **快速索引** → 打开 `INDEX.md`，看分类目录或 Dataview 自动汇总
- **找旧笔记** → 通过各分类的 `_index.md` 跳到 `CS-Notes-master/notes/` 中的具体文件
