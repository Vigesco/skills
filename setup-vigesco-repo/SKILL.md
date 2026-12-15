---
name: setup-vigesco-repo
description: Configure a GitHub repository in the Vigesco organization with Vigesco's defaults, including rulesets, required checks, the PR title check, merge settings, and security features. Use when asked to set up, audit, or bring a Vigesco repo up to speed with the org defaults.
---

# Configure a Vigesco GitHub repository

Vigesco is an open-source organization of Minecraft mods, modpacks, and related projects at `github.com/Vigesco`.
Use this skill to apply Vigesco's default repository settings.
Use `gh` for GitHub operations. Use `gh api` if a dedicated command is not available.

## Scope

- Configure settings for the target repository in the `Vigesco` organization.
- Change repository files only to add the PR checks workflow described below.
- For a preview or audit, read data only.
- Follow the user's current instructions if they differ from these defaults.
- Keep settings that this skill does not specify.
- A request to apply these defaults permits the specified changes, except a visibility change. Do not ask for approval again.
- Ask the user if the target repository or required result is not clear.
- A request to edit this skill does not permit changes to a repository.
- Do not change organization settings. Report organization-level findings instead.

## Identify the repository

1. Check `gh --version` and the applicable command help.
2. Check `gh auth status`. The token needs the `repo` and `workflow` scopes. Do not print tokens.
3. Get the target from the user's URL or the local Git remote. Confirm the owner is `Vigesco`.
4. Ask which repository to use if more than one target is possible. For "all repos", list them with `gh repo list Vigesco`.
5. Show the repository URL before you change settings.
6. Read the current settings, rulesets, and Actions settings. Read all pages of list endpoints.
7. Identify the default branch. An empty repository has no default branch.

## Visibility and plan

The organization is on GitHub Free. Every Vigesco repository is intended to be public.
On Free, private repositories cannot use rulesets, branch protection, required status checks, secret scanning, or private vulnerability reporting.
These features are free on public repositories.

If the repository is private:

- Tell the user it must be public for the protections below. Making it public publishes its full history.
- Check the history for secrets and private data before you propose the change. Report anything you find.
- Ask for confirmation before you change visibility, even when the user asked to apply the defaults.
- Without confirmation, apply only the settings marked as available on private repositories, and report the rest as blocked by visibility.

Do not suggest a paid plan as a workaround unless the user asks.

## Repository settings

Compare each required value with the current value. Show the proposed changes before you apply them.
Send changed fields only, with `gh api --method PATCH repos/Vigesco/<repo> --input <file>.json`.

| Setting | Required value | Private |
| --- | --- | --- |
| Wiki | `has_wiki: false` | Yes |
| Projects | `has_projects: false` | Yes |
| Merge commits | `allow_merge_commit: false` | Yes |
| Squash merging | `allow_squash_merge: true` | Yes |
| Rebase merging | `allow_rebase_merge: true` | Yes |
| Squash commit title | `squash_merge_commit_title: PR_TITLE` | Yes |
| Squash commit message | `squash_merge_commit_message: PR_BODY` | Yes |
| Suggest updating branches | `allow_update_branch: true` | Yes |

GitHub has no "squash by default" option. The merge button remembers the last method used.
Squash merging is the normal method for feature branches. The PR title becomes the commit title, which the title check keeps in Conventional Commits format.
Rebase merging stays available so that merging `dev` into `main` can preserve individual commits.
Merge commits are disabled because the default branch requires linear history.

Keep unspecified settings, including issues, discussions, auto-merge, and branch deletion after merge.

### Actions settings

| Setting | Required value | Endpoint |
| --- | --- | --- |
| Artifact and log retention | `days: 90` | `PUT repos/Vigesco/<repo>/actions/permissions/artifact-and-log-retention` |
| Default `GITHUB_TOKEN` permissions | `default_workflow_permissions: read` | `PUT repos/Vigesco/<repo>/actions/permissions/workflow` |
| Actions approving pull requests | `can_approve_pull_request_reviews: false` | Same as above |

Ninety days is the maximum retention for public repositories. Do not delete workflow runs manually.

### Security features

Enable these on public repositories. They are unavailable on private repositories on Free.

| Feature | Request |
| --- | --- |
| Private vulnerability reporting | `PUT repos/Vigesco/<repo>/private-vulnerability-reporting` |
| Dependabot alerts | `PUT repos/Vigesco/<repo>/vulnerability-alerts` |
| Dependabot security updates | `PUT repos/Vigesco/<repo>/automated-security-fixes` |
| Secret scanning | `PATCH repos/Vigesco/<repo>` with `security_and_analysis.secret_scanning.status: enabled` |
| Push protection | `PATCH repos/Vigesco/<repo>` with `security_and_analysis.secret_scanning_push_protection.status: enabled` |

Read each feature again after you enable it. Do not add a `dependabot.yml` for version updates unless the user asks.

## PR checks workflow

Every repository needs `.github/workflows/pr-checks.yml`.
It provides two required checks: `pipeline-check` and `pr-title / Check PR title`.

