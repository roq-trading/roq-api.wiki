# Monitoring

## Log files

Log file monitoring is possible since state changes, warnings and critical errors always will be reported.

However, correct operation can not be guaranteed by simply monitoring log file updates.
Particularly if using log level 0 (the default).

_The recommendation is to use Prometheus for monitoring_.

## Prometheus

Gateways have built-in support for the Prometheus [exposition format](https://prometheus.io/docs/instrumenting/exposition_formats/).

Prometheus must be configured to poll for gateway metrics.

## Alternative monitoring solutions?

Since the gateways don't attempt to connect directly to Prometheus, it's possible to bridge the format into that of any other vendor solution.

One can always query the gateway directly for metrics since it's using standard HTTP, e.g. `curl http://localhost:12345/metrics`.