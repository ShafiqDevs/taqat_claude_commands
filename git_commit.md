# Git Commit Command

You are tasked with creating a git commit for the currently staged changes.

## Instructions

1. **Check staged changes**: Run `git diff --cached` to see what changes are staged
2. **Analyze the changes**: Review the diff to understand what was modified, added, or removed
3. **Generate commit message**: Create a clear, concise commit message following these guidelines:
   - Use imperative mood (e.g., "Add feature" not "Added feature")
   - First line: Brief summary (50 chars or less)
   - If needed, add blank line then detailed description
   - Focus on the "why" and "what", not the "how"
   - Examples:
     - "fix(attendance): convert scheduled_time to user timezone"
     - "refactor: rename hours_so_far to time_worked_so_far"
     - "feat(timezone): implement calendar timezone for calculations"
4. **Create the commit**: Use the following format:
   ```bash
   git commit -m "$(cat <<'EOF'
   [Your commit message here]

   🤖 Generated with [Claude Code](https://claude.com/claude-code)

   Co-Authored-By: Claude <noreply@anthropic.com>
   EOF
   )"
   ```

## Important Notes

- **DO NOT** commit if there are no staged changes
- **DO NOT** include files that contain secrets (.env, credentials, etc.)
- If no changes are staged, inform the user and ask if they want to stage specific files
- After committing, run `git log -1` to show the commit that was created
- DO NOT push to remote unless explicitly requested by the user
