# The overnight sorting line

[AI-300 home](../../README.md) / [Optimize generative AI systems and model performance](../../notes/tuning/README.md)

**20-minute case** · Fictional records · Paper or Python 3

At a parcel depot the belt controller reads one prediction per parcel. Green also drafts an explanation for the clerk. At noon the manager wants to retire blue. All recorded outcomes below are mature, and both classifiers scored exactly the same parcels in replay.

## Evidence at noon

| Lane | Parcels | Blue correct | Green correct |
| --- | ---: | ---: | ---: |
| Standard | 900 | 855 | 882 |
| Oversize | 100 | 94 | 87 |

Green must reach 95% overall and 90% on each lane. The explanation service must cite the correct clause on at least 19 of 20 reviewed cases with no invented exception. It cited 18 correctly, abstained once and invented one exception. The approved clause was absent from the retrieved passages in both failures. A separate live trial sends 5% to green. The last 200 green replies include three timeouts against a maximum of 1%. Blue remains healthy.

The desk also proposes a second human check on 40 ambiguous labels per shift. Each takes 90 seconds at 24 credits per hour. The shift budget for this check is 30 credits.

## Write the shift handoff

1. Show both overall scores and the change in the number of errors on oversized parcels. State which population each denominator represents.
2. Decide where to send the next live request. Record one check that would prove your change worked.
3. Separate the evidence needed to repair retrieval from the evidence needed to release the classifier. Define a test in which one change can be credited.

4. Does the proposed review fit the budget? Determine the maximum whole labels affordable and explain whether this waives a release condition.

## Reference solution

Blue scores 949 out of 1,000. Green scores 969, a gain of two percentage points. Oversize errors rise from six to thirteen. At 87% that lane fails the floor even though 96.9% overall clears the first hurdle. The three live timeouts give 1.5%. Do not divide by the 1,000 replay records.

Return the live allocation to healthy blue. Check deployment IDs and timeout rates on the following live window. Retain the green run, feature contract, lane labels and threshold decisions. Validate any new training candidate on held-out parcels from both lanes.

Keep automatic explanations off. Citation success is 90% and the invented exception is independently disqualifying. With the prompt and generator fixed, replay the two failures against corrected retrieval and inspect the returned clause. Then test missing evidence with a required abstention. A successful retrieval repair cannot establish classifier readiness.

The review takes 3,600 seconds, or one hour, and costs 24 credits. Each label costs 0.6 credits. The budget covers 50 labels, ten above the planned load. This buys temporary review capacity. It changes none of the model, timeout or explanation thresholds.

## Offline check

Change one gate at a time. Repairing the weak lane alone must leave the other blockers visible.

```python
assert 40 * 90 * 24 == 24 * 3600
assert (30 * 3600) // (90 * 24) == 50

def blockers(large, timeouts, cited, inventions):
    failed = []
    if 882 + large < 950 or large < 90:
        failed.append("classifier")
    if timeouts > 2:
        failed.append("live")
    if cited < 19 or inventions:
        failed.append("explanations")
    return failed

assert blockers(87, 3, 18, 1) == ["classifier", "live", "explanations"]
assert blockers(90, 3, 18, 1) == ["live", "explanations"]
assert blockers(90, 2, 19, 0) == []
```

## Further reading

[AI-300: Lab: Testing, Rolling Out, and Reverting an Online Model](https://learningpathx.com/news/ai-300-lab-testing-rolling-out-and-reverting-an-online-model.html?utm_source=github&utm_medium=referral&utm_campaign=ai-300_study_pack&utm_content=case_review)
