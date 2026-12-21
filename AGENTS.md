# Development Rules

* Always use `git-commit` skill when crafting git commits.
* Prefer granular one-line commits in most cases. When changes are quite inter-dependent and non-trivial to split in granular commits, use multi-line commit message. Never exceed 12 lines total for a commit message.
* Keep code comments minimal: only add a comment when it explains something non-obvious (why, not what). Don't add comments that just restate what the code already says clearly.

# Testing Rules

* Cover each behavior at the lowest layer that owns it. Exercise meaningful branches through that layer’s public interface, and assert observable results rather than private method calls.
* At the caller, use representative cases to verify the wiring and cover behavior the caller owns: input preparation, routing, transaction boundaries, enqueueing, and failure handling. Do not repeat a lower-layer case unless the higher-level test can catch a distinct integration regression.
* Use temporary tests during development to verify the removal of an attribute, method, business rule, or other behavior. Once the removal is verified, discard tests or assertions whose sole purpose is to confirm it; do not commit them. Keep absence assertions when they verify behavior that still varies across supported conditions.

# Tool Rules

* Use `timeout: 720000` (12 minutes) for shell commands by default. Set a longer timeout when a command is expected to take more than 12 minutes.
* Whenever you need to interact with a GitLab instance, prefer using the GitLab CLI tool (`glab` command). Request installation if that's missing; use the `find-docs` skill if you need to learn how to use the GitLab CLI.

## Cinderblock — Product and Project Context

* Cinderblock is a software product with three components: a Rails backend, a hybrid Ember/Vue frontend, and a Flutter mobile app.
* Algonauti maintains the backend and frontend projects. A separate team develops the mobile app; account for this ownership boundary when proposing changes that affect mobile behavior or shared APIs.
* Project management takes place on an Algonauti-owned, self-hosted GitLab instance, under the `cinderblock` group.
* The `requirements` project in that group is the shared issue tracker for all kinds of issues across all three product components, not just cross-component requirements. Track issues there rather than in the individual code repositories.
* After triage, issues receive labels identifying the affected component: `BE` for backend, `FE` for frontend, and `MOB` for mobile. An issue without a component label may not have been triaged yet; do not infer its scope from the absence of labels.
* Local Cinderblock projects are located under `~/git/cinderblock`. Look there when locating the backend and frontend repositories on this development machine.
