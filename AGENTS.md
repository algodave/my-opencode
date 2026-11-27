# Global Rules

* Always use `git-commit` skill when crafting git commits.
* Prefer granular one-line commits in most cases. When changes are quite inter-dependent and non-trivial to split in granular commits, use multi-line commit message. Never exceed 12 lines total for a commit message.
* Keep code comments minimal: only add a comment when it explains something non-obvious (why, not what). Don't add comments that just restate what the code already says clearly.
* Do not retain tests solely asserting the removal of an attribute, method, business logic rule, or other behavior. Keep absence assertions only when presence or behavior varies under different supported conditions, so the assertion tests a meaningful ongoing rule rather than a completed removal.
