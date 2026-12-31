# Quality Inspection Microservices

> A polyglot, microservices-based quality inspection (QA) system. Independent services written in **Java**, **Node.js**, and **Python** communicate through an API Gateway and asynchronous **RabbitMQ** messaging, each with its own database. The frontend is built in **React + TypeScript**, and the whole system is containerized with **Docker** and designed for a multi-server setup.

![Java 17](https://img.shields.io/badge/Java-17-ED8B00?style=flat&logo=openjdk&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat&logo=nodedotjs&logoColor=white)
![Python 3](https://img.shields.io/badge/Python-3-3776AB?style=flat&logo=python&logoColor=white)
![React](https://img.shields.io/badge/React-20232A?style=flat&logo=react&logoColor=61DAFB)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat&logo=typescript&logoColor=white)
![RabbitMQ](https://img.shields.io/badge/RabbitMQ-FF6600?style=flat&logo=rabbitmq&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat&logo=docker&logoColor=white)
![NGINX](https://img.shields.io/badge/NGINX-009639?style=flat&logo=nginx&logoColor=white)

---

## Overview

This project implements a system for managing the **quality inspection** process on a manufacturing line. Rather than a single monolith, functionality is split into independent services — each written in the language best suited to its job and owning its own database (*database-per-service*).

The core flow: an inspector logs a defect through the UI, the **Inspection Service** persists it and publishes an event to **RabbitMQ**, and the **Notification Service** fans that event out to the interested parties — the external **ERP** and **QA** systems.

## Architecture

Services are coordinated through a Node.js **API Gateway** and decoupled via a **RabbitMQ** message broker. Internal service-to-service calls use **HTTP/2**, event messaging uses **AMQP**, and each service talks to its database over **TCP**. An NGINX reverse proxy sits in front of the API Gateway and the gRPC services.


## Services

| Service | Language | Responsibility |
|---|---|---|
| **API Gateway** | Node.js | Single entry point; routes UI requests to the microservices. |
| **Inspection Service** | Java 17 | Runs part inspections and logs defects; owns the `ReportesInspecciones` DB. |
| **Product Catalog** | Java 17 | Manages the products that are manufactured and inspected; owns the `CatalogoProductos` DB. |
| **Defect Catalog** | Java 17 | Manages defect types; owns the `CatalogoDefectos` DB. |
| **Change Service** | Python 3 | Computes total cost of rejected parts by change type. |
| **Notification Service** | Python 3 | Subscribes to defect events and forwards them to ERP and QA. |
| **RabbitMQ Broker** | — | Asynchronous event messaging between services. |
| **Frontend** | React + TypeScript | Inspection and defect-logging UI. |
| **ERP System** | external | Receives defect notifications in the local ERP. |
| **QA System** | external | Receives defect notifications for QA decision-making. |

## Tech Stack

- **Backend:** Java 17, Node.js, Python 3
- **Frontend:** React + TypeScript
- **Messaging:** RabbitMQ (AMQP)
- **Reverse proxy:** NGINX
- **Inter-service communication:** gRPC over HTTP/2
- **Databases:** one dedicated database per service (database-per-service pattern)
- **Containerization:** Docker / Docker Compose
- **Deployment:** designed for a multi-server setup

## Deployment

Each service runs in its own Docker container. Containers are grouped into servers and orchestrated with per-server Docker Compose files:

- **Server 1** — Web tier: React UI, NGINX, API Gateway (Node.js) and the Change Service (Python).
- **Server 2** — Core services: Inspection, Product Catalog and Defect Catalog (Java 17), each with its database.
- **Server 3** — Messaging + notifications: RabbitMQ Broker and the Notification Service (Python).
- **External systems** — ERP and QA services.

### Setup before the first run

1. Copy each **.env.example** to **.env** in "APIGateway/", "ServicioCambio/" and "frontend/", and set your own BANXICO_TOKEN in "ServicioCambio/.env".
2. Run **mvn package** in "CatalogoProductos/", "CatalogoDefectos/" and "ServicioInspecciones/".
3. **Create the shared network:** docker network create red-global-despliegue.

## Project Structure

```
SistemaInspecciones/
├── APIGateway/              # API Gateway (Node.js)
├── BrokerRabbitMQ/          # RabbitMQ broker configuration
├── ServicioInspecciones/    # Inspection Service (Java 17)
├── CatalogoProductos/       # Product Catalog (Java 17)
├── CatalogoDefectos/        # Defect Catalog (Java 17)
├── ServicioCambio/          # Change Service (Python 3)
├── ServicioNotificaciones/  # Notification Service (Python 3)
├── ServicioQA/              # QA integration
├── SistemaERP/              # External ERP system
├── frontend/                # React + TypeScript application
├── nginx/                   # Reverse proxy configuration
└── docker-compose.*.yml     # Orchestration per server
```

## Insights

The building process involved:

- Designing a **polyglot microservices** system (Java, Node.js, Python) with clear service boundaries.
- The **database-per-service** pattern for data ownership and decoupling.
- **Event-driven** communication with RabbitMQ (publish/subscribe over AMQP).
- An **API Gateway** as a single, centralized entry point.
- **Containerizing** and orchestrating a distributed system with one Docker Compose file per server.
- Integrating with **external systems** (ERP and QA).

## Component Diagram
![Component Diagram](assets/architecture.png)
