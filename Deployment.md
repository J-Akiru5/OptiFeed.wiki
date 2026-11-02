> **Generated mirror — do not edit this page.**
> Source: [`docs/deployment-workflow.md`](https://github.com/J-Akiru5/OptiFeed/blob/09be626/docs/deployment-workflow.md) at `09be626` (2026-11-02).
> The deployment matrix is authoritative in ADR-0001; this page links to it rather than restating it.
> Open a pull request against `develop` to change the canonical file.

# Deployment

| Branch | Role | Deploys? |
| --- | --- | --- |
| `develop` | Integration; every task lands here first | No — validation only |
| `staging` | Release candidate and preview | Yes — preview, with production credentials |
| `main` | Production | Yes — production |

Only the owner promotes `develop → staging → main`. Agents stop at `develop`.

## Read

| Document | Why |
| --- | --- |
| [CONTRIBUTING.md](https://github.com/J-Akiru5/OptiFeed/blob/09be626/CONTRIBUTING.md) | Branch model, review rules and who may promote |
| [docs/deployment-workflow.md](https://github.com/J-Akiru5/OptiFeed/blob/09be626/docs/deployment-workflow.md) | The pipeline itself |
| [ADR-0001](https://github.com/J-Akiru5/OptiFeed/blob/09be626/docs/adr/0001-deployment-model.md) | Which branches deploy, and why |
| [docs/runbook.md](https://github.com/J-Akiru5/OptiFeed/blob/09be626/docs/runbook.md) | Operational procedures |
| [docs/vercel-deployment-checklist.md](https://github.com/J-Akiru5/OptiFeed/blob/09be626/docs/vercel-deployment-checklist.md) | Release checklist |
