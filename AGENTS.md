# GitHub publishing for this workspace

Use Sisleyyyyyy for new projects. Check gh api user --jq .login before publishing.
Create each repository with gh repo create Sisleyyyyyy/PROJECT --private.
Before every push, verify the push URL and check gh repo view Sisleyyyyyy/PROJECT --json visibility,viewerPermission. Stop if the owner differs, visibility is not PRIVATE or write access is missing.
Preserve existing remotes. Do not migrate old repositories or upload unrelated projects without a specific request.
Use repository-local Git settings for new repositories as described in agent-workflow/README.md.
Stage only the intended files and inspect the staged diff. Exclude credentials, environment files, browser profiles, cookies, personal records, logs and dumps.
For code changes, update the README when usage changes and record the date, change, reason and verification in CHANGELOG.md. Run relevant tests and describe any skipped checks.
For requested uploads, commit with a descriptive message, push without force and verify the remote commit ID.
