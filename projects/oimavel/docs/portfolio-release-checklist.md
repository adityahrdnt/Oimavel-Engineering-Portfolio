# Oimavel Engineering Portfolio: Release Checklist

> Milestone 3.3 | Public product: **Oimavel** | Internal solution: **SpendMate**
>
> **Status: Pending local verification.** This checklist is not evidence that the current GitHub branch or deployment passed QA.

## 1. Release Scope

Proposed Milestone 3 changes:

- Replace root `README.md` with the visual-enhanced version.
- Add `projects/oimavel/docs/engineering-evidence.md`.
- Keep existing engineering case studies and screenshots intact unless a defect is confirmed.
- Make one reviewable PR, not a direct push to `main`.

## 2. Content Quality Gates

- [ ] Product name is **Oimavel** throughout public-facing copy; **SpendMate** appears only for actual internal names.
- [ ] The MVP status and simulated Chat Demo are stated accurately.
- [ ] No unverified claims of passing tests, production readiness, coverage, uptime, or live phone-OTP delivery.
- [ ] All relative Markdown links resolve from the file containing them.
- [ ] Root README screenshots exist at `projects/oimavel/assets/screenshots/dashboard-desktop.jpg`, `expense-desktop.jpg`, and `dashboard-mobile.jpg`.
- [ ] `visual-showcase.md` image paths match filenames and no placeholder statement remains if images are present.
- [ ] Images are readable at desktop and mobile widths; alt text describes the visible screen.
- [ ] All public screenshots use approved demo data; no credentials, private contact details, or internal endpoints appear.
- [ ] Code examples render with literal C# operators in fenced code blocks.
- [ ] No accidental unrelated files or secrets are staged.

## 3. Local Verification (PowerShell)

Run from `D:\Project\Oimavel-Engineering-Portfolio` on a **new feature branch** after copying the two Milestone 3 files to their destinations.

```powershell
git status --short
git diff --check
git diff -- README.md projects/oimavel/docs/engineering-evidence.md
```

Check expected assets:

```powershell
$assets = @(
  'projects/oimavel/assets/screenshots/dashboard-desktop.jpg',
  'projects/oimavel/assets/screenshots/expense-desktop.jpg',
  'projects/oimavel/assets/screenshots/dashboard-mobile.jpg'
)
$assets | ForEach-Object { "$_ : $(Test-Path $_)" }
```

Check all Markdown links and image paths manually in GitHub Preview. A `Test-Path` result of `True` only confirms file existence, not a valid image or a correct rendered relative link.

## 4. Review Evidence

| Gate                | Result                                       | Notes                                                |
| ------------------- | -------------------------------------------- | ---------------------------------------------------- |
| Markdown navigation | Pending                                      | Review links in GitHub Preview                       |
| Image paths         | Pending                                      | Check names and visual rendering                     |
| Privacy approval    | Owner confirmed six earlier screenshots safe | Recheck any new or replaced images                   |
| Technical claims    | Source-level review performed                | No new runtime results verified                      |
| Build/test evidence | Pending                                      | Populate `engineering-evidence.md` after actual runs |
| Staged diff         | Pending                                      | Review before commit                                 |
| PR checks           | Pending                                      | Inspect once PR exists                               |

## 5. Suggested Single-PR Publication

After all gates above pass:

```powershell
git switch main
git pull origin main
git switch -c docs/oimavel-milestone-3
# Copy README-visual-enhanced.md to README.md
# Copy engineering-evidence.md to projects/oimavel/docs/engineering-evidence.md
git add README.md `
  projects/oimavel/docs/engineering-evidence.md `
  projects/oimavel/docs/portfolio-release-checklist.md
git diff --cached --check
git diff --cached
git commit -m "docs: enhance Oimavel portfolio and add evidence register"
git push -u origin docs/oimavel-milestone-3
```

Open a PR into `main` and review the rendered files and checks before merging. If `docs/oimavel-milestone-3` already exists, switch to it instead of recreating it.

## 6. Release Decision

**Not yet approved for merge.** Approve only after the current branch is checked against the gates above. The evidence register should remain explicit about checks that have not been executed.
