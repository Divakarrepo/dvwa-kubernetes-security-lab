# DVWA Kubernetes Security Lab

A hands-on Kubernetes security project demonstrating the deployment of **Damn Vulnerable Web Application (DVWA)** on a local Kubernetes cluster using Minikube and Docker Desktop.

This project explores common web application vulnerabilities, including **SQL Injection, Reflected Cross-Site Scripting (XSS), and OS Command Injection**, in an isolated and controlled lab environment.

---

## Project Overview

The objective of this project is to understand how vulnerable web applications can be deployed on Kubernetes and how common web application attacks can be demonstrated in a controlled environment.

The project uses Kubernetes Deployments, Services, PersistentVolumeClaims, Secrets, and containerized applications to build a local security testing environment.

### Objectives

- Deploy DVWA on a local Kubernetes cluster.
- Deploy MariaDB as the application database.
- Configure Kubernetes Secrets for database credentials.
- Configure Kubernetes Deployments and Services.
- Demonstrate common web application vulnerabilities.
- Monitor application and database workloads.
- Understand security risks and their mitigation techniques.
- Document the complete deployment and testing process.

---

## Technologies Used

| Technology | Purpose |
|---|---|
| Windows 10 | Host operating system |
| Docker Desktop | Container runtime |
| Minikube | Local Kubernetes cluster |
| Kubernetes | Container orchestration |
| kubectl | Kubernetes command-line tool |
| DVWA | Vulnerable web application |
| MariaDB | Database |
| YAML | Kubernetes configuration |
| PowerShell | Command execution |
| Git & GitHub | Version control and project documentation |

---

## Architecture

```text
                 Windows 10
                     |
               Docker Desktop
                     |
                  Minikube
                     |
              Kubernetes Cluster
                     |
               Namespace:
                 dvwa-lab
                     |
          +----------+----------+
          |                     |
          |                     |
    DVWA Deployment       MariaDB Deployment
          |                     |
          |                     |
    DVWA Container        MariaDB Container
          |                     |
          |                PersistentVolume
          |                     |
    DVWA Service          MariaDB Service
          |
     Port Forwarding
          |
     localhost:8080
          |
      Web Browser
          |
         DVWA
          |
    Security Testing
          |
    +-----+------+ 
    |     |      |
   SQLi   XSS   Command
                Injection
```

---

## Project Directory Structure

```text
dvwa-kubernetes-security-lab/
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
├── .gitignore
└── README.md
```

---

## System Requirements

- Windows 10 or later
- Docker Desktop
- Minikube
- kubectl
- Git
- Internet connection for downloading container images

### Verify installed tools

```powershell
docker --version
minikube version
kubectl version --client
git --version
```

---

# Deployment Guide

## Step 1: Start Docker Desktop

Start Docker Desktop and ensure the Docker engine is running.

Verify Docker:

```powershell
docker ps
```

## Step 2: Start Minikube

Start the local Kubernetes cluster using the Docker driver.

```powershell
minikube start --driver=docker --cpus=2 --memory=1800
```

Verify the cluster:

```powershell
minikube status
```

Check Kubernetes nodes:

```powershell
kubectl get nodes
```

Expected result: The Minikube node should show `Ready`.

## Step 3: Create Kubernetes Namespace

Navigate to the project directory:

```powershell
cd dvwa-kubernetes-security-lab
```

Apply the namespace configuration:

```powershell
kubectl apply -f k8s/namespace.yaml
```

Verify:

```powershell
kubectl get namespaces
```

The project uses the namespace:

```text
dvwa-lab
```

## Step 4: Configure Database Credentials

The application uses a Kubernetes Secret to store database credentials.

Create the Secret in the `dvwa-lab` namespace using your own disposable lab credentials:

