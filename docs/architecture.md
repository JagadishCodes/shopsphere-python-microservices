# ShopSphere Architecture

> Full architecture documentation will be completed in Phase 12.
> See Phase 1 artifact for the initial architecture diagram and explanation.

## Services Overview

| Service | Technology | Port | Responsibility |
|---|---|---|---|
| API Gateway | FastAPI | 8000 | Single entry point, request routing, auth forwarding |
| User Service | Django + DRF | 8001 | User registration, login, JWT, profiles, RBAC |
| Product Service | Django + DRF | 8002 | Products, categories, stock, search, filtering |
| Order Service | FastAPI | 8003 | Order creation, management, status tracking |
| Payment Service | FastAPI | 8004 | Payment simulation, refunds, payment history |

## Communication Pattern

All services communicate synchronously via HTTP in the initial implementation.
Message broker (RabbitMQ) will be introduced as a Phase 12+ extension.
