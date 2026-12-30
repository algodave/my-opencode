---
description: Investigate a GitLab issue and add FE and/or BE labels for the projects that need changes.
---

Usage: `/fe-be-triage <gitlab-issue-ref> <frontend-project-path> <backend-project-path>`

Arguments:

1. GitLab issue reference: $1 (`<project_name>#<issue_number>` or `<group_name>/<project_name>#<issue_number>`)
2. Frontend project path: $2 (relative or absolute)
3. Backend project path: $3 (relative or absolute)

Verify all three arguments are present before proceeding. If `glab` is missing or not authenticated for the target GitLab host, stop and tell the user what is needed. Use the `find-docs` skill if you need help with the GitLab CLI.

1. Resolve the issue reference to a GitLab repository and issue number. Resolve a short project name using the available project context; ask if it is ambiguous. Explicitly target that repository with `--repo` for every issue read and update. Read the issue, discussion, and relevant linked resources (one level deep).
2. Load each project's agent instructions and inspect the relevant code in both projects. Trace API calls and their handlers where relevant. Add `FE` for required frontend changes and `BE` for required backend changes. If an API contract needs to change, check whether the frontend must adapt its requests or response handling. Add both labels when the backend must change the contract and the frontend must adapt to it. An unchanged API call or handler does not by itself justify a label.
3. Add only the applicable labels that are missing, using `glab issue update <issue_number> --repo <repository> --label <FE|BE|FE,BE>`. Preserve all existing labels. If the evidence is inconclusive for a component, do not add its label. Skip the update if no label needs adding.
4. Report the issue URL, which labels were added or already present, and the evidence for each component's assessment. Call out any uncertainty or failed update.
