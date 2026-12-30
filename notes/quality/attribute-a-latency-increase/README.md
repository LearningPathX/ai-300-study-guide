# Attribute a latency increase

[AI-300](../../../README.md) / [Implement generative AI quality assurance and observability](../README.md) · Practice lesson · 11 min

**What consumed the extra second?** Reconstruct the critical path and compare traffic, retries and tokens over equal windows.

[Lab 4.6](#lab-46-interpret-the-tail) · [Lab 4.7](#lab-47-price-repeated-context)

## Core concepts

Link sanitized spans by request ID. Monitor latency percentiles, completed requests per second and token totals by deployment. Concurrent spans can overlap. Exclude private parcel text from routine telemetry.

## Worked example

A two-second request includes parallel lookups lasting 0.3 and 0.5 seconds, then 1.4 seconds of generation. The remaining 0.1 seconds is outside those operations.

## Practice

Foundry monitoring shows 600 completed calls in a minute. A slow trace has sequential retrieval of 900 ms and generation of 700 ms within 1,800 ms. Locate the largest measured stage and unassigned time.

**Answer key**

Throughput is ten completions per second. Retrieval is the longer recorded stage, with 200 ms outside both. Inspect its child spans and compare more traces against a baseline before attributing the whole percentile shift.

### Lab 4.6 Interpret the tail

**Your turn.** Of 100 requests, 94 take 100 ms and six take 900 ms. What is nearest-rank p95?

**Lab answer 4.6**

The 95th sorted observation is 900 ms. A fast majority cannot establish compliance at the 95th percentile.

### Lab 4.7 Price repeated context

**Your turn.** At one credit per thousand input tokens and three per thousand output tokens, price 6,000 in and 2,000 out. What saves two credits?

**Lab answer 4.7**

The request costs twelve credits. Removing 2,000 redundant input tokens saves two if output length stays fixed. Repeat quality tests after trimming.

## References

- [Implement observability for generative AI applications and agents](https://learningpathx.com/material/AI-300/implement-observability-for-generative-ai-applications-and-agents.html?utm_source=github&utm_medium=referral&utm_campaign=ai-300_study_pack&utm_content=lesson_reference__attribute-a-latency-increase) *Material*
- [AI-300: Monitoring Generative AI Quality, Latency, and Cost Drivers](https://learningpathx.com/news/ai-300-monitoring-generative-ai-quality-latency-and-cost-drivers.html?utm_source=github&utm_medium=referral&utm_campaign=ai-300_study_pack&utm_content=lesson_reference__attribute-a-latency-increase) *Guide*
- [AI-300: Tracing Slow or Incorrect Generative AI Responses](https://learningpathx.com/news/ai-300-tracing-slow-or-incorrect-generative-ai-responses.html?utm_source=github&utm_medium=referral&utm_campaign=ai-300_study_pack&utm_content=lesson_reference__attribute-a-latency-increase) *Guide*
