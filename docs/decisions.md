# Decisions behind the platform

These apply across the projects. Each repository also records its own.

## 1. The golden path is optional, but the rules are not

Teams can leave the golden path when they have a good reason. The cluster still enforces the security rules, so leaving it means more work, not less safety.

**The cost:** two places to keep in step. The golden path's tests check its own output against the policy.

## 2. Git is the only way in

Argo CD applies what is in Git and undoes anything else. This gives one history and one way to roll back.

**The cost:** it can only undo what Git describes. The [first outage rehearsal](https://github.com/DevOpsDerek/kind-argocd-platform-lab/blob/main/docs/incidents/2026-12-23-scaled-to-zero.md) found a case where it did nothing during a full outage. That is why alerts watch the service rather than the deployment tool.

## 3. No stored cloud passwords

Pipelines sign in with short-lived identities, limited to one repository and environment. Workloads do the same.

**The cost:** more setup at the start, which each project scripts or documents.

## 4. Test that each control can fail

For every rule, there is a test that breaks it. This has already found real problems:

- A security policy that never loaded, while its tests reported success
- A check that refused every valid policy exemption, unnoticed because only invalid ones had been tested

**The cost:** more test code than policy code.

## 5. Unsupported versions stop the build

The image build fails when a version passes its end-of-support date. Someone then has to decide, rather than nobody noticing.

**The cost:** a build can break on a day when nothing changed. That is the point.

## 6. AI can propose, but people decide

Assistants can help to write code and suggest changes. They cannot merge, deploy or change infrastructure, and the optional agent workflows are off by default.
