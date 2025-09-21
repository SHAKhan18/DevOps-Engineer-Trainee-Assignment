# DevOps-Engineer-Trainee-Assignment

---

Dockerfile (multi-stage, Node.js example)

Place as Dockerfile at repo root. If Wisecow is not Node, change build steps accordingly.

# Stage 1: build
FROM node:18-alpine AS build
WORKDIR /app
# copy package files first to leverage cache
COPY package*.json ./
RUN npm ci --production=false
COPY . .
# build step (if project has a build)
RUN if [ -f package.json ] && grep -q "\"build\"" package.json; then npm run build || true; fi

# Stage 2: runtime
FROM node:18-alpine AS runtime
WORKDIR /app
ENV NODE_ENV=production
# Copy only needed artifacts
COPY --from=build /app/package*.json ./
COPY --from=build /app/node_modules ./node_modules
COPY --from=build /app ./
# Expose default port (adjust if the app uses another)
EXPOSE 3000
# Start command — adjust if your start script is different
CMD ["node", "server.js"]

Notes:

If the app uses npm start, replace CMD accordingly. If it's Python, use a Python Dockerfile instead.

Ensure server.js exists or alter to app entrypoint.



---

Kubernetes manifests

Create folder k8s/ and add these files.

k8s/namespace.yaml

apiVersion: v1
kind: Namespace
metadata:
  name: wisecow

k8s/deployment.yaml

apiVersion: apps/v1
kind: Deployment
metadata:
  name: wisecow
  namespace: wisecow
  labels:
    app: wisecow
spec:
  replicas: 2
  selector:
    matchLabels:
      app: wisecow
  template:
    metadata:
      labels:
        app: wisecow
    spec:
      containers:
        - name: wisecow
          image: ghcr.io/<YOUR-ORG>/wisecow:latest
          imagePullPolicy: IfNotPresent
          ports:
            - containerPort: 3000
          readinessProbe:
            httpGet:
              path: /health
              port: 3000
            initialDelaySeconds: 5
            periodSeconds: 10
          livenessProbe:
            httpGet:
              path: /health
              port: 3000
            initialDelaySeconds: 10
            periodSeconds: 20
          resources:
            limits:
              cpu: "500m"
              memory: "512Mi"
            requests:
              cpu: "100m"
              memory: "128Mi"

k8s/service.yaml

apiVersion: v1
kind: Service
metadata:
  name: wisecow
  namespace: wisecow
spec:
  selector:
    app: wisecow
  ports:
    - port: 80
      targetPort: 3000
      protocol: TCP
      name: http
  type: ClusterIP

k8s/ingress-tls.yaml (example using an Ingress controller)

apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: wisecow-ingress
  namespace: wisecow
  annotations:
    kubernetes.io/ingress.class: "nginx"
    cert-manager.io/cluster-issuer: "letsencrypt-prod" # if using cert-manager
spec:
  tls:
    - hosts:
        - wisecow.example.com
      secretName: wisecow-tls
  rules:
    - host: wisecow.example.com
      http:
        paths:
          - path: /
            pathType: Prefix
            backend:
              service:
                name: wisecow
                port:
                  number: 80

k8s/tls-secret-example.yaml (if you want to provide your own TLS secret)

apiVersion: v1
kind: Secret
metadata:
  name: wisecow-tls
  namespace: wisecow
type: kubernetes.io/tls
data:
  tls.crt: <BASE64_CERT>
  tls.key: <BASE64_KEY>

Notes:

