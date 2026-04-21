---
name: create-worktree
description: Use this skill when asked to create a new git worktree. It ensures skills are propagated to the new worktree and ignored locally.
---

# Create Worktree with Skills

## Overview

Use this skill when the user asks you to create a new Git worktree. It ensures that the `.agents/` directory containing skills is copied to the new worktree and that the ignore rule is added to the worktree's local Git configuration.

## Workflow

Follow these steps when asked to create a worktree:

1.  **Gather Parameters**: Ask the user for the branch name (e.g., `foo`).
    - The default path will be `../<branch-name>`.
    - The command will create a new branch with that name.

2.  **Create Worktree**: Run the Git command to create the worktree and branch.
    - Run `git worktree add -b <branch-name> ../<branch-name>`.
    - Verify that the command completes successfully.

3.  **Determine Paths**:
    - Let `ABS_PATH` be the absolute path of the new worktree.
    - Let `MAIN_REPO` be the path to the main repository (e.g., `/usr/local/google/home/suzmue/google-cloud-rust`).

4.  **Copy Skills Directory**:
    - Copy the directory `MAIN_REPO/.agents` to `ABS_PATH/`.
    - You can use `run_command` with `cp -r` for this operation.

5.  **Add Ignore Rule**:
    - Read the `.git` file in the new worktree (`ABS_PATH/.git`) to find the `gitdir` path.
    - The file contains a line like `gitdir: /path/to/main/.git/worktrees/<name>`.
    - Extract the path after `gitdir: `.
    - Create or append to the file `<extracted-path>/info/exclude` with the line `.agents/`.
    - This ensures the skills directory is ignored in the new worktree.

6.  **Confirm Completion**: Inform the user that the worktree has been created and skills have been propagated.
