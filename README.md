# DVWA Deployment on Kubernetes – DevSecOps Security Lab

## 1. Project Overview

This project demonstrates the deployment of **Damn Vulnerable Web Application (DVWA)** on a local Kubernetes cluster using Minikube.

The objective is to deploy a vulnerable web application, configure its database, and demonstrate three common web application security vulnerabilities in an isolated environment.

### Project Objectives

- Set up a local Kubernetes cluster using Minikube.
- Deploy DVWA using Kubernetes Deployments and Services.
- Deploy MariaDB as the backend database.
- Configure application-to-database communication.
- Demonstrate three web application attack surfaces.
- Monitor application health using Kubernetes commands.
- Document vulnerabilities and their security mitigations.

## 2. Technology Stack

| Technology | Purpose |
|---|---|
| Windows 10 | Host operating system |
| Docker Desktop | Container runtime |
| Minikube 1.39.0 | Local Kubernetes cluster |
| kubectl | Kubernetes management |
| Kubernetes | Container orchestration |
| DVWA | Vulnerable web application |
| MariaDB 10 | Backend database |
| PowerShell | Command-line interface |
| Browser | Application and security testing |

## 3. Architecture

```text
                  Windows 10
                      |
                 Docker Desktop
                      |
                  Minikube
                      |
             Kubernetes Cluster
                      |
                Namespace
                 dvwa-lab
                      |
             -------------------
             |                 |
         DVWA Pod          MariaDB Pod
             |                 |
        DVWA Service       DB Service
        ClusterIP          ClusterIP
             |                 |
             -------------------
                      |
                Database
                  dvwa
                      |
               Local Browser
               localhost:8080
```

### Application Flow

1. User accesses DVWA through a web browser.
2. Kubernetes port-forward exposes the DVWA Service locally.
3. DVWA connects to MariaDB using the internal Kubernetes DNS name `db`.
4. MariaDB stores application data.
5. Security testing is performed through the DVWA interface.

## 4. Environment Configuration

### Host Configuration

- OS: Windows 10 Home Single Language 22H2
- Minikube version: 1.39.0
- Driver: Docker
- CPU allocation: 2 CPUs
- Memory allocation: 1800 MB

### Start Minikube

```powershell
minikube start --driver=docker --cpus=2 --memory=1800
```

Verify the cluster:

```powershell
minikube status
kubectl get nodes
kubectl get pods -A
```

Expected node status:

```text
NAME       STATUS   ROLES
minikube   Ready    control-plane
```

**Resource consideration:** Docker Desktop initially reported 1963 MB available memory. An allocation of 4096 MB exceeded available memory, while 1536 MB was below Minikube's minimum of 1800 MB. The cluster was therefore configured with 1800 MB.

## 5. Project Directory Structure

```text
dvwa-kubernetes/
│
├── k8s/
│   ├── namespace.yaml
│   ├── database.yaml
│   └── dvwa.yaml
│
├── screenshots/
│   ├── 01-minikube-cluster.png
│   ├── 02-kubernetes-pods.png
│   ├── 03-dvwa-login.png
│   ├── 04-database-setup.png
│   ├── 05-sql-injection.png
│   ├── 06-reflected-xss.png
│   ├── 07-command-injection.png
│   └── 08-kubernetes-logs.png
│
└── README.md
```

## 6. Kubernetes Deployment

### Step 1: Create Namespace

File: `k8s/namespace.yaml`

```yaml
apiVersion: v1
kind: Namespace
metadata:
  name: dvwa-lab
```

Apply:

```powershell
kubectl apply -f k8s/namespace.yaml
```

Verify:

```powershell
kubectl get namespaces
```

### Step 2: Create Database Secret

```powershell
kubectl create secret generic dvwa-db-credentials `
  --namespace=dvwa-lab `
  --from-literal=MYSQL_ROOT_PASSWORD=labroot123 `
  --from-literal=MYSQL_DATABASE=dvwa `
  --from-literal=MYSQL_USER=dvwa `
  --from-literal=MYSQL_PASSWORD=labpass123 `
  --from-literal=DB_SERVER=db `
  --from-literal=DB_DATABASE=dvwa `
  --from-literal=DB_USER=dvwa `
  --from-literal=DB_PASSWORD=labpass123
```

Verify:

```powershell
kubectl get secrets -n dvwa-lab
```

Note: These credentials are disposable laboratory credentials. Do not use them in production.

### Step 3: Deploy MariaDB

File: `k8s/database.yaml`

```yaml
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: mariadb-pvc
  namespace: dvwa-lab
spec:
  accessModes:
    - ReadWriteOnce
  resources:
    requests:
      storage: 1Gi

---
apiVersion: v1
kind: Service
metadata:
  name: db
  namespace: dvwa-lab
spec:
  selector:
    app: mariadb
  ports:
    - port: 3306
      targetPort: 3306

---
apiVersion: apps/v1
kind: Deployment
metadata:
  name: mariadb
  namespace: dvwa-lab
