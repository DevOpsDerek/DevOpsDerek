# How versions are kept supported

A platform goes stale when nobody notices. These rules decide what is supported, how often it is reviewed, and what happens when support ends.

| Part | What is supported | Reviewed | When support ends |
| --- | --- | --- | --- |
| **Container images** | Versions that their maker still supports | Rebuilt monthly | The build fails until the version is removed. This is [enforced](https://github.com/DevOpsDerek/golden-docker-images/blob/main/images.json) |
| **Kubernetes** | A version that AKS still supports, about a year each | Quarterly. Patches are automatic | Upgrade before the end date. This relies on a person |
| **Cluster add-ons,** such as Argo CD and Kyverno | The current release | Quarterly | The [lab](https://github.com/DevOpsDerek/kind-argocd-platform-lab) tests the upgrade first |
| **Helm charts** | The current version | With each change | Breaking changes need a new major version and steps to move |
| **Terraform providers** | The version in the lock file | Monthly | Major versions are upgraded on purpose, never automatically |

## Exceptions

Sometimes an old version has to stay for a while. Record it in an issue with:

- what it affects, and why it is needed
- what reduces the risk in the meantime
- who owns it
- an end date, no more than 90 days away, or 30 for a security problem

An exception cannot be renewed without a new review.

## Example

[This Helm upgrade example](../examples/helm-upgrade/README.md) checks what changes between two versions of a chart before anything is deployed.

## What is worth measuring

These would show whether a platform is working. They are not measured yet, because one person's projects do not produce meaningful numbers.

- **Use:** how many services are on the golden path, out of all that could be
- **Problems caught early:** policy failures found before a change is merged
- **Trust in the pipeline:** how often checks pass on the main branch, and why they fail when they do
