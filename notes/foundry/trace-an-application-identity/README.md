# Trace an application identity

[AI-300](../../../README.md) / [Design and implement a GenAIOps infrastructure](../README.md) · Practice lesson · 11 min

**Why can a developer call a model while the app cannot?** Trace the project's endpoint, role assignment and network path for the runtime identity.

[Lab 3.2](#lab-32-trace-a-second-resource) · [Lab 3.4](#lab-34-preview-an-environment-change)

## Core concepts

Use separate project settings for test and production. Record which resource hosts each model. Assign only required inference and retrieval actions to the application managed identity. Check network reach before debugging authorization.

## Worked example

A test app resolves a production hostname to an unreachable public address. Changing the app role leaves name resolution unchanged.

## Practice

A template deployed two Foundry projects. The production app reaches its private endpoint but receives a permission denial. A human owner succeeds. Give an ordered check.

**Answer key**

Compare project and deployment IDs with Bicep outputs, confirm private resolution from the app, identify the managed identity actually obtaining the token and verify its data role at the intended scope. Repeat a minimal permitted call.

### Lab 3.2 Trace a second resource

**Your turn.** Inference works but document lookup is forbidden. Which role binding needs review?

**Lab answer 3.2**

Trace the identity presented to the search service and verify its index read scope. An inference role does not authorize retrieval.

### Lab 3.4 Preview an environment change

**Your turn.** Only the project parameter changes in Git. What guards against deploying to the wrong subscription?

**Lab answer 3.4**

Select and verify the Azure CLI account and target scope, preview the Bicep deployment with the reviewed parameters and compare resource IDs before applying.

## References

- [Implement Foundry environments and platform configuration](https://learningpathx.com/material/AI-300/implement-foundry-environments-and-platform-configuration.html?utm_source=github&utm_medium=referral&utm_campaign=ai-300_study_pack&utm_content=lesson_reference__trace-an-application-identity) *Material*
- [AI-300: Provisioning Foundry Resources and Projects](https://learningpathx.com/news/ai-300-provisioning-foundry-resources-and-projects.html?utm_source=github&utm_medium=referral&utm_campaign=ai-300_study_pack&utm_content=lesson_reference__trace-an-application-identity) *Guide*
- [AI-300: Securing Foundry Identities and Private Connectivity](https://learningpathx.com/news/ai-300-securing-foundry-identities-and-private-connectivity.html?utm_source=github&utm_medium=referral&utm_campaign=ai-300_study_pack&utm_content=lesson_reference__trace-an-application-identity) *Guide*
