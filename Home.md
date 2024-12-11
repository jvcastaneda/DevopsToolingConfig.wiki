Welcome to the DevopsToolingConfig wiki!

If you've installed the **kube-prometheus-stack** Helm chart, it already includes Prometheus, Prometheus Node Exporter, and other related components. The Helm chart manages most configurations automatically, including scraping metrics from the **node-exporter**.

Here's how you can ensure Prometheus is scraping metrics from the **Prometheus Node Exporter** when using the kube-prometheus-stack:

---

### 1. **Verify Node Exporter Deployment**
The kube-prometheus-stack deploys Node Exporter as a DaemonSet by default. Confirm that it is running on all your nodes:
```bash
kubectl get pods -n <namespace> -l app.kubernetes.io/name=prometheus-node-exporter
```
Replace `<namespace>` with the namespace where you deployed the Helm chart (usually `monitoring`).

---

### 2. **Check Node Exporter's Service**
Verify that the Node Exporter's Service is exposed correctly:
```bash
kubectl get services -n <namespace> -l app.kubernetes.io/name=prometheus-node-exporter
```
You should see a Service (usually of type `ClusterIP`) exposing port `9100`.

---

### 3. **Scrape Configuration in kube-prometheus-stack**
The kube-prometheus-stack automatically configures Prometheus to scrape metrics from the Node Exporter. It uses Service Monitors and Kubernetes service discovery for this.

The Node Exporter's **ServiceMonitor** resource is managed by the Helm chart. Check if it exists:
```bash
kubectl get servicemonitor -n <namespace> node-exporter
```

---

### 4. **Inspect the ServiceMonitor Configuration**
If you want to customize the scrape configuration, inspect the **ServiceMonitor** for the Node Exporter:
```bash
kubectl describe servicemonitor node-exporter -n <namespace>
```

Key fields in the `ServiceMonitor`:
- **Endpoints:** Defines the scrape intervals and ports.
- **Selector:** Specifies the labels to match the Node Exporter service.

Example snippet from `ServiceMonitor`:
```yaml
apiVersion: monitoring.coreos.com/v1
kind: ServiceMonitor
metadata:
  name: node-exporter
  namespace: <namespace>
spec:
  endpoints:
    - port: metrics
      interval: 30s
  selector:
    matchLabels:
      app.kubernetes.io/name: prometheus-node-exporter
```

---

### 5. **Check Prometheus Targets**
To confirm Prometheus is scraping Node Exporter metrics:
1. Access the Prometheus UI:
   ```bash
   kubectl port-forward svc/<prometheus-service-name> -n <namespace> 9090
   ```
   Navigate to `http://localhost:9090` in your browser.
   
2. Go to **Status > Targets**. You should see targets corresponding to Node Exporter instances, with the status "UP."

---

### 6. **Query Metrics**
Once Node Exporter metrics are being scraped, you can query them in Prometheus.

Some examples:
- CPU usage:
  ```promql
  node_cpu_seconds_total
  ```
- Memory usage:
  ```promql
  node_memory_MemAvailable_bytes
  ```
- Filesystem usage:
  ```promql
  node_filesystem_avail_bytes
  ```

---

### 7. **Customize Node Exporter Configuration**
If you need to modify the Node Exporter scrape interval or other parameters:
1. Update the values file used for the Helm chart installation.
   Example:
   ```yaml
   prometheus-node-exporter:
     serviceMonitor:
       interval: 15s  # Scrape every 15 seconds
   ```
2. Apply the updated Helm chart:
   ```bash
   helm upgrade kube-prometheus-stack prometheus-community/kube-prometheus-stack -n <namespace> -f values.yaml
   ```