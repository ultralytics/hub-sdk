# AGENTS.md

`hub_sdk` is the retired client for Ultralytics HUB, which shut down on July 31, 2026; the source stays only as a historical reference.

## Core Principles (CRITICAL)

**Less is more. The simplest solution is the best solution.** The action hierarchy for every change: **Delete > Replace > Add**.

1. **Solve at the owner**: Put behavior in the code path that owns or observes it. For fixes, never guard a symptom with a staleness check, initialization flag, skip-first-call branch, or `try/except` around broken logic; relocate the trigger and delete the wrong path. For features, extend the existing owner rather than creating a parallel abstraction.
2. **Search and reuse first**: Search the whole repository before creating a feature, component, helper, workflow, or utility. Reuse or adapt what exists, consolidate in-scope duplication in the shared owner, and delete duplicate paths. Three similar lines beat a helper nobody else calls.
3. **Delete and modify existing code before creating new code**: Bugfixes are net-negative by default unless deletion and relocation are demonstrably impossible. A new file must first prove it cannot fit cleanly in an existing owner.
4. **Keep scope minimal**: Implement only the simplest complete solution. Avoid impossible-state handling, speculative flags, compatibility shims, policy scaffolding, and unrelated cleanup. Tests are out of scope by default — rely on existing coverage and focused validation; only an uncovered, high-risk regression path justifies minimal new test code.
5. **Ship zero-regression, production-ready changes**: Understand what you remove instead of retaining broken code as insurance. Remove unused imports, functions, types, files, and comments; run relevant cleanup checks; and thoroughly debug and validate the changed owner. Do not break existing features or workflows unless the PR intentionally removes them with evidence.

**Review gate:** for every addition, the reviewer decides whether deleting or changing existing code would have fixed the problem instead — if it would, that is a blocking finding. A missing or thin PR description is never itself a finding.

NEVER push to `main`. NEVER force push. Always start work in a new git worktree (`git worktree add`) on a feature branch and open a PR — never edit the primary checkout directly, it may hold in-flight work.

## PR Workflow

After opening a PR:

1. Wait for the automated PR review and auto-format commit from Ultralytics Actions (`format.yml`), then pull and address every finding.
2. Review the full diff in-session against the Core Principles, performance, and the review gate above, then batch the fixes into one commit and push. After each round of bot or human commits, pull and resume the same reviewer on `<last-reviewed-sha>..HEAD` plus anything that delta could have invalidated. Repeat until the local head matches the live head.
3. Hand off or merge only on a clean final pass: one cold full-diff review returning LGTM with no findings, on a head that is still live at merge time.
4. Never fight other commits: Ultralytics Actions pushes auto-format and header commits, and multiple users may work on the same PR. `git pull --rebase` before pushing; never reset or revert commits you did not author.
5. After the PR merges, clean up: remove local worktrees and branches for it, then `git checkout main && git pull`.

## Commands

```bash
uv pip install -e ".[dev]" # dev = mkdocs, mkdocs-material, mkdocs-ultralytics-plugin
mkdocs build --strict      # the only CI check (ci.yml, Python 3.13, ubuntu-latest)
```

There are no runnable tests: `tests/` targets the shut-down HUB API. Don't run, re-enable or stub them, and don't restore HUB/Firebase CI. `links.yml` (lychee) runs only on manual dispatch.

## Where to look

- `hub_sdk/hub_client.py`: `HUBClient`, the historical entry point; `hub_sdk/base/` holds the shared request/CRUD/pagination/upload plumbing, `hub_sdk/modules/` one class per HUB resource, `hub_sdk/config.py` the env-var config.
- `README.md` / `README.zh-CN.md` / `docs/index.md` (the only docs page): shutdown notice pointing to Ultralytics Platform; keep the three consistent.

## Conventions

- HUB is gone, the migration to Platform is finished, and this SDK cannot talk to the Platform API. Don't add HUB features, present the SDK as usable, or describe the migration as ongoing; point current automation at the [Platform REST API](https://docs.ultralytics.com/platform/api).
- No release workflow: don't add publishing automation or bump `__version__` in `hub_sdk/__init__.py`.
- License headers are added by the Ultralytics Actions bot; don't add, revert or flag them.

## Pitfalls

- `mkdocs.yml`'s `site_url` points to a GitHub Pages site that was never deployed (lychee reports 404), but `mkdocs-ultralytics-plugin` needs a `site_url` to build, so keep it.
- Building the docs locally writes an untracked `docs/mkdocs_github_authors.yaml` author cache; don't commit it.
