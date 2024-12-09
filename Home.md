Welcome to the DevopsToolingConfig wiki!

Setting up the `kube-prometheus-stack` Helm chart to monitor AWS resource metrics in Prometheus can be done efficiently by adhering to best practices. Here’s a detailed guide:

---

### **1. Plan Your Setup**
- **Identify Metrics to Monitor**: Decide which AWS services you want to monitor (e.g., EC2, S3, RDS, Lambda).
- **Account Access**: Use AWS IAM roles and policies to limit access to only the necessary CloudWatch metrics.
- **Environment Isolation**: Set up separate namespaces for monitoring components if multiple environments are managed.

---

### **2. Use the CloudWatch Exporter**
The **CloudWatch exporter** bridges AWS metrics and Prometheus. Deploy it alongside the `kube-prometheus-stack` for AWS integration.

#### **CloudWatch Exporter Deployment**
Deploy the CloudWatch exporter as a standalone service or sidecar container:

- **Standalone**: Cleaner separation of concerns; easier to manage and scale.
- **Sidecar**: Simplifies deployment by bundling the exporter with Prometheus.

#### **Best Practice: Use an IAM Role for Service Accounts (IRSA)**
- In AWS EKS, use **IRSA** to securely manage permissions instead of storing credentials as secrets.

Steps to set up IRSA:
1. **Create IAM Policy**:
   Attach a policy to allow access to the required CloudWatch metrics.
   ```json
   {
     "Version": "2012-10-17",
     "Statement": [
       {
         "Effect": "Allow",
         "Action": [
           "cloudwatch:GetMetricData",
           "cloudwatch:ListMetrics",
           "cloudwatch:GetMetricStatistics"
         ],
         "Resource": "*"
       }
     ]
   }
   ```

2. **Create an IAM Role**:
   Link the policy to an IAM role.

3. **Associate Role with Service Account**:
   Annotate the Kubernetes service account used by the CloudWatch exporter with the IAM role.

---

### **3. Configure Prometheus to Scrape AWS Metrics**
Add the CloudWatch exporter to the Prometheus scrape configuration.

#### **Recommended Scrape Job**
In your `kube-prometheus-stack` Helm chart values:

```yaml
prometheus:
  prometheusSpec:
    additionalScrapeConfigs:
      - job_name: "aws"
        metrics_path: /metrics
        static_configs:
          - targets: ["cloudwatch-exporter.monitoring.svc.cluster.local:9106"]
```

Use Kubernetes service discovery to target the CloudWatch exporter service.

---

### **4. Optimize CloudWatch Exporter Configuration**
CloudWatch can be costly and rate-limited, so optimize the configuration.

#### **Efficient Configuration Example**
In your CloudWatch exporter `config.yml`:

```yaml
region: us-east-1
metrics:
  - namespace: AWS/EC2
    dimensions: [InstanceId]
    statistics: [Average]
    period: 300
    length: 3600
  - namespace: AWS/EBS
    dimensions: [VolumeId]
    statistics: [Sum]
    period: 300
    length: 3600
```

- **Avoid Excessive Metrics**: Specify only the dimensions and statistics you need.
- **Batch Queries**: Use longer periods (e.g., 300 seconds) to reduce API calls.

---

### **5. Secure the Setup**
- **Limit Access**:
  - Use Kubernetes RBAC to restrict access to Prometheus and the CloudWatch exporter.
  - Use network policies to isolate components.
- **Encrypt Data**:
  - Use TLS for Prometheus endpoints.
  - Use AWS KMS for encrypting credentials if stored as secrets.

---

### **6. Visualize Metrics in Grafana**
Use Grafana (bundled with `kube-prometheus-stack`) to create AWS dashboards.

#### **Import AWS Dashboards**
- Grafana provides pre-built dashboards for AWS services.
- Import dashboards from **Grafana Labs** or create custom panels using Prometheus queries.

---

### **7. Monitor Costs and Performance**
- **Monitor CloudWatch API Limits**:
  - Use AWS CloudWatch metrics to track API usage.
- **Use Alerting**:
  - Configure alerts in Prometheus or Alertmanager for rate limit warnings or high-cost queries.

---

### **8. Regular Maintenance**
- **Update Components**:
  - Keep `kube-prometheus-stack` and the CloudWatch exporter up to date.
- **Review Metrics**:
  - Periodically audit metrics configuration to ensure relevance.

---

By following these best practices, you can set up a secure, cost-effective, and scalable solution for monitoring AWS resource metrics with Prometheus.