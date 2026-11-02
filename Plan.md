> **Generated mirror — do not edit this page.**
> Source: [`docs/OPTIFEED-INDUSTRY-GRADE-PLAN v3.md`](https://github.com/J-Akiru5/OptiFeed/blob/09be626/docs/OPTIFEED-INDUSTRY-GRADE-PLAN%20v3.md) at `09be626` (2026-11-02).
> The plan is one versioned file; this page only summarises its shape.
> Open a pull request against `develop` to change the canonical file.

# The hardening plan

[Read the plan at `09be626`](https://github.com/J-Akiru5/OptiFeed/blob/09be626/docs/OPTIFEED-INDUSTRY-GRADE-PLAN%20v3.md). It records
what to change, in what order, how each change is proven, and an update log with
the base commit of every amendment.

## Sections

- 0. Instructions for the executing AI
- 0.5 Locked decisions (signed off by the team leader)
- 1. Additional bugs and risks found beyond the assessment
- 2. The plan
- 3. Per-task test commands
- 4. Self-check script
- 5. Human tasks and decisions
- 6. PR flow (current — replaces the old "all from `Karl`" order)
- 7. Definition of done
- 8. Open questions (added 2026-10-24)

## Recent amendments

| Date | What changed |
| --- | --- |
| 2026-11-02 | **D5 added:** Pakoy is mounted on every authenticated shell (farmer dashboard, tenant admin, superadmin), with the role resolved server-side and every action… |
| 2026-10-31 | Recorded the **remaining work for issue #418** (Tenant B demo seed). The implementation merged into `develop` as PR #434 (merge commit `95b4453`, commit… |
| 2026-10-26 | Replaced the PIN policy with password authentication (task 2.10): all 5 existing accounts get temporary `password123`, `mustChangePassword=true`, forced… |
| 2026-10-24 | Reconciled the workflow sections (0, 4, 6) with `CONTRIBUTING.md` and `docs/deployment-workflow.md`: the single long-lived `Karl` branch model is gone,… |