For real TLS, prefer cert-manager + ACME (Let's Encrypt) when deploying public clusters.

Set host to your domain (e.g., wisecow.example.com).

Update image ghcr.io/<YOUR-ORG>/wisecow:latest to match your registry and repo.



---

GitHub Actions workflow

Place in .github/workflows/ci-cd.yaml.

name: CI/CD - Build & Deploy

on:
  push:
    branches: [ main, master ]
  pull_request:
    branches: [ main, master ]

env:
  IMAGE: ${{ secrets.REGISTRY }}/wisecow

jobs:
  build-and-push:
    runs-on: ubuntu-latest
    steps:
      - name: Checkout
        uses: actions/checkout@v4

      - name: Set up QEMU
        uses: docker/setup-qemu-action@v2

      - name: Set up Docker Buildx
        uses: docker/setup-buildx-action@v2

      - name: Login to registry
        uses: docker/login-action@v2
        with:
          registry: ${{ secrets.REGISTRY_HOST }}
          username: ${{ secrets.REGISTRY_USERNAME }}
          password: ${{ secrets.REGISTRY_PASSWORD }}

      - name: Build and push image
        uses: docker/build-push-action@v4
        with:
          context: .
          push: true
          tags: ${{ secrets.REGISTRY }},${{ secrets.REGISTRY }}:latest

      - name: Upload image info
        uses: actions/upload-artifact@v4
        with:
          name: image-info
          path: |
            ./ # optional - just for traceability

  deploy:
    needs: build-and-push
    runs-on: ubuntu-latest
    if: github.ref == 'refs/heads/main' || github.ref == 'refs/heads/master'
    steps:
      - name: Checkout
        uses: actions/checkout@v4

      - name: Setup kubectl
        uses: azure/setup-kubectl@v3
        with:
          version: 'v1.30.0'

      - name: Setup Kustomize (optional)
        uses: imranismail/setup-kustomize@v1

      - name: Configure KUBECONFIG
        run: |
          mkdir -p ~/.kube
          echo "${{ secrets.KUBECONFIG }}" > ~/.kube/config
          chmod 600 ~/.kube/config

      - name: Replace image in manifests and apply
        run: |
          # Update the image in the deployment manifest before applying
          sed -i "s|ghcr.io/<YOUR-ORG>/wisecow:latest|${{ secrets.REGISTRY }}:latest|g" k8s/deployment.yaml
          kubectl apply -f k8s/namespace.yaml
          kubectl apply -f k8s/service.yaml
          kubectl apply -f k8s/deployment.yaml
          kubectl apply -f k8s/ingress-tls.yaml

Secrets you must set in your GitHub repo Settings → Secrets:

REGISTRY (e.g., ghcr.io/yourorg/wisecow or docker.io/yourorg/wisecow)

REGISTRY_HOST (e.g., ghcr.io or docker.io)

REGISTRY_USERNAME

REGISTRY_PASSWORD (or PAT for GHCR)

KUBECONFIG (base64 or raw kubeconfig content for the cluster where you deploy)


Important security note: use a service account with limited permissions for CI CD when possible.


---

PS2 — Scripts

1) system_health_monitor.sh (Bash)

tools/system_health_monitor.sh — run as cron or from CI; logs to /var/log/system_health_monitor.log or stdout.

#!/usr/bin/env bash
# system_health_monitor.sh
# Usage: ./system_health_monitor.sh
LOGFILE="/var/log/system_health_monitor.log"
THRESH_CPU=80
THRESH_MEM=80
THRESH_DISK=85
THRESH_PROCS=300

timestamp() { date '+%Y-%m-%d %H:%M:%S'; }

echo "$(timestamp) - Starting system health check" | tee -a "$LOGFILE"

# CPU usage (overall, percent)
CPU_IDLE=$(grep 'cpu ' /proc/stat | awk '{usage=($2+$4)*100/($2+$3+$4); print usage}')
CPU_USAGE=$(printf "%.0f" "$CPU_IDLE") # integer approx

# Alternative CPU measurement (1-min load vs cores)
CPU_PERCENT=$(top -bn1 | grep "Cpu(s)" | awk '{print 100 - $8}')
CPU_PERCENT_INT=$(printf "%.0f" "$CPU_PERCENT")

# Memory usage percent
MEM_AVAILABLE=$(free -m | awk '/Mem:/ {print $7}')
MEM_TOTAL=$(free -m | awk '/Mem:/ {print $2}')
MEM_USED_PERCENT=$(awk -v a=$MEM_AVAILABLE -v b=$MEM_TOTAL 'BEGIN {printf "%.0f", (1 - a/b) * 100}')

# Disk usage (root partition)
DISK_USED_PERCENT=$(df -h / | awk 'NR==2 {gsub("%","",$5); print $5}')

# Running processes count
PROC_COUNT=$(ps aux --no-heading | wc -l)

# Compose alerts
ALERTS=()

if [ "$CPU_PERCENT_INT" -ge "$THRESH_CPU" ]; then
  ALERTS+=("CPU usage high: ${CPU_PERCENT_INT}%")
fi

if [ "$MEM_USED_PERCENT" -ge "$THRESH_MEM" ]; then
  ALERTS+=("Memory usage high: ${MEM_USED_PERCENT}%")
fi

if [ "$DISK_USED_PERCENT" -ge "$THRESH_DISK" ]; then
  ALERTS+=("Disk usage high: ${DISK_USED_PERCENT}%")
fi

if [ "$PROC_COUNT" -ge "$THRESH_PROCS" ]; then
  ALERTS+=("Process count high: ${PROC_COUNT}")
