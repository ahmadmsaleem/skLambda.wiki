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

## Calling a lambda

There are two ways to use a lambda after you have one.

### `call` — when you want the value back

```applescript
set {_x} to call lambda {_double} with 5
# {_x} is now 10
```

You can also write `invoke` instead of `call`. They mean the same thing.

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

## When are lambdas useful?

- You want to **save behavior in a variable** and run it later.
- You want a different bit of code to **decide what runs**.
- You want to make small **reusable helpers** without making a full Skript function.

For event listeners, see [Listeners](Listeners).
