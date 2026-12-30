# Qualify a base model replacement

[AI-300](../../../README.md) / [Design and implement a GenAIOps infrastructure](../README.md) · Practice lesson · 9 min

**How do you replace a retiring model safely?** Compare task fit and operational constraints on pinned deployments.

[Lab 3.7](#lab-37-preserve-compatibility)

## Core concepts

Model availability, region, quota and the required degree of infrastructure control narrow the choices. Check whether the selected model supports a serverless offer or managed compute. Compare structured output compatibility as well as quality.

## Worked example

A smaller model is faster but omits the route code on four of 100 labels. A parser that requires a code rejects those records even when the prose sounds correct.

## Practice

A team cannot operate dedicated compute. An eligible serverless model passes 99 of 100 schema tests. Another requires managed compute and passes all. The release requires 100. Choose a migration.

**Answer key**

Neither meets both conditions. Keep the supported current deployment during remediation, validate a revised serverless candidate on a frozen suite and move a small traffic slice only after both constraints pass. Record the old version and rollback window.

### Lab 3.7 Preserve compatibility

**Your turn.** A replacement changes a numeric confidence into text. What belongs in the release test?

**Lab answer 3.7**

Validate the parsed field type with the real consumer contract and include missing values. Do not rely on visual inspection of example replies.

## References

- [Deploy and manage foundation models for production workloads](https://learningpathx.com/material/AI-300/deploy-and-manage-foundation-models-for-production-workloads.html?utm_source=github&utm_medium=referral&utm_campaign=ai-300_study_pack&utm_content=lesson_reference__qualify-a-base-model-replacement) *Material*
- [AI-300: Choosing Foundry Model Deployment Options](https://learningpathx.com/news/ai-300-choosing-foundry-model-deployment-options.html?utm_source=github&utm_medium=referral&utm_campaign=ai-300_study_pack&utm_content=lesson_reference__qualify-a-base-model-replacement) *Guide*
- [AI-300: Migrating Production Base Models Safely](https://learningpathx.com/news/ai-300-migrating-production-base-models-safely.html?utm_source=github&utm_medium=referral&utm_campaign=ai-300_study_pack&utm_content=lesson_reference__qualify-a-base-model-replacement) *Guide*
