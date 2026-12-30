# Size capacity from a measured mix

[AI-300](../../../README.md) / [Design and implement a GenAIOps infrastructure](../README.md) · Practice lesson · 7 min

**Can a token count alone determine provisioned capacity?** Benchmark the chosen deployment with realistic arrival patterns and prompt lengths.

## Core concepts

Provisioned throughput depends on model, version and input and output mix. Distinguish quota, regional availability and purchased capacity. Test bursts against a latency target.

## Worked example

A measured block sustains eight requests per second under a fixed mix. Three blocks give a planning estimate of 24 only if scaling is linear.

## Practice

Peak demand is 19 requests per second. Policy limits planned utilization to 80%. How many equivalent blocks would you test? What could invalidate the estimate?

**Answer key**

Each block budgets 6.4 requests per second. Round 19 divided by 6.4 up to three. Retest with actual output lengths, concurrency and regional capacity. Do not translate that estimate directly into a universal PTU ratio.

## References

- [AI-300: Sizing Provisioned Throughput and Checking Capacity](https://learningpathx.com/news/ai-300-sizing-provisioned-throughput-and-checking-capacity.html?utm_source=github&utm_medium=referral&utm_campaign=ai-300_study_pack&utm_content=lesson_reference__size-capacity-from-a-measured-mix) *Guide*
