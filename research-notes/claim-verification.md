
# Evidence and Fact-Checking Log

This document records the research verification process,
the use of AI tools, the limitations of the supporting
evidence, and the corrections made through human review.

## 1. Evidence and Claim Verification

| Claim | Evidence | Verification Status | What NOT to Claim |
|---|---|---|---|
| GitHub Copilot desktop application became generally available on June 17, 2026. | S1: Official GitHub Changelog. | Checked against the original product announcement. | It replaced all traditional development environments. |
| Coding agents can work from issues, pull requests and prompts using separate branches and worktrees. | S1: GitHub product announcement. | Supported by the documented product capabilities. | Coding agents always produce correct or deployable software. |
| 90% of surveyed professional developers used coding agents at least weekly and 68% used them daily. | S2: JetBrains Developer Ecosystem Survey 2026. | Checked against the original survey findings and methodology. | 90% of all developers worldwide use coding agents or experience a 90% productivity improvement. |
| Autonomous coding agents were associated with estimated cumulative effects of +240% commits, +80% projects and +30% releases. | S3: NBER Working Paper 35275. | Checked against the published abstract. | All developers became 240% faster, software quality increased proportionally, or employment increased by 30%. |
| Human testing, code review and verification remain important. | S1, S3 and the team's programming demonstration. | Team interpretation supported by the research and documented demonstration. | Our small programming demonstration independently proves a universal conclusion. |

## 2. Research Methodology and Statistical Qualifications

### S1. GitHub Product Announcement

The GitHub announcement establishes the availability
and documented capabilities of its coding-agent application.

It is a primary source for product information, but it
does not independently establish productivity improvements
or software quality outcomes.

### S2. JetBrains Developer Ecosystem Survey 2026

The survey included more than 15,000 professional developers
and collected data during May–July 2026.

The professional developer population includes six
coding-related occupational categories:

- Developers, programmers and software engineers.
- AI and machine learning engineers.
- DevOps and infrastructure professionals.
- Architects.
- Data science, engineering and analytics professionals.
- Quality assurance engineers.

The survey used regional quotas and statistical weighting
to improve representation across the developer population.

The reported findings were:

- 90% used coding agents at work at least weekly.
- 68% used coding agents at work daily.

Daily users are included within the weekly usage figure.

These percentages measure self-reported adoption frequency,
not developer productivity, software correctness or reliability.

The published article describes the overall survey population
but does not explicitly provide the exact respondent count
for the individual adoption-frequency question.

### S3. NBER Working Paper 35275

**Title:** Writing Code vs. Shipping Code:
Productivity Effects Across Generations of AI Coding Tools.

**Authors:** Mert Demirer, Leon Musolff and Liyuan Yang.

**Publication:** May 2026, revised September 2026.

The published abstract describes a matched event-study
analysis combining information from more than 500,000
GitHub developers with AI usage telemetry.

The estimated cumulative effects for autonomous coding
agents were:

| Measurement | Estimated Cumulative Effect |
|---|---:|
| Git commits | +240% |
| Projects | +80% |
| Software releases | +30% |

The results indicate that increases in coding activity
do not translate proportionally into completed software.

These are study-specific estimates from a working paper.
They should not be presented as guaranteed productivity
improvements for individual developers or organizations.

Our verification of these numerical findings is based
on the published abstract. A complete independent review
of the underlying statistical analysis is outside the
scope of this project.

## 3. Actual Research Process Log

| Date | Member | Tool / Source | Research Action | AI Suggestion Checked? | Change Made / Correction |
|---|---|---|---|---|---|
| 2026-11-27 | Jasmeen Kaur | ChatGPT and JetBrains (S2) | Investigated the reported weekly and daily adoption statistics. | Yes, according to her research entry in PR #19. Checked against the original publication. | Confirmed that the findings refer to surveyed professional developers rather than all developers worldwide. |
| 2026-11-27 | Jasmeen Kaur | ChatGPT and NBER (S3) | Investigated the reported effects on commits, projects and software releases. | Yes, according to her research entry in PR #19. | Distinguished estimated cumulative effects from guaranteed productivity improvements. |
| 2026-11-28 | Cesar Penalver | ChatGPT and JetBrains (S2) | Investigated the 90% weekly and 68% daily coding-agent adoption statistics and reviewed the survey methodology. | The numerical claims and population qualifications are supported by the original publication. The complete historical AI response is not reproduced in this log. | Qualified the findings as self-reported adoption among surveyed professional developers rather than universal productivity measurements. |
| 2026-11-28 | Cesar Penalver | ChatGPT and NBER (S3) | Investigated the difference between increased Git commits and completed software releases. | The reported estimates are supported by the published working-paper abstract. The complete historical AI response is not reproduced in this log. | Distinguished coding activity from delivered software and avoided presenting the +240% commits estimate as a universal productivity improvement. |
| 2026-12-01 | Prashanti | Python coding-agent demonstration | Requested a correction to the calculate_average function because an empty list produced a ZeroDivisionError. | Yes, according to the documented demonstration. The initial AI-generated solution returned zero, which was misleading. | Replaced the initial solution with a ValueError for empty input. Three passing tests were reported for normal, empty and single-value inputs. |

