# Partition training without duplicating rows

[AI-300](../../../README.md) / [Implement machine learning model lifecycle and operations](../README.md) · Practice lesson · 9 min

**Does doubling the workers double the evidence?** Inspect the sample IDs each worker consumes and how gradients are combined.

[Lab 2.6](#lab-26-check-worker-balance)

## Core concepts

For data parallel training each worker processes a shard. Synchronize updates with the selected framework and assign one writer for the final artifact. A pipeline makes data preparation, training and evaluation outputs explicit.

## Worked example

Workers A and B both receive IDs 1 through 40. The job processes 80 observations but sees only 40 unique examples. A larger cluster does not repair the sampler.

## Practice

Split 120 distinct rows among three workers for one epoch. Define a pipeline check that stops a missing shard from reaching registration.

**Answer key**

Assign 1–40, 41–80 and 81–120. Compare the union against the input manifest and check zero overlap. Feed the synchronized checkpoint into evaluation only after all workers succeed. Register one qualifying output.

### Lab 2.6 Check worker balance

**Your turn.** Worker A processes 80 examples and B processes 20. The two mean losses are 1 and 3. What is the per-example loss?

**Lab answer 2.6**

Weight by counts. The sum is 80 plus 60, giving 1.4 over 100. An unweighted average of worker means gives the wrong value of 2.

## References

- [AI-300: Building Reproducible and Distributed Training Pipelines](https://learningpathx.com/news/ai-300-building-reproducible-and-distributed-training-pipelines.html?utm_source=github&utm_medium=referral&utm_campaign=ai-300_study_pack&utm_content=lesson_reference__partition-training-without-duplicating-rows) *Guide*
- [AI-300: Building an Evidence-Based Study Sequence](https://learningpathx.com/news/ai-300-building-an-evidence-based-study-sequence.html?utm_source=github&utm_medium=referral&utm_campaign=ai-300_study_pack&utm_content=lesson_reference__partition-training-without-duplicating-rows) *Guide*
