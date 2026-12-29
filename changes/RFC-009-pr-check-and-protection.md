# RFC-009: Pull-request check and repository protection

**Status:** PENDING REVIEW.
**Environment:** DEV (branch `rfc/009-pr-check-and-protection`).
**Rollback base:** `f4cbd1b3fdc931fb952379b6b724f70dbed6ceeb` (`origin/main`).
**Date:** 29 Dec 2026 (Africa/Johannesburg).

## Goal

Check every pull request to `main` from a fresh checkout, and define the repository settings that make this check required and protect `main`.

## Workflow

`.github/workflows/pr-check.yml` runs on every pull request to `main`, without a path filter, and when started manually with `workflow_dispatch`. Its single job is named `pr-check / build-and-test`.

The job:

1. Checks out the code with the pinned `actions/checkout` action, without persisting credentials.
2. Fails if local-only files are present anywhere in the checkout, before running the site checks.
3. Sets up Python 3.12 with the pinned `actions/setup-python` action. The site is already built and its checks use only the Python standard library, so no packages are installed.
4. Checks that `CNAME` exists and contains `policewatch.grokforum.site`.
5. Checks that `robots.txt` contains exactly `User-agent: *` and `Disallow: /`.
6. Checks every HTML page for an effective `noindex, nofollow` robots meta in the document head and a visible DRAFT banner.
7. Checks that `manifest.json` is valid JSON and that `_config.yml` excludes `changes/` from the published site.
8. Allows only known site files and the repository files added by this change. Symbolic links and unexpected files fail.
9. Runs 15 self-tests on temporary copies, each of which must reject a deliberate fault.

The local-only file check is case-insensitive. It rejects `*.env`, `.env.*`, `*.local.*`, `drafts-local`, files or directories whose names contain `private-evidence`, `private_evidence` or `private evidence`, `*.pem`, `*.key`, `secrets`, and the root directories `raw` and `logs`. It reports file names only, not contents.

Any failing step stops the job. The job stops after 20 minutes. A newer run for the same pull request cancels the earlier run; manual runs are grouped by reference. Workflow and job permissions are `contents: read` only. The workflow does not deploy and uploads no artifacts.

This repository has no custom deployment workflow. GitHub Pages publishes directly from the root of `main`. The actions are pinned to `actions/checkout` v4.4.0 and `actions/setup-python` v5.6.0.

## Files

- `.github/workflows/pr-check.yml`: new workflow.
- `.github/CODEOWNERS`: assigns `/.github/` to `@GrokForum`.
- `_config.yml`: keeps `changes/` off the published site.
- `changes/RFC-009-pr-check-and-protection.md`: this record.

## What stays

All existing site files, including HTML pages, CNAME, robots.txt and assets, are unchanged. Future publications to this repository must preserve `.github/`, `changes/` and `_config.yml`. The DRAFT banner, noindex metadata and indexing restrictions are unchanged. Merging this change does not itself change repository settings.

## Settings to apply after merge

Apply only after this change has been merged, following two passing reviews on the same head commit, and after `pr-check / build-and-test` has passed.

Before this change, `main` had no rulesets and no classic branch protection, and fork pull-request workflow approval was `first_time_contributors`.

1. **Required check:** the active ruleset `main: required pull-request check` requires `pr-check / build-and-test`, reported by GitHub Actions (integration ID `15368`), on `main`. The branch does not need to be up to date with `main` before merging. The repository administrator role (ID `5`) may bypass this ruleset only through a pull request.
2. **Fork and outside-contributor workflows:** set fork pull-request approval to `all_external_contributors`, so approval is required before workflows run for pull requests from forks and outside contributors.
3. **Ownership:** `.github/CODEOWNERS` assigns `.github/` to `@GrokForum`. Administrators retain the bypass described above. No required approving review and no required code-owner review are added, so a normal merge by the single maintaining account is not blocked.
4. **No force pushes or deletion:** the separate active ruleset `main: no force-push or deletion` blocks force pushes and deletion of `main`. It has no bypass actors, so it applies to administrators as well.

