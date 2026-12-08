# Gestion-Achat — International Procurement & Purchase Tracking Platform

Full-stack web application designed to digitize, centralize, and track international procurement and supply operations—from upstream purchase requests to purchase orders/contracts, chronological event logs, follow-up actions, lead-time calculations, alerts, and reporting—initially modeled on the **Appro International** workflow (`Journal suivi 2026 - Appro International`) and built for controlled multi-department expansion[cite: 2, 3, 4, 18].

---

## 🛠️ Tech Stack

* **Frontend:** Next.js, React.js[cite: 2, 12]
* **Backend:** Node.js, Express.js[cite: 2, 12]
* **ORM & Database:** Sequelize, MySQL[cite: 2, 12]
* **Authentication & Security:** JWT (JSON Web Tokens) / session & cookie controls (`HttpOnly`, `Secure`, `SameSite`), RBAC, `bcrypt` / `Argon2`[cite: 2, 13]
* **Scheduled Jobs & Notifications:** `node-cron`, in-app notifications, SMTP email workflows[cite: 13, 18]

---

## 📂 Project Architecture

```text
gestion-achat/
├── backend/
│   └── src/
│       ├── config/
│       ├── models/
│       ├── migrations/
│       ├── seeders/
│       ├── routes/
│       ├── controllers/
│       ├── services/
│       │   ├── dossier.service.js
│       │   ├── journal.service.js
│       │   ├── action.service.js
│       │   ├── chronology.service.js
│       │   ├── alert.service.js
│       │   ├── dashboard.service.js
│       │   └── import.service.js
│       ├── validators/
│       ├── middlewares/
│       ├── jobs/
│       ├── utils/
│       └── tests/
├── frontend/
│   └── app/
│       ├── components/
│       ├── features/
│       │   ├── dossiers/
│       │   ├── journal/
│       │   ├── actions/
│       │   ├── dashboard/
│       │   └── settings/
│       └── lib/
│           └── services/
└── docs/
    ├── cahier-des-charges/
    ├── api/
    └── database/
