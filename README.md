# Lecture 5: Docker & Kubernetes Demo — Solution

> DevOps for Cyber-Physical Systems | University of Bern

A Task Manager app demonstrating Docker containerization and Kubernetes orchestration.

## Architecture

**Docker Compose:**
```mermaid
flowchart LR
    subgraph Docker Network
        Web[🌐 Flask App\n:5000]
        Redis[(🔴 Redis\n:6379)]
        Postgres[(🐘 PostgreSQL\n:5432)]
        Adminer[🔧 Adminer\n:8080]
    end

    User([👤 User]) --> Web
    Web <--> Redis
    Web <--> Postgres
    Adminer --> Postgres
```

**Kubernetes:**
```mermaid
flowchart TB
    subgraph Kubernetes Cluster
        subgraph Deployment: lecture5-web
            Pod1[Pod: web-xxx1\nFlask:5000]
            Pod2[Pod: web-xxx2\nFlask:5000]
            Pod3[Pod: web-xxx3\nFlask:5000]
        end

        subgraph Deployment: postgres
            PodDB[Pod: postgres-xxx\nPostgreSQL:5432]
        end

        subgraph Deployment: redis
            PodRedis[Pod: redis-xxx\nRedis:6379]
        end

        LB[LoadBalancer Service\nlecture5-web-service\n:80]
        SvcDB[ClusterIP Service\ndb:5432]
        SvcRedis[ClusterIP Service\nredis:6379]

        LB --> Pod1
        LB --> Pod2
        LB --> Pod3

        Pod1 --> SvcDB
        Pod2 --> SvcDB
        Pod3 --> SvcDB

        Pod1 --> SvcRedis
        Pod2 --> SvcRedis
        Pod3 --> SvcRedis

        SvcDB --> PodDB
        SvcRedis --> PodRedis
    end

    User([👤 User]) --> LB
```

## Project Structure

```
lecture5-dockerk8s-demo/
├── app.py                 # Flask application
├── Dockerfile             # Build instructions (python:3.11-slim)
├── Dockerfile-alpine      # Alpine variant (Task 1b)
├── docker-compose.yml     # Multi-service setup (with Adminer)
├── k8s-backend.yaml       # K8s: PostgreSQL + Redis
├── k8s-web.yaml           # K8s: Web app deployment
├── test_load_balancing.py  # Load balancing test
├── templates/
│   └── index.html         # Web UI
├── assets/                # Logo images
└── screenshots/           # Solution screenshots
```

---

# Aufgabe 1: Modify the Docker Setup

## (a) Add Adminer Service

Added `adminer` service to `docker-compose.yml`:

```yaml
adminer:
    image: adminer:latest
    container_name: lecture5-adminer
    ports:
      - "8080:8080"
    environment:
      - ADMINER_DEFAULT_SERVER=db
      - ADMINER_DESIGN=nette
    depends_on:
      db:
        condition: service_healthy
    networks:
      - app-network
    restart: unless-stopped
```

**Testing:**

```bash
docker compose up -d
```

```
 Container lecture5-redis Creating
 Container lecture5-db Creating
 Container lecture5-redis Created
 Container lecture5-db Created
 Container lecture5-adminer Creating
 Container lecture5-web Creating
 Container lecture5-web Created
 Container lecture5-adminer Created
 Container lecture5-redis Starting
 Container lecture5-db Starting
 Container lecture5-db Started
 Container lecture5-db Waiting
 Container lecture5-redis Started
 Container lecture5-db Healthy
 Container lecture5-adminer Starting
 Container lecture5-web Starting
 Container lecture5-adminer Started
 Container lecture5-web Started
```

All 4 services running:

```
NAME               IMAGE                        STATUS                    PORTS
lecture5-adminer   adminer:latest               Up About a minute         0.0.0.0:8080->8080/tcp
lecture5-db        postgres:15-alpine           Up About a minute         0.0.0.0:5432->5432/tcp
lecture5-redis     redis:7-alpine               Up About a minute         0.0.0.0:6379->6379/tcp
lecture5-web       lecture5-dockerk8s-demo-web   Up About a minute         0.0.0.0:5000->5000/tcp
```

