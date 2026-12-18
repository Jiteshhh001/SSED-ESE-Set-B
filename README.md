# SET B — ESE Question Paper SSED (AI316B)

## Task: Deployment of Fullstack Applications in Kubernetes

| Particular | Details |
|---|---|
| Task | Deployment and Monitoring of an Online Food Ordering System |
| Duration | 3 Hours |
| Maximum Marks | 100 |
| Questions | 2 (50 marks each) |

## General Instructions

1. Attempt both questions. Both questions are based on the **same Online Food Ordering application** supplied in the Set B starter project.
2. Use Minikube, Kind, or any available Kubernetes cluster.
3. Build and push application images to Docker Hub or another accessible container registry.
4. Use standard Kubernetes resources and YAML manifests. Do not use cloud-provider-specific services.
5. Use Ingress where available; otherwise use NodePort or `kubectl port-forward`.
6. Use the supplied Angular frontend, Java Spring Boot backend, and MySQL database as the application baseline.
7. You may modify the supplied source code and configuration to complete the tasks.
8. Submit source code, Dockerfiles, Kubernetes manifests, Prometheus configuration, Grafana dashboard export, screenshots, and a README containing commands and URLs.
9. **Fork the Repository:** Before cloning the starter project, students must fork the official Set A repository into their own GitHub account.

10. **Clone Your Fork:** Clone the forked repository to your local system. Do not directly clone the instructor's original repository.

11. **Work on Your Fork:** Complete all tasks, including Dockerfiles, Kubernetes manifests, Prometheus configuration, Grafana dashboard exports, and documentation, within your forked repository.

12. **Commit and Push:** Commit your changes regularly with meaningful commit messages and push them to your forked GitHub repository.

13. **Create a Pull Request:** Once all tasks are completed, create a Pull Request (PR) from your forked repository to the original instructor repository.

14. **PR Documentation:** Include your name, university roll number, deployment details, application URL, and a summary of completed tasks in the Pull Request description.

15. **Final Submission:** Submit the following on Moodle:
    - GitHub repository URL (forked repository).
    - Pull Request URL.
    - Completed project source code and configuration files.
    - Screenshots and evidence of successful deployment and monitoring.
    - README.md containing setup instructions, application URLs, and verification steps.

**Important:** Submission through a GitHub Pull Request is mandatory. Submissions without a valid Pull Request will be considered incomplete.

---

# Q1. Containerization and Kubernetes Deployment of the Online Food Ordering System (50 Marks)

## Scenario

A food delivery company wants to deploy an Online Food Ordering System. Customers can browse a sample menu, select food items, and place demo orders.

The supplied starter application contains:

- **Frontend:** Angular application.
- **Backend:** Java Spring Boot REST API.
- **Database:** MySQL configuration and service.
- **API endpoints:** `/api/menu`, `/api/orders`, `/health`, and `/actuator/prometheus`.

Your task is to containerize the application and deploy it on Kubernetes.

### Part A — Docker Containerization (10 Marks)

1. Review the supplied Angular and Spring Boot source code.
2. Create or optimize Dockerfiles for the Angular frontend and Spring Boot backend.
3. Use multi-stage builds to separate build-time and runtime environments.
4. Build and tag both images.
5. Push both images to Docker Hub or another accessible registry.
6. Configure the backend's MySQL connection using environment variables.

### Part B — Kubernetes Deployment (30 Marks)

Create and apply Kubernetes manifests to deploy the application.

1. Create a Namespace named `food-ordering`.
2. Create Deployments for frontend, backend, and MySQL.
3. Create ClusterIP Services for backend and MySQL.
4. Expose the frontend using Ingress or NodePort.
5. Create a ConfigMap for non-sensitive configuration such as database host, database name, and application port.
6. Create a Secret for MySQL credentials.
7. Create a PVC for MySQL data persistence.
8. Configure CPU and memory requests and limits for frontend and backend.
9. Configure liveness and readiness probes for the Spring Boot backend using `/health`.
10. Configure the backend to use Kubernetes Service DNS to connect to MySQL.
11. Verify that the frontend can retrieve the menu and submit a demo order through the backend.

