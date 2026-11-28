# ShopSphere Database Design

> Full database design documentation will be completed in Phase 3.

## Databases

| Database | Used By | ORM |
|---|---|---|
| shopsphere_users | User Service | Django ORM |
| shopsphere_products | Product Service | Django ORM |
| shopsphere_orders | Order Service | SQLAlchemy + Alembic |
| shopsphere_payments | Payment Service | SQLAlchemy + Alembic |

## Design Principles

- Each service owns its own database (database-per-service pattern)
- Cross-service references use service IDs (not foreign keys across databases)
- UUIDs used as primary keys where appropriate
- All tables include `created_at` and `updated_at` timestamps
- Proper indexes and unique constraints defined per table
