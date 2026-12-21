---
title: "Upgrade Guide"
name: zq-to-super-upgrades
description: "Migration guide from zq to SuperDB. Covers all breaking changes and syntax updates."
layout: default
nav_order: 3
superdb_version: "0.6.0"
last_updated: "2026-12-21"
---

# Upgrading zq to super

SuperDB Version 0.6.0

This guide covers all breaking changes between zq and the current SuperDB
release.

## Quick Reference

This table covers ALL breaking changes. Complex items reference detailed sections below.

| Category         | zq                          | super                                    |
|------------------|-----------------------------|------------------------------------------|
| Keyword          | `yield`                     | `values`                                 |
| Function         | `parse_zson`                | `parse_sup`                              |
| Function         | `func`                      | `fn`                                     |
| Operator         | `over`                      | `unnest`                                 |
| Operator def     | `op name(a, b):`            | `op name a, b:`                          |
| Operator call    | `name(x, y)`                | `name x, y`                              |
| Switch           | `-z` / `-Z`                 | `-s` / `-S`                              |
| Switch           | `-f text`                   | `-f line`                                |
| Switch           | (implicit)                  | `-c` required before query               |
| Comments         | `//`                        | `--` or `/* */`                          |
| Regexp           | `/pattern/`                 | `'pattern'` (string)                     |
| Cast             | `type(value)`               | `value::type`                            |
| Agg filter       | `count() where x`           | `count() filter (x)`                     |
| Indexing         | 0-based                     | 0-based & 1-based (see Indexing section) |
| Scoped unnest    | `over x => (...)`           | `unnest x into (...)`                    |
| Unnest with      | `over a with b`             | `unnest a with b` (see section)          |
| grep             | `grep(/pat/)`               | `grep('pat', this)`                      |
| is()             | `is(<type>)`                | `is(this, <type>)`                       |
| nest_dotted      | `nest_dotted()`             | `nest_dotted(this)`                      |
| Lateral subquery | `{ a: (subquery) }`         | `{ a: [subquery] }` (see section)        |
| Nested FROM      | `from (from x)`             | `select * from (select * from x)`        |
| Streaming agg    | `put x:=sum(y)`             | Removed (see section)                    |
| Functions        | `crop/fill/fit/order/shape` | Removed — use cast                       |
| Globs            | `grep(foo*)`                | Removed — use regex                      |
| String concat    | `"a" + "b"`                 | `f'{a}{b}'`, `a \|\| b`, or `concat`     |
| count type       | returns `uint64`            | returns `int64`                          |
| Dynamic from     | `from pool`                 | `from f'{pool}'` (see section)           |
| BSUP format      | BSUP v1                     | BSUP v2 (v1 no longer readable)          |
| collect (empty)  | no output on empty stream   | returns `[]` (was `null` in 0.1–0.3)     |
| concat/f-strings | errors propagate            | `null` values ignored                    |
| Binary formats   | BSUP v2 / CSUP              | unified BSUP (0.4.0 can't read old files)|
| Binary formats   | BSUP (v0.4.0)               | BSUP (0.5.0 can't read 0.4.0 files)      |
| Binary formats   | BSUP (v0.5.0)               | BSUP (0.6.0 can't read 0.5.0 files)      |
| grep() case      | `grep('foo', this)` matched `FOO` | `grep('(?i)foo', this)` (v0.5.0+)  |
| SQL VALUES cols  | `c0`, `c1`                  | `column1`, `column2` (v0.5.0+)           |
| Database         | pools                       | tables (old databases can't be opened)   |
| Database         | `db auth`/`login`, `SUPER_DB` | `db attach`/`detach`                   |
| Input format     | auto-detected               | from file extension, or `-i` (see section)|
| Missing field    | `error("missing")`          | "no such field" error / `none`           |
| Function         | `has(x)` / `missing(x)`     | `is_ok(x)` / `not is_ok(x)`              |
| Function         | `quiet(x)`                  | Removed — use `ok(x)`                    |
| Function         | `max(a,b)` / `min(a,b)`     | `greatest(a,b)` / `least(a,b)`           |
| Function         | `fields(r)`                 | `paths(r)` (or `keys(r)` for top level)  |
| flatten()        | `{key,value}`               | `{path,value}`                           |
| Type             | `time`                      | `timestamp`                              |
| Fusion           | `blend` / `unblend()`       | `fuse` / `defuse()`                      |
| Fusion           | `fuse` / `defuse()`         | `superfuse` / `superdefuse()`            |
| Fusion types     | `fusion(T)`, `fusion_type()`, `-fusion` | `super(T)`, `super_type()`, `-superfused` (v0.6.0+) |
| Option condition | `where x` (`x?:bool`)       | `where x ?? false` (v0.6.0+)             |
| Math on times    | `log(1h)`, `round(1500ms)`  | cast to `::int64`, or `bucket()` (v0.6.0+) |
| parse_uri()      | absent parts are `null`     | absent parts are absent optional fields (v0.6.0+) |
| CREATE/DROP TABLE | outputs a status record    | outputs nothing on success (v0.6.0+)     |
| SUP set/map      | `\|[1,2]\|` / `\|{"a":1}\|`    | `set[1,2]` / `map{"a":1}`                |
| SUP named type   | `80::(port=uint16)`         | `type port=uint16` then `80::port`       |
| SUP none         | `_`                         | `none`                                   |
| SQL joins        | unmatched = `error("missing")` | unmatched = `null`                    |
| Switches         | `-sam`/`-vam`/`-samplesize`/`-persist`/`-fusemem`/`-bsup.*` | Removed |
| Formats          | `csup`, `jsup`, `table`     | Removed (convert `.jsup` files first)    |
| Go module        | `github.com/brimdata/super` | `github.com/superdb/super` (Go 1.27+)    |

## CLI Changes

### The `-c` switch is now required

`super` requires a `-c` switch before any query string. `zq` accepted the query
string as a positional argument.

**OLD:**
```bash
echo '{"a":1}' | zq 'yield a' -
```

**NEW:**
```bash
echo '{"a":1}' | super -c 'values a' -
```

### The `-c` switch must immediately precede the query string

The query must come directly after `-c`. Other flags go before `-c`.

**CORRECT:**
```bash
echo '{"a":1}' | super -s -c 'values a' -
```

**INCORRECT:**
```bash
-- This is ILLEGAL - flags cannot go between -c and the query
echo '{"a":1}' | super -c -s 'values a' -
```

### When there is no query, do NOT use `-c`

If you're just reformatting data without a query, omit `-c` entirely.

**OLD:**
```bash
zq -j input.json
```

**NEW:**
```bash
super -j input.json
```

**INCORRECT:**
```bash
-- This is ILLEGAL - -c requires a query string to follow it
super -c -j input.json
```

### Output format switches

- `-f text` → `-f line`
- `-z` → `-s` (line-oriented Super JSON)
- `-Z` → `-S` (formatted Super JSON)

### Comments

zq used `//` for single-line comments. SuperDB uses PostgreSQL-compatible syntax:
- `--` for single-line comments
- `/* ... */` for multi-line comments

## Simple Renames

### yield → values

```bash
-- OLD
zq 'yield {a:1}'

-- NEW
super -c 'values {a:1}'
```

### parse_zson → parse_sup

```bash
-- OLD
zq 'parse_zson(s)'

-- NEW
super -c 'parse_sup(s)'
```

### func → fn

As of [commit aab15e0d](https://github.com/brimdata/super/commit/aab15e0d):

```bash
-- OLD
func double(x): ( x * 2 )

-- NEW
fn double(x): ( x * 2 )
```

### over → unnest (basic usage)

Simple uses are a direct replacement:

```bash
-- OLD
zq 'yield [1,2,3] | over this'

-- NEW
super -c 'values [1,2,3] | unnest this'
```

## Behavioral Changes

### Indexing is 0-based (with pragma for 1-based)

As of [PR 6348](https://github.com/brimdata/super/pull/6348) on Nov 10, 2025,
0-based indexing is the default. Use `pragma index_base = 1` for SQL-style
1-based indexing when needed.

```bash
-- 0-based indexing (default)
super -s -c "values ['a','b','c'][0]"
"a"
```

```bash
-- 1-based indexing via pragma
super -s -c "
pragma index_base = 1
values ['a','b','c'][1]
"
"a"
```

The pragma affects array/string indexing, slicing, and functions like `SUBSTRING()`.

### unnest with `into` (formerly `=>`)

`over this => (...)` becomes `unnest this into (...)`:

```bash
-- OLD
zq 'over arr => ( yield this * 2 )'

-- NEW
super -c 'unnest arr into ( values this * 2 )'
```

### unnest with multiple values (formerly `with`)

`over a with b => (...)` becomes `unnest a with b into (...)` (v0.5.0+).

**Warning:** This has behavioral changes. Inside the parentheses, `this` used to
be just the element of `a` in zq, and `b` was a separate variable. In super,
`this` is the record `{a:<elem>,b:<b>}`, so refer to `a` and `b` as fields.
Name the element with `:=` to pick its field name, e.g.
`unnest item:=a with b into (...)` gives `{item:<elem>,b:<b>}`.

Before v0.5.0 this was written `unnest {b,a} into (...)` (a two-field record
whose second field is the array), giving `{b:<b>,a:<elem>}`. v0.5.0 removed that
form; it's now an error, `unnest value must be an array or set`.

### grep requires explicit `this` argument

As of [PR 6115](https://github.com/brimdata/super/pull/6115) on Aug 15, 2025:
- Inline regexp (`/.../`) syntax removed — use strings
- Globs no longer supported in grep
- `this` must be passed explicitly

```bash
-- OLD (no longer works)
zq -z "grep(/a*b/,s)"
zq -z "yield ['a','b'] | grep(/b/)"

-- NEW
super -s -c "grep('a.*b', s)"
super -s -c "values ['a','b'] | grep('b', this)"
```

### is and nest_dotted require explicit `this`

As of [commit 5075037c](https://github.com/brimdata/super/commit/5075037c) on Aug 27, 2025:

```bash
-- OLD (no longer works)
zq -z "yield 2 | is(<int64>)"

-- NEW
super -s -c "values 2 | is(this, <int64>)"
```

`nest_dotted` follows the same pattern.

### Cast syntax changes

As of [commit ec1c5eee](https://github.com/brimdata/super/commit/ec1c5eee) on Aug 28, 2025:

Function-style casting (`type(value)`) is no longer supported. Use `::` casting:

```bash
-- OLD (no longer works)
zq -z "{a:time('2025-08-28T12:00:00Z')}"

-- NEW (preferred)
super -s -c "{a:'2025-08-28T12:00:00Z'::time}"
{a:2025-08-28T12:00:00Z}
```

Alternative syntaxes (legal but not preferred):
- `cast(value, <type>)`
- `CAST(value AS type)`

As of 0.51029, `::` cast and `CAST AS` only accept types, not expressions.

### Lateral subqueries require array wrapping

As of [PR 6100](https://github.com/brimdata/super/pull/6100) and
[PR 6243](https://github.com/brimdata/super/pull/6243):

Lateral subqueries that produce multiple values must be wrapped in `[...]`:

```bash
-- OLD (no longer works - produces error)
super -s -c "[3,2,1] | { a: ( unnest this | values this ) }"
{a:error("query expression produced multiple values (consider [subquery])")}

-- NEW
super -s -c "[3,2,1] | { a: [unnest this | values this] }"
{a:[3,2,1]}
```

### User-defined operator syntax

As of [PR 6181](https://github.com/brimdata/super/pull/6181) on Sep 2, 2025:

**Declaration:** Remove parentheses around parameters.

```bash
-- OLD
op myop(a, b): ( ... )

-- NEW
op myop a, b: ( ... )
```

**Invocation:** Use space-separated arguments (or `call` keyword).

```bash
-- OLD
myop(x, y)

-- NEW
myop x, y
-- or: call myop x, y
```

### FROM vs from separation

As of [PR 6405](https://github.com/brimdata/super/pull/6405) on Dec 1, 2025:

Pipe-operator `from` and SQL `FROM` clause are now distinct. Relational FROM
requires a SELECT clause:

```bash
-- OLD (no longer works)
super -c 'from ( from a )'

-- NEW
super -c 'select * from ( select * from a )'
```

### String concatenation with `+` removed

As of [PR 6486](https://github.com/brimdata/super/pull/6486) on Jan 5, 2026:

The `+` operator no longer concatenates strings. Use f-string interpolation
(preferred), `||`, or `concat()`:

```bash
-- OLD (no longer works)
super -s -c "values 'hello' + ' world'"

-- Preferred (f-string interpolation, also worked in zq)
super -s -c "values f'{'hello'} {'world'}'"
"hello world"

-- Also works
super -s -c "values 'hello' || ' world'"
"hello world"

-- Also works
super -s -c "values concat('hello', ' world')"
"hello world"
```

### Aggregate filter clause

As of [PR 6465](https://github.com/brimdata/super/pull/6465) on Dec 23, 2025:

The `where` clause on aggregates changed to SQL-standard `filter`:

```bash
-- OLD
count() where grep('bar', this)

-- NEW
count() filter (grep('bar', this))
```

### Dynamic from requires f-string syntax

As of [PR 6450](https://github.com/brimdata/super/pull/6450) on Dec 16, 2025:

Bare dynamic `from` no longer works. Use f-string interpolation:

```bash
-- OLD (no longer works)
from pool_name

-- NEW
from f'{pool_name}'
```

Note: f-strings are general-purpose string interpolation and work anywhere a
string is accepted, not just in `from` clauses.

## Removed Features

### Streaming aggregation functions

As of [PR 6355](https://github.com/brimdata/super/pull/6355), per-record
cumulative aggregations are removed.

**Row numbering** — use the `count` operator:

```bash
-- OLD: put row_num:=count(this)
-- NEW:
super -s -c 'values {a:1},{b:2},{c:3} | count | {row:count,...that}'
{row:1,a:1}
{row:2,b:2}
{row:3,c:3}
```

**Other aggregations** (`sum`, `avg`, `min`, `max`, `collect`) — use `aggregate`,
but note it collapses all records:

```bash
super -s -c 'values {v:10},{v:20},{v:30} | aggregate total:=sum(v)'
{total:60}
```

**No replacement exists** for progressive patterns like streaming `collect`:

```bash
-- OLD (no longer works): yield 1,2,3 | yield collect(this)
-- produced: [1], [1,2], [1,2,3]
```

Grouped aggregation (`collect(x) by key`) still works.

### Removed functions

The functions `crop()`, `fill()`, `fit()`, `order()`, and `shape()` have been
removed. Use cast instead — see [Cast syntax changes](#cast-syntax-changes).

### Inline regexp syntax

`/pattern/` is no longer supported. Use string patterns: `'pattern'`

### Globs in grep

Globs are no longer supported in the `grep` function. Use regex patterns.

## Type Changes

### Count functions return int64

As of Dec 24-29, 2025 ([PR 6466](https://github.com/brimdata/super/pull/6466),
[PR 6467](https://github.com/brimdata/super/pull/6467),
[PR 6472](https://github.com/brimdata/super/pull/6472)):

These now return `int64` instead of `uint64`:
- `count()` function
- `dcount()` function
- `uniq` operator count field
- `count` operator output field

```bash
-- OLD: returned uint64
super -s -c "values 1,2,3 | aggregate cnt:=count() | typeof(cnt)"
<uint64>

-- NEW: returns int64
super -s -c "values 1,2,3 | aggregate cnt:=count() | typeof(cnt)"
<int64>
```

## Changes in v0.6.0

v0.6.0 (2026-12-21) renames fusion types, adds aggregate functions and
key-value access to tables, and extends static type checking to function
arguments and conditions. Expect to regenerate saved binary files and
databases again. The full list is in the
[upstream release notes](https://github.com/superdb/super/releases/tag/v0.6.0).

```bash
go install github.com/superdb/super/cmd/super@v0.6.0
```

### Binary files and databases must be regenerated (breaking)

The BSUP format is now 3.0 and the database version is 9. v0.6.0 can't read
BSUP files or open databases written by v0.5.0:

```
$ super -s old.bsup
old.bsup: version mismatch: expected 3.0, found 2.0
```

Convert with the v0.5.0 binary first, using SUP in between:

```bash
super-0.5.0 -s data.bsup > data.sup
super -o data.bsup data.sup

# a database table
super-0.5.0 db -s -c "from mytable" > mytable.sup
```

Then `super db init` a new database, recreate the tables, and load the SUP.

Programs that read BSUP with a client library need a version of the library
that reads BSUP 3.0.

### Fusion types are now super types (breaking)

Only the names changed. The old ones are gone, not deprecated:

| v0.5.0           | v0.6.0         | Error from the old name              |
|------------------|----------------|--------------------------------------|
| `fusion(T)`      | `super(T)`     | parse error                          |
| `fusion(all)`    | `super(all)`   | parse error                          |
| `fusion_type(t)` | `super_type(t)`| `no such function`                   |
| `-fusion`        | `-superfused`  | `flag provided but not defined`      |

The `fuse` and `superfuse` operators and the `defuse()` and `superdefuse()`
functions keep their names.

### Stricter static type checking (breaking)

These are now compile errors on statically typed input (SUP, BSUP, Parquet,
Arrow, and literals). JSON and stdin input are dynamic, so they behave as
before unless you pass `-static`, and `-dynamic` turns the checks off.

- **A field that may be missing, passed to a function.** v0.5.0 gave an error
  value for the rows without the field:

  ```
  values {x:1},{a:"b"} | values upper(a)
  -- v0.5.0: error({message:"upper: error value encountered",...}), "B"
  -- v0.6.0: field may be missing (consider ok() or ?.)   (compile error)

  values {x:1},{a:"b"} | where has(this, "a") | values upper(a)   -- "B"
  values {x:1},{a:"b"} | values upper(ok(a) ?? "z")               -- "Z", "B"
  ```

  `ok(a)` or `this?.a` alone compiles, but `upper()` then gives
  `error("upper: none value not handled (consider ??)")` for the rows without
  the field, so add a `??` default.

- **An option used as a condition**, in `where`, `switch` cases, `? :`, and
  `filter (...)`. In v0.5.0 `where x` on an `x?:bool` field silently dropped
  every row, even where `x` was `true`:

  ```
  values {x?:true},{x?:none::bool} | where x
  -- v0.5.0: (no output)
  -- v0.6.0: option(bool): option value not handled (consider ??)
  values {x?:true},{x?:none::bool} | where x ?? false   -- {x?:true}
  ```

- **A non-Boolean case in a `switch` with no expression**
  (`boolean type required, encountered type "int64"`). `switch case 1 (...)`
  never matched in v0.5.0. To compare with a value, give the switch an
  expression: `switch this case 1 (...)`

### Math functions reject durations and timestamps (breaking)

`log()`, `sqrt()`, `pow()`, `ceil()`, `floor()`, and `round()` used to treat a
duration or timestamp as a count of nanoseconds. They now give an error
**value**, so `super` still exits 0:

```
values round(1500ms)
-- v0.5.0: 1.5s
-- v0.6.0: error({message:"round: not a number",on:1.5s})
```

Use `bucket(1500ms, 1s)` to round a duration down (`1s`), or cast first to do
math on the nanoseconds: `log((1h)::int64)`. `abs()` still accepts durations
but not timestamps.

### `parse_uri()` leaves out absent parts (breaking)

The parts a URI doesn't have are now absent optional fields instead of `null`,
so a `null` test quietly stops matching:

```
values parse_uri("https://a.com/x") | values port is null
-- v0.5.0: true
-- v0.6.0: false
values parse_uri("https://a.com/x") | values is_ok(port)            -- false
values parse_uri("https://a.com/x") | values port ?? 443::uint16   -- 443::uint16
```

JSON output omits the absent parts (v0.5.0 wrote `"port":null`).

### `median` and `quantile` are now aggregate functions

A query that declares its own `fn median(...)` or `fn quantile(...)` compiled
on v0.5.0. On v0.6.0 the call resolves to the new aggregate and fails
(`call to aggregate function in non-aggregate context`, or
`quantile: requires 2 arguments`). Rename the function. The other new
functions (`hash()`, `exp()`, `get()`, ...) don't have this problem: a `fn` with
the same name replaces the builtin.

### A bare `none` in an optional field is an error value

`{x:1, y?:none}` panicked in v0.4.0 and v0.5.0. Now the field is
`error("none cannot be some")`, because an option needs a type for its `none`.
This also happens when the value comes from `ok()` or `?.`, so cast the result:

```
values {a:1},{a:2,b:3} | values {a, y?:this?.b}
-- {a:1,y:error("none cannot be some")}, {a:2,y?:3}
values {a:1},{a:2,b:3} | values {a, y?:ok(b)::int64}
-- {a:1,y?:none::int64}, {a:2,y?:3}
```

### Results that change without an error

- `CREATE TABLE` and `DROP TABLE` output nothing when they succeed. A failed one
  still outputs a status record with its `error`. `INSERT` is unchanged
- `==`, `!=`, `in`, grouping, and `distinct` treat an option as its value.
  `where x == 1` works on an `x?:int64` field (it was a compile error), and
  `values some(1), 1 | count() by this` is one group of 2 (it was two groups).
  `<`, `>`, and arithmetic on an option are still errors; use `??`
- `switch` with an expression picks the first case that is equal by `==`. In
  v0.5.0, `case 0` also matched `""` and `null`, and `case 1` didn't match
  `1::uint8`
- `greatest()` and `least()` no longer convert every argument to the first
  one's type: `greatest(1, 2.5)` is `2.5` (was `2`), and `greatest(1s, 2s)` is
  `2s` (was `2000000000`)
- `is(x, <T>)` looks inside unions: it's `true` for an `int64` in an
  `int64|string`, and for a `Rect` in a named union `type Shape=Circle|Rect`
  (both were `false`). It now agrees with the type assertion `x.(T)`
- Spreading an empty array no longer adds `none` to the element type:
  `[...[1], ...[]]` is `[1]` (was `[1]::[int64|none]`)
- A filter after a join that puts the constant first (`where 2 < left.id`) is no
  longer applied backwards
- `null::foo`, for `type foo=string`, is `null::(foo|null)` (it was a garbled
  value)
- A missing key on a map gives `error("no such field b")` and `?.` gives `none`,
  as on a record (v0.5.0 panicked on constant maps)
- The CSV reader keeps leading spaces inside quoted fields (`" x "`)
- Nets sort IPv4 before IPv6

### New features in v0.6.0

- **`median()` and `quantile()`** aggregates, exact and interpolated:
  `quantile(dur, 0.95)`. Without a name, the output field is `p95`
- **Expressions over aggregates:** `aggregate avg_size:=sum(size)/count() by k`
- **Tables as key-value stores** (in a database): `get(table, key)` returns the
  row with that primary key or `none`, and `put(table, row)` adds a row if its
  key is new and returns a `ref` to it. `deref()` and `resolve()` turn refs back
  into rows
- `hash(x)` returns a 16-byte content hash of any value
- Math: `sin()`, `cos()`, `tan()`, `asin()`, `acos()`, `atan()`, `atan2()`,
  `exp()`, `pi()`
- `-json.maps` reads JSON objects with many distinct keys (such as objects keyed
  by ID) as maps
- Secondary sort keys: `CREATE TABLE ... ORDER BY a, b DESC`
- `strftime()` supports `%G`, `%g`, and the `-` flag (`%-d`), and `date_part()`
  accepts part names in any case
- Float literals without a decimal point, like `1e6`

### Known issues in v0.6.0

Observed while updating this guide:

- `super -s` can write SUP that it can't read back: the elements of an array of a
  union of named types lose their type names when the array is inside another
  named type ([#7860](https://github.com/superdb/super/issues/7860))
- A write that fails partway (`-o` with `parquet`, `arrows`, or `csv`) exits 1 but
  leaves a readable partial file, replacing any existing one. Check the exit
  code ([#7861](https://github.com/superdb/super/issues/7861))
- `median()` and `quantile()` of durations or timestamps give a plain `float64`
  of nanoseconds: `values 1s,2s,4s | median(this)` is `2000000000.`
- Still present from v0.5.0: a parenthesized SQL subquery with `GROUP BY` on the
  right of `in` fails to compile, casting a record with fields of different
  types to `map{string:any}` gives an empty map, and `full outer join` behaves
  like a left join. The [v0.5.0 list](#known-issues-in-v050) has workarounds

## Changes in v0.5.0

v0.5.0 (2026-11-25) makes the type checker stricter and comparisons
consistent, and adds tools for working with union (sum) types: type
assertions, `match`, and type narrowing. Expect to regenerate saved binary
files and databases again, and to fix queries that compare or add values of
mixed types. The full list is in the
[upstream CHANGELOG](https://github.com/superdb/super/blob/main/CHANGELOG.md#050---2026-11-25).

```bash
go install github.com/superdb/super/cmd/super@v0.5.0
```

### Binary files and databases must be regenerated (breaking)

The BSUP format and the database version changed again. v0.5.0 can't read BSUP
files or open databases written by v0.4.0:

```
$ super -s old.bsup
old.bsup: version mismatch: expected 2.0, found 1.0
```

Convert with the v0.4.0 binary first. SUP is a safe interchange format between
v0.4.0 and v0.5.0 (the SUP syntax didn't change):

```bash
super-0.4.0 -s data.bsup > data.sup
super -o data.bsup data.sup

# a database table
super-0.4.0 db -s -c "from mytable" > mytable.sup
```

Then `super db init` a new database, recreate the tables, and load the SUP.

### Comparisons are no longer polymorphic (breaking)

Comparing values of different types used to be quietly `false`. Now the
operands are converted when possible, and otherwise it's an error: a compile
error when the types are known, an error value at run time when they aren't
(e.g. JSON input). `in` follows the same rules. `compare()` still compares
values of any type.

```
values 1 == "a"
-- v0.4.0: false
-- v0.5.0: type mismatch: int64 == string   (compile error, exit 1)
```

On dynamic input the error is a value, and `super` exits 0. A `where` on it
drops the row with no message, so a filter over a mixed-type field still
"works", but a `values`/`put` writes the error into the output:

```bash
printf '{"x":1}\n{"x":"a"}\n' > mixed.json
super -s -c 'values x == 1' mixed.json
# v0.4.0: true, false
# v0.5.0: true, error("type mismatch: string == int64")
```

Every type now has an order, so `<`, `<=`, `>`, and `>=` work on `bool`
(`false < true`), arrays, records, and more, where v0.4.0 gave `false`. NaN now
sorts after all other numbers (v0.4.0 sorted it first).

### Stricter static type checking (breaking)

These are now compile errors:

- **Arithmetic on a union with a non-numeric member**, e.g. `x+1` where `x` is
  `int64|string` (`type mismatch: int64|string + int64`). v0.4.0 gave
  `error("incompatible types")` for the string rows. Narrow first with a type
  assertion or a filter:

  ```
  values {x:1},{x:"a"} | values x.(int64) ?? 0              -- 1, 0
  values {x:1},{x:"a"} | where is(x, <int64>) | values x + 1 -- 2
  ```

- **`LIKE` on a non-string** (`expected type string`); v0.4.0 gave `false`
- **`ok()` or `?.` around a field no input can have**, e.g. `ok({a:1}.b)`
  (`no such field "b"`); v0.4.0 gave `none`

The last one breaks the v0.4.0 idiom for tolerating a missing field. Over a
statically typed file (SUP, BSUP, Parquet, Arrow) where **no** record has
`threat`, `ok(threat) ?? ""` used to give `""` and now fails to compile. It
still works when at least one record has the field. To handle both cases, test
for the field with the new `has()` first:

```
-- tor.sup: {id:1,event:"tor"}   (no record has threat)
values {id, threat: ok(threat) ?? ""}
-- v0.4.0: {id:1,threat:""}
-- v0.5.0: no such field "threat"

values {id, threat: has(this, "threat") ? ok(threat) ?? "" : ""}
-- v0.5.0: {id:1,threat:""}, and the real value where a record has it

-- as a reusable function
fn field_or(r, name, d): (has(r, name) ? ok(r[name]) ?? d : d)
values {id, threat: field_or(this, "threat", "")}
```

`where has(this, "threat")` keeps only records with the field; `is_ok(threat)`
can't be used for that when no input has it. JSON and stdin input are
dynamically typed, so none of this bites there, and `-dynamic` turns off static
checking for any input, bringing back the lenient behavior.

### Outer joins: the unmatched side may be missing (breaking)

After an outer join, the side that may be unmatched is typed as possibly
missing, so a bare `right.color` is a compile error (`field may be missing
(consider ok() or ?.)`) on statically typed input. v0.4.0 produced
`error("no such field right")` for unmatched rows. Use `?.`, which turns the
missing field into `none`:

```
-- OLD
left join (from r.sup) on left.id=right.id | values {id:left.id, color:right.color}
-- NEW
left join (from r.sup) on left.id=right.id
| values {id:left.id, color:this?.right?.color ?? "unpainted"}
```

A filter after an outer join that can't be true for unmatched rows (SQL
`LEFT JOIN ... WHERE r.color='red'`) used to return every left row; it now
returns only the matches.

### `unnest` with a two-field record is gone (breaking)

`unnest {id,a}` (carry `id` along with each element of `a`) is now an error,
`unnest value must be an array or set`. Use `with`, which puts the element
first, or name the element with `:=`:

```
-- OLD: {id:7,a:1}, {id:7,a:2}
values {a:[1,2],id:7} | unnest {id,a}
-- NEW: {a:1,id:7}, {a:2,id:7}
values {a:[1,2],id:7} | unnest a with id
values {a:[1,2],id:7} | unnest item:=a with id   -- {item:1,id:7}, ...
```

The same applies to `unnest {x, arr} into (...)`; write
`unnest arr with x into (...)`. Inside the subquery, refer to `arr` and `x` as
fields of `this`, as before.

### `grep()` is always a regular expression (breaking)

A `grep()` pattern without regex metacharacters used to be a case-insensitive
substring search. Now it's always a regex, so it's case-sensitive. Start the
pattern with `(?i)` to ignore case. Search expressions (`search BAR`, bare
search terms) are unchanged.

```
values grep("BAR", "foobar")      -- v0.4.0: true   v0.5.0: false
values grep("(?i)BAR", "foobar")  -- true
```

### SQL `VALUES` columns are `column1`, `column2`, ... (breaking)

Unnamed columns of SQL `VALUES` rows and tuples follow PostgreSQL:

```
values (1,2)
-- v0.4.0: {c0:1,c1:2}
-- v0.5.0: {column1:1,column2:2}
```

### `none` and `null` changes

- A `none` value is dropped from output. `values ok(b)` over input without
  `b` printed `none` in v0.4.0 and prints nothing now
- A pipe subquery that produces nothing is `none` rather than `null`, so its
  field disappears: `{s:(unnest a | where this > 5)}` is `{}` (was `{s:null}`).
  An array subquery still gives `[]`, and SQL subqueries still give `null`
- Field access on a `null` record gives `null` instead of an error:
  `values null::{a:int64} | values a` is `null`
- `optionize()` treats a field whose type includes `null` like a missing
  field: `optionize(<{a:int64,b:string|null}>)` is `<{a:int64,b?:string}>`
- Casting `null` to an option type that doesn't admit `null` gives `none`

### Other behavior changes

- `under()` of a named union value removes only the name, keeping the union
  type (`under(1::U)` is `1::(int64|string)`, not `1`)
- `position()` counts characters, not bytes (`position("héllo", "l")` is 3,
  was 4)
- JSON output writes infinite and NaN floats as the strings `"+Inf"`, `"-Inf"`,
  and `"NaN"` (v0.4.0 panicked)
- JSON input is batched by size as well as count, 16 MB per batch by default
  (`-json.inputcapbytes`), so inputs with large values use much less memory
- A leading UTF-8 byte order mark is skipped in CSV, TSV, JSON, SUP, and Zeek
  input (it used to end up in the first CSV column name or break detection)

### New features in v0.5.0

- **Type assertions:** `e.(T)` is `e` if it has type `T`, otherwise `none`:
  `x.(int64) ?? 0`
- **`match` expressions** pick a result by type:
  `match this when int64 "int" when string "str" else "other"`
- **Type narrowing:** after `where is(x, <int64>)`, `x` is typed as `int64`
- **`has(r, "field")`** tests whether a record (or record type) has a field, or
  a map has a key. This is not the `has(x)` removed in v0.4.0; for "does this
  expression have a value", keep using `is_ok(x)`
- **Record/map casts:** `{a:1}::map{string:int64}` is `map{"a":1}`, and a map
  casts back to a record (see Known issues for `map{string:any}`)
- `supertypeof()` (the type including fusion types, now super types, which `typeof()` leaves
  out) and type constructors: `array_type()`, `map_type()`, `record_type()`,
  `union_type()`, `option_type()`, and more
- **Materialized subqueries** run once and are reused:
  `let q = materialized (...)`, `with t as materialized (...)`
- `output` can end a subquery, including the body of `unnest ... into`
- `from` takes a `delim` option for CSV: `from data.csv (delim ';')`
- `super -c <query> -- -` reads the lines of stdin into the `args` constant
- **MCP server:** `super db mcp` (stdio) and `super db serve -mcp` let AI agents
  list, describe, query, and load tables

### Known issues in v0.5.0

Observed while updating this guide. Only the first has changed in v0.6.0:

- A record literal with an untyped optional `none` (`{x:1, y?:none}`) still
  panics. Write `y?:none::int64`. (Fixed in v0.6.0, which gives an
  error value)
- A parenthesized SQL subquery with `GROUP BY` on the right of `in` fails to
  compile: `where score in (select max(score) from "f.json" group by date)`
  gives `none|{max:any}: none not handled`. Use an array subquery,
  `in [select ...]`, or a piped subquery, `in (from "f.json" | ...)`
- Casting a record whose fields have different types to `map{string:any}`
  gives an empty map: `{a:1,b:"x"}::map{string:any}` is
  `map{}::map{string:int64|string}`. Name the value type instead:
  `::map{string:int64|string}` gives `map{"a":1,"b":"x"}`
- `full outer join` still behaves like a left join
  ([#6310](https://github.com/superdb/super/issues/6310))

Fixed from the v0.4.0 list below: timestamp subtraction gives a `duration`,
`bucket()` rounds constants, and the JSON reader no longer splits numbers at
buffer boundaries.

## Changes in v0.4.0

v0.4.0 (2026-10-31) is a large release: the vector runtime is now the only
runtime, the binary formats are unified, and the persistent database is back
with SQL tables. Expect to regenerate saved binary files and databases, and to
update some queries. The full list is in the
[upstream CHANGELOG](https://github.com/superdb/super/blob/main/CHANGELOG.md#040---2026-10-31).
The GitHub organization moved too: it's now `github.com/superdb/super`. That
is also the new Go module path, and building from source needs Go 1.27 or
later (v0.3.0 needed 1.24):

```bash
go install github.com/superdb/super/cmd/super@v0.4.0
```

### Binary files and databases must be regenerated (breaking)

The old column-oriented CSUP format is now called BSUP, and the old
row-oriented BSUP lives on as row frames inside the new BSUP. v0.4.0 can't read
BSUP or CSUP files from earlier releases, and can't open databases created by
them. BSUP output is columnar by default (`-rows` writes row frames).

Convert old files **with the old binary** before upgrading. SUP works as an
interchange format unless the data uses sets, maps, named types, or `_`, whose
SUP syntax changed (see below). Arrow IPC or Parquet survive the jump, but sets
become arrays and named types lose their names:

```bash
# Plain data: old binary to SUP, new binary back to BSUP
super-0.3.0 -s data.bsup > data.sup
super -o data.bsup data.sup

# Data with sets/maps/named types: go through Arrow instead. Arrow needs a
# single schema, so merge mixed record types with the OLD binary's `blend`
super-0.3.0 -f arrows -c "blend" data.bsup > data.arrows
super -o data.bsup data.arrows
```

Merging types this way makes fields that are absent from some records `null`
in every record, so prefer the SUP route when it works.

For a database, export each pool with the old binary
(`super-0.3.0 db -s -c "from mypool" > mypool.sup`), then `super db init` a new
database and `super db load` the data into new tables.

### Database: pools are now tables

- _Pools_ are now called _tables_ in commands, flags, help text, and queries.
  `super db create`, `drop`, `rename`, `ls`, and `-use table@branch` keep
  their names
- `super db auth` and `super db login` are replaced by `super db attach` and
  `super db detach`, and the `SUPER_DB` environment variable is gone.
  Commands use the attached database, or the one named by `-attach`
- `super db vector` commands were removed
- Tables are unsorted by default (`-orderby` is optional)
- New SQL statements: `CREATE TABLE`, `CREATE SUPER TABLE`, `INSERT INTO`, and
  `DROP TABLE`. A query can be a script of `;`-separated statements

```bash
# OLD (v0.3.0)
export SUPER_DB=./lake
super db init
super db create -orderby ts:desc logs

# NEW (v0.4.0)
super db init ./mydb
super db attach ./mydb
super db -s -c "CREATE TABLE logs (ts timestamp, msg string) ORDER BY ts DESC"
```

Each statement in a `super db -c` script outputs a status record, so scripts
that expected no output need to discard it (as of v0.6.0, a successful
`CREATE TABLE` or `DROP TABLE` outputs nothing):

```
$ super db -s -c "CREATE TABLE t (x int64); INSERT INTO t VALUES (1)"
{kind:"create_table",stmt:"CREATE TABLE t (x int64)",start:...,end:...,info:{table:"t",id:...,created:true},error:null}
{kind:"insert",stmt:"INSERT INTO t VALUES (1)",start:...,end:...,info:{table:"t",values:1::uint64,commit:...},error:null}
```

### Vector runtime only

`-sam`, `-vam`, and the `SUPER_RUNTIME` environment variable were removed.
Output order of parallel queries can vary from run to run, so add `sort` /
`order by` where you depend on order.

### Input format comes from the file extension (breaking)

The format of a **local file** is determined by its extension (including
`.gz`), not by sniffing its contents. A file with a missing or unrecognized
extension now needs `-i` (use `-i auto` to ask for auto-detection, or
`format auto` on a `from` operator). Stdin and HTTP/HTTPS/S3 URLs without a
recognized extension are still auto-detected.

```bash
# OLD: worked
super -s data
# NEW
super -s -i json data
super -s -i auto data
```

The error is `file format required`, or `file format required at line N`
when the file is named in a `from`:

```
$ super -s data
data: file format required
```

The output format now follows the extension given to `-o` when `-f` isn't
set, and `-i` now takes precedence over a file's extension.

**Convert JSUP files before upgrading.** The JSUP format was removed, and
v0.4.0 doesn't reject old JSUP data: read with `-i json` or `-i auto`, it comes
back as the raw `{type:{kind:"record",...},value:[...]}` envelope, with no
error. Convert with the old binary:

```bash
super-0.3.0 -s data.jsup > data.sup
```

(A `.jsup` file that actually holds SUP can just be renamed to `.sup`.)

### Static type checking (breaking)

`-samplesize` was removed. BSUP, Parquet, Arrow, and SUP inputs are statically
type-checked by default; `-static` extends this to all inputs and `-dynamic`
turns it off. Type checking is strict about unions and possibly missing fields:

```
values y   -- over static input where y is absent from some values:
-- error: field may be missing (consider ok())
```

SQL on JSON (dynamic) input may now fail with `the all-columns (*) pattern
cannot be used for dynamic inputs` or `join on dynamic column "l" requires
table-qualified reference`. Add `-static`:

```bash
super -static -s -c 'select * from "data.json"'
```

### Missing fields, `has()`, `missing()`, and `quiet()` (breaking)

Referencing a missing field is now a `no such field` error rather than
`error("missing")`. On statically typed input (SUP, BSUP, literals) it's a
compile-time error and `super` exits 1.

On **dynamic input (JSON files, stdin)** the error is a value, and `super`
**exits 0**. v0.3.0 failed with exit 1 when no input had the field; v0.4.0
writes the error into the output as if it were data:

```bash
echo '{"a":1}' | super -s -c 'values b' -
# v0.3.0: no such field "b" ... (exit 1)
# v0.4.0: error("no such field b")  (exit 0)
```

Shell fallbacks like `|| default` or `2>/dev/null` no longer catch this, and a
`where` on the error value silently drops the row. Use `ok(x) ?? default`, or
filter with `where is_ok(x)`.

| Removed         | Replacement                        |
|-----------------|------------------------------------|
| `has(x)`        | `is_ok(x)` (v0.5.0's new `has(r, "f")` is a different function) |
| `missing(x)`    | `not is_ok(x)`                     |
| `quiet(x)`      | `ok(x)` (returns `none` on error)  |
| `error("quiet")`| no special handling any more       |
| `['x'] in fields(this)` | `is_ok(x)`; v0.5.0+: `has(this, "x")` (see [v0.5.0](#stricter-static-type-checking-breaking)) |
| `grep('x', typeof(this)::string) ? x : d` | `coalesce(ok(x), d)` |

`exists()` is not a replacement for `has()`: it returns `true` for a missing
field, and even for `exists(error("x"))`. For "missing or empty string", use
`coalesce(nullif(ok(x), ''), 'default')`.

```
-- OLD
where has(a)
values coalesce(quiet(a.b), "default")
-- NEW
where is_ok(a)
values ok(a.b) ?? "default"
```

In SQL, a reference to a missing field now evaluates to `null`. This changes
outer-join results: unmatched columns are `null`, so use `where x is null`
instead of `where is_error(x)`.

### Option types, `none`, `??`, and `?.` (new)

`none` replaces `error("missing")` as the "no value" value, with option types
(`option(int64)`) to hold it. `??` replaces `none` or `null` with its
right-hand side, and `?.` chains through optional values. JSON output omits
fields whose value is `none`.

```
values {x:1, y?:2}, {x:1, y?:none::int64} | values y ?? 0
-- => 2
-- => 0
```

### SUP syntax changes (breaking)

| Old SUP                  | New SUP                                 |
|--------------------------|-----------------------------------------|
| `80::(port=uint16)`      | `type port=uint16` then `80::port`      |
| `\|[1,2]\|`                | `set[1,2]`                              |
| `\|{"a":1}\|`              | `map{"a":1}`                            |
| `_` (none)               | `none`                                  |

The `-persist` flag was removed, since named types can no longer be redefined.
Anonymous unions are flat: one can't contain another anonymous union (a named
union still can). The same set/map syntax applies in queries, e.g.
`collect_map(map{k:v})`.

### Renamed functions and types (breaking)

- **`max(a,b)` / `min(a,b)`** (non-aggregate) → **`greatest(a,b)` /
  `least(a,b)`**. The `max()` / `min()` aggregates are unchanged
- **`time` → `timestamp`.** `x::time` now errors with "type not yet
  implemented", because `time` now means the SQL time-of-day type. Type
  comparisons fail with no error: `typeof(now()) == <time>` is `true` on
  v0.3.0 and `false` on v0.4.0. No single cast works on both versions (v0.3.0
  doesn't know `timestamp`), so rather than detect the version at runtime,
  pin each script to one, e.g. `export ASDF_SUPERDB_VERSION=0.4.0` with
  asdf-superdb
- **Fusion names swapped:** `blend` → `fuse`, `fuse` → `superfuse`,
  `unblend()` → `defuse()`, `defuse()` → `superdefuse()`. A query that uses
  `fuse` or `defuse()` still runs but now does what `blend` / `unblend()` did
- **`fields()` → `paths()`**, which descends into arrays, sets, and maps.
  For jq-style top-level keys, use the new `keys()`
- **`flatten()`** returns `{path,value}` instead of `{key,value}` and descends
  into arrays, sets, and maps; `unflatten()` takes the new form

```
-- OLD
values max(a, b), fields({a:1})
put ts := ts_str::time
unflatten([unnest flatten(r) | {key, value: f(value)}])
-- NEW
values greatest(a, b), keys({a:1})
put ts := ts_str::timestamp
unflatten([unnest flatten(r) | {path, value: f(value)}])
```

### Other behavior changes

- `collect()` returns `[]` (not `null`) when there's nothing to collect.
  `collect()`, `array_agg()`, and `union()` keep `null` values, and `collect()`
  and `array_agg()` preserve input order
- `join` no longer treats two `null` keys as matching
- `grep()` and search expressions no longer match field names
- `typeof()` returns the subtype of a fusion value. Fusion values are
  auto-defused in every output format except BSUP (use `-fusion` to see them;
  `-superfused` as of v0.6.0)
- Type fusion: a field absent from some inputs gets a `T|missing` union
  instead of becoming optional (`optionize()` converts it). An empty array,
  set, or map has element type `none` (`typeof([])` is `<[none]>`)
- `under()` of a type value unwraps one level (`under(<[int64]>)` is `<int64>`)
- The JSON reader errors on duplicate field names (it used to keep the last)
- Out-of-range array indexing gives `error({message:"index out of range",...})`
- File paths in output and messages no longer have a `file://` prefix
- `AWS_S3_ENDPOINT` is now `AWS_ENDPOINT_URL_S3`
- Removed: the JSUP format, the `table` output format, and `-fusemem`. The
  Python client moved to [superdb-python](https://github.com/superdb/superdb-python)
- Homebrew: `brew install super` (core casks, not the brimdata tap)

### New features in v0.4.0

- Method-style calls: `s.trim().upper()`, `s.split(",")`
- Shell args after `--` become the `args` string-array constant:
  `super -c 'values args[0]' -- hello`
- `array_agg` aggregate, including `distinct`
- `keys()` and `values()` for records and maps
- `optionize()` and `sum_type()` type functions
- Native `uuid` type, recursive types, and the `any` type
- `type T = (query)` binds a type computed by a query
- Dot and index navigation into type values: `<{a:{b:string}}>.a.b`
- `from` can have a parent operator, and expression-based `from` works in
  `super db` queries
- `super compile` accepts `-i`
- Parquet reader supports maps

### Known issues in v0.4.0

These were observed while updating this guide and may be upstream bugs. All
but the `y?:none` panic (fixed in v0.6.0) and `full outer join` were fixed in
v0.5.0:

- Subtracting two timestamps returns a `timestamp` (`1970-01-01T00:00:04Z`)
  instead of a `duration` (`4s`), a regression of upstream #1792. Cast it:
  `(end - start)::duration`
- A record literal with an untyped optional `none` (`{x:1, y?:none}`) panics.
  Write `y?:none::int64` instead
- The JSON reader splits a top-level number that straddles a 512 KiB buffer
  boundary into two values, in files and on stdin
  (`seq -f %.0f 1 1000000 | super -c 'count()' -` gives 1000010). JSON objects and
  strings are fine. For a stream of bare numbers, read it with `-i sup` or
  `-i line`
- `bucket()` doesn't round when both arguments are constants:
  `values bucket(2026-01-01T01:45:30Z, 1h)` returns the timestamp unchanged.
  On field values it works (`count() by bucket(ts, 1h)`)
- `full outer join` still behaves like a left join
  ([#6310](https://github.com/superdb/super/issues/6310))

## Changes in v0.3.0

### BSUP v2 format (breaking)

As of v0.3.0, the BSUP binary format has been advanced to v2. `super` will no
longer read BSUP v1 format as input. If you have valuable data stored in BSUP v1
files, convert them using a v0.2.0 binary before upgrading:

```bash
# Convert v1 BSUP to SUP (using old binary), then back to v2 BSUP (using new binary)
super-0.2.0 -s data.bsup > data.sup
super -f bsup data.sup > data-v2.bsup
```

### collect on empty stream returns null

> **Superseded in v0.4.0:** `collect()` on an empty stream now returns `[]`.

In 0.1.0 through 0.3.0, `collect()` on an empty stream returns `null` instead of producing
no output. This can cause subtle downstream bugs — `this in null` drops all
records instead of preserving them:

```
-- Empty collect returns null:
values [1,2,3] | unnest this | where false | collect(this)
-- Returns: null

-- Downstream gotcha: "not in null" filters out everything:
values ["a","b","c"] | unnest this | where not (this in null) | collect(this)
-- Returns: null  (all records dropped!)

-- Guard with coalesce or check for empty array:
values ["a","b","c"] | unnest this
  | where not (this in coalesce(null, []))
  | collect(this)
-- Returns: ["a","b","c"]
```

### collect and union drop quiet errors

> **Superseded in v0.4.0:** `quiet()` and `error("quiet")` were removed.

In `collect` and `union` aggregate functions, `error("quiet")` values are now
dropped. `error("missing")` values are still preserved.

### null values ignored in concat and f-strings

The `concat` function and f-string interpolation now silently ignore `null`
values instead of propagating them.

### New features in v0.3.0

#### `debug` operator

Tap into a pipeline to emit debugging values to stderr without affecting the
main output. Supports an optional expression and filter clause:

```
values 1,2,3 | debug f'val={this}' filter (this > 1) | pass
```

Debug output goes to stderr in SUP format. See the `tutorial:debug` topic for
detailed usage including `fork`-based patterns and subquery aggregation.

#### `infer` operator

Samples input and auto-detects native types for string values, casting them
to the inferred type. Useful for cleaning up CSV or other string-heavy data:

```
infer [ <limit> ]
```

Candidate types: `int64`, `float64`, `ip`, `net`, `time`, `bool`. Default
sample size is 100 records; set to 0 to analyze all input.

#### `defuse` and `unblend` functions

> **Renamed in v0.4.0:** these are now `superdefuse()` and `defuse()`
> respectively (see [Changes in v0.4.0](#changes-in-v040)).

`defuse(val)` reverses the effects of `fuse` — converts fusion types back to
their original types by downcasting union values to their subtype equivalent.

`unblend(val)` reverses the effects of `blend` — removes union types and
eliminates optional fields without values from records.

#### Other new features

- **`db vacate` command** — vacate database pools (tables, as of v0.4.0)
- **Optional fields in record expressions** — record fields can now be marked
  optional with `?` syntax
- **Fusion types** — new type system feature for complete type fusion
- **Named types in `upcast` function** — upcast now supports named types

## Formatting Conventions

When performing upgrades, follow these formatting conventions for consistency:

### Use double quotes for query strings

Single-quoted strings are valid SuperDB syntax, so use double quotes for the
shell query string to avoid confusion:

```bash
-- GOOD
super -s -c "values 'hello'"

-- AVOID (works but confusing)
super -s -c 'values "hello"'
```

### Multi-line query formatting

For multi-line queries, use this format:

```bash
super -j -c "
  unnest this
  | cut Id,Name
" -
```

- Opening double-quote ends the first line
- Query content starts on new line, indented 2 spaces from `super`
- Closing double-quote on its own line, aligned with `super`

### Switch ordering

Place `-c` last, with all other switches before it:

```bash
super -s -f json -c "values this" input.json
```
