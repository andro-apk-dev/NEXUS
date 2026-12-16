
# NEXUS System Context Diagram

```mermaid
flowchart TB
    SA[Super Administrator]
    OA[Organization Administrator]
    HR[HR Manager]
    PM[Project Manager]
    FM[Finance Manager]
    EMP[Employee]
    AUD[Auditor]

    NEXUS[NEXUS Platform]

    IDP[Keycloak Identity Provider]
    EMAIL[Email Provider]
    AI[AI Intelligence Services]
    STORAGE[Object Storage]
    MON[Monitoring Platform]

    SA --> NEXUS
    OA --> NEXUS
    HR --> NEXUS
    PM --> NEXUS
    FM --> NEXUS
    EMP --> NEXUS
    AUD --> NEXUS

    NEXUS <--> IDP
    NEXUS --> EMAIL
    NEXUS <--> AI
    NEXUS <--> STORAGE
    NEXUS --> MON
```
