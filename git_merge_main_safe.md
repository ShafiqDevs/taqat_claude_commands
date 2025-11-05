# Git Merge Main Safe

Safely merge current branch into main, aborting if conflicts detected.

## Instructions

1. Check current branch name and verify not on main/master
2. Stash any uncommitted changes
3. Checkout main branch
4. Attempt merge with --no-commit --no-ff to test for conflicts
5. If conflicts exist: abort merge, return to original branch, restore stash
6. If no conflicts: complete merge with commit message

```bash
# Save current branch
current_branch=$(git branch --show-current)

# Check if on main/master
if [ "$current_branch" = "main" ] || [ "$current_branch" = "master" ]; then
  echo "Error: Already on main/master branch"
  exit 1
fi

# Stash uncommitted changes if any
stash_output=$(git stash push -m "temp-stash-for-merge")

# Checkout main
if ! git checkout main 2>/dev/null; then
  git checkout master || { echo "Error: Cannot find main or master branch"; exit 1; }
fi

# Test merge for conflicts
if git merge "$current_branch" --no-commit --no-ff 2>&1 | tee /tmp/merge_output.txt; then
  if grep -qi "conflict" /tmp/merge_output.txt; then
    # Conflicts detected
    git merge --abort
    git checkout "$current_branch"
    [ "$stash_output" != "No local changes to save" ] && git stash pop
    echo "✗ Merge aborted: conflicts detected between '$current_branch' and main"
    exit 1
  else
    # No conflicts - complete merge
    git commit -m "Merge branch '$current_branch' into main"
    [ "$stash_output" != "No local changes to save" ] && git stash pop
    echo "✓ Successfully merged '$current_branch' into main"
  fi
else
  # Merge failed
  git merge --abort 2>/dev/null
  git checkout "$current_branch"
  [ "$stash_output" != "No local changes to save" ] && git stash pop
  echo "✗ Merge aborted: conflicts detected between '$current_branch' and main"
  exit 1
fi
```