### Verification

- `kubectl get pods -n food-ordering` shows the application Pods Running/Ready.
- `kubectl get svc -n food-ordering` shows the expected Services.
- `kubectl get pvc -n food-ordering` shows the database PVC Bound, where dynamic provisioning is available.
- The frontend is accessible through the configured URL or port-forward.
- The menu loads and a demo order request returns a successful response.

### Q1 Deliverables

- Angular and Spring Boot Dockerfiles.
- Docker image names and registry links.
- Namespace, Deployment, Service, ConfigMap, Secret, PVC, and Ingress/NodePort manifests.
- Screenshots or command output showing successful deployment.
- Application URL and test evidence for menu retrieval and demo order submission.

**Expected Outcome:** The Online Food Ordering frontend, backend, and MySQL database are containerized and deployed on Kubernetes, with working service connectivity, configuration, health probes, and persistent database storage.

### Q1 Marking Scheme

| Component | Marks |
|---|---:|
| Frontend and backend Dockerfiles/builds | 6 |
| Image tagging and registry push | 4 |
| Namespace, Deployments and Services | 10 |
| ConfigMap and Secret | 4 |
| MySQL PVC and persistence configuration | 4 |
| Ingress/NodePort and application connectivity | 4 |
| Resource requests/limits and health probes | 4 |
| Demonstration and deployment evidence | 4 |
| Documentation and submission quality | 4 |
| **Total** | **50** |

---

# Q2. Performance Monitoring, Dashboarding and Alerting for the Online Food Ordering System (50 Marks)

## Scenario

The Online Food Ordering System has been deployed successfully. The company wants to monitor API traffic, response latency, and server errors to ensure a responsive customer experience.

Continue working with the **same Online Food Ordering deployment from Q1**. Do not create a different application.

### Part A — Application Metrics and Prometheus (20 Marks)

1. Verify that the Spring Boot application exposes Prometheus-compatible metrics at `/actuator/prometheus`.
2. Ensure Spring Boot Actuator and the Micrometer Prometheus registry are enabled.
3. Configure Prometheus to scrape the backend Service in the `food-ordering` Namespace.
4. Verify that the backend scrape target is `UP`.
5. Execute and explain these PromQL queries. The metric names below are standard Micrometer HTTP server metric names; adapt them only if the deployed instrumentation differs.

**Query 1 — HTTP request rate**
```promql
sum(rate(http_server_requests_seconds_count[5m]))
```

**Query 2 — 95th percentile HTTP response latency**
```promql
histogram_quantile(
  0.95,
  sum by (le) (
    rate(http_server_requests_seconds_bucket[5m])
  )
)
```

**Query 3 — HTTP 5xx response rate**
```promql
sum(rate(http_server_requests_seconds_count{status=~"5.."}[5m]))
```

### Part B — Grafana Dashboard (15 Marks)

Connect Grafana to Prometheus and create a dashboard named **Food Ordering Application Performance**.

Include the following panels:

1. HTTP request rate over time.
2. 95th percentile HTTP response latency.
3. HTTP 5xx response rate.
4. Backend Pod availability or readiness, if kube-state-metrics is available.

For each panel, provide a meaningful title, correct query, and suitable visualization.

### Part C — Alerting (10 Marks)

Create one Grafana alert rule:

- Alert condition: 95th percentile HTTP response latency exceeds 1 second for 2 consecutive minutes.
- Use a minimum-traffic condition or explain how you avoid false alerts when there are no requests.
- Configure an alert evaluation interval and a meaningful rule name.
- Demonstrate the alert rule using a controlled test condition or simulated metric if necessary. External email delivery is not required.

### Part D — Verification and Documentation (5 Marks)

