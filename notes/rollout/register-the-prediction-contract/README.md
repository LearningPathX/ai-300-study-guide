# Register the prediction contract

[AI-300](../../../README.md) / [Implement machine learning model lifecycle and operations](../README.md) · Practice lesson · 11 min

**What must travel beside the model weights?** Preserve feature lookup rules, model signature and the evaluation evidence.

[Lab 2.9](#lab-29-cut-off-future-events) · [Lab 2.12](#lab-212-retain-a-fallback)

## Core concepts

An MLflow model includes its flavor and dependencies. Record the feature retrieval specification, entity keys and observation time. A model signature can detect a type mismatch while accepting a semantically wrong value.

## Worked example

A training feature counts claims before pickup. A serving lookup includes refunds posted the next day. Both return integers. Replaying at the pickup timestamp reveals the leak.

## Practice

Model A has 95 correct out of 100 overall but only 5 correct out of 10 oversize parcels. Every size needs at least 80%. Which artifact should enter production?

**Answer key**

Save the candidate with its point-in-time feature specification and MLflow run reference for review. It fails the oversize requirement at 50%. Registration records a version. It does not confer release approval. Inspect representation and feature availability by group.

### Lab 2.9 Cut off future events

**Your turn.** The request time is 11:00. A correction received at noon is backdated to 10:00. May the historical feature use it?

**Lab answer 2.9**

Exclude it if it was unavailable at prediction time. Reproduce the information the online service actually had at eleven.

### Lab 2.12 Retain a fallback

**Your turn.** Version 7 still receives rollback traffic. Can it be archived to tidy the registry?

**Lab answer 2.12**

Keep it available and tested until consumers and rollback obligations end. Archive the retired version under retention policy with its lineage intact.

## References

- [AI-300: Packaging and Qualifying Registered ML Models](https://learningpathx.com/news/ai-300-packaging-and-qualifying-registered-ml-models.html?utm_source=github&utm_medium=referral&utm_campaign=ai-300_study_pack&utm_content=lesson_reference__register-the-prediction-contract) *Guide*
- [Implement model registration and versioning](https://learningpathx.com/material/AI-300/implement-model-registration-and-versioning.html?utm_source=github&utm_medium=referral&utm_campaign=ai-300_study_pack&utm_content=lesson_reference__register-the-prediction-contract) *Material*
