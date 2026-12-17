
# NEXUS — Database Schema Design

## 1. Naming Conventions

- Table names: lowercase snake_case.
- Column names: lowercase snake_case.
- Primary keys: entity_name_id.
- Foreign keys: referenced_entity_id.
- Indexes: idx_table_column.
- Unique constraints: uk_table_column.
- Check constraints: chk_table_condition.

## 2. Common Data Types

| Data | PostgreSQL Type |
|---|---|
| Primary identifiers | UUID |
| Names | VARCHAR(150) |
| Email | VARCHAR(255) |
| Descriptions | TEXT |
| Money | NUMERIC(15,2) |
| Percentages | NUMERIC(5,2) |
| Dates | DATE |
| Timestamps | TIMESTAMPTZ |
| Status | VARCHAR(30) |
| Boolean values | BOOLEAN |
| Experience in years | NUMERIC(4,1) |

## 3. Common Audit Columns

Tenant-owned business tables should include:

- created_at TIMESTAMPTZ NOT NULL
- updated_at TIMESTAMPTZ NOT NULL
- created_by UUID
- updated_by UUID
- tenant_id UUID NOT NULL

These columns support auditing and tenant isolation.

## 4. Primary Key Strategy

Use UUID primary keys for entities.

Example:

employee_id UUID PRIMARY KEY

UUIDs reduce identifier collision risks across independently managed services.

## 5. Constraint Strategy

### Unique Constraints

Examples:

- organization_code must be unique within an organization registry.
- employee_number must be unique within its organization.
- email uniqueness must follow the chosen account and tenant policy.

### Check Constraints

Examples:

- allocation_percentage must be greater than 0 and at most 100.
- budget must not be negative.
- end_date must not be earlier than start_date.

### Foreign Keys

Foreign keys will enforce relationships inside a service-owned database.

Cross-service relationships will use logical identifiers and application-level validation.

## 6. Indexing Strategy

Initial indexes should be considered for:

- tenant_id
- organization_id
- employee_number
- project_status
- employee_id
- project_id
- created_at

Composite indexes should follow actual query patterns, with tenant_id commonly included in tenant-scoped indexes.

## 7. Multi-Tenant Isolation

Every tenant-scoped query must enforce tenant boundaries.

The application must derive tenant identity from the authenticated security context, not blindly trust a tenant_id supplied by the client.

PostgreSQL Row-Level Security may be introduced as an additional protection layer.

## 8. Transaction Strategy

- Use ACID transactions within each microservice.
- Avoid distributed database transactions.
- Use Saga workflows for multi-service business processes when required.
- Use the Transactional Outbox Pattern for reliable event publishing.

## 9. Migration Strategy

Flyway will manage version-controlled database migrations.

Each microservice will maintain its own migration history.

Schema changes must be reviewed and tested before deployment.
