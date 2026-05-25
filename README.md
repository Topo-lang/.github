# .github — Topo organization defaults

This is the **organization-level `.github` repository** for the
[`topo-lang`](https://github.com/topo-lang) GitHub organization.

It does two things:

1. **Hosts the organization profile page.** GitHub renders
   `profile/README.md` as the public landing page at
   <https://github.com/topo-lang>. See [`profile/README.md`](profile/README.md).
2. **Provides organization-wide defaults** that cascade to every Topo
   repository that does not carry its own. Per GitHub's
   [community health files](https://docs.github.com/en/communities/setting-up-your-project-for-healthy-contributions/creating-a-default-community-health-file)
   convention, the following files act as fallbacks:

   | File | Cascades to |
   |---|---|
   | [`CODE_OF_CONDUCT.md`](CODE_OF_CONDUCT.md) | every Topo repo |
   | [`CONTRIBUTING.md`](CONTRIBUTING.md) | every Topo repo |
   | [`SECURITY.md`](SECURITY.md) | every Topo repo |
   | [`.github/ISSUE_TEMPLATE/`](.github/ISSUE_TEMPLATE/) | every Topo repo |
   | [`.github/PULL_REQUEST_TEMPLATE.md`](.github/PULL_REQUEST_TEMPLATE.md) | every Topo repo |

   If a sub-repo ships its own copy of any of these files, the sub-repo's
   copy wins. The org defaults are the floor, not a ceiling.

## What does **not** cascade

The following are **per-repo** and cannot be centralized here:

- `LICENSE` — each repo declares its own legal status (all Topo repos
  are MIT-licensed, but each carries its own copy)
- `.clang-format`, `.editorconfig`, `.gitattributes`, `.gitignore` —
  dev tooling, repo-local
- `README.md` — each repo has its own user-facing README
- `AI-DECLARATION.md` — AI provenance disclosure, per-repo
- `.github/workflows/*.yml` — CI workflows execute in the repo that
  owns them; cross-repo orchestration happens via
  `repository_dispatch`

## Why this repo exists separately

The list of Topo repositories is at [`profile/README.md`](profile/README.md).
This `.github` repo is the **15th** repo in the organization, beside
the 13 distributable `topo-*` repos and `topo-meta` (the agent
workspace). Its sole purpose is profile-rendering + cascading defaults.

## License

MIT — see [LICENSE](LICENSE).
