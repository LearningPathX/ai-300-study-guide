# Design and implement an MLOps infrastructure

[AI-300 home](../../README.md) · Domain 1 · 15–20% · [Browse readings](#study-resources)

**What must survive the end of a training session?** Connect workspace resources, versioned assets and repeatable deployments to the identity that will run each job.

Start with [Separate a workspace from its data](separate-a-workspace-from-its-data/README.md).

| Decision | What to establish |
| --- | --- |
| Separate a workspace from its data | Follow the job identity from its compute target through the datastore to storage. |
| Rebuild a run from named assets | Reconstruct the data, environment and component versions separately. |
| Provision a private workspace twice | Match a federated workflow identity to a narrow deployment scope. |

## Try it

A notebook reads a carton image. A scheduled job cannot. Is the image corrupt?

**Answer.** First compare the runtime identities and storage paths. One successful read already shows that the image is accessible on at least one route.

<a id="study-resources"></a>

## Explore by topic

### Separate a workspace from its data

Who actually opens a training file? Follow the job identity from its compute target through the datastore to storage.

[Practice this decision](separate-a-workspace-from-its-data/README.md) · 11 min

- [Create and manage resources in a Machine Learning workspace](https://learningpathx.com/material/AI-300/create-and-manage-resources-in-a-machine-learning-workspace.html?utm_source=github&utm_medium=referral&utm_campaign=ai-300_study_pack&utm_content=domain_reference__workspace) *Material*
- [AI-300: Designing Workspaces, Compute, Assets, and Registries](https://learningpathx.com/news/ai-300-designing-workspaces-compute-assets-and-registries.html?utm_source=github&utm_medium=referral&utm_campaign=ai-300_study_pack&utm_content=domain_reference__workspace) *Guide*
- [AI-300: Securing Azure Machine Learning Access and Networks](https://learningpathx.com/news/ai-300-securing-azure-machine-learning-access-and-networks.html?utm_source=github&utm_medium=referral&utm_campaign=ai-300_study_pack&utm_content=domain_reference__workspace) *Guide*
- [AI-300: Certification Scope and the AI Operations Role](https://learningpathx.com/news/ai-300-certification-scope-and-the-ai-operations-role.html?utm_source=github&utm_medium=referral&utm_campaign=ai-300_study_pack&utm_content=domain_reference__workspace) *Guide*

### Rebuild a run from named assets

Why did a repeat run change after a clean checkout? Reconstruct the data, environment and component versions separately.

[Practice this decision](rebuild-a-run-from-named-assets/README.md) · 11 min

- [Create and manage assets in a Machine Learning workspace](https://learningpathx.com/material/AI-300/create-and-manage-assets-in-a-machine-learning-workspace.html?utm_source=github&utm_medium=referral&utm_campaign=ai-300_study_pack&utm_content=domain_reference__workspace) *Material*

### Provision a private workspace twice

How can a deployment work without a stored client secret? Match a federated workflow identity to a narrow deployment scope.

[Practice this decision](provision-a-private-workspace-twice/README.md) · 11 min

- [Implement IaC for Machine Learning](https://learningpathx.com/material/AI-300/implement-iac-for-machine-learning.html?utm_source=github&utm_medium=referral&utm_campaign=ai-300_study_pack&utm_content=domain_reference__workspace) *Material*
- [AI-300: Lab: Automating an ML Workspace with Federated CI](https://learningpathx.com/news/ai-300-lab-automating-an-ml-workspace-with-federated-ci.html?utm_source=github&utm_medium=referral&utm_campaign=ai-300_study_pack&utm_content=domain_reference__workspace) *Guide*
- [AI-300: Choosing Official Documentation and Learning Resources](https://learningpathx.com/news/ai-300-choosing-official-documentation-and-learning-resources.html?utm_source=github&utm_medium=referral&utm_campaign=ai-300_study_pack&utm_content=domain_reference__workspace) *Guide*
