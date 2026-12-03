# Prometheus metrics

Part of `jmix-configure-observability`. Read this when the task asks for Prometheus metrics.

```groovy
// build.gradle
implementation 'org.springframework.boot:spring-boot-starter-actuator'
implementation 'io.micrometer:micrometer-registry-prometheus'
```

```properties
management.endpoints.web.exposure.include=health,prometheus
management.metrics.tags.application=${spring.application.name}
```

The Jmix Grafana dashboards filter by the `application` tag
(https://github.com/jmix-framework/jmix-grafana-dashboards, "Jmix 3 Monitoring").

The Flow UI security chain covers every URL, so an anonymous `/actuator/prometheus`
request is redirected to the login page (Prometheus reports `unsupported Content-Type
"text/html"`). A scraper without credentials needs its own filter chain:

```java
@Bean
@Order(JmixSecurityFilterChainOrder.CUSTOM)   // io.jmix.core.JmixSecurityFilterChainOrder
SecurityFilterChain actuatorFilterChain(HttpSecurity http) throws Exception {
    http.securityMatcher("/actuator/health", "/actuator/prometheus")
            .authorizeHttpRequests(authorize -> authorize.anyRequest().permitAll());
    return http.build();
}
```

Never permit `/actuator/**` as a whole: `loggers` changes log levels, `env` and `heapdump` expose secrets.

## Scrape job

Exemplars (the points on duration graphs that open a trace) come with the `_count` series
only in the text format. Prometheus asks for protobuf first when native histograms are on,
as in `grafana/otel-lgtm`, and protobuf drops these exemplars. Always put the text formats
first in the scrape job:

```yaml
scrape_configs:
  - job_name: jmix-app
    metrics_path: /actuator/prometheus
    scrape_protocols: [OpenMetricsText1.0.0, OpenMetricsText0.0.1, PrometheusText1.0.0, PrometheusText0.0.4]
    static_configs:
      - targets: ["host.docker.internal:8080"]
```

With `grafana/otel-lgtm`, add the job to the Prometheus of the image; do not start a
second Prometheus. The image has no scrape jobs, runs with exemplar storage, and its
Prometheus data source already links `trace_id` to Tempo. Copy its config and mount it back:

```bash
docker run --rm --entrypoint cat grafana/otel-lgtm /otel-lgtm/prometheus.yaml > prometheus.yaml
# add the job above under scrape_configs, then in docker-compose.yml:
#   volumes: ["./prometheus.yaml:/otel-lgtm/prometheus.yaml:ro"]
```

Histograms are not needed for exemplars.

Check:

1. `curl -s localhost:8080/actuator/prometheus | grep -E 'jmix_ui_views_seconds_count|jmix_data_load'`
   lists series with `view_id`, `lifecycle_name` and `application` labels.
2. No `view=` / `lifeCycle=` labels: otherwise the legacy schema is still on.
3. The target is up: `curl -s localhost:9090/api/v1/targets` shows the job with `"health":"up"`.
4. Exemplars are stored. Open a view, wait one scrape interval, then
   ```bash
   curl -s -G localhost:9090/api/v1/query_exemplars      --data-urlencode 'query=jmix_ui_views_seconds_count'      --data-urlencode "start=$(( $(date +%s) - 900 ))" --data-urlencode "end=$(date +%s)"
   ```
   returns series with `trace_id`. An empty `data` with tracing on means the scrape format
   is protobuf: check `scrape_protocols`.
