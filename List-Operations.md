# List operations

skLambda can run a lambda across a whole list for you — transforming, folding, sorting, or picking an extreme element — so you don't have to write the loop yourself.

Each of these takes a list on the left and a lambda on the right. See [Lambdas](Lambdas) for how to make those.

For **filtering, counting, and finding** a list with a [predicate](Predicates), you don't need a special skLambda expression — Skript's own `where`, `number of`, and `first element of` already do it. See [Filter, count, and find with a predicate](#filter-count-and-find-with-a-predicate) below.

> **Changed in 1.1.1.** skLambda used to ship its own `%list% filtered where … passes`, `count of %list% where … passes`, and `first of %list% where … passes`. Those duplicated what Skript core already provides, so they were **removed**. Combine a predicate with Skript's built-in filter instead, as shown below. The lambda forms (`mapped with`, `reduced with`, `sorted by`, `highest`/`lowest of … by`) are unchanged.

## Map — transform every element

`mapped with` runs a one-argument lambda on each element and gives back a new list the same size. Each element is replaced by what the lambda returns.

```applescript
set {_double} to lambda (n: number) -> number:
    return {_n} * 2
set {_doubled::*} to (3, 5, 2) mapped with {_double}
# {_doubled::*} is 6, 10, 4
```

You can also write `mapped using` or `mapped through`. If the lambda returns nothing for an element, that element is dropped.

## Reduce — fold a list to one value

`reduced with` combines a list down to a single value using a two-argument lambda. It goes left to right: the first argument is the running result (the accumulator), the second is the next element.

```applescript
set {_add} to lambda (a: number, b: number) -> number:
    return {_a} + {_b}
set {_total} to (3, 5, 2) reduced with {_add}
# add(3, 5) = 8, then add(8, 2) = 10  ->  {_total} is 10
```

A one-element list reduces to that element (the lambda never runs). An empty list reduces to nothing. You can also write `reduced using`.

### Starting value: `reduced with … from`

`%list% reduced with %lambda% from %start%` sets what the running result begins at. Now the lambda runs once for **every** element — the first call combines the start value with element 1.

```applescript
set {_total} to (3, 5, 2) reduced with {_add} from 100
# add(100, 3) = 103, add(103, 5) = 108, add(108, 2) = 110  ->  {_total} is 110
```

Two things this gives you:

- An **empty list** safely returns the start value instead of nothing.
- The start can be a **different type** than the elements — for example, folding a list of items down into one piece of text.

Added in 1.1.0.

## Sort — order by a key

`sorted by` orders a list using a lambda that pulls a sort key out of each element. The lambda runs once per element and returns something comparable (a number, text, …); the list comes back ordered by those keys, lowest first.

```applescript
set {_score} to lambda (p: player) -> number:
    return {_p}'s level
set {_ranked::*} to all players sorted by {_score}
# players ordered by level, lowest first
```

Elements whose keys can't be compared keep their original order (the sort is stable).

## Highest and lowest — the top element by a key

`highest of … by` and `lowest of … by` give you back the single element with the biggest (or smallest) key. You write a lambda that scores each element, and you get the winning **element** itself — not the score.

```applescript
set {_score} to lambda (p: player) -> number:
    return {_p}'s level
set {_top} to highest of all players by {_score}     # the highest-level player
set {_bottom} to lowest of all players by {_score}   # the lowest-level player
```

You can write `max` for `highest` and `min` for `lowest`. Ties keep the first one found; an empty list gives nothing. This is cheaper than sorting the whole list when you only want the one extreme element.

Added in 1.1.0.

## Filter, count, and find with a predicate

skLambda has no dedicated filter, count, or first expression — Skript core already gives you all three. Pair a [predicate](Predicates) with Skript's built-in filter using the `input` keyword, which stands for the element being tested.

**Filter** — keep only the elements the predicate passes for, with Skript's `%list% where [...]`:

```applescript
set {_big} to lambda (n: number): {_n} > 3
set {_kept::*} to (3, 5, 2, 8) where [{_big} passes for input]
# {_kept::*} is 5, 8
```

**Count** — wrap that filter in Skript's `number of`:

```applescript
set {_n} to number of ({_players::*} where [{_is-op} passes for input])
```

**First** — wrap it in Skript's `first element of`; Skript stops at the first match, so it's cheap:

```applescript
set {_winner} to first element of ({_players::*} where [{_alive} passes for input])
```

A predicate list works too: `[{_checks::*} passes for input]` keeps an element only if **all** of them pass — the same all-of rule as a bare `passes` check. For "doesn't match", reach for a [`negated`](Predicates#flipping-a-predicate-negated) predicate.

> These three used to have skLambda spellings (`filtered where … passes`, `count of … where … passes`, `first of … where … passes`); they were **removed in 1.1.1** as duplicates of Skript core. The `where [... passes for input]` form above replaces all of them.

## Quick reference

| Operation | Gives back | Lambda it takes |
|---|---|---|
| `%list% mapped with %lambda%` | a new list, same size | 1-arg value lambda |
| `%list% reduced with %lambda% [from %start%]` | one value | 2-arg lambda |
| `highest of %list% by %lambda%` (`max`) | one element | 1-arg key lambda |
| `lowest of %list% by %lambda%` (`min`) | one element | 1-arg key lambda |
| `%list% sorted by %lambda%` | the list, reordered | 1-arg key lambda |

For filtering, counting, and finding, use Skript's own list tools with a predicate (see above):

| Want | Skript core + predicate |
|---|---|
| keep matching elements | `%list% where [%predicate% passes for input]` |
| how many match | `number of (%list% where [%predicate% passes for input])` |
| the first match | `first element of (%list% where [%predicate% passes for input])` |

For full working examples, see [Examples](Examples).
