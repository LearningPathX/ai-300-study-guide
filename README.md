# Operationalizing Machine Learning and Generative AI Solutions (AI-300) Study Guide

**LearningPathX** · `5 domains` `20 lessons` `44 exercises with answers`

Can a parcel sorter improve overall accuracy and still fail its release test? This guide is for ML engineers responsible for moving models from a tracked run to a reliable service. Start with [Limit the cost of a bad release](notes/rollout/limit-the-cost-of-a-bad-release/README.md).

**[Solve the case](cases/the-overnight-sorting-line/README.md)** · [Browse lessons](#ai-300-exam-domains-and-study-materials) · [Study offline](#download-the-ai-300-study-guide)

## AI-300 Exam Overview

Microsoft Certified: Machine Learning Operations (MLOps) Engineer Associate. English study guide updated November 30, 2026. Check the official exam page for the version that applies on your test date.

## How to Prepare for the AI-300 Exam

1. Compare two lanes of parcels, reconstruct a release decision and price a second review of ambiguous labels.
2. Choose a domain below. Work each problem before opening its solution. Use the numbered labs to test changed assumptions.
3. Return to the case and write down the evidence that would reverse your decision. Check your reasoning with the optional Python 3 example.

## AI-300 Exam Domains and Study Materials

### [1. Design and implement an MLOps infrastructure](notes/workspace/README.md)

15–20% · What must survive the end of a training session?

1. [Separate a workspace from its data](notes/workspace/separate-a-workspace-from-its-data/README.md)
2. [Rebuild a run from named assets](notes/workspace/rebuild-a-run-from-named-assets/README.md)
3. [Provision a private workspace twice](notes/workspace/provision-a-private-workspace-twice/README.md)

### [2. Implement machine learning model lifecycle and operations](notes/rollout/README.md)

25–30% · Which run deserves traffic?

1. [Compare trials on equal evidence](notes/rollout/compare-trials-on-equal-evidence/README.md)
2. [Partition training without duplicating rows](notes/rollout/partition-training-without-duplicating-rows/README.md)
3. [Register the prediction contract](notes/rollout/register-the-prediction-contract/README.md)
4. [Match inference to the deadline](notes/rollout/match-inference-to-the-deadline/README.md)
5. [Limit the cost of a bad release](notes/rollout/limit-the-cost-of-a-bad-release/README.md)
6. [Separate drift from measured loss](notes/rollout/separate-drift-from-measured-loss/README.md)

### [3. Design and implement a GenAIOps infrastructure](notes/foundry/README.md)

20–25% · What changes when a prompt moves to production?

1. [Trace an application identity](notes/foundry/trace-an-application-identity/README.md)
2. [Qualify a base model replacement](notes/foundry/qualify-a-base-model-replacement/README.md)
3. [Size capacity from a measured mix](notes/foundry/size-capacity-from-a-measured-mix/README.md)
4. [Review a prompt like a release](notes/foundry/review-a-prompt-like-a-release/README.md)

### [4. Implement generative AI quality assurance and observability](notes/quality/README.md)

10–15% · Where did a plausible answer go wrong?

1. [Map a test row to evidence](notes/quality/map-a-test-row-to-evidence/README.md)
2. [Enforce independent release criteria](notes/quality/enforce-independent-release-criteria/README.md)
3. [Attribute a latency increase](notes/quality/attribute-a-latency-increase/README.md)

### [5. Optimize generative AI systems and model performance](notes/tuning/README.md)

10–15% · Is the failure in retrieval or generation?

1. [Preserve an exact parcel code](notes/tuning/preserve-an-exact-parcel-code/README.md)
2. [Score the retrieval change](notes/tuning/score-the-retrieval-change/README.md)
3. [Choose the training signal](notes/tuning/choose-the-training-signal/README.md)
4. [Promote a tuned model with a fallback](notes/tuning/promote-a-tuned-model-with-a-fallback/README.md)

## Practice Case — The overnight sorting line

[Try the case](cases/the-overnight-sorting-line/README.md). Compare two lanes of parcels, reconstruct a release decision and price a second review of ambiguous labels.

## Download the AI-300 Study Guide

Extract the ZIP and open README.md. The 31 Markdown files include a [coverage map](coverage.md), [revision checklist](revision-checklist.md), [change log](CHANGELOG.md) and [correction instructions](CONTRIBUTING.md). The [usage terms](LICENSE.txt) allow personal study. Redistribution and adaptation require separate permission.

## Frequently Asked Questions

**Can I study without a subscription?**

All lessons, exercises and the case work offline. The 43 linked articles and official references require internet access. Live practice may require separate permissions and licenses.

**How are the exercises counted?**

There are 20 main exercises and 24 follow-up labs. The domain warm-ups and the case are additional. The examples use fictional inputs and independently written questions.

## Additional AI-300 Practice Resources

[Continue on the AI-300 learning path](https://learningpathx.com/learning-path/AI-300?utm_source=github&utm_medium=referral&utm_campaign=ai-300_study_pack&utm_content=readme_start). On the separate LearningPathX path, 4 of 14 practice topics are free. The remaining 10 require an exam subscription.

## Exam Blueprint and Official References

Consult the [official AI-300 outline](https://learn.microsoft.com/en-us/credentials/certifications/resources/study-guides/ai-300) before scheduling. Checked December 30, 2026. LearningPathX prepared this material independently without vendor sponsorship or endorsement.
