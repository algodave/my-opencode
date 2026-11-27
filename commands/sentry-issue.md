---
description: Files a GitLab or GitHub issue addressing a Sentry error
---

Usage: `/sentry-issue <sentry-url> <glab|gh> <project-path>`

Arguments:
- Sentry error URL: $1
- CLI (`glab` for GitLab or `gh` for GitHub): $2
- Target project path (GitLab namespace/project or GitHub owner/repository): $3

Before proceeding, verify that all three arguments are present and the CLI is exactly `glab` or `gh`. Otherwise, abort and notify the user of the expected usage. Do not default to a CLI or project.

The selected CLI is essential to perform this command. Verify that it is installed and authenticated for the target project's host. If it is missing or not configured, request installation or authentication as appropriate and abort the whole process. Use the `find-docs` skill if you need help using the selected CLI.

1. Ask user to copy-paste Sentry error Markdown export.
2. Get a shallow understanding of the error based on the Markdown report, aimed at mentioning the involved parts in the to-be-created issue description.
3. Use the selected CLI to create a new issue in the target project, asking to analyze and fix the Sentry issue found at the provided URL (report this link in the description). Explicitly target the supplied project rather than inferring it from the current working directory. Use `glab` for a GitLab issue or `gh` for a GitHub issue; do not use the other CLI.
4. Report the created issue URL to the user.
