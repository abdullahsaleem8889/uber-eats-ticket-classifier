# 🍔 Uber Eats Complaint AI
### Enterprise-Grade Intelligent Complaint Management System

[![Python](https://img.shields.io/badge/Python-3.10+-blue?logo=python)](https://python.org)
[![Flask](https://img.shields.io/badge/Flask-3.0+-black?logo=flask)](https://flask.palletsprojects.com)
[![scikit-learn](https://img.shields.io/badge/scikit--learn-1.3+-orange?logo=scikit-learn)](https://scikit-learn.org)
[![SQLite](https://img.shields.io/badge/Database-SQLite-lightblue?logo=sqlite)](https://sqlite.org)
[![License](https://img.shields.io/badge/License-MIT-green)](LICENSE)

---

## 📋 Table of Contents

- [Overview](#-overview)
- [Key Features](#-key-features)
- [System Architecture](#-system-architecture)
- [Project Structure](#-project-structure)
- [Core Modules](#-core-modules)
- [API Reference](#-api-reference)
- [Decision Engine Logic](#-decision-engine-logic)
- [Fraud Detection System](#-fraud-detection-system)
- [Admin Dashboard](#-admin-dashboard)
- [Installation & Setup](#-installation--setup)
- [Configuration](#-configuration)
- [Role-Based Access Control](#-role-based-access-control)
- [SLA Management](#-sla-management)
- [Tech Stack](#-tech-stack)

---

## 🌟 Overview

**Uber Eats Complaint AI** is a full-stack, production-ready complaint management platform that automates the classification, fraud detection, and resolution of customer complaints using a **Hybrid AI Decision Engine** — combining deterministic policy rules with machine learning predictions.

The system is designed to handle real-world complaint scenarios with high accuracy, flagging potential abuse, assigning SLA deadlines, notifying customers via email, and providing a rich Admin dashboard for operations teams.

> Built as a final academic project demonstrating end-to-end applied AI, backend engineering, and intelligent systems design.

---

## ✨ Key Features

| Feature | Description |
|---|---|
| 🤖 **Hybrid AI Engine** | Policy rules take priority; ML model fills gaps; fallback escalation handles unknowns |
| 🧠 **Complaint Intelligence** | Severity classification, root cause detection, multi-issue parsing, sentiment analysis |
| 🚨 **Fraud Detection** | Multi-signal abuse scoring with weighted risk flags and risk tiers |
| 👤 **Customer History** | Risk tiering (VIP → Flagged), refund rate tracking, complaint pattern analysis |
| 📊 **Admin Dashboard** | Real-time analytics, complaint management, customer profiles, batch processing |
| 📧 **Email Notifications** | SMTP-based automated decision emails sent to customers |
| 📦 **Batch Processing** | CSV upload for bulk complaint classification |
| 📎 **Evidence Upload** | Photo/document evidence attached to complaints |
| 🔒 **Role-Based Auth** | Admin, Agent, and Viewer access levels |
| ⏱️ **SLA Tracking** | Priority-based response deadlines (Critical → Low) |
| 📈 **Explainability** | Each decision includes confidence score, source, and human-readable reason |
| 🗃️ **Audit Trail** | Full complaint lifecycle tracked in SQLite with feedback loop |

---

## 🏗️ System Architecture

```
┌─────────────────────────────────────────────────────────────────┐
│                        Flask Web Application                     │
│                                                                  │
│   ┌──────────┐    ┌─────────────────────────────────────────┐   │
│   │ Customer │───▶│         /api/classify  (POST)           │   │
│   │   UI     │    │   Complaint Intake & Processing Layer   │   │
│   └──────────┘    └──────────────────┬──────────────────────┘   │
│                                      │                           │
│              ┌───────────────────────▼─────────────────────┐    │
│              │           Hybrid Decision Engine             │    │
│              │                                              │    │
│              │  1. Policy Rules (policy_rules_base.json)    │    │
│              │       ↓ (if no rule matches)                 │    │
│              │  2. ML Classifier (complaint_classifier.pkl) │    │
│              │       ↓ (if model unavailable)               │    │
│              │  3. Default Escalation Fallback              │    │
│              └────────┬──────────────────────┬─────────────┘    │
│                       │                      │                   │
│          ┌────────────▼──────┐  ┌────────────▼──────────────┐   │
│          │ ComplaintIntelligence│ │     FraudDetector         │   │
│          │  • Severity Level  │  │  • Risk Score (0-100)     │   │
│          │  • Root Cause      │  │  • Abuse Flags            │   │
│          │  • Issue Categories│  │  • Customer Risk Tier     │   │
│          │  • Sentiment Score │  └───────────────────────────┘   │
│          └────────────────────┘                                  │
│                       │                                          │
│              ┌────────▼──────────────────────┐                  │
│              │         AuditDB (SQLite)       │                  │
│              │  complaints / feedback /       │                  │
│              │  customers tables + indexes    │                  │
│              └───────────────────────────────┘                  │
└─────────────────────────────────────────────────────────────────┘
```

---

## 📁 Project Structure

```
Uber-eats-final-project/
│
├── main.py                        # Flask app, all routes, startup logic
│
├── core/
│   ├── __init__.py
│   ├── hybrid_engine.py           # Hybrid AI decision engine (rules + ML)
│   ├── intelligence.py            # NLP analysis: severity, root cause, sentiment
│   ├── fraud_detector.py          # Fraud/abuse scoring system
│   ├── customer_history.py        # Customer risk profiling & history
│   ├── audit.py                   # SQLite DB (complaints, feedback, customers)
│   └── mailer.py                  # SMTP email notification service
│
├── policies/
│   └── policy_rules_base.json     # Business rules (v2.0, 6 rules loaded at startup)
│
├── models/
│   └── complaint_classifier.pkl   # Trained scikit-learn ML model (joblib)
│
├── data/
│   └── complaints.db              # SQLite database (auto-created)
│
├── templates/
│   ├── index.html                 # Customer complaint submission UI
│   ├── error.html                 # Error page
│   └── admin/
│       ├── base.html              # Admin layout base
│       ├── dashboard.html         # Overview analytics
│       ├── complaints.html        # Complaint management table
│       ├── analytics.html         # Charts & trend analysis
│       ├── customers.html         # Customer profile viewer
│       ├── batch.html             # Batch CSV upload interface
│       └── settings.html          # App configuration panel
│
├── static/
│   ├── style.css                  # Global stylesheet
│   └── uploads/                   # Evidence file storage
│
├── logs/
│   └── app.log                    # Application logs (auto-created)
│
├── .env.example                   # Environment variable template
├── requirements.txt               # Python dependencies
└── .gitignore
```

---

## 🧩 Core Modules

### 1. `HybridEngine` — `core/hybrid_engine.py`

The central decision-making component. Processes every complaint through a **3-tier priority system**:

```
Priority 1 → Policy Rules   (deterministic, high confidence)
Priority 2 → ML Classifier  (probabilistic, scikit-learn model)
Priority 3 → Escalate       (safe fallback for unknown cases)
```

**Outputs per decision:**
```json
{
  "decision":   "refund | deny | escalate",
  "confidence": 0.85,
  "source":     "policy | ml | system",
  "reason":     "Human-readable explanation",
  "rule_id":    "R-WRONG-ITEM",
  "category":   "wrong_item"
}
```

**Rule matching** supports operators: `eq`, `ne`, `gt`, `gte`, `lt`, `lte`, `in`, `contains`

**ML features used:**
- `order_status` — complaint category
- `refund_history_30d` — past refund count
- `handoff_photo` — delivery photo present
- `courier_rating` — driver rating score

---

### 2. `ComplaintIntelligence` — `core/intelligence.py`

NLP-based complaint analysis using **regex pattern matching**:

| Analysis | What It Does |
|---|---|
| **Severity Classification** | Labels: `critical`, `high`, `medium`, `low` |
| **Issue Category Detection** | `late_delivery`, `missing_delivery`, `wrong_item`, `damaged_item`, `driver_issue`, `overcharge` |
| **Root Cause Analysis** | Restaurant error, courier fault, platform/app issue |
| **Sentiment Analysis** | Detects frustration, anger, neutral tone from complaint text |
| **Complaint Rewriting** | Reformats customer text into a structured, professional complaint |
| **Multi-Issue Handling** | Detects and handles complaints containing multiple issues |

**Critical severity triggers include:** food poisoning, allergic reaction, hospital, contaminated, unsafe.

---

### 3. `FraudDetector` — `core/fraud_detector.py`

A **weighted risk scoring engine** (0–100 scale):

| Flag | Weight | Trigger |
|---|---|---|
| `excessive_complaints` | 25 pts | > 3 complaints in 30 days |
| `burst_activity` | 20 pts | > 2 complaints in 24 hours |
| `high_refund_rate` | 25 pts | Refund rate > 60% |
| `very_new_account` | 15 pts | Account age < 7 days |
| `high_value_pattern` | 15 pts | High-value orders with complaint history |

**Risk Labels:** `normal` (0–30) → `elevated` (31–60) → `high_risk` (61–80) → `critical` (81–100)

Fully configurable thresholds and weights via constructor injection.

---

### 4. `CustomerHistory` — `core/customer_history.py`

Tracks every customer's complaint lifecycle and assigns **risk tiers**:

| Tier | Criteria |
|---|---|
| `vip` | 50+ orders, < 2% complaint rate |
| `trusted` | 20+ orders, < 5% complaint rate |
| `normal` | Default tier |
| `watch` | Up to 30% complaint rate |
| `flagged` | Above thresholds, repeated abuse signals |

---

### 5. `AuditDB` — `core/audit.py`

SQLite database with **3 tables** and **5 indexes** for fast querying:

**Tables:**
- `complaints` — Full complaint record including decision, confidence, fraud score, SLA deadline
- `feedback` — Human override log (original vs corrected decision)
- `customers` — Aggregated customer stats and risk tier

**Indexes:** customer_id, timestamp, decision, severity, complaint_id (feedback)

---

## 🔌 API Reference

### Complaint Classification
```
POST /api/classify
```
**Request Body:**
```json
{
  "complaint_text": "My order was 1 hour late and food was cold",
  "order_id":       "UE-10021",
  "customer_id":    "CUST-001",
  "order_status":   "late_delivery",
  "courier_rating": 3.5,
  "handoff_photo":  false,
  "order_value":    18.50,
  "customer_email": "user@example.com"
}
```
**Response:** Decision, confidence, fraud assessment, severity, SLA deadline, explanation factors.

---

### Other Endpoints

| Method | Endpoint | Description | Auth |
|---|---|---|---|
| `POST` | `/api/classify` | Classify a single complaint | Public |
| `POST` | `/api/batch/classify` | Bulk classify via CSV upload | Agent+ |
| `POST` | `/api/upload/evidence` | Upload photo/PDF evidence | Public |
| `POST` | `/api/feedback` | Submit human override/correction | Agent+ |
| `GET`  | `/api/analytics/overview` | Summary stats | Admin |
| `GET`  | `/api/analytics/timeseries` | Decision trends over time | Admin |
| `GET`  | `/api/analytics/root-causes` | Root cause distribution | Admin |
| `GET`  | `/api/customer/<id>` | Customer profile | Agent+ |
| `GET`  | `/api/customer/<id>/complaints` | Customer complaint history | Agent+ |
| `GET`  | `/api/customers/top` | Top customers by activity | Admin |
| `GET`  | `/api/audit/` | Paginated audit log | Admin |
| `GET`  | `/api/audit/export.csv` | Export complaints as CSV | Admin |
| `POST` | `/api/rewrite` | Rewrite complaint text (AI) | Public |
| `POST` | `/api/smtp/test` | Test email configuration | Admin |
| `GET`  | `/health` | System health check | Public |

---

## ⚖️ Decision Engine Logic

The 6 built-in policy rules (v2.0):

| Rule ID | Condition | Decision | Confidence |
|---|---|---|---|
| `R-MISSING-NOPHOTO` | Missing delivery + no photo | Escalate | 85% |
| `R-DAMAGED-PHOTO` | Damaged item + photo present | Refund | 80% |
| `R-HIGH-REFUNDS` | ≥3 refunds in 30 days | Deny | 90% |
| `R-LATE-FIRSTTIME` | Late delivery + 0 history | Refund | 75% |
| `R-WRONG-ITEM` | Wrong item received | Refund | 85% |
| `R-LOW-RATING` | Late delivery + courier rating < 4.0 | Refund | 80% |

Rules are evaluated **in order**; first match wins. Rules are loaded from `policies/policy_rules_base.json` at startup and can be modified without code changes.

---

## 🚨 Fraud Detection System

The fraud pipeline runs **in parallel** with classification on every request:

```
Incoming Complaint
      │
      ▼
CustomerHistory.get_summary()   ← Recent complaint count, refund rate
      │
      ▼
FraudDetector.assess()          ← Score all signals, sum weighted flags
      │
      ▼
Risk Label Assignment            ← normal / elevated / high_risk / critical
      │
      ▼
Stored in AuditDB                ← fraud_score + fraud_risk columns
```

High-risk scores can influence the final decision output and trigger manual review flags.

---

## 📊 Admin Dashboard

Accessible at `/admin` (Admin role required):

| Page | URL | Features |
|---|---|---|
| **Dashboard** | `/admin` | KPIs, recent complaints, decision distribution |
| **Complaints** | `/admin/complaints` | Full complaint table, search, filter, export |
| **Analytics** | `/admin/analytics` | Time-series charts, root cause breakdown |
| **Customers** | `/admin/customers` | Risk tiers, complaint history, fraud flags |
| **Batch** | `/admin/batch` | CSV upload for bulk classification |
| **Settings** | `/admin/settings` | SMTP config, SLA thresholds, model status |

---

## 🚀 Installation & Setup

### Prerequisites
- Python 3.10+
- pip

### 1. Clone & Install

```bash
git clone https://github.com/your-username/uber-eats-complaint-ai.git
cd uber-eats-complaint-ai

pip install -r requirements.txt
```

### 2. Configure Environment

```bash
cp .env.example .env
# Edit .env with your settings (see Configuration section)
```

### 3. Run the Application

```bash
# Development
python main.py

# Production (Gunicorn)
gunicorn -w 4 -b 0.0.0.0:8080 main:app
```

Application will be available at `http://localhost:8080`

---

## ⚙️ Configuration

All configuration is managed via `.env` file:

```env
# Flask
FLASK_SECRET_KEY=your-random-secret-key-here
FLASK_DEBUG=false

# Admin Credentials
ADMIN_USER=admin
ADMIN_PASSWORD=your-secure-password

# SMTP Email (Gmail App Password)
SMTP_HOST=smtp.gmail.com
SMTP_PORT=465
SMTP_USER=your-email@gmail.com
SMTP_PASS=your-16-char-app-password
SMTP_FROM=your-email@gmail.com
SMTP_FROM_NAME=Uber Eats Support

# File Paths
RULES_PATH=policies/policy_rules_base.json
MODEL_PATH=models/complaint_classifier.pkl
DB_PATH=data/complaints.db

# Server
PORT=8080
```

> **Gmail Setup:** Enable 2-Step Verification → Generate App Password at [myaccount.google.com/apppasswords](https://myaccount.google.com/apppasswords)

---

## 🔒 Role-Based Access Control

| Role | Access Level | Capabilities |
|---|---|---|
| `admin` | Full access | All routes, settings, export, user management |
| `agent` | Operational | Classify, feedback, customer profiles, batch |
| `viewer` | Read-only | Dashboard and analytics only |

Session-based authentication with `@login_required` and `@role_required` decorators.

---

## ⏱️ SLA Management

Priority-based response time targets:

| Priority | SLA Deadline | Trigger |
|---|---|---|
| 🔴 **Critical** | 30 minutes | Health/safety issues, food poisoning |
| 🟠 **High** | 2 hours | Full order missing, fraud suspicion |
| 🟡 **Medium** | 8 hours | Partial issues, late delivery |
| 🟢 **Low** | 24 hours | Minor feedback, informational |

SLA deadlines are calculated at intake and stored in the database for monitoring and alerting.

---

## 🛠️ Tech Stack

| Layer | Technology |
|---|---|
| **Backend** | Python 3.10+, Flask 3.0+ |
| **ML / AI** | scikit-learn 1.3+, joblib, pandas |
| **NLP** | Regex-based pattern matching (no external NLP dependency) |
| **Database** | SQLite (via Python `sqlite3`) |
| **Email** | smtplib, SMTP over SSL (port 465) |
| **Frontend** | Jinja2 templates, vanilla HTML/CSS/JS |
| **Config** | python-dotenv |
| **Deployment** | Gunicorn (WSGI) |
| **File Handling** | Werkzeug secure uploads (PNG, JPG, GIF, PDF, WebP) |

---

## 📄 License

This project is licensed under the MIT License. See [LICENSE](LICENSE) for details.

---

> *Developed as a Final Year Project — demonstrating applied AI, intelligent systems design, and full-stack backend engineering.*
