# Review a prompt like a release

[AI-300](../../../README.md) / [Design and implement a GenAIOps infrastructure](../README.md) · Practice lesson · 9 min

**Did the wording fix the missing code?** Change one versioned variable at a time and pair the results by example.

[Lab 3.11](#lab-311-identify-the-deployed-prompt)

## Core concepts

Keep the template, expected response schema and test identifiers under version control. Include an explicit fallback when evidence is missing. Never commit private prompts containing customer data.

## Worked example

Prompt A guesses a route from the city. B returns unknown unless it finds a printed route code. Only the second follows the desk's evidence rule.

## Practice

A gets 16 of 20 correct on yesterday's cases. B gets 19 of 20 on different cases with a newer model. Design a comparison and a safe missing-code instruction.

**Answer key**

Run both templates on identical cases, context and model settings. Include unreadable labels. Ask for the printed code or unknown and score both correct extraction and justified abstention. Review paired failures.

### Lab 3.11 Identify the deployed prompt

**Your turn.** A branch moved after testing. Which identifier belongs in the release manifest?

**Lab answer 3.11**

Record the reviewed Git commit, template path and configuration alongside the deployment version. Roll back to the recorded pair.

## References

- [Implement prompt versioning and management with source control](https://learningpathx.com/material/AI-300/implement-prompt-versioning-and-management-with-source-control.html?utm_source=github&utm_medium=referral&utm_campaign=ai-300_study_pack&utm_content=lesson_reference__review-a-prompt-like-a-release) *Material*
- [AI-300: Versioning Prompts and Comparing Variants with Git](https://learningpathx.com/news/ai-300-versioning-prompts-and-comparing-variants-with-git.html?utm_source=github&utm_medium=referral&utm_campaign=ai-300_study_pack&utm_content=lesson_reference__review-a-prompt-like-a-release) *Guide*
