# catalog

what the sweep looks for. each section applies to every file in scope.

## implicit state machines

state the code tracks without naming it. fold each into one explicit value, set in one place, read everywhere else.

- a counter bumped after writes to force a redraw or refetch. every new write site has to remember it, and everything that reads it reruns on any change. let consumers depend on the values they read.
- a value that is null until init, with init re-run or re-checked at many call sites. set it once at load and make it non-null after.
- an enum stored as an array, a string list or several booleans, checked by length, join or includes. make it a union of named values.
- a status field with only one reachable value once the code runs. delete the field and its checks.
- lifecycle probed through private fields, try/catch around a getter, or "is it ready" guesses. keep a flag of your own, set by the library's own ready event.
- module globals changed from inside render or draw code. move them next to the state they belong to, or make them local.
- the same value computed in several places (min and max of a dataset, the latest date). compute it once where the data arrives.

## owners

every resource the code creates has an owner and an end: maps, canvases and GPU contexts, observers, listeners, timers, intervals, sockets, workers, subscriptions. for each creation site, find where it ends. a component that mounts again creates it again, so count creations across repeated mounts. when ending it is expensive, keep one per owner and reuse it.

## fallbacks

a default, a catch, an `|| 0`, an optional file, a second code path for an old format. for each, find its **producer**: what hands it that case today. check it (send the request, read the writer, look at real data) instead of guessing.

- producer found: keep it and note the producer beside it in the ledger.
- no producer (the writer always sends a number, the old format is gone, the file always exists): remove it, so the case fails loudly.
- coercions on data your own scripts write are fallbacks too. data from outside the project (exports, user input, third-party APIs) is an edge: validate it there.

## dead code and duplicates

- branches that can't run, parameters always passed the same value, exports with no import, styles with no element.
- the same rule written twice (a list of fields, a lookup, a parser). keep one source and import it.
- a guard that re-checks what its only caller already guarantees.

## comments

- stale: it describes code that has changed (counts, names, features that no longer exist). fix it or delete it.
- tautology: it says what the next line does. delete it.
- a comment stays when it holds a why the code can't show (an external quirk, a measured limit), stated as fact.

## perf

- measure total main-thread work in a window after the action (long tasks, profiler totals), not time to the next frame. deferred work (a style load, a fetch, a rebuild on the next tick) hides from frame timing and makes the slower version look faster.
- take the median of several runs, old and new on the same machine in the same mode.
- headless and software rendering distort absolute numbers. report ratios, and name the mode.
