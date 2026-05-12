# Important information for Deadline 4


:bangbang:&nbsp;&nbsp;**This chapter should be completed by Deadline 4** *(see course information at [Lovelace](http://lovelace.oulu.fi))*

---
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Chapter summary</strong>
</summary>

<bloquote>
In this chapter, the students&nbsp;<strong>are going to make the API available for others to use. To that end, they are going to write documentation and deploy the API in a network infrastucture to make it available for others to sue</strong>

<h3>SECTION GOALS: </h3>
<ul>
<li>Write API documentation</li>
<li>Deploy an API in an infrastucture (either Docker or server)</li>
</ul>

</details>

---
<details>
<summary>
:heavy_check_mark:&nbsp;&nbsp;&nbsp;&nbsp; <strong>Chapter evaluation (max 19 points)</strong>
</summary>

<bloquote>
You can get a maximum of 19 points after completing this section. More detailed evaluation is provided in the evaluation sheet in Lovelace.
</bloquote>

</details>

---

# RESTful API documentation

## API Documentation

<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
<p>Use any of the tools presented in Exercise 3 to document the API. 

For all resources you must cover:
<ul>
<li>The possible HTTP methods exposed by this resource</li>
<li>The headers in the request and responses</li>
<li>The media type utilized (in the response Content-Type header). If you are utilizing your own media-type you must describe it in the section Own media type implementation.</li>
<li>The format of the HTTP request body (just for PUT/POST), providing a clear example. If necessary, comment the example.</li>
<li>The format of the HTTP response body, providing a clear example. If necessary, comment the example.</li>
<li>The error conditions, status code and format of the error response, providing a clear example.</li>
<li><em>If you are using an hypermedia type you must provide the profile utilized, including:</em> 
<ul>
<li>Link relations. Include methods and format of the requests if they are defined in the media type. Use as much as possible IANA defined relations.</li>
<li>Semantic descriptors. If you utilize a descriptor used in some other profile (e.g. <a href="http://schema.org/docs/schemas.html">schema.org</a>) provide the link. </li>
<li>If you are extending other profiles, do not forget to link to the extended profile.</li></ul></li>
</ul>

</bloquote>

</details>

---


https://app.swaggerhub.com/apis/universityofoulu-bc7/pwp-probot-api/1.0.0


---

# Web API deployment

**NOTE: This section might have some changes along the course, please stay tunned to possible modifications. They will be discussed in Discord / Lovelace**


## Deployment architecture
### Overview
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
You must provide an architecture diagram of the system ready for production deployment, including all the different components as well as their connections. 


</bloquote>

</details>

---

![alt text](image.png)

---

### Tools description

<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
List all components you are using and a description of the role and functionality that this component has in the system. Explain why this component is necessary for and list alternatives. 

</bloquote>

</details>

---

| Tool | Category | Role | Why Needed | Alternatives |
|------|----------|------|------------|--------------|
| **Ubuntu 22.04 LTS** | Operating System | Base OS for the cPouta virtual machine | Stable, secure Linux environment with long-term security support | Debian 12, CentOS Stream, Rocky Linux |
| **Python 3.11** | Language | Core programming language for the API | Required for `datetime.UTC` used in the codebase; 3.10 is incompatible | Python 3.12, PyPy |
| **Flask** | Web Framework | Lightweight WSGI framework for building the REST API | Minimal overhead, WSGI-compatible, ideal for REST APIs | FastAPI, Django REST, Node.js/Express |
| **Gunicorn** | Application Server | WSGI server that runs Flask in production with multiple workers | Flask's built-in server is single-threaded and not production-safe; Gunicorn handles concurrent requests with 4 workers | uWSGI, Waitress, mod_wsgi |
| **Nginx** | Web Server | Reverse proxy forwarding HTTP requests on port 80 to Gunicorn on port 5000 | Handles static content, protects Gunicorn from direct exposure, adds request headers | Apache, Caddy, Traefik |
| **Supervisor** | Process Monitor | Manages Gunicorn process — auto-starts on boot, restarts on crash, centralised logging | Without it the API stops on crash or reboot; provides `autostart`, `autorestart` and log management | systemd, PM2, Circus |
| **SQLite** | Database | File-based persistent storage for the application | No separate server process needed; ideal for single-VM deployment | PostgreSQL, MySQL, MongoDB |
| **SQLAlchemy** | ORM | Abstracts database interactions for the Flask app | Decouples app logic from the database engine; allows future migration to PostgreSQL | Peewee, raw SQL, Django ORM |
| **pip + venv** | Package Manager | Manages Python dependencies in an isolated environment | Prevents conflicts between system and app packages; dependencies pinned via `requirements.txt` | Poetry, Pipenv, conda |
| **CSC cPouta** | Cloud Infrastructure | Provides the VM, public floating IP, and network security groups | Dedicated VM with full root access and configurable networking required for custom server setup | AWS EC2, GCP, Azure VM, DigitalOcean |

---

## Deployment

<details>
<summary>
:computer: Content that must be included in this section
</summary>

<bloquote>
You must deploy the Wep API in environment similar to the one proposed in Exercise 3 and show that is working
&nbsp;&nbsp;&nbsp;&nbsp; <strong>TODO: SOFTWARE TO DELIVER IN THIS SECTION</strong>
<strong>The code repository must contain: </strong>
<ol>
	<li>Scripts needed to setup the environment and deploy the web apit&nbsp;</li>
	<li>Software needed to create and maintain the certificates </li>
	<li>A <a href="doc/README.md">README.md</a> file containing:
		<ul>
			<li>List of components that must be installed</li>
			<li>How to setup the environment</li>
			<li>How to deploy the web api into the environment</li>
			<li>How to run the different tests to check that your environment is properly configure</li>
		</ul>
	</li>
</ol>
<strong> Should be clear which is the code you have implemented yourself and which is the code that you have borrowed from other sources or created by AI.</strong>
</bloquote>

</details>

---

## 1. Deployment Overview

The ProBot API is deployed on **CSC cPouta**, the Finnish academic cloud platform based on OpenStack. The API is publicly accessible at:

```
https://86.50.168.242
```

> A self-signed SSL certificate is used since no domain name is available. Browsers will show a security warning — click **Advanced → Proceed** to continue. For API clients, use the `-k` flag: `curl -k https://86.50.168.242`

The deployment stack follows a standard production architecture:

```
Client → Internet → Nginx (reverse proxy + SSL) → Gunicorn (WSGI) → Flask (API) → SQLite (DB)
```

Supervisor manages the Gunicorn process, ensuring the API automatically starts on boot and restarts on failure.

---

## 2. Development Environment

### 2.1 Cloud Platform

The API is deployed on **CSC cPouta**, an OpenStack-based IaaS cloud platform provided by CSC — IT Center for Science, Finland. cPouta is available to Finnish universities and research institutions and provides virtual machines with public floating IPs.

| Resource | Value |
|----------|-------|
| Platform | CSC cPouta (OpenStack) |
| VM Image | Ubuntu 22.04 LTS |
| VM Flavor | standard.small |
| Public IP | 86.50.168.242 |
| Branch | `prod` |

### 2.2 Security Group Rules

The following ports are open in the cPouta security group:

| Port | Protocol | Purpose |
|------|----------|---------|
| 22 | TCP | SSH access for administration |
| 80 | TCP | HTTP (redirects to HTTPS via Nginx) |
| 443 | TCP | HTTPS (SSL-terminated by Nginx) |

---

## 3. Web Server and Application Server

### 3.1 Application Server — Gunicorn

**What it is:** Gunicorn (Green Unicorn) is a Python WSGI HTTP server for Unix systems.

**Why Gunicorn was chosen:**

Flask's built-in development server (`flask run`) is explicitly not suitable for production — it is single-threaded, does not handle concurrent requests, and lacks stability guarantees. A proper WSGI application server is required.

Gunicorn was selected because:
- It is **natively compatible with Flask** — Flask is a WSGI application and Gunicorn implements the WSGI interface directly.
- It supports **multiple worker processes** (configured with 4 workers), enabling concurrent request handling without threading complexity.
- It has a **simple configuration model** compared to alternatives like uWSGI, which requires more complex `.ini` file configuration.
- It integrates cleanly as a **backend for Nginx** via a local TCP socket (`127.0.0.1:5000`).

**Alternatives considered:**
- `uWSGI` — more feature-rich but significantly more complex to configure. Overkill for this deployment.
- `Waitress` — simpler but single-process; does not support multiple workers.
- `mod_wsgi` — requires Apache; not compatible with our Nginx-based setup.

**Configuration:**

```ini
command=/home/ubuntu/programmable-web-project/venv/bin/gunicorn \
    --bind 0.0.0.0:5000 \
    --workers 4 \
    "probotapi.app:app"
```

4 workers are used following the recommended formula of `(2 × CPU cores) + 1` for I/O-bound applications.

---

### 3.2 Web Server — Nginx

**What it is:** Nginx is a high-performance HTTP server and reverse proxy.

**Why Nginx was chosen:**

Nginx sits in front of Gunicorn and handles all incoming internet traffic. It serves three critical roles:

1. **Reverse proxy** — forwards HTTP requests from the internet to Gunicorn on `127.0.0.1:5000`, keeping Gunicorn isolated from direct internet exposure.
2. **SSL/TLS termination** — handles HTTPS on port 443, decrypts traffic, and forwards plain HTTP internally. This keeps SSL logic out of the application layer.
3. **HTTP → HTTPS redirect** — all traffic on port 80 is permanently redirected (301) to HTTPS, enforcing encrypted communication.

Nginx was selected over alternatives because:
- It is **lightweight and highly efficient** at handling concurrent connections, far outperforming Apache for reverse proxy workloads.
- It has **native SSL termination support** with minimal configuration.
- It is the **industry standard** for Flask/Gunicorn deployments.
- Apache was considered but is heavier and better suited for serving static files or CGI applications, not reverse proxying.
- Caddy automates HTTPS via Let's Encrypt but requires a valid domain name, which is not available in this deployment.

**Configuration (`deployment/nginx/probotapi.conf`):**

---

## 4. VM Configuration

### 4.1 Virtual Machine Specification

| Property | Value |
|----------|-------|
| Cloud Provider | CSC cPouta (OpenStack) |
| OS | Ubuntu 22.04 LTS |
| Flavor | standard.small |
| Public IP | 86.50.168.242 (floating IP) |
| SSH Key Type | ED25519 |
| Python Version | 3.11.x |

### 4.2 Installed System Packages

```bash
python3.11
python3.11-venv
python3.11-dev
git
nginx
supervisor
openssl
software-properties-common
```

### 4.3 Application Directory Layout on VM

```text
/home/ubuntu/programmable-web-project/     # Application root (prod branch)
    venv/                                  # Python 3.11 virtual environment
    probotapi/                             # Flask application
    deployment/                            # Scripts and configs
    pro_bot_prod.db                        # SQLite database (created at runtime)

/etc/nginx/
    ssl/probotapi.crt                      # SSL certificate
    ssl/probotapi.key                      # SSL private key
    sites-available/probotapi              # Nginx site config
    sites-enabled/probotapi                # Symlink to above

/etc/supervisor/conf.d/
    probotapi.conf                         # Supervisor process config

/var/log/probotapi/
    probotapi.out.log                      # Application stdout logs
    probotapi.err.log                      # Application stderr/error logs

/var/log/nginx/
    probotapi.access.log                   # Nginx access log
    probotapi.error.log                    # Nginx error log
```

### 4.4 Environment Variables

The application is configured via a `.env` file at the project root:

```env
APP_ENV=prod
JWT_SECRET=<long-random-secret>
JWT_EXPIRE_SECONDS=3600
GEMINI_API_KEY=<gemini-api-key>
GEMINI_MODEL=gemini-3-flash-preview
```

| Variable | Description |
|----------|-------------|
| `APP_ENV` | Selects the database file (`pro_bot_prod.db` in production) |
| `JWT_SECRET` | Secret key for signing JWT tokens |
| `JWT_EXPIRE_SECONDS` | Token expiry duration in seconds |
| `GEMINI_API_KEY` | API key for Google Gemini LLM integration |
| `GEMINI_MODEL` | Default Gemini model identifier |

---

## 5. Monitor and Control System

### 5.1 Supervisor

Supervisor is used as the process control system for managing the Gunicorn process in production.

**Why Supervisor:**
- Explicitly recommended in the course evaluation criteria.
- Ensures the API process **automatically starts** when the VM boots (`autostart=true`).
- **Automatically restarts** the process if it crashes (`autorestart=true`), providing high availability.
- Provides **centralised log management** — stdout and stderr are written to `/var/log/probotapi/`.
- Simple, human-readable `.conf` file format.

**Supervisor configuration (`deployment/supervisor/probotapi.conf`):**

```ini
[program:probotapi]
command=/home/ubuntu/programmable-web-project/venv/bin/gunicorn --bind 0.0.0.0:5000 --workers 4 "probotapi.app:app"
directory=/home/ubuntu/programmable-web-project
user=ubuntu
autostart=true
autorestart=true
stopasgroup=true
killasgroup=true
stderr_logfile=/var/log/probotapi/probotapi.err.log
stdout_logfile=/var/log/probotapi/probotapi.out.log
```

### 5.2 Supervisor Commands

```bash
sudo supervisorctl status probotapi        # Check process status
sudo supervisorctl start probotapi         # Start the process
sudo supervisorctl stop probotapi          # Stop the process
sudo supervisorctl restart probotapi       # Restart the process
sudo supervisorctl tail probotapi stdout   # Tail stdout logs
sudo supervisorctl tail probotapi stderr   # Tail error logs
```

### 5.3 Log Monitoring

```bash
# Real-time application logs
tail -f /var/log/probotapi/probotapi.out.log
tail -f /var/log/probotapi/probotapi.err.log

# Nginx access and error logs
tail -f /var/log/nginx/probotapi.access.log
tail -f /var/log/nginx/probotapi.error.log
```

---

## 6. SSL Certificate Management

Since the deployment uses a public IP address without a domain name, a **self-signed SSL certificate** is generated using OpenSSL. This enables HTTPS encryption without requiring a domain or a third-party certificate authority.

### 6.1 Certificate Details

| Property | Value |
|----------|-------|
| Type | Self-signed (X.509) |
| Algorithm | RSA 2048-bit |
| Validity | 365 days |
| Generated by | OpenSSL (via `setup_environment.sh`) |
| Certificate path | `/etc/nginx/ssl/probotapi.crt` |
| Private key path | `/etc/nginx/ssl/probotapi.key` |
| TLS protocols | TLSv1.2, TLSv1.3 |

### 6.2 Certificate Generation

The certificate is automatically generated during `setup_environment.sh`:

```bash
sudo openssl req -x509 -nodes -days 365 -newkey rsa:2048 \
    -keyout /etc/nginx/ssl/probotapi.key \
    -out /etc/nginx/ssl/probotapi.crt \
    -subj "/C=FI/ST=Helsinki/L=Helsinki/O=ProBot/CN=86.50.168.242"
```

### 6.3 Certificate Renewal

Certificates expire after 365 days. To regenerate manually:

```bash
sudo openssl req -x509 -nodes -days 365 -newkey rsa:2048 \
    -keyout /etc/nginx/ssl/probotapi.key \
    -out /etc/nginx/ssl/probotapi.crt \
    -subj "/C=FI/ST=Helsinki/L=Helsinki/O=ProBot/CN=86.50.168.242"
sudo systemctl restart nginx
```

> If a domain name becomes available in the future, the self-signed certificate can be replaced with a free Let's Encrypt certificate using `certbot --nginx -d yourdomain.com`, which automates renewal every 90 days.

---

## 7. Setup and Deployment Guide

### 7.1 Prerequisites

- Access to a CSC cPouta account
- A running Ubuntu 22.04 VM with a floating public IP
- Security group allowing ports 22, 80, 443
- SSH key pair configured

### 7.2 Step 1 — SSH Into the VM

```bash
ssh ubuntu@86.50.168.242
```

### 7.3 Step 2 — Clone the Repository (prod branch)

```bash
git clone -b prod https://github.com/your-username/programmable-web-project.git
cd programmable-web-project
```

### 7.4 Step 3 — Run Environment Setup

```bash
chmod +x deployment/setup_environment.sh
./deployment/setup_environment.sh
```

This script installs all system packages, creates the Python virtual environment, installs dependencies, generates the SSL certificate, and creates log directories.

### 7.5 Step 4 — Configure Environment Variables

```bash
cp .env.example .env
nano .env
```

Set `APP_ENV=prod`, `JWT_SECRET`, and `GEMINI_API_KEY` at minimum.

### 7.6 Step 5 — Deploy

```bash
chmod +x deployment/deploy.sh
./deployment/deploy.sh
```

This copies Nginx and Supervisor configs, enables the site, restarts Nginx, and starts the API under Supervisor.

### 7.7 Step 6 — Verify

```bash
chmod +x deployment/test_environment.sh
./deployment/test_environment.sh
```

### 7.8 Redeployment (after code changes)

```bash
git pull origin prod
sudo supervisorctl restart probotapi
```

---

## 8. Environment Verification

The `test_environment.sh` script performs 14 automated checks to verify the full deployment stack is correctly configured:

```
==> Running environment checks...

[PASS] Python 3.11 installed
[PASS] pip installed
[PASS] Gunicorn installed
[PASS] Nginx installed
[PASS] Supervisor installed
[PASS] SSL certificate exists
[PASS] SSL key exists
[PASS] Nginx config valid
[PASS] Nginx is running
[PASS] Supervisor is running
[PASS] ProBot process running
[PASS] API responding on port 5000
[PASS] API responding via Nginx HTTP
[PASS] API responding via HTTPS

==> Results: 14 passed, 0 failed
```

Additional manual verification:

```bash
# Test root endpoint
curl -k https://86.50.168.242/

# Expected response:
# {"message": "ProBot API is running!", "environment": "prod", "database": "sqlite:///pro_bot_prod.db"}
```

---

## 9. Managing the Application

### Start / Stop / Restart

```bash
sudo supervisorctl start probotapi
sudo supervisorctl stop probotapi
sudo supervisorctl restart probotapi
sudo supervisorctl status probotapi
```

### View Logs

```bash
tail -f /var/log/probotapi/probotapi.out.log   # Application output
tail -f /var/log/probotapi/probotapi.err.log   # Application errors
tail -f /var/log/nginx/probotapi.access.log    # HTTP access log
tail -f /var/log/nginx/probotapi.error.log     # Nginx errors
```

### Nginx Management

```bash
sudo nginx -t                    # Test configuration
sudo systemctl reload nginx      # Reload config without downtime
sudo systemctl restart nginx     # Full restart
```

### Update and Redeploy

```bash
cd ~/programmable-web-project
git pull origin prod
sudo supervisorctl restart probotapi
```

---

# Use of AI

---

We used Claude Code to assist in generating the documentation. The AI generated documentation was reviewed and validated, based on the code that had been provided to Claude. For deployment Claude was used to generate and validate the deployment configurations (nginx, supervisor). Also used for documentation!

---

# Resources allocation
|**Task** | **Student**|**Estimated time**|
|:------: |:----------:|:----------------:|
| API Documentation & Hosting on Swagger | Muhammad Huzaifa | 1 hr| 
| Documentation Validation| Muhammad Huzaifa | 0.5 hr | 
| Deployment Help | Safi Shah | 1 hr |
| Documentation Review | Safi Shah | 0.5 hr | 
| Deployment | Muhammad Huzaifa | 2 hr | 
| Deployment | Zhenfei Sun | 1.5 hr | 
| API structure document using openapi | Zhenfei Sun | 2 hr | 