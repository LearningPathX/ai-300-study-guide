# Limit the cost of a bad release

[AI-300](../../../README.md) / [Implement machine learning model lifecycle and operations](../README.md) · Practice lesson · 9 min

**Who receives a candidate reply?** Separate traffic sent for comparison from traffic allowed to affect a customer.

[Lab 2.15](#lab-215-compare-without-serving)

## Core concepts

With supported traffic mirroring a second deployment handles a copy and its response is discarded. A traffic split sends real callers to the candidate. Keep the last known good deployment healthy and avoid external side effects from mirrored calls.

## Worked example

In a 1,000-request window a 5% live allocation gives about 50 candidate replies. At a 10% mirror rate about 100 additional requests might execute, but those responses do not become customer replies.

## Practice

In a live trial green returns 6 errors from 200 requests and blue returns 9 from 1,800. Stop if green exceeds 2%. Compute both rates, decide and state how to verify recovery.

**Answer key**

Green is at 3% and blue at 0.5%. Route live traffic back to healthy blue, verify allocation and the next error window, preserve deployment IDs and failing inputs in approved logs. The pooled 0.75% would hide the failure.

### Lab 2.15 Compare without serving

**Your turn.** A second score must never alter the sorting belt. Is a 1% live split suitable?

**Lab answer 2.15**

Even one percent can change decisions. Use isolated replay or supported mirroring with external effects disabled.

## References

- [AI-300: Lab: Testing, Rolling Out, and Reverting an Online Model](https://learningpathx.com/news/ai-300-lab-testing-rolling-out-and-reverting-an-online-model.html?utm_source=github&utm_medium=referral&utm_campaign=ai-300_study_pack&utm_content=lesson_reference__limit-the-cost-of-a-bad-release) *Guide*
- [AI-300: Readiness Checklist for AI Operations Decisions](https://learningpathx.com/news/ai-300-readiness-checklist-for-ai-operations-decisions.html?utm_source=github&utm_medium=referral&utm_campaign=ai-300_study_pack&utm_content=lesson_reference__limit-the-cost-of-a-bad-release) *Guide*