```bash
set -euo pipefail
existing=$(gh api repos/GrokForum/policewatch-site/rulesets --paginate --jq '.[].name')
if [ -n "$existing" ]; then
  echo "Existing rulesets found; compare them with this record before changing settings." >&2
  exit 1
fi

gh api --method POST repos/GrokForum/policewatch-site/rulesets --input - <<'JSON'
{
  "name": "main: no force-push or deletion",
  "target": "branch",
  "enforcement": "active",
  "conditions": {
    "ref_name": {
      "include": [
        "refs/heads/main"
      ],
      "exclude": []
    }
  },
  "bypass_actors": [],
  "rules": [
    {
      "type": "non_fast_forward"
    },
    {
      "type": "deletion"
    }
  ]
}
JSON

gh api --method POST repos/GrokForum/policewatch-site/rulesets --input - <<'JSON'
{
  "name": "main: required pull-request check",
  "target": "branch",
  "enforcement": "active",
  "conditions": {
    "ref_name": {
      "include": [
        "refs/heads/main"
      ],
      "exclude": []
    }
  },
  "bypass_actors": [
    {
      "actor_id": 5,
      "actor_type": "RepositoryRole",
      "bypass_mode": "pull_request"
    }
  ],
  "rules": [
    {
      "type": "required_status_checks",
      "parameters": {
        "strict_required_status_checks_policy": false,
        "do_not_enforce_on_create": false,
        "required_status_checks": [
          {
            "context": "pr-check / build-and-test",
            "integration_id": 15368
          }
        ]
      }
    }
  ]
}
JSON

gh api --method PUT repos/GrokForum/policewatch-site/actions/permissions/fork-pr-contributor-approval -f approval_policy=all_external_contributors
```

## Verification through the API

```bash
set -euo pipefail
gh api repos/GrokForum/policewatch-site/branches/main --jq '{protected: .protected, commit: .commit.sha}'
gh api repos/GrokForum/policewatch-site/rules/branches/main
gh api repos/GrokForum/policewatch-site/rulesets --paginate --jq '.[].id' | while read -r id; do
  gh api repos/GrokForum/policewatch-site/rulesets/"$id" --jq '{id,name,enforcement,conditions,bypass_actors,rules}'
done
gh api repos/GrokForum/policewatch-site/actions/permissions/fork-pr-contributor-approval
gh api repos/GrokForum/policewatch-site/actions/permissions/workflow
gh api repos/GrokForum/policewatch-site/contents/.github/CODEOWNERS -H 'Accept: application/vnd.github.raw'
gh api "repos/GrokForum/policewatch-site/codeowners/errors?ref=main"
gh api repos/GrokForum/policewatch-site/actions/workflows/pr-check.yml --jq '{name,path,state}'
```

Expected results:

- `main` is protected.
- The active rules on `main` are exactly `deletion`, `non_fast_forward` and `required_status_checks`, with the required context `pr-check / build-and-test` from integration `15368`. There is no `pull_request` rule.
- Both rulesets are active and match the configuration above.
- Fork pull-request approval reports `all_external_contributors`.
- Default workflow permissions remain `read`.
- `CODEOWNERS` contains `/.github/ @GrokForum` and has no errors.
- `Pull request check` is active.

After the settings are applied, check the next normal pull request and verify that it merges without an administrator bypass:

```bash
set -euo pipefail
# Set PULL_NUMBER to the number of that pull request.
test -n "$PULL_NUMBER"
HEAD_SHA=$(gh api repos/GrokForum/policewatch-site/pulls/"$PULL_NUMBER" --jq .head.sha)
gh api repos/GrokForum/policewatch-site/commits/"$HEAD_SHA"/check-runs --jq '.check_runs[] | select(.name == "pr-check / build-and-test") | {name,status,conclusion}'
gh api repos/GrokForum/policewatch-site/pulls/"$PULL_NUMBER" --jq '{merged,mergeable,mergeable_state,merged_at,merge_commit_sha}'
```

Record the applied settings and verification results in a new entry in `changes/`.

## Rollback

Disable the rulesets added by this change and restore the previous fork approval setting:

```bash
set -euo pipefail
gh api repos/GrokForum/policewatch-site/rulesets --paginate --jq '.[] | select(.name == "main: required pull-request check" or .name == "main: no force-push or deletion") | .id' |
while read -r id; do
  gh api --method PUT repos/GrokForum/policewatch-site/rulesets/"$id" -f enforcement=disabled
done
gh api --method PUT repos/GrokForum/policewatch-site/actions/permissions/fork-pr-contributor-approval -f approval_policy=first_time_contributors
```

Then revert the squash commit with a forward commit through a pull request. If the block on force pushes and deletion should remain, disable only `main: required pull-request check`. No data migration is involved.
