# Derek Campbell

**Principal DevOps Engineer. Platform engineering on Azure and Kubernetes. Glasgow.**

I have worked in IT for 20 years, 15 of them in DevOps and platform roles. I build platforms where the safe way to ship is also the easy way, and I test that the safety actually works.

Azure Solutions Architect Expert · Azure Administrator Associate · [LinkedIn](https://www.linkedin.com/in/devopsderek/)

## Start here

**[A full outage that Argo CD reported as healthy](https://github.com/DevOpsDerek/kind-argocd-platform-lab/blob/main/docs/incidents/2026-12-23-scaled-to-zero.md)** is a two-minute read. I took a service down on purpose, and the deployment tool saw nothing wrong. An alert caught it in 117 seconds and the runbook fixed it in 7. The rehearsal now runs on every change to the lab.

## The platform

These projects fit together as one platform. Each works on its own too.

| Project | The problem it solves |
| --- | --- |
| **[Platform golden path](https://github.com/DevOpsDerek/platform-golden-paths)** | Teams want to ship without becoming Kubernetes security experts. They write a few lines of settings and get security, scaling, alerts and a runbook |
| **[Local platform lab](https://github.com/DevOpsDerek/kind-argocd-platform-lab)** | You cannot trust a platform you have never seen fail. One command builds it with GitOps, and another breaks it |
| **[Azure platform](https://github.com/DevOpsDerek/azure-platform-terraform)** | A new cluster is rarely secure by default. Terraform modules for AKS, Key Vault and policy, with tests that refuse unsafe settings |
| **[Azure delivery platform](https://github.com/DevOpsDerek/azure-delivery-platform)** | Pipelines often hold more access than anyone realises. This one stores no cloud passwords, and each environment can change only its own resources |
| **[Golden images](https://github.com/DevOpsDerek/golden-docker-images)** | Base images go stale quietly. These are signed, run as a normal user, and stop building when a version loses support |
| **[Shared workflows](https://github.com/DevOpsDerek/workflows)** | Copied pipelines drift apart. One tested set, used across these projects |

```mermaid
flowchart LR
    team[Product team] -->|a few settings| path[Golden path]
    flows[Shared workflows] -->|check| path
    images[Golden images] -.->|next step| path
    path -->|GitOps| lab[Local lab]
    path -.->|next step| aks[Azure platform]
    lab -->|rehearsed outage| learn[Better alerts<br/>and runbooks]
    learn --> path
```

The Kubernetes projects run from start to finish on every change. The Azure projects are tested without a live subscription. Deploying them, and building the demo service on the golden images, come next.

## Skills

| Area | What I work with |
| --- | --- |
| **Azure and Terraform** | AKS, Container Apps, Key Vault, Azure Policy, Entra ID, tested modules |
| **Kubernetes and GitOps** | Argo CD, Helm, Kyverno, network policy, autoscaling |
| **CI/CD and supply chain** | GitHub Actions, OIDC sign-in, image signing, SBOMs, staged releases |
| **Monitoring and incidents** | Prometheus, Grafana, OpenTelemetry, error targets, runbooks, outage rehearsals |
| **Scripting** | Bash, PowerShell, Python, Go |

## How I work

- **Make the safe way the easy way.** If people have to work around the platform, the platform is wrong.
- **Prove the guardrail.** A control nobody has tried to break is only a hope. Mine have tests that try.
- **Write down why.** Each project records its decisions, what was given up, and when to choose differently.
- **Leave people able to run it without me.** That means runbooks, clear errors and teaching.

More on [how the platform fits together](docs/architecture.md) and [the decisions behind it](docs/decisions.md).

## Teaching

I mentor junior engineers at work, and share the hands-on courses I use so anyone can learn from them. Each has ten lessons or exercises:

[Bash](https://github.com/DevOpsDerek/bash-beginners) · [PowerShell](https://github.com/DevOpsDerek/powershell-beginners) · [Python](https://github.com/DevOpsDerek/Python_Scripts) · [Go](https://github.com/DevOpsDerek/go-beginners) · [Rust](https://github.com/DevOpsDerek/Rust_Lessons)

---

These are personal projects, built in my own time, with no employer or customer code.