spec:
  replicas: 1
  selector:
    matchLabels:
      app: mariadb
  template:
    metadata:
      labels:
        app: mariadb
    spec:
      containers:
        - name: mariadb
          image: mariadb:10
          ports:
            - containerPort: 3306
          envFrom:
            - secretRef:
                name: dvwa-db-credentials
          volumeMounts:
            - name: database-storage
              mountPath: /var/lib/mysql
          readinessProbe:
            exec:
              command:
                - sh
                - -c
                - 'mysqladmin ping -h 127.0.0.1 -uroot -p"$MYSQL_ROOT_PASSWORD"'
            initialDelaySeconds: 15
            periodSeconds: 10
      volumes:
        - name: database-storage
          persistentVolumeClaim:
            claimName: mariadb-pvc
```

Apply:

```powershell
kubectl apply -f k8s/database.yaml
```

### Step 4: Deploy DVWA

File: `k8s/dvwa.yaml`

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: dvwa
  namespace: dvwa-lab
spec:
  replicas: 1
  selector:
    matchLabels:
      app: dvwa
  template:
    metadata:
      labels:
        app: dvwa
    spec:
      containers:
        - name: dvwa
          image: ghcr.io/digininja/dvwa:latest
          ports:
            - containerPort: 80

          env:
            - name: DB_SERVER
              value: db

            - name: DB_PORT
              value: "3306"

            - name: DB_DATABASE
              value: dvwa

            - name: DB_USER
              value: dvwa

            - name: DEFAULT_SECURITY_LEVEL
              value: low

          envFrom:
            - secretRef:
                name: dvwa-db-credentials

          readinessProbe:
            httpGet:
              path: /
              port: 80
            initialDelaySeconds: 20
            periodSeconds: 10

---
apiVersion: v1
kind: Service
metadata:
  name: dvwa-service
  namespace: dvwa-lab
spec:
  type: ClusterIP
  selector:
    app: dvwa
  ports:
    - port: 80
      targetPort: 80
```

Apply:

```powershell
kubectl apply -f k8s/dvwa.yaml
```

## 7. Verify Kubernetes Deployment

Check deployments:

```powershell
kubectl get deployments -n dvwa-lab
```

Check pods:

```powershell
kubectl get pods -n dvwa-lab
```

Check services:

```powershell
kubectl get services -n dvwa-lab
```

Check persistent volume claim:

```powershell
kubectl get pvc -n dvwa-lab
```

Expected final state:

```text
NAME                       READY   STATUS
dvwa-xxxxxxxxxx            1/1     Running
mariadb-xxxxxxxxxx         1/1     Running
```

Both pods should be ready before proceeding.

## 8. Access DVWA Application

Expose the application locally using port-forwarding.

```powershell
kubectl port-forward --address 127.0.0.1 svc/dvwa-service 8080:80 -n dvwa-lab
```

Access:

http://localhost:8080

Default credentials:

```text
Username: admin
Password: password
```

Navigate to:

**Setup / Reset DB → Create / Reset Database**

Initialize the database before starting security demonstrations.

## 9. Security Demonstrations

All demonstrations are performed against the locally deployed DVWA application with its security level configured to Low.

### Attack 1: SQL Injection

**Objective:** Demonstrate how improper SQL query handling can allow manipulation of database queries.

Steps:

1. Log in to DVWA.
2. Open SQL Injection.
3. Enter a normal user ID:

```text
1
```

4. Submit and observe the result.
5. Enter this laboratory test payload:

```sql
1' OR '1'='1' #
```

6. Submit and compare the results.

**Expected observation:**

- Normal input returns a specific user record.
- The injected condition can return additional user records.
- The database query is vulnerable to input manipulation.

**Security impact:**

Unauthorized database information disclosure.

**Recommended mitigation:**

- Use prepared statements.
- Use parameterized SQL queries.
- Validate user input.
- Apply least-privilege database permissions.

Screenshot:

`screenshots/05-sql-injection.png`

### Attack 2: Cross-Site Scripting (Reflected XSS)

**Objective:** Demonstrate JavaScript execution through untrusted user input.

Steps:

1. Open XSS (Reflected).
2. Locate the name input field.
3. Enter:

```html
<script>alert('XSS Demonstration')</script>
```

4. Click Submit.

**Expected observation:**

A browser JavaScript alert displays:

```text
XSS Demonstration
```

**Security impact:**

Untrusted input is interpreted as executable JavaScript in the browser.

**Recommended mitigation:**

- Context-aware output encoding.
- Input validation.
- Appropriate Content Security Policy.
- Safe handling of user-generated content.

Screenshot:

`screenshots/06-reflected-xss.png`

### Attack 3: OS Command Injection

**Objective:** Demonstrate how improper input handling can allow additional operating-system commands to execute.

Steps:

1. Open Command Injection.
2. Enter a normal test value:

```text
127.0.0.1
```

3. Observe the ping result.
4. Enter this harmless laboratory test payload:

```text
127.0.0.1 && whoami
```

5. Submit and inspect the output.

**Expected observation:**

The application may display the ping result followed by the web server process identity, commonly:

```text
www-data
```

