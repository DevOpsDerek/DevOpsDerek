# How the platform fits together

A product team should be able to ship a service safely without needing the platform team in the room. Each project removes one reason they would.

## From change to running service

| Step | What happens | Where it lives |
| --- | --- | --- |
| 1. Start from a trusted base | Patched, signed images that run as a normal user | [Golden images](https://github.com/DevOpsDerek/golden-docker-images) |
| 2. Check the change | The same tested checks in every repository | [Shared workflows](https://github.com/DevOpsDerek/workflows) |
| 3. Describe the service | A few lines of settings. The platform supplies the rest | [Golden path](https://github.com/DevOpsDerek/agentic-platform-golden-paths) |
| 4. Refuse anything unsafe | The cluster checks again, even for people who skip the golden path | [Admission policy](https://github.com/DevOpsDerek/agentic-platform-golden-paths/tree/main/policies/kyverno) |
| 5. Deploy from Git | Argo CD applies the change and undoes manual ones | [Local lab](https://github.com/DevOpsDerek/kind-argocd-platform-lab) |
| 6. Notice when it breaks | Alerts on what users see, each with a runbook | [Runbook](https://github.com/DevOpsDerek/agentic-platform-golden-paths/blob/main/docs/runbook.md) |

## Two places to run it

- **On a laptop,** the [local lab](https://github.com/DevOpsDerek/kind-argocd-platform-lab) runs the whole platform for free. It is rebuilt from nothing on every change.
- **On Azure,** the [Azure platform](https://github.com/DevOpsDerek/azure-platform-terraform) provides the cluster. The [delivery platform](https://github.com/DevOpsDerek/agentic-devops) shows the simpler option, Container Apps, for a service that does not need Kubernetes.

## What has been proven

| Claim | Evidence |
| --- | --- |
| The lab builds from nothing, twice in a row | Its CI, on every change |
| Unsafe pods and outside callers are refused | Tested on a real cluster, in the golden path and lab CI |
| An outage is caught and can be fixed from the runbook | [Rehearsal write-up](https://github.com/DevOpsDerek/kind-argocd-platform-lab/blob/main/docs/incidents/2026-12-23-scaled-to-zero.md) |
| Images come from the pipeline that claims to have built them | Signatures, checked at the end of every publish |
| The Azure design refuses unsafe settings | Terraform tests with a mocked provider |
| The Azure projects work on a live subscription | **Not yet proven.**  |
| The demo service runs on the golden images | **Not yet.** It uses the public podinfo image for now |
