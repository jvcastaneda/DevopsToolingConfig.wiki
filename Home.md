Welcome to the DevopsToolingConfig wiki!

If you already have the **Prometheus Node Exporter** running, the next step is to configure Prometheus to scrape metrics from the Node Exporter.

---

### Steps to Get Metrics into Prometheus

#### 1. **Find Node Exporter's Endpoint**
Node Exporter typically exposes metrics at `http://<node_ip>:9100/metrics`. Replace `<node_ip>` with the IP address of the machine where Node Exporter is running.

To confirm it's working:
- Open a browser or use `curl`:
  ```bash
  curl http://<node_ip>:9100/metrics
  ```
  You should see a list of metrics.

---

#### 2. **Update Prometheus Configuration**

Edit the `prometheus.yml` configuration file to add a scrape configuration for Node Exporter.

Add the following under the `scrape_configs` section:
```yaml
scrape_configs:
  - job_name: 'node-exporter'
    static_configs:
      - targets: ['<node_ip>:9100']  # Replace <node_ip> with the actual IP or hostname
```

If you have multiple Node Exporter instances, list them under `targets`:
```yaml
    static_configs:
      - targets:
          - '192.168.1.1:9100'
          - '192.168.1.2:9100'
```

---

#### 3. **Apply the Configuration**
Reload Prometheus to apply the updated configuration:

- **If Prometheus supports hot-reloading:**
  Navigate to `http://<prometheus_ip>:9090/-/reload`.

- **If hot-reloading isn't enabled:**
  Restart Prometheus:
  ```bash
  systemctl restart prometheus
  ```

---

#### 4. **Verify in Prometheus**
- Access the Prometheus web UI (`http://<prometheus_ip>:9090`).
- Go to **Status > Targets**.
- Confirm that your Node Exporter instances appear in the list and their status is "UP."

---

#### 5. **Query Node Exporter Metrics**
Once Prometheus is scraping Node Exporter, you can query the metrics in the Prometheus UI.

Some useful example queries:
- CPU usage:
  ```promql
  node_cpu_seconds_total
  ```
- Memory usage:
  ```promql
  node_memory_MemAvailable_bytes
  ```
- Disk space usage:
  ```promql
  node_filesystem_avail_bytes
  ```

---

#### 6. **Optional: Use Labels for Better Organization**
If you have multiple Node Exporter instances, you can use labels to differentiate them. For example:
```yaml
static_configs:
  - targets:
      - '192.168.1.1:9100'
      - '192.168.1.2:9100'
    labels:
      environment: 'production'
      region: 'us-west'
```

---

#### 7. **(Kubernetes-Specific) Use Service Discovery**
If Prometheus and Node Exporter are deployed in Kubernetes, configure service discovery instead of static targets.

Example:
```yaml
scrape_configs:
  - job_name: 'node-exporter'
    kubernetes_sd_configs:
      - role: endpoints
    relabel_configs:
      - source_labels: [__meta_kubernetes_service_name]
        regex: node-exporter
        action: keep
```

