# skLambda

Welcome to the **skLambda** wiki.

skLambda is a Skript addon that adds **lambdas** (small functions you can save and run later), **predicates** (lambdas used as yes/no tests), and **listeners** (short, temporary event listeners that clean up after themselves).

## A quick taste

A listener that runs a 30-second mining challenge — no global event, no flag variables, no manual cleanup:

```applescript
command /challenge:
    trigger:
        send "mine 10 stone in 30s" to player
        listen for block break where event-block is stone:
            countdown: 30 seconds
            triggers: 10
            on trigger:
                send "keep going... (%remaining triggers% left)" to event-player
            on completion:
                send "you did it!" to event-player
                give 1 diamond to event-player
            on timeout:
                send "too slow!" to event-player
```

A lambda you save and call later:

```applescript
set {_double} to lambda (n: number) -> number:
    return {_n} * 2

set {_x} to call lambda {_double} with 5     # 10
```

A predicate that answers a yes/no question:

```applescript
set {is-op} to lambda (p: player): {_p} is op

if {is-op} passes for player:
    send "you're staff" to player
```

## Documentation

- **[Lambdas](Lambdas)** — make a lambda, call it, and pass it around. Includes inline lambdas and turning a function into a lambda.
- **[Predicates](Predicates)** — use lambdas as yes/no tests with `passes`, and combine many of them.
- **[Listeners](Listeners)** — temporary event listeners with timers, counters, and callbacks.
- **[Configuration](Configuration)** — the `config.yml` options and the `/sklambda` command.
- **[Examples](Examples)** — full, ready-to-run scripts that mix everything together.


## Links

- [GitHub](https://github.com/ahmadmsaleem/skLambda)
- [Modrinth](https://modrinth.com/plugin/sklambda)
- [SkriptHub docs](http://skripthub.net/docs/?addon=skLambda)
