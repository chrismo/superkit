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
without checking it out, and build on it rather than redoing it.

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
7. Release: `npm version minor` (it creates the commit and the `vX.Y.Z` tag),
   `git push && git push --tags`, then `npm publish`. Publishing needs
   chrismo's npm auth, so hand off or confirm first.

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
5. After superkit is published: bump `@chrismo/superkit` in `package.json`
   and mark the PR ready.
6. Update the version references in README, then add a `CHANGELOG.md` entry
   headed `## [X.Y.Z] - DATE (targets SuperDB vNEW)`.
7. Bump the version in `package.json` **and** `src/index.ts`, then
   `npm run build && npm test`, PR, merge, tag, and `npm publish` (needs
   chrismo).

## Phase 4: superdb-lsp

The LSP version is `<super-version>.<lsp-patch>+<super-commit>`, defined in
`lsp/version.go`. Pushing a changed `version.go` to `main` makes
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
9. PR. Merging releases it.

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

- `npm view @chrismo/superkit version` and `npm view superdb-mcp version` show
  the new releases.
- A fresh MCP session's `super_info` reports the new superkit and docs
  version, and `super_help` for the upgrade guide shows the "Changes in vNEW"
  section.
- `gh release view -R chrismo/superdb-lsp` shows `vNEW.0` with binaries
  attached.

Report what is verified versus only merged, and list deferred follow-ups,
for example upstream issues filed during the work.