Inspect `.github/workflows/` before you add it. If the file exists, compare it with the template and keep additional jobs.
Copy the content from `workflow-templates/vigesco-pr-checks.yml` in `Vigesco/.github`, and replace `$default-branch` with the default branch name.
In the `Vigesco/.github` repository itself, call the reusable workflow by the local path `./.github/workflows/pr-title.yml` instead.

```yaml
name: PR checks

on:
  pull_request:
    types: [opened, edited, reopened, synchronize]
  push:
    branches: [main]

permissions: {}

jobs:
  # Always runs, with no path filters, so the required check can never stay pending.
  # Keep this job when adding conditional jobs.
  pipeline-check:
    name: pipeline-check
    runs-on: ubuntu-latest
    timeout-minutes: 2
    steps:
      - run: "true"

  pr-title:
    if: github.event_name == 'pull_request'
    uses: Vigesco/.github/.github/workflows/pr-title.yml@main
```

The `edited` event is required so that the title check runs again after someone renames the PR.

The reusable workflow `Vigesco/.github/.github/workflows/pr-title.yml` checks the PR title against this pattern:

```text
^(Draft: )?(feat|fix|perf|refactor|docs|test|build|ci|chore|revert)(\([A-Za-z0-9-]+\))?(!)?: .+
```

Change the pattern only in the reusable workflow. Do not copy it into individual repositories.

`pipeline-check` returns success without testing repository content.
A required check that a path filter or `if` condition skips stays pending and blocks the merge. A required job skipped by its `if` condition reports success, but a workflow that does not start reports nothing.
If other workflows exist, check that none of them produce check names that the ruleset requires under path filters.
Do not add path filters, branch filters on `pull_request`, or `paths-ignore` to `pr-checks.yml`.

The workflow must reach the default branch before the ruleset requires its checks.
In an empty repository, the workflow can be the first commit. Commit only with the user's approval of the commit and push scope.
If the repository already has a protected default branch, add the workflow through a pull request. Do not bypass rulesets.

After publication, verify that a pull request shows both checks and that both pass.

## Rulesets

Rulesets require a public repository on Free.
Read existing rulesets first with `gh api repos/Vigesco/<repo>/rulesets` and read each one by ID.
Update a matching ruleset by ID with `PUT` instead of creating a duplicate. Keep unrelated rulesets.
Check organization rulesets that apply to the same refs if the token can read them.
Send each ruleset with `--input` and a JSON file.

The bypass actor IDs below are GitHub's built-in repository roles: `5` is Admin and `2` is Maintain.
Check them against a ruleset read back from the API before you rely on them.

### Default branch

Name: `Default branch`. No bypass actors.

```json
{
  "name": "Default branch",
  "target": "branch",
  "enforcement": "active",
  "conditions": { "ref_name": { "include": ["~DEFAULT_BRANCH"], "exclude": [] } },
  "bypass_actors": [],
  "rules": [
    { "type": "deletion" },
    { "type": "non_fast_forward" },
    { "type": "required_linear_history" },
    {
      "type": "pull_request",
      "parameters": {
        "required_approving_review_count": 0,
        "dismiss_stale_reviews_on_push": false,
        "require_code_owner_review": false,
        "require_last_push_approval": false,
        "required_review_thread_resolution": true,
        "allowed_merge_methods": ["squash", "rebase"]
      }
    },
    {
      "type": "required_status_checks",
      "parameters": {
        "strict_required_status_checks_policy": false,
        "do_not_enforce_on_create": true,
        "required_status_checks": [
          { "context": "pipeline-check", "integration_id": 15368 },
          { "context": "pr-title / Check PR title", "integration_id": 15368 }
        ]
      }
    }
  ]
}
```

No one can push directly to the default branch. Changes arrive through pull requests.
All review threads must be resolved, and both checks must pass. Force pushes and deletion are blocked.
Integration `15368` is GitHub Actions. It stops other apps from reporting the same check names.
No approval count is required, because Vigesco has one maintainer. Keep a higher count if a repository already has one.

### Who can merge

Use a separate `Default branch merges` ruleset. Exempt both Maintain and Admin from its update restriction.

```json
{
  "name": "Default branch merges",
  "target": "branch",
  "enforcement": "active",
  "conditions": { "ref_name": { "include": ["~DEFAULT_BRANCH"], "exclude": [] } },
  "bypass_actors": [
    { "actor_id": 2, "actor_type": "RepositoryRole", "bypass_mode": "exempt" },
    { "actor_id": 5, "actor_type": "RepositoryRole", "bypass_mode": "exempt" }
  ],
  "rules": [{ "type": "update" }]
}
```

Only maintainers and admins can merge pull requests into the default branch.
GitHub skips this update restriction for both roles, so they can merge without selecting a bypass.
Using `pull_request` for either role can still prompt an admin to bypass the rule.

Before granting exemptions, verify that `Default branch` is active on the same branch with no bypass actors.
It must require pull requests and both status checks. Keep those requirements separate because an exemption
applies to every rule in its ruleset. If either ruleset contains unrelated rules, preserve them and
resolve any conflict before changing exemptions.

