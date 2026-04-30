# Issue tracker: GitHub

Issues and PRDs for this repo live as GitHub issues in `https://github.com/Ltqq/IntraForge.git`. Use the `gh` CLI for all operations.

## Conventions

- Create an issue: `gh issue create --repo Ltqq/IntraForge --title "..." --body "..."`
- Read an issue: `gh issue view <number> --repo Ltqq/IntraForge --comments`
- List issues: `gh issue list --repo Ltqq/IntraForge --state open --json number,title,body,labels,comments`
- Comment on an issue: `gh issue comment <number> --repo Ltqq/IntraForge --body "..."`
- Apply / remove labels: `gh issue edit <number> --repo Ltqq/IntraForge --add-label "..."` / `--remove-label "..."`
- Close: `gh issue close <number> --repo Ltqq/IntraForge --comment "..."`

## When a skill says "publish to the issue tracker"

Create a GitHub issue in `Ltqq/IntraForge`.

## When a skill says "fetch the relevant ticket"

Run `gh issue view <number> --repo Ltqq/IntraForge --comments`.
