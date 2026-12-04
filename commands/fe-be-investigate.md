---
description: Investigate across frontend and backend projects a bug or change request described in a GitLab issue.
---

Usage: `/fe-be-investigate <gitlab-issue-ref> <frontend-project-path> <backend-project-path>`

Arguments:

1. GitLab issue reference in one of these 2 formats:
  - <project_name>#<issue_number>
  - <group_name>/<project_name>#<issue_number>

2. Frontend project path (relative or absolute)
3. Backend project path (relative or absolute)

Before proceeding, verify that all three arguments are present. The GitLab CLI tool is also essential to perform this command. Request installation and abort the whole process when the `glab` command is not present and configured. Use the `find-docs` skill if you need help using the GitLab CLI.

Proceed according to the following process.

1. Use the `glab` command to read and understand issue $1 - including the resources linked to it (one-level deep, no recursion).
2. Navigate to $2 and load that project's agents config. Identify and understand code units involved with what's described in $1; track relevant backend calls.
3. Navigate to $3 and load that project's agents config. Identify and understand code units involved with handling backend calls tracked on step 2.
4. Put both investigations together, reason and get back with your findings, explained.
