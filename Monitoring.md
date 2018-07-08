# Monitoring

The operation of gateways can be monitored in different ways.

## Log files

Gateways are focused on low latency operation.
This means that with the default log level (`ROQ_v=0`) gateways will log normally only until a latency sensitive execution path is taken.
Once the critical path is executing, you shouldn't expect to see any log messages at all.
(Only state changes and exceptional events will be logged).

More verbose log levels (e.g. `ROQ_v=1`) will allow you to monitor the internals operation of the gateways.
But it comes at the cost of latency.


## Prometheus

Prometheus is a solution for capturing application metrics as time series.
Expressions can then be built to derive information from metrics.
In particular, dashboards can be built and alerts can be generated.

All Roq gateways have built-in support for the Prometheus using the [exposition format](https://prometheus.io/docs/instrumenting/exposition_formats/).

The exposed metrics are primarily focused on
* Latency
* Correct operation

Note! Prometheus must be configured to poll for gateway metrics.

You can always query the gateway directly since metrics are exposed using standard HTTP.
For example, try `curl http://localhost:12345/metrics`.