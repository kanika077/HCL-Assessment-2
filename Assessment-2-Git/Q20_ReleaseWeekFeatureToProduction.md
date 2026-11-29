# Question 20 – Release Week: Feature Branch to Production

```bash
# 1. Create branch and commit invoice changes
git switch -c feature/invoice
git add invoice.c
git commit -m "Add invoice generation"

# 2. Fetch latest remote changes and merge origin/main into feature/invoice
git fetch origin
git merge origin/main

# 3. After editing invoice.c to remove conflict markers and keep both changes:
git add invoice.c
git commit -m "Resolve merge conflict with origin/main in invoice.c"

# 4. Push feature/invoice to origin
git push -u origin feature/invoice

# 5. Switch to main, merge with a merge commit, and push
git switch main
git pull origin main
git merge --no-ff feature/invoice -m "Merge feature/invoice into main"
git push origin main

# 6. Delete feature/invoice locally and remotely
git branch -d feature/invoice
git push origin --delete feature/invoice
```
