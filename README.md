# Honey Chain — KVIC Honey Traceability & Smart Beekeeping

**Honey Chain** is an AI + IoT + Blockchain + QR-based platform designed to improve **honey traceability, hive monitoring, quality verification, and market transparency** for rural beekeepers.

Developed as a **Smart India Hackathon (SIH) prototype** aligned with the **KVIC Honey Mission**, the platform connects beekeepers, laboratories, administrators, consumers, and marketplaces through a unified digital ecosystem.

## Key Features

* **Smart Beekeeping Dashboard** — Monitor hive conditions, productivity, and alerts.
* **IoT Hive Monitoring** — Simulated real-time telemetry for temperature, humidity, weight, and hive conditions.
* **AI-Based Alerts** — Detect abnormal hive readings and potential stress conditions.
* **Blockchain Traceability** — Maintain tamper-evident, hash-chained records for honey batches.
* **QR-Based Consumer Verification** — Consumers can scan a QR code to view a honey batch's traceability passport.
* **Laboratory Quality Module** — Record and associate quality-testing information with honey batches.
* **KVIC Command Centre** — Administrative monitoring of beekeepers, hives, batches, and system activity.
* **Marketplace** — Connect verified honey batches with consumers and buyers.
* **Multilingual Voice Assistant** — Supports **English, हिन्दी, and ಕನ್ನಡ** for improved accessibility.
* **Offline-First Beekeeper Workflow** — Designed around local data capture and synchronization for field environments.

## System Architecture

The platform follows a layered architecture connecting beekeeper devices, IoT telemetry, AI processing, application services, blockchain-based traceability, and consumer verification.

```text
                         ┌──────────────────────────────┐
                         │        USER INTERFACES       │
                         ├──────────────────────────────┤
                         │ Beekeeper │ Admin │ Lab      │
                         │ Consumer  │ Marketplace     │
                         │ Voice Assistant              │
                         └──────────────┬───────────────┘
                                        │
                                        ▼
                         ┌──────────────────────────────┐
                         │       REACT FRONTEND         │
                         │        + Tailwind CSS        │
                         ├──────────────────────────────┤
                         │ Dashboards • QR Verification │
                         │ Hive Monitoring • Batch View │
                         │ Marketplace • Voice UI      │
                         └──────────────┬───────────────┘
                                        │ REST API
                                        ▼
                         ┌──────────────────────────────┐
                         │       APPLICATION API        │
                         │     Node.js + Express        │
                         ├──────────────────────────────┤
                         │ Authentication / Users       │
                         │ Hive & IoT Management        │
                         │ Batch Traceability           │
                         │ Lab Quality Records          │
                         │ AI Alerts & Simulations      │
                         │ Marketplace Services         │
                         └───────┬───────────┬──────────┘
                                 │           │
                  ┌──────────────┘           └──────────────┐
                  ▼                                         ▼
       ┌──────────────────────┐                 ┌──────────────────────┐
       │   IoT + AI LAYER     │                 │   TRACEABILITY       │
       ├──────────────────────┤                 ├──────────────────────┤
       │ Hive Telemetry       │                 │ Hash-Chained Ledger  │
       │ Temperature          │                 │ Batch Events         │
       │ Humidity             │                 │ QR Verification      │
       │ Hive Weight          │                 │ Provenance Records   │
       │ Stress Detection     │                 └──────────┬───────────┘
       │ AI Alerts            │                            │
       └──────────┬───────────┘                            │
                  │                                        │
                  └────────────────┬───────────────────────┘
                                   ▼
                         ┌──────────────────────────────┐
                         │       DATA PERSISTENCE       │
                         ├──────────────────────────────┤
                         │ SQLite / node:sqlite         │
                         │ Hive Data                    │
                         │ Batch Records                │
                         │ Quality Reports              │
                         │ Blockchain Events            │
                         └──────────────────────────────┘
```

### Data Flow

```text
Hive / Beekeeper
       │
       ▼
IoT Telemetry
       │
       ▼
AI Monitoring & Alerts
       │
       ▼
Hive Management
       │
       ▼
Honey Harvest
       │
       ▼
Batch Creation
       │
       ├──────────────► Laboratory Quality Testing
       │
       ▼
Hash-Chained Traceability Record
       │
       ▼
QR Code / Traceability Passport
       │
       ▼
Consumer Verification
       │
       ▼
Marketplace & Verified Honey
```

## Technology Stack

| Layer        | Technology                                 |
| ------------ | ------------------------------------------ |
| Frontend     | React, Vite, Tailwind CSS                  |
| Backend      | Node.js, Express                           |
| Database     | SQLite via `node:sqlite`                   |
| Traceability | Hash-chained ledger                        |
| IoT          | Simulated real-time hive telemetry         |
| AI           | Rule-based monitoring and alert generation |
| QR           | QR-based batch verification                |
| Development  | Git, GitHub                                |
| Deployment   | Vercel / local prototype environment       |

## Run Locally

Requires **Node.js ≥ 22** because the prototype uses the built-in `node:sqlite`, eliminating the need for a separate PostgreSQL server.

### 1. Install everything

```bash
npm run install:all
```

### 2. Start the application

```bash
npm run dev
```