fi

# Output results
echo "$(timestamp) - CPU: ${CPU_PERCENT_INT}%, MemUsed: ${MEM_USED_PERCENT}%, DiskUsed: ${DISK_USED_PERCENT}%, Procs: ${PROC_COUNT}" | tee -a "$LOGFILE"

if [ ${#ALERTS[@]} -gt 0 ]; then
  echo "$(timestamp) - ALERTS:" | tee -a "$LOGFILE"
  for a in "${ALERTS[@]}"; do
    echo "$(timestamp) - ${a}" | tee -a "$LOGFILE"
  done
  # Optional: integrate with notifier (email, slack, pagerduty) here
else
  echo "$(timestamp) - All metrics within thresholds." | tee -a "$LOGFILE"
fi

Make executable: chmod +x tools/system_health_monitor.sh. Run via cron or systemd timer.


---

2) app_health_checker.py (Python)

tools/app_health_checker.py — checks multiple endpoints and returns JSON summary or non-zero exit on failure (good for CI).

#!/usr/bin/env python3
# app_health_checker.py
import requests
import sys
import json
from datetime import datetime

TARGETS = [
    {"name": "root", "url": "http://localhost:3000/"},
    {"name": "health", "url": "http://localhost:3000/health"}
]
TIMEOUT = 5
EXPECTED_CODES = [200, 302]

def check(target):
    try:
        r = requests.get(target["url"], timeout=TIMEOUT)
        return {"name": target["name"], "url": target["url"], "status_code": r.status_code, "ok": r.status_code in EXPECTED_CODES}
    except Exception as e:
        return {"name": target["name"], "url": target["url"], "status_code": None, "ok": False, "error": str(e)}

def main():
    results = []
    all_ok = True
    for t in TARGETS:
        res = check(t)
        results.append(res)
        if not res.get("ok", False):
            all_ok = False

    summary = {"timestamp": datetime.utcnow().isoformat() + "Z", "results": results}
    print(json.dumps(summary, indent=2))
    # exit non-zero on any failing check (useful for probes)
    sys.exit(0 if all_ok else 2)

if __name__ == "__main__":
    main()

Usage: python3 tools/app_health_checker.py. For Kubernetes you can use readiness/liveness HTTP probes; this script is handy for external monitoring/checks.


---

PS3 — Simple KubeArmor policy (zero-trust example)

Place as k8s/kubearmor-policy.yaml. Requires KubeArmor installed.

apiVersion: security.kubearmor.com/v1
kind: KubeArmorPolicy
metadata:
  name: wisecow-zerotrust
  namespace: wisecow
spec:
  severity: low
  message: "Default deny exec, allow only necessary network and file activities"
  selector:
    matchLabels:
      app: wisecow
  file:
    matchPaths:
      - path: /usr/bin/*
        readOnly: false
        action: Audit
  network:
    matchProtocols:
      - protocol: tcp
        direction: outbound
        action: Allow
    matchPaths:
      - path: "dstport=80, dstport=443"
        action: Allow
  process:
    matchPaths:
      - path: /usr/bin/node
        action: Allow
      - path: /bin/sh
        action: Audit
    defaultAction: Block

Notes:

This is a small example. For a true zero-trust policy, enumerate all allowed syscalls, files, network endpoints, etc.

To test violations, attempt a blocked operation and check KubeArmor logs/UI.



---

Quick deployment checklist (what to run / set)

1. Build image locally to test:

docker build -t yourorg/wisecow:local .

docker run -p 3000:3000 yourorg/wisecow:local — ensure app runs and /health responds.



2. Push to your registry (or let GitHub Actions handle it). Example:

docker tag yourorg/wisecow:local ghcr.io/yourorg/wisecow:latest

docker push ghcr.io/yourorg/wisecow:latest



3. Create Kubernetes objects:

kubectl apply -f k8s/namespace.yaml

kubectl apply -f k8s/service.yaml

kubectl apply -f k8s/deployment.yaml

kubectl apply -f k8s/ingress-tls.yaml

If using tls secret: apply k8s/tls-secret-example.yaml (with proper base64 values) or configure cert-manager.



4. GitHub Actions:

Add repository secrets (REGISTRY, REGISTRY_HOST, REGISTRY_USERNAME, REGISTRY_PASSWORD, KUBECONFIG).

Push to main to trigger workflow.



5. KubeArmor (optional):

Install KubeArmor in cluster (follow docs).

kubectl apply -f k8s/kubearmor-policy.yaml

Cause a blocked action and capture screenshot of KubeArmor logs/UI.
