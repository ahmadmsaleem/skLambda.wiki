# Predicates

A **predicate** is a lambda you use as a yes/no test. You give it a value, and it answers `true` or `false`.

The easiest way to make one is an [inline lambda](Lambdas#inline-lambdas) with a condition body:

```applescript
set {is-op} to lambda (p: player): {_p} is op
```

This lambda takes a player and returns whether that player is op.

> Storing a lambda in a **global** variable (`{is-op}`, as above) makes Skript log a "cannot be saved" warning on load: lambdas are live code, so they can't be written to disk and won't survive a restart. The warning is harmless, and the lambda works normally until the server stops. Use a global when several triggers share the predicate, and a local (`{_is-op}`) when only one does.

## `passes`: running the test

Use `passes for` to run a predicate and check its answer.

```applescript
set {is-op} to lambda (p: player): {_p} is op

if {is-op} passes for player:
    send "you're staff" to player
```

A predicate runs in its own little space, so it can't see the variables around it. That's why you give it the value to test **as an argument**, after `for`.

You can also write `matches` or `holds` instead of `passes`. They mean the same thing.

```applescript
if {is-op} matches for player:
    ...
```

## Saying "no": `doesn't pass` and `not`

To check that a test **fails**, you have two choices:

```applescript
if {is-op} doesn't pass for player:
    send "not staff" to player

if not {is-op} passes for player:
    send "not staff" to player
```

Both do the same thing.

## Flipping a predicate: `negated`

`doesn't pass` and `not` flip the answer of a single check. `negated %lambda%` (or `negation of %lambda%`) is different: it hands you back a **new predicate** that passes exactly when the original would fail. Because it's a predicate itself, you can store it, pass it around, and drop it into [list operations](List-operations).

```applescript
set {_is-op} to lambda (p: player): {_p} is op
set {_not-op} to negated {_is-op}

if {_not-op} passes for player:
    send "you're not staff" to player
```

This shines when you filter a list, where there's no inline "doesn't" to reach for. Drop it into Skript's `where` filter:

```applescript
set {_visitors::*} to all players where [{_not-op} passes for input]
send "%size of {_visitors::*}% non-op players online" to player
```

Added in 1.1.0. For how `where [... passes for input]` filters a list, see [List operations](List-operations#filter-count-and-find-with-a-predicate).

## A list of predicates

You can keep many predicates in a list and test them together.

```applescript
add lambda (p: player): {_p} is op to {is-admin::*}
add lambda (p: player): name of {_p} is "eult" to {is-admin::*}
```

By default, the value must pass **every** predicate in the list:

```applescript
if {is-admin::*} passes for player:        # true only if ALL of them pass
    send "welcome, admin" to player
```

### Choosing how many must pass

Put one of these words in front to change the rule:

| Word | Passes when... |
|---|---|
| `all of` (the default) | **every** predicate passes |
| `any of` | **at least one** passes |
| `none of` | **no** predicate passes |

```applescript
if all of {mod::*} passes for {_p}:    # every check passes
    ...

if any of {mod::*} passes for {_p}:    # at least one passes
    ...

if none of {mod::*} passes for {_p}:   # not a single one passes
    ...
```

`{mod::*} passes` and `all of {mod::*} passes` mean exactly the same thing.

### Counting quantifiers

When "all", "any", and "none" aren't precise enough, name a number. These check **how many** predicates in the list pass.

| Form | Passes when... |
|---|---|
| `at least N of` | **N or more** predicates pass |
| `at most N of` | **N or fewer** pass |
| `exactly N of` | **exactly N** pass |

```applescript
if at least 2 of {requirements::*} passes for {_p}:    # two or more hold
    send "access granted" to {_p}

if exactly 3 of {requirements::*} passes for {_p}:     # all three, no more, no less
    send "full clearance" to {_p}

if at most 0 of {requirements::*} passes for {_p}:     # not a single one
    send "you meet none of them" to {_p}
```

They line up with the words above: `at least 1 of` is `any of`, and `at most 0 of` is `none of`. Added in 1.2.0.

### Empty lists

If the list is empty:

- `all of` and `any of` -> **never** pass (there's nothing that passed).
- `none of` -> **always** passes (nothing passed, which is what it wants).
- counting quantifiers compare against a count of zero, so `at most N of` and `exactly 0 of` pass, while `at least N of` (with N of 1 or more) does not.

## Predicates as listener filters

A predicate is a clean way to filter a [listener](Listeners). Put it right in the `where` part.

```applescript
set {is-stone} to lambda (b: block): {_b} is stone

listen for block break where {is-stone} passes for event-block:
    on trigger:
        send "stone!" to event-player
```

## Always and never

skLambda comes with two ready-made predicates: `always()` and `never()`. They ignore whatever you give them: `always()` always passes, `never()` never does.

```applescript
if always() passes for player:     # always true
    send "everyone sees this" to player

if never() passes for player:      # always false
    send "nobody sees this" to player
```

They slot in anywhere a predicate is expected. One handy use is a feature flag you flip by swapping a single line:

```applescript
set {_gate} to always()      # change to never() to close the gate for everyone
if {_gate} passes for player:
    send "gate open" to player
```

They also work as list filters. See [List operations](List-operations#filter-count-and-find-with-a-predicate).

## Notes

- A lambda that returns anything other than `true` counts as **not** passing.
- You can pass more than one value after `for` if your predicate takes more than one argument.

For more on making lambdas, see [Lambdas](Lambdas).
