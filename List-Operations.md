# List operations

skLambda can run a lambda across a whole list for you — transforming, filtering, folding, or sorting it — so you don't have to write the loop yourself.

These all take a list on the left and a lambda (or [predicate](Predicates)) on the right. See [Lambdas](Lambdas) for how to make those.

## Map — transform every element

`mapped with` runs a one-argument lambda on each element and gives back a new list the same size. Each element is replaced by what the lambda returns.

```applescript
set {_double} to lambda (n: number) -> number:
    return {_n} * 2
set {_doubled::*} to (3, 5, 2) mapped with {_double}
# {_doubled::*} is 6, 10, 4
```

You can also write `mapped using` or `mapped through`. If the lambda returns nothing for an element, that element is dropped.

## Filter — keep only matching elements

`filtered where ... passes` keeps the elements a [predicate](Predicates) passes for, and drops the rest. The result is a shorter list.

```applescript
set {_big} to lambda (n: number): {_n} > 3
set {_kept::*} to (3, 5, 2, 8) filtered where {_big} passes
# {_kept::*} is 5, 8
```

With a list of predicates, an element is kept only if **all** of them pass — the same all-of rule as a bare `passes` check.

## Count — how many match

`count of ... where ... passes` is like filter, but gives you just the number of matches.

```applescript
set {_n} to count of {_players::*} where {_is-op} passes
```

## First — the first match

`first of ... where ... passes` returns the first element a predicate passes for, then stops looking — cheaper than filtering the whole list and taking element 1. Returns nothing if no element matches.

```applescript
set {_winner} to first element of {_players::*} where {_alive} passes
```

## Reduce — fold a list to one value

`reduced with` combines a list down to a single value using a two-argument lambda. It goes left to right: the first argument is the running result (the accumulator), the second is the next element.

```applescript
set {_add} to lambda (a: number, b: number) -> number:
    return {_a} + {_b}
set {_total} to (3, 5, 2) reduced with {_add}
# add(3, 5) = 8, then add(8, 2) = 10  ->  {_total} is 10
```

A one-element list reduces to that element (the lambda never runs). An empty list reduces to nothing. You can also write `reduced using`.

## Sort — order by a key

`sorted by` orders a list using a lambda that pulls a sort key out of each element. The lambda runs once per element and returns something comparable (a number, text, …); the list comes back ordered by those keys, lowest first.

```applescript
set {_score} to lambda (p: player) -> number:
    return {_p}'s level
set {_ranked::*} to all players sorted by {_score}
# players ordered by level, lowest first
```

Elements whose keys can't be compared keep their original order (the sort is stable).

## Quick reference

| Operation | Gives back | Lambda it takes |
|---|---|---|
| `%list% mapped with %lambda%` | a new list, same size | 1-arg value lambda |
| `%list% filtered where %predicate% passes` | a shorter list | predicate |
| `count of %list% where %predicate% passes` | a number | predicate |
| `first of %list% where %predicate% passes` | one element | predicate |
| `%list% reduced with %lambda%` | one value | 2-arg lambda |
| `%list% sorted by %lambda%` | the list, reordered | 1-arg key lambda |

For full working examples, see [Examples](Examples).
