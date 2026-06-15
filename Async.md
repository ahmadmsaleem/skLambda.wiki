# Async: futures, waiting, and watchers

skLambda 1.3.0 is about doing things **without freezing the server**. A lambda can run off the main thread, a trigger can pause and wait for something to happen, and a watcher can poll a value or a condition for you so you never write the loop yourself.

The golden rule, up front: a lambda you run in the background must be **pure**. No Bukkit API. No blocks, entities, inventories, or players. Touching the server off the main thread will throw. Stick to plain computation (and I/O that has no Bukkit API), and read any values you need on the main thread before the work starts.

When a background lambda breaks this rule, the future it belongs to **fails**: `%future% has failed` becomes true and `result of` stays `nothing`. So if a background job mysteriously "returns nothing", suspect a stray Bukkit call first and check `has failed` to confirm.

## Futures

A **future** is a promise of a value that isn't ready yet. You start some work now, get a future back right away, and read the answer out of it later.

### Starting work in the background: `future of calling lambda`

`future of calling lambda %lambda% [with %objects%]` runs the lambda on a background thread **immediately** and hands you a future for its result. Your trigger keeps going; the work happens off to the side.

```applescript
set {_hash} to lambda (payload: string) -> string:
    return {_payload} hashed with SHA-256       # pure compute, safe off-thread

set {_f} to future of calling lambda {_hash} with "hello"
```

The arguments are read **on the main thread** before the work starts, so it's safe to pass things like `{_p}`'s name. What the lambda *does* with them must still be Bukkit-free.

### Reading the answer: `result of`

