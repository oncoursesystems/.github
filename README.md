# .github

*Community health files for the [@oncoursesystems](https://github.com/oncoursesystems) organization*

For more information, please see the article on [creating a default community health file for your organization](https://help.github.com/en/articles/creating-a-default-community-health-file-for-your-organization).

## Workflow templates

[workflow-templates](workflow-templates) holds the starter workflows that every repository in the organization offers under **Actions > New workflow**. Each one calls a reusable workflow or action from [oncoursesystems/workflows](https://github.com/oncoursesystems/workflows), whose docs list the secrets and variables it needs.

| Template | What it does |
|---|---|
| web-ci | Builds and tests a web application on every push and pull request |
| ai-review | Reviews each pull request with Claude, sized by its risk tier |
| risk-tier | Labels each pull request low, medium or high risk |
| ai-labeler | Adds and removes the labels a repository defines with Jev |
| sentry-fix, sentry-fix-merged | Fixes the top production Sentry issues each week and resolves them when the fix ships |
