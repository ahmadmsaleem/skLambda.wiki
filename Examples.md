# Examples

Real, runnable examples that mix the features from [Lambdas](Lambdas), [Predicates](Predicates) and [Listeners](Listeners).

Each example is one command you can paste into a `.sk` file and try in-game.

## 1. Stone-mining challenge

Mine 10 stone in 30 seconds. Win a diamond, or get scolded.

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

What this shows:

- `triggers:` counts events for you.
- `countdown:` ends the listener if the player is too slow.
- `remaining triggers` tells the player how much is left.

## 2. Shield with hits and time

You get protection for 30 seconds or 5 hits, whichever happens first. Eating a golden apple gives you more hits and more time.

```applescript
command /shield:
    trigger:
        set {_p} to sender
        send "shielded for 30s or 5 hits. eat a golden apple to extend." to {_p}

        set {shield::%{_p}%} to listener for damage where victim is {_p}:
            countdown: 30 seconds
            triggers: 5
            on trigger:
                cancel event
                send "blocked! (%remaining triggers% hits, %remaining countdown% left)" to {_p}
            on completion:
                send "shield used up" to {_p}
            on timeout:
                send "shield expired" to {_p}
        register {shield::%{_p}%}

        set {shield_upgrade::%{_p}%} to listener for consume where event-player is {_p}:
            on trigger:
                if event-item is not golden apple:
                    skip trigger
                add 1 to {shield::%{_p}%}'s triggers
                add 10 seconds to {shield::%{_p}%}'s countdown
                send "shield upgraded!" to {_p}
        register {shield_upgrade::%{_p}%}
```

What this shows:

- Saving a listener in a variable and starting it with `register`.
- `skip trigger` to ignore the wrong food.
- One listener changes another listener's `triggers` and `countdown`.

## 3. First diamond wins

Break a diamond ore in 60 seconds. The first one ends the game.

```applescript
command /firstdiamond:
    trigger:
        set {_p} to sender
        send "break a diamond ore within 60s to win" to {_p}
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

What this shows:

- `cancel listener` to stop early when a goal is met.
- No `triggers:` is needed — the listener ends either by `cancel listener` or by timeout.

## 4. Guess the number

Pick a number between 1 and 20. You get 5 guesses or 45 seconds.

```applescript
command /guess:
    trigger:
        set {_p} to sender
        set {target::%{_p}%} to random integer between 1 and 20
        send "I'm thinking of a number 1-20. you have 5 guesses, 45s." to {_p}

        listen for chat where player is {_p}:
            countdown: 45 seconds
            triggers: 5
            on trigger:
                cancel event
                if message parsed as integer is not set:
                    send "not a number, try again" to {_p}
                    skip trigger
                set {_n} to message parsed as integer
                if {_n} is {target::%{_p}%}:
                    send "right! (%remaining countdown% left)" to {_p}
                    give 1 diamond to {_p}
                    cancel listener
                else if {_n} < {target::%{_p}%}:
                    send "higher — %remaining triggers% guesses left" to {_p}
                else:
                    send "lower — %remaining triggers% guesses left" to {_p}
            on completion:
                send "out of guesses (number was %{target::%{_p}%}%)" to {_p}
            on timeout:
                send "time's up (number was %{target::%{_p}%}%)" to {_p}
```

What this shows:

- `skip trigger` to ignore invalid input without using up a guess.
- `cancel listener` to end early on a win.
- `remaining triggers` and `remaining countdown` used together.

## 5. Pause and resume

Mine 10 stone. After 5, the listener pauses for a 10-second break. Then it comes back.

```applescript
command /milestone:
    trigger:
        set {_p} to sender
        send "break 10 stone. it pauses for 10s at the halfway point." to {_p}

        set {milestone::%{_p}%} to listener for block break where event-player is {_p}:
            countdown: 60 seconds
            triggers: 10
            on trigger:
                if remaining triggers is 5:
                    send "halfway! pausing 10s..." to {_p}
                    pause {milestone::%{_p}%}
                    wait 10 seconds
                    if {milestone::%{_p}%} is registered:
                        resume {milestone::%{_p}%}
                        send "go!" to {_p}
            on completion:
                send "all 10 done!" to {_p}
            on timeout:
                send "ran out of time" to {_p}
        register {milestone::%{_p}%}
```

What this shows:

- `pause` and `resume` on a saved listener.
- The countdown is **frozen** during pause, so the break doesn't eat into the time limit.
- Checking `is registered` before resuming, in case the player ended things another way.

## 6. Admin check with predicates

A player counts as admin only if they pass **every** check in the list.

```applescript
command /adminsetup:
    trigger:
        clear {is-admin::*}
        add lambda (p: player): {_p} is op to {is-admin::*}
        add lambda (p: player): name of {_p} is "eult" to {is-admin::*}
        send "admin checks ready" to sender

command /admincheck:
    trigger:
        if {is-admin::*} passes for player:        # true only if every check passes
            send "welcome, admin" to player
        if {is-admin::*} doesn't pass for player:  # true if any check fails
            send "not quite admin" to player
```

What this shows:

- Inline predicates stored in a list.
- `passes for` to test all of them at once.
- `doesn't pass` for the opposite check.

## 7. Predicate as a listener filter

Make a predicate once, then reuse it as the `where` filter.

```applescript
command /stonewatch:
    trigger:
        set {is-stone} to lambda (b: block): {_b} is stone
        send "break some stone..." to player
        listen for block break where {is-stone} passes for event-block:
            triggers: 5
            on trigger:
                send "stone! (%remaining triggers% to go)" to event-player
            on completion:
                send "nice, 5 stone broken" to event-player
```

What this shows:

- A predicate used inside `where`.
- The same idea works for any event with any value you can test.

## 8. Wrap a function in a lambda

Turn an existing function into a lambda you can store and pass around.

```applescript
function double(amount: number) :: number:
    return {_amount} * 2

command /functionlambda:
    trigger:
        set {_reward} to function lambda "double"
        set {_x} to call lambda {_reward} with 5
        send "double(5) = %{_x}%" to player
```

What this shows:

- `function lambda "name"` to reuse a function as a lambda.
- After that, it behaves like any other lambda.

## 9. Cleaning up listeners

Spawn a couple of watchers, then stop them in bulk. Use `/sklambda listeners` to see what's alive.

```applescript
command /spawnwatchers:
    trigger:
        listen for block break:
            on trigger:
                send "block broken" to player
        listen for chat:
            on trigger:
                send "chat seen" to player
        send "two watchers running — try /sklambda listeners" to player

command /undolast:
    trigger:
        unregister the last created listener
        send "stopped the last watcher" to sender

command /listenerpanic:
    trigger:
        unregister all listeners     # stops EVERY listener on the server
        send "all listeners cleared" to sender
```

What this shows:

- `unregister the last created listener` to undo just the most recent one.
- `unregister all listeners` to clear everything (server-wide — use with care).
- `/sklambda listeners` to inspect what's still running. See [Configuration](Configuration).

