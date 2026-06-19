# Hi, I'm Arin Romero 👋

I started programming in February 2025. No CS degree — just curiosity, discipline, and AI as a learning tool.

In a few months I went from zero to building and deploying two full-stack production ERPs. That's what I'm about.

---

## 🏗️ What I've built

### [HorecaSO ERP](https://github.com/ariinromeror/horecaso) — *live in production*
A full-stack multi-tenant SaaS ERP for the Spanish hospitality industry (restaurants & bars).

- POS + Kitchen Display System + table map with split billing
- **Verifactu** — Spain's anti-fraud tax engine, SHA-256 hash-chained fiscal records, atomic with every payment
- Multi-tenant architecture — 8 independent roles, strict row-level isolation by `tenant_id`
- Inventory with FIFO costing, recipe/food-cost engine, Spanish payroll (SS/IRPF)
- AI invoice scanning (Groq Vision) + ML waste forecasting
- 122 backend files · 39 API routers · 42 PostgreSQL tables · deployed on Render + Vercel + Supabase

**👉 [Live demo](https://horeca-so.vercel.app/login)** — one-click role access, no credentials needed
[→ Repo](https://github.com/ariinromeror/horecaso) · [→ Technical docs](docs/REFERENCIA_TECNICA.md)

---

### [InfoCampus ERP](https://github.com/ariinromeror/infocampus-erp) — *live in production*
A full academic & financial management system for educational institutions.

- 6 independent role dashboards — Director, Coordinator, Professor, Student, Treasurer, Secretary
- FastAPI async backend · React 19 · PostgreSQL · JWT + RBAC authentication
- AI chatbot with real-time access to each user's own database context
- Financial engine with mora rules, scholarships, payment plans, and PDF generation
- Started with Django, migrated the entire backend to FastAPI with asyncpg

**👉 [Live demo](https://ariinromeror-infocampus-erp.vercel.app/login)**
*Backend on Render free tier — first load after idle may take 15–30 seconds.*

[→ Repo](https://github.com/ariinromeror/infocampus-erp) · [→ API docs](https://infocampus-backend.onrender.com/docs)

---

## 🛠️ Stack

| | |
|--|--|
| **Backend** | Python · FastAPI · Django · asyncpg |
| **Frontend** | React 19 · Vite · Tailwind CSS |
| **Database** | PostgreSQL · Supabase |
| **Auth** | JWT · RBAC · bcrypt |
| **AI** | Groq API (chat + vision) |
| **Deployment** | Render · Vercel · Gunicorn |

---

## 📍 Right now

- 🏗️ Building my third project
- 📖 Going deeper into testing, clean architecture, and system design
- 🎯 Looking for my first developer role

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