1. Demonstrate the Prometheus target status.
2. Demonstrate all dashboard panels with collected data.
3. Show the configured alert rule and its evaluation status.
4. Submit the Prometheus configuration, Grafana dashboard JSON export, screenshots, and PromQL queries.

### Q2 Deliverables

- Spring Boot metrics endpoint evidence.
- Prometheus scrape configuration.
- Three PromQL queries and their output screenshots.
- Grafana dashboard JSON export.
- Dashboard screenshots showing the required panels.
- Alert rule configuration and screenshot.
- Short README explaining how to reproduce the monitoring setup.

**Expected Outcome:** The deployed Online Food Ordering application is monitored through Prometheus, visualized in Grafana, and protected by a latency alert rule.

### Q2 Marking Scheme

| Component | Marks |
|---|---:|
| Spring Boot Actuator and Prometheus metrics | 6 |
| Prometheus scrape configuration and target verification | 6 |
| Three PromQL queries and interpretation | 8 |
| Grafana data source and dashboard panels | 15 |
| Alert rule configuration and demonstration | 10 |
| Documentation and evidence | 5 |
| **Total** | **50** |

---

## Examiner Notes

1. Students may use `kube-prometheus-stack` or manually deployed Prometheus and Grafana.
2. Prometheus must be able to reach the Spring Boot metrics endpoint through a Kubernetes Service or another documented in-cluster target.
3. Micrometer metric names and labels may vary with application versions and configuration. Accept equivalent working PromQL queries when students document the metrics exposed by their application.
4. Pod readiness metrics may require kube-state-metrics. If it is not available in the examination cluster, assess the application metrics panels and allow students to document the missing cluster-level exporter.
5. HPA is not required in this Set B paper.
6. Use the cluster's default StorageClass for PVC provisioning where available. If dynamic provisioning is unavailable, assess the PVC manifest and documented storage limitation fairly.
7. Award marks for working, verifiable configurations rather than the mere presence of YAML files.


---

# Implementation & Verification Guide (Submission)

- **Student Name:** Jitesh
- **University Registration Number:** `202401100400103`
- **Forked Repository:** https://github.com/Jiteshhh001/SSED-ESE-Set-B
- **Pull Request URL:** https://github.com/atindeRR/SSED-ESE-Set-B/pull/80

## 1. Repository Structure & Deliverables

- `backend/Dockerfile` & `backend/.dockerignore` — Multi-stage Maven (`maven:3.9-eclipse-temurin-17`) + JRE (`eclipse-temurin:17-jre-alpine`) build.
- `backend/src/main/resources/application.properties` — Configured with `management.metrics.distribution.percentiles-histogram.http.server.requests=true` to expose `http_server_requests_seconds_bucket` histograms, `management.endpoint.health.show-details=always` to report MySQL health, plus environment-variable-driven MySQL datasource configuration.
- `backend/src/main/java/edu/lab/food/MenuController.java` — Added optional `delayMs` query parameter on `/api/menu` for controlled latency alert testing.
- `frontend/Dockerfile` & `frontend/.dockerignore` — Multi-stage Node 20 (`node:20-alpine`) Angular production build + Nginx (`nginx:1.27-alpine`) runtime.
- `docker-compose.yml` — Local multi-container compose file for MySQL, backend, and frontend.
- `k8s/` — Kubernetes manifests:
  - `00-namespace.yaml` (`food-ordering` namespace)
  - `01-configmap.yaml` (`food-config` with `DB_HOST`, `DB_PORT`, `MYSQL_DATABASE`, `SERVER_PORT`, `SPRING_DATASOURCE_URL`)
  - `02-secret.yaml` (`mysql-secret` with MySQL credentials)
  - `03-database-pvc.yaml` (`mysql-pvc`, 1Gi `ReadWriteOnce`)
  - `04-database.yaml` (`mysql` Deployment with `strategy: Recreate` and `mysqladmin ping` probes + ClusterIP Service)
  - `05-backend.yaml` (`backend` Deployment + ClusterIP Service, CPU/memory requests & limits, `/health` liveness & readiness probes, Kubernetes DNS `mysql.food-ordering.svc.cluster.local`)
  - `06-frontend.yaml` (`frontend` Deployment with HTTP probes and CPU/memory requests & limits + NodePort Service on `30080`)
  - `07-ingress.yaml` (`food-ingress` Nginx Ingress)