**Flask App at http://localhost:5000:**

![Flask App](screenshots/docker-flask-app.png)

**Adminer at http://localhost:8080 — tasks table view:**

![Adminer Tasks Table](screenshots/adminer-tasks-table.png)

Login credentials used: System=PostgreSQL, Server=db, Username=taskuser, Password=taskpass, Database=taskdb

## (b) Change the Base Image

Created `Dockerfile-alpine` using `python:3.11-alpine` instead of `python:3.11-slim`.

**Changes needed for Alpine:**
- Alpine uses `apk` instead of `apt-get` for package management
- Need to install `libpq` for PostgreSQL runtime support
- Need build dependencies (`postgresql-dev`, `gcc`, `python3-dev`, `musl-dev`) to compile `psycopg2`
- Used multi-stage approach: install build deps, pip install, then remove build deps to keep image small

```dockerfile
FROM python:3.11-alpine
WORKDIR /app

# Install runtime dependencies
RUN apk add --no-cache libpq

# Install build dependencies, build, then remove them
COPY requirements.txt .
RUN apk add --no-cache --virtual .build-deps \
    postgresql-dev gcc python3-dev musl-dev && \
    pip install --no-cache-dir -r requirements.txt && \
    apk del .build-deps

COPY app.py .
COPY templates/ templates/
COPY assets/ assets/
EXPOSE 5000
CMD ["python", "app.py"]
```

**Image size comparison:**

```
REPOSITORY              TAG      SIZE
lecture5-webapp          slim     231MB
lecture5-webapp          alpine   128MB
```

**Size difference: Alpine is 103MB smaller (44% reduction).** Alpine achieves this by using musl libc instead of glibc and a minimal base filesystem. The only build issue was needing to install C compilation tools for `psycopg2`, which we remove after building.

---

# Aufgabe 2: Docker Operations

## (a) Image Tagging and Registry

```bash
# Build with version tag
docker build -t merabro/lecture5-webapp:v1.1 .

# Login and push to Docker Hub
docker login
docker push merabro/lecture5-webapp:v1.1
```

Docker Hub username: `merabro`

Image available at: `merabro/lecture5-webapp:v1.1`

## (b) Container Inspection

**`docker compose logs web`** — Shows application logs from the web container:

```
lecture5-web  | Database initialized successfully!
lecture5-web  |  * Serving Flask app 'app'
lecture5-web  |  * Debug mode: on
lecture5-web  | WARNING: This is a development server. Do not use it in a production deployment.
lecture5-web  |  * Running on all addresses (0.0.0.0)
lecture5-web  |  * Running on http://127.0.0.1:5000
lecture5-web  |  * Running on http://172.18.0.5:5000
lecture5-web  | Press CTRL+C to quit
lecture5-web  |  * Restarting with stat
lecture5-web  |  * Debugger is active!
lecture5-web  |  * Debugger PIN: 120-385-580
```

This shows the Flask development server starting up, confirming the database was initialized and the app is listening on port 5000. The internal Docker IP is 172.18.0.5.

**`docker inspect lecture5-web`** — Shows detailed container metadata including:
- Network configuration (IP: 172.18.0.5, Gateway: 172.18.0.1, on `lecture5-network`)
- DNS aliases: `lecture5-web`, `web`
- Container image, environment variables, volume mounts, port mappings, and restart policy

**`docker stats`** — Shows live resource usage per container:

```
CONTAINER ID   NAME               CPU %     MEM USAGE / LIMIT     MEM %
4f94cf9d943c   lecture5-web       0.62%     71.2MiB / 15.23GiB    0.46%
93037ab80b09   lecture5-adminer   0.03%     12.48MiB / 15.23GiB   0.08%
7a48c2f88d1d   lecture5-db        0.00%     38.27MiB / 15.23GiB   0.25%
3ffef9863bc2   lecture5-redis     0.88%     12.01MiB / 15.23GiB   0.08%
```

This shows real-time CPU and memory consumption. The web app uses the most memory (~71MB for Python/Flask), PostgreSQL uses ~38MB, while Redis and Adminer are lightweight at ~12MB each.

---

# Aufgabe 3: Deploy to Kubernetes

