## My AI Year · 我的 AI 用量年报

Which day did you use the most tokens? Which models did your coding agents call?

[My AI Year](https://github.com/GavinZhao19/my-ai-year) turns local usage records from Codex, Qoder and other tools into three shareable images and an offline report in Chinese. You can break down usage by day, model and agent role.

**[生成我的 AI 用量年报](https://gavinzhao19.github.io/my-ai-year/#skill)** · [复制独立 Prompt](https://gavinzhao19.github.io/my-ai-year/) · [统计范围](https://github.com/GavinZhao19/my-ai-year/blob/main/COVERAGE.md)

## How language models handle numbers

Two projects from [SemEval 2024](https://sites.google.com/view/numeval/tasks) explore numerical reasoning in English and Chinese news.

| Task | What the model does | Explore |
| --- | --- | --- |
| [CoT-NumHG](https://github.com/GavinZhao19/CoT-NumHG) · English | Fills a gap in a headline and explains the calculation. | [Paper](https://aclanthology.org/2024.semeval-1.40/) · [Data](https://github.com/GavinZhao19/CoT-NumHG/tree/main/data) |
| [数值阅读理解](https://github.com/GavinZhao19/SemEval24-NumAnalysis-CN) · 中文 | Finds evidence in the article and chooses one of four numbers. | [Run evaluation](https://github.com/GavinZhao19/SemEval24-NumAnalysis-CN#score-the-saved-predictions) |

## Open source

In [VitaBench 2.0 PR #2](https://github.com/meituan-longcat/VitaBench-2.0/pull/2), I proposed retrying just the failed subtask so a temporary API error doesn't discard completed work.