This starts:

| Service  | URL                   |
| -------- | --------------------- |
| Frontend | http://localhost:5173 |
| Backend  | http://localhost:8787 |

### Run Servers Separately

**Backend:**

```bash
node backend/src/server.js
```

Runs at:

```text
http://localhost:8787
```

**Frontend:**

```bash
cd frontend
npm run dev
```

Runs at:

```text
http://localhost:5173
```

The frontend proxies `/api` requests to the backend through `frontend/vite.config.js`.

The backend automatically seeds demo data and starts the IoT simulator when the application boots.

## Application Portals

| Portal                | Route                      | Purpose                                     |
| --------------------- | -------------------------- | ------------------------------------------- |
| Beekeeper Dashboard   | `/beekeeper`               | Hive and productivity management            |
| Guided Demo           | `/beekeeper/flow`          | 14-step end-to-end workflow                 |
| Hive Monitoring       | `/beekeeper/hives/:id`     | Live telemetry, charts, and hive simulation |
| Batch Traceability    | `/batches`                 | Honey batch management                      |
| Traceability Passport | `/batch/HC-KA-2026-000127` | Complete batch provenance                   |
| Laboratory            | `/lab`                     | Honey quality records                       |
| Consumer Verification | `/consumer`                | QR-based authenticity verification          |
| KVIC Command Centre   | `/admin`                   | Central monitoring and administration       |
| Marketplace           | `/market`                  | Verified honey marketplace                  |
| Voice Assistant       | `/assistant`               | English, हिन्दी, and ಕನ್ನಡ assistance       |

## Prototype Capabilities

The prototype is **stateful and interactive**, rather than a static UI demonstration.

* IoT telemetry is generated approximately every **4 seconds**.
* Hive readings are stored and visualized through the dashboard.
* AI monitoring evaluates incoming readings and generates alerts.
* Honey batches maintain traceability information throughout their lifecycle.
* Blockchain events are represented using a **hash-chained ledger**.
* QR verification connects consumers to batch traceability information.
* Demo data is automatically seeded during application startup.

## Honey Traceability Lifecycle

```text
Beekeeper Registration
        ↓
Hive Registration
        ↓
IoT Monitoring
        ↓
AI Health / Stress Alerts
        ↓
Honey Harvest
        ↓
Batch Creation
        ↓
Laboratory Quality Testing
        ↓
Traceability Record
        ↓
QR Code Generation
        ↓
Consumer Verification
        ↓
Marketplace
```

## Production Architecture vs Runnable Prototype

The project also includes a production-oriented architecture designed around:

```text
React
   ↓
Django REST Framework
   ↓
PostgreSQL
   ↓
Hyperledger Fabric
```

The **runnable SIH prototype** uses a lightweight architecture so that the complete demonstration can operate locally without external infrastructure:

```text
React
   ↓
Node.js + Express
   ↓
node:sqlite
   +
Hash-Chained Ledger
```

This approach preserves the major application workflows while making the prototype easier to install, demonstrate, and evaluate offline.

The mobile beekeeper workflow is designed around an **offline-first local sync queue**, allowing field data to be captured before synchronization with the central system.

## Useful Commands

```bash
# Production frontend build
npm run build

# Frontend only
npm run dev:frontend

# Backend only
npm run dev:backend

# Run complete application
npm run dev
```

## Reset Demo Data

Stop the running servers and remove the local database:

### PowerShell

```powershell
Remove-Item -Recurse -Force backend/data
```

### Bash

```bash
rm -rf backend/data
```

Restart the application to automatically regenerate the demo database.

## Architecture Assets

The repository includes presentation-ready architecture assets:

```text
HoneyChain-Architecture.html
HoneyChain-Architecture.png
```

The PNG version is formatted for a **16:9 presentation slide** and can be directly used in the SIH presentation.

## Project Structure

```text
HoneyChain/
│
├── backend/
│   ├── src/
│   │   └── server.js
│   └── data/
│       └── honeychain.db
│
├── frontend/
│   ├── src/
│   ├── public/
│   └── vite.config.js
│
├── HoneyChain-Architecture.html
├── HoneyChain-Architecture.png
├── package.json
└── README.md
```

## Project Highlights

**End-to-End Traceability**
Tracks honey from hive monitoring and harvesting through laboratory validation, batch creation, QR verification, and consumer access.

**Smart Hive Monitoring**
Combines simulated IoT telemetry with AI-based monitoring to identify abnormal hive conditions and generate actionable alerts.

**Tamper-Evident Records**
Hash-chained blockchain-style events provide a verifiable history of important honey-batch activities.

**Consumer Transparency**
QR-based verification allows consumers to access the provenance and quality information associated with a honey batch.

**Rural Accessibility**
The system incorporates offline-first workflows and multilingual voice interaction to make digital tools more accessible to beekeepers.

## Presentation / Demo

The project contains a guided **14-step beekeeper workflow** demonstrating the complete lifecycle from hive monitoring to honey traceability and consumer verification.

Architecture assets are available in:

```text
HoneyChain-Architecture.html
HoneyChain-Architecture.png
```

---

**Honey Chain** — AI + IoT + Blockchain + QR for transparent honey traceability and smart beekeeping.

