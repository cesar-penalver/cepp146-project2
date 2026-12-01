# Evidence and fact-checking log

| Claim | Evidence | Verification status | What NOT to claim |
|---|---|---|---|
| GitHub Copilot desktop app generally available June 17, 2026 | S1, official GitHub changelog | Checked against primary source | It replaced all traditional development environments |
| Agent workflow can start from issue, PR, prompt, separate worktrees and lead to reviewed PR | S1 | Checked | Agents always deliver correct, deployable code |
| 90% weekly, 68% daily usage among surveyed professional developers in May–July 2026 | S2, JetBrains methodology | Checked | 90% of all developers globally, or 90% gain in productivity |
| NBER +240% commits vs. +30% releases after autonomous-agent adoption in estimated cumulative effects | S3, May working paper revised Sept 2026 | Checked via abstract | 240% faster coding for everyone, or 30% more jobs |
| Programmers need tests and review | Interpretation supported by workflow evidence and standard engineering reasoning | Interpretive conclusion | Independently proven universal claim by our small demo |

## Questions for the team to investigate before publishing

1. Was the survey weighted, and what job roles were included? Explain 'surveyed professional developers'.
2. How does an AI agent differ from autocompletion? Show tool actions rather than just conversational output.
3. Does our code demo show a real observed fix? Capture the before/after tests and the diff.
4. Does the script distinguish industry data from our opinion?
5. Does every numerical statistic have an on-slide or written citation?

## Actual research process log (team must complete)

| Date | Member | Tool / source | Research action | AI suggestion checked? | Change made / correction |
|---|---|---|---|---|---|
| Nov 28/2026 | Cesar | ChatGPT + JetBrains Developer Ecosystem Survey 2026 (S2) | Used AI to investigate coding-agent adoption in 2026, including the reported 90% weekly and 68% daily usage figures. Reviewed the original survey and its methodology. | Record whether the AI correctly identified the surveyed population, percentages and study limitations.] | Ensure the findings refer to surveyed professional developers, not all developers worldwide. |
| Nov 28/2026 | Cesar | ChatGPT + NBER Working Paper 2026 (S3) |Used AI to summarize research on developer productivity and investigate the reported 240% increase in commits compared with a 30% increase in releases. Reviewed the original study's findings and limitations. | Record whether the AI correctly explained the statistics, study population and difference between commits and releases. | Distinguish increased coding activity from completed software delivery. Do not interpret the findings as a 240% productivity improvement for every developer. |

| Dec 1/2026 | Prashanthi | Python coding agent demo - calculate_average | Asked AI to fix calculate_average so it does not crash on empty list | Checked - AI gave code that returned 0, which was wrong | Changed to raise ValueError for empty list. All 3 tests PASSED. Writing is easy, evaluating is the real skill. |
**Reflection tip:** Write down one real instance where an AI answer was inaccurate or incomplete, then show the source or test that exposed it. Do not invent an error just to fill section B3.
