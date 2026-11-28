# ShopSphere 🛒

> A real-world E-Commerce Backend built with Python Microservices

**ShopSphere** is a production-inspired e-commerce backend platform built with Django, Django REST Framework, FastAPI, PostgreSQL, and Docker. The project follows a microservices architecture with five independent services.

> ⚠️ **This README is built phase by phase.** Full documentation will be complete at Phase 12.

---

## 📌 Project Status

| Phase | Topic | Status |
|---|---|---|
| Phase 1 | Architecture, folder structure, environment setup | ✅ Complete |
| Phase 2 | Python fundamentals | 🔜 Next |
| Phase 3 | PostgreSQL and database design | ⏳ Pending |
| Phase 4 | User Service (Django + DRF) | ⏳ Pending |
| Phase 5 | Product Service (Django + DRF) | ⏳ Pending |
| Phase 6 | Order Service (FastAPI) | ⏳ Pending |
| Phase 7 | Payment Service (FastAPI) | ⏳ Pending |
| Phase 8 | API Gateway + service communication | ⏳ Pending |
| Phase 9 | Error handling, security | ⏳ Pending |
| Phase 10 | Docker and Docker Compose | ⏳ Pending |
| Phase 11 | Testing, Postman, Swagger | ⏳ Pending |
| Phase 12 | Final documentation and GitHub | ⏳ Pending |

---

## 🏗️ Architecture (Summary)

Five independent services, each with its own database:

| Service | Framework | Port | Database |
|---|---|---|---|
| API Gateway | FastAPI | 8000 | — |
| User Service | Django + DRF | 8001 | shopsphere_users |
| Product Service | Django + DRF | 8002 | shopsphere_products |
| Order Service | FastAPI | 8003 | shopsphere_orders |
| Payment Service | FastAPI | 8004 | shopsphere_payments |

See [docs/architecture.md](docs/architecture.md) for the full architecture diagram.

---

## 🧰 Technology Stack

- **Python 3.12**, **Django 5.1**, **DRF 3.15**, **FastAPI 0.115**
- **PostgreSQL 16** (local installation)
- **SQLAlchemy 2.0** + **Alembic 1.13**
- **JWT Authentication** (PyJWT 2.8)
- **Docker** + **Docker Compose**
- **Pytest 8**, **Postman**, **Swagger/OpenAPI**

---

*Full README coming in Phase 12.*
