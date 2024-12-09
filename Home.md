Welcome to the DevopsToolingConfig wiki!

To set up AWS resource metrics in Prometheus, you can use the **CloudWatch exporter**, a tool designed to scrape metrics from AWS CloudWatch and expose them in a format that Prometheus can ingest.

### Steps to Configure AWS Resource Metrics in Prometheus

#### 1. **Set Up IAM Permissions**
Ensure that the Prometheus instance (or the system running the CloudWatch exporter) has access to the necessary CloudWatch metrics. Create an IAM policy with permissions for CloudWatch actions, like:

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
Attach this policy to an IAM role or user.

#### 2. **Download and Configure the CloudWatch Exporter**
The CloudWatch exporter collects AWS metrics and makes them available for Prometheus.

1. Download the CloudWatch exporter:
   ```bash
   wget https://github.com/prometheus/cloudwatch_exporter/releases/download/vX.X.X/cloudwatch_exporter-X.X.X.jar
   ```

2. Create a `config.yml` file for the CloudWatch exporter. This file defines which AWS metrics you want to scrape.

   Example `config.yml`:
   ```yaml
   region: us-west-2
   metrics:
     - aws_namespace: AWS/EC2
       aws_metric_name: CPUUtilization
       aws_dimensions: [InstanceId]
       aws_statistics: [Average]
       period_seconds: 300
       range_seconds: 3600
   ```

3. Start the exporter:
   ```bash
   java -jar cloudwatch_exporter-X.X.X.jar 9106 config.yml
   ```
   This exposes metrics at `http://localhost:9106/metrics`.

#### 3. **Configure Prometheus to Scrape Metrics**
Update your Prometheus configuration to scrape the CloudWatch exporter.

1. Edit your `prometheus.yml` file:
   ```yaml
   scrape_configs:
     - job_name: 'cloudwatch'
       static_configs:
         - targets: ['<exporter_host>:9106']
   ```

2. Restart Prometheus to apply the changes:
   ```bash
   systemctl restart prometheus
   ```

#### 4. **Verify Metrics in Prometheus**
1. Open the Prometheus web UI at `http://<prometheus_host>:9090`.
2. Search for AWS metrics like `cloudwatch_aws_ec2_cpuutilization`.

#### 5. **Visualize in Grafana**
1. Add Prometheus as a data source in Grafana.
2. Import a CloudWatch-focused dashboard or create your own to display metrics.

---

### Notes
- **Authentication**: The CloudWatch exporter relies on AWS SDK for authentication. Set AWS credentials using an IAM role, environment variables, or an AWS credentials file.
- **Namespaces**: Customize `config.yml` to scrape metrics from various AWS services (e.g., EC2, S3, RDS, Lambda).
- **Costs**: Fetching metrics from CloudWatch may incur AWS charges. Optimize the queries to avoid excessive API calls.

Let me know if you'd like tailored examples or help deploying this in your environment!
