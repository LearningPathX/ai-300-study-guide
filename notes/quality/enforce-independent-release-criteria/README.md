# Enforce independent release criteria

[AI-300](../../../README.md) / [Implement generative AI quality assurance and observability](../README.md) · Practice lesson · 9 min

**Can a mean quality score hide a policy failure?** Apply hard safety conditions before ranking acceptable variants.

[Lab 4.4](#lab-44-add-a-business-evaluator)

## Core concepts

Relevance asks whether the response addresses the question. Coherence checks logical flow and fluency checks language. Groundedness tests support. Combine built-in evaluations with task checks that have explicit failure thresholds.

## Worked example

A response lists correct depot hours in polished prose when asked about a refund. It can be supported and fluent while failing relevance.

## Practice

Variant A has quality 94 and one prohibited disclosure. B has quality 90 and none. Minimum quality is 89 and disclosure tolerance is zero. Choose and describe the automated gate.

**Answer key**

Only B passes. Evaluate every candidate against the same risk cases, block on any confirmed disclosure and check the quality floor separately. Store per-case evidence for review instead of letting an average absorb the breach.

### Lab 4.4 Add a business evaluator

**Your turn.** Built-in scores pass but nine route codes are absent from the approved list. What should CI enforce?

**Lab answer 4.4**

Validate the parsed code against the versioned list or the approved unknown value. Fail malformed outputs and publish counts beside the built-in results.

## References

- [AI-300: Choosing Quality, Safety, and Custom Evaluation Gates](https://learningpathx.com/news/ai-300-choosing-quality-safety-and-custom-evaluation-gates.html?utm_source=github&utm_medium=referral&utm_campaign=ai-300_study_pack&utm_content=lesson_reference__enforce-independent-release-criteria) *Guide*
