---
name: promote
description: 把 dynamic/ 里随手记的内容"升格"到 static/ 的结构化知识库。流程是：定范围 → 找相似已有知识 → 出整合方案（可多选）→ 用户确认 → 执行 → 出报告。当用户说"promote 这篇"、"整合 xxx 到 static"、"归档今天的笔记"时使用。
---

# promote — 动态笔记归档到静态知识库

## 概念

**promote = 把"零散的当下笔记"升格为"长期保留的结构化知识"**。

vault 约定：
- `dynamic/daily/` —— 随笔/日记，按日期命名（`2026-05-01.md`），frontmatter `subtype: daily`
- `dynamic/notes/` —— 进行中的学习笔记，按主题命名（`xxx学习笔记.md`），长期增改，frontmatter `subtype: note`、`status: in-progress`
- `static/<分类>/<主题>.md` —— 档案柜：按主题组织，frontmatter `type: static`
- promote 不是简单"剪切粘贴"，而是**理解 + 归类 + 轻度重构**

**dynamic 原文件永远保留**（用作时间线溯源），只是内容会被替换为跳转链接。

**两种 dynamic 的 promote 倾向不同**：
- `dynamic/daily/` 通常**段落分散**到多个 static（模式 B 居多）
- `dynamic/notes/` 主题集中、内容已成熟时常**整篇升格**为单个 static 文件（模式 A 居多）；status 为 `in-progress` 的 note 一般不要急着 promote，先问用户是否真的成熟了

## 两种 promote 模式

### A. 整篇升格（whole-file upgrade）
适用：dynamic 整篇都是同一主题、内容已经成熟、且 static 里**没有**强相关已有文件。
做法：
1. 在 `static/<分类>/` 新建一个 static 文件，把 dynamic 内容整理后搬进去
2. dynamic 原文件正文替换为单行 `→ [[新 static 文件名]]`
3. dynamic 的 frontmatter：`promoted: true`，新增字段 `promoted_to: "[[新 static 文件名]]"`

### B. 分段拆分（split & merge）
适用：dynamic 涵盖多个主题，或与 static 已有文件**有重叠/互补**。
做法：
1. 按段落确定每段去向（可能去到多个 static 文件，可能新建，也可能丢弃）
2. 整合到已有 static 文件时**做轻度重构**（见下文）
3. dynamic 中每段被搬走的内容，原地替换为 `→ [[目标]]` 链接（保留段落标题）
4. 全部段落处理完后，dynamic frontmatter `promoted: true`；若仍有段落留着，保持 `false`

**模式 A 还是 B 由"发现阶段"的结果决定，不要预先判断。**

## 何时触发

用户说类似下面的话时：
- "promote `dynamic/xxx.md`"
- "把这篇整合到 static"
- "归档今天的笔记"
- "整理一下 dynamic 里的 xxx"

如果用户只说"promote"没指目标，**分别**列出 `dynamic/daily/` 和 `dynamic/notes/` 下 `promoted: false` 的文件让用户选。

## 工作流（五步，每步等用户确认才进下一步）

### Step 1 — 确定范围（Scope）

1. Read 目标 dynamic 文件全文，先看 frontmatter 判断是 `daily` 还是 `note`
2. 如果是 `note` 且 `status: in-progress`，**主动问用户**："这篇还在 in-progress，确认要 promote 吗？还是只 promote 其中已经成熟的部分？"
3. 跟用户确认：
   - 整个文件 promote，还是只 promote 文件中某些段落？
   - 有没有特别想保留 / 排除的段落？
4. **不要自动决定模式 A 还是 B**，模式由 Step 2 的发现结果决定。

### Step 2 — 发现相似已有知识（Discovery）

1. `ls static/` 列出所有分类
2. 对 dynamic 内容里出现的关键概念，**用 grep 在 `static/` 下搜**（中文关键词 + 英文术语都搜），找出可能相关的已有 static 文件
3. 必要时 Read 相关 static 文件的开头部分，确认相关性
4. 输出"相似知识清单"给用户：

   ```
   发现以下 static 文件与本次 promote 内容相关：
   - static/Java/Java 虚拟机.md   —— 已有"GC"小节，与第 2 段重叠
   - static/数据库与缓存/Redis 持久化.md —— 主题相同，第 4 段是更新补充
   - （未发现与第 3 段"Harness Hook"相关的现有文件）
   ```

5. **停下，等用户确认这个清单是否完整**（用户可能记得某些没被搜到的文件）。

### Step 3 — 出整合方案（Plan，可多选）

