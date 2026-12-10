# Migrate Existing Prometheus Monitoring Workloads to Google Cloud

Hands-on lab completed on Google Cloud Skills Boost. This README documents the steps I followed to run Prometheus on GKE with **Google Cloud Managed Service for Prometheus**, query its metrics through the Prometheus API frontend, and visualize them in Grafana.

## Overview

Managed Service for Prometheus stores metrics in Cloud Monitoring's global datastore, so existing Prometheus tooling such as PromQL and Grafana can keep working. In this lab I:

- Deployed a GKE cluster
- Deployed an example app that emits Prometheus metrics
- Deployed a Prometheus resource to ingest those metrics
- Queried the metrics through the Prometheus frontend UI
- Deployed Grafana and connected it to Managed Service for Prometheus

## Prerequisites

- A Google Cloud project (provided by the lab)
- Access to Cloud Shell
- Basic familiarity with Kubernetes and Prometheus

## Steps

### Task 1. Deploy a GKE cluster

Deploy a basic GKE cluster:

```
gcloud container clusters create gmp-cluster --num-nodes=3 --zone=ZONE
```

Authenticate to the cluster:

```
gcloud container clusters get-credentials gmp-cluster --zone=ZONE
```

Create the `gmp-test` namespace:

```
kubectl create ns gmp-test
```

### Task 2. Deploy an example application

The example application emits Prometheus metrics on its metrics port and runs three replicas.

```
kubectl -n gmp-test apply -f https://raw.githubusercontent.com/GoogleCloudPlatform/prometheus-engine/v0.4.3-gke.0/examples/example-app.yaml
```

### Task 3. Deploy Prometheus

Deploy the Prometheus resource to ingest metrics:

```
kubectl -n gmp-test apply -f https://raw.githubusercontent.com/GoogleCloudPlatform/prometheus-engine/v0.4.3-gke.0/examples/prometheus.yaml
```

Verify the pods are running:

```
kubectl -n gmp-test get pod
```

Wait until all pods reach `Running`. Expected output:

```
NAME                            READY   STATUS    RESTARTS   AGE
prom-example-84c6f547f5-fglbr   1/1     Running   0          5m
prom-example-84c6f547f5-jnjp4   1/1     Running   0          5m
prom-example-84c6f547f5-sqdww   1/1     Running   0          5m
prometheus-test-0               2/2     Running   1          3m
```

### Task 4. View Prometheus metrics

Set the `PROJECT_ID` environment variable:

```
export PROJECT_ID=$(gcloud config get-value project)
```

Deploy the frontend service:

```
curl https://raw.githubusercontent.com/GoogleCloudPlatform/prometheus-engine/v0.4.3-gke.0/examples/frontend.yaml |
sed "s/\$PROJECT_ID/$PROJECT_ID/" | kubectl apply -n gmp-test -f -
```

Forward the port to view the Prometheus metrics UI:

```
kubectl -n gmp-test port-forward svc/frontend 9090
```

In Cloud Shell, click **Web Preview**, select **Change port**, enter `9090`, then click **Change and Preview** to view the metrics.

### Task 5. Deploy Grafana

Open a new Cloud Shell tab (+) and run the following.

Deploy an ephemeral Grafana instance:

```
kubectl -n gmp-test apply -f https://raw.githubusercontent.com/GoogleCloudPlatform/prometheus-engine/v0.4.3-gke.0/examples/grafana.yaml
```

Forward the port to view the Grafana UI:

```
kubectl -n gmp-test port-forward svc/grafana 3001:3000
```

In Cloud Shell, click **Web Preview**, select **Change port**, enter `3001`, then click **Change and Preview** to open the Grafana dashboard.

### Task 6. Sign in to Grafana

Sign in with the lab's default credentials (username `admin`, password `admin`), then click **Skip** when prompted to set a new password.

### Task 7. Configure a data source

To query Managed Service for Prometheus from Grafana, add a data source that uses the Prometheus frontend as an authentication proxy.

1. Return to the Grafana welcome page in the Web Preview tab on port 3001.
2. From the main menu, select **Configuration > Data Sources**.
3. Click **Add data source** and select **Prometheus**.
4. In the HTTP pane, set **URL** to:
   ```
   http://frontend.gmp-test.svc:9090
   ```
5. Set **HTTP Method** to `GET`.
6. Click **Save & Test** and confirm the **Data source is working** message appears.

### Task 8. View a Grafana chart

1. From the main Grafana menu, open **Explore**.
2. Select the Prometheus data source from the selector.
3. In the Metrics query field, enter:
   ```promql
   up
   ```
4. Click **Run query** to graph the metric.

## Screenshots

[Screenshot 1](https://github.com/user-attachments/assets/b43e23cc-b976-46f7-9918-5c793fc05318)

[Screenshot 2](https://github.com/user-attachments/assets/790d012e-499e-476e-b03e-1b1ca634dab1)

[Screenshot 3](https://github.com/user-attachments/assets/91374f7e-b70d-45a5-9843-c6db9f42b753)

[Screenshot 4](https://github.com/user-attachments/assets/b1b42303-945d-48f8-8ddd-71600ff2bf3d)


## Key Takeaways

- Managed Service for Prometheus stores metrics in Google Cloud, so there is no Prometheus storage to manage or scale.
- The Prometheus frontend acts as an authentication proxy, letting Grafana and other Prometheus API clients query the managed service.
- Existing dashboards can be redirected to the new data source.

## Resources

- [Managed Service for Prometheus documentation](https://cloud.google.com/stackdriver/docs/managed-prometheus)

## Disclaimer

This repository documents my personal lab experience. The Grafana `admin`/`admin` credentials are the lab's temporary defaults and apply only to the ephemeral lab environment. Do not commit real credentials, project IDs, or student account details.
