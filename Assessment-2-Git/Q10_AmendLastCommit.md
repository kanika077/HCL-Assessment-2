# Question 10 – Fixing the Last Commit Before Pushing

### Git commands
```bash
git add login.css
git commit --amend -m "Add login page"
git log --oneline
```

### Why this should not be used on a shared pushed commit
`git commit --amend` replaces the old commit with a brand-new commit hash, rewriting history. If teammates have already pulled the original commit, rewriting it causes divergent histories and synchronization conflicts for everyone sharing that branch.