`result of %future%` is the resolved value. It's `nothing` for a future that isn't done yet, or one that failed. Read it once the future is guaranteed resolved, normally right after a [`wait for`](#wait-for-a-future).

```applescript
wait for {_f}:
    send "sha256 = %result of {_f}%" to player
```

### A promise you resolve yourself: `a new future`

`a new future` is an empty, unresolved future. Nothing is computing in the background; **you** decide when it's done. This is the bridge for pulling a callback, or another thread, back into a waiting trigger.

```applescript
set {_token} to a new future
# ... hand {_token} to something that will finish later ...
```

### Finishing a promise: `complete`

`complete %future% with %object%` resolves one or more futures with a value, and wakes any trigger that's waiting on them.

```applescript
complete {_token} with "abc-123"
```

`complete %future%` with no value resolves it with nothing. A future that is **already** resolved is left untouched, so a late second `complete` is harmless.

### Checking a future's state

`result of` alone can't tell "not done yet" apart from "done, but the value is nothing". These conditions can, and each has a negated form:

| Condition | True when… |
|---|---|
| `%future% is done` (also `resolved` / `completed`) | the future has finished |
| `%future% is pending` | it hasn't finished yet |
| `%future% has failed` | the background job threw |

```applescript
if {_token} is pending:
    send "not ready yet" to player

if {_f} has failed:
    send "background job blew up" to player
```

## Waiting

A `wait for` block **suspends the trigger**, not the server. The server keeps ticking while the trigger sleeps; when the thing you waited for happens, the body runs. Locals you set inside the block (in either branch) carry on to the code after it.

Wherever a `wait for` takes a time cap below, `within %timespan%`, `for at most %timespan%`, and `for up to %timespan%` all mean the same thing. This page uses `within`; the [Examples](Examples) often use `for at most`.

### Wait for a future

`wait for %future% [within %timespan%]:` pauses until the future resolves, then runs the body, where `result of %future%` is ready to read.

```applescript
wait for {_f} within 5 seconds:
    send "sha256 = %result of {_f}%" to player
    on timeout:
        send "hash took too long" to player
```

- `within %timespan%` caps the wait. If the time runs out first, the optional `on timeout:` block runs instead of the main body.
- Without `within`, it waits as long as it takes.

#### Joining several: `all of` / `any of`

```applescript
wait for all of {_a} and {_b} within 10 seconds:    # when-all: every future resolved
    send "both done: %result of {_a}% and %result of {_b}%" to player

wait for any of {_jobs::*}:                          # the first one to finish
    send "first result in" to player
```

`wait for all of` continues once **every** future has resolved; `wait for any of` continues as soon as the **first** one does.

### Wait for the next event

`wait for next <event> [where <condition>] [within %timespan%]:` pauses the trigger until that event fires, then runs the body with the event's values in scope, so `message` works for `chat`, `event-block` for `block break`, and so on.

```applescript
send "type 'yes' in chat within 15 seconds." to player
wait for next chat where player is sender within 15 seconds:
    if message is "yes":
        set {_ok} to true
    on timeout:
        set {_ok} to false
```

- A trailing `where <condition>` filters which event you're waiting for; non-matching events are ignored and the wait continues.
- `within %timespan%` caps it, with `on timeout:` for the no-show.
- The event has **already dispatched** by the time the body runs, so you can't `cancel` it or change it there.

## Watchers

A **watcher** re-reads something on a timer and runs your code only when it matters. A watcher *is* a [listener](Listeners): `pause`, `resume`, `unregister`, an `owner:`, and `/sklambda listeners` all work on it the same way.

### Watch a value: `watch … every`

`watch %value% every %timespan%:` re-reads the expression on a timer and runs `on change:` **only when it differs** from the last reading. Inside `on change:`, `old value` and `new value` hold the previous and current readings.

```applescript
watch (food level of player) every 1 second within 2 minutes:
    on change:
        send action bar "food: %old value% -> %new value%" to player
    on timeout:
        send "stopped watching food" to player
    on end:
        send action bar "" to player
```

- `within %timespan%` gives the watcher a lifetime and unlocks `on timeout:`.
- `on end:` runs whenever the watcher stops, for teardown, just like on any listener.
- Add `owner: %owner%` so it stops itself when the owner goes away (see [Scoping to an owner](Listeners#scoping-to-an-owner-owner)).

You can also watch a **lambda** instead of a bare expression: `watch %lambda% for %args% every %timespan%:` calls the lambda with those arguments on each poll and compares the result. It's the same change detection, handy when the value needs a computation you've already wrapped in a lambda.

### Watch a condition: `watch when … every`

`watch when <condition> every %timespan%:` is **edge-triggered**. It polls the condition and fires only on the transitions:

| Block | Fires when the condition goes… |
|---|---|
| `on rising:` | false → true |
| `on falling:` | true → false |

```applescript
watch when (health of player < 6) every 1 second within 10 minutes:
    on rising:
        send "low health!" to player
    on falling:
        send "back to safe health" to player
```

The state at the **first poll** is the baseline. A condition that is already true when the watcher starts won't fire `on rising:` until it goes false and then true again. This is the clean way to say "do X the first time Y becomes true" with no poll loop of your own.

## Quick reference

| Want | Syntax |
|---|---|
| start a lambda in the background | `future of calling lambda %lambda% [with %objects%]` |
| an empty promise to resolve yourself | `a new future` |
| read a resolved value | `result of %future%` |
| resolve a promise | `complete %future% [with %object%]` |
| is it finished / pending / broken | `%future% is done` / `is pending` / `has failed` |
| wait for one future | `wait for %future% [within %timespan%]:` |
| wait for several | `wait for all of %futures%:` / `wait for any of %futures%:` |
| wait for an event | `wait for next <event> [where <cond>] [within %timespan%]:` |
| poll a value for changes | `watch %value% every %timespan% [within %timespan%]:` + `on change:` |
| poll a condition for edges | `watch when <cond> every %timespan% [within %timespan%]:` + `on rising:` / `on falling:` |

For full working scripts, see [Examples](Examples). For the listener machinery a watcher inherits (owners, pause/resume, `/sklambda listeners`), see [Listeners](Listeners).
