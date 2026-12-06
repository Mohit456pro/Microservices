# Microservices Dockerization Task

This project containerizes three Node.js microservices (`user-service`, `product-service`, and `order-service`) using Docker and orchestrates them with Docker Compose on a shared bridge network.

## Project Structure

```text
Microservices/
├── user-service/
│   ├── app.js
│   ├── package.json
│   └── Dockerfile
├── product-service/
│   ├── app.js
│   ├── package.json
│   └── Dockerfile
├── order-service/
│   ├── app.js
│   ├── package.json
│   └── Dockerfile
├── docker-compose.yml
└── README.md
```

## Prerequisites

- [Docker](https://docs.docker.com/get-docker/)
- [Docker Compose](https://docs.docker.com/compose/install/) (included with Docker Desktop)

## Setup Instructions

1. Navigate to the project root directory:
   ```bash
   cd Microservices
   ```

2. Build and start all services:
   ```bash
   docker compose up -d --build
   ```
   *(Or `docker-compose up -d --build` if using standalone `docker-compose`.)*

3. Verify that all containers are running:
   ```bash
   docker compose ps
   ```


## Testing Each Service

### User Service (Port `3000`)
- **Health Check:**
  ```bash
  curl http://localhost:3000/health
  ```
- **List Users:**
  ```bash
  curl http://localhost:3000/users
  ```

### Product Service (Port `3001`)
- **Health Check:**
  ```bash
  curl http://localhost:3001/health
  ```
- **List Products:**
  ```bash
  curl http://localhost:3001/products
  ```

### Order Service (Port `3002`)
- **Health Check:**
  ```bash
  curl http://localhost:3002/health
  ```




## Screenshots

### Docker Compose Build & Startup
![Docker Compose Build](screenshots/docker-compose-build.png)

### User Service (`http://localhost:3000/users`)
![User Service](screenshots/user-service-users.png)

### Product Service (`http://localhost:3001/products`)
![Product Service](screenshots/product-service-products.png)

### Order Service (`http://localhost:3002/health`)
![Order Service Health](screenshots/order-service-health.png)
