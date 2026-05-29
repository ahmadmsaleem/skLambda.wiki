# Listeners

A **listener** is a temporary event listener. It only listens for a while, then turns itself off.

Normal Skript event blocks (`on damage:`, `on chat:`, etc.) listen forever and run for every player. A skLambda listener is the opposite: it belongs to **one situation** (one command run, one player, one fight), and it ends on its own.

## The simplest listener

```applescript
listen for chat:
    on trigger:
        send "%message%" to console
```

This starts listening for chat **right now**, and runs the body each time someone chats.

But this listens forever and for everyone. That's usually not what you want. The next sections show how to limit it.

## Filtering events with `where`

Use `where` to make the listener only react to events that match a rule.

You can write one rule inline:

```applescript
listen for damage where victim is {_p}:
    on trigger:
        send "ouch" to victim
```

Or you can use a `where:` section with multiple rules. The event must match **all** of them.

```applescript
listen for block break:
    where:
        event-player is {_p}
        event-block is diamond ore
        event-player is sneaking
    on trigger:
        send "sneaky diamond!" to event-player
```

If an event doesn't match the rules, `on trigger:` is not run.

## Stopping after some time: `countdown`

`countdown:` ends the listener after a time limit.

```applescript
listen for chat where player is {_p}:
    countdown: 15 seconds
    on trigger:
        broadcast "[%{_p}%] %message%"
    on timeout:
        send "shout mode off" to {_p}
```

When the time runs out:

- `on timeout:` runs (if you wrote one).
- The listener turns itself off.

## Stopping after N events: `triggers`

`triggers:` ends the listener after it has fired a set number of times.

```applescript
listen for chat where player is {_p}:
    triggers: 3
    on trigger:
        send "you said: %message%" to {_p}
    on completion:
        send "that's enough" to {_p}
```

When the count is reached:

- `on completion:` runs (if you wrote one).
- The listener turns itself off.

You can use `countdown:` and `triggers:` together. Whichever happens first wins.

## The three callbacks

Inside a listener you can write up to three sub-sections.

| Block | When it runs |
|---|---|
| `on trigger:` | Every time the event happens and passes `where`. |
| `on completion:` | When `triggers:` is reached. |
| `on timeout:` | When `countdown:` runs out. Needs `countdown:`. |

All three are optional, but a listener with none of them does nothing.

## Inside `on trigger:`

You have a few extra tools that only work inside `on trigger:`.

### `cancel listener`

Stop the listener right now. **Do not** fire `on completion:` or `on timeout:`.

Useful for "first to reach the goal wins":

```applescript
listen for block break where event-player is {_p}:
    countdown: 60 seconds
    on trigger:
        if event-block is diamond ore:
            give 1 diamond to {_p}
            send "you got one!" to {_p}
            cancel listener
    on timeout:
        send "time's up" to {_p}
```

### `skip trigger`

Ignore **this one** event. Don't run the rest of `on trigger:`. Don't count it against `triggers:`. Keep listening.

Useful when `where:` isn't enough and you need extra checks inside the body:

```applescript
listen for damage where victim is {_p}:
    triggers: 3
    on trigger:
        if damage cause is not fall:
            skip trigger      # only fall damage counts
        send "fall %3 - remaining triggers% / 3" to {_p}
```

### `remaining triggers` and `remaining countdown`

How many fires are left, and how much time is left.

```applescript
on trigger:
    send "left: %remaining triggers% hits, %remaining countdown%" to {_p}
```

These also work inside `on completion:` and `on timeout:`.

## Saving a listener for later

So far we've used `listen for ...`, which starts immediately. You can also save a listener in a variable and start it whenever you want.

```applescript
set {chat_log} to listener for chat:
    on trigger:
        send "[chat] %sender%: %message%" to console
        cancel event

register {chat_log}
```

- `set {var} to listener for ...:` — define it. It does **not** start yet.
- `register {var}` — start listening.
- `unregister {var}` — stop listening.

If your script uses Skript's experimental `using type hints`, the saved variable is remembered as holding a listener, so Skript can warn you when you use it the wrong way. See [Type hints](Lambdas#type-hints).

## Stopping many listeners at once

Sometimes you want to clean up without tracking each listener in its own variable.

```applescript
unregister the last created listener   # stop the most recent one
unregister all listeners               # stop EVERY active listener
```

Be careful with `unregister all listeners`: it stops every listener on the **whole server**, from every script — not just yours. Neither of these fires `on completion` or `on timeout`; they just stop.

To see what's currently running, use the [`/sklambda listeners`](Configuration#the-sklambda-command) command.

## Pausing and resuming

You can pause a listener. While paused:

- Events are ignored.
- The countdown is frozen (it does not count down).

```applescript
pause {shield}
resume {shield}
```

## Changing a listener from the outside

You can change a saved listener while it's running.

```applescript
add 1 to {shield}'s triggers          # one more hit allowed
add 10 seconds to {shield}'s countdown # 10 more seconds
set countdown of {shield} to 30 seconds
set triggers of {shield} to 5
```

## Checking a listener's state

```applescript
if {shield} is registered:
    ...

if {shield} is paused:
    resume {shield}

if {shield} is running:    # registered and not paused
    ...
```

## What goes where: quick recap

```applescript
listen for <event> [where <one condition>]:
    where:
        <more conditions>
    countdown: <time>
    triggers: <number>
    on trigger:
        ...
    on completion:
        ...
    on timeout:
        ...
```

Everything inside the listener is optional, but you usually want at least one of the three callbacks.

For full working examples, see [Examples](Examples).
