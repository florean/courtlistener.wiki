## ElasticSearch/Kibana

When working with our ElasticSearch cluster we can provide access to our Kibana deployment. We can create a user for you with the needed permissions to perform actions such as running queries, monitoring the indices, etc.
You would need to provide us with the public IP address from which you'll be connecting to Kibana.

Also, we can provide you direct access to our ElasticSearch cluster in case you need to use a tool or run scripts directly.

## Grafana

We can grant access to users to our internal Grafana application which allows you to access logs, metrics (from both our Prometheus instance and AWS CloudWatch) and to run queries in our replica database.

![1](https://github.com/user-attachments/assets/fb50433e-07bf-48a5-8f42-3961baedbb99)

![2](https://github.com/user-attachments/assets/f3a19545-d002-4868-b67f-518365d2a483)


### Logs

We use Grafana Loki to centralize the logs from our Kubernetes cluster. All logs are available through Grafana when going to the `explore` utility and selecting `Loki` as a datasource:

![4](https://github.com/user-attachments/assets/e2c836ca-e17e-47ea-9648-eb48492e2330)

![5](https://github.com/user-attachments/assets/de01babe-5444-41f6-befb-39aada914958)

More sophisticated queries can be created using the `LogQL` language: https://grafana.com/docs/loki/latest/query/

### Metrics

#### Cloudwatch Metrics

From Grafana you can query metrics available on AWS Cloudwatch using the `explore` utility. You have access to all the AWS resources we currently have and that feed metrics into Cloudwatch:

![8](https://github.com/user-attachments/assets/3459b4cc-5ec8-4f0b-a822-d46fef4aed42)

#### Prometheus Metrics

Likewise, selecting `Promethues` will give you access to all the metrics from the k8s resources. [Metrics documentation](https://github.com/kubernetes/kube-state-metrics?tab=readme-ov-file)

![7](https://github.com/user-attachments/assets/cf19be75-284c-4df1-9834-3a7820e8d2f2)

`PromQL` documentation: https://prometheus.io/docs/prometheus/latest/querying/basics/

### SQL Queries

We provide through Grafana the possibility to run PostgreSQL queries directly into one of our replicas. You can either use the `Builder` UI which allows to use drop down selectors to create your query:

![3](https://github.com/user-attachments/assets/f3d5fafc-0258-4208-b6fc-1737501890af)

Alternatively you can switch into the `code` version which allows to input your query using a text editor:

![6](https://github.com/user-attachments/assets/f9528c81-6e9b-4306-af11-9a968a41c5c3)