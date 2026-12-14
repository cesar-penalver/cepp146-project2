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

Our group partially agrees with the AI grading results.

ChatGPT initially awarded our project a provisional score of 50.5/100. After improvements to our repository documentation, collaboration evidence and reflection, its second evaluation increased the evidence-supported score to 62/100, with 24.5 points remaining unverifiable.

We agree with ChatGPT's positive assessment of our research quality, statistical interpretation and use of GitHub collaboration features. We also agree that our documentation and reflection needed further development.

However, we do not believe that the provisional score necessarily represents the overall quality of our completed project. ChatGPT could not access the YouTube video or independently verify all individual commits and AI evaluation records. These limitations affected the number of points it could award.

Gemini could not provide a numerical grade because it was unable to access the required project materials. We appreciate that it acknowledged these limitations instead of inventing results. However, its references to a different NBER working paper and a broader JetBrains survey reduced the relevance of its factual assessment.

Our conclusion is that AI grading is useful for identifying weaknesses, improving documentation and encouraging critical thinking. However, its results depend on the quality and accessibility of the evidence provided. AI-generated grades should therefore be treated as formative feedback rather than a replacement for an instructor's assessment.

## A5. What Would You Do Differently?

The AI evaluations helped us identify weaknesses in our project documentation, evidence verification and group reflection.

Following ChatGPT's initial evaluation, we made several improvements:

Repository documentation: We updated the README with the public YouTube link, a clearer team table and a stronger explanation of the societal relevance of AI coding agents.

Collaboration evidence: We created COLLABORATION.md to provide direct links to individual commits, GitHub Issues, pull requests and team discussions.

Research accuracy: We reviewed our interpretation of the JetBrains survey and NBER working paper, ensuring that adoption statistics were not confused with productivity and that Git commits were distinguished from software releases.

Critical reflection: We expanded our comparison of the AI evaluations and acknowledged the limitations of automated grading.

After these improvements, ChatGPT's provisional evidence-supported score increased from 50.5/100 to 62/100. However, several criteria remained unverifiable because the AI could not independently access all the submitted materials.

For future projects, we would improve our process by:

Maintaining a record of individual contributions throughout the project rather than collecting evidence near the submission date.

Providing both AI models with the same finalized project materials and evaluation rubric.

Independently checking AI-generated claims against original research publications.

Including video transcripts and timestamps to make presentation content easier to evaluate.

Completing group reflections throughout the research process rather than leaving them until the end.

Our main lesson is that producing quality work and providing verifiable evidence of that work are equally important in collaborative software development. AI feedback can support continuous improvement, but the responsibility for accuracy, completeness and final decisions remains with the team.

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
