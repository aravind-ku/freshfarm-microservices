# 🥛 Fresh Farm Milk – Microservices-Based Dairy E-Commerce Platform

\<p align="center">   \<strong>A full-stack dairy e-commerce application built using a polyglot microservices architecture, Docker, MySQL and AWS.\</strong> \</p>

\<p align="center">   \<a href="[https://vizagit.space](https://vizagit.space)">Live Application\</a> •   \<a href="[https://github.com/aravind-ku/freshfarm-microservices](https://github.com/aravind-ku/freshfarm-microservices)">GitHub Repository\</a> •   \<a href="[https://hub.docker.com/u/aravind53](https://hub.docker.com/u/aravind53)">Docker Hub\</a> \</p>

---

## 📌 Project Overview

**Fresh Farm Milk** is a full-stack dairy e-commerce application designed to demonstrate how a real-world application can be developed using independently deployable microservices.

The application allows customers to register, log in, browse dairy products, place orders, make online payments, track order information, view payment history and receive notifications.

The project follows a **polyglot microservices architecture**, where different services are developed using different programming languages and frameworks based on their responsibilities.

The application is containerized using Docker and orchestrated locally using Docker Compose. It has also been deployed on AWS EC2 using Docker Compose, with NGINX acting as a reverse proxy and HTTPS configured for the public domain.

### 🎯 Project Objectives

- Build a practical full-stack application using microservices.
- Separate business responsibilities into independent services.
- Implement REST API communication between services.
- Use MySQL for persistent application data.
- Containerize application components using Docker.
- Manage multi-container deployments using Docker Compose.
- Deploy the application on AWS infrastructure.
- Configure NGINX reverse proxy and HTTPS.
- Practice Kubernetes, EKS and load-testing concepts.
- Establish a foundation for CI/CD and DevSecOps automation.

---

## 🌐 Live Application and Source Code

