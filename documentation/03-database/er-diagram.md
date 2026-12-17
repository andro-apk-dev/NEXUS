
# NEXUS — Entity Relationship Diagram

## 1. Purpose

This document defines the initial entity relationships for the NEXUS platform.

The diagram focuses on the Identity, Organization, Employee and Project domains.

Each microservice owns its entities and database.

## 2. Core ER Diagram

```mermaid
erDiagram
    ORGANIZATION{
        uuid organization_id PK
        string organization_name
        string organization_code
        string status
        timestamp created_at
    }
    
    DEPARTMENT{
        uuid department_id PK
        uuid organization_id
        string department_name
        string description
    }

    EMPLOYEE{
        uuid employee_id PK
        uuid organization_id
        uuid department_id 
        string employee_number
        string first_name
        string last_name
        string email
        date joining_date
        string employee_status
    }

    EMPLOYEE_SKILL {
        uuid employee_skill_id PK
        uuid employee_id
        string skill_name
        string proficiency_level
        int years_experience
    }

    PROJECT {
        uuid project_id PK
        uuid organization_id
        string project_name
        string project_status
        date start_date
        date end_date
        decimal budget
    }

    PROJECT_TASK {
        uuid task_id PK
        uuid project_id
        string task_name
        string task_status
        date due_date
    }

    RESOURCE_ALLOCATION {
        uuid allocation_id PK
        uuid employee_id
        uuid project_id
        date allocation_start
        date allocation_end
        decimal allocation_percentage
    }

    ORGANIZATION ||--o{ DEPARTMENT : contains
    ORGANIZATION ||--o{ EMPLOYEE : employs
    DEPARTMENT ||--o{ EMPLOYEE : assigns
    EMPLOYEE ||--o{ EMPLOYEE_SKILL : possesses
    ORGANIZATION ||--o{ PROJECT : own
    PROJECT ||--o{ PROJECT_TASK : contain
    EMPLOYEE ||--o{ RESOURCE_ALLOCATION : receives
    PROJECT ||--o{ RESOURCE_ALLOCATION : uses
```

## 3. Relationship Explanation

| Relationship | Cardinality |
|---|---|
| Organization → Department | One-to-Many |
| Organization → Employee | One-to-Many |
| Department → Employee | One-to-Many |
| Employee → EmployeeSkill | One-to-Many |
| Organization → Project | One-to-Many |
| Project → ProjectTask | One-to-Many |
| Employee → ResourceAllocation | One-to-Many |
| Project → ResourceAllocation | One-to-Many |

## 4. Important Design Decisions

1. Every entity has a UUID primary key.
2. Organization-owned entities carry an organization identifier.
3. Employee skills are stored separately to support multiple skills per employee.
4. ResourceAllocation represents the many-to-many relationship between employees and projects.
5. Cross-service identifiers are logical references, not cross-database foreign keys.
6. Unique constraints must protect employee numbers and organization-specific business identifiers.
7. Tenant authorization must be enforced in application services.

## 5. Future Extensions

- Employee certifications
- Project milestones
- Attendance records
- Leave requests
- Payroll records
- Budget and expense tracking
- Employee performance reviews
- AI resource recommendations
```
    