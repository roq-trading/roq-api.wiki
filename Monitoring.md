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

All gateways have built-in support for the Prometheus using the [exposition format](https://prometheus.io/docs/instrumenting/exposition_formats/).
In particular, metrics are being exposed to allow monitoring of
* Internal latency
* Correct operation

Internal latency can arise from different sources, e.g. queuing, logging, locking, I/O, kernel, etc.
Each gateway is different, but they will often expose information relevant to monitor the distribution of processing and queuing times.

You can always query the gateway directly since metrics are exposed using standard HTTP.
For example, try `curl http://localhost:12345/metrics`.
But do yourself a favor, install Prometheus, configure it to scrape the gateway and use third-party solutions to created dashboards.
One good example of a dashboard technology is Grafana.