基于范围 + 相似清单，**至少给出一个完整方案，必要时给 2-3 个备选**。
方案差异通常体现在：粒度（合并 vs 拆分）、新建 vs 追加、是否对已有 static 重构。

每个方案用下面这个表格描述：

```
## 方案 A：保守追加（不重构现有 static）
| 段落 | 原内容摘要 | 去向 | 操作 | 对 static 的改动 |
|---|---|---|---|---|
| 1 | JVM 内存模型 | static/Java/Java 虚拟机.md | 追加到"内存模型"小节末尾 | 仅追加 |
| 2 | Redis RDB vs AOF | static/数据库与缓存/Redis 持久化.md | 追加为新二级标题"对比" | 仅追加 |
| 3 | Harness Hook 机制 | static/工具与开发/Claude Code Hook.md | **新建文件** | — |
| 4 | 临时吐槽 | （丢弃） | 不 promote | — |

dynamic 原文件结局：模式 B，所有段落原地留链接，promoted: true

## 方案 B：合并重构（推荐，做轻度整理）
| 段落 | 原内容摘要 | 去向 | 操作 | 对 static 的改动 |
|---|---|---|---|---|
| 1+2 | JVM 内存模型 | static/Java/Java 虚拟机.md | 合并到"内存模型"小节，调整小节顺序 | **重构**：把原有"GC Roots"移到"内存模型"之后 |
| ... |

dynamic 原文件结局：模式 B
```

**轻度重构的范围**（很重要，避免越界）：
- ✅ 调整二级/三级标题顺序，让相关内容挨在一起
- ✅ 合并明显重复的句子
- ✅ 给已有内容补一两句过渡，让新追加内容衔接自然
- ❌ 不重写已有内容的核心论述
- ❌ 不删除已有内容（除非和新内容字面重复）
- ❌ 不大规模拆分/合并文件

**停下，等用户选方案**（"用方案 A" / "用 B 但第 3 段改成追加到 xxx" 等）。

### Step 4 — 执行（Execute）

按确认的方案，**严格按表格逐条执行**：

1. 新建 static 文件：套用 `templates/static.md` 结构，frontmatter `category` / `created` / `updated` 填好
2. 追加到已有 static：用 Edit，定位到对应小节
3. 重构已有 static：用 Edit，按方案描述调整
4. 更新被改动 static 文件的 frontmatter `updated` 为今天日期
5. 改 dynamic：
   - 模式 A：正文替换为 `→ [[新文件]]`，frontmatter 加 `promoted_to`
   - 模式 B：每段原地替换为 `→ [[目标]]`（保留段落标题）
6. 设 dynamic frontmatter `promoted: true`（若全部处理完）

### Step 5 — 整合报告（Report）

输出一段简短报告，包含：

```
## promote 完成

源文件：dynamic/xxx.md（模式 B，promoted: true）

新建 static 文件：
- static/工具与开发/Claude Code Hook.md

追加到现有 static 文件：
- static/Java/Java 虚拟机.md（"内存模型"小节 +120 字，updated 已更新）
- static/数据库与缓存/Redis 持久化.md（新增"对比"小节）

重构操作：
- static/Java/Java 虚拟机.md：调整小节顺序，"GC Roots" 移到"内存模型"之后

未 promote 段落：
- 第 4 段（临时吐槽，按用户要求保留在 dynamic）

建议下一步：
- 检查 INDEX.md 是否需要更新（新分类文件不会自动出现在手维护的大纲里）
```

## 重要约束

- **不自动决定方案**：Step 2 的相似清单和 Step 3 的方案必须用户确认。
- **不动 `CS-Notes-master/`**：那是只读的旧仓库。
- **不动 `templates/`、`INDEX.md`、各分类 `_index.md`**：除非用户明确要求；只在 Step 5 报告里**提示**用户可能要更新。
- **dynamic 永不删除**：始终保留作为时间线溯源。
- **新建 static 文件前先 grep 确认无重名**：避免 `Redis 持久化.md` 和 `Redis持久化.md` 这种空格不一致的重复。
- **frontmatter 必须保留**：编辑时不要破坏 `---` 块，只更新字段值。
- **重构有边界**：见 Step 3 的 ✅/❌ 列表。任何超出"轻度"的改动必须在方案里**明确写出**并等用户单独确认。

## 文件命名约定

观察 `static/Java/` 已有：`Java 基础.md`、`Java 容器.md` — 中文 + 半角空格 + 主题词，不带日期。新建文件按各分类目录里现有风格走，不一致时**问用户**。
