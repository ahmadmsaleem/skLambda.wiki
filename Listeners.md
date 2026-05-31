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

## Scoping to an owner: `owner`

`owner:` ties the listener to something — usually a player. When that owner leaves the server, the listener stops itself. No cleanup code needed.

```applescript
listen for block break:
    owner: {_p}            # stops on its own when {_p} disconnects
    where:
        event-player is {_p}
    on trigger:
        send "you broke %event-block%" to {_p}
```

An owner also lets you clean up one owner's listeners by hand with `unregister all listeners owned by {_p}` — see [Stopping many listeners at once](#stopping-many-listeners-at-once).

## Ignoring rapid repeats: `cooldown`

`cooldown:` sets the smallest gap allowed between fires. Events that arrive during the cooldown are ignored: they don't run `on trigger:` and don't count toward `triggers:`.

```applescript
listen for damage where victim is {_p}:
    cooldown: 1 second     # at most one counted hit per second
    on trigger:
        send "hit!" to {_p}
```

Handy for events that can fire many times in a quick burst.

## A repeating timer: `every`

`every <time>:` runs a block on a repeating timer for as long as the listener is alive. Good for a live display that refreshes while the listener runs.

```applescript
listen for damage where victim is {_p}:
    countdown: 30 seconds
    every 1 second:
        send action bar "shield: %remaining countdown% left" to {_p}
    on trigger:
        cancel event
```

The timer pauses when the listener is paused, and stops when the listener ends.

## The callbacks

Inside a listener you can write these sub-sections.

| Block | When it runs |
|---|---|
| `on trigger:` | Every time the event happens and passes `where`. |
| `on completion:` | When `triggers:` is reached. |
| `on timeout:` | When `countdown:` runs out. Needs `countdown:`. |
| `on pause:` | When the listener is paused. See [Pausing and resuming](#pausing-and-resuming). |
| `on resume:` | When the listener is resumed. |
| `on end:` | **Always**, however the listener stops. Runs after the others. |

`on end:` is the one callback that runs no matter what — completion, timeout, cancel, unregister, or an owner leaving. It's the place for cleanup you want to happen exactly once, however things turn out.

All of them are optional, but a listener with no callbacks does nothing.

## Why a listener ended: `end reason`

Inside `on end:`, `end reason` tells you how the listener stopped. It is one of:

| Reason | Means |
|---|---|
| `completion` | `triggers:` was reached. |
| `timeout` | `countdown:` ran out. |
| `cancelled` | `cancel listener` / `unregister listener` ran inside `on trigger:`. |
| `unregistered` | stopped from outside (`unregister`, owner left, or a bulk cleanup). |

```applescript
listen for block break where event-player is {_p}:
    countdown: 20 seconds
    triggers: 5
    on end:
        if end reason is completion:
            send "you broke all 5!" to {_p}
        else if end reason is timeout:
            send "out of time" to {_p}
        else:
            send "stopped early (%end reason%)" to {_p}
```

You can also read it from a saved listener anywhere with `end reason of {listener}` or `{listener}'s end reason`. It is not set until the listener has ended.

## Inside `on trigger:`

You have a few extra tools that only work inside `on trigger:`.

### `cancel listener`

Stop the listener right now. This does **not** fire `on completion:` or `on timeout:`, but `on end:` still runs (with `end reason` = `cancelled`). You can also write `unregister listener` — it means the same thing.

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
unregister the last created listener        # stop the most recent one
unregister all listeners owned by {_p}      # stop only the listeners owned by {_p}
unregister all listeners                    # stop EVERY active listener
```

`unregister all listeners owned by ...` only touches listeners with a matching `owner:` (see [Scoping to an owner](#scoping-to-an-owner-owner)), so it's a safe way to clean up just one player's listeners.

Be careful with `unregister all listeners`: it stops every listener on the **whole server**, from every script — not just yours. None of these fire `on completion` or `on timeout` — but each stopped listener's `on end:` still runs (with `end reason` = `unregistered`).

To see what's currently running, use the [`/sklambda listeners`](Configuration#the-sklambda-command) command.

## Pausing and resuming

You can pause a listener. While paused:

- Events are ignored.
- The countdown is frozen (it does not count down).
- Any `every` timer stops ticking.

```applescript
pause {shield}
resume {shield}
```

### `on pause:` and `on resume:`

A listener can react to being paused or resumed with two callbacks. `on pause:` runs the moment it pauses; `on resume:` runs when it picks back up. Both are optional.

```applescript
set {sprint::%{_p}%} to listener for block break where player is {_p}:
    countdown: 60 seconds
    triggers: 15
    every 1 second:                       # live readout while running
        send action bar "%remaining triggers% blocks | %remaining countdown% left" to {_p}
    on trigger:
        send "nice (%remaining triggers% to go)" to {_p}
    on pause:                             # countdown freezes here
        send action bar "PAUSED — %remaining countdown% on the clock" to {_p}
        send "sprint frozen for a break" to {_p}
    on resume:
        send "back on — go!" to {_p}
    on completion:
        send "all 15 done!" to {_p}
    on timeout:
        send "ran out of time" to {_p}
    on end:                               # runs no matter how it stopped
        send action bar "" to {_p}        # clear the live bar
register {sprint::%{_p}%}
```

Because the countdown and any `every` timer are held while paused, a pause for a break doesn't burn into the time limit — and the live readout naturally stops updating until you resume.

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
    owner: <thing>
    cooldown: <time>
    every <time>:
        ...
    on trigger:
        ...
    on completion:
        ...
    on timeout:
        ...
    on pause:
        ...
    on resume:
        ...
    on end:
        ...
```

Everything inside the listener is optional, but you usually want at least one callback.

For full working examples, see [Examples](Examples).
