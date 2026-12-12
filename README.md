# Docker Infrastructure Monitoring with Zabbix 8.0

A hands-on infrastructure monitoring project using Docker Compose, Zabbix Server 8.0, Zabbix Agent 2, MySQL 8.4 and Docker API integration.

The project demonstrates automated Docker container discovery, resource monitoring, trigger-based incident detection, email alerting and recovery notifications.

## Project Overview

This project deploys a containerized monitoring platform on Ubuntu 24.04 LTS using Docker Compose.

Zabbix Agent 2 integrates with the Docker Engine through the Docker API and collects container-level monitoring data.

The implementation was tested on an AWS EC2 Linux instance.

## Architecture

The following diagram illustrates the AWS EC2 deployment, Docker services, monitoring flow and email alerting.

```mermaid
flowchart TB
    subgraph AWS["AWS EC2 — Ubuntu 24.04"]
        subgraph DC["Docker Engine — Docker Compose"]
            WEB["Zabbix Web<br/>Nginx — Port 8080"]
            SERVER["Zabbix Server 8.0<br/>Monitoring and Triggers"]
            DB[("MySQL 8.4<br/>Persistent Storage")]
            AGENT["Zabbix Agent 2<br/>Docker Plugin"]
            DOCKER["Docker Engine API<br/>Docker Socket"]
            TEST["Monitored Containers<br/>Nginx and Zabbix Services"]
        end

        WEB --> SERVER
        SERVER --> DB
        SERVER --> AGENT
        AGENT --> DOCKER
        DOCKER --> TEST
    end

    ADMIN["Administrator<br/>Web Browser"] -->|"SSH Tunnel"| WEB
    SERVER -->|"Problem / Recovery Events"| SMTP["Gmail SMTP"]
    SMTP --> EMAIL["Email Notifications"]

    classDef monitoring fill:#dbeafe,stroke:#2563eb,color:#172554
    classDef database fill:#fef3c7,stroke:#d97706,color:#78350f
    classDef external fill:#dcfce7,stroke:#16a34a,color:#14532d

    class WEB,SERVER,AGENT monitoring
    class DB database
    class ADMIN,SMTP,EMAIL external
```

For the standalone diagram source, see [docs/architecture.mmd](docs/architecture.mmd).

## Technology Stack

| Component | Technology |
|---|---|
| Operating System | Ubuntu 24.04 LTS |
| Cloud Platform | AWS EC2 |
| Container Runtime | Docker Engine |
| Orchestration | Docker Compose |
| Monitoring Server | Zabbix 8.0 |
| Monitoring Agent | Zabbix Agent 2 |
| Database | MySQL 8.4 |
| Web Interface | Nginx-based Zabbix Web |
| Monitoring Integration | Docker API |
| Alerting | Gmail SMTP |

## Implemented Features

### 1. Containerized Monitoring Infrastructure

Deployed the following services:

- Zabbix Server
- Zabbix Web Interface
- Zabbix Agent 2
- MySQL 8.4

Configured persistent Docker volumes, service dependencies, health checks and resource limits.

### 2. Docker API Integration

Integrated Zabbix Agent 2 with the Docker Engine using:

`/var/run/docker.sock`

Configured supplementary group permissions to allow the Zabbix agent user to access the Docker socket.

Verified Docker API connectivity using:

```bash
docker exec zabbix-agent zabbix_agent2 -t docker.ping
docker exec zabbix-agent zabbix_agent2 -t docker.info
docker exec zabbix-agent zabbix_agent2 -t docker.containers.discovery
```

### 3. Automatic Container Discovery

Linked the official Docker by Zabbix agent 2 template.

Verified discovery of:

- Zabbix Agent
- Zabbix Server
- Zabbix Web
- MySQL
- Nginx test container

### 4. Resource Monitoring

Configured and verified Docker metrics, including:

- Container CPU utilization
- Container memory consumption
- Total container count
- Running container count
- Stopped container count
- Container discovery and status

### 5. Trigger-Based Incident Detection

Created a custom trigger:

`Docker: Running container count below expected`

Tested the trigger by stopping the temporary Nginx container.

Zabbix detected the reduction in running containers and generated a problem event.

### 6. Email Notifications

Configured Gmail SMTP integration and Zabbix user media.

Verified:

- Problem notification email
- Recovery notification email

### 7. Monitoring Dashboard

Created a custom dashboard containing:

