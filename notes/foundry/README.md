# Design and implement a GenAIOps infrastructure

[AI-300 home](../../README.md) · Domain 3 · 20–25% · [Browse readings](#study-resources)

**What changes when a prompt moves to production?** Design a Foundry project boundary, compare model capacity and version the instructions deployed with each application.

Start with [Trace an application identity](trace-an-application-identity/README.md).

| Decision | What to establish |
| --- | --- |
| Trace an application identity | Trace the project's endpoint, role assignment and network path for the runtime identity. |
| Qualify a base model replacement | Compare task fit and operational constraints on pinned deployments. |
| Size capacity from a measured mix | Benchmark the chosen deployment with realistic arrival patterns and prompt lengths. |
| Review a prompt like a release | Change one versioned variable at a time and pair the results by example. |

## Try it

Two applications share a model name but produce different replies. What belongs in the comparison?

**Answer.** Pin the actual deployment version, prompt, supplied context and generation settings. A product name cannot identify a reproducible request.

<a id="study-resources"></a>

## Explore by topic

### Trace an application identity

Why can a developer call a model while the app cannot? Trace the project's endpoint, role assignment and network path for the runtime identity.

[Practice this decision](trace-an-application-identity/README.md) · 11 min

- [Implement Foundry environments and platform configuration](https://learningpathx.com/material/AI-300/implement-foundry-environments-and-platform-configuration.html?utm_source=github&utm_medium=referral&utm_campaign=ai-300_study_pack&utm_content=domain_reference__foundry) *Material*
- [AI-300: Provisioning Foundry Resources and Projects](https://learningpathx.com/news/ai-300-provisioning-foundry-resources-and-projects.html?utm_source=github&utm_medium=referral&utm_campaign=ai-300_study_pack&utm_content=domain_reference__foundry) *Guide*
- [AI-300: Securing Foundry Identities and Private Connectivity](https://learningpathx.com/news/ai-300-securing-foundry-identities-and-private-connectivity.html?utm_source=github&utm_medium=referral&utm_campaign=ai-300_study_pack&utm_content=domain_reference__foundry) *Guide*

### Qualify a base model replacement

How do you replace a retiring model safely? Compare task fit and operational constraints on pinned deployments.

[Practice this decision](qualify-a-base-model-replacement/README.md) · 9 min

- [Deploy and manage foundation models for production workloads](https://learningpathx.com/material/AI-300/deploy-and-manage-foundation-models-for-production-workloads.html?utm_source=github&utm_medium=referral&utm_campaign=ai-300_study_pack&utm_content=domain_reference__foundry) *Material*
- [AI-300: Choosing Foundry Model Deployment Options](https://learningpathx.com/news/ai-300-choosing-foundry-model-deployment-options.html?utm_source=github&utm_medium=referral&utm_campaign=ai-300_study_pack&utm_content=domain_reference__foundry) *Guide*
- [AI-300: Migrating Production Base Models Safely](https://learningpathx.com/news/ai-300-migrating-production-base-models-safely.html?utm_source=github&utm_medium=referral&utm_campaign=ai-300_study_pack&utm_content=domain_reference__foundry) *Guide*

### Size capacity from a measured mix

Can a token count alone determine provisioned capacity? Benchmark the chosen deployment with realistic arrival patterns and prompt lengths.

[Practice this decision](size-capacity-from-a-measured-mix/README.md) · 7 min

- [AI-300: Sizing Provisioned Throughput and Checking Capacity](https://learningpathx.com/news/ai-300-sizing-provisioned-throughput-and-checking-capacity.html?utm_source=github&utm_medium=referral&utm_campaign=ai-300_study_pack&utm_content=domain_reference__foundry) *Guide*

### Review a prompt like a release

Did the wording fix the missing code? Change one versioned variable at a time and pair the results by example.

[Practice this decision](review-a-prompt-like-a-release/README.md) · 9 min

- [Implement prompt versioning and management with source control](https://learningpathx.com/material/AI-300/implement-prompt-versioning-and-management-with-source-control.html?utm_source=github&utm_medium=referral&utm_campaign=ai-300_study_pack&utm_content=domain_reference__foundry) *Material*
- [AI-300: Versioning Prompts and Comparing Variants with Git](https://learningpathx.com/news/ai-300-versioning-prompts-and-comparing-variants-with-git.html?utm_source=github&utm_medium=referral&utm_campaign=ai-300_study_pack&utm_content=domain_reference__foundry) *Guide*
