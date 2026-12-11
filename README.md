# Entra Baseline · Microsoft Entra ID hardening as code

**Your tenant hardened in 3 days, kept hardened every week, with proof for your auditor.**

Built and maintained by [AMALOR](https://amalor.ai).

> **About this repository**
> This is a showcase, not a ready-to-use solution. It explains how the baseline works and shows illustrative examples. The examples are incomplete on purpose and were generated against a test environment.
>
> **Do not deploy the example policies as they are.** Every tenant is different: licenses, service accounts, legacy applications, external partners and existing policies all change what is safe. Conditional Access applied without an assessment and a report-only phase can lock users, or administrators, out of their tenant.
>
> The full module, the complete baseline and the delivery process are private and provided as a service, starting with a read-only assessment of your tenant.

---

## Planned: self-service check (waitlist)

We are considering a self-service check of your Microsoft 365 identity setup with a report in German. It is **not available yet**; nothing is sold today. If that is useful to you, you can join the waitlist (German page): [amalor.ai/de/security-warteliste](https://amalor.ai/de/security-warteliste/?utm_source=github&utm_medium=readme&utm_campaign=wl-2026-12&utm_content=showcase-readme).

---

## The problem

Most Microsoft 365 tenants in the Mittelstand were set up years ago and hardened by hand, if at all:

- Conditional Access policies clicked together, undocumented, with silent exceptions
- Emergency ("break-glass") accounts missing, or excluded from nothing, or excluded from everything
- Helpdesk staff with tenant-wide admin rights because scoping was "too complicated"
- No one notices when a setting changes, until the auditor, the cyber insurer or an attacker does

NIS2, cyber insurance questionnaires and Copilot rollouts all ask the same question: *can you show that your identity setup is secure and stays that way?*

## What the baseline does

| Pack | Outcome |
|---|---|
| **Emergency access** | Two cloud-only break-glass accounts, excluded from every baseline policy through one protected group. Checked every week. |
| **Conditional Access** | A small, opinionated set of policies: MFA for admins and all users, legacy authentication blocked, Azure management and device registration protected. |
| **Delegation** | Administrative units per site or subsidiary, helpdesk rights scoped to their own users, sensitive accounts in a restricted management unit. |
| **Drift monitoring** | A weekly report of everything that changed against the approved baseline. |

See [`examples/sample-drift-report.md`](examples/sample-drift-report.md) for what a client receives after a normal week: someone added a temporary admin to the break-glass group, an exclusion was changed by hand, and a policy was enforced without approval.

## How it is built

- **Baseline as data.** Every policy is a JSON file, versioned and reviewed like code. Example: [`examples/CA003-require-mfa-all-users.json`](examples/CA003-require-mfa-all-users.json)
- **One config per client.** No client-specific code. What differs per client is a validated config file: [`examples/client.example.json`](examples/client.example.json) against [`examples/client-config.schema.json`](examples/client-config.schema.json)
- **Runs from a pipeline, not a laptop.** GitHub Actions signs in to the client tenant with federated credentials. No passwords or secrets are stored anywhere. Details in [`docs/architecture.md`](docs/architecture.md).

## Safety rules (enforced in code, covered by tests)

1. **Report before change.** Every engagement starts with a read-only gap report.
2. **Report-only first.** New Conditional Access policies are always created in report-only mode. Enforcement happens per policy, only after the client approves it in writing.
3. **Never loosen.** If a policy is stricter in the tenant than in the baseline, it is flagged, never weakened automatically.
4. **No emergency access, no changes.** If break-glass checks fail, Conditional Access changes are blocked.
5. **No deletes.** Only objects prefixed `AMALOR-` are created or updated. Nothing else in the tenant is touched.
6. **Four eyes.** Every change to a client tenant needs approval from a second person.
7. **Client keeps control.** Deleting two app registrations ends all access. Everything created keeps working without us.

## Engagement

| | |
|---|---|
| **Onboarding** | Workshop, gap report, apply in report-only, enforcement review after 7 days. Fixed scope, fixed price. |
| **Monitoring** | Weekly drift report, quarterly baseline updates, break-glass test with your team. Monthly fee. |
| **Requirements** | Microsoft Entra ID P1 for all users |

Remote, in German, English or Russian.

**Contact:** [amalor.ai](https://amalor.ai)

---

© AMALOR. The files in `examples/` may be reused under the MIT license (see `LICENSE`). The Entra Baseline module is proprietary and not part of this repository.
