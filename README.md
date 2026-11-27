# glab-groups-projects

Thin GitHub Actions wrapper for explicit single-project GitLab mirrors.

## Scope

- Loads `gh-actions-cfg/glab-groups-projects`
- Calls the reusable workflow in `glab-groups-shared@mcr/main`
- Uses the BWS target PAT secret `GL_PAT_GROUP_PROJ_SVC`
- Mirrors only the explicitly configured source repositories into their
  configured target groups without deriving target path segments from the
  source URL
- Resolves each configured target group path at mirror time and creates missing
  GitLab groups or subgroups before creating the project
- Syncs the source default branch to the managed target branch named by
  `GIT_BRANCH_GLAB_FORKS`
- Supports project-level `mirror_pristine_tar: true` for explicit projects that
  should also mirror and protect `pristine-tar`
- Reconciles only the explicitly configured target branch protections after
  push; the runtime does not bootstrap extra target-only `mcr/*` branches
- Runs deterministic mirror batch shards with five jobs max in parallel
- Schedules at minute 35 of hours 0, 6, 12, and 18 UTC
- Publishes discovery, plan, report, CSV, JSON, and Parquet artifacts for each run

The checked-in project inventory is PS5-focused. Previous-generation-only
entries were removed, and the retained PS5 research set includes public
repositories associated with the HackerOne and GTA 6 disclosure context. GTA 6
itself has no public source repository to mirror.

## Validation

```sh
python3 -m unittest discover -s tests
```