| Resource          | Link                                                                                                           |
| ----------------- | -------------------------------------------------------------------------------------------------------------- |
| Live website      | [https://vizagit.space](https://vizagit.space)                                                                 |
| GitHub repository | [https://github.com/aravind-ku/freshfarm-microservices](https://github.com/aravind-ku/freshfarm-microservices) |
| Docker Hub        | [https://hub.docker.com/u/aravind53](https://hub.docker.com/u/aravind53)                                       |

> The live environment and the local development environment may use different frontend image versions. Check the deployment configuration before assuming which version is currently running.

---

## 🏗️ Architecture Overview

The application is divided into frontend, business microservices, database and infrastructure components.

### High-Level Architecture

```text
                         END USERS
                             |
                             |
                    Web Browser / Mobile
                             |
                             |
                     HTTPS - Port 443
                             |
                             v
                    AWS Route 53 DNS
                             |
                             v
                      AWS EC2 Instance
                             |
                             v
                      Host NGINX Proxy
                         80 / 443
                             |
                             v
                   Docker Frontend Container
                        NGINX - Port 80
                             |
                    Reverse Proxy Routing
                             |
       +---------------------+----------------------+
       |                     |                      |
       v                     v                      v
  User Service         Order Service          Payment Service
  Node.js :5000        Node.js :5001          Node.js :5002
       |                     |                      |
       |                     |                      |
       +---------------------+----------------------+
                             |
                             v
                    Notification Service
                       Node.js :5003
                             |
             +---------------+----------------+
             |               |                |
             v               v                v
        Dairy Service   Inventory Service  Analytics Service
          Go :5004       Java :5005        Python :5006
             |
             |
             v
       Delivery Service
          .NET :5007

             |
             v
          MySQL 8.4
        Persistent Volume
```

**Note:** This is a logical architecture overview. Actual service-to-service communication and database dependencies are configured in `docker-compose.yml`. Not every service communicates directly with every other service.

### Application Request Flow

1. A customer opens the Fresh Farm Milk website.
2. The browser sends requests to the frontend NGINX server.
3. NGINX routes API requests to the appropriate backend service.
4. Backend services execute business logic.
5. Services communicate with other services when required.
6. MySQL stores persistent application data.
7. The response is returned to the frontend and displayed to the customer.

---

## 🧩 Microservices Description

The application currently contains eight backend microservices and one frontend application.

| #  | Service                | Technology                   | Port | Responsibility                                   |
| -- | ---------------------- | ---------------------------- | ---: | ------------------------------------------------ |
| 1  | Frontend               | HTML, CSS, JavaScript, NGINX |   80 | Customer-facing web application                  |
| 2  | User Service           | Node.js, Express             | 5000 | Registration, login, authentication and profiles |
| 3  | Order Service          | Node.js, Express             | 5001 | Order creation, listing and cancellation         |
| 4  | Payment Service        | Node.js, Express, Razorpay   | 5002 | Payment initiation and verification              |
| 5  | Notification Service   | Node.js, Express             | 5003 | Customer notifications                           |
| 6  | Dairy Products Service | Go                           | 5004 | Dairy product catalogue management               |
| 7  | Inventory Service      | Java, Spring Boot            | 5005 | Product stock management                         |
| 8  | Analytics Service      | Python                       | 5006 | Order and sales analytics                        |
| 9  | Delivery Service       | C# / .NET                    | 5007 | Delivery lifecycle management                    |
| 10 | Database               | MySQL 8.4                    | 3306 | Persistent application data                      |

### 1. User Service – Node.js

**Port:** 5000

Responsibilities:

- Customer registration.
- Customer login.
- Password hashing using bcrypt.
- JWT-based authentication.
- Profile retrieval.
- Authentication and authorization for protected operations.

### 2. Order Service – Node.js

**Port:** 5001

Responsibilities:

- Create customer orders.
- Retrieve customer order history.
- Cancel orders.
- Validate product information and pricing through the dairy service.
- Check and update inventory.
- Trigger notifications.
- Update order payment status after payment verification.

Inventory restoration is handled when an order is cancelled. The service also uses compensation logic for certain failures during order creation.

### 3. Payment Service – Node.js

**Port:** 5002

Responsibilities:

- Create payment orders.
- Integrate with Razorpay Test Mode.
- Verify payment information.
- Store successful payment records.
- Communicate payment status to the Order Service.
- Trigger payment-related notifications.

**Payment security:** Use Razorpay test credentials for development. Never commit Razorpay secrets or production payment credentials to GitHub.

### 4. Notification Service – Node.js

**Port:** 5003

Responsibilities:

- Generate order-related notifications.
- Generate cancellation notifications.
- Generate payment-related notifications.
- Retrieve customer notifications.
- Track unread notifications.
- Mark notifications as read.

### 5. Dairy Products Service – Go

**Port:** 5004

Responsibilities:

- Manage the dairy product catalogue.
- Retrieve all available products.
- Retrieve individual products.
- Add new products.
- Update product information.
- Delete products.

Example product categories include paneer, curd, ghee, butter and milk sweets.

### 6. Inventory Service – Java / Spring Boot

**Port:** 5005

Responsibilities:

- Retrieve inventory records.
- Retrieve stock for a product.
- Create inventory records.
- Reduce available stock.
- Restore stock.
- Maintain reorder levels and stock status.

The service uses MySQL and transactional operations. Pessimistic locking is implemented for stock updates to help prevent concurrent requests from incorrectly reducing the same available quantity.

### 7. Analytics Service – Python

**Port:** 5006

Responsibilities:

- Order summaries.
- Orders grouped by status.
- Top-selling products.
- Sales grouped by product type.
- Daily sales information.

The service reads application data from MySQL and exposes analytics APIs.

### 8. Delivery Service – .NET

**Port:** 5007

Responsibilities:

- Create delivery records.
- Retrieve delivery information.
- Retrieve deliveries associated with an order.
- Update delivery status.

**Implementation note:** The current delivery service uses in-memory storage. Delivery records are therefore not guaranteed to survive a container restart. Persistent database storage can be introduced as a future enhancement.

---

## 🛠️ Technology Stack

### Frontend

- HTML5
- CSS3
- JavaScript
- NGINX
- Responsive web design

### Backend

- Node.js
- Express.js
- Go
- Java
- Spring Boot
- Python
- C#
- .NET

### Database

- MySQL 8.4

### Authentication and Payment

- JSON Web Tokens (JWT)
- bcrypt
- Razorpay Test Mode

### Containers and Infrastructure

- Docker
- Docker Hub
- Docker Compose
- NGINX Reverse Proxy

### AWS and Cloud

- Amazon EC2
- Amazon Route 53
- AWS Security Groups
- Elastic IP
- Let's Encrypt / Certbot for HTTPS

### Kubernetes and DevOps Practice

The repository also contains supporting directories for:

- Kubernetes manifests
- Amazon EKS configurations
- Load testing using k6

These are supporting infrastructure and practice assets. The primary application deployment described in this README is Docker Compose on EC2.

---

## 📁 Repository Structure

```text
freshfarm-microservices/
│
├── analytics-service-python/
│   └── Python analytics microservice
│
├── dairy-products-service-go/
│   └── Go dairy catalogue microservice
│
├── database/
│   └── init.sql
│
├── delivery-service-dotnet/
│   └── .NET delivery microservice
│
├── eks/
│   └── Amazon EKS configuration and supporting files
│
├── frontend/
│   ├── Dockerfile
│   └── nginx.conf
│
├── images/
│   └── Application images and product assets
│
├── inventory-service-java/
│   └── Java Spring Boot inventory microservice
│
├── k8s/
│   └── Kubernetes manifests
│
├── load-testing/
│   └── k6 load-testing scripts
│
├── notification-service/
│   └── Node.js notification microservice
│
├── order-service/
│   └── Node.js order microservice
│
├── payment-service/
│   └── Node.js payment microservice
│
├── user-service/
│   └── Node.js user microservice
│
├── app.js
├── index.html
├── style.css
├── docker-compose.yml
├── .gitignore
├── iam_policy.json
├── route53-alias.json
└── README.md
```

Each microservice has its own application code and Docker build configuration. The root-level frontend files are copied into the frontend Docker image using `frontend/Dockerfile`.

---

## ⚙️ Prerequisites

Install the following tools before running the project locally:

| Tool                       | Purpose                   |
| -------------------------- | ------------------------- |
| Git                        | Clone the repository      |
| Docker Desktop             | Run containers            |
| Docker Compose             | Start and manage services |
| Web browser                | Access the application    |
| MySQL Workbench (optional) | Inspect database records  |

For Windows, Docker Desktop with the WSL 2 backend is recommended.

Verify installation:

```bash
git --version
docker --version
docker compose version
```

---

## 🚀 Run the Project Locally

### Step 1 – Clone the Repository

```bash
git clone https://github.com/aravind-ku/freshfarm-microservices.git
```

Move into the project directory:

```bash
cd freshfarm-microservices
```

### Step 2 – Configure Environment Variables

The following services use separate environment files:

```text
user-service/.env
order-service/.env
payment-service/.env
notification-service/.env
```

These files are intentionally excluded from Git.

Create the files locally before starting the application.

Example structure for a service environment file:

```env
PORT=5000
JWT_SECRET=replace_with_a_long_random_secret
```

For the payment service, configure the Razorpay test credentials using the variable names expected by the payment service source code:

```env
RAZORPAY_KEY_ID=your_razorpay_test_key_id
RAZORPAY_KEY_SECRET=your_razorpay_test_key_secret
```

For each service, check its source code for the exact required environment variable names. Do not assume that the example above is a complete environment configuration.

**Important:**

- Never commit `.env` files.
- Never publish database passwords.
- Never publish JWT secrets.
- Never publish payment gateway secrets.
- Use separate credentials for development and production.
- Use a secrets manager for production deployments.

### Step 3 – Check Docker Compose Configuration

```bash
docker compose config --services
```

This should list the application services and MySQL.

### Step 4 – Pull the Docker Images

The published images are available under the Docker Hub account:

`https://hub.docker.com/u/aravind53`

Pull the images:

```bash
docker compose pull
```

### Step 5 – Start the Application

```bash
docker compose up -d
```

Docker Compose starts the database and application containers.

### Step 6 – Check Container Status

```bash
docker compose ps
```

Check logs:

```bash
docker compose logs -f
```

To inspect an individual service:

```bash
docker compose logs -f user-service
docker compose logs -f order-service
docker compose logs -f payment-service
docker compose logs -f notification-service
```

### Step 7 – Access the Application

Open the following URL:

```text
http://localhost:8080
```

The frontend is exposed on port 8080 on the host and served by NGINX on port 80 inside its container.

---

## 🐳 Docker Images

The application images are published under the Docker Hub account `aravind53`.

| Service      | Docker Hub Image                           |
| ------------ | ------------------------------------------ |
| Frontend     | `aravind53/freshfarm-frontend`             |
| User         | `aravind53/freshfarm-user-service`         |
| Order        | `aravind53/freshfarm-order-service`        |
| Payment      | `aravind53/freshfarm-payment-service`      |
| Notification | `aravind53/freshfarm-notification-service` |
| Dairy        | `aravind53/freshfarm-dairy-service`        |
| Inventory    | `aravind53/freshfarm-inventory-service`    |
| Analytics    | `aravind53/freshfarm-analytics-service`    |
| Delivery     | `aravind53/freshfarm-delivery-service`     |

The original frontend image is tagged `v1.0`. A responsive frontend update has also been built and tested as `v1.1`.

To pull a particular image:

```bash
docker pull aravind53/freshfarm-frontend:v1.0
```

To inspect available local images:

```bash
docker images
```

---

## 🗄️ Database

The application uses MySQL 8.4.

The database name is:

```text
freshfarm
```

The database initialization script is:

```text
database/init.sql
```

Docker Compose mounts this script into the MySQL initialization directory.

The database uses a named Docker volume:

```text
freshfarm-mysql-data
```

This volume keeps database files outside the lifecycle of an individual MySQL container.

Useful commands:

Check MySQL container:

```bash
docker compose ps mysql
```

View MySQL logs:

```bash
docker compose logs -f mysql
```

Connect to MySQL inside the container:

```bash
docker exec -it freshfarm-mysql mysql -u root -p
```

Select the application database:

```sql
USE freshfarm;
```

Inspect tables:

```sql
SHOW TABLES;
```

**Warning:** `docker compose down -v` removes named volumes and can delete the local database data. Avoid using it unless you intentionally want to remove the database volume.

---

## 🔗 Service Communication

Docker Compose creates a bridge network named:

```text
freshfarm-network
```

Services communicate with each other using Docker service names instead of `localhost`.

Examples:

```text
http://user-service:5000
http://order-service:5001
http://payment-service:5002
http://notification-service:5003
http://dairy-products-service:5004
http://inventory-service:5005
http://analytics-service:5006
http://delivery-service:5007
```

The database is accessed internally using:

```text
mysql:3306
```

This allows application containers to communicate without depending on host-machine IP addresses.

---

## 🌐 API Reference

The following are the main application API areas. Exact request methods, payloads and response formats should be checked in each service's route/controller implementation.

| Service      | Main API routes                        | Purpose                     |
| ------------ | -------------------------------------- | --------------------------- |
| User         | `/register`, `/login`, `/profile`      | Authentication and profile  |
| Order        | `/orders`                              | Create and retrieve orders  |
| Order        | `/orders/:id`                          | Retrieve or manage an order |
| Order        | `/orders/:id/payment-status`           | Update payment status       |
| Payment      | `/payments`                            | Payment operations          |
| Payment      | `/verify-payment`                      | Verify payment              |
| Notification | `/notifications`                       | Retrieve notifications      |
| Notification | `/notifications/unread`                | Unread notifications        |
| Dairy        | `/products`                            | Product catalogue           |
| Inventory    | `/inventory`                           | Inventory records           |
| Inventory    | `/inventory/{productType}/{productId}` | Product stock               |
| Analytics    | `/analytics/summary`                   | Overall analytics           |
| Analytics    | `/analytics/orders-by-status`          | Orders by status            |
| Analytics    | `/analytics/top-products`              | Top products                |
| Analytics    | `/analytics/sales-by-type`             | Sales by product type       |
| Analytics    | `/analytics/daily-sales`               | Daily sales                 |
| Delivery     | `/deliveries`                          | Delivery records            |
| Delivery     | `/deliveries/order/{orderId}`          | Deliveries for an order     |

### Frontend API Routing

The frontend uses relative API paths when served through NGINX.

Examples:

```text
/api/user
/api/orders
/api/payments
/api/notifications
/api/dairy
```

NGINX forwards these requests to their corresponding backend containers.

This avoids hardcoding public backend IP addresses into the browser application.

---

## 🛒 Main Application Workflows

### Customer Registration and Login

1. Customer opens the website.
2. Customer registers using the registration form.
3. User Service validates and stores customer information.
4. Passwords are hashed before storage.
5. Customer logs in.
6. User Service returns a JWT token.
7. The frontend uses the token for authenticated requests.

### Product Browsing

1. Customer opens Dairy Products.
2. Frontend requests the product catalogue.
3. Dairy Products Service returns available products.
4. Frontend displays product information and pricing.

### Order Creation

1. Customer selects a product.
2. Frontend submits an order request.
3. Order Service retrieves authoritative product information.
4. Order Service checks available inventory.
5. Inventory Service reduces the available stock.
6. Order Service saves the order in MySQL.
7. Notification Service receives the order notification request.
8. Customer can view the order in Order History.

### Order Cancellation

1. Customer requests cancellation.
2. Order Service validates the order.
3. The order status is updated.
4. Inventory is restored where applicable.
5. A cancellation notification is generated.

### Payment Processing

1. Customer selects the payment option.
2. Payment Service creates a payment order.
3. Razorpay Test Mode handles the payment interaction.
4. Payment Service verifies the payment.
5. Successful payment information is stored.
6. Order Service is informed about the payment status.
7. The order is updated to the paid state.
8. Customer can view Payment History.

---

## ☁️ AWS Deployment Architecture

The application has been deployed on an AWS EC2 instance using Docker Compose.

### Deployment Flow

```text
                  INTERNET
                     |
                     v
              Route 53 DNS
                     |
                     v
             vizagit.space
                     |
                     v
               AWS EC2
                     |
                     v
             Host NGINX Proxy
                80 / 443
                     |
                     v
             Frontend Container
                Port 8080
                     |
                     v
             Docker Network
              freshfarm-network
                     |
        +------------+-------------+
        |            |             |
        v            v             v
    Backend      Backend       Backend
    Services     Services      Services
        |            |             |
        +------------+-------------+
                     |
                     v
                MySQL 8.4
              Docker Volume
```

### AWS Components

| Component       | Purpose                              |
| --------------- | ------------------------------------ |
| EC2             | Hosts Docker Compose application     |
| Elastic IP      | Provides a stable public IP address  |
| Route 53        | DNS management                       |
| NGINX           | Reverse proxy                        |
| Certbot         | Certificate installation and renewal |
| Docker          | Runs application containers          |
| Security Groups | Controls network access              |

### Deployment URLs

```text
Website:
https://vizagit.space
```

### Security Group Guidance

For a public deployment, expose only the required public entry points.

| Port | Purpose | Recommended Access                              |
| ---: | ------- | ----------------------------------------------- |
|   22 | SSH     | Restricted administrator IP                     |
|   80 | HTTP    | Public, for redirect and certificate validation |
|  443 | HTTPS   | Public                                          |

Backend and database ports should not be exposed publicly. Restrict service communication to the private Docker network or bind host ports to localhost when host access is required.

---

## 🔄 Container Management Commands

Start services:

```bash
docker compose up -d
```

Stop services:

```bash
docker compose stop
```

Restart services:

```bash
docker compose restart
```

Restart one service:

```bash
docker compose restart user-service
```

View running containers:

```bash
docker compose ps
```

View logs:

```bash
docker compose logs -f
```

View logs for one service:

```bash
docker compose logs -f order-service
```

Pull updated images:

```bash
docker compose pull
```

Recreate containers after image updates:

```bash
docker compose up -d
```

Stop and remove containers and networks:

```bash
docker compose down
```

This does not remove named volumes unless `-v` is specified.

---

## 🧪 Load Testing

The repository contains a `load-testing/` directory for k6 scripts.

k6 can be used to test application endpoints under different virtual-user loads.

Example:

```bash
k6 run load-testing/login-test.js
```

Use the script names that actually exist in the `load-testing/` directory.

Recommended testing progression:

| Test        |                        Suggested Load |
| ----------- | ------------------------------------: |
| Smoke test  |                        1 virtual user |
| Basic test  |                       5 virtual users |
| Normal load |                      20 virtual users |
| Higher load |                      50 virtual users |
| Stress test | Increase gradually beyond normal load |

Monitor application response times, error rates, container resource usage and database performance during testing.

Do not run high-load tests against a production environment without authorization and capacity planning.

---

## ☸️ Kubernetes and Amazon EKS

The repository includes:

```text
k8s/
eks/
```

These directories contain Kubernetes and EKS-related supporting configuration.

The project can be extended to deploy the microservices on Kubernetes.

A typical Kubernetes architecture would include:

- Deployments for application services.
- Services for internal communication.
- ConfigMaps for non-sensitive configuration.
- Kubernetes Secrets or an external secrets manager for sensitive values.
- Ingress or Gateway API for external traffic.
- Horizontal Pod Autoscaler for scaling.
- Persistent storage for database workloads.

The Docker Compose EC2 deployment is the primary deployment path documented here. Kubernetes/EKS files should be treated according to their actual implementation and configuration.

---

## 🔐 Security Considerations

Security is an important part of running a public application.

- Never commit `.env` files.
- Never commit cloud access keys.
- Never commit Docker Hub access tokens.
- Never commit Razorpay secrets.
- Never expose MySQL publicly.
- Use strong JWT secrets.
- Use HTTPS for public traffic.
- Restrict SSH access to trusted IP addresses.
- Use least-privilege IAM policies.
- Rotate any credential that may have been exposed.
- Keep Docker images and base images updated.
- Scan images for vulnerabilities before production deployment.

---

## 🧰 Troubleshooting

### 1. Container is not starting

```bash
docker compose ps
docker compose logs service-name
```

Check application logs and environment configuration.

### 2. Frontend is not accessible

```bash
docker compose ps frontend
curl -I http://localhost:8080
```

Check frontend NGINX configuration and port mapping.

### 3. Backend API is not responding

```bash
docker compose logs -f user-service
docker compose logs -f order-service
```

Check the service status, port and environment variables.

### 4. MySQL connection error

```bash
docker compose ps mysql
docker compose logs -f mysql
```

Check database health, credentials and service network configuration.

### 5. Service cannot find another container

Check the Docker network:

```bash
docker network ls
```

Inspect the application network:

```bash
docker network inspect freshfarm-network
```

Confirm that the dependent services are connected to the same network.

### 6. Frontend changes are not visible

Check which image is running:

```bash
docker inspect freshfarm-frontend --format='{{.Config.Image}}'
```

Check whether the browser is serving cached files. Use a hard refresh:

```text
Ctrl + Shift + R
```

---

## 🚀 Future Improvements

The project is designed to evolve as additional DevOps and cloud capabilities are introduced.

Planned or potential improvements include:

- Jenkins CI/CD pipeline.
- Automated build and test stages.
- SonarQube code-quality analysis.
- Trivy container image vulnerability scanning.
- Automated Docker Hub publishing.
- Automated deployment to AWS EC2.
- Deployment rollback automation.
- Prometheus and Grafana monitoring.
- Centralized logging with ELK Stack.
- Kubernetes deployment on Amazon EKS.
- Horizontal Pod Autoscaling.
- Persistent delivery-service storage.
- Centralized secret management.
- Automated API and integration testing.

These are improvement areas, not claims that all the automation is currently implemented.

---

## 👨‍💻 Author

**Aravind Vuta**

Cloud and DevOps Engineering | AWS | Docker | Kubernetes | CI/CD | Microservices

GitHub: [https://github.com/aravind-ku](https://github.com/aravind-ku)

---

## 📄 License

This project is published for learning, demonstration and portfolio purposes.

Add a `LICENSE` file to the repository if you intend to grant others explicit permissions to use, modify or distribute the project.

---

## ⭐ Support

If you find this project useful, consider giving the repository a star.

**Thank you for visiting Fresh Farm Milk – Microservices Project!**
