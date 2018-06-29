# Monitoring

## Prometheus

Gateways have built-in support for the Prometheus [exposition format](https://prometheus.io/docs/instrumenting/exposition_formats/).

Prometheus must be configured to poll for gateway metrics.

## Log files

Log file monitoring is possible since state changes, warnings and critical errors always will be logged.

However, correct operation can not be guaranteed by simply monitoring log file updates.
Particularly if using log level 0 (the default).

The recommendation is to use Prometheus for monitoring.