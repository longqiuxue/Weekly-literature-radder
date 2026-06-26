---
name: weekly-literature-radder
description: Use when setting up, running, adapting, or troubleshooting a weekly literature radar for research projects, especially when the user needs reusable project folders, Zotero CSL JSON seed papers, weekly scan reports, process logs, source coverage, deduplication, paywall-safe search, or Codex automations for literature discovery.
---

# Weekly Literature Radder

## Overview

Use this skill to turn a research topic into a reusable weekly literature radar. The radar reads a project-local context folder, searches legal academic sources, writes a dated literature report, and writes a dated process log for improving the automation.

The workflow must stay theme-agnostic: the user should be able to swap topic context, keywords, venues, and seed papers without rewriting the radar instructions.

## Project Layout

Create or maintain this layout in the user's project:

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

Use these conventions:

- `context.md`: topic, research questions, methods, data, experiments, novelty claims, and constraints.
- `keywords.md`: search queries, synonyms, Chinese and English terms, and topic tracks.
- `exclude_terms.md`: hard exclusions and weakly relevant topics.
- `venues.md`: required search sources, journals, conferences, publisher pages, and source access notes.
- `seed_papers/`: preferred seed-paper input, one Zotero CSL JSON file per paper.
- `good_read_papers/`: preferred good-read input, one Zotero CSL JSON file per paper.
- `seed_papers.json` and `good_read_papers.json`: optional bulk Zotero CSL JSON exports.
- `seed_papers.ris` and `good_read_papers.ris`: optional RIS fallback only.
- `read_notes/`, `drafts/`, `current_manuscript/`: read-only project context for deduplication and relevance calibration.

Do not use BibTeX for this radar unless the user explicitly reintroduces it.

## Reference Metadata Rules

Read reference metadata in this priority order:

1. Per-paper CSL JSON files in `seed_papers/*.json` and `good_read_papers/*.json`.
2. Bulk CSL JSON files `seed_papers.json` and `good_read_papers.json`, if present and non-empty.
3. RIS files `seed_papers.ris` and `good_read_papers.ris`, if present and non-empty.

Each per-paper JSON may be either a single CSL JSON object or a CSL JSON array containing one item. Deduplicate by DOI, URL, title, authors, year, venue, and Zotero metadata. Do not rely on file names.

Treat seed papers as citation-network anchors for forward citations, backward citations, shared references, and semantic similarity. Treat good-read papers as deduplication and relevance-calibration examples.

## Search Scope

Cover these discovery paths when possible:

- keyword search
- seed-paper forward citations
- seed-paper backward citations
- shared references
- semantic similarity
- method, data, experiment, evaluation metric, baseline, comparison, or explanatory-model overlap

Use legal accessible sources and APIs. Never bypass paywalls, login walls, CAPTCHAs, robots restrictions, or anti-bot controls.

Common required sources:

- Google Scholar metadata or accessible pages
- arXiv
- Semantic Scholar
- Zenodo: `https://zenodo.org/`
- Academia.edu or accessible Academia pages
- NCPSSD journal index: `https://www.ncpssd.org/journal/index`
- Digital Humanities Quarterly: `https://dhq.digitalhumanities.org/`
- publisher pages and DOI pages

Common overseas database and publisher platforms:

- Web of Science: `https://www.webofscience.com/`
- Scopus: `https://www.scopus.com/`
- JSTOR: `https://www.jstor.org/`
- Project MUSE: `https://muse.jhu.edu/`
- Oxford Academic: `https://academic.oup.com/`
- Cambridge Core: `https://www.cambridge.org/core`
- Brill: `https://brill.com/`

Common monthly or backfill sources:

- Digital Scholarship in the Humanities: `https://academic.oup.com/dsh`
- CNKI: `https://www.cnki.net/`
- Wanfang Data: `https://www.wanfangdata.com.cn/`
- CQVIP: `https://www.cqvip.com/`

For Google Scholar, Academia.edu, Web of Science, Scopus, JSTOR, Project MUSE, Oxford Academic, Cambridge Core, Brill, CNKI, Wanfang, CQVIP, and subscription journals, use only accessible metadata, abstracts, tables of contents, DOI pages, publisher pages, and open access full text. If full text requires subscription, institutional access, login, or purchase, mark the judgment as abstract-only or metadata-only.

## Scan Cadence

Default scan logic:

- Weekly scan: find highly relevant papers from the prior 7 days.
- Backfill scan: if the run date is in the first calendar week of a month, look back 12 months; otherwise look back 6 months.

