# Predicates

A **predicate** is a lambda you use as a yes/no test. You give it a value, and it answers `true` or `false`.

The easiest way to make one is an [inline lambda](Lambdas#inline-lambdas) with a condition body:

```applescript
set {is-op} to lambda (p: player): {_p} is op
```

This lambda takes a player and returns whether that player is op.

## `passes` — running the test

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

### Empty lists

If the list is empty:

- `all of` and `any of` → **never** pass (there's nothing that passed).
- `none of` → **always** passes (nothing passed, which is what it wants).

## Predicates as listener filters

A predicate is a clean way to filter a [listener](Listeners). Put it right in the `where` part.

```applescript
set {is-stone} to lambda (b: block): {_b} is stone

listen for block break where {is-stone} passes for event-block:
    on trigger:
        send "stone!" to event-player
```

## Notes

- A lambda that returns anything other than `true` counts as **not** passing.
- You can pass more than one value after `for` if your predicate takes more than one argument.

For more on making lambdas, see [Lambdas](Lambdas).