- `k8s/monitoring/` — `prometheus.yaml` and `grafana.yaml` in the `monitoring` namespace (with declarative Grafana provisioning ConfigMaps for the Prometheus datasource, dashboard, and alert rule so `kubectl apply -f k8s/monitoring/` reproduces the full monitoring stack automatically).
- `prometheus/prometheus.yml` — Scrapes `backend.food-ordering.svc.cluster.local:8080` at `/actuator/prometheus`.
- `grafana/food-ordering-dashboard.json` — Exported **Food Ordering Application Performance** dashboard.
- `grafana/alert-rule.json` — Exported **High 95th Percentile HTTP Latency** alert rule.
- `screenshots/` — Evidence screenshots for frontend, Prometheus targets, PromQL queries, Grafana dashboard, and firing alert rule.

---

## 2. Q1 — Build, Deploy, and Verify

### Build, Tag & Push Images (Docker Hub & Minikube)

```bash
docker build -t jiteshhh001/food-backend:1.0.0 ./backend
docker build -t jiteshhh001/food-frontend:1.0.0 ./frontend
docker push jiteshhh001/food-backend:1.0.0
docker push jiteshhh001/food-frontend:1.0.0
```

- **Backend Docker Hub Image:** `jiteshhh001/food-backend:1.0.0` — https://hub.docker.com/r/jiteshhh001/food-backend
- **Frontend Docker Hub Image:** `jiteshhh001/food-frontend:1.0.0` — https://hub.docker.com/r/jiteshhh001/food-frontend

### Deploy Kubernetes Manifests

```bash
kubectl apply -f k8s/
kubectl get pods,svc,pvc,ingress -n food-ordering
```

Observed output:
- `pod/backend-...` `1/1 Running`
- `pod/frontend-...` `1/1 Running`
- `pod/mysql-...` `1/1 Running`
- `pvc/mysql-pvc` `Bound` (`1Gi`, `standard` StorageClass)
- `service/backend` `ClusterIP 8080/TCP`
- `service/mysql` `ClusterIP 3306/TCP`
- `service/frontend` `NodePort 80:30080/TCP`
- `ingress.networking.k8s.io/food-ingress` `192.168.49.2`

### Access & Test Application

```bash
kubectl port-forward -n food-ordering svc/frontend 8081:80
```

- **Frontend URL (port-forward):** `http://localhost:8081/`
- **Frontend URL (NodePort):** `http://<minikube-ip>:30080/`
- **Menu API:** `GET http://localhost:8081/api/menu`
- **Order API:** `POST http://localhost:8081/api/orders`
- **Backend Health:** `GET /health`
- **Prometheus Metrics:** `GET http://localhost:8081/actuator/prometheus`

---

## 3. Q2 — Monitoring, PromQL, Grafana Dashboard & Alerting

### Deploy Prometheus & Grafana

```bash
kubectl apply -f k8s/monitoring/prometheus.yaml
kubectl apply -f k8s/monitoring/grafana.yaml
kubectl port-forward -n monitoring svc/prometheus 9090:9090
kubectl port-forward -n monitoring svc/grafana 3000:3000
```

- **Prometheus URL:** `http://localhost:9090` (NodePort `30090`)
- **Grafana URL:** `http://localhost:3000` (NodePort `30300`, credentials `admin` / `admin`)

### PromQL Queries & Interpretation

