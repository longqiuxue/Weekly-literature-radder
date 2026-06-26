# Weekly Literature Radder 使用说明

License: MIT

## 这个 Skill 是什么

`Weekly Literature Radder` 是一个用于固定“文献雷达”流程的 Codex Skill。

它的作用是让 Codex 按一套稳定规则，读取你的研究主题、关键词、排除词、目标期刊、种子论文和阅读笔记，定期检索相关新论文，并输出两类文件：

- 文献扫描报告：告诉你本周有哪些论文值得优先读。
- 流程日志：记录检索过程中哪里不顺、哪些来源不好用、下一步怎么优化自动化。

以后更换研究主题时，不需要重写流程。只要替换项目里的主题、关键词和种子文献即可。

## 这个 Skill 解决什么问题

做文献跟踪时，常见问题是：

- 每次检索都要重新说明研究背景。
- 种子论文、已读论文、阅读笔记和草稿分散在不同地方。
- 新论文检索容易只靠关键词，漏掉引用网络里的重要论文。
- Google Scholar、CNKI、万方、维普、出版社页面等来源访问状态不稳定。
- 文献报告和自动化问题混在一起，不方便改进流程。

这个 Skill 把这些流程固定下来，让 Codex 每次都按同一套输入、检索路径、筛选标准和输出格式执行。

## 适合什么时候使用

适合这些场景：

- 你要为一个课题建立每周文献追踪。
- 你要把已有文献雷达迁移到新主题。
- 你要根据新的关键词、种子论文或目标期刊更新检索范围。
- 你要让 Codex 创建或更新每周自动化任务。
- 你要检查文献雷达的报告、日志、去重和来源覆盖是否合理。

不适合这些场景：

- 只想临时问一篇论文是什么。
- 只想整理 Zotero 文献库。
- 只想写正文引用，不需要持续文献监控。

## 项目目录结构

在项目中使用这个 Skill 时，推荐保留下面的结构：

```text
literature_radar/
  README.md
  context.md
  keywords.md
  exclude_terms.md
  venues.md
  seed_papers/
  good_read_papers/
  seed_papers.json
  good_read_papers.json
  seed_papers.ris
  good_read_papers.ris
  read_notes/
  drafts/
  current_manuscript/
literature_reports/
literature_logs/
```

其中最重要的是：

- `context.md`：写研究主题、研究问题、方法、数据、实验、创新点。
- `keywords.md`：写关键词、同义词、中英文检索词、组合查询。
- `exclude_terms.md`：写不想要的主题、方向、论文类型。
- `venues.md`：写目标期刊、会议、数据库和检索来源。
- `seed_papers/`：放种子论文，一篇论文一个 Zotero CSL JSON 文件。
- `good_read_papers/`：放已经读过并觉得有价值的论文，也是一篇一个 JSON。
- `read_notes/`：放已有阅读笔记或从其他工具导出的笔记。
- `drafts/` 和 `current_manuscript/`：放草稿或正文快照，只供 Codex 判断相关性和去重。

## Zotero 文献怎么放

推荐从 Zotero 导出 **CSL JSON**。

日常工作流建议：

1. 在 Zotero 里遇到一篇核心种子论文。
2. 导出这篇论文的 CSL JSON。
3. 把导出的 JSON 放进：

```text
literature_radar/seed_papers/
```

如果是已经读过并觉得好的论文，放进：

```text
literature_radar/good_read_papers/
```

每个 JSON 文件可以是单篇 CSL JSON object，也可以是只包含一篇论文的 CSL JSON array。文件名只方便人看，Codex 去重时会优先看 DOI、URL、标题、作者、年份、期刊会议和 Zotero 元数据。

不建议使用 BibTeX。当前流程默认不读取 `.bib` 作为文献雷达输入。

## 如何调用

在 Codex 里可以这样说：

```text
Use $weekly-literature-radder to set up a weekly literature radar for this project.
```

更换主题时可以这样说：

```text
Use $weekly-literature-radder to adapt this project to a new topic: 古籍 OCR 与知识图谱构建。
```

更新关键词时可以这样说：

```text
Use $weekly-literature-radder to update the keywords and exclude terms for my literature radar.
```

创建自动化时可以这样说：

```text
Use $weekly-literature-radder to create a weekly Codex automation that scans new literature every Friday.
```

