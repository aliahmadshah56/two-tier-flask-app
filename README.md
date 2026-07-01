# Two-Tier Flask App — Dockerized Deployment on AWS EC2

A two-tier web application built with Flask and MySQL, containerized with Docker and deployed on AWS EC2.

## Architecture

- **Frontend/Backend:** Flask (Python)
- **Database:** MySQL 5.7
- **Containerization:** Docker
- **Networking:** Custom Docker bridge network
- **Cloud:** AWS EC2 (Ubuntu)
- **Registry:** Docker Hub

## How to Run

### Step 1 — Create Network
```bash
docker network create twoteier
```

### Step 2 — Run MySQL
```bash
docker run -d --name mysql \
  --network=twoteier \
  -e MYSQL_ROOT_PASSWORD=admin \
  -e MYSQL_DATABASE=mydb \
  -e MYSQL_USER=admin \
  -e MYSQL_PASSWORD=admin \
  mysql:5.7
```

### Step 3 — Run Flask App
```bash
docker run -d -p 5000:5000 --name flaskapp \
  --network=twoteier \
  -e MYSQL_HOST=mysql \
  -e MYSQL_USER=admin \
  -e MYSQL_PASSWORD=admin \
  -e MYSQL_DB=mydb \
  aliahmadshah/flaskapp:latest
```

### Step 4 — Access
Open: `http://<EC2-PUBLIC-IP>:5000`

## Docker Hub
```bash
docker pull aliahmadshah/flaskapp:latest
```

## Author
**Ali Ahmad Shah** — DevOps Engineer
