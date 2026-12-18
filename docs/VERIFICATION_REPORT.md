# Verification Report — Online Food Ordering System (SET B)

This document records the verbatim command outputs, configuration verification, PromQL results, dashboard details, and alert firing evidence for **Q1** and **Q2**.

---

## 1. Docker Images (Q1 Part A)

Multi-stage builds with `.dockerignore` exclusions were implemented in `backend/Dockerfile` and `frontend/Dockerfile`:

| Image | Tag | Size | Build Stages |
|---|---|---|---|
| `food-backend` | `1.0.0` | `319MB` | `maven:3.9-eclipse-temurin-17` → `eclipse-temurin:17-jre-alpine` |
| `food-frontend` | `1.0.0` | `73.9MB` | `node:20-alpine` → `nginx:1.27-alpine` |

Local `docker-compose.yml` syntax was validated with `docker compose config -q`.

---

## 2. Kubernetes Deployment Verification (Q1 Part B)

```text
$ kubectl get pods,svc,pvc,ingress,configmap,secret -n food-ordering
NAME                            READY   STATUS    RESTARTS        AGE
pod/backend-6b68f87c5b-z7h9x    1/1     Running   0               10m
pod/frontend-55db4f4f4f-c7zmk   1/1     Running   0               10m
pod/mysql-55954b98bf-sln58      1/1     Running   2 (6m56s ago)   10m

NAME               TYPE        CLUSTER-IP     EXTERNAL-IP   PORT(S)        AGE
service/backend    ClusterIP   10.100.8.47    <none>        8080/TCP       52m
service/frontend   NodePort    10.102.4.83    <none>        80:30080/TCP   52m
service/mysql      ClusterIP   10.104.8.148   <none>        3306/TCP       52m

NAME                              STATUS   VOLUME                                     CAPACITY   ACCESS MODES   STORAGECLASS   VOLUMEATTRIBUTESCLASS   AGE
persistentvolumeclaim/mysql-pvc   Bound    pvc-cbeb6bd4-4c86-4d15-b639-b8af9dbc33e5   1Gi        RWO            standard       <unset>                 52m

NAME                                     CLASS   HOSTS   ADDRESS        PORTS   AGE
ingress.networking.k8s.io/food-ingress   nginx   *       192.168.49.2   80      52m

NAME                         DATA   AGE
configmap/food-config        5      52m
configmap/kube-root-ca.crt   1      52m

NAME                  TYPE     DATA   AGE
secret/mysql-secret   Opaque   3      52m
```

### Connectivity, Database & Health Checks

- **Backend `/health`:** `{"status":"ok"}`
- **Backend `/actuator/health` (with `show-details=always`):**
  ```json
  {
    "status": "UP",
    "components": {
      "db": {
        "status": "UP",
        "details": {
          "database": "MySQL",
          "validationQuery": "isValid()"
        }
      },
      "livenessState": { "status": "UP" },
      "readinessState": { "status": "UP" }
    },
    "groups": ["liveness", "readiness"]
  }
  ```
- **Backend → MySQL DNS (`mysql.food-ordering.svc.cluster.local:3306`):** `open` (Database `food` present)
- **Menu Retrieval (`GET /api/menu` via Frontend Nginx & Ingress):**
  ```json
  [{"name":"Margherita Pizza","price":249,"id":1},{"name":"Veg Burger","price":129,"id":2},{"name":"Pasta Alfredo","price":199,"id":3}]
  ```
- **Demo Order Submission (`POST /api/orders`):**
  ```json
  {"orderId":"FOOD-1797583778980","items":[{"id":2,"name":"Veg Burger","price":129}],"message":"Demo order received"}
  ```
- **Browser UI Confirmation:** `Demo order received — FOOD-1797582303960` (see `screenshots/01-frontend-menu-order.png`).

---

## 3. Monitoring Stack Verification (Q2)

```text
$ kubectl get pods,svc,configmap -n monitoring
NAME                              READY   STATUS    RESTARTS   AGE
pod/grafana-577b594fb6-lsfsl      1/1     Running   0          10m
pod/prometheus-647d6f746c-7mh8r   1/1     Running   0          51m

NAME                 TYPE       CLUSTER-IP       EXTERNAL-IP   PORT(S)          AGE
service/grafana      NodePort   10.97.53.73      <none>        3000:30300/TCP   51m
service/prometheus   NodePort   10.103.147.114   <none>        9090:30090/TCP   51m

NAME                                         DATA   AGE
configmap/grafana-dashboards-json            1      10m
configmap/grafana-provisioning-alerting      1      10m
configmap/grafana-provisioning-dashboards    1      10m
configmap/grafana-provisioning-datasources   1      10m
configmap/kube-root-ca.crt                   1      51m
configmap/prometheus-config                  1      51m
```

### Spring Boot `/actuator/prometheus` Metrics

With `management.metrics.distribution.percentiles-histogram.http.server.requests=true` configured in `application.properties`, `/actuator/prometheus` exposes `http_server_requests_seconds_count`, `http_server_requests_seconds_sum`, and `http_server_requests_seconds_bucket` (verified in `screenshots/06-actuator-prometheus.png`).

### Prometheus Scrape Target

- **Job:** `food-ordering-spring`
- **Target:** `http://backend.food-ordering.svc.cluster.local:8080/actuator/prometheus`
- **Health:** `up` (`1/1 up`, verified in `screenshots/02-prometheus-targets.png`)

### PromQL Queries & Observed Results

1. **HTTP Request Rate** (`screenshots/07-prometheus-promql-req-rate.png`)
   ```promql
   sum(rate(http_server_requests_seconds_count[5m]))
   ```
   Observed output: `0.2596473007206967` req/s (and `0.3148629055276605` req/s during load burst).

2. **95th Percentile HTTP Response Latency** (`screenshots/03-prometheus-promql-p95.png`)
   ```promql
   histogram_quantile(
     0.95,
     sum by (le) (
       rate(http_server_requests_seconds_bucket[5m])
     )
   )
   ```
   Observed output under controlled delay traffic (`/api/menu?delayMs=1500`): `1.7619279806749664` s (and `1.7074931503540751` s during burst).

3. **HTTP 5xx Response Rate** (`screenshots/08-prometheus-promql-5xx-rate.png`)
   ```promql
   sum(rate(http_server_requests_seconds_count{status=~"5.."}[5m]))
   ```
   Observed output: `Empty query result` (0 server errors occurred).

### Declarative Grafana Dashboard & Alert Rule

- **Dashboard:** `Food Ordering Application Performance` (auto-provisioned via `grafana-dashboards-json` ConfigMap and exported in `grafana/food-ordering-dashboard.json`, screenshot `screenshots/04-grafana-dashboard.png`).
- **Alert Rule:** `High 95th Percentile HTTP Latency` (auto-provisioned via `grafana-provisioning-alerting` ConfigMap and exported in `grafana/alert-rule.json`, screenshot `screenshots/05-grafana-alert-firing.png`).
  - Condition: `$A > 1 && $B > 0.05` (p95 latency > 1s AND request rate > 0.05 req/s), `for: 2m`, `noDataState: OK`, `execErrState: OK`.
  - Verified transition: `Normal` → `Pending` → `Firing`.
