# Separate a workspace from its data

[AI-300](../../../README.md) / [Design and implement an MLOps infrastructure](../README.md) · Practice lesson · 11 min

**Who actually opens a training file?** Follow the job identity from its compute target through the datastore to storage.

[Lab 1.3](#lab-13-choose-an-idle-policy) · [Lab 1.4](#lab-14-separate-two-grants)

## Core concepts

A workspace organizes assets, jobs and compute. A datastore describes a storage location and access arrangement. With identity-based access the identity used for data access needs permission at the backing store. Compute choice affects both cost and network reach.

## Worked example

A developer reads a private folder from a workstation. An ephemeral CPU cluster resolves the same storage name but receives a permission error. The workstation result says nothing about the cluster identity.

## Practice

Design a home for nightly tabular jobs and occasional interactive debugging. Storage is shared, jobs must scale down and no developer credentials may be stored. A job gets a storage denial. What do you inspect?

**Answer key**

Use a team workspace with a datastore for the approved path, an autoscaling CPU cluster for jobs and a compute instance for interactive work. Confirm the job identity and test a narrow read grant at that path. More workers repeat the same denial.

### Lab 1.3 Choose an idle policy

**Your turn.** A GPU pool waits unused for 20 hours each day. What should change if cold starts are acceptable?

**Lab answer 1.3**

Set an appropriate minimum of zero and idle scale-down, test cold start against the queue deadline and track idle spend.

### Lab 1.4 Separate two grants

**Your turn.** A scientist can submit jobs. May the job read every container?

**Lab answer 1.4**

Submission rights cover a workspace action. Check the effective data identity and grant only the required read scope. Test denial on a neighboring container.

## References

- [Create and manage resources in a Machine Learning workspace](https://learningpathx.com/material/AI-300/create-and-manage-resources-in-a-machine-learning-workspace.html?utm_source=github&utm_medium=referral&utm_campaign=ai-300_study_pack&utm_content=lesson_reference__separate-a-workspace-from-its-data) *Material*
- [AI-300: Designing Workspaces, Compute, Assets, and Registries](https://learningpathx.com/news/ai-300-designing-workspaces-compute-assets-and-registries.html?utm_source=github&utm_medium=referral&utm_campaign=ai-300_study_pack&utm_content=lesson_reference__separate-a-workspace-from-its-data) *Guide*
- [AI-300: Securing Azure Machine Learning Access and Networks](https://learningpathx.com/news/ai-300-securing-azure-machine-learning-access-and-networks.html?utm_source=github&utm_medium=referral&utm_campaign=ai-300_study_pack&utm_content=lesson_reference__separate-a-workspace-from-its-data) *Guide*
- [AI-300: Certification Scope and the AI Operations Role](https://learningpathx.com/news/ai-300-certification-scope-and-the-ai-operations-role.html?utm_source=github&utm_medium=referral&utm_campaign=ai-300_study_pack&utm_content=lesson_reference__separate-a-workspace-from-its-data) *Guide*
