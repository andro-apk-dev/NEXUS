
# NEXUS Microservices Architecture

```mermaid
flowchart TB
    USER[Users]
    UI[Angular Frontend]
    GW[API Gateway]

    USER --> UI
    UI --> GW

    GW --> IAM[Identity Service]
    GW --> ORG[Organization Service]
    GW --> EMP[Employee Service]
    GW --> PROJ[Project Service]
    GW --> RES[Resource Service]
    GW --> ATT[Attendance Service]
    GW --> FIN[Finance Service]

    IAM --> KAFKA[(Kafka)]
    ORG --> KAFKA
    EMP --> KAFKA
    PROJ --> KAFKA
    RES --> KAFKA
    ATT --> KAFKA
    FIN --> KAFKA

    KAFKA --> ANA[Analytics Service]
    KAFKA --> NOTIF[Notification Service]
    KAFKA --> AUDIT[Audit Service]

    EMP --> PG1[(Employee DB)]
    PROJ --> PG2[(Project DB)]
    RES --> PG3[(Resource DB)]
    FIN --> PG4[(Finance DB)]
```
