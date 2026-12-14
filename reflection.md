# Reflection: AI Grading and AI Research Assistance

**Working draft for team review.** Replace every bracketed instruction with real group observations. Preserve individual reflections and original AI responses. Do not claim that any model watched the video if it could not do so.

# Part A: AI Grading Reflection

## A1. AI Model 1: Summary

ChatGPT (GPT-6.2, December 14, 2026) reviewed accessible project documents, collaboration records and research sources. Its provisional sample-rubric scores were 13/25 for content, 19/25 for GitHub, 11.5/25 for AI setup and 7/25 for reflection. It reported 50.5 earned points and 25.5 points not verifiable. It recognized our balanced research and organized repository, but found incomplete reflection sections and difficulty confirming all commits and the actual video. This was an assessment of the repository before these corrections, not a grade of the corrected version.

[Confirm this is the ChatGPT response your group will use, or replace this paragraph with the actual later evaluation and its scores. Link the saved full prompt and response.]

## A2. AI Model 2: Summary

A Gemini evaluation dated December 6 is visible in pull request #19. Its prompt was written before the video upload, and its response marked all four grading categories N/V because it could not inspect the submissions. It recommended verifying sources, making the final video accessible and preserving complete evaluation records.

[Run Gemini on the same finalized research/presentation snapshot used for Model 1. Replace or supplement the above with the actual result, date, model version if shown, evidence and scores. Do not invent a numeric result if Gemini reports N/V.]

## A3. Comparison: What Was Similar? What Was Different?

The two accessible earlier assessments both emphasized source verification and honest reporting of access limits. ChatGPT could inspect several repository documents and provided provisional numeric marks, while Gemini's earlier response did not provide a numerical grade because it could not inspect the files. Gemini discussed a different NBER working paper and a broader JetBrains survey, which did not directly validate our specific sources. This demonstrates why a source citation must match the exact claim being evaluated.

[Compare the two final runs by category, specific feedback and evidence. Where one result is N/V, explain why a numerical difference cannot be calculated.]

## A4. Do You Agree With the AI's Grade?

[State the group's actual agreement/disagreement with each assessment. For instance, consider whether incomplete visible reflection deserved a deduction and whether inability to play the video should be treated as N/V rather than failure. Support your position with a real file, commit or timestamp.]

## A5. What Would You Do Differently?

[Describe changes you actually made because of the feedback, link the corresponding PR or commit, and explain one recommendation you chose not to follow and why.]

# Part B: AI Research Assistance Reflection

## B1. How You Used AI During Research

Prashanti reported using an AI agent to address an empty-list exception in a Python average-calculation function in [Discussion #1](https://github.com/cesar-penalver/cepp146-project2/discussions/1). She described testing the modified function and inspecting the diff.

[Each member: identify the real tool, date, research or coding task, actual prompt or a clearly labeled paraphrase, and the resulting contribution. Link your evidence.]

## B2. What Worked Well

Prashanti's reported example illustrates how an agent can help diagnose and modify a small function. She reported that the empty-list test initially raised ZeroDivisionError and that three tests passed after the modification. These are her reported test results; add the actual test output or commit for independent verification.

[Add another genuine research example from Cesar or Jasmeen, explaining how a primary source confirmed or corrected the AI output.]

## B3. What Did Not Work Well

Passing tests did not settle the question of what an average function should return for an empty collection. Prashanti reported that the AI agent returned zero without adequately justifying that choice. A programmer still needs to define the expected behavior and design tests that reflect it. This example is documented in Discussion #1.

[Confirm this reflects the actual demonstration; if the final video uses a different example, distinguish the exercises and provide evidence. Add any genuine research limitations or factual corrections.]

## B4. Overall Reflection

[Write the group's own conclusion: what changed in your workflow, whether AI saved time or introduced additional verification work, what you would change next time, and what each student learned. Explain why programming fundamentals, source checking and human review still matter.]
