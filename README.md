# Enterprise Docker Platform

A production-style containerized infrastructure project built using Docker and Docker Compose. This project demonstrates practical DevOps skills in container orchestration, networking, monitoring, database management, backup, disaster recovery, and infrastructure troubleshooting.

## Project Objectives

- Deploy a multi-container infrastructure.
- Implement network isolation and service communication.
- Configure NGINX as a reverse proxy.
- Monitor Docker infrastructure using Prometheus and Grafana.
- Implement database backup and disaster recovery.
- Troubleshoot real-world infrastructure failures.

## Technology Stack

| Technology | Purpose |
|---|---|
| Docker | Containerization |
| Docker Compose | Multi-container management |
| NGINX | Web server and reverse proxy |
| PostgreSQL | Database management |
| Adminer | Database administration |
| Prometheus | Infrastructure monitoring |
| Grafana | Monitoring dashboards |
| Git | Version control |

![Infrastructure Architecture](docs/architecture.png)

The infrastructure consists of six containers connected through three Docker networks:

- **Frontend Network:** NGINX reverse proxy, website and Adminer.
- **Backend Network:** PostgreSQL and Adminer, using an internal network.
- **Monitoring Network:** Prometheus, Grafana and NGINX reverse proxy.

PostgreSQL, Prometheus and Grafana use persistent Docker volumes.

## Key Features

- Custom Docker image for the company website
- Hostname-based reverse proxy routing
- Docker network isolation
- File-based Docker Secrets
- Persistent data storage
- PostgreSQL health checks
- Container restart policies
- CPU and memory resource limits
- Docker Engine metrics collection
- Grafana monitoring dashboard
- Manual database backup and restoration
- Disaster recovery using a separate database container
- Infrastructure troubleshooting and failure simulation

## Project Structure

```text
enterprise-docker-platform/
├── website/
│   ├── Dockerfile
│   └── index.html
├── nginx/
│   └── default.conf
├── monitoring/
│   ├── prometheus/
│   │   └── prometheus.yml
│   └── grafana/
├── backups/
├── secrets/
├── .env.example
├── .gitignore
├── compose.yaml
└── README.md
```

Local credentials and backup files are excluded from version control.

## Prerequisites

- Docker Desktop
- Docker Compose
- Git
- Git Bash or a compatible shell

## Installation and Setup

### 1. Clone the repository

```bash
git clone https://github.com/evindu-eranjan/enterprise-docker-platform.git
cd enterprise-docker-platform
```

### 2. Configure environment variables

```bash
cp .env.example .env
```

### 3. Configure database credentials

```bash
mkdir -p secrets backups
```

Create `secrets/db_password.txt` and enter a strong database password.

### 4. Enable Docker Engine metrics

Open Docker Desktop settings and navigate to Docker Engine.

Add the following property to the existing JSON configuration:

```json
"metrics-addr": "0.0.0.0:9323"
```

Apply the changes and restart Docker Desktop. Keep this unauthenticated metrics endpoint restricted to trusted local access.

### 5. Deploy the infrastructure

```bash
docker compose config -q
docker compose up -d --build
```

### 6. Verify deployment

```bash
docker compose ps
```

## Service Access

| Service | URL |
|---|---|
| Company Website | http://localhost:8080 |
| Adminer | http://admin.localhost:8080 |
| Prometheus | http://prom.localhost:8080 |
| Grafana | http://localhost:3000 |

## Monitoring

Prometheus collects Docker Engine metrics. Grafana provides infrastructure visualization.

Configure Grafana with the following Prometheus data source:

```text
http://prometheus:9090
```

The dashboard created during this project includes:

- Running containers
- Stopped containers
- Docker Engine availability
- Cumulative failed health checks

The dashboard is configured manually through the Grafana interface.

## Database Backup

Create a PostgreSQL backup:

```bash
docker exec enterprise-database pg_dump \
  -U companyadmin \
  -d companydb \
  -Fc > backups/companydb.dump
```

Database recovery was practiced using `pg_restore` and a separate PostgreSQL container with an independent persistent volume.

## Troubleshooting

The following scenarios were investigated during the project:

- NGINX reverse proxy startup failure
- Docker DNS resolution failure
- Database network connectivity failure
- Container health check failures
- CPU resource throttling
- Container out-of-memory termination

## Stop the Infrastructure

```bash
docker compose down
```

Persistent volumes are retained unless explicitly removed.

## Project Limitations

This project is designed as a local DevOps infrastructure learning environment.

- Single-host Docker deployment
- Monitoring shares the application host
- Manual database backups
- No automated off-site backup storage
- No full security hardening
- No high-availability configuration

## Future Improvements

- Independent monitoring server
- Automated database backups
- Alertmanager integration
- Container vulnerability scanning
- Infrastructure security hardening
- Cloud deployment using AWS
- Automated CI/CD pipeline

## Project Screenshots

### Company Website
![Company Website](docs/screenshots/website.png)

### PostgreSQL Database
![Database](docs/screenshots/database.png)

### Running Docker Containers
![Docker Containers](docs/screenshots/docker-containers.png)

### Prometheus Monitoring
![Prometheus Targets](docs/screenshots/prometheus-targets.png)

### Grafana Dashboard
![Grafana Dashboard](docs/screenshots/grafana-dashboard.png)

### Docker Networks
![Docker Networks](docs/screenshots/docker-networks.png)