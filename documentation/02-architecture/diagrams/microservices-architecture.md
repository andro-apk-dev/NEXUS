
# NEXUS — Microservices Architecture

## 1. Purpose

This document describes the internal microservices architecture of the NEXUS Enterprise Workforce and Operations Platform.

## 2. Architecture Components

| Component | Responsibility |
|---|---|
| API Gateway | Routes incoming API requests |
| Identity Service | Manages users, roles and permissions |
| Organization Service | Manages organizations and departments |
| Employee Service | Manages employee profiles and skills |
| Project Service | Manages projects, tasks and milestones |
| Resource Service | Allocates employees to projects |
| Attendance Service | Manages attendance and leave |
| Finance Service | Manages budgets and financial records |
| Analytics Service | Generates business reports |
| Notification Service | Sends notifications |
| Audit Service | Records important system activities |
| AI Service | Provides intelligent predictions and recommendations |

## 3. Microservices Diagram

```mermaid
flowchart TB
    USER[Web Application - Angular]

    GATEWAY[API Gateway]

    USER --> GATEWAY

    subgraph BACKEND["NEXUS Backend - Spring Boot"]
        ID[Identity Service]
        ORG[Organization Service]
        EMP[Employee Service]
        PROJ[Project Service]
        RES[Resource Service]
        ATT[Attendance Service]
        FIN[Finance Service]
        ANA[Analytics Service]
        NOT[Notification Service]
        AUD[Audit Service]
    end

    subgraph MESSAGING["Event Messaging"]
        KAFKA[Apache Kafka]
    end

    subgraph DATA["Independent Data Stores"]
        DB1[(Identity DB)]
        DB2[(Organization DB)]
        DB3[(Employee DB)]
        DB4[(Project DB)]
        DB5[(Resource DB)]
        DB6[(Attendance DB)]
        DB7[(Finance DB)]
    end

    subgraph INTELLIGENCE["AI Platform"]
        AI[Python FastAPI AI Service]
    end

    GATEWAY --> ID
    GATEWAY --> ORG
    GATEWAY --> EMP
    GATEWAY --> PROJ
    GATEWAY --> RES
    GATEWAY --> ATT
    GATEWAY --> FIN
    GATEWAY --> ANA

    ID --> DB1
    ORG --> DB2
    EMP --> DB3
    PROJ --> DB4
    RES --> DB5
    ATT --> DB6
    FIN --> DB7

    ID <--> KAFKA
    ORG <--> KAFKA
    EMP <--> KAFKA
    PROJ <--> KAFKA
    RES <--> KAFKA
    ATT <--> KAFKA
    FIN <--> KAFKA
    ANA <--> KAFKA
    NOT <--> KAFKA
    AUD <--> KAFKA

    ANA --> AI
    RES --> AI
```

## 4. Architectural Principles

1. Each microservice owns its business logic.
2. Each microservice owns its data.
3. Services must not directly access another service's database.
4. REST APIs handle synchronous communication.
5. Kafka handles asynchronous event communication.
6. Services must be independently deployable.
7. Authentication and authorization must be enforced consistently.
8. AI recommendations require human approval for important business decisions.

## 5. Technology Stack

- Backend: Java 21 and Spring Boot
- Frontend: Angular and TypeScript
- API Gateway: Spring Cloud Gateway
- Database: PostgreSQL
- Messaging: Apache Kafka
- Cache: Redis
- Authentication: Keycloak
- AI: Python and FastAPI
- Containerization: Docker
- Orchestration: Kubernetes
