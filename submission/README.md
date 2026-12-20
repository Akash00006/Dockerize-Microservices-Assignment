# Dockerize Microservices Application Using Docker and Docker Compose

## 1. Project Overview

This project demonstrates the containerization and orchestration of a Node.js-based microservices application using Docker and Docker Compose.

The application consists of three independent microservices:

1. **User Service** – Handles user-related operations and runs on port `3000`.
2. **Product Service** – Handles product-related operations and runs on port `3001`.
3. **Gateway Service** – Acts as the entry point for API requests and runs on port `3003`.

Each service is containerized using an individual Dockerfile. Docker Compose is used to build, manage, and run all three services together.

## 2. Technologies Used

- Node.js
- Express.js
- Docker
- Docker Compose
- REST API
- PowerShell for API testing

## 3. Project Architecture

The application follows a microservices architecture in which each service runs independently inside its own Docker container.

```text
                 Client
                   |
                   |
             Gateway Service
                Port 3003
                   |
          ---------------------
          |                   |
          |                   |
     User Service        Product Service
      Port 3000            Port 3001
          |                   |
          ---------------------
             Docker Network
```

The Gateway Service handles incoming API requests and communicates with the respective backend services through the Docker network.

## 4. Project Structure

```text
Microservices-Task/
│
├── user-service/
│   ├── Dockerfile
│   ├── package.json
│   └── Application files
│
├── product-service/
│   ├── Dockerfile
│   ├── package.json
│   └── Application files
│
├── gateway-service/
│   ├── Dockerfile
│   ├── package.json
│   └── Application files
│
├── docker-compose.yml
│
└── Submission/
    ├── README.md
    └── ss/
        └── Assignment screenshots
```

## 5. Dockerfile Implementation

Individual Dockerfiles were created for all three microservices.

Each Dockerfile defines:

- Base Node.js image.
- Working directory inside the container.
- Installation of application dependencies.
- Copying application source code.
- Exposing the required application port.
- Application startup command.

This ensures that each microservice runs independently in an isolated Docker container.

## 6. Docker Compose Configuration

Docker Compose is used to orchestrate all three microservices.

The `docker-compose.yml` configuration defines:

- User Service.
- Product Service.
- Gateway Service.
- Docker image build configuration.
- Port mappings.
- Internal service networking.
- Service dependencies where required.

All services communicate through the Docker Compose network.

## 7. Build and Execution Instructions

### Step 1: Build Docker Images

Run the following command from the project root directory:

```bash
docker compose build
```

### Step 2: Start All Services

```bash
docker compose up -d
```

### Step 3: Verify Running Containers

```bash
docker compose ps
```

### Step 4: Check Application Logs

```bash
docker compose logs
```

### Step 5: Stop All Services

```bash
docker compose down
```

## 8. API Testing

The Gateway Service was tested using a POST request to verify order creation.

**API Endpoint:**

```text
POST http://localhost:3003/api/orders
```

**PowerShell Request:**

```powershell
$body = @{
    userId = 1
    productId = 1
} | ConvertTo-Json

Invoke-RestMethod `
    -Uri http://localhost:3003/api/orders `
    -Method Post `
    -ContentType "application/json" `
    -Body $body
```

**Expected Response Fields:**

- Order ID
- User ID
- Product ID
- Timestamp

The API request was successfully processed, and the application returned the order details.

## 9. Screenshots and Evidence

The `ss` folder contains screenshots documenting the successful implementation and execution of the assignment.

The screenshots demonstrate:

1. Successful Docker image build.
2. Docker Compose build process.
3. Running Docker containers.
4. Successful API request through the Gateway Service.
5. Other relevant implementation and testing results.

## 10. Conclusion

The Node.js microservices application was successfully containerized using Docker.

Individual Dockerfiles were created for the User, Product, and Gateway services. Docker Compose was used to orchestrate the services and enable communication through a shared Docker network.

The Gateway API was tested successfully, confirming that the application was running as expected.

This project demonstrates practical implementation of containerization, Docker image building, container networking, and multi-container orchestration using Docker Compose.

---

**Project:** Dockerize Microservices Application  
**Tools:** Node.js, Docker, Docker Compose  
**Status:** Successfully Built and Tested
