# CS3338 Final Project: Crane & Plush Inventory System (CPIS)

**Jira board:** https://cs-3338-group-2.atlassian.net/jira/software/projects/CPIS/boards/73/backlog
**Full user manual:** [`README.tex`](README.tex)

## Project Description
CPIS is an inventory tracking website for an arcade. It tracks prizes, crane machines, storage locations and inventory quantities, incoming shipments, transfers between locations, user accounts and permissions, and an activity log of every change.

**Tech stack:** React (Vite) served by NGINX, Node.js + Express, PostgreSQL 16, Docker Compose. Testing with Jest/Playwright, tracked in TestRail.

## Objectives (by Snapshot)
| Snapshot | Objective |
|---|---|
| 1 - Core Inventory System | Requirements and architecture. Register and manage prizes, crane machines, storage locations and inventory quantities. |
| 2 - Inventory Operations and Shipment Tracking | Register shipments (storage updates automatically), transfer prizes between locations, update counts with date and time, inventory history. |
| 3 - User Management, Security and Activity Logging | Login and logout, user accounts, roles and permissions, activity log. |
| 4 - System Refinement and Future Work | Review the whole system, quality and security; finish the documents; future work. No new features. |

## Goals and Why It Matters
- **Know what is in each machine.** Paper counts go out of date fast. CPIS shows every prize's quantity in every location, plus the total.
- **Keep counts correct.** Shipments add to storage automatically, and transfers take from one place and add to the other.
- **Stop prizes from going missing.** Every change is saved with the date, time and user.
- **Control who can do what.** Accounts and roles limit what each user can change.

## Installation
Requirements: Git and Docker Desktop.

```bash
git clone https://github.com/Bbradsh2/cs3338-final-project.git
cd cs3338-final-project
cp .env.example .env        # then set the passwords in .env
docker compose up -d --build
```

Open http://localhost:8080 and sign in with the administrator account the team set up.

Stop with `docker compose down` (data is kept). `docker compose down -v` also deletes the data.

## Documents

## Documents

| Document | Location |
|---|---|
| Software Design Document (SDD) | [SSD](docs/SSD/) |
| Software Requirements Specification (SRS) | [SRS](docs/SRS/) |
| User Manual | [README.tex](README.tex) |
| Design Specification | [Design Spec](docs/Design_Spec/) |
| Snapshot Objectives | [Snapshot Objectives](docs/Sanpshot_Objectives/) |
| TestRail Documents | [TestRail Reports](docs/TestRail/) |
| Workflow Diagram | [Workflow Diagram](docs/Workflow_Diagram/) |
| Jira Project | [Jira Board](docs/Jira/jira-link.txt) |
| Docker Compose | [docker-compose.yml](docker-compose.yml) |
| Final Presentation | [YouTube Video](https://youtu.be/dFa28PcXNms) |
