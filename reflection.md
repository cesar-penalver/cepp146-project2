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

## B1. How We Used AI During Research

Our group used AI to support research verification, technical explanations, programming demonstrations and project evaluation.

- **Cesar Penalver:** Used ChatGPT to review the project's research claims, evaluate the presentation materials and identify weaknesses in the repository documentation. Particular attention was given to distinguishing coding-agent adoption from productivity and coding activity from completed software releases.

- **Jasmeen:** Contributed to the research and verification of adoption statistics, supporting evidence and AI evaluation. Her research documentation examined the JetBrains survey and NBER working paper, including the limitations of their findings. She also used Gemini to obtain an independent assessment of the project.

- **Prashanti:** Used an AI coding agent to investigate and correct a Python function that produced an error when calculating the average of an empty list. She reported reviewing the generated changes, adding an edge-case test and evaluating the test results.

We treated AI-generated information as a starting point for investigation rather than as a primary research source. Our project relied on original publications from GitHub, JetBrains and NBER to support its principal claims.

Supporting evidence:

- [Team Discussion #1](https://github.com/cesar-penalver/cepp146-project2/discussions/1)
- [Jasmeen's Research and AI Evaluation Contributions](https://github.com/cesar-penalver/cepp146-project2/pull/19/files)
- [Research Sources](SOURCES.md)
- [Individual Team Contributions](COLLABORATION.md)

## B2. What Worked Well

AI was particularly useful in three areas.

### Research interpretation

ChatGPT helped clarify the difference between technology adoption and software development productivity.

For example, the JetBrains survey reported that 90% of surveyed professional developers used AI coding agents at work at least weekly, while 68% used them daily.

These statistics describe how frequently developers use AI coding agents. They do not establish how much more productive those developers become.

Similarly, our review of NBER Working Paper 35275 helped distinguish three different measurements: Git commits, projects and software releases. The estimated cumulative effects of autonomous coding agents were approximately 240%, 80% and 30%, respectively.

This distinction helped us communicate that generating more code does not necessarily produce a proportional increase in finished software.

### Programming and debugging

Prashanti reported that an AI coding agent helped correct a Python average-calculation function that raised a ZeroDivisionError when given an empty list.

Before the correction, the empty-list test failed. After the modification, she reported that all three tests passed.

This example demonstrated how AI can assist developers with diagnosing errors, suggesting modifications and supporting iterative debugging.

### Project organization and evaluation

ChatGPT provided structured feedback that helped identify incomplete documentation, insufficient collaboration evidence and weaknesses in our reflection.

Following this feedback, we improved our README, created a collaboration evidence document and expanded our reflection.

These improvements demonstrated how AI can assist with quality assurance beyond the generation of programming code.

## B3. What Did Not Work Well

Despite its usefulness, AI presented several limitations that required human judgment and independent verification.

### Incorrect or mismatched research references

During its evaluation, Gemini referred to a different NBER working paper and a broader JetBrains survey rather than directly verifying the specific publications used in our project.

This demonstrated that an AI-generated reference can appear credible while failing to support the exact claim being investigated.

We learned that researchers must verify publication titles, dates, research populations, statistical measurements and original source links.

### Technically working code does not guarantee correct behavior

In Prashanti's debugging example, the AI coding agent corrected the empty-list exception by returning zero. However, it did not adequately explain why zero was the appropriate result.

Although the modified function reportedly passed its tests, determining the correct behavior still required human judgment.

For example, returning zero, returning None or raising a meaningful exception could represent different programming requirements.

The appropriate solution depends on what the function is expected to accomplish, not simply whether it avoids crashing.

### Limitations when accessing external information

Both AI evaluations experienced limitations when accessing GitHub records or the presentation video.

Gemini could not independently inspect the original submission, while ChatGPT could access several repository documents but could not watch the YouTube video.

These limitations demonstrated that AI assessments depend on the availability and accessibility of evidence. An AI model should acknowledge missing information rather than generate unsupported conclusions.

## B4. Overall Reflection

Our research reinforced the importance of using AI as a complementary tool rather than as a replacement for human knowledge, critical thinking and professional responsibility.

AI can help organize information, explain technical concepts, identify programming errors and provide structured feedback. However, it also introduces additional verification requirements.

As Computer Programming and Analysis students, we recognize that programming fundamentals remain essential. Developers must understand data structures, algorithms, control flow, testing, debugging and software requirements before they can confidently evaluate AI-generated solutions.

Our individual contributions highlighted different aspects of this responsibility:

- **Cesar:** The importance of evaluating AI feedback, interpreting research accurately and providing clear supporting documentation.
- **Jasmeen:** The importance of verifying research claims against original publications and ensuring that statistical findings are presented within their proper context.
- **Prashanti:** The importance of inspecting AI-generated code, testing edge cases and determining whether a solution satisfies the intended requirements.

In future projects, we would establish a consistent verification process from the beginning. This would include recording AI prompts and responses, documenting individual contributions, checking factual claims against primary sources, defining expected software behavior before accepting AI-generated changes and maintaining evidence of test results.

Our conclusion is not that AI will eliminate programmers. Rather, AI coding agents are changing the software development process and increasing the importance of skills such as problem-solving, verification, debugging, security and human accountability.

AI can assist with producing software, but developers remain responsible for ensuring that the software is accurate, reliable, secure and useful.
