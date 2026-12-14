# Contributing to YoRHa Garden

If a project has its own contribution guide or pull request template, follow it first.

## Before you start

Search the project’s issues. For a bug, include the steps to reproduce it, what you expected, what happened and the versions you used. For a feature, explain what you’re trying to do and why the current behaviour gets in the way. Discuss larger changes on the issue before writing code.

Keep credentials, private hostnames and personal information out of issues, screenshots and logs. [Report vulnerabilities privately](https://github.com/yorha-garden/.github/blob/main/SECURITY.md).

## Send a patch

1. Branch from `main`. Use a short name such as `fix/menu-bar-contrast`, `feature/keyboard-navigation` or `chore/update-docs`.
2. Keep each commit focused. Use a [Conventional Commit](https://www.conventionalcommits.org/) subject such as `fix(ui): keep the menu readable in dark mode`.
3. Follow the repository’s README to build and test. Add a regression test where practical. For interface changes, try the keyboard path and check both appearances. Check VoiceOver and Reduce Motion when relevant.
4. Update any affected setup instructions. Call out new permissions, configuration, migrations or changes to existing shortcuts.
5. Open a pull request with the linked issue, the checks you ran and their results. Include a screenshot or recording for visible changes. Say what you couldn’t test.
