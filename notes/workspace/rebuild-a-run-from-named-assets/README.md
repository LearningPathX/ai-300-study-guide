# Rebuild a run from named assets

[AI-300](../../../README.md) / [Design and implement an MLOps infrastructure](../README.md) · Practice lesson · 11 min

**Why did a repeat run change after a clean checkout?** Reconstruct the data, environment and component versions separately.

[Lab 1.5](#lab-15-detect-a-mutable-reference) · [Lab 1.8](#lab-18-share-an-approved-transform)

## Core concepts

A data asset records a reference. Replacing bytes at that location can defeat reproducibility. An environment captures runtime dependencies. A component specifies inputs, outputs and execution logic. A registry shares approved versions across workspaces.

## Worked example

Both jobs record data version 5, but the source file was overwritten on Tuesday. Comparing job IDs will not recover Monday's rows. A dated immutable export and recorded digest would.

A simple manifest makes the changed dependency visible. This local comparison tests identifiers only. Use immutable references for real artifacts.

```python
training = {"data": "mon-07", "image": "env-4", "transform": "sort-2"}
replay = {"data": "tue-08", "image": "env-4", "transform": "sort-2"}
changed = [k for k in training if training[k] != replay.get(k)]
assert changed == ["data"]
```

## Practice

The test team has the same script but a newer library and no record of which transform ran. Specify a reusable handoff with a verifiable input.

**Answer key**

Record an immutable input snapshot, a pinned environment including base image and a versioned transform component with typed input and output. Run a tiny known carton through it and compare the output with the training run.

### Lab 1.5 Detect a mutable reference

**Your turn.** The data version stayed fixed while its digest changed. Which copy can substantiate the prior result?

**Lab answer 1.5**

Recover the immutable snapshot matching the training digest. Creating a new version of current bytes cannot recreate the original.

### Lab 1.8 Share an approved transform

**Your turn.** Two regions each have a workspace. How do you avoid two independently edited copies?

**Lab answer 1.8**

Publish the reviewed component and its environment to a registry accessible in both regions. Reference explicit versions and verify the destination can still read its own input.

## References

- [Create and manage assets in a Machine Learning workspace](https://learningpathx.com/material/AI-300/create-and-manage-assets-in-a-machine-learning-workspace.html?utm_source=github&utm_medium=referral&utm_campaign=ai-300_study_pack&utm_content=lesson_reference__rebuild-a-run-from-named-assets) *Material*
