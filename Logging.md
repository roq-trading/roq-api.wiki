# Logging

This document outlines logging conventions.

## Environment Variables

Defining `ROQ_log_dir=<path>` instructs the logger to redirect to a file located in the `<path>` directory.
If nothing is specified, the default is to send logs to the terminal (`stdout`/`stderr`).

Defining `ROQ_v=<n>` instructs the logger to set the verbosity level.
If nothing is specified, the default is to report level 0 (only).
Setting `ROQ_v=1` will report level 0 and 1, etc.

## Performance and Latency

When the log target is a file, a distinct thread is created to manage all interactions with the file system.
All other threads will only incur a fixed cost to format the log message as well as the cost to acquire a lock on the logger thread to enqueue the log message.

All logging is synchronous when the log target is the terminal.
This is particularly bad (from a performance and latency point of view) because you expose critical paths of the executing code directly to external factors.
Synchronous logging is only useful for debugging.

**Important!** _Do not simply redirect `stdout`/`stderr` since your latency profile will be (significantly) impacted. Do use the `ROQ_log_dir` environment to enable asynchronous logging for production deployments_.

## Conventions

### Critical [v>=0]

These log messages are indicative of violated assumptions.
The default action is abort the running program (thereby creating a core dump).

### Warning [v>=0]

These log messages are useful for debugging e.g. performance issues (could be latency).
The convention is to log warnings when something unusual happens, e.g. bad data, disconnects, etc.

### Info [v>=0]
These log messages are used to indicate normal progress.
The convention is to log relevant information _**until**_ a latency sensitive program path is running.
These log messages are kept to a minimum for any latency sensitive code.

### LOG(1) [v>=1]
This log level is used for important messages, e.g. CreateOrder and OrderUpdate.

### LOG(2) [v>=2]
This log level is used for non-important messages.

### LOG(3) [v>=3]
This log level is used to log frequent and non-important messages, e.g. market data.

### LOG(4) [v>=4]
This log level is used for low level debugging, e.g. heartbeat.