---
name: commit-message
description:
  Use this skill when asked to write or draft a commit message. It ensures
  commit messages follow the conventions in CONTRIBUTING.md for google-cloud-rust.
---

# Commit Message Writer

This skill drafts commit messages that follow the conventions in
[CONTRIBUTING.md](../../../CONTRIBUTING.md#commit-messages).

## Workflow

Follow these steps to draft a commit message:

1.  **Gather Context**: Understand what changed and why.
    - Run `git diff --staged` to see staged changes.
    - If nothing is staged, run `git diff` to see unstaged changes.
    - Run `git log --oneline -10` to see recent commit style for reference.

2.  **Determine the Type**: Choose the conventional commit type based on the
    nature of the change:
    - `feat`: Use this for changes that are visible to the end-user.
    - `fix`: Use this for bug fixes in released code only.
    - `docs`: For changes to public documentation only.
    - `impl`: Use this for new features or functionality that are purely implementation details and not directly visible to the end-user.
    - `refactor`: Use this for code changes that neither fix a bug nor add a feature, but improve the design or structure of the code.
    - `cleanup`: For routine code maintenance, such as removing unused code or fixing linter warnings.
    - `test`: For improvements to tests, deflaking tests, and fixes to the tests themselves.
    - `ci`: For changes to our CI configuration and scripts.

3.  **Determine the Scope**: Identify the name of the crate affected by the change.
    - Omit the `google-cloud-` prefix (e.g., use `storage` instead of `google-cloud-storage`).
    - Provide it in parentheses before the colon.

4.  **Draft the First Line**: Write the first line following the format
    `<type>(<scope>): <description>`.
    - The description completes the sentence "This change modifies the crate to ..."
    - It does not start with a capital letter.
    - It is not a complete sentence.
    - It has no trailing period.
    - The verb after the colon is lowercase.
    - Keep the entire first line under ~76 characters.

5.  **Draft the Main Content**: After a blank line, write the body of the
    commit message in plain prose paragraphs. Do NOT create a commit — only
    display the message.
    - Describe what the change does and why. Be specific and concrete.
    - Write in complete sentences with correct punctuation.
    - Add any relevant information, such as benchmark data if the change affects performance.

6.  **Reference Issues**: If the change associates with an issue, add a blank line
    followed by:
    - `Fixes #<number>` if the change fully resolves the issue.
    - `For #<number>` if the change is a partial step towards resolving the issue.
    - Do not use alternate aliases like Close or Resolves.

7.  **Present the Message**: Print the full commit message so the user can review it before committing. Do NOT create a commit — only display the message.

## Example

```
feat(storage): add support for inter-dimensional object teleportation

This change introduces the `teleport_object` method, allowing users to move
objects between different dimensional planes. This is an experimental feature
and may cause temporal paradoxes.

The `destination_dimension` parameter is required and must be a valid
dimensional identifier. The `safety_precautions` field in TeleportOptions
is highly recommended.

Fixes #12345
```

## Principles

- **Follow the Convention**: Every commit message must match the format in
  CONTRIBUTING.md. Do not deviate.
- **Explain Why**: The body should explain the motivation for the change, not
  just restate what the diff shows.
- **Be Concise**: Keep the first line short. Keep the body focused.
