<div align="center">

<pre>
╔══════════════════════════════════════════════════════╗
║                                                      ║
║        🐟  D A I N G  G R A D E R  W E B  🐟        ║
║                                                      ║
║           Dried Fish Quality Grading System          ║
║                                                      ║
╚══════════════════════════════════════════════════════╝
</pre>

![Made with React](https://img.shields.io/badge/React-18-61DAFB?style=for-the-badge&logo=react&logoColor=white&labelColor=1e3a5f)
![TypeScript](https://img.shields.io/badge/TypeScript-5-3178C6?style=for-the-badge&logo=typescript&logoColor=white&labelColor=1e3a5f)
![FastAPI](https://img.shields.io/badge/FastAPI-Python-009688?style=for-the-badge&logo=fastapi&logoColor=white&labelColor=1e3a5f)
![MongoDB](https://img.shields.io/badge/MongoDB-Database-47A248?style=for-the-badge&logo=mongodb&logoColor=white&labelColor=1e3a5f)
[![Deployed on Vercel](https://img.shields.io/badge/Deployed-Vercel-000000?style=for-the-badge&logo=vercel&logoColor=white&labelColor=1e3a5f)](https://daing-grader-web.vercel.app)

**🌐 Deployed on Vercel → [daing-grader-web.vercel.app](https://daing-grader-web.vercel.app)**

</div>

---

## 〰️ About the Project

**DaingGrader** is a web-based system for grading the quality of *daing* (Filipino dried fish) using AI-powered image analysis. It was developed as a capstone project, paired with a companion mobile app.

The system analyzes uploaded photos of dried fish and grades them based on **color consistency** and **mold detection**, powered by a custom-trained YOLOv8 model.

Beyond grading, it functions as a full platform — with a marketplace for sellers, a community forum, educational resources about daing varieties, and a complete admin panel.

---

## 🌊 Features

```
┌─────────────────────────────────────────────────────────┐
│                                                         │
│   🤖  AI Grading        Upload a photo, get a grade    │
│   🛒  Marketplace       Buy & sell dried fish online   │
│   📊  Analytics         Sales, scan trends, reports    │
│   👥  Community Forum   Discuss, post, engage          │
│   🐠  About Daing       Learn about daing varieties    │
│   📚  Publications      Local & foreign research       │
│   🏪  Seller Portal     Manage listings & earnings     │
│   🛡️  Admin Panel       Full system management         │
│                                                         │
└─────────────────────────────────────────────────────────┘
```

### User Roles

| Role | Access |
|---|---|
| **User** | Grade fish, browse market, cart & checkout, forum, wishlist |
| **Seller** | Dashboard, product listings, orders, reviews, discounts, earnings |
| **Admin** | Users, orders, posts, scans, audit logs, discounts, payouts |

---

## 🔧 Tech Stack

### Frontend
```
daing-grader-web/
├── React 18 + TypeScript
├── Vite (bundler)
├── Tailwind CSS (styling)
├── Mantine v8 (component library)
├── React Router v6 (routing)
├── Firebase (authentication)
├── PayMongo (payments)
├── Recharts + Tremor (charts)
├── TanStack Table (data tables)
├── Framer Motion (animations)
├── jsPDF + ExcelJS (export)
└── Axios (HTTP client)
```

### Backend
```
backend/
├── FastAPI + Uvicorn (Python)
├── MongoDB + PyMongo (database)
├── Firebase Admin SDK (auth verification)
├── YOLOv8 / Ultralytics (AI model)
├── OpenCV + NumPy (image processing)
├── Cloudinary (image storage)
├── PayMongo (payment processing)
├── ReportLab (PDF generation)
└── python-jose (JWT)
```

### AI Module
```
backend/ai/
├── model.py          — YOLOv8 inference
├── color_analysis.py — color consistency grading
├── mold_analysis.py  — mold detection
└── drawing.py        — annotated result images
```

---

## 🗂️ Project Structure

```
daingGraderWeb/
├── 📁 daing-grader-web/       # Frontend (React + Vite)
│   ├── src/
│   │   ├── pages/             # All route pages
│   │   │   ├── seller/        # Seller portal pages
│   │   │   └── Admin*.tsx     # Admin pages
│   │   ├── components/        # Reusable UI components
│   │   ├── services/          # API, auth, Firebase, PayMongo
│   │   ├── contexts/          # Auth, Toast context providers
│   │   ├── data/              # Static data (daing types, etc.)
│   │   └── utils/
│   ├── vercel.json            # SPA rewrite config
│   └── package.json
│
├── 📁 backend/                # Backend (FastAPI + Python)
│   ├── ai/                    # AI grading modules
│   ├── server.py              # Main FastAPI app
│   ├── mongodb.py             # Database connection
│   ├── paymongo.py            # Payment logic
│   ├── auth_web.py            # Auth routes
│   ├── payment_web.py         # Payment routes
│   ├── contact_web.py         # Contact form
│   ├── email_sender.py        # Email notifications
│   ├── best.pt                # Trained YOLOv8 model
│   └── requirements.txt
│
├── backend.zip                # Backend archive
└── daing-grader-web.zip       # Frontend archive
```

---

## 🚀 Running Locally

### Frontend

```bash
cd daing-grader-web
npm install
npm run dev
```

Runs on `http://localhost:5173`

### Backend

```bash
cd backend
pip install -r requirements.txt
# copy .env.example to .env and fill in your keys
cp .env.example .env
uvicorn server:app --reload
```

Runs on `http://localhost:8000`

### Environment Variables

Create a `.env` file inside `backend/` based on `.env.example`. Required keys include:

```
MONGODB_URI=
FIREBASE_CREDENTIALS=
CLOUDINARY_CLOUD_NAME=
CLOUDINARY_API_KEY=
CLOUDINARY_API_SECRET=
PAYMONGO_SECRET_KEY=
JWT_SECRET=
```

For the frontend, create `daing-grader-web/.env`:

```
VITE_API_URL=http://localhost:8000
VITE_PAYMONGO_PUBLIC_KEY=
```

---

## 🌐 Deployment

The frontend is deployed on **Vercel**, connected to this repository with `daing-grader-web/` as the project root.

The backend is hosted separately and accessed via the `VITE_API_URL` environment variable set in the Vercel project settings.

---

## 📖 Context

This is a capstone project built for academic requirements. The system has two parts:

- **Web** (this repo) — built by [@nxough13](https://github.com/nxough13)
- **Mobile app** — built by the team leader

The project focuses on helping fish vendors and buyers assess the quality of *daing* (dried fish) quickly and objectively using computer vision.

---

<div align="center">

<pre>
🐟 ～～～～～～～～～～～～～～～～～～～～～～～ 🐟
      DaingGrader — Dried Fish Quality Grading
🐟 ～～～～～～～～～～～～～～～～～～～～～～～ 🐟
</pre>

**🌐 Deployed on Vercel → [daing-grader-web.vercel.app](https://daing-grader-web.vercel.app)**

</div>