## (a) Deploy the Application

```bash
# Start Minikube
minikube start
```

```
minikube v1.37.0 on Microsoft Windows 11 Home
Using the docker driver based on existing profile
Starting "minikube" primary control-plane node in "minikube" cluster
Preparing Kubernetes v1.34.0 on Docker 28.4.0 ...
Verifying Kubernetes components...
Enabled addons: storage-provisioner, dashboard, default-storageclass
Done! kubectl is now configured to use "minikube" cluster
```

```bash
# Deploy backend
kubectl apply -f k8s-backend.yaml
```

```
persistentvolumeclaim/postgres-pvc created
deployment.apps/postgres created
service/db created
deployment.apps/redis created
service/redis created
```

```bash
# Deploy web app
kubectl apply -f k8s-web.yaml
```

```
deployment.apps/lecture5-web created
service/lecture5-web-service created
```

```bash
kubectl get deployments
```

```
NAME           READY   UP-TO-DATE   AVAILABLE   AGE
lecture5-web   3/3     3            3           3d18h
postgres       1/1     1            1           3d18h
redis          1/1     1            1           3d18h
```

```bash
kubectl get services
```

```
NAME                   TYPE           CLUSTER-IP       EXTERNAL-IP   PORT(S)        AGE
db                     ClusterIP      10.98.232.99     <none>        5432/TCP       3d18h
kubernetes             ClusterIP      10.96.0.1        <none>        443/TCP        3d18h
lecture5-web-service   LoadBalancer   10.108.35.192    <pending>     80:30750/TCP   3d18h
redis                  ClusterIP      10.105.194.182   <none>        6379/TCP       3d18h
```

```bash
# Access the app via Minikube tunnel
minikube service lecture5-web-service
```

```
|-----------|----------------------|-------------|--------------------------|
| NAMESPACE |         NAME         | TARGET PORT |           URL            |
|-----------|----------------------|-------------|--------------------------|
| default   | lecture5-web-service |             | http://127.0.0.1:64593   |
|-----------|----------------------|-------------|--------------------------|
Starting tunnel for service lecture5-web-service.
Opening service default/lecture5-web-service in default browser...
```

**App running in Kubernetes:**

![K8s App](screenshots/k8s-app-running.png)

**All pods running:**

```
NAME                            READY   STATUS    RESTARTS      AGE
lecture5-web-5785ccf7db-24zpl   1/1     Running   0             54s
lecture5-web-5785ccf7db-2r9pn   1/1     Running   0             57s
lecture5-web-5785ccf7db-45xpp   1/1     Running   0             57s
lecture5-web-5785ccf7db-qc5tv   1/1     Running   0             57s
lecture5-web-5785ccf7db-zkz7p   1/1     Running   0             55s
postgres-5695fbfd64-c9lq7       1/1     Running   2 (19m ago)   3d19h
redis-57566c54f6-j5xtj          1/1     Running   2 (19m ago)   3d19h
```

## (b) Scale and Test Load Balancing

```bash
# Scale to 5 replicas
kubectl scale deployment lecture5-web --replicas=5
```

```
deployment.apps/lecture5-web scaled
```

```bash
# Run load balancing test
python test_load_balancing.py
```

