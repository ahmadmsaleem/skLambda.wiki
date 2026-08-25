# New features

Everything added in the latest release, with a link to the page that explains it properly.

For older releases, see the [changelog](https://github.com/ahmadmsaleem/skLambda/releases).

## 1.5.0

1.4.0 was about futures. This one is about getting along with everything else on your server. Most of it came out of running skLambda next to Skript core, SkBee, skript-reflect and skript-gui, and finding the places where they quietly fought over the same wording.

### Menus

Two effects that only exist when skript-gui is installed. A menu slot used to need its own inline section, so a shared "close" or "back" button had to be written out again in every menu. Now you write the handler once and reuse it.

| Feature | Syntax | Read more |
|---|---|---|
| One slot, handled by a lambda | `format gui slot[s] %objects% of %gui% with %itemtype% [handled by %lambda%]` | [Menus](Menus) |
| Clear slots again | `unformat gui slot[s] %objects% of %gui%` | [Menus](Menus) |
| A whole data-driven menu | `fill gui %gui% from %objects% rendered with %lambda% [handled by %lambda%] [starting at slot %number%]` | [Menus](Menus) |
| A menu that cleans up after itself | `owner: %inventory%` on a listener or watcher | [Listeners](Listeners#scoping-to-an-owner-owner) |

The click handler is called with the player who clicked, the slot index, and the item that was clicked. A shorter lambda simply ignores the ones it does not declare. For `fill`, the renderer gets each element and returns the item to show, and the handler gets the element, the player and the slot, so one shared handler covers the whole menu. Pair it with `page %number% of %objects% by %number%` and a long list pages itself across menus.

An inventory owner is the cleanup story for a live menu. A watcher that keeps a slot up to date used to poll forever after the player closed the window; owned by the inventory, it stops itself when the last viewer leaves.

### Working with other addons

| Feature | Syntax | Read more |
|---|---|---|
| A skript-reflect section used as a lambda | `{_list::*} mapped with {_section}`, `sorted by {_section}`, and so on | [Lambdas](Lambdas#working-with-skript-reflect) |
| A skript-reflect function reference used as a lambda | `call lambda (the function "name") with 5` | [Lambdas](Lambdas#working-with-skript-reflect) |
| A lambda handed straight to Java | `{_stack}.editMeta({_lambda})`, `{_list}.sort({_lambda})` | [Lambdas](Lambdas#using-lambdas-from-java) |

Anywhere skLambda takes a lambda it now also takes a section you stored with `create new section stored in {_s}`, or a function reference from `the function "name"`. Nothing to convert: a section's arguments go through its own `with arguments variables` list, and its `return` is what comes back. A reference written with arguments, such as `the function "add" called with 100`, keeps them bound as the leading ones, exactly like [`with ... bound`](Lambdas#pre-filling-arguments-bound).

A lambda is now genuinely a Java `Consumer`, `BiConsumer`, `Function`, `Predicate`, `Supplier`, `Runnable` and `Comparator`, so any Java method that wants one will take it. Which shape applies is decided by whatever is calling it, so the same lambda can be a consumer in one place and a predicate in the next.

### Futures

| Feature | Syntax | Read more |
|---|---|---|
| Ask a future's state unambiguously | `future [of] %future% is (done\|completed\|resolved)`, `is pending`, `has failed` | [Async](Async#checking-a-futures-state) |

SkBee also defines `%advancementprogress% is done` and claims that wording first, so a plain `if {_f} is done:` was silently becoming an advancement check and answering nonsense. Write `if future {_f} is done:` and it always reaches skLambda. `{_f} is resolved` and `{_f} is completed` were never in conflict and stay the shortest safe way to ask.

### Lambdas

| Feature | Syntax | Read more |
|---|---|---|
| Every value a lambda returned | `results of calling lambda %object% [with %objects%]` | [Lambdas](Lambdas#calling-a-lambda) |
| `call` and `invoke` on their own line | `call lambda {_x}`, `invoke lambda {_x}` | [Lambdas](Lambdas#calling-a-lambda) |

A lambda can return a list now. `return {_list::*}` used to fail with a confusing error and then hand back nothing; the plural `results of calling lambda` reads the whole thing, while the singular form still gives you the first value, so nothing you already wrote changes. `function lambda "name"` keeps a function's whole result too, rather than dropping everything after the first value.

### Fixes worth knowing

- **`mapped with [...]` no longer crashes.** `set {_widths::*} to ({_headers::*} mapped with [length of "%input%"])` threw `UnparsedLiterals must be converted before use` at runtime, because skLambda claimed the line ahead of Skript's own bracket-body version and then choked on the bracket. Skript core's `mapped with`, `transformed using`, `reduced with` and `where` bracket forms all reach Skript again.
- **`result of calling lambda` gave nothing.** skLambda's own `result[s] of %futures%` outranked it, and a future slot accepts any object through a converter, so it swallowed the whole line.
- **Parameter defaults broke on brackets, commas and quotes.** `lambda (a: number = (1 + 2))`, `= max(1, 9)`, `= "x, y"` and `= "a)b"` all failed, and the error claimed the body was missing when it was right there.
- **`sorted by` left lists untouched.** One element whose key lambda returned nothing was enough to leave the whole list unsorted, and sorting by a text key never ordered anything at all. Nothing-keys now sink to the end in their original order, keys of different kinds group by kind, and equal keys keep their original order.
- **A skipped argument leaked the surrounding variable.** Omitting an argument for a parameter that shared a name with a captured local showed the capture instead of nothing, the opposite of the documented rule. A call missing a required argument is now refused, so an arity mismatch gives you nothing instead of a plausible-looking wrong number.
- **A fold step returning nothing corrupted the rest.** In `reduced with` and `scanned with` it handed the next step an empty accumulator, silently resetting the running total partway through. Such a step is skipped now.
- **`contains` never found a listener.** `if all active listeners contains {_l}:` was always false, because Skript had no comparator for the type. Listeners, futures and lambdas compare by identity now.
- **`script of %listener%`** returned a bare file name while Skript's own `script` includes the folder, so comparing the two never matched.
- Skript's own warnings said "a types.lambda cannot be saved". They read properly now.

### One change that can break a script

`new value` and `old value`, along with `current value`, `previous value`, `former value` and `changed value`, were claimed by skLambda in every script on the server and quietly read as nothing outside a watcher. `end reason` had guarded itself properly all along; these now do too, and say where they belong.

If you used any of those exact words for something else, that line will now be **rejected at parse time** instead of silently giving you nothing. Rename it, or read the value you actually meant.
