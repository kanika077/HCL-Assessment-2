# Question 15 – Resolving a Merge Conflict in the Website Title

### 1. Start merge and list conflicted files
```bash
git merge feature/footer
git diff --name-only --diff-filter=U
```

### 2. Final resolved content in `index.html`
```html
<title>TechSoft Student Portal</title>
```

### 3. Mark as resolved and complete the merge
```bash
git add index.html
git commit -m "Merge branch 'feature/footer' into main"
```