```
Testing load balancing across pods...
Service URL: http://127.0.0.1:64593/info
Making 20 requests...

Request  1: Served by lecture5-web-5785ccf7db-2r9pn
Request  2: Served by lecture5-web-5785ccf7db-2r9pn
Request  3: Served by lecture5-web-5785ccf7db-45xpp
Request  4: Served by lecture5-web-5785ccf7db-qc5tv
Request  5: Served by lecture5-web-5785ccf7db-zkz7p
Request  6: Served by lecture5-web-5785ccf7db-zkz7p
Request  7: Served by lecture5-web-5785ccf7db-2r9pn
Request  8: Served by lecture5-web-5785ccf7db-2r9pn
Request  9: Served by lecture5-web-5785ccf7db-24zpl
Request 10: Served by lecture5-web-5785ccf7db-24zpl
Request 11: Served by lecture5-web-5785ccf7db-24zpl
Request 12: Served by lecture5-web-5785ccf7db-2r9pn
Request 13: Served by lecture5-web-5785ccf7db-zkz7p
Request 14: Served by lecture5-web-5785ccf7db-qc5tv
Request 15: Served by lecture5-web-5785ccf7db-45xpp
Request 16: Served by lecture5-web-5785ccf7db-qc5tv
Request 17: Served by lecture5-web-5785ccf7db-zkz7p
Request 18: Served by lecture5-web-5785ccf7db-zkz7p
Request 19: Served by lecture5-web-5785ccf7db-24zpl
Request 20: Served by lecture5-web-5785ccf7db-zkz7p

============================================================
LOAD BALANCING RESULTS
============================================================

Total successful requests: 20
Number of unique pods serving requests: 5

lecture5-web-5785ccf7db-zkz7p:  6 requests ( 30.0%) ######
lecture5-web-5785ccf7db-2r9pn:  5 requests ( 25.0%) #####
lecture5-web-5785ccf7db-24zpl:  4 requests ( 20.0%) ####
lecture5-web-5785ccf7db-qc5tv:  3 requests ( 15.0%) ###
lecture5-web-5785ccf7db-45xpp:  2 requests ( 10.0%) ##

============================================================
SUCCESS: Load balancing is working!
Traffic distributed across 5 pods
============================================================
```

**How does Kubernetes distribute traffic?**

Kubernetes uses a Service object (of type LoadBalancer) as a virtual endpoint in front of the pods. When a request arrives at the Service, `kube-proxy` uses iptables rules with random probability-based routing to forward the request to one of the healthy backend pods. This is a round-robin-like distribution — not perfectly even, but statistically balanced over many requests, as our test shows traffic spread across all 5 pods.

## (c) Self-Healing

**Before deletion — 5 pods running:**

```
NAME                            READY   STATUS    RESTARTS      AGE
lecture5-web-5785ccf7db-24zpl   1/1     Running   0             54s
lecture5-web-5785ccf7db-2r9pn   1/1     Running   0             57s
lecture5-web-5785ccf7db-45xpp   1/1     Running   0             57s
lecture5-web-5785ccf7db-qc5tv   1/1     Running   0             57s
lecture5-web-5785ccf7db-zkz7p   1/1     Running   0             55s
postgres-5695fbfd64-c9lq7       1/1     Running   2 (19m ago)   3d19h
redis-57566c54f6-j5xtj          1/1     Running   2 (19m ago)   3d19h
```

```bash
# Delete a pod
kubectl delete pod lecture5-web-5785ccf7db-zkz7p
```

**During/after deletion — pod `zkz7p` replaced by `tfvzh` automatically:**

```
NAME                            READY   STATUS    RESTARTS      AGE
lecture5-web-5785ccf7db-24zpl   1/1     Running   0             90s
lecture5-web-5785ccf7db-2r9pn   1/1     Running   0             93s
lecture5-web-5785ccf7db-45xpp   1/1     Running   0             93s
lecture5-web-5785ccf7db-qc5tv   1/1     Running   0             93s
lecture5-web-5785ccf7db-tfvzh   1/1     Running   0             22s   <-- NEW
postgres-5695fbfd64-c9lq7       1/1     Running   2 (20m ago)   3d19h
redis-57566c54f6-j5xtj          1/1     Running   2 (20m ago)   3d19h
```

Pod `zkz7p` was deleted and Kubernetes immediately created `tfvzh` to maintain the desired 5 replicas. The new pod was ready within seconds.

**Why is self-healing important?**

Self-healing ensures high availability by automatically replacing failed pods without human intervention. In production, containers can crash due to memory leaks, bugs, or hardware failures — Kubernetes detects this via health checks and immediately restarts or replaces the failed pod, maintaining the desired replica count. This means the application stays available 24/7 without an operator having to manually monitor and restart services.

---

## Cleanup

```bash
# Delete K8s resources
kubectl delete -f k8s-web.yaml
kubectl delete -f k8s-backend.yaml

# Stop Minikube
minikube stop

# Stop Docker Compose
docker compose down
```

---

**University of Bern | DevOps for Cyber-Physical Systems**
