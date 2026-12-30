# Map a test row to evidence

[AI-300](../../../README.md) / [Implement generative AI quality assurance and observability](../README.md) · Practice lesson · 9 min

**Which text should a groundedness evaluator see?** Supply the actual retrieved context for that run.

[Lab 4.1](#lab-41-test-abstention)

## Core concepts

Keep the user query, candidate response, reference answer and retrieved passages in distinct fields. A reference may contain a correct fact that the application never retrieved.

## Worked example

The timetable says noon. The retriever returns only an address. The answer says noon. It matches the reference but cannot be supported by the retrieved text.

## Practice

A test harness maps expected answer into the context field. What bias results and how would you fix the suite?

**Answer key**

The evaluator may reward an unsupported reply. Map the trace passages into context, keep expected separate and include empty retrieval, conflicting dates and valid refusals. Check one serialized row before bulk scoring.

### Lab 4.1 Test abstention

**Your turn.** A question has no permitted source. What should its reference record include?

**Lab answer 4.1**

State the expected abstention, preserve the empty permitted context and flag any invented answer. Excluding empty rows would conceal the failure.

## References

- [Configure evaluation and validation for generative AI applications and agents](https://learningpathx.com/material/AI-300/configure-evaluation-and-validation-for-generative-ai-applications-and-agents.html?utm_source=github&utm_medium=referral&utm_campaign=ai-300_study_pack&utm_content=lesson_reference__map-a-test-row-to-evidence) *Material*
- [AI-300: Preparing Evaluation Datasets and Field Mappings](https://learningpathx.com/news/ai-300-preparing-evaluation-datasets-and-field-mappings.html?utm_source=github&utm_medium=referral&utm_campaign=ai-300_study_pack&utm_content=lesson_reference__map-a-test-row-to-evidence) *Guide*
