# Introduction

OSBDET v24r1+ adds the [OpenTelemetry Collector](https://opentelemetry.io/docs/collector/) as part of the out of the box content, although it's not configured nor enabled.

This page shows how to enable the `systemd` service in a vanilla OSBDET installation, and some configurations to monitor OSBDET from different perspectives.

# Enabling OTEL collector's systemd service

OpenTelemetry Collector's systemd service is called `otelcol-contrib` and, by default, it's disabled:

```
osbdet@osbdet:~$ sudo service otelcol-contrib status
○ otelcol-contrib.service - OpenTelemetry Collector Contrib
     Loaded: loaded (/lib/systemd/system/otelcol-contrib.service; disabled; preset: enabled)
     Active: inactive (dead)
```

Enabling the service is as easy as running the `sudo systemctl enable otelcol-contrib.service` command:

```
osbdet@osbdet:~$ sudo systemctl enable otelcol-contrib.service
Created symlink /etc/systemd/system/multi-user.target.wants/otelcol-contrib.service → /lib/systemd/system/otelcol-contrib.service.
osbdet@osbdet:~$ sudo service otelcol-contrib status
○ otelcol-contrib.service - OpenTelemetry Collector Contrib
     Loaded: loaded (/lib/systemd/system/otelcol-contrib.service; enabled; preset: enabled)
     Active: inactive (dead)
```

Next time you start OSBDET, the OpenTelemetry Collector will start up automatically. You can always start it up manually by running the following command:

```
osbdet@osbdet:~$ sudo service otelcol-contrib start
osbdet@osbdet:~$ sudo service otelcol-contrib status
○ otelcol-contrib.service - OpenTelemetry Collector Contrib
     Loaded: loaded (/lib/systemd/system/otelcol-contrib.service; enabled; preset: enabled)
     Active: inactive (dead) since Fri 2024-01-12 14:49:33 CET; 3s ago
   Duration: 392ms
    Process: 9194 ExecStart=/usr/bin/otelcol-contrib $OTELCOL_OPTIONS (code=exited, status=0/SUCCESS)
   Main PID: 9194 (code=exited, status=0/SUCCESS)
        CPU: 128ms

Jan 12 14:49:33 osbdet otelcol-contrib[9194]: main.main
Jan 12 14:49:33 osbdet otelcol-contrib[9194]:         github.com/open-telemetry/opentelemetry-collector-releases/contrib/main.go:20
Jan 12 14:49:33 osbdet otelcol-contrib[9194]: runtime.main
Jan 12 14:49:33 osbdet otelcol-contrib[9194]:         runtime/proc.go:267
Jan 12 14:49:33 osbdet otelcol-contrib[9194]: 2024-01-12T14:49:33.573+0100        info        service@v0.91.0/service.go:185        Starting shutdown...
Jan 12 14:49:33 osbdet otelcol-contrib[9194]: 2024-01-12T14:49:33.573+0100        info        healthcheck/handler.go:132        Health Check state change  >
Jan 12 14:49:33 osbdet otelcol-contrib[9194]: 2024-01-12T14:49:33.575+0100        info        extensions/extensions.go:59        Stopping extensions...
Jan 12 14:49:33 osbdet otelcol-contrib[9194]: 2024-01-12T14:49:33.575+0100        info        zpagesextension@v0.91.0/zpagesextension.go:98        Unregist>
Jan 12 14:49:33 osbdet otelcol-contrib[9194]: 2024-01-12T14:49:33.575+0100        info        service@v0.91.0/service.go:199        Shutdown complete.
Jan 12 14:49:33 osbdet systemd[1]: otelcol-contrib.service: Deactivated successfully.
```

# OpenTelemetry Collector configuration file

The default and main configuration file is located at `/etc/otelcol-contrib/config.yaml`. In the next sections you'll find different configurations that you might want to consider for you own OSBDET deployment.

It's highly suggested to:

1. Back the file up to easily revert changes if needed
1. Stop the systemd service before introducing changes to the configuration file

As you might realize by the configuration file name, OpenTelemetry Collector Contrib has been included and all the related configuration can be found at [https://github.com/open-telemetry/opentelemetry-collector-contrib/](https://github.com/open-telemetry/opentelemetry-collector-contrib/).

## Extensions

Some of the configuration components (ex. receivers, exporters) depend on extensions to work properly. These extensions are configured within the root section `extensions`:

```
extensions:
  ...
```

### Basic Authenticator

The [Basic Authenticator](https://github.com/open-telemetry/opentelemetry-collector-contrib/tree/main/extension/basicauthextension) extension is used to authenticate clients and servers using Basic Authentication. This extension is required by many back-ends we can send telemetry data to, Grafana Cloud among others. You can be as much granular as you need by adding multiple *Basic Authenticator* extensions.

Grafana Cloud authentication happens via `client_auth.username` and `client_auth.password`, where `username` is actually the `client identifier` of the corresponding backend (ex. metrics, logs, ...) and `password` is a valid [Grafana Cloud Policy token](https://grafana.com/docs/grafana-cloud/account-management/authentication-and-permissions/access-policies/#tokens):

```
extensions:
  basicauth/metrics:
    client_auth:
      username: "<METRICS_USER_ID>"
      password: "<GRAFANA_CLOUD_POLICY_TOKEN>"
```

*Note:* If you happened to have logging backend with a different token, you should add another extension called `basicauth/logs` (as an example) with the corresponding configuration.

## Receiving telemetry data

The reception of telemetry data is configured under the root section `receivers`:

```
receivers:
  ...
```

### Host Metrics

*The [Host Metrics receiver](https://github.com/open-telemetry/opentelemetry-collector-contrib/tree/main/receiver/hostmetricsreceiver) generates metrics about the host system scraped from various sources. This is intended to be used when the collector is deployed as an agent.*

The following configuration will generates cpu, memory, disk and filesystem usage telemetry data every minute (which will be more than enough most of the time):

```
receivers:
  hostmetrics:
    collection_interval: 1m
    scrapers:
      cpu:
      memory:
      disk:
      filesystem:
      process
```
## Processing telemetry data

The collector is able to process telemetry data coming from receivers before is sent to exporters. Processors are configured under the root section `processors`:

```
processors:
  ...
```

Within the context of OSBDET, there are processor that come in handy and are described in the following subsections.

### Batch Processor

The [batch processor](https://github.com/open-telemetry/opentelemetry-collector/blob/main/processor/batchprocessor/README.md) accepts spans, metrics or logs and places them into batches compressing the data and reducing the number of outgoing connections required to transmit the data. We'll use the default configuration:

processors:
  batch:

### Resource Detection Processor

The [resource detection processor](https://github.com/open-telemetry/opentelemetry-collector-contrib/tree/main/processor/resourcedetectionprocessor) can be used to detect resource information from the host and append or override the resource value in telemetry data with this information. We'll use it add an OSBDET instance identifier via [Environment Variables](https://github.com/open-telemetry/opentelemetry-collector-contrib/tree/main/processor/resourcedetectionprocessor#environment-variable).

The best place to add the `OTEL_RESOURCE_ATTRIBUTES` environment variable is the `/etc/otelcol-contrib/otelcol-contrib.conf` file. This configuration file is loaded by the service at start up time. Environment variables added into the file will be considered by the collector:

```
...
OTEL_RESOURCE_ATTRIBUTES="service.name=<name of your osbdet instance>"
```

*Note:* restart the service once you add this line by executing the `sudo service otelcol-contrib restart` command.

You're now ready to add this processor to consider the environment variable and enrich your telemetry data:

```
processors:
  resourcedetection/env:
    detectors: [env]
    timeout: 2s
    override: false
```

## Exporting telemetry data

Sending telemetry data to backends is configured under the root section `exporters`:

```
exporters:
  ...
```

### Grafana Cloud Metrics

**Important:** Before you can export telemetry data to Grafana Cloud, you need to create a [Grafana Cloud Access Policy](https://grafana.com/docs/grafana-cloud/account-management/authentication-and-permissions/access-policies/) with the right scope (ex. type of telemetry to ingest, type of access, ...) and then a [token](https://grafana.com/docs/grafana-cloud/account-management/authentication-and-permissions/access-policies/#tokens) to use inside the configuration file.

The Prometheus Remote Write Exporter sends OpenTelemetry metrics to Prometheus [remote write compatible backends](https://prometheus.io/docs/operating/integrations/) such as Cortex, Mimir and Thanos.

The following configuration will send generated metrics to Grafana Cloud Metrics using the authentication configuration provided in the authenticator extension already introduced:

```
exporters:
  prometheusremotewrite:
    endpoint: <GRAFANA_CLOUD_METRICS_BACKEND_URL>
    auth:
      authenticator: basicauth/metrics
```

## Service configuration

The root section `service` stitches everything together and configure how the own telemetry data of the collector is generated which, in our case, will be disabled as we're not interested in it:

```
service:
  ...
```

### Collector telemetry data

It's configured under the `telemetry` subsection. Generated metrics are exposed in the 8888 HTTP end point which is in conflict with Jupyter Notebook running on the same port. As we won't use collector's telemetry data we'll disable it as follows:

```
service:
  telemetry:
    metrics:
      level: none
```

### Extensions to consider

The subsection `extension` identifies the extension, previously configured, that will used by the service:

```
service:
  extensions: [basicauth/metrics]
```

### Pipelines for each telemetry data type

The subsection `pipelines` will have one subsection per each type of telemetry data which is sent to the backends. For instance, the subsection `metrics` under `pipelines` will be used to deal with telemetry data of type *metrics*.

*Receivers*, *processors* and *exporters* for each section related to the different telemetry data type have to be specified. Host metrics ingestion into Grafana Cloud Metrics would be configured as follows:

```
service:
  pipelines:
    metrics:
      receivers: [hostmetrics]
      processors: [batch,resourcedetection/env]
      exporters: [prometheusremotewrite]
```

# Configuration files examples

This section include some example of configuration files ready to be reused; the different configuration rely on the previous sections and reuse what it's been already introduced for specific scenarios.

## Metrics to Grafana Cloud configuration

```
extensions:
  basicauth/metrics:
    client_auth:
      username: "<METRICS_USER_ID>"
      password: "<GRAFANA_CLOUD_POLICY_TOKEN>"

receivers:
  hostmetrics:
    collection_interval: 1m
    scrapers:
      cpu:
        metrics:
          system.cpu.utilization:
            enabled: true
      memory:
        metrics:
          system.memory.usage:
            enabled: false
          system.linux.memory.available:
            enabled: true
          system.memory.utilization:
            enabled: true
      load:
      disk:
      filesystem:
        metrics:
          system.filesystem.utilization:
            enabled: true
      process:

processors:
  resourcedetection/env:
    detectors: [env]
    timeout: 2s
    override: false
  batch:

exporters:
  prometheusremotewrite:
    endpoint: <GRAFANA_CLOUD_METRICS_BACKEND_URL>
    auth:
      authenticator: basicauth/metrics

service:
  telemetry:
    metrics:
      level: none

  extensions: [basicauth/metrics]

  pipelines:
    metrics:
      receivers: [hostmetrics]
      processors: [batch,resourcedetection/env]
      exporters: [prometheusremotewrite]
```