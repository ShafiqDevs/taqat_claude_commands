# Taqat Claude Commands

A collection of custom Claude Code slash commands for development workflows.

## Commands

### git_commit.md
Git commit workflow command that helps create well-formatted commits.

### git_merge_main_safe.md
Safely merge current branch into main with automatic conflict detection and abort.

### test_build_run.md
Automatically detect project type, build the project, and report any bugs or errors found.

## Installation

To use these commands, copy them to your Claude Code commands directory:

### User-level (Global)
```bash
cp *.md ~/.claude/commands/
```

### Project-level
```bash
mkdir -p .claude/commands
cp *.md .claude/commands/
```

## Usage

Once installed, you can use these commands in Claude Code by typing:
- `/git_commit`
- `/git_merge_main_safe`
- `/test_build_run`

## About

These commands are custom slash commands for Claude Code that automate common development workflows.
