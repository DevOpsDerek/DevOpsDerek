---
name: prove-guardrails
description: Check that a security policy, validation rule, alert or CI check really works by breaking it on purpose. Use when adding or reviewing a Kyverno policy, Terraform validation, Azure Policy, alert rule or required check.
---

# Prove the guardrail

A passing test shows only that the test passed. Before trusting a control, show that it can fail.

## Steps

1. **State the promise** in one sentence, such as "pods in this namespace cannot run as root".
2. **Check that the control loads.** Look for the number of rules or tests that ran. Zero rules with no errors is a failure.
3. **Test something valid.** It must be accepted. A control that refuses everything looks secure until someone needs it.
4. **Test one broken thing at a time.** An example that breaks three rules cannot show which one caught it.
5. **Weaken the control on purpose.** Remove or loosen each rule, and confirm that a test fails. Then put it back.
6. **Try it where it will run.** A policy tested offline can still miss in a cluster, for example because a label is wrong.

## Known traps

- **Kyverno** skips a policy file with a duplicate key, and says nothing.
- **Kyverno's test command** counts an excluded rule as a pass. Count the exclusions.
- **Kyverno 1.13** can report a mismatch as a pass. Use a current version.
- **Terraform's `replace`** treats text between two slashes as a regular expression.
- **Defaults run first.** A namespace's default limits are added before an admission policy looks, so a "missing limits" rule may never fire.
- **Autoscaled replicas are not in Git,** so Argo CD will not restore a service that was scaled to zero.

## Report

List each rule, the test that proves it, and what happened when you weakened it. Name anything you could not test.
