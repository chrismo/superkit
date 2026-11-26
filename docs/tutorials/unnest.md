---
title: "unnest"
name: unnest
description: "Guide to the unnest operator including nested unnest...into patterns."
layout: default
nav_order: 9
parent: Tutorials
superdb_version: "0.5.0"
last_updated: "2026-11-26"
---

# unnest

The `unnest` operator has this signature in the super docs:

```
unnest [<name>:=]<expr> [ with <assignments> ] [ into ( <query> ) ]
```

The simple form of unnest is pretty straightforward, to loop over each value in
the `<expr>` array. In this simple example, we `collect` the values output by
`seq 1 3` into an array, and then `unnest` each value back out again.

```mdtest-command
seq 1 3 | super -s -c "
  collect(this)
  | unnest this
" -  
```
```mdtest-output
1
2
3
```

## unnest ... into examples

`unnest ... into` gets more interesting when you need other values alongside
each element. The `with` clause carries them along. The docs explain it like
this:

> To carry other values along with each unnested element, give the unnested
> value a name with `:=` or list the values in a `with` clause. Then each
> derived value is a record whose first field is an element and whose other
> fields are the `with` values, which are copied to each derived value.

So `unnest bar with foo` produces, for each element of the `bar` array:

```
{bar:<elem0>,foo:<foo>}
{bar:<elem1>,foo:<foo>}
...
```

> Before v0.5.0, this was written as a two-field record, `unnest {foo, bar}`,
> where the second field was the array to unnest. v0.5.0 dropped that special
> case, so `unnest {foo, bar}` is now an error (`unnest value must be an array
> or set`). Note that the element now comes first in the derived record.

Let's expand on our previous example a bit. We collect the values 1,2,3 into an
array, as before then package that up as the values of both fields in a new
record.

```mdtest-command
seq 1 3 | super -s -c "
  collect(this)
  | {foo:this, bar:this}
  | unnest bar with foo into (
      -- for each value in the bar array, pass that value plus all of foo each time
      values f'foo is {this.foo}, bar is {this.bar}'
    )
" -
```
```mdtest-output
"foo is [1,2,3], bar is 1"
"foo is [1,2,3], bar is 2"
"foo is [1,2,3], bar is 3"
```

You can see here, `foo` is the `with` value and so is passed in as-is, while
`bar` is each individual value in the array.

But what this means is we can actually do a pair of nested `unnest` loops, like
so: 

```mdtest-command
seq 1 3 | super -s -c "
  collect(this)
  | {foo:this, bar:this}
  | unnest bar with foo into (
      -- for each value in the bar array, pass that value plus all of foo each time
      unnest foo with bar into (
        -- now, for each value in the foo array, pass that value plus the single value
        -- from the outer unnest
        values f'foo is {this.foo}, bar is {this.bar}'
      )
    )
" -
```
```mdtest-output
"foo is 1, bar is 1"
"foo is 2, bar is 1"
"foo is 3, bar is 1"
"foo is 1, bar is 2"
"foo is 2, bar is 2"
"foo is 3, bar is 2"
"foo is 1, bar is 3"
"foo is 2, bar is 3"
"foo is 3, bar is 3"
```

## as of versions

```mdtest-command
super --version
```
```mdtest-output
Version: v0.5.0
```
