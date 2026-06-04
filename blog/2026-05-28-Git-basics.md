---
# Git Basics
---
# Where to use Git?
Git works on your computer, but you also use it with online services like GitHub, GitLab, or Bitbucket to share your work with others. These are called remote repositories.

- git version : git --version

# Who created it and what is its purpose
Created by Linus Torvalds

It is used for:
Tracking code changes
Tracking who made changes
Coding collaboration

# Git Bash
Git Bash is a terminal for Windows that lets you use Git commands.

# Initialize Git
git init

# Staging
git add <file> - Stages a file
git add -all or git add -A - Stage all chnages, new, modified, and deleted files
git status - see what is staged
git restore --staged <file> Unstage a file

# git commit
git commit -m "message" - Commit staged changes with a message
git commit -a -m "message" - Commit all tracked changes (skip staging)
git log - See commit history

# git tag

# git stash
Here are some common use cases:

Switch branches safely: Save your work before changing branches.
Handle emergencies: Stash your work to fix something urgent, then restore it.
Keep your work-in-progress safe: Avoid messy commits or losing changes.




