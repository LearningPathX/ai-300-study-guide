# Promote a tuned model with a fallback

[AI-300](../../../README.md) / [Optimize generative AI systems and model performance](../README.md) · Practice lesson · 9 min

**When should a tuned model stay in staging?** Compare its gains with safety, cost and performance limits.

[Lab 5.7](#lab-57-check-a-rare-class)

## Core concepts

Record base version, training data revision, tuning job and evaluator configuration. Maintain a tested previous deployment. Monitor group quality and response cost once the new deployment receives traffic.

## Worked example

A candidate reduces formatting errors from eight to two per hundred, yet doubles review cost. A format metric alone cannot authorize the change.

## Practice

A tuned model raises accuracy from 91% to 95%. Median latency rises from 500 to 850 ms against a 750 ms limit. Decide and define the next experiment.

**Answer key**

Hold promotion. Compare traces and output lengths, test a smaller response budget on the same suite and retain the baseline. Only a passing candidate should enter a limited rollout with a rollback threshold and named owner.

### Lab 5.7 Check a rare class

**Your turn.** A candidate improves 30 common cases but loses all five oversized examples. Can the average authorize expansion?

**Lab answer 5.7**

Apply the group minimum separately and collect more representative examples. Retain the old route for unsupported cases.

## References

- [AI-300: Promoting and Operating Fine-Tuned Models](https://learningpathx.com/news/ai-300-promoting-and-operating-fine-tuned-models.html?utm_source=github&utm_medium=referral&utm_campaign=ai-300_study_pack&utm_content=lesson_reference__promote-a-tuned-model-with-a-fallback) *Guide*