**Security impact:**

Untrusted user input can influence operating-system command execution.

**Recommended mitigation:**

- Avoid shell command execution where possible.
- Use safe system APIs.
- Validate input using strict allowlists.
- Run application processes with least privilege.

Screenshot:

`screenshots/07-command-injection.png`

## 10. Kubernetes Monitoring and Troubleshooting

### Application Logs

```powershell
kubectl logs deployment/dvwa -n dvwa-lab
```

### Database Logs

```powershell
kubectl logs deployment/mariadb -n dvwa-lab
```

### Pod Details

```powershell
kubectl describe pods -n dvwa-lab
```

### Deployment Status

```powershell
kubectl rollout status deployment/dvwa -n dvwa-lab
```

### Kubernetes Events

```powershell
kubectl get events -n dvwa-lab --sort-by=.metadata.creationTimestamp
```

### Database Connectivity

```powershell
kubectl exec deployment/mariadb -n dvwa-lab -- mariadb -u dvwa -plabpass123 dvwa -e "SELECT 1"
```

### Database Tables

```powershell
kubectl exec deployment/mariadb -n dvwa-lab -- mariadb -u dvwa -plabpass123 dvwa -e "SHOW TABLES"
```

## 11. Troubleshooting and Issues Encountered

### Issue 1: Docker Memory Limitation

Error:

```text
Docker Desktop has only 1963MB memory
but you specified 4096MB
```

Resolution:

Reduced Minikube memory allocation to 1800 MB.

```powershell
minikube start --driver=docker --cpus=2 --memory=1800
```

### Issue 2: Namespace Not Found

Error:

```text
namespaces "dvwa-lab" not found
```

Cause:

The Secret was created before the namespace.

Resolution:

```powershell
kubectl create namespace dvwa-lab
```

Then create the Secret.

### Issue 3: MariaDB Authentication Error

Error:

```text
ERROR 1045 (28000):
Access denied for user 'dvwa'@'localhost'
```

Cause:

The MariaDB client was prompted for a password that was not supplied.

Resolution:

Use the password directly in the lab command:

```powershell
kubectl exec deployment/mariadb -n dvwa-lab -- mariadb -u dvwa -plabpass123 dvwa -e "SELECT 1"
```

### Issue 4: Empty Database Tables

Observation:

The database connection succeeded, but SHOW TABLES returned an empty result.

Cause:

The DVWA database schema had not yet been initialized.

Resolution:

Access the DVWA Setup / Reset DB page and initialize the database.

### Issue 5: PHP mysqli Port Type Error

Error:

```text
mysqli_connect():
Argument #5 ($port) must be of type ?int, string given
```

Cause:

Kubernetes automatically injects Service environment variables. The Service named `db` creates a variable called `DB_PORT` containing a value similar to:

```text
tcp://10.x.x.x:3306
```

DVWA expects a numeric database port.

Resolution:

Explicitly define DB_PORT in the DVWA container environment:

```yaml
- name: DB_PORT
  value: "3306"
```

Verify:

```powershell
kubectl exec deployment/dvwa -n dvwa-lab -- printenv DB_PORT
```

Expected:

```text
3306
```

## 12. Security Findings

| Attack surface | Finding | Mitigation |
|---|---|---|
| SQL Injection | Database query manipulation | Prepared statements |
| Reflected XSS | JavaScript execution through untrusted input | Output encoding |
| Command Injection | OS command execution through input | Safe APIs and allowlists |

This project demonstrates why secure coding practices are important even when applications are containerized and orchestrated using Kubernetes.

Kubernetes deployment does not automatically eliminate application-level vulnerabilities.

## 13. Cleanup

After completing the demonstrations, remove the laboratory resources:

```powershell
kubectl delete namespace dvwa-lab
```

Stop Minikube:

```powershell
minikube stop
```

Verify:

```powershell
minikube status
```

## 14. Project Deliverables

| Deliverable | Status |
|---|---|
| Minikube cluster setup | Completed |
| Kubernetes namespace | Completed |
| MariaDB deployment | Running, verified |
| DVWA deployment | Troubleshooting |
| Database initialization | Pending verification |
| SQL Injection demonstration | Pending |
| Reflected XSS demonstration | Pending |
| Command Injection demonstration | Pending |
| Screenshots and GitHub documentation | Pending |

## 15. Conclusion

This project demonstrates the deployment of an intentionally vulnerable web application in a local Kubernetes environment.

It combines container orchestration, database configuration, Kubernetes networking, application troubleshooting, and web application security testing.

The three attack demonstrations highlight common security weaknesses and their corresponding mitigation strategies.

**Important Security Notice:** DVWA is intentionally vulnerable software. This environment must remain isolated and accessible only locally. Never expose it to public networks or deploy it in a production environment.

---

**Project:** DVWA Deployment on Kubernetes – DevSecOps Security Lab  
**Platform:** Windows 10 + Docker Desktop + Minikube  
**Application:** Damn Vulnerable Web Application (DVWA)  
**Purpose:** Kubernetes deployment and authorized application security testing