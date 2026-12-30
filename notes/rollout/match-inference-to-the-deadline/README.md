# Match inference to the deadline

[AI-300](../../../README.md) / [Implement machine learning model lifecycle and operations](../README.md) · Practice lesson · 9 min

**When should scoring return a job reference?** Choose the interface by the time the caller can wait and how it retrieves results.

[Lab 2.13](#lab-213-detect-an-incomplete-batch)

## Core concepts

Managed online inference serves individual requests synchronously. A batch endpoint starts an asynchronous job against inputs and writes outputs. Test the schema and preprocessing with a known sample before interpreting latency.

## Worked example

A kiosk needs a routing decision before its belt advances. A nightly recount of closed shipments can finish in an output folder by dawn.

## Practice

A mobile app needs one immediate result. Finance sends 90 files overnight. The app test sends a string where the signature expects a number. Choose the two routes and first diagnostic.

**Answer key**

Use online serving for the app and a batch job for the files. Replay a known valid numeric input against the selected deployment, then compare the rejected payload with the signature and scoring logs. Scaling out cannot correct a type.

### Lab 2.13 Detect an incomplete batch

**Your turn.** A batch accepts 90 files but writes 89 outputs under a one-output-per-file rule. Can finance close?

**Lab answer 2.13**

Reconcile input keys with successful outputs and inspect the missing item. Job acceptance cannot attest to complete results.

## References

- [Deploy machine learning models for production environments](https://learningpathx.com/material/AI-300/deploy-machine-learning-models-for-production-environments.html?utm_source=github&utm_medium=referral&utm_campaign=ai-300_study_pack&utm_content=lesson_reference__match-inference-to-the-deadline) *Material*
- [AI-300: Choosing Online and Batch Inference](https://learningpathx.com/news/ai-300-choosing-online-and-batch-inference.html?utm_source=github&utm_medium=referral&utm_campaign=ai-300_study_pack&utm_content=lesson_reference__match-inference-to-the-deadline) *Guide*
