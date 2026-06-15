# Configuration

skLambda makes a `config.yml` file in its plugin folder the first time it runs. Changes take effect when the server starts or reloads.

## Turning features on and off

You can switch off a whole feature. A switched-off feature adds no syntax at all. Both default to `true`.

```yaml
# Lambdas: the `lambda` type, inline lambdas, default parameters, call/run, `passes`
# (incl. at-least/at-most/exactly), `negated`, `bound`, `pipe`, the lambda list
# operations (map/reduce/scan/zip/sort/min/max and page/window), always()/never(),
# and the futures (future of calling, a new future, result of, complete, the future
# conditions) and `wait for` blocks.
lambda: true

# Listeners: the `listen` section, register/unregister/pause/resume (incl. by owner),
# on register / on end, remaining triggers / remaining countdown, cooldown/owner access,
# active-listener queries, state checks, and the `watch` / `watch when` watchers.
listener: true
```

(Filtering, counting, and finding a list use Skript core's own `where` / `number of` / `first element of` with a [predicate](Predicates), so they're not part of this toggle. See [List operations](List-operations#filter-count-and-find-with-a-predicate).)

If you turn both off, skLambda warns you in the console and does nothing.

## Update notifications

```yaml
update-notifications: true
```

When on, skLambda checks Modrinth on startup for a newer release. If one exists, it logs a note to the console and tells op players on join (with a clickable download link). Set it to `false` to switch the check off.

With the project maintained again, it's worth leaving on so you hear about new releases as they land.

## The listener leak detector

A listener that you never stop keeps running forever. The **notifier** helps you find these. When it's on, skLambda warns in the console about any listener that has stayed alive longer than you allow.

It's **off** by default to keep the console quiet.

```yaml
notifier:
  enabled: false
  # How long a listener may live before it gets reported.
  warn-after: 5 minutes
  # How often to repeat the warning while it is still alive.
  warn-every: 1 minute
  # The console message. You can use these placeholders:
  #   {location} = the script and line where it was made
  #   {event}    = the event it listens for
  #   {duration} = how long it has been alive
  message: "[skLambda] Listener created in {location} ({event}) has been alive for {duration}."
```

Set `enabled: true` to switch it on. `warn-after` and `warn-every` are timespans, so you can write things like `30 seconds`, `5 minutes`, or `2 hours`.

## The `/sklambda` command

skLambda adds one command for admins.

```
/sklambda              # show the version and a link
/sklambda listeners    # list every listener that is running right now
```

`/sklambda listeners` shows, for each active listener, where it was made (script and line), the event it listens for, and how long it has been alive. That makes it easy to spot one that should have stopped.

There's also a short alias: `/skl`.

By default only operators can use it. It is guarded by the `sklambda.admin` permission, so you can hand it to your staff with a permissions plugin.

See [Listeners](Listeners#stopping-many-listeners-at-once) for how to stop listeners you find this way.