For existing repositories, update the two role entries in `bypass_actors` by ruleset ID.
Send the complete actor list. Report unexpected actors before changing who can merge.

### Tags

Name: `Reserved tags`. No bypass actors.

```json
{
  "name": "Reserved tags",
  "target": "tag",
  "enforcement": "active",
  "conditions": { "ref_name": { "include": ["refs/tags/main", "refs/tags/next"], "exclude": [] } },
  "bypass_actors": [],
  "rules": [{ "type": "creation" }]
}
```

Name: `Release tags`. Bypass: Maintain and Admin roles, mode `always`.

```json
{
  "name": "Release tags",
  "target": "tag",
  "enforcement": "active",
  "conditions": { "ref_name": { "include": ["refs/tags/v*"], "exclude": [] } },
  "bypass_actors": [
    { "actor_id": 2, "actor_type": "RepositoryRole", "bypass_mode": "always" },
    { "actor_id": 5, "actor_type": "RepositoryRole", "bypass_mode": "always" }
  ],
  "rules": [{ "type": "creation" }]
}
```

No one can create the `main` or `next` tags, which would be confused with branches.
Only maintainers and admins can create `v*` release tags.

### Immutable release tags

Create a second ruleset for the same tags. Leave its bypass list empty.
The Maintain and Admin bypass on `Release tags` applies to every rule in that ruleset.
Keeping update and deletion restrictions separate lets those roles create a release tag without permission to move or delete it.

```json
{
  "name": "Immutable release tags",
  "target": "tag",
  "enforcement": "active",
  "conditions": { "ref_name": { "include": ["refs/tags/v*"], "exclude": [] } },
  "bypass_actors": [],
  "rules": [{ "type": "update" }, { "type": "deletion" }]
}
```

### Reserved release branches

Reserve top-level branch names matching `v*` so a branch cannot share a release tag's name.
This includes names such as `versioning`. Use a name such as `feat/versioning` instead.
Before applying the rule, list existing matches with `gh api --method GET --paginate repos/Vigesco/<repo>/git/matching-refs/heads/v`.
Report matching top-level branches. The creation rule leaves existing branches in place. Do not rename or delete them.

```json
{
  "name": "Reserved release branches",
  "target": "branch",
  "enforcement": "active",
  "conditions": { "ref_name": { "include": ["refs/heads/v*"], "exclude": [] } },
  "bypass_actors": [],
  "rules": [{ "type": "creation" }]
}
```

### Unavailable controls

GitHub has no native PR title pattern. The `pr-title` required check replaces it.
GitHub cannot select squash merging by default or by branch name.

## Organization defaults

`Vigesco/.github` provides defaults that repositories inherit when they do not have their own copy:

- Issue forms in `.github/ISSUE_TEMPLATE/`. They are written for mods and modpacks.
- Workflow templates in `workflow-templates/`.
- The reusable PR title workflow.

Do not copy issue forms into a mod or modpack repository. A repository that is not a mod or modpack, such as the website, needs its own forms. Its own `.github/ISSUE_TEMPLATE/` folder replaces every org form for that repository.
A repository needs its own `LICENSE`. GitHub does not inherit licenses from `.github`.
Report a missing `LICENSE`. Do not choose a license for the user.

## Send API requests

- Set the HTTP method explicitly with `--method`. Fields change the default method to POST.
- Use `--input` with a JSON file for structured data. Use correct JSON types.
- Add `-H "X-GitHub-Api-Version: 2022-11-28"` if a request fails on an older API shape.
- Change only values that differ from the required settings.

## Handle errors

| Result | Action |
| --- | --- |
| 403 "Upgrade to GitHub Pro or make this repository public" | Report as blocked by visibility. Continue independent work. |
| Other 401 or 403 | Check authentication, token scopes, and permissions. Stop affected changes. |
| 404 | Check the repository, path, and permissions before you state a cause. Some endpoints return 404 for private repositories on Free. |
| 422 validation error | Read the response and check parameter support. Retry only after you identify a correction. |
| Timeout or uncertain result | Read the current value before you retry. Prevent duplicate rulesets. |

Do not repeatedly send a rejected request. Do not omit a failed setting from the report.

## Verify the result

Read each changed setting and ruleset again. Check that GitHub saved the required value.
A successful API response does not prove that every field changed.
Read both default branch rulesets by ID. Check their targets, enforcement, rules, and actors against the examples.
For a maintainer or admin, verify that `current_user_can_bypass` is `exempt` on `Default branch merges`
and `never` on `Default branch`. If the effective permission differs, check for overlapping role entries.
Do not test by pushing to the default branch.

For release protection, verify both tag rulesets and the branch ruleset by ID.
Compare targets, include and exclude patterns, enforcement, rules, and bypass actors with the JSON above.
Only `Release tags` may grant a bypass among these three rulesets. Leave existing release refs untouched during verification.

Report each setting with one of these results:

- Changed and verified.
- Already correct.
- Unavailable, with the reason.
- Blocked, with the reason.
- Not verified, with the reason.

State what is needed to finish incomplete work.
Do not report full completion when required settings remain incomplete.
