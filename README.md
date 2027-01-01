# AI Invoice & Receipt Intake Assistant

An AI-powered SaaS platform that automates invoice and receipt processing for freelancers, agencies, accountants, and small businesses.

Instead of manually entering invoice information into spreadsheets or accounting software, users simply upload documents or forward emails. The system extracts structured information using OCR and Large Language Models (LLMs), validates the extracted data, stores it securely, and exports it directly to Google Sheets or accounting-ready CSV files.

---

## Status

In development. The repo has a working code base for the web app (`client/`) and the API with its background workers (`server/`), plus the full set of plans in `docs/`. The feature list below is the product plan, so not every item is finished.

## Run it

You need Node.js 22 and Docker.

```bash
npm install
cp .env.example server/.env      # fill in your own values
docker compose up -d             # PostgreSQL and Redis
cd server
npx prisma db push
npm run dev                      # API on http://localhost:3000
```

In a second terminal:

```bash
cd client
npm run dev                      # web app on http://localhost:5173
```

The `Dockerfile` builds both into one image, and `docker-compose.production.yml` is for hosting it.

---

## Overview

Manual bookkeeping remains one of the largest operational bottlenecks for small businesses. Every month, thousands of invoices and receipts are manually entered into accounting software, consuming valuable time and introducing avoidable human errors.

The AI Invoice & Receipt Intake Assistant eliminates repetitive data entry by providing an intelligent document ingestion pipeline capable of:

- Uploading invoices and receipts
- Receiving invoices through email forwarding
- OCR text extraction
- AI-powered field extraction
- Automatic categorization
- Google Sheets synchronization
- CSV exports
- Accounting-ready reports

---

## Target Users

- Freelancers
- Agencies
- Startups
- Small Businesses
- Bookkeepers
- Chartered Accountants
- Finance Teams

---

## Core Features

- Secure Authentication
- Invoice Upload
- Email Forwarding
- OCR Processing
- AI Data Extraction
- Google Sheets Export
- CSV Export
- Dashboard Analytics
- Subscription Management
- Admin Portal

---

## Proposed Tech Stack

Frontend

- React
- TypeScript
- Material UI
- React Query
- React Router

Backend

- Node.js
- Express
- Prisma ORM

Database

- PostgreSQL

AI

- Gemini API
- OCR Engine

Infrastructure

- Docker
- Nginx
- GitHub Actions
- Cloudflare
- DigitalOcean / AWS

---

## High-Level Workflow

User

↓

Uploads Invoice

↓

OCR Extraction

↓

AI Processing

↓

JSON Validation

↓

Database Storage

↓

Google Sheets

↓

Dashboard

---

## Repository Structure

```
client/    React web app
server/    Express API, Prisma schema and background workers
docs/      Requirements, design and deployment plans
```

---

## License

Proprietary Software

Copyright © 2026