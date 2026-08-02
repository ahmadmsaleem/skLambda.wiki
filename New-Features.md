# New features

Everything added in the latest release, with a link to the page that explains it properly.

For older releases, see the [changelog](https://github.com/ahmadmsaleem/skLambda/releases).

## 1.4.0

1.3.0 gave futures a way to succeed. This one gives them a way to fail, and a way to say why.

### Futures can fail now

| Feature | Syntax | Read more |
|---|---|---|
| Break a promise | `fail %futures% [with %text%]` (also `reject`) | [Async](Async#breaking-a-promise-fail) |
| Why it broke | `failure reason of %future%` (also `error` / `failure` / `exception` of) | [Async](Async#why-it-failed-failure-reason-of) |
| Handle a failed wait | `on failure:` nested inside a `wait for` block | [Async](Async#wait-for-a-future) |
| Already-finished futures | `a completed future [with %object%]`, `a failed future [with %text%]` | [Async](Async#futures-that-are-already-finished) |
| Chain more work on | `%future% then %lambda%` (also `chained with`) | [Async](Async#chaining-futures-then) |

A background lambda that errors now **fails** its future instead of quietly resolving to nothing. This is the one intentional behaviour change in 1.4.0; see the note at the top of [Async](Async).

### Lists

| Feature | Syntax | Read more |
|---|---|---|
| Keep the leading run that passes | `%list% taken while %predicate% passes` | [List operations](List-operations#take-and-drop-while-split-at-the-first-failure) |
| Everything from the first failure on | `%list% dropped while %predicate% passes` | [List operations](List-operations#take-and-drop-while-split-at-the-first-failure) |

### Listeners and watchers

| Feature | Syntax | Read more |
|---|---|---|
| Where a listener came from | `script of %listener%`, `creation date of %listener%`, `age of %listener%` | [Listeners](Listeners#where-a-listener-came-from) |
| Fire a watcher on the first poll | `initial: %boolean%` entry on `watch when` | [Async](Async#firing-straight-away-initial) |

### Commands and config

| Feature | What it does | Read more |
|---|---|---|
| `/sklambda futures` | lists futures that never resolved, with how many `wait for` blocks are stuck on each | [Configuration](Configuration#the-sklambda-command) |
| `/sklambda reload` | re-reads `config.yml` | [Configuration](Configuration#the-sklambda-command) |
| Future leak detection | the notifier's new `futures` section | [Configuration](Configuration#the-leak-detector) |
| `[RELOAD]` / `[RESTART]` tags | every config option now says whether it needs a restart | [Configuration](Configuration) |

### Fixes worth knowing

- `wait for any of` now waits for a **success**. It used to settle on the first future to finish either way, so one early failure could end the wait while another future was still about to succeed.
- A misindented `on timeout:` or `on failure:` now tells you what's wrong and shows the correct nesting, instead of Skript's generic "can't understand this section".
- Several shipped examples didn't parse and have been corrected. References to `filtered where` and `count of ... where`, removed back in 1.1.1, are gone from the docs, replaced with Skript's own [`where [%predicate% passes for input]`](List-operations#filter-count-and-find-with-a-predicate).

### Examples

Runnable versions of all of the above are in [Examples](Examples): [38](Examples#38-failing-a-future-when-the-answer-cant-come) (fail a future), [39](Examples#39-chaining-futures-with-then) (`then`), [40](Examples#40-already-finished-futures-for-a-cache) (cached futures), [41](Examples#41-take-and-drop-while) (take/drop while), [42](Examples#42-firing-a-watcher-on-the-first-poll) (`initial:`), and [43](Examples#43-finding-leaks-with-sklambda-futures) (leak hunting).
