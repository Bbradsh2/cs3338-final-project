# CS3338 Final Project: Crane & Plush Inventory System (CPIS)

**Jira board:** https://cs-3338-group-2.atlassian.net/jira/software/projects/CPIS/boards/73/backlog
**Full user manual:** [`README.tex`](README.tex)

## Project Description
CPIS is an inventory tracking website for an arcade. It tracks prizes inside crane machines, storage inventory, shipments, item identifiers (SKU and barcode), categories, user permissions and activity logs.

**Tech stack:** React (Vite) served by NGINX, Node.js + Express, PostgreSQL 16, Docker Compose. Testing with Jest/Playwright, tracked in TestRail.

## Objectives (by Snapshot)
| Snapshot | Objective |
|---|---|
| 1 - Start | Base framework (React, Express, PostgreSQL, Docker). Sign-in with four roles (Admin, Manager, Technician, Viewer). Prize catalog with SKU, barcode and categories. Storage inventory. Crane machines with restock and prizes won. |
| 2 - Checkpoint 1 | Suppliers and shipments, receiving shipments into storage, activity log. |
| 3 - Checkpoint 2 | Reports dashboard, low-stock alerts, barcode scanning, CSV export. |
| 4 - Due date | Full test pass in TestRail, final documents, future work. |

## Goals and Why It Matters
- **Know what is in each machine.** Paper counts go out of date fast. CPIS updates storage and machine counts together on every restock.
- **Stop prizes from going missing.** Every change is tied to a user and saved in the activity log.
- **Re-order on time.** Low-stock alerts and reports show what is running out before machines go empty.
- **Control prize cost.** Seeing how many prizes each machine pays out helps managers set machines fairly.

## Installation
Requirements: Git and Docker Desktop.

```bash
git clone https://github.com/Bbradsh2/cs3338-final-project.git
cd cs3338-final-project
cp .env.example .env        # then set the passwords in .env
docker compose up -d --build
```

Open http://localhost:8080 and sign in with the starter admin account (`admin@cpis.local` / `admin`). Change that password right away.

Stop with `docker compose down` (data is kept). `docker compose down -v` also deletes the data.

## Documents
| Document | Location |
|---|---|
| Software Requirements Specification | `docs/Software_Requirement_Specification/` |
| Software Design Document | `docs/Software_Design_Document/` |
| Design Specification | `docs/Design_Spec/design_spec.tex` |
| User Manual | `README.tex` |
| Docker Compose | `docker-compose.yml` |
