# Lambdas

A **lambda** is a small function that you can save in a variable, pass around, and run later.

Think of it like saving a recipe in a box. The recipe doesn't cook anything by itself. You give the box to someone, and **they** cook with it when they want to.

## Making a lambda

```applescript
set {_double} to lambda (n: number) -> number:
    return {_n} * 2
```

What this says:

- `lambda` — start a lambda.
- `(n: number)` — it takes one argument called `n`, which must be a number.
- `-> number` — it gives back a number.
- `return {_n} * 2` — the value it gives back is `n * 2`.

Inside the body, the arguments become local variables: `n` becomes `{_n}`.

### Lambdas with no return value

If the lambda just **does** something and gives nothing back, leave off the `-> type`.

```applescript
set {_greet} to lambda (p: player):
    send "Hello %{_p}%!" to {_p}
```

### Lambdas with no arguments

If the lambda takes no input, leave off the `( ... )`.

```applescript
set {_now} to lambda -> number:
    return unix timestamp of now
```

## Inline lambdas

If the body is just one line, you can write the whole lambda on one line. Put the body right after the `:`.

```applescript
set {_is-op} to lambda (p: player): {_p} is op
```

This is handy for short lambdas. The body can be one of two things:

- A **condition** (like `{_p} is op`). The lambda gives back `true` or `false`. This is called a **predicate** — see [Predicates](Predicates).
- An **effect** (like `send "hi" to {_p}`). The lambda just does it and gives nothing back.

```applescript
# a predicate — returns yes/no
add lambda (n: number): {_n} > 0 to {positive-checks::*}

# an effect — just does something
run lambda (p: player): send "hi" with player
```

For longer bodies, or when you need an explicit `return`, use the section form (the `lambda ...:` block shown above) instead.

## Calling a lambda

There are two ways to use a lambda after you have one.

### `call` — when you want the value back

```applescript
set {_x} to call lambda {_double} with 5
# {_x} is now 10
```

There are a few ways to write this. They all mean the same thing:

```applescript
set {_x} to call lambda {_double} with 5
set {_x} to invoke lambda {_double} with 5
set {_x} to calling lambda {_double} with 5
set {_x} to the result of calling lambda {_double} with 5
```

Pick whichever reads best in your line.

```applescript
set {_t} to invoke lambda {_now}
```

If the lambda takes more than one argument, separate them with commas:

```applescript
set {_sum} to lambda (a: number, b: number) -> number:
    return {_a} + {_b}

set {_total} to call lambda {_sum} with 3, 4
# {_total} is 7
```

### `run` — when you don't care about the return value

```applescript
run lambda {_greet} with player
```

`run` is for lambdas that just do something. It throws away any return value.

## Lambdas that return lambdas

A lambda can return another lambda. This lets you build small "factories".

```applescript
set {_make_adder} to lambda (n: number) -> object:
    set {_inner} to lambda (x: number) -> number:
        return {_x} + {_n}
    return {_inner}

set {_plus5} to call lambda {_make_adder} with 5
set {_r} to call lambda {_plus5} with 10
# {_r} is 15
```

The inner lambda remembers `{_n}` from the outer one. So `{_plus5}` is now a lambda that always adds 5.

## Turning a function into a lambda

Already have a Skript `function`? You can wrap it in a lambda with `function lambda "name"`. Now you can store it, pass it around, and call it like any other lambda.

```applescript
function double(amount: number) :: number:
    return {_amount} * 2

set {_reward} to function lambda "double"

set {_x} to call lambda {_reward} with 5     # 10
run lambda {_reward} with 21                 # just runs it
add {_reward} to {_doublers::*}              # store it for later
```

The function is looked up by its name when the lambda runs. Arguments you pass are handed to the function in order.

## Type hints

Skript has an experimental feature called **type hints**. When a script turns it on, Skript remembers what kind of value a local variable holds, and warns you at parse time when you use it in a way that makes no sense.

skLambda works with this. When you write `set {_x} to lambda ...:`, Skript now knows `{_x}` holds a lambda. Listeners work the same way (see [Listeners](Listeners)).

Turn it on by putting `using type hints` at the very top of your script:

```applescript
using type hints

command /testlambda:
    trigger:
        set {_double} to lambda (n: number) -> number:
            return {_n} * 2

        set {_result} to call lambda {_double} with 5
        send "Result: %{_result}%" to sender

        # This line is a mistake — you can't lowercase a lambda.
        # With type hints on, Skript catches it as a parse error.
        set {_bad} to {_double} in lowercase
```

Without `using type hints`, the bad line still loads (Skript treats the variable as "could be anything"); it just won't be caught early. Turning hints on is a nice way to catch slip-ups while you write.

This is a Skript feature, not a skLambda setting — see Skript's own docs for the details. It's experimental, so it may change.

## When are lambdas useful?

- You want to **save behavior in a variable** and run it later.
- You want a different bit of code to **decide what runs**.
- You want to make small **reusable helpers** without making a full Skript function.

For using a lambda as a yes/no test, see [Predicates](Predicates).
For running a lambda across a whole list, see [List operations](List-operations).
For event listeners, see [Listeners](Listeners).
