# Question 18 – Conflict in the Middle of a Rebase

### 1. Final resolved content in `pricing.c`
```c
#define DISCOUNT_RATE 15
```

### 2. Mark resolved and continue the rebase
```bash
git add pricing.c
git rebase --continue
```

### 3. Command to cancel the rebase instead
```bash
git rebase --abort
```
