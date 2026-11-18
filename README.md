# Hi, I'm Arin Romero 👋

Full-Stack Developer focused on building robust, production-ready software solutions. Driven by architectural discipline, clean code, and solving complex business logic.

I specialize in developing high-availability systems, multi-tenant architectures, and secure financial/fiscal integrations.

---

## 🏗️ What I've built

### [HorecaSO ERP](https://github.com/ariinromeror/horecaso) — *personal project, deployed*
A full-stack multi-tenant SaaS ERP for the Spanish hospitality industry (restaurants & bars).

- **Verifactu-oriented fiscal records** — internal SHA-256 hash-chained record written in the same transaction as each payment (no AEAT submission; hash format pending validation).
- **Multi-tenant Architecture** — 8 independent roles with strict row-level isolation by `tenant_id`.
- **Advanced Core** — POS + Kitchen Display System, table map with split billing, inventory with FIFO costing, and Spanish payroll (SS/IRPF).
- **Scale** — 134 backend Python files · 165 REST endpoints · 45 PostgreSQL tables · 172 pytest test functions · deployed on Render + Vercel + Supabase.

**👉 [Live demo](https://horeca-so.vercel.app/login)** — one-click role access, no credentials needed
[→ Repo](https://github.com/ariinromeror/horecaso) · [→ Technical docs](docs/REFERENCIA_TECNICA.md)

---

### [InfoCampus ERP](https://github.com/ariinromeror/infocampus-erp) — *personal project, deployed*
A full academic & financial management system for educational institutions.

- **Role-Based Access Control** — 6 independent functional dashboards (Director, Coordinator, Professor, Student, Treasurer, Secretary).
- **Financial Engine** — Automated mora rules, scholarships, custom payment plans, and programmatic PDF generation.
- **Robust Integration** — Deployed with FastAPI async backend, React 19, PostgreSQL, and contextual data assistant.
- **Migration Experience** — Successfully migrated the entire monolithic backend from Django to async FastAPI with asyncpg.

**👉 [Live demo](https://ariinromeror-infocampus-erp.vercel.app/login)**
*Backend on Render free tier — first load after idle may take 15–30 seconds.*

[→ Repo](https://github.com/ariinromeror/infocampus-erp) · [→ API docs](https://infocampus-backend.onrender.com/docs)

---

## 🛠️ Stack

| | |
|--|--|
| **Backend** | Python · FastAPI · asyncpg · pytest (Django: earlier version) |
| **Frontend** | React 19 · Vite · Tailwind CSS |
| **Database** | PostgreSQL · Supabase |
| **Auth & Security** | JWT · RBAC · bcrypt |
| **Deployment** | Render · Vercel · Gunicorn |

---

## 📍 Right now

- 🏗️ Building a multi-tenant platform in TypeScript (Cloudflare Workers, Supabase RLS, CI with GitHub Actions); private for now.
- 📖 Deepening expertise in Clean Architecture, advanced System Design, and automated testing.
- 🎯 Open to developer roles (Python/FastAPI, full stack) in Spain.

---

## 📫 Let's connect

<a href="mailto:ariin.romeror@gmail.com">
  <img src="https://img.shields.io/badge/Email-D14836?style=for-the-badge&logo=gmail&logoColor=white" />
</a>
<a href="https://www.linkedin.com/in/arin-romero-606661129">
  <img src="https://img.shields.io/badge/LinkedIn-0077B5?style=for-the-badge&logo=linkedin&logoColor=white" />
</a>

---

<div align="center">
  <img src="https://github-readme-stats.vercel.app/api?username=ariinromeror&show_icons=true&theme=tokyonight&hide_border=true" />
</div>
