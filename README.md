# Portfolio Deployment and Monitoring 🚀

## 📌 Project Overview

This project demonstrates the deployment of a portfolio website using Docker and Nginx, along with server monitoring using Prometheus and Grafana.

The main objective is to containerize a web application, deploy it on a Linux server, and monitor server performance through a monitoring stack.

## 🛠️ Technologies Used

- **Linux (Ubuntu):** Server environment
- **Docker:** Application containerization
- **Nginx:** Web server
- **Prometheus:** Metrics collection and monitoring
- **Node Exporter:** Linux server metrics exporter
- **Grafana:** Monitoring dashboards and visualization
- **Git & GitHub:** Version control

## 🏗️ Project Architecture

```text
             Developer
                 |
              GitHub
                 |
             Dockerfile
                 |
           Docker Image
                 |
          Docker Container
                 |
              Nginx
                 |
          Portfolio Website
                 |
        ---------------------
                 |
          Node Exporter
             (9100)
                 |
            Prometheus
             (9090)
                 |
             Grafana
             (3000)
                 |
        Monitoring Dashboard
```

## ⚙️ Implementation Steps

### 1. Clone Repository

```bash
git clone https://github.com/shajeeh-k/Portfolio-Deployment-and-Monitoring.git

cd Portfolio-Deployment-and-Monitoring
```

### 2. Build Docker Image

```bash
docker build -t portfolio .
```

### 3. Run Docker Container

```bash
docker run -d -p 8080:80 --name portfolio-container portfolio
```

### 4. Verify Container

```bash
docker ps
```

### 5. Access Portfolio Website

```text
http://YOUR_SERVER_IP:8080
```

## 📊 Monitoring Setup

### Node Exporter

Node Exporter collects Linux server metrics, including:

- CPU utilization
- Memory usage
- Disk utilization
- Network traffic
- System load

Default port: `9100`

### Prometheus

Prometheus collects and stores metrics from Node Exporter.

Default port: `9090`

### Grafana

Grafana connects to Prometheus as a data source and visualizes server metrics through dashboards.

Default port: `3000`

**Grafana Dashboard:**
- CPU Usage
- Memory Usage
- Disk Usage
- Network Traffic
- System Load

## 🔍 Verification

Check Docker containers:

```bash
docker ps
```

Check Node Exporter:

```bash
sudo systemctl status prometheus-node-exporter
```

Check Prometheus:

```bash
sudo systemctl status prometheus
```

Check Grafana:

```bash
sudo systemctl status grafana-server
```

## 🎯 Key Learnings

- Containerizing web applications using Docker.
- Deploying Nginx-based applications.
- Managing Linux services using systemd.
- Collecting server metrics using Node Exporter.
- Configuring Prometheus for metrics collection.
- Building Grafana dashboards for monitoring.
- Understanding application deployment and infrastructure monitoring.

## 👨‍💻 Author

**Sawhan T**

DevOps & Cloud Engineering Enthusiast

GitHub: https://github.com/shajeeh-k

---

⭐ If you find this project useful, feel free to explore the repository!
