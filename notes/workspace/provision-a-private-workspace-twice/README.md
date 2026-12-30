# Provision a private workspace twice

[AI-300](../../../README.md) / [Design and implement an MLOps infrastructure](../README.md) · Practice lesson · 11 min

**How can a deployment work without a stored client secret?** Match a federated workflow identity to a narrow deployment scope.

[Lab 1.12](#lab-112-check-a-private-route) · [Lab 1.13](#lab-113-recreate-a-release-branch)

## Core concepts

Bicep describes desired resources. Azure CLI can validate and deploy the template. A GitHub Actions environment can restrict who approves a production job. Federation ties a trusted workflow subject to a cloud identity. Network access is a separate prerequisite.

## Worked example

A preview changes a production subnet even though the pull request is for test. The template is shared, but the job selected the wrong parameter file. Stop before applying the plan.

## Practice

Specify the order of operations for a test workspace and a protected production workspace. Both use the same reviewed template and different resource groups.

**Answer key**

Commit template and parameter files, review the diff, bind each protected environment to its own federated identity, validate and preview the changes with Azure CLI, then deploy through Actions after approval. Verify outputs and resource scopes on a second preview.

### Lab 1.12 Check a private route

**Your turn.** The deployment completes but a hosted runner cannot reach the private workspace API. Should it get Owner rights?

**Lab answer 1.12**

Check private DNS and network reach from a permitted runner. A role change cannot create a route. Keep public access restricted.

### Lab 1.13 Recreate a release branch

**Your turn.** A fix exists only on a laptop. How can the next build include exactly that fix?

**Lab answer 1.13**

Commit the minimal change, review and merge it through Git, then build from the recorded commit. A moving branch name alone cannot identify the deployed tree.

## References

- [Implement IaC for Machine Learning](https://learningpathx.com/material/AI-300/implement-iac-for-machine-learning.html?utm_source=github&utm_medium=referral&utm_campaign=ai-300_study_pack&utm_content=lesson_reference__provision-a-private-workspace-twice) *Material*
- [AI-300: Lab: Automating an ML Workspace with Federated CI](https://learningpathx.com/news/ai-300-lab-automating-an-ml-workspace-with-federated-ci.html?utm_source=github&utm_medium=referral&utm_campaign=ai-300_study_pack&utm_content=lesson_reference__provision-a-private-workspace-twice) *Guide*
- [AI-300: Choosing Official Documentation and Learning Resources](https://learningpathx.com/news/ai-300-choosing-official-documentation-and-learning-resources.html?utm_source=github&utm_medium=referral&utm_campaign=ai-300_study_pack&utm_content=lesson_reference__provision-a-private-workspace-twice) *Guide*