## 每周检索会做什么

默认每周运行时，Codex 会：

1. 读取 `literature_radar/` 中的上下文。
2. 读取 `seed_papers/` 和 `good_read_papers/` 中的 Zotero JSON。
3. 检索最近 7 天的新论文。
4. 补查最近 6 个月可能漏掉的高相关论文。
5. 如果是每月第一周，则补查最近 12 个月。
6. 尽量覆盖关键词检索、前向引用、后向引用、共享参考文献和语义相似论文。
7. 根据相关性、证据价值、创新性风险和实验可用性排序。
8. 写出文献报告和流程日志。

## 默认检索来源

常规来源包括：

- Google Scholar
- arXiv
- Semantic Scholar
- Zenodo
- Academia.edu
- NCPSSD 期刊索引
- Digital Humanities Quarterly
- 出版社页面和 DOI 页面

海外数据库和出版社平台包括：

- Web of Science
- Scopus
- JSTOR
- Project MUSE
- Oxford Academic
- Cambridge Core
- Brill

月度或补漏来源包括：

- Digital Scholarship in the Humanities
- CNKI / 中国知网
- 万方数据
- 维普中文期刊服务平台

如果某个来源有登录限制、付费墙、机构访问限制、验证码、反爬限制或只能看到元数据，Codex 应在报告或流程日志中说明，不会绕过限制。

## 输出文件

每次运行会生成两个文件。

文献报告：

```text
literature_reports/YYYY-MM-DD_literature_scan.md
```

流程日志：

```text
literature_logs/YYYY-MM-DD_literature_radar_log.md
```

文献报告用于阅读和选题判断。流程日志用于改进自动化本身。

## 文献报告包括什么

报告一般包含：

- Executive Summary
- Top 5 Papers to Read First
- New Papers Related to Seed Papers
- Papers That May Affect Novelty
- Papers That Suggest a New Baseline, Comparison, or Check
- Search Log and Limitations

每篇推荐论文应尽量包含：

- Title
- Author
- Year
- Venue
- DOI
- Link
- access status
- Why it matters to this project
- Evidence level
- Citation relation
- Recommended action

如果信息不完整，应标注 `needs verification`，不能编造 DOI、作者、年份、期刊会议、页码或链接。

## 流程日志包括什么

流程日志重点不是论文内容，而是自动化流程本身的问题，例如：

- 哪些来源访问困难。
- 哪些查询噪音太高。
- 哪些论文元数据缺 DOI、摘要或链接。
- 哪些 seed paper 信息不完整。
- 去重是否遇到冲突。
- 关键词、排除词、期刊来源是否需要调整。
- 下次应该怎样优化自动化。

这个日志的价值在于让文献雷达越跑越稳定。

## 重要安全规则

每周扫描时，Codex 不应修改：

- 正文文件
- 草稿文件
- 引用库文件
- `seed_papers/`
- `good_read_papers/`
- `seed_papers.json`
- `good_read_papers.json`
- `seed_papers.ris`
- `good_read_papers.ris`

扫描任务只允许写当日的文献报告和流程日志。

如果你要更新主题、关键词、种子论文或来源设置，应明确告诉 Codex 这是“调整配置”，而不是“执行扫描”。

## 推荐使用方式

第一次使用：

1. 让 Codex 用 `$weekly-literature-radder` 建立目录结构。
2. 填写 `context.md`。
3. 填写 `keywords.md` 和 `exclude_terms.md`。
4. 填写 `venues.md`。
5. 从 Zotero 导出种子论文 JSON，放进 `seed_papers/`。
6. 从 Zotero 导出已读好论文 JSON，放进 `good_read_papers/`。
7. 让 Codex 创建每周自动化。

日常使用：

1. 读到重要论文就把 Zotero JSON 放进相应文件夹。
2. 每周查看 `literature_reports/`。
3. 每周查看 `literature_logs/`。
4. 根据日志优化关键词、来源和种子论文。

更换主题：

1. 保留 Skill。
2. 新建或复制一个项目目录。
3. 替换 `literature_radar/` 中的主题、关键词、来源和种子论文。
4. 重新创建或更新自动化。

## 一句话总结

`Weekly Literature Radder` 的意义是：把“文献发现、筛选、记录、复盘、优化”变成一个可重复运行的研究基础设施，而不是每次都从零开始检索。