1. **HTTP Request Rate:**
   ```promql
   sum(rate(http_server_requests_seconds_count[5m]))
   ```
   Computes the total per-second HTTP request rate across all backend endpoints over a 5-minute sliding window. Observed under test traffic: `~0.353 req/s`.

2. **95th Percentile HTTP Response Latency:**
   ```promql
   histogram_quantile(
     0.95,
     sum by (le) (
       rate(http_server_requests_seconds_bucket[5m])
     )
   )
   ```
   Aggregates Micrometer histogram buckets across all labels except `le` and estimates the 95th percentile latency in seconds. Observed under controlled delay load (`delayMs=1500`): `~1.761 s`.

3. **HTTP 5xx Response Rate:**
   ```promql
   sum(rate(http_server_requests_seconds_count{status=~"5.."}[5m]))
   ```
   Measures the per-second rate of server-side HTTP 5xx errors. Returns empty/no data when 0 server errors have occurred.

### Grafana Dashboard (`Food Ordering Application Performance`)

Auto-provisioned via `k8s/monitoring/grafana.yaml` (`uid: prometheus` datasource) and exported in `grafana/food-ordering-dashboard.json` with 4 panels:
1. **HTTP Request Rate Over Time** (`reqps`)
2. **95th Percentile HTTP Response Latency** (`s`, threshold line at `1s`)
3. **HTTP 5xx Response Rate** (`sum(rate(http_server_requests_seconds_count{status=~"5.."}[5m])) or vector(0)` so healthy zero-error baselines plot cleanly at `0 req/s`)
4. **Backend Pod Availability (Prometheus Target Up)** (`up{job="food-ordering-spring"}`, `1 = UP`, `0 = DOWN`; `kube-state-metrics` is not deployed in this lightweight Minikube setup)

### Grafana Alert Rule (`High 95th Percentile HTTP Latency`)

Auto-provisioned via `k8s/monitoring/grafana.yaml` and exported in `grafana/alert-rule.json`:
- **Condition:** `histogram_quantile(0.95, sum by (le) (rate(http_server_requests_seconds_bucket[5m]))) > 1` **AND** `sum(rate(http_server_requests_seconds_count[5m])) > 0.05`
- **Duration (`for`):** `2m` (2 consecutive minutes), evaluation interval `1m`
- **False-Alert Prevention:** The minimum-traffic condition (`> 0.05 req/s`) combined with `noDataState: OK` ensures that idle periods (or `NaN` histogram quantiles when there are no requests) do not trigger false alerts.
- **Controlled Verification:** Sent sustained requests to `/api/menu?delayMs=1500`, raising p95 latency to `~1.71s–1.76s` and transitioning the alert from `Pending` to `Firing`.

---

## 4. Screenshots, Verification Report & Submission PDF

- Complete PDF submission report (with embedded screenshots & command outputs): [docs/SSED_ESE_SetB_Submission_Report.pdf](docs/SSED_ESE_SetB_Submission_Report.pdf)
- Full verbatim verification outputs and rubric evidence: [docs/VERIFICATION_REPORT.md](docs/VERIFICATION_REPORT.md)
- [01 - Frontend Menu & Demo Order](screenshots/01-frontend-menu-order.png)
- [02 - Prometheus Targets UP](screenshots/02-prometheus-targets.png)
- [03 - Prometheus PromQL p95 Latency (Query 2)](screenshots/03-prometheus-promql-p95.png)
- [04 - Grafana Dashboard](screenshots/04-grafana-dashboard.png)
- [05 - Grafana Alert Firing](screenshots/05-grafana-alert-firing.png)
- [06 - Spring Boot /actuator/prometheus Metrics](screenshots/06-actuator-prometheus.png)
- [07 - Prometheus PromQL HTTP Request Rate (Query 1)](screenshots/07-prometheus-promql-req-rate.png)
- [08 - Prometheus PromQL HTTP 5xx Rate (Query 3)](screenshots/08-prometheus-promql-5xx-rate.png)
