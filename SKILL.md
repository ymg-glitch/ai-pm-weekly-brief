---
name: ai-pm-weekly-brief
description: Produce an evidence-based weekly AI product manager brief by surveying Hugging Face Daily Papers, GitHub Trending, and Hacker News, analyzing overall trends, then prioritizing and reading important items. Use for a weekly digest or when the user asks what to learn from these sources.
---

# AI PM weekly brief

Write in Chinese for a humanities-background learner preparing for AI product management. Assume intelligence and curiosity, not technical training. Translate technical findings accurately without reducing them to slogans. Keep widely used AI product terms in English when they are familiar and precise: write Agent, Benchmark, Skill, model, and API rather than forcing Chinese translations. Briefly explain a term in Chinese only when its meaning matters to the analysis or is likely unfamiliar to the reader.

## Research

- Fix the reporting window in Asia/Shanghai time before collecting sources. Record each list's own date range and the time it was actually checked; distinguish an item's publication date from its list appearance.
- Hugging Face: open every official weekly Papers page that overlaps the reporting window, check each displayed date range, then inspect accessible daily pages for context. The site's weekly ranges may cross the report's Monday-Sunday boundary, so one report may require two adjacent weekly pages. A missing Saturday or Sunday date page is not a missing week; use the overlapping weekly pages to cover it. If the weekly page also fails, label the exact gap and avoid a complete-week claim.
- GitHub Trending: open the official This week view in a live browser and verify that the page itself says This week and contains current repository entries and weekly star counts. Treat web-search or cached fetch results as candidates only. If the live page fails, try one other supported browser route; never substitute an old cached weekly ranking or a current Today list for the target week. GitHub's This week view is a rolling snapshot at check time, not a historical calendar-week archive. If a run is delayed beyond its scheduled Monday, seek a dated archive of the prior week. Cross-check important archived entries against another dated archive and the repository README; label all archive-derived ranks as independent records, not GitHub official history. If no trustworthy dated snapshot exists, say the prior week's ranking cannot be reconstructed.
- Hacker News: inspect dated front pages and relevant Show HN or Ask HN posts across the reporting window, then open the original discussion and linked primary source for selected items. Do not infer a week's discussions from the current home page alone.
- Before writing, audit coverage: list source, checked page, displayed date range or snapshot time, and any stale or inaccessible result. Retry a failed source through its official alternate view when available. If a major source remains unverified, state the limitation prominently and narrow the trend analysis; never call a sample of entries a complete census.
- First build a compact internal inventory by source and topic. Identify recurring themes, shifts across the week, notable contrasts between research, developer projects, and user discussion, and meaningful absences. Support trend claims with multiple examples and links; distinguish visible list patterns from industry-wide trends.
- Select roughly 6–8 important items across the three sources, without a rigid quota. Rank by technical significance, implications for the AI industry, evidence quality, and relevance to future AI product work. Include foundational technology and infrastructure even when immediate user demand is unclear. Cover several distinct themes. Popularity is a discovery signal, not proof of value. If the week yields fewer credible items, say so rather than pad.
- Open each item's primary page and at least one deeper source when available: full paper or methods/results, project documentation and issues, or the original HN discussion and linked product. Cite direct links. Learn how the system works: its inputs, outputs, architecture, training or evaluation setup, deployment assumptions, and what differs from earlier approaches. Check facts and avoid invented results or demand; discuss limitations only when they materially change an interpretation.
- If a source has no worthwhile item that week, say so briefly. Do not pad the report.

## Deliverable

Lead with a brief, precise source-coverage note, then explain the week's technical and industry patterns before selecting readings. Show how research, open-source projects, and practitioner discussion connect or disagree. A pattern should teach the reader what capability, bottleneck, cost structure, or competitive position is changing.

Show a ranked materials table with four columns in this order: priority, linked material, what the material is, and why it is worth reading. The third column identifies its type, subject, and concrete contents; the fourth names the specific insight a reader will gain, rather than a generic product-manager question.

Give the top 2–3 items fuller analysis. For each, explain the problem it addresses, the mechanism or architecture in understandable technical terms, important results with conditions, how it differs from earlier approaches or nearby projects, and what it changes for builders or users. Include technical and industry context as core content. Then draw product implications only where the evidence supports a concrete choice. For remaining items, give a useful explanation of what was built or found and why it matters; do not compress them to a headline plus boilerplate advice.

Handle uncertainty with judgment. Mention a limitation once, close to the claim it actually qualifies, when it would change the reader's decision or interpretation. Do not attach a standard caveat to every metric, call every project unproven, or end each item with generic recommendations to test accuracy, security, cost, or recovery. Report source gaps in the opening coverage note instead of repeating defensive language throughout. Explain unfamiliar terms inline while retaining common terms such as Agent, Skill, Benchmark, API, and model. End with a prioritized reading path and what each reading will teach. Target a substantive 15–20 minute read.

Do not use recurring beginner-card fields such as “今天学一个概念” or “带走一个问题”. Do not pad with generic reflection questions, slogans, or a compulsory exercise.

Do not repeat an item from the prior report unless it has a meaningful new development. If prior reports are unavailable, do not claim novelty relative to them.

