# CampaignFlow – Digital Marketing & Campaign Management System

A full-stack SaaS web application built for a college hackathon using **React.js + Vite**, **Node.js + Express**, **SQLite (`better-sqlite3`)**, **Recharts**, and **JWT + bcryptjs** authentication.

## Quick Start

1. **Install dependencies** (requires Node.js 18+):
   ```bash
   npm run install:all
   ```
2. **Configure environment** (optional—defaults work out of the box):
   Copy `.env.example` to `.env` and customize `JWT_SECRET` if desired.
3. **Run the application** (starts both Express API on `:5000` and Vite React app on `:5173`):
   ```bash
   npm run dev
   ```
4. **Run automated tests**:
   ```bash
   npm test
   ```

## Demo Credentials (Password: `Demo@123`)

| Role | Email | Permissions |
|---|---|---|
| **Business Owner** | `owner@campaignflow.io` | Full access to campaigns, budgets, approvals, leads, and reports |
| **Marketing Manager** | `manager@campaignflow.io` | Create/edit campaigns, approve/schedule content, record spend & metrics |
| **Content Creator** | `creator@campaignflow.io` | Draft content posts, submit for review, use AI Content Assistant |
| **Sales Team** | `sales@campaignflow.io` | View & update assigned leads, change lead status |

Public Lead Capture Form: `http://localhost:5173/enquiry`

## Known Limitations
- **Internal/Demo Scheduling:** Content marked as `Scheduled` is stored in the internal calendar and does not publish to external social media APIs.
- **Manual/Demo Metrics:** Performance snapshots (clicks, leads, conversions, revenue) are manually entered or seeded demo data.
- **Rule-Based AI Assistant:** Uses offline templates and keyword matching (no paid external LLM API).

## AI Tool Disclosure
This project was scaffolded and implemented with assistance from an AI coding assistant, with all business logic, database schema, role permissions, and documentation structured for hackathon demonstration.

See [docs/PROJECT_DOCS.md](docs/PROJECT_DOCS.md) for architecture, database model, API docs, wireframes, project report, 5-slide outline, 5-minute demo script, and HTTPS cloud deployment instructions.
