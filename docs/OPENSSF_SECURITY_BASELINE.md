# Apply the OpenSSF security baseline

Reference: [Open Source Project Security Baseline v2026.08.28](https://baseline.openssf.org/versions/2026-08-28). Start with Level 1 for public software and non-code projects. Use this guide to gather evidence, then check **every applicable control** in the official [versioned checklist](https://baseline.openssf.org/versions/2026-08-28). This guide is not a conformity statement or an OpenSSF endorsement.

## First pass

1. **Protect maintainer access and the default branch.** Verify MFA for sensitive access and least privilege for new collaborators. Confirm that an active ruleset applies to the actual default branch, prevents direct commits, and protects against deletion. Review bypass actors explicitly. Preserve normal PR delivery; do not require checks that have not run successfully.
2. **Keep untrusted changes away from credentials.** Validate untrusted workflow inputs before use; don't interpolate PR titles, branch names, or similar metadata into shell source. Run untrusted PR code without secrets, privileged tokens, or access to a trusted runner or release assets. Review event triggers, checkout refs, job permissions, and pinned action revisions. Separate tests from publishing.
3. **Keep data and secrets out of Git.** Use preventive secret controls where supported, not just a policy file. Public test fixtures must be synthetic or explicitly cleared. Keep participant records, restricted datasets, credentials, and private source material out of branches, issue attachments, CI logs, and artifacts.
4. **Document ownership and contribution routes.** Link ordinary defect reports and contribution instructions. Document the security contact. Prefer a verified private reporting route for sensitive details; do not link an unenabled advisory form or claim a response deadline without maintainer agreement.
5. **Verify licensing, source and builds.** Public visibility is not an open-source license. Record the authorized code and release-asset licenses separately from data, model, or media rights. Check the public source history, declared dependencies, companion codebases, and tracked binary artifacts; keep built executables out of Git and document any reviewable fixture exceptions with source and generation steps.
6. **Check release channels and guides.** Use authenticated HTTPS for official channels and distribution. When software has been released, verify the basic user guide, defect reporting guide, and license alongside the assets. Keep candidate builds distinct from official releases.

## Evidence for each repository

Record the checked commit and date, repository visibility, selected level, and one row per control. Use **verified**, **gap**, **unverified**, or **not applicable**. Link the rule, file, workflow run, release or other evidence; explain why a conditional control is not applicable. A proposed PR is not evidence of enforcement on the default branch. Check effective settings and post-merge CI before changing the status.

## Labels and badges

A GitHub topic is for discovery. Use a neutral topic such as `security-baseline` to identify a project tracking this work, not to imply it has passed. [OpenSSF Scorecard](https://github.com/ossf/scorecard) reports automated security signals; it is not a baseline pass. Use a Scorecard badge only if it resolves to that repository's real published results. Use an [OpenSSF Best Practices Badge](https://openssf.org/projects/best-practices-badge/) only for the status shown by the project's actual badge record. Do not publish assessment results or use a badge to imply OpenSSF affiliation.

An assessment does not change what a repository may disclose. Keep private material private, and use sanitized evidence when describing public projects.
