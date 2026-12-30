# AI-300 revision checklist

Mark each decision after solving it and explaining what could change the result.

## 1. Design and implement an MLOps infrastructure (15–20%)

- [ ] [Separate a workspace from its data](notes/workspace/separate-a-workspace-from-its-data/README.md) — Who actually opens a training file?
- [ ] [Lab 1.3 Choose an idle policy](notes/workspace/separate-a-workspace-from-its-data/README.md#lab-13-choose-an-idle-policy) — A GPU pool waits unused for 20 hours each day. What should change if cold starts are acceptable?
- [ ] [Lab 1.4 Separate two grants](notes/workspace/separate-a-workspace-from-its-data/README.md#lab-14-separate-two-grants) — A scientist can submit jobs. May the job read every container?
- [ ] [Rebuild a run from named assets](notes/workspace/rebuild-a-run-from-named-assets/README.md) — Why did a repeat run change after a clean checkout?
- [ ] [Lab 1.5 Detect a mutable reference](notes/workspace/rebuild-a-run-from-named-assets/README.md#lab-15-detect-a-mutable-reference) — The data version stayed fixed while its digest changed. Which copy can substantiate the prior result?
- [ ] [Lab 1.8 Share an approved transform](notes/workspace/rebuild-a-run-from-named-assets/README.md#lab-18-share-an-approved-transform) — Two regions each have a workspace. How do you avoid two independently edited copies?
- [ ] [Provision a private workspace twice](notes/workspace/provision-a-private-workspace-twice/README.md) — How can a deployment work without a stored client secret?
- [ ] [Lab 1.12 Check a private route](notes/workspace/provision-a-private-workspace-twice/README.md#lab-112-check-a-private-route) — The deployment completes but a hosted runner cannot reach the private workspace API. Should it get Owner rights?
- [ ] [Lab 1.13 Recreate a release branch](notes/workspace/provision-a-private-workspace-twice/README.md#lab-113-recreate-a-release-branch) — A fix exists only on a laptop. How can the next build include exactly that fix?

## 2. Implement machine learning model lifecycle and operations (25–30%)

- [ ] [Compare trials on equal evidence](notes/rollout/compare-trials-on-equal-evidence/README.md) — Can a faster experiment win with a lower score?
- [ ] [Lab 2.4 Budget a sweep](notes/rollout/compare-trials-on-equal-evidence/README.md#lab-24-budget-a-sweep) — Each trial takes six minutes. Two workers are available for 18 minutes with no overhead. What hard cap fits?
- [ ] [Partition training without duplicating rows](notes/rollout/partition-training-without-duplicating-rows/README.md) — Does doubling the workers double the evidence?
- [ ] [Lab 2.6 Check worker balance](notes/rollout/partition-training-without-duplicating-rows/README.md#lab-26-check-worker-balance) — Worker A processes 80 examples and B processes 20. The two mean losses are 1 and 3. What is the per-example loss?
- [ ] [Register the prediction contract](notes/rollout/register-the-prediction-contract/README.md) — What must travel beside the model weights?
- [ ] [Lab 2.9 Cut off future events](notes/rollout/register-the-prediction-contract/README.md#lab-29-cut-off-future-events) — The request time is 11:00. A correction received at noon is backdated to 10:00. May the historical feature use it?
- [ ] [Lab 2.12 Retain a fallback](notes/rollout/register-the-prediction-contract/README.md#lab-212-retain-a-fallback) — Version 7 still receives rollback traffic. Can it be archived to tidy the registry?
- [ ] [Match inference to the deadline](notes/rollout/match-inference-to-the-deadline/README.md) — When should scoring return a job reference?
- [ ] [Lab 2.13 Detect an incomplete batch](notes/rollout/match-inference-to-the-deadline/README.md#lab-213-detect-an-incomplete-batch) — A batch accepts 90 files but writes 89 outputs under a one-output-per-file rule. Can finance close?
- [ ] [Limit the cost of a bad release](notes/rollout/limit-the-cost-of-a-bad-release/README.md) — Who receives a candidate reply?
- [ ] [Lab 2.15 Compare without serving](notes/rollout/limit-the-cost-of-a-bad-release/README.md#lab-215-compare-without-serving) — A second score must never alter the sorting belt. Is a 1% live split suitable?
- [ ] [Separate drift from measured loss](notes/rollout/separate-drift-from-measured-loss/README.md) — Can you prove accuracy fell before labels arrive?
- [ ] [Lab 2.18 Require repeated evidence](notes/rollout/separate-drift-from-measured-loss/README.md#lab-218-require-repeated-evidence) — Retrain after two complete windows below 90% recall. The sequence is 88%, 94%, 89%, 87%. When is a job eligible?

## 3. Design and implement a GenAIOps infrastructure (20–25%)

- [ ] [Trace an application identity](notes/foundry/trace-an-application-identity/README.md) — Why can a developer call a model while the app cannot?
- [ ] [Lab 3.2 Trace a second resource](notes/foundry/trace-an-application-identity/README.md#lab-32-trace-a-second-resource) — Inference works but document lookup is forbidden. Which role binding needs review?
- [ ] [Lab 3.4 Preview an environment change](notes/foundry/trace-an-application-identity/README.md#lab-34-preview-an-environment-change) — Only the project parameter changes in Git. What guards against deploying to the wrong subscription?
- [ ] [Qualify a base model replacement](notes/foundry/qualify-a-base-model-replacement/README.md) — How do you replace a retiring model safely?
- [ ] [Lab 3.7 Preserve compatibility](notes/foundry/qualify-a-base-model-replacement/README.md#lab-37-preserve-compatibility) — A replacement changes a numeric confidence into text. What belongs in the release test?
- [ ] [Size capacity from a measured mix](notes/foundry/size-capacity-from-a-measured-mix/README.md) — Can a token count alone determine provisioned capacity?
- [ ] [Review a prompt like a release](notes/foundry/review-a-prompt-like-a-release/README.md) — Did the wording fix the missing code?
- [ ] [Lab 3.11 Identify the deployed prompt](notes/foundry/review-a-prompt-like-a-release/README.md#lab-311-identify-the-deployed-prompt) — A branch moved after testing. Which identifier belongs in the release manifest?

## 4. Implement generative AI quality assurance and observability (10–15%)

- [ ] [Map a test row to evidence](notes/quality/map-a-test-row-to-evidence/README.md) — Which text should a groundedness evaluator see?
- [ ] [Lab 4.1 Test abstention](notes/quality/map-a-test-row-to-evidence/README.md#lab-41-test-abstention) — A question has no permitted source. What should its reference record include?
- [ ] [Enforce independent release criteria](notes/quality/enforce-independent-release-criteria/README.md) — Can a mean quality score hide a policy failure?
- [ ] [Lab 4.4 Add a business evaluator](notes/quality/enforce-independent-release-criteria/README.md#lab-44-add-a-business-evaluator) — Built-in scores pass but nine route codes are absent from the approved list. What should CI enforce?
- [ ] [Attribute a latency increase](notes/quality/attribute-a-latency-increase/README.md) — What consumed the extra second?
- [ ] [Lab 4.6 Interpret the tail](notes/quality/attribute-a-latency-increase/README.md#lab-46-interpret-the-tail) — Of 100 requests, 94 take 100 ms and six take 900 ms. What is nearest-rank p95?
- [ ] [Lab 4.7 Price repeated context](notes/quality/attribute-a-latency-increase/README.md#lab-47-price-repeated-context) — At one credit per thousand input tokens and three per thousand output tokens, price 6,000 in and 2,000 out. What saves two credits?

## 5. Optimize generative AI systems and model performance (10–15%)

- [ ] [Preserve an exact parcel code](notes/tuning/preserve-an-exact-parcel-code/README.md) — Why does semantic search miss a short identifier?
- [ ] [Lab 5.2 Replace a vector index](notes/tuning/preserve-an-exact-parcel-code/README.md#lab-52-replace-a-vector-index) — The new encoder produces the same vector length. Can its queries run against the old embedding space?
- [ ] [Score the retrieval change](notes/tuning/score-the-retrieval-change/README.md) — Did more useful passages reach the model?
- [ ] [Choose the training signal](notes/tuning/choose-the-training-signal/README.md) — Do reviewers know the right answer or only which reply is better?
- [ ] [Lab 5.6 Split related examples](notes/tuning/choose-the-training-signal/README.md#lab-56-split-related-examples) — Ten names are substituted into a single template and nine variants enter training. Can the tenth test generalization?
- [ ] [Promote a tuned model with a fallback](notes/tuning/promote-a-tuned-model-with-a-fallback/README.md) — When should a tuned model stay in staging?
- [ ] [Lab 5.7 Check a rare class](notes/tuning/promote-a-tuned-model-with-a-fallback/README.md#lab-57-check-a-rare-class) — A candidate improves 30 common cases but loses all five oversized examples. Can the average authorize expansion?

- [ ] [The overnight sorting line](cases/the-overnight-sorting-line/README.md) — Can a parcel sorter improve overall accuracy and still fail its release test?
