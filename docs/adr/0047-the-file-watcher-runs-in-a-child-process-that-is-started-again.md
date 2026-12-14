---
status: accepted
date: 2026-12-14
decision-makers: maintainer
---

# The file watcher runs in a child process that is started again

## Context and Problem Statement

Quarantine on write ([ADR-0001](0001-quarantine-on-write-and-a-repository-pre-check-instead-of-patching-hacs.md))
depends on the file watcher: watchdog's observer marks changed components, and the worker scans them
([ADR-0023](0023-one-worker-makes-every-scan-and-quarantine-decision.md)). watchdog's inotify backend reads all events in one
thread per process (`InotifyFD`, a singleton). While a component with many folders was written, that thread died of
an exception (`KeyError` in `_recursive_simulate`, watchdog 7.0.0: a folder appeared that its recursive walk had not
registered yet). From then on nothing was watched, and the daemon did not notice: changed components were not
quarantined on write until the app was restarted. The gate and the periodic rescan went on.

In a test with the published release of a large integration, unpacking it into a watched folder killed the thread
each time it watched; with watchdog 7.1.1 it did not happen in 30 runs. Whether that is a fix or a narrower race is not
known, and other faults can end the thread the same way.

The same process cannot get a working watcher again: `InotifyFD.get_instance()` returns the dead thread to every new
observer.

## Decision Drivers

* A stopped watcher must be noticed, reported as a fact, and replaced without the operator.
* Changes made while no watcher ran must still be scanned.
* Only watchdog's public interface; no reliance on its private state, which changes between versions.
* A watcher that keeps failing must not turn into a loop of starts and rescans.
* Tests with the standard library only.

## Considered Options

* Raise watchdog to 7.1.1 and nothing else.
* Notice the dead thread (`threading.excepthook`) and build a new observer in the same process, after resetting
  watchdog's private singleton `InotifyFD._instance`.
* Notice it and end the daemon, so that the app is restarted.
* Run the watcher in a child process that ends when one of its threads dies; the daemon starts a new one.

## Decision Outcome

Chosen option: the child process, together with watchdog 7.1.1.

* `guard.py watch <spec>` (`run_watcher()`) runs watchdog's observer on the watched folders and the request file's
  folder. It writes one JSON object per line to standard output: `{"watching": root}`, `{"comp": folder}`,
  `{"request": true}`, and `{"fault": text}` when a thread died, noticed through `threading.excepthook`; then it exits
  with code 3. JSON keeps a folder name with a line break on its line. Tracebacks go to standard error, the app's log.
  It ends by itself when the daemon is gone.
* `WatcherProcess` in the daemon starts it, passes a reported folder to the worker only if it lies directly in a
  watched folder, and notices in the main loop when the child ended. A new child starts at once; after failures in a
  row it waits 30 s, 2 minutes, then 10 minutes. A child that ran for 5 minutes resets the count.
* The worker logs each end with the exit code and the reported fault. It keeps `watcher`, `watcher_starts`,
  `watcher_failures` and `watcher_last_fault` for the status sensor, notifies the first and the fifth failure in a row,
  and rescans all components once a new child runs. The rescan only scans what changed.
* `requirements.in` raises watchdog from 7.0.0 to 7.1.1 (hash-locked as in
  [ADR-0034](0034-hash-locked-scanners-and-no-execution-from-scanned-folders.md)).

watchdog 7.1.1 alone would leave the next fault of the same kind as silent as this one. The private singleton reset
works only as long as watchdog keeps that name and that design. Ending the daemon would need the Supervisor to restart
the app, which it does only with its watchdog configured and turned on, and it would drop the web page and the
pre-check queue on each fault.

### Consequences

* Good, because a stopped watcher is replaced within seconds, the missed changes are scanned, and the operator learns
  it from the log, the sensor and, the first time, a notification.
* Good, because a fault in watchdog cannot reach the daemon's state: the child only reports, the worker decides.
* Bad, because one more process runs, with its own Python and watchdog in memory.
* Bad, because between the fault and the new child's first events, a change is caught by the rescan, not on write;
  after repeated failures that can take up to 10 minutes. The gate is not affected.
* Bad, because a change between the child's start and its first watch is only seen by the next scan.

### Confirmation

`TestWatcherChild`, `TestWatcherProcess` and `TestWatcherEvents` in `marketplace_guard/tests/test_marketplace_guard.py`:
with a stand-in observer whose thread dies, the child reports components, the request file and the fault, keeps a
folder name with a line break on one line, and exits with code 3; it ends when the daemon is gone. A stand-in child
shows that reported folders reach the worker only from a watched folder, that the fault and exit code are reported,
that the delays grow with failures in a row and reset after a stable run, and that a child that cannot start is
reported. The worker keeps the facts, notifies the first and fifth failure and rescans once after a new start.

In the built image, the real child under `WatcherProcess`: with watchdog 7.0.0 the thread died while the release was
unpacked, the fault reached the daemon and a new child watched again; with 7.1.1 all 30 unpacked copies were reported,
and after the child was killed a new one started and reported the next folder.

Accepted by the maintainer on 2026-12-14; implemented in pull request #57.
