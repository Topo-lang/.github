# Contributing

Thank you for your interest in this Topo repository. This is one of
several `topo-*` repos that together form the Topo toolchain. If you
are new to the project, the umbrella documentation in
[`topo-core`](https://github.com/<org>/topo-core) is the recommended
starting point.

## Quick start

```sh
# Most C++ repos:
cmake -S . -B build
cmake --build build
ctest --test-dir build --output-on-failure
```

Some repos additionally need a language toolchain installed (Rust /
Java / Python / Node / clangd / rust-analyzer / jdtls / pyright /
typescript-language-server) — see this repo's `README.md` for the
specifics. Tests that need an external host LSP skip themselves at
runtime when the LSP is not on `PATH`, so a partial environment still
gets you a useful subset of the suite.

## Branching and commits

- This is a normal Git repository — branch off `main`, push, open a
  pull request.
- Keep one logical change per commit. The commit subject should fit
  in 72 characters and follow the form `area: short imperative
  summary` (e.g. `topo-check: detect new visibility violation`).
- Run `ctest` locally before pushing. CI mirrors the local commands;
  if it is green locally on a clean tree, it should be green on CI.

## Code style

- C++ follows the in-tree `.clang-format`. Run `clang-format -i` on
  files you touch.
- Rust uses `rustfmt`, Java uses the Google Java Style baseline,
  Python uses PEP-8, TypeScript follows the `tsconfig`/`tsserver`
  defaults.
- The `.editorconfig` at the root captures the indentation rules per
  language so editors with EditorConfig support do the right thing.

## Tests

- Every new behavior change needs a test. The
  [topo-core test tiers](https://github.com/<org>/topo-core#testing)
  document which suite is appropriate (toolchain-internal vs.
  language-spec vs. e2e).
- For changes that span repos (e.g. a new `.topo` keyword), update the
  spec in `topo-core` first; downstream repos may then need fixture
  updates.

## Reporting bugs / proposing features

Use the issue templates under
[`.github/ISSUE_TEMPLATE/`](.github/ISSUE_TEMPLATE/). Security issues go
through a private channel — see [`SECURITY.md`](SECURITY.md).

## License

By contributing you agree that your contribution will be licensed
under the same terms as the rest of the repository — see
[`LICENSE`](LICENSE).
