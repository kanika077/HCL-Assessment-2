# Question 8 – A Password Was Already Committed

### Git commands
```bash
git rm --cached config.env
git commit -m "Stop tracking config.env"
git push origin main
```

### Why `.gitignore` alone did not stop tracking
`.gitignore` only prevents Git from tracking untracked files; once a file is already recorded in the Git index, Git continues tracking changes to it until it is explicitly removed from the index using `git rm --cached`.

### Recommended action for the exposed password
Rahul must immediately rotate (change) the database password because the old password remains visible in the repository's earlier commit history.
