The following information provides a set of guidelines for contributing to the Terra Docs repo. Use your best judgment, and, if you see room for improvement, please propose changes to this wiki page.

Contributions come in the form of writing documentation, raising issues, and any other actions that help develop the Terra protocol.

## Just want to ask a question?

Please don't submit a pull request to ask a question. Instead, join us in the following communities, and ask all your questions.

- [Terra Telegram community](https://t.me/TerraLunaChat)
- [Terra Discord community](https://discord.gg/bYfyhUT)
- [Terra Validator Discord community](https://discord.gg/Bf4Ug2Zf)

## First steps

The first step is to find an issue you want to fix. To identify issues we think are good for first-time contributors, we add the **good first issue** label.

If you find an existing issue that you want to work on or if you have a new issue to create, understand the workflow expected by maintainers of the Terra Docs repository.

### Propose documentation changes

Terra Docs is maintained by requiring everyone, without exception, to submit doc-change proposals by using a pull request (PR). PRs enable contributions from the community, easy testing, and straightforward peer review.

To contribute a doc-change proposal, use the following workflow:

1. [Fork the repository](https://github.com/terra-money/docs). 
1. [Add an upstream](https://docs.github.com/en/github/collaborating-with-pull-requests/working-with-forks/syncing-a-fork) so that you can update your fork.
1. Clone your fork to your computer.
1. Navigate to the project directory, and create a topic branch and name it appropriately. Starting the branch name with the issue number is a good practice and a reminder to fix only one issue in a PR.
1. Make your changes adhering to the [Terra Docs Style Guide](https://github.com/terra-money/docs/wiki/Terra-Docs-Style-Guide) and the coding conventions described below. Generally, a commit serves a single purpose and differences should be easy to understand. Do not mix formatting fixes or code moves with actual code changes.
1. Commit your changes, and include a good commit message. For more useful information, see [How to Write a Git Commit Message](https://chris.beams.io/posts/git-commit/).
1. Push your changes to your remote fork.
1. Create a PR on the Terra Docs repository. If it's not ready to review, make it a `Draft` PR. If the PR addresses an existing issue, include the issue number in the PR title in square brackets (for example, [#163]).
1. Identify the type of PR by adding labels. For example, if your PR proposes an enhancement, add the **enhancement** label.
1. Wait for your changes to be reviewed. If you are a maintainer, you can assign your PR to one or more reviewers. If you aren't a maintainer, one of the maintainers will assign a reviewer.
1. After you receive feedback from a reviewer, make the requested changes, commit them to your branch, and push them to your remote fork again.

After your PR is approved and validated, and no conflicts exist, it will be merged by a maintainer.
