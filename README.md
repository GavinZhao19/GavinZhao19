# Hi, I’m Gavin Zhao 👋

I build tools and run experiments to answer questions I keep coming back to. Here are a few of them, with the code, data and notes I can share.

[Recently updated projects](https://github.com/GavinZhao19?tab=repositories&sort=updated) · [Pull requests](https://github.com/search?q=author%3AGavinZhao19+is%3Apr&type=pullrequests)

## Selected work

### What did a year of coding with AI look like?

[My AI Year](https://github.com/GavinZhao19/my-ai-year) turns local usage records into three shareable images and an offline report. See which day was busiest, how usage changed by month and which models did the work.

[生成我的 AI 年报](https://gavinzhao19.github.io/my-ai-year/#skill) · [复制独立 Prompt](https://gavinzhao19.github.io/my-ai-year/) · [统计范围](https://github.com/GavinZhao19/my-ai-year/blob/main/COVERAGE.md)

### Can a model put the right number in a headline?

- **[CoT-NumHG](https://github.com/GavinZhao19/CoT-NumHG)** explores how to infer a missing number from an English news article. [SemEval paper](https://aclanthology.org/2024.semeval-1.40/) · [Data](https://github.com/GavinZhao19/CoT-NumHG/tree/main/data)
- **[中文数值阅读理解](https://github.com/GavinZhao19/SemEval24-NumAnalysis-CN)** asks a model to find evidence in Chinese news and choose one of four numbers. [Run the evaluation](https://github.com/GavinZhao19/SemEval24-NumAnalysis-CN#score-the-saved-predictions)

### What should happen when one step fails?

In [VitaBench 2.0 PR #2](https://github.com/meituan-longcat/VitaBench-2.0/pull/2), I proposed retrying just the failed subtask so completed work survives a temporary API error.
