# STIG Automation + Evidence Pipeline (Public Lab)

A lab-style pipeline demonstrating how I approach hardening + validation with an assessor mindset:
**apply baseline → validate settings → generate evidence bundle**.

Goal: reduce manual effort and make inspection readiness easier by producing **repeatable, reviewable proof artifacts**.

---

## For Hiring Managers

### What this demonstrates
- A structured method for turning hardening requirements into:
  - automation steps
  - validation checks
  - evidence outputs
- Evidence discipline: timestamped outputs, consistent naming, and traceability
- How I think about “assessment readiness” during day-to-day engineering

### What to review first (5–10 minutes)
1. **Quickstart runbook:** `runbooks/quickstart.md`
2. **What gets checked:** `checks/README.md`
3. **Sample evidence output:** `output/evidence-bundles/`
4. **Evidence mapping approach:** `docs/evidence-mapping.md`

### What’s intentionally omitted (OPSEC / proprietary)
- No real environment outputs, no customer baselines, no classified configs
- This is a **public-safe lab** using fictional/sanitized examples

---

## What this pipeline produces
An “evidence bundle” directory (or zip) that includes:
- run metadata (timestamp, host label, tool versions)
- validation outputs (pass/fail + notes)
- config snapshots (sanitized examples)
- a compliance summary report (human-readable)

This mirrors how I build artifacts to support:
- internal self-inspections
- assessor review
- continuous monitoring evidence refresh

---

## Repository map

```text
baseline/
  windows/                    example hardening steps
  linux/                      example hardening steps

checks/
  README.md                   what is validated and why
  windows/                    validation scripts
  linux/                      validation scripts

runbooks/
  quickstart.md
  troubleshooting.md

docs/
  evidence-mapping.md         how outputs map to findings/controls
  naming-conventions.md

output/
  evidence-bundles/
    2026-01-15_kitsune_hostA/  sample output (fictional)
      metadata.json
      compliance-summary.md
      checks/
      snapshots/