```powershell
kubectl create secret generic dvwa-db-credentials `
  --namespace=dvwa-lab `
  --from-literal=MYSQL_ROOT_PASSWORD=<YOUR_ROOT_PASSWORD> `
  --from-literal=MYSQL_DATABASE=dvwa `
  --from-literal=MYSQL_USER=dvwa `
  --from-literal=MYSQL_PASSWORD=<YOUR_DB_PASSWORD> `
  --from-literal=DB_SERVER=db `
  --from-literal=DB_DATABASE=dvwa `
  --from-literal=DB_USER=dvwa `
  --from-literal=DB_PASSWORD=<YOUR_DB_PASSWORD>
```

Replace the placeholders with your own lab credentials.

**Security note:** Never commit actual passwords, tokens, or private credentials to GitHub.

## Step 5: Deploy MariaDB

Apply the database manifest:

```powershell
kubectl apply -f k8s/database.yaml
```

The MariaDB deployment includes:

- MariaDB container image.
- Kubernetes Deployment.
- Database Service.
- PersistentVolumeClaim.
- Environment variables from Kubernetes Secret.
- Readiness probe.

Verify the database pod:

```powershell
kubectl get pods -n dvwa-lab
```

Check database logs:

```powershell
kubectl logs deployment/mariadb -n dvwa-lab
```

## Step 6: Deploy DVWA

Apply the DVWA manifest:

```powershell
kubectl apply -f k8s/dvwa.yaml
```

The DVWA deployment includes:

- DVWA container image.
- Kubernetes Deployment.
- ClusterIP Service.
- Container port 80.
- Database connection configuration.
- Kubernetes Secret integration.
- HTTP readiness probe.

**Important:** The DVWA configuration explicitly sets `DB_PORT` to `3306` to prevent Kubernetes Service environment-variable injection from overriding the application's expected numeric database port.

Verify:

```powershell
kubectl get pods -n dvwa-lab
```

Check the application deployment:

```powershell
kubectl rollout status deployment/dvwa -n dvwa-lab
```

Check the database deployment:

```powershell
kubectl rollout status deployment/mariadb -n dvwa-lab
```

## Step 7: Access DVWA

Expose the application locally using port forwarding:

```powershell
kubectl port-forward --address 127.0.0.1 svc/dvwa-service 8080:80 -n dvwa-lab
```

Keep this PowerShell window running.

Open the application:

```text
http://localhost:8080
```

Default DVWA login credentials:

| Field | Value |
|---|---|
| Username | admin |
| Password | password |

These are default application credentials. Use them only inside the isolated lab and change or disable them outside the lab context.

## Step 8: Initialize the Database

After logging in:

1. Open **DVWA Setup**.
2. Locate the database setup section.
3. Select **Create / Reset Database**.
4. Confirm that the database setup completes successfully.

Verify the database tables:

```powershell
kubectl exec deployment/mariadb -n dvwa-lab -- mariadb -u dvwa -p dvwa -e "SHOW TABLES"
```

Enter the database password when prompted.

---

# Security Testing

The following demonstrations use DVWA's intentionally vulnerable modules in a local, isolated environment.

Set the DVWA security level to **Low** for the demonstrations, if required by the module.

## 1. SQL Injection

### Description

SQL Injection occurs when an application incorporates untrusted input into SQL queries without appropriate parameterization.

An attacker may manipulate the query logic to access or modify database information.

### Testing Procedure

1. Log in to DVWA.
2. Open the SQL Injection module.
3. Enter a normal input:

```text
1
```

4. Observe the result.
5. Test the following demonstration payload:

```sql
1' OR '1'='1' #
```

6. Compare the results with the normal input.

### Expected Observation

The vulnerable query may return multiple database records instead of the record associated with the original input.

### Security Impact

- Unauthorized data access.
- Database information disclosure.
- Authentication bypass in vulnerable implementations.
- Potential data modification or deletion.

### Mitigation

- Use prepared statements and parameterized queries.
- Validate user input.
- Apply least-privilege database permissions.
- Avoid dynamically constructing SQL queries using untrusted input.
- Handle database errors securely.

---

## 2. Reflected Cross-Site Scripting (XSS)

### Description

Reflected XSS occurs when an application returns user-controlled input in an HTTP response without appropriate output encoding.

This can allow browser-side script execution.

### Testing Procedure

1. Open the Reflected XSS module.
2. Enter a normal text value.
3. Submit the input.
4. Test the following demonstration payload:

```html
<script>alert('XSS Demonstration')</script>
```

5. Observe the browser response.

### Expected Observation

If the application is vulnerable, the browser displays a JavaScript alert box.

### Security Impact

- Unauthorized script execution in a victim's browser.
- Session-related risks.
- Content manipulation.
- Phishing and malicious redirection risks.

### Mitigation

- Apply context-aware output encoding.
- Validate and sanitize input where appropriate.
- Use secure templating practices.
- Implement a suitable Content Security Policy (CSP).
- Set appropriate cookie security attributes.

---

## 3. OS Command Injection

### Description

OS Command Injection occurs when an application passes untrusted input to operating-system commands without safe handling.

This may allow unintended commands to execute with the privileges of the application process.

### Testing Procedure

1. Open the Command Injection module.
2. Enter a normal IP address:

```text
127.0.0.1
```

3. Submit the input and observe the response.
4. Test the following controlled demonstration payload:

```text
127.0.0.1 && whoami
```

5. Observe the application output.

### Expected Observation

If vulnerable, the application may display the ping output and the operating-system identity of the web application process.

### Security Impact

- Unauthorized command execution.
- Information disclosure.
- Application compromise.
- Potential access to other resources available to the application process.

### Mitigation

- Avoid executing shell commands using user input.
- Prefer safe language APIs.
- Use strict allowlists for accepted input.
- Apply least-privilege permissions.
- Isolate application workloads.
- Monitor application processes and logs.

---

# Kubernetes Monitoring and Troubleshooting

Use the following commands to monitor the application.

### Check Pods

```powershell
kubectl get pods -n dvwa-lab
```

### Check Deployments

```powershell
kubectl get deployments -n dvwa-lab
```

### Check Services

```powershell
kubectl get services -n dvwa-lab
```

### Check Persistent Volume Claims

```powershell
kubectl get pvc -n dvwa-lab
```

### View DVWA Logs

```powershell
kubectl logs deployment/dvwa -n dvwa-lab
```

### View MariaDB Logs

```powershell
kubectl logs deployment/mariadb -n dvwa-lab
```

### Describe Pods

```powershell
kubectl describe pods -n dvwa-lab
```

### Check Kubernetes Events

```powershell
kubectl get events -n dvwa-lab --sort-by=.metadata.creationTimestamp
```

### Verify Database Port

```powershell
kubectl exec deployment/dvwa -n dvwa-lab -- printenv DB_PORT
```

Expected output:

```text
3306
```

---

# Troubleshooting

| Issue | Possible Cause | Resolution |
|---|---|---|
| Minikube fails to start | Insufficient available memory | Check Docker Desktop resources and reduce cluster resource allocation |
| Pod stuck in Pending | PVC or resource allocation issue | Check `kubectl describe pod` |
| ImagePullBackOff | Image download or registry issue | Check image name and internet connectivity |
| DVWA cannot connect to database | Incorrect database configuration | Verify database pod, Service, credentials and port |
| Database authentication failed | Incorrect credentials | Verify Kubernetes Secret values |
| DVWA database setup fails | Database not ready or configuration issue | Check MariaDB logs and retry database setup |
| Port forwarding fails | Service or port-forward process issue | Verify Service name and pod status |
| DVWA returns PHP database errors | Incorrect database port configuration | Verify `DB_PORT=3306` |

---

# Security Findings

The project demonstrates how common web application vulnerabilities can affect an application deployed inside a containerized environment.

| Vulnerability | Main Risk | Recommended Mitigation |
|---|---|---|
| SQL Injection | Unauthorized database access | Prepared statements |
| Reflected XSS | Browser-side script execution | Output encoding and CSP |
| OS Command Injection | Unintended OS command execution | Avoid shell execution and use allowlists |

**Important:** Kubernetes deployment does not automatically make an application secure. Application-level security, container security, network policies, access control, and secrets management must also be considered.

---

# Security Best Practices

The following improvements are recommended for a production-ready environment:

- Use secure application code and patched container images.
- Avoid deploying intentionally vulnerable applications in production.
- Use Kubernetes RBAC with least privilege.
- Protect Kubernetes Secrets and restrict access to them.
- Use NetworkPolicies to limit unnecessary pod communication.
- Run containers with non-root privileges where supported.
- Scan container images for known vulnerabilities.
- Enable appropriate application and cluster monitoring.
- Use TLS for application communication.
- Keep Kubernetes and container images updated.

---

# Cleanup

After completing the lab, stop the application and remove the Kubernetes resources.

Delete the project namespace:

```powershell
kubectl delete namespace dvwa-lab
```

Stop Minikube:

```powershell
minikube stop
```

To delete the local Minikube cluster entirely:

```powershell
minikube delete
```

**Warning:** Deleting the namespace removes its Kubernetes resources, including the database PVC and its associated lab data.

---

# Screenshots

Add your actual project screenshots to the `screenshots/` directory.

| Screenshot | Description |
|---|---|
| 01-minikube-cluster.png | Minikube cluster running |
| 02-kubernetes-pods.png | DVWA and MariaDB pods running |
| 03-dvwa-login.png | DVWA login page |
| 04-database-setup.png | Successful database initialization |
| 05-sql-injection.png | SQL Injection demonstration |
| 06-reflected-xss.png | Reflected XSS demonstration |
| 07-command-injection.png | OS Command Injection demonstration |
| 08-kubernetes-logs.png | Application and database logs |

### Project Evidence

### 1. Minikube Cluster
![Minikube Cluster](./screenshots/01-minikube-cluster.png)

### 2. Kubernetes Pods
![Kubernetes Pods](./screenshots/02-kubernetes-pods.png)

### 3. DVWA Login
![DVWA Login](./screenshots/03-dvwa-login.png)

### 4. Database Setup
![Database Setup](./screenshots/04-database-setup.png)

### 5. SQL Injection Demonstration
![SQL Injection](./screenshots/05-sql-injection.png)

### 6. Reflected XSS Demonstration
![Reflected XSS](./screenshots/06-reflected-xss.png)

### 7. OS Command Injection Demonstration
![Command Injection](./screenshots/07-command-injection.png)

### 8. Kubernetes Logs
![Kubernetes Logs](./screenshots/08-kubernetes-logs.png)

# Learning Outcomes

Through this project, I gained practical experience in:

- Setting up a local Kubernetes cluster using Minikube.
- Managing containerized applications using Kubernetes.
- Creating and managing Kubernetes Deployments and Services.
- Using Kubernetes Secrets for application configuration.
- Configuring PersistentVolumeClaims for database storage.
- Troubleshooting application-to-database connectivity.
- Monitoring Kubernetes workloads and application logs.
- Understanding common web application vulnerabilities.
- Demonstrating SQL Injection, Reflected XSS, and OS Command Injection in a controlled lab.
- Understanding security mitigations and application hardening practices.

---

# Future Enhancements

- Implement Kubernetes NetworkPolicies.
- Add container image vulnerability scanning.
- Integrate Trivy into a CI/CD pipeline.
- Add Prometheus and Grafana monitoring.
- Implement Kubernetes RBAC security controls.
- Add automated deployment using GitHub Actions.
- Perform Kubernetes security configuration reviews.

---

# Disclaimer

This project is intended strictly for educational purposes and authorized security testing.

DVWA is intentionally vulnerable. It must only be deployed in an isolated local lab environment.

Do not expose this application to the public internet, deploy it in production, or test these techniques against systems without explicit authorization.

The demonstrations in this repository are intended for learning, security awareness, and understanding vulnerability mitigation.

---

## Author

**Divakar**

GitHub: [Divakarrepo](https://github.com/Divakarrepo)

Project: DVWA Kubernetes Security Lab

**Skills Demonstrated:** Kubernetes | Docker | Minikube | Linux Fundamentals | Application Security | SQL Injection | XSS | Command Injection | Git | GitHub