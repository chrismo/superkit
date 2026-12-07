---
name: superdb-release
description: Bring the SuperDB tooling repos (superkit, superdb-mcp, superdb-lsp, asdf-superdb) up to a new official SuperDB release. Use when a new superdb/super release ships, when chrismo says "new release work for 0.x.0", or to check how far an in-flight release upgrade has gotten.
---

# SuperDB release upgrade

A new official [superdb/super](https://github.com/superdb/super/releases)
release touches four repos, checked out as siblings under `~/modev/`. Work in
each checkout directly. Each repo gets its own branch and PR.

| Repo | Role | Depends on |
|---|---|---|
| `superkit` (this repo) | Content: upgrade guide, expert guide, tutorials, recipes. The **canonical list of breaking changes**. | — |
| `superdb-mcp` | MCP server: serves superkit content, plus migration hints and `super_db_*` tools | published superkit |
| `superdb-lsp` | Language server: grammar, builtins, TextMate bundle | superkit's breaking-change list (as a reference only) |
| `asdf-superdb` | asdf plugin. Official releases install with no changes. | — |

Out of scope: `superdb-intellij` (not maintained per release) and
`superdb-builds` (chrismo's own pre-release builds, used only for `0.YMMDD`
versions).

Order: superkit first → publish superkit → superdb-mcp. superdb-lsp and
asdf-superdb can run in parallel with superkit.

**Outward-facing steps need chrismo's go-ahead:** pushing, opening PRs,
`npm publish`, and merging to the LSP's `main` (which cuts a release). Local
branches, edits and test runs don't.

Mechanics that apply in every repo:

- **Merges are rebase-only.** `gh pr merge N --merge` fails with "Merge
  commits are not allowed"; use `gh pr merge N --rebase --delete-branch`.
- **`npm publish` needs a 2FA code.** chrismo runs it in the session as
  `! npm publish --otp=<code>`, after everything else is pushed, since the
  code expires in about 30 seconds.
- **Check merges and publishes yourself** before building on them. A
  "merged and published" can turn out to be neither (the merge failed, or the
  publish stopped at the OTP prompt). `gh pr view N --json state,mergedAt`
  and the registry (below) are the evidence.
- **The registry lags a publish by a minute or two** ("Your package is being
  processed"), and `npm view` can serve a cached answer. Poll the registry
  directly in a background shell until it shows the new version:
  `curl -s https://registry.npmjs.org/<pkg> | jq -r '."dist-tags".latest'`
  (`@chrismo%2fsuperkit` for the scoped package).

## Phase 0: Find out where things stand

Release work often starts in a cloud session, so check for work already in
flight before starting fresh.

```bash
gh release list -R superdb/super --limit 5          # target version, previous version
for r in superkit superdb-mcp superdb-lsp asdf-superdb; do
  git -C ~/modev/$r fetch -q --prune
  echo "== $r"; git -C ~/modev/$r branch -r --sort=-committerdate | head -4
  gh pr list -R chrismo/$r --state open
done
cat ~/modev/superkit/.superdb-version ~/modev/superdb-mcp/.superdb-version
grep '^const Version' ~/modev/superdb-lsp/lsp/version.go
```

A `ccr-*` branch is a cloud session's push. Read it with
`git log main..origin/<branch>` and `git diff --stat main...origin/<branch>`
without checking it out, and build on it rather than redoing it. Cloud
sessions don't appear in `ListAgents` unless Remote Control is on, so the
branch is usually the only record. A cloud session tends to stop before
opening a PR, and its "every example re-run" claims are unverified until CI
runs on a PR from its branch.

Report one line per repo: done, in flight (branch/PR), or not started.

## Phase 1: Gather the breaking changes

Use upstream as the source. Don't use asdf-superdb's `scripts/versions.txt`:
it only annotates pre-release builds and stopped in January 2026.

```bash
gh release view vNEW -R superdb/super                       # release notes
gh api repos/superdb/super/compare/vOLD...vNEW --jq '.commits[].commit.message' |
  grep -iE 'remove|rename|deprecat|breaking|no longer|drop|replace|incompatib'
```

`~/modev/superdb-mcp/scripts/research.sh` searches superdb/super issues, PRs,
commits, code and docs at a ref (`--help`). Every claim about a behavior change
must be confirmed by running the new `super` binary, not inferred from a
commit message.

Also look for new upstream features that overlap the tooling, not just
breakage. v0.5.0 shipped an official MCP server (`super db mcp`, with
`query`, `load`, `create_table` and friends) that duplicates most of
superdb-mcp's `super_db_*` tools, and the official client libraries
(super-ts, super-rs) pin a BSUP version that a format change would break.
Raise these with chrismo as decisions; don't fold them into the upgrade.

## Phase 2: superkit (this repo)

Install the new binary with `asdf install superdb NEW` (this also exercises
the asdf plugin) or `scripts/install-super.sh NEW`.

1. Bump `.superdb-version`, then run `npm test` and `npm run test:docs`. Fix
   what fails: `superdb_version` front matter in every doc (`src/docs.test.ts`
   enforces it), `super --version` outputs, and examples whose behavior changed.
   Old-version mentions in recipes that note *when* something changed are fine.
2. `docs/zq-to-super-upgrades.md`: add a "Changes in vNEW" section,
   quick-reference rows, and known issues. Mark any earlier known issues that
   are now fixed.
3. `docs/superdb-expert.md`: update in place and add sections for new features.
4. `docs/tutorials/*.md` and `docs/recipes/*`: fix whatever the tests surfaced.
   Upstream bugs found along the way get filed as superkit issues and listed
   under known issues.
5. Add a `changelog.sup` entry at the top:
   `{date, version: "NEW", super_version: "vNEW", items: [...]}`.
6. PR → CI green → merge. CI installs the pinned release and runs typecheck,
   `npm test` and `npm run test:docs`.
7. Release, from an up-to-date `main`: `npm version minor` (it creates the
   commit and the `vX.Y.Z` tag), `git push && git push --tags`, then
   `npm publish --otp=<code>`. Publishing needs chrismo's npm auth and 2FA
   code, so hand off these commands.

## Phase 3: superdb-mcp

Release steps and versioning rules are in `~/modev/superdb-mcp/CLAUDE.md`
("Release steps"). This repo-specific list is what to change:

1. Bump `.superdb-version`. CI uses it to install `super`.
2. Migration hints in `src/tools/query.ts`: add hints for the new breaking
   changes, and **re-check existing hints against the new release.** A
   function removed in one release can come back in the next. For example,
   v0.5.0 re-added `has()`, which the v0.4.0 hint says was replaced by
   `is_ok()`. Match each hint to error text captured by running the new
   binary, not to the docs' wording. Behavior changes that produce no error
   (v0.5.0's case-sensitive `grep()`) can't be hinted. Gate the new hint
   tests on the binary's version (`describe.skipIf`), the way the db tests
   gate on v0.4.0+.
3. Run the `super_db_*` tools against the new binary. Database format and
   flags have broken on every release so far (`-lake` → `-db` → `-attach`,
   pools → tables, BSUP version mismatches).
4. Before superkit is published, test against its PR branch without
   touching `package.json`: in a worktree of that branch run `npm ci`,
   `npm run build` (`npm pack` doesn't run `prepublishOnly`, so it ships no
   `dist/` without this), and `npm pack`. Then in superdb-mcp run
   `npm install --no-save <tarball>`. Open the PR as a draft.
5. Update the version references in README, then add a `CHANGELOG.md` entry
   headed `## [X.Y.Z] - DATE (targets SuperDB vNEW)`. It names the superkit
   version the content comes from; write the version `npm version minor`
   will produce and correct it if the publish differs.
6. Bump the version in `package.json` **and** `src/index.ts` in the same PR.
7. After superkit is published: `npm install @chrismo/superkit@^X.Y.Z`, set
   the CHANGELOG date to the release date, run `npm run build && npm test`
   with the new `super` first on PATH (the version-gated tests skip
   otherwise), push, wait for CI, and mark the PR ready.
8. Release: merge, then on `main` tag the merge
   (`git tag vX.Y.Z && git push --tags`) and `npm publish --otp=<code>`
   (needs chrismo). The version bump is already in the merged PR, so the
   "Bump version" commit in the CLAUDE.md release steps isn't needed.

## Phase 4: superdb-lsp

The LSP version is `<super-version>.<lsp-patch>+<super-commit>`, defined in
`lsp/version.go`. Pushing a new version to `main` makes
`.github/workflows/release.yml` tag and build a release automatically, so
merging is the release.

If the LSP is more than one release behind, go straight to the newest release
and record the changes from each skipped release in its CHANGELOG entry.

Upstream moved from `github.com/brimdata/super` to `github.com/superdb/super`
at v0.4.0. Any of these that still say `brimdata` must change when crossing
that line:

- `Makefile`: `SUPER_REPO`, and `SUPER_VERSION` (the release tag, e.g. `vNEW`)
- `lsp/go.mod`: the `require` line and the `replace … => ../_deps/super`
  directive. Update Go imports to the new module path too.
- comments in `lsp/version.go`

Expect upstream internals to move between releases. Going from v0.2.0 to
v0.5.0 needed all of these:

- **Go version:** the `go` line in `lsp/go.mod` must be at least upstream's
  (v0.5.0 needs 1.27). CI reads it via `go-version-file: lsp/go.mod`. The
  pinned golangci-lint in `.github/workflows/ci.yml` must be built with at
  least that Go (`golangci-lint version` prints it), or lint fails with
  "can't load config".
- **API changes** in the packages the LSP imports (`sup`, `scode`, the
  parser). Fix whatever `go build` reports; the format golden tests catch
  output changes.
- **Moved source files:** `scripts/gen-builtins/main.go` names the upstream
  files it parses. If `go generate` fails with "func New not found", find the
  new location (`grep -rn 'argmin' --include='*.go' _deps/super/runtime`).
  v0.5.0 moved `runtime/sam/expr/` to `runtime/expr/`.
- **Functions outside the runtime table:** the type constructors
  (`typecons.go`) and compiler-resolved functions like `is_ok` don't show up
  in the generator's report unless it is taught about them.
- **Removed output formats:** the scripts call `super` too. `smoke-test.sh`
  used `-f table`, which v0.4.0 removed.

Several Go files on `main` aren't gofmt-clean. Run `gofmt -w` only on the
files you change, and check the diff stays inside your edits.

Steps:

1. `rm -rf _deps/super && make deps` to clone the new tag into `_deps/super`.
2. Update `lsp/go.mod` for the new tag, then run `cd lsp && go mod tidy`.
3. Run `cd lsp && go generate ./...`. This regenerates `grammar_generated.go`
   from the PEG grammar and prints NEW/REMOVED functions and aggregates.
4. `lsp/builtins.go`: add an entry (Brief, Doc, Signature, Parameters) for
   each new function, remove deleted ones, and fix changed signatures. Take
   the text from upstream's docs at the tag
   (`_deps/super/book/src/super-sql/functions/`, `aggregates/`), and check
   anything undocumented, or any ARITY line, against the binary. The report
   has turned up long-standing mistakes as well as upstream changes. Hover
   looks names up without context, so a function that shares a name with an
   operator or keyword (`values`, `map`) would replace that operator's hover
   text; leave such functions out. Also check `lsp/migration.go` against the
   superkit upgrade guide's breaking changes, including whether existing
   auto-fixes still produce valid syntax.
5. Update `supersql/spq.tmbundle/Syntaxes/spq.tmLanguage.json` for new
   keywords, operators, aggregates and types, with matching cases in
   `test/syntax.test.spq` (`npm test`). Earlier patterns win, so a name that
   another pattern already matches (e.g. `timestamp` as a SQL temporal
   keyword) can't also be highlighted as a type.
6. In `lsp/version.go`, set `Version = "NEW"` and `LSPPatch = 0`, and set
   `SuperCommit` to the release tag's short SHA. Set the version string in
   `supersql/spq.tmbundle/info.plist` to `NEW.0`.
7. Run `cd lsp && go build -v && go test -v`, then `./smoke-test.sh` and
   `go build -o superdb-lsp . && ./superdb-lsp --version`. The smoke test
   pipes through the `super` on PATH, so put the new release first on PATH.
8. Set the "Last synchronized" date in `lsp/README.md`. Add a `CHANGELOG.md`
   entry using the Added / Changed / Breaking / Fixed headings.
9. PR. Merging releases it: `release.yml` runs on every push to `main` and
   tags and builds whenever no `v<Version>.<LSPPatch>` tag exists yet. To
   avoid two pushes racing to release, let the merge's Release run create
   the tag before merging another LSP PR
   (`gh run list -R chrismo/superdb-lsp --workflow release.yml`).

## Phase 5: asdf-superdb

The plugin pulls official releases from superdb/super, so normally nothing in
the plugin changes.

```bash
asdf latest superdb            # must print NEW
asdf install superdb NEW       # must say "official release" and print Version: vNEW
```

If that fails, the release's archive name or layout changed. Fix
`download_official_release` in `lib/utils.bash`. Otherwise, the only update is
bumping `.tool-versions` (`superdb NEW`) on a small PR.

## Phase 6: Verify the published results

Merging isn't the end. Check what users actually get:

- The registry shows the new `@chrismo/superkit` and `superdb-mcp` versions,
  and the `vX.Y.Z` tags are on GitHub.
- The published MCP works. This session's own superdb MCP is whatever
  `superdb-mcp@latest` was when the session started, so test a fresh process
  instead: pipe JSON-RPC into `npx -y superdb-mcp@X.Y.Z` with the new `super`
  first on PATH.

  ```bash
  { printf '%s\n' \
      '{"jsonrpc":"2.0","id":1,"method":"initialize","params":{"protocolVersion":"2024-11-05","capabilities":{},"clientInfo":{"name":"check","version":"0"}}}' \
      '{"jsonrpc":"2.0","method":"notifications/initialized"}' \
      '{"jsonrpc":"2.0","id":2,"method":"tools/call","params":{"name":"super_info","arguments":{}}}' \
      '{"jsonrpc":"2.0","id":3,"method":"tools/call","params":{"name":"super_help","arguments":{"topic":"upgrade"}}}'
    sleep 8; } | npx -y superdb-mcp@X.Y.Z 2>/dev/null > mcp-out.jsonl
  ```

  `super_info` must show the new `mcp_version`, runtime and `docs_version`
  with `runtime_docs_match: true`; `super_help upgrade` must contain
  "Changes in vNEW". Also call `super_query` on one query that should
  trigger a new hint.
- `gh release view -R chrismo/superdb-lsp` shows `vNEW.0` with darwin and
  linux binaries. Download one, check it against `checksums.txt`, and run
  `--version`.

Then offer to update chrismo's machine, which otherwise keeps reporting the
old versions: the global `super` (`asdf set -u superdb NEW`), and
`~/bin/superdb-lsp`, which is the LSP the MCP finds (`super_info`'s
`lsp_path`). Back up the old binary before replacing it. Running editors and
Claude sessions keep the old LSP and MCP until they restart.

Report what is verified versus only merged, and list deferred follow-ups,
for example upstream issues filed during the work.
