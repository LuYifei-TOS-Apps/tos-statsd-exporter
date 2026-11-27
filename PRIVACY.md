# StatsD Exporter on TOS privacy policy

The NAS administrator operates the exporter and controls senders, metrics readers, Docker logs and network access.

## Processing and storage

The exporter aggregates metric values, names and tags supplied by StatsD clients. The package keeps metrics in memory until restart and defines no data volume. Docker or proxy logs can contain operational details. Keep credentials and personal information out of submitted metrics.

## Sharing and external services

StatsD ingestion and HTTP scraping bind to NAS loopback by default. Clients with access to the HTTP endpoint can retrieve the aggregated metrics. A connected Prometheus instance can store those values according to its own configuration. Installation and updates can contact the TOS platform, GitHub Releases and Docker Hub.

## Retention and data requests

The administrator controls retention in external monitoring systems and access to logs. Restart the exporter to clear in-memory measurements. Exclude private metrics, labels and connection details from packaging reports.
