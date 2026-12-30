# Separate drift from measured loss

[AI-300](../../../README.md) / [Implement machine learning model lifecycle and operations](../README.md) · Practice lesson · 9 min

**Can you prove accuracy fell before labels arrive?** Compare input distributions now and performance on matched outcomes later.

[Lab 2.18](#lab-218-require-repeated-evidence)

## Core concepts

Feature drift compares current inputs with a reference window. Measure outcome quality only on records with comparable labels and sufficient follow-up. Schedule investigation and training separately from promotion.

## Worked example

A seasonal increase in oversize parcels changes the input mix. Recall inside each size band could stay constant. Compare per-band performance before changing a decision threshold.

## Practice

The oversize share rises from 10% to 24%. Labels cover only expedited parcels. An alert fires above a 10 percentage point shift. Should the model be replaced?

**Answer key**

The rise is 14 points. Alert and inspect the ingestion pipeline and seasonality. Match later outcomes by prediction ID and compare equivalent cohorts. Expedited labels alone cannot establish population loss.

### Lab 2.18 Require repeated evidence

**Your turn.** Retrain after two complete windows below 90% recall. The sequence is 88%, 94%, 89%, 87%. When is a job eligible?

**Lab answer 2.18**

After window four. The second resets the streak. Evaluate the retrained candidate independently before changing the serving allocation.

## References

- [Monitor and maintain machine learning models in production](https://learningpathx.com/material/AI-300/monitor-and-maintain-machine-learning-models-in-production.html?utm_source=github&utm_medium=referral&utm_campaign=ai-300_study_pack&utm_content=lesson_reference__separate-drift-from-measured-loss) *Material*
- [AI-300: Monitoring Drift, Actual Performance, and Retraining](https://learningpathx.com/news/ai-300-monitoring-drift-actual-performance-and-retraining.html?utm_source=github&utm_medium=referral&utm_campaign=ai-300_study_pack&utm_content=lesson_reference__separate-drift-from-measured-loss) *Guide*