### Collaboration Evidence

Jasmeen's original research entries are documented in:

- [Pull Request #19](https://github.com/cesar-penalver/cepp146-project2/pull/19)
- [Research Log Commit a1cd8a8](https://github.com/cesar-penalver/cepp146-project2/commit/a1cd8a8)
- [Pull Request File Changes](https://github.com/cesar-penalver/cepp146-project2/pull/19/files)

Her entries have been incorporated into this consolidated
research log with their original attribution.

This consolidation does not indicate that the entire
pull request has been merged.

Prashanti's programming demonstration is documented in:

- [Python Demonstration](../code-demos/demo.py)
- [Test Cases](../code-demos/test_demo.py)
- [Demonstration Results](../code-demos/demo-results.md)

## 4. Examples of AI Limitations and Human Corrections

### Example 1: Research Citation Accuracy

An earlier Gemini evaluation referenced a different NBER
working paper and broader JetBrains research rather than
the specific publications used in our project.

The team identified the discrepancy by comparing the
AI-generated references with the sources listed in SOURCES.md.

The correct publications were subsequently identified in
later evaluations.

**Lesson learned:** An AI-generated reference must be
checked against the actual publication before being used
as supporting evidence.

Supporting evidence:

- [AI Research Reflection](../reflection.md)
- [Gemini Evaluation](../ai-evaluation/ai-model2.md)
- [Research Sources](../SOURCES.md)

### Example 2: AI-Generated Code and Incorrect Behavior

The original Python function attempted to calculate an
average by dividing the sum of a list by its length.

An empty list caused a ZeroDivisionError.

The initial AI-generated correction returned zero for
an empty list.

Although this prevented the original exception, it
introduced misleading behavior because zero could also
represent a valid numerical average.

The final human-reviewed implementation was:

```python
def calculate_average(numbers):
    if not numbers:
        raise ValueError("Cannot average an empty list")
    return sum(numbers) / len(numbers)
```

The documented final tests covered:

- A normal list of numbers.
- An empty list.
- A list containing one number.

The demonstration results report that all three tests
passed.

**Lesson learned:** Passing tests does not automatically
establish that software meets its intended requirements.
Developers must inspect both the implementation and the
expected test behavior.

## 5. Final Verification Review

| Verification Question | Finding |
|---|---|
| Was the JetBrains survey statistically weighted? | Yes. The published methodology describes statistical reweighting and regional quotas. |
| Is the professional developer population defined? | Yes. The original publication identifies six coding-related occupational categories. |
| Is coding-agent adoption distinguished from productivity? | Yes. The written research explicitly separates these measurements. |
| Are Git commits distinguished from completed software releases? | Yes. The NBER findings are presented as separate estimated cumulative effects. |
| Is the technical demonstration supported by code and tests? | Yes. The repository contains the implementation, tests and reported results. |
| Are AI research errors and limitations documented? | Yes. The reflection describes mismatched research references, misleading generated code and accessibility limitations. |
| Are numerical claims connected to their original sources? | Yes, in SOURCES.md and the written research materials. |
| Have the final video's on-screen citations and presentation content been independently verified by the AI evaluators? | No. Both evaluators reported video-access limitations. |

## 6. Supporting Research Sources

- [S1: GitHub Copilot Application Announcement](https://github.blog/changelog/2026-06-17-github-copilot-app-generally-available/)
- [S2: JetBrains AI Coding Agents Adoption Trends](https://blog.jetbrains.com/research/2026/08/ai-coding-agent-adoption-2026/)
- [S3: NBER Working Paper 35275](https://www.nber.org/papers/w35275)
- [S3: Published Abstract via IDEAS/RePEc](https://ideas.repec.org/p/nbr/nberwo/35275.html)
- [S3: DOI](https://doi.org/10.3386/w35275)
- [Complete Source and Claim Mapping](../SOURCES.md)
- [Group Reflection](../reflection.md)
- [Video Verification](../presentation-materials/video-verification.md)

## 7. Verification Limitations and Academic Integrity

The research claims were rechecked against the available
JetBrains publication and NBER abstract on December 14, 2026,
with AI assistance.

Historical research activities are recorded using the
team's existing research entries. Missing historical AI
responses have not been reconstructed or invented.

Reported programming test results are distinguished from
independently executed tests.

AI-generated explanations were used to support research
and interpretation, but the original publications remain
the basis for factual and statistical claims.

The team remains responsible for reviewing the evidence,
validating AI-generated outputs and ensuring the accuracy
of the final submission.

AI assists with research and software development.
Human judgment determines whether the resulting work
is accurate, appropriate and reliable.
