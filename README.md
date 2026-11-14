<div align="center">

# Smart City Intelligent Decision Support System

### Backend Services

![Python](https://img.shields.io/badge/Python-3.13-3776AB?style=for-the-badge&logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white)
![Supabase](https://img.shields.io/badge/Supabase-3ECF8E?style=for-the-badge&logo=supabase&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white)
![Services](https://img.shields.io/badge/Microservices-5-FF6F00?style=for-the-badge)
![Status](https://img.shields.io/badge/Status-Active-brightgreen?style=for-the-badge)

*Five cooperating microservices that power routing, resource allocation, network analysis, decision making and waste route optimization for a smart city.*

</div>

---

## Overview

The Intelligent Decision Support System (IDSS) backend is split into five independent FastAPI services that share a common Supabase database and a small shared library. Each service owns one algorithmic concern and can be developed, tested and run on its own.

| | |
| --- | --- |
| ![Language](https://img.shields.io/badge/Language-Python-3776AB) | Python 3.13.x |
| ![Framework](https://img.shields.io/badge/Framework-FastAPI-009688) | REST APIs with automatic docs |
| ![Database](https://img.shields.io/badge/Database-Supabase-3ECF8E) | Hosted PostgreSQL |

---

## Services and Ports

| Task | Service | Port | Badge |
| :-- | :-- | :-: | :-: |
| Task 1 | Route Optimization | `8001` | ![8001](https://img.shields.io/badge/8001-Route-2196F3) |
| Task 2 | Resource Allocation | `8002` | ![8002](https://img.shields.io/badge/8002-Resource-9C27B0) |
| Task 3 | Network Analysis | `8003` | ![8003](https://img.shields.io/badge/8003-Network-FF9800) |
| Task 4 | Intelligent Decision | `8004` | ![8004](https://img.shields.io/badge/8004-Decision-E91E63) |
| Task 5 | Waste Route Optimization | `8005` | ![8005](https://img.shields.io/badge/8005-Waste-4CAF50) |

---

## Project Structure

```text
Backend-Intelligent-Decision-Support-System/
|
|-- README.md
|-- .gitignore
|-- .python-version
|-- .env.example
|-- run_all_services.py
|
|-- shared/                      Common code used by every task
|   |-- config/                  Supabase client configuration
|   |-- models/                  Location and road models
|   |-- repositories/            Shared database access
|   `-- utils/                   Timing and response helpers
|
|-- sql/                         Schema, seed data and per task queries
|
|-- task1-route-service/         Route Optimization
|-- task2-resource-service/      Resource Allocation
|-- task3-network-service/       Network Analysis
|-- task4-decision-service/      Intelligent Decision
`-- task5-optimization-service/  Waste Route Optimization
```

Every service follows the same internal layout:

```text
app/
|-- main.py          Application entry point
|-- api/             FastAPI endpoints
|-- config/          Settings and configuration
|-- models/          Request, response and data models
|-- repositories/    Supabase and database operations
|-- services/        Application logic
|-- algorithms/      Algorithm implementations
`-- utils/           Helper functions
tests/               Automated tests
```

### Folder Purpose

| Folder | Purpose |
| :-- | :-- |
| `api/` | FastAPI endpoints |
| `config/` | Application and Supabase configuration |
| `models/` | Request, response and data models |
| `repositories/` | Supabase and database operations |
| `services/` | Application logic |
| `algorithms/` | Algorithm implementations |
| `utils/` | Helper functions |
| `tests/` | Testing |
| `shared/` | Common code shared between tasks |

---

## Getting Started

### 1. Configure Supabase

Copy `.env.example` to `.env` in the backend root and fill in your own values:

```env
SUPABASE_URL=https://your-project.supabase.co
SUPABASE_KEY=your_supabase_key_here
```

### 2. Load the database

Run the following script in the Supabase SQL editor:

```text
sql/all_in_one.sql
```

Prefer smaller files? Use `schema.sql`, `seed.sql` and the per task query files instead.

### 3. Install dependencies

Each task has its own virtual environment and requirements file:

```powershell
cd task1-route-service
python -m venv .venv
.venv\Scripts\activate
pip install -r requirements.txt
```

Repeat for the other task folders.

### 4. Start every service

```powershell
python run_all_services.py
```

### 5. Verify the services

| Service | Health check |
| :-- | :-- |
| Route | http://localhost:8001/health |
| Resource | http://localhost:8002/health |
| Network | http://localhost:8003/health |
| Decision | http://localhost:8004/health |
| Waste | http://localhost:8005/health |

### 6. Start the frontend

In the frontend project folder:

```powershell
npm install
npm run dev
```

Then open http://localhost:5173

---

## Team Rules

![Rule](https://img.shields.io/badge/Never-Push%20to%20main-red?style=flat-square)
![Rule](https://img.shields.io/badge/Never-Commit%20.env-red?style=flat-square)
![Rule](https://img.shields.io/badge/Always-Use%20a%20branch-blue?style=flat-square)
![Rule](https://img.shields.io/badge/Always-Open%20a%20PR-blue?style=flat-square)

- Do not push directly to the `main` branch.
- Create your own branch from the latest `main` branch.
- Work only inside your assigned task folder.
- Follow the given project structure.
- Each task must have its own `.venv`, using Python 3.13.x.
- Do not push `.venv` or `.env`. Push `.env.example` and `requirements.txt`.
- Add comments and docstrings for important functions.
- Keep database operations in `repositories/`, algorithms in `algorithms/`, application logic in `services/` and endpoints in `api/`.
- Test your work before pushing.
- Open a Pull Request to merge your branch into `main`.
- Discuss with the team before changing anything inside `shared/` or shared Supabase tables.

---

<div align="center">

![Built with](https://img.shields.io/badge/Built%20with-Python%20%2B%20FastAPI-3776AB?style=flat-square)
![Powered by](https://img.shields.io/badge/Powered%20by-Supabase-3ECF8E?style=flat-square)

</div>
