# Working on TranscodeGroup/.github

This public repository contains TranscodeGroup's reusable workflows, workflow templates, and organization profile. Keep [README.md](README.md) in Chinese and this file in English.

## Scope and compatibility

- Callers own event triggers, branch filters, token permissions, and project-specific inputs. Keep shared entry points under `.github/workflows/` with `on.workflow_call`.
- Callers reference `@main`. Check existing callers before changing filenames, input types, defaults, required secrets, permissions, or runner labels. Keep both workflows on `self-hosted` unless the task changes that requirement.
- Keep the README limited to a linked list of workflows with a one-sentence description of each. Keep consumer repository edits separate unless the user requests them.

## Workflow behavior

- Keep starter workflows in `workflow-templates/` with matching `.properties.json` files. These files are copied into consumer repositories. Keep the public organization introduction in `profile/README.md`.

- [Claude review](.github/workflows/claude-auto-code-review.yml) handles PR events and PR comments. Keep eligibility checks at the job level so unrelated comments cannot cancel a running review. Test draft PRs, release branches, ordinary comments, and `/code-review` with and without custom instructions.
- Treat PR content and comment text as untrusted. Pass event text through environment variables instead of interpolating it into shell scripts. Review changes to tool access and token permissions carefully on self-hosted runners.
- [Release Please](.github/workflows/release-please.yml) supports root and module releases. Preserve the package name fallback to `path` and the explicit string override `monorepo-tags: 'false'`. Consumers use tag prefixes to trigger Docker builds.
- Keep `CI_TOKEN` optional for both release modes. Fall back to `github.token` when absent. Never print secret values or dump the secrets context.

## Validation

Run these checks from the repository root with `actionlint` installed.

```sh
actionlint .github/workflows/*.yml
actionlint workflow-templates/*.yml
git diff --check
git diff --cached --check
```

When changing caller examples, lint each YAML block as a separate workflow. Compare its inputs, secrets, and permissions with the called workflow. For release changes, check a root project, a module such as `maintain`, and an explicit tag override. Static checks cannot verify runner availability, token access, or downstream events. Report which checks ran and avoid creating real releases or tags solely for testing.