If creating or updating a Codex automation, use a weekly cron schedule unless the user asks otherwise. Prefer a local project automation when the report should be written directly into the current workspace.

## Ranking Criteria

Rank papers by:

- relevance to the current project
- evidence value
- novelty and risk to novelty
- usefulness for manuscript experiments or analysis
- usefulness for baselines, ablations, datasets, metrics, or comparison cases

Do not rank only by citation count. Prefer fewer accurate entries over padded lists.

## Report Output

Write the report to:

```text
literature_reports/YYYY-MM-DD_literature_scan.md
```

Use this structure:

```text
# Weekly Literature Scan
## Executive Summary
## Top 5 Papers to Read First
## New Papers Related to Seed Papers
## Papers That May Affect Novelty
## Papers That Suggest a New Baseline, Comparison, or Check
## Search Log and Limitations
```

For each recommended paper include:

- Title
- Author
- Year
- Venue
- DOI
- Link
- access status: `Open access`, `Paywall`, `Abstract only`, `Metadata only`, or `Full text available`
- why it matters to this project
- evidence level: `Full text`, `Abstract`, or `Metadata`
- citation relation
- recommended action: `Read now`, `Add to related work`, `Consider for baseline comparison`, or `Monitor only`

Every listed paper should include a `Link` when available. Prefer DOI URLs, then publisher pages, arXiv, ACL Anthology, PubMed, Semantic Scholar, Zenodo, DHQ, DSH, Web of Science, Scopus, JSTOR, Project MUSE, Oxford Academic, Cambridge Core, Brill, NCPSSD, Academia.edu, CNKI, Wanfang, CQVIP, Google Scholar result pages, or other legal metadata pages. If no reliable link is found, write `Link: needs verification`.

Never fabricate DOI, venue, authors, year, page numbers, citation relations, links, access status, or source coverage. Mark incomplete information as `needs verification`.

## Process Log Output

Write the process log to:

```text
literature_logs/YYYY-MM-DD_literature_radar_log.md
```

Use this structure:

```text
# Weekly Literature Radar Process Log
## Run Summary
## Workflow Issues
## Source and Access Issues
## Metadata and Deduplication Issues
## Query and Context Improvements
## Automation Optimization Suggestions
## Action Items for User
```

Use the process log to improve the radar itself. Record awkward, brittle, inefficient, underspecified, inaccessible, noisy, paywalled, rate-limited, metadata-poor, or hard-to-deduplicate parts of the run. Include concrete optimization suggestions and concise action items. If there are no useful user actions, write `No immediate action items`.

Be candid about weak context, failed searches, source limitations, unclear criteria, and process problems. Do not invent workflow issues.

## Safety Rules

Treat the radar context as read-only during scans. Do not modify:

- `paper main.txt`
- `manuscript.doc`
- `reference.bib`
- `related work.md`
- manuscript files
- draft files
- citation-library files
- `seed_papers/`
- `good_read_papers/`
- `seed_papers.json`
- `good_read_papers.json`
- `seed_papers.ris`
- `good_read_papers.ris`

During a scan, only create or update the two dated run outputs:

- `literature_reports/YYYY-MM-DD_literature_scan.md`
- `literature_logs/YYYY-MM-DD_literature_radar_log.md`

When setting up or adapting a project, it is acceptable to create or update the radar scaffold files after telling the user what will change.

## Common Adaptations

When the user changes topic, update only the project-local context:

- rewrite `context.md`
- rewrite `keywords.md`
- rewrite `exclude_terms.md`
- rewrite `venues.md`
- add or replace files in `seed_papers/` and `good_read_papers/`

Do not rewrite the skill for a new research topic. The skill should remain generic; project-specific topic details belong in the project folder.

When the user asks to create or update a recurring run, use the Codex automation tool. The automation prompt should reference this same layout, write the two dated outputs, preserve safety rules, and include the current project's source list and cadence.

## Common Mistakes

| Mistake | Correction |
|---|---|
| Treating the radar as a one-off search | Preserve the folder scaffold, dated report, and dated process log. |
| Editing Zotero exports during a scan | Read them only; ask before changing context files. |
| Using file names for deduplication | Deduplicate by DOI, URL, title, authors, year, venue, and Zotero metadata. |
| Chasing full text through unofficial mirrors | Use legal metadata and mark access limitations. |
| Forcing five papers | Include fewer if the evidence is weak. |
| Mixing process critique into the literature report | Put automation issues in `literature_logs/`. |
| Rewriting the skill for every topic | Change project-local context files instead. |