- Active Docker problems
- Running containers
- Total containers
- Stopped containers
- Docker CPU usage graph
- Docker memory usage graph
- Host availability

## Deployment

### Prerequisites

- Ubuntu 24.04 LTS
- Docker Engine
- Docker Compose v2
- Minimum 2 vCPU
- Approximately 4 GB RAM recommended

### 1. Clone the repository

```bash
git clone https://github.com/mubashir251-tech/zabbix-docker-monitoring.git
cd zabbix-docker-monitoring
```

### 2. Configure environment variables

```bash
cp .env.example .env
nano .env
chmod 600 .env
```

Set strong passwords before deployment.

### 3. Configure Docker socket group

Find the Docker socket group ID:

```bash
stat -c '%g' /var/run/docker.sock
```

Set the returned value as `DOCKER_GID` in your `.env` file. The Compose configuration uses this variable for the agent's supplementary group.

### 4. Deploy

```bash
docker compose config --quiet
docker compose up -d
docker compose ps
```

### 5. Access the Web Interface

When running on an EC2 instance, access the interface through an SSH tunnel:

```bash
ssh -i YOUR-KEY.pem -N -L 8080:localhost:8080 ubuntu@YOUR-EC2-PUBLIC-IP
```

Replace YOUR-KEY.pem with your EC2 private key path and YOUR-EC2-PUBLIC-IP with your instance public IP. Keep the SSH tunnel running while accessing the dashboard.

Open:

`http://localhost:8080`

Change default credentials immediately after the first login.

## Testing and Validation

The implementation was tested through:

1. Docker API connectivity checks.
2. Automatic container discovery.
3. Container CPU and memory monitoring.
4. Controlled Nginx container failure.
5. Trigger activation.
6. Automatic problem recovery.
7. Gmail problem notification.
8. Gmail recovery notification.

## Troubleshooting and Engineering Lessons

During implementation, several compatibility and configuration issues were investigated.

### MySQL compatibility

The original MySQL 8.0 setup caused compatibility problems with the Zabbix 8.0 database schema.

The deployment was migrated to MySQL 8.4, with the database using `utf8mb4_bin` collation.

### Docker socket permissions

The Zabbix Agent 2 process initially lacked the required supplementary Docker socket group.

Resolved by identifying the socket GID and configuring `group_add` in Docker Compose.

### Container discovery

Verified Docker plugin functionality independently before relying on the Zabbix template.

### Alert delivery

Initially, Zabbix generated events but email delivery failed because the Admin user had no configured notification media.

Resolved by configuring Gmail SMTP and an enabled Email media entry for Admin.

## Security Considerations

- Environment credentials are stored in `.env`.
- `.env` is excluded from Git.
- Database backups are excluded from Git.
- Zabbix Web is bound to localhost.
- SSH tunneling is used for remote access.
- Docker socket access is restricted to the trusted lab environment.

**Important:** Access to the Docker socket provides powerful control over the Docker daemon and can effectively grant root-equivalent access to the host. The socket integration is intended for this trusted lab environment, not as a general production security recommendation.

## Project Structure

```text
zabbix-docker-monitoring/
├── README.md
├── docker-compose.yml
├── .env.example
├── .gitignore
├── docs/
│   └── screenshots/
└── scripts/
```

## Learning Outcomes

This project demonstrates practical experience with:

- Linux system administration
- Docker and Docker Compose
- Infrastructure monitoring
- Zabbix Server and Agent 2
- Docker API integration
- MySQL administration
- Monitoring templates and discovery
- Incident detection and recovery
- SMTP alerting
- Monitoring dashboard design
- Troubleshooting and operational documentation

## Author

Cloud & Security Operations | Linux Administration | Docker | Infrastructure Monitoring

Built as a practical infrastructure monitoring project.

## Project Screenshots

### 1. Docker Infrastructure Dashboard

![Zabbix Docker Dashboard](docs/screenshots/01-dashboard.png)

### 2. Docker Container Metrics

![Docker CPU and Memory Metrics](docs/screenshots/02-docker-metrics.png)

### 3. Incident Detection

![Docker Container Problem Detection](docs/screenshots/03-trigger-problem.png)

### 4. Automatic Incident Recovery

![Docker Container Recovery](docs/screenshots/04-trigger-recovery.png)

### 5. Problem Email Notification

![Zabbix Problem Email](docs/screenshots/05-problem-email-alerts.png)

### 6. Recovery Email Notification

![Zabbix Recovery Email](docs/screenshots/06-resolved-email-alerts.png)
