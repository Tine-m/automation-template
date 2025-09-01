# Organization Template — with Projects Automation

Use this repository as a **Template Repository** so every new repo inherits automation and hygiene defaults.

## What's inside
- **Projects automation**
  - Auto-add issues/PRs to your **Org Project** (cross-repo)
  - Auto-update **Status** field on Project when PRs open/merge/close and when issues close
- **Ops & hygiene**
  - Path-based PR **labeler**
  - **Stale** issue housekeeping
  - **Issue Metrics** bot (weekday) + weekly `metrics.md` report
  - **PR template**, **CODEOWNERS**, basic **issue templates**
- **Bootstrap check**
  - On first push, verifies required repo variables
  - Opens an onboarding issue with a checklist if something is missing

## How to use as a Template Repository
1. Create a new repo from this template (GitHub → **Use this template**).
2. In the **new repo** settings:
   - **Actions → Secrets and variables → Variables**: add
     - `PROJECT_URL` = `https://github.com/orgs/<YOUR_ORG>/projects/<NUMBER>`
   - **Actions → Secrets**: add
     - `GH_PROJECT_TOKEN` = fine-scoped PAT with `project:write`, `read:org`, and repo read
3. (Optional) Edit `.github/labeler.yml` to match your folder structure.
4. Push something to `main` — the **Bootstrap Check** will confirm setup or open a guidance issue.

## Commit/PR conventions
- Use closing keywords in PR descriptions/titles:
  - `feat: add refunds (closes #123)`
  - `fix: handle expired token (resolves #456)`
- Branch naming: `feature/123-short-title`, `bugfix/456-xyz`

## Notes
- The workflows assume **GitHub Projects (beta)** / Project v2.
- The **Status** field name defaults to `Status`; override with repo variable `PROJECT_STATUS_FIELD` if yours differs.
