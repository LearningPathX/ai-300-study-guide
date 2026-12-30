# Choose the training signal

[AI-300](../../../README.md) / [Optimize generative AI systems and model performance](../README.md) · Practice lesson · 9 min

**Do reviewers know the right answer or only which reply is better?** Match the tuning method to the supervision available.

[Lab 5.6](#lab-56-split-related-examples)

## Core concepts

Supervised tuning uses accepted examples. Preference methods use ranked alternatives. Reinforcement approaches require a meaningful reward signal and safeguards against exploiting it. Check support for the selected model and region.

## Worked example

A reward based solely on short responses encourages an empty reply. A task check must also require a valid route or a justified request for review.

## Practice

The team has 400 paired responses with a reviewer preference but no canonical rewrite. A simulator generated near duplicates of evaluation labels. How should training proceed?

**Answer key**

Consider supported preference tuning with consistently ordered pairs. Remove contaminated examples and split by underlying scenario before generation. Check synthetic cases for factual errors, privacy and minority representation. Hold back independent human cases.

### Lab 5.6 Split related examples

**Your turn.** Ten names are substituted into a single template and nine variants enter training. Can the tenth test generalization?

**Lab answer 5.6**

Keep the whole family in one partition. A near copy in the test set rewards memorization.

## References

- [Implement advanced fine-tuning and model customization](https://learningpathx.com/material/AI-300/implement-advanced-fine-tuning-and-model-customization.html?utm_source=github&utm_medium=referral&utm_campaign=ai-300_study_pack&utm_content=lesson_reference__choose-the-training-signal) *Material*
- [AI-300: Choosing Supervised, Preference, and Reinforcement Fine-Tuning](https://learningpathx.com/news/ai-300-choosing-supervised-preference-and-reinforcement-fine-tuning.html?utm_source=github&utm_medium=referral&utm_campaign=ai-300_study_pack&utm_content=lesson_reference__choose-the-training-signal) *Guide*
- [AI-300: Qualifying Synthetic Fine-Tuning Data](https://learningpathx.com/news/ai-300-qualifying-synthetic-fine-tuning-data.html?utm_source=github&utm_medium=referral&utm_campaign=ai-300_study_pack&utm_content=lesson_reference__choose-the-training-signal) *Guide*
