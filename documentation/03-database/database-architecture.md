
# NEXUS — Database Architecture

## 1. Overview

NEXUS uses PostgreSQL as its primary relational database.

The platform follows database-per-service ownership.

Each microservice owns and controls its data. Other services must access that data through APIs or asynchronous events rather than directly querying another service's database.

## 2. Database Ownership

| Microservice | Database |
|---|---|
| Identity Service | nexus_identity |
| Organization Service | nexus_organization |
| Employee Service | nexus_employee |
| Project Service | nexus_project |
| Resource Service | nexus_resource |
| Attendance Service | nexus_attendance |
| Finance Service | nexus_finance |
| Analytics Service | nexus_analytics |
| Audit Service | nexus_audit |

Notification Service will initially use its own persistence store, selected according to its requirements.

## 3. Database Technology

- Database: PostgreSQL
- ORM: Hibernate
- Persistence: Spring Data JPA
- Migration: Flyway
- Cache: Redis
- Database connectivity: JDBC

## 4. Database Design Principles

1. Every service owns its database schema and migrations.
2. Each entity must have a primary key.
3. Relationships must be explicitly defined.
4. Foreign keys are enforced within service-owned databases.
5. Cross-service relationships use identifiers rather than database foreign keys.
6. Appropriate indexes must be created for frequently queried columns.
7. Sensitive information must be protected.
8. Database migrations must be version-controlled.
9. Transactions should remain within service boundaries wherever possible.
10. Tenant isolation must be enforced in every tenant-scoped query.

## 5. Multi-Tenancy Strategy

NEXUS will initially use a shared PostgreSQL database infrastructure with logically separated service databases and tenant identifiers.

Every tenant-owned record must contain an organization identifier (`tenant_id`).

Database queries and authorization rules must ensure that one organization cannot access another organization's information.

## 6. Initial Core Entities

### Identity Service
- User
- Role
- Permission
- UserRole
- RolePermission

### Organization Service
- Organization
- Department
- OrganizationSettings

### Employee Service
- Employee
- EmployeeSkill
- Certification
- EmployeeCertification

### Project Service
- Project
- ProjectTask
- ProjectMilestone

### Resource Service
- ResourceAllocation
- AllocationHistory

### Attendance Service
- Attendance
- LeaveRequest
- LeaveBalance

### Finance Service
- Budget
- Expense
- PayrollRecord

## 7. Database Migration Strategy

Flyway will manage database schema changes.

Migration files will follow this naming convention:

V1__create_initial_schema.sql
V2__create_employee_tables.sql
V3__create_project_tables.sql

Migrations will be maintained separately for each microservice.

## 8. Future Improvements

- Read replicas for read-heavy workloads.
- Partitioning for high-volume transactional tables.
- Query performance monitoring.
- Automated database backups.
- Disaster recovery procedures.
- Encryption at rest and in transit.
