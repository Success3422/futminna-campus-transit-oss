# Contributing

Thank you for your interest in contributing to FUTMINNA Campus Transit OSS.

## Before you start

- Read the [Code of Conduct](CODE_OF_CONDUCT.md).
- Check the open issues to see if your idea or bug has already been reported.
- For a new feature, open a feature request issue first so it can be discussed before work begins.

## Reporting a bug

Use the bug report template. Include clear steps to reproduce the problem, what you expected to happen, and what happened instead.

## Making a change

1. Fork this repository.
2. Create a branch for your change.
3. Make one clear change at a time and keep commits small.
4. Write a commit message that describes what changed.
5. Test your change before submitting it.
6. Open a pull request and explain what the change does and why.

## Pull request review

A maintainer will review each pull request. Please respond to review comments and update your branch when changes are requested. A pull request is merged only after review is complete.

## Documentation

If your change affects how the project is used or set up, update the documentation in the same pull request.

## Branch naming

Use one branch per change, named with a type and a short description in lowercase with hyphens:

- `feat/shuttle-schedule-page`
- `fix/route-search-error`
- `docs/update-setup-guide`
- `chore/update-dependencies`

## Commit messages

Use Conventional Commits: `type(scope): short description`.

Examples:

- `feat(routes): add shuttle stop search`
- `fix(schedule): correct departure time format`
- `docs(readme): add local setup steps`

Common types are `feat`, `fix`, `docs`, `style`, `refactor`, `test` and `chore`. Keep the description short, in the present tense, and explain the reason in the commit body when it is not obvious.

## Pull request criteria

A pull request should:

- address one issue or one clear change;
- link the related issue;
- describe what changed and why;
- include steps to test the change;
- pass existing checks;
- update documentation when behaviour or setup changes.

## Local setup

1. Clone the repository:

   ```bash
   git clone https://github.com/Success3422/futminna-campus-transit-oss.git
   cd futminna-campus-transit-oss
   ```

2. Open the project folder in your editor, or open it in GitHub Codespaces from the repository page.
3. There are no dependencies to install yet, so there is no install step at this stage.
4. When automated checks are added, run them before opening a pull request and make sure they pass.
