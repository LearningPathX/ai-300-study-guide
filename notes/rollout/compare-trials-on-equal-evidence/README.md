# Compare trials on equal evidence

[AI-300](../../../README.md) / [Implement machine learning model lifecycle and operations](../README.md) · Practice lesson · 9 min

**Can a faster experiment win with a lower score?** Rank eligible trials against the same split and cost limit.

[Lab 2.4](#lab-24-budget-a-sweep)

## Core concepts

Explore in a notebook, then move preprocessing and fitting into a parameterized script. Log data version, split, seed, parameters and metrics with MLflow. AutoML explores suitable candidates. A sweep varies declared parameters within a budget.

## Worked example

A depth sweep yields recall 0.93 in 14 minutes or 0.91 in 7. A ten-minute limit excludes the deeper run even before a tie breaker.

## Practice

A notebook reports 0.96 on training rows. AutoML reports 0.92 on a fixed validation fold. A scripted baseline scores 0.89 on that fold. What can be ranked and what should be logged?

**Answer key**

Rank the comparable validation results with AutoML ahead. Re-run the notebook logic as a script on the same split. Track all runs with the same metric definition, input version and runtime. Reserve test labels for the selected candidate.

### Lab 2.4 Budget a sweep

**Your turn.** Each trial takes six minutes. Two workers are available for 18 minutes with no overhead. What hard cap fits?

**Lab answer 2.4**

At most six trials, three per worker. Set concurrency and total trial limits separately. In practice reserve time for startup and logging.

## References

- [AI-300: Choosing and Comparing Training Experiments](https://learningpathx.com/news/ai-300-choosing-and-comparing-training-experiments.html?utm_source=github&utm_medium=referral&utm_campaign=ai-300_study_pack&utm_content=lesson_reference__compare-trials-on-equal-evidence) *Guide*
- [Orchestrate model training](https://learningpathx.com/material/AI-300/orchestrate-model-training.html?utm_source=github&utm_medium=referral&utm_campaign=ai-300_study_pack&utm_content=lesson_reference__compare-trials-on-equal-evidence) *Material*
