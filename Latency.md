# Latency

A very difficult topic to describe well...
Latency obviously depends on what you observe.
Variations in latency can arise from a great deal of sources.

## Logging

Formatting log messages is very expensive!
You can easily loose several microseconds!

Some rules

* Direct dependency on file system or terminal must be avoided.
** Roq solutions will create an async logger when output is redirected to file (`ROQ_log_dir`).
* Don't worry too much about logging if the thread isn't executing anything latency critical.
** The thread doesn't do anything latency critical if it's initializing or downloading.
* Reduce logging to absolute minimum (e.g. warnings or state changes) when the thread executes latency critical code.
** Do, however, allow the user to debug this execution path by choosing a non-zero log-level (`ROQ_v`).

## IPC

* Networking is expensive.
** It is relatively costly to access the network stack through kernel calls (increased latency, but also jitter).
* For IPC, use either shared memory (by-passing kernel) or Unix domain sockets.
** This will avoid the network stack.

## Memory Caches

* Disable hyper-threading
** Reduces the chance of different threads invalidating the L1 cache.

## CPU scaling

* Select the performance BIOS setting.
* If the CPU frequency governor is running, make sure it doesn't try to drop CPU frequency.

