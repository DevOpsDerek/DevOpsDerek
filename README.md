# Derek Campbell

**Principal DevOps Engineer, Glasgow.** In my own time I build open examples of how I think a good Azure platform should work: Terraform foundations, Kubernetes, GitOps, and policy that runs in the pipeline.

Azure Solutions Architect Expert · Azure Administrator Associate · [LinkedIn](https://www.linkedin.com/in/devopsderek/)

## Start here

| Project | What it shows |
| --- | --- |
| [agentic-devops](https://github.com/DevOpsDerek/agentic-devops) | A .NET API with a pipeline to Azure Container Apps: dev, test and prod, OIDC instead of stored cloud secrets, scanning, and an approval gate before production |
| [azure-platform-terraform](https://github.com/DevOpsDerek/azure-platform-terraform) | An AKS and Azure Policy reference, with tests that prove invalid policy exemptions are rejected |
| [agentic-platform-golden-paths](https://github.com/DevOpsDerek/agentic-platform-golden-paths) | A secure-by-default Helm chart, with Argo CD delivery and Kyverno admission policy |
| [workflows](https://github.com/DevOpsDerek/workflows) | Reusable GitHub Actions, called by my other repositories at pinned commits |

Also: [golden-docker-images](https://github.com/DevOpsDerek/golden-docker-images) (scanned base images with SBOMs) and [kind-argocd-platform-lab](https://github.com/DevOpsDerek/kind-argocd-platform-lab) (a local GitOps lab).

## Teaching

I mentor junior engineers at work, and share the hands-on courses I use so anyone can learn from them. Each has ten lessons or exercises to work through:

[Bash](https://github.com/DevOpsDerek/bash-beginners) · [PowerShell](https://github.com/DevOpsDerek/powershell-beginners) · [Python](https://github.com/DevOpsDerek/Python_Scripts) · [Go](https://github.com/DevOpsDerek/go-beginners) · [Rust](https://github.com/DevOpsDerek/Rust_Lessons)

## How I work

- **Make the safe route the easy route.** Security defaults belong in the template, not in a review comment.
- **Test the guardrails.** A policy without a failing test case is only a hope.
- **Use AI agents with limits.** They can propose changes; people approve and release them.

These are personal projects, built in my own time, with no employer or customer code. [How they fit together](./docs/architecture.md) · [Design decisions](./docs/decisions.md) · [Governance](./GOVERNANCE.md)
