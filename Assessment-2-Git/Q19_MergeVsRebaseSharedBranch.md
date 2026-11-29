# Question 19 – Merge or Rebase on a Shared Branch?

### Decision and justification
The team should **merge** `main` into `feature/api` rather than rebase. Rebasing rewrites commit hashes, which would break synchronization for Arun and Kavya who already have the existing `feature/api` commits locally and would force them to resolve complex duplicate history issues.

### Git commands
```bash
git fetch origin
git merge origin/main
git push origin feature/api
```
