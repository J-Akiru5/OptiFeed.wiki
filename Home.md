> **Generated mirror — do not edit this page.**
> Source: [`docs/README.md`](https://github.com/J-Akiru5/OptiFeed/blob/53716c9/docs/README.md) at `53716c9` (2026-11-02).
> The map below is generated from the repository's documentation index.
> Open a pull request against `develop` to change the canonical file.

# OptiFeed documentation

OptiFeed (PakaonAI) is a precision feeding console for African catfish farms:
Next.js 16, Supabase (Postgres + Auth), Prisma, pnpm workspace, English,
Hiligaynon and Tagalog.

## Read these first

| If you are… | Read |
| --- | --- |
| new to the codebase | [Developer handoff](https://github.com/J-Akiru5/OptiFeed/blob/53716c9/HANDOFF.md) |
| about to commit or open a PR | [Contributing](https://github.com/J-Akiru5/OptiFeed/blob/53716c9/CONTRIBUTING.md) — branch model and review rules |
| deploying or promoting a release | [Deployment](Deployment) |
| planning the next phase | [Plan](Plan) |
| checking why something is the way it is | [Decisions](Decisions) |
| picking up a task | [Missions](Missions) — the dated record, newest first |
| running the gates before a PR | [Quality](Quality) |

## How work moves

One task = one branch = one worktree. Work opens as a pull request into
`develop`; releases flow `develop → staging → main`. `develop` is
validation-only, `staging` is the release candidate and preview, `main` is
production. Agents stop at `develop`; only the owner promotes.

The full rules live in [Contributing](https://github.com/J-Akiru5/OptiFeed/blob/53716c9/CONTRIBUTING.md) and
the deployment matrix in [ADR-0001](https://github.com/J-Akiru5/OptiFeed/blob/53716c9/docs/adr/0001-deployment-model.md).

## What this wiki is

Every page here is generated from a file in the repository and pinned to the
commit shown at the top. If a page and the code disagree, the code wins — the
page is stale and should be regenerated. The canonical entry point is
[docs/README.md](https://github.com/J-Akiru5/OptiFeed/blob/53716c9/docs/README.md).
