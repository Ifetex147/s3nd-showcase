# S3ND — Escrow-Protected Invoicing & Logistics Infrastructure

> **Trust infrastructure for African social commerce.** S3ND protects buyers and merchants with milestone-based Paystack escrow, multi-carrier logistics orchestration (SLIN), and OTP-verified doorstep delivery.

---

## 🎯 The Problem

Across WhatsApp, Instagram, and social commerce in Nigeria and emerging markets, transactions routinely stall over a single trust gap:
- **Buyers** fear paying upfront to unfamiliar merchants and receiving damaged, wrong, or no goods.
- **Merchants** lose sales to "Payment on Delivery" rejections, rider delays, and fragmented logistics providers.
- **Developers & marketplaces** lack a unified API that couples physical delivery milestones directly to escrow fund release.

---

## 💡 What S3ND Is

**S3ND** combines **shareable escrow invoices**, **automated Paystack settlement & refunds**, and the **S3nd Logistics Integration Network (SLIN)** into one end-to-end flow:

1. **Merchant creates an invoice** (with optional physical delivery and fee-payer choice).
2. **Buyer pays securely via Paystack**; funds are held in escrow—not released prematurely.
3. **SLIN orchestrates delivery** with multi-carrier rate quotes, printable QR waybills, and live milestone tracking.
4. **Doorstep OTP handover** verifies physical receipt and automatically triggers merchant payout.

---

## ✨ Key Features

- **🛡️ Escrow-Protected Invoices (`/i/[slug]`)**
  - Shareable checkout links built for WhatsApp, Instagram DMs, and email.
  - Configurable 2% escrow protection fee (capped at ₦3,500), payable by buyer or absorbed by merchant.
  - Built-in dispute freeze workflow with evidence submission.
- **🚚 SLIN — S3nd Logistics Integration Network**
  - Unified adapter architecture supporting **Topship**, **Terminal Africa**, and **Private Fleet / Manual Dispatch**.
  - Live multi-carrier rate comparison, printable QR waybills & thermal labels, and public tracking (`/track/[code]`).
  - Dedicated mobile **Rider Portal** (`/delivery/[trackingCode]`) gated by signed waybill capability tokens.
- **🔐 OTP-Verified Release & Automated Payouts**
  - Cryptographically generated, SHA-256 hashed 6-digit delivery OTPs with attempt lockouts.
  - Automated Paystack Transfers to verified merchant bank accounts on delivery confirmation or dispute resolution.
  - Idempotent Paystack webhook reconciliation (`charge.success`, `transfer.*`).
- **⚙️ Developer REST API & Webhooks (`/api/v1/*`)**
  - Scoped `sk_test_` / `sk_live_` API keys for programmatic rate discovery, shipment booking, tracking, and cancellation.
  - Outbound HMAC-SHA256 signed webhooks with delivery logs and SSRF protection.
- **⚖️ Trust & Safety Admin Console (`/admin`)**
  - Role-gated operational dashboard for resolving disputes (release or Paystack refund), monitoring shipments, and auditing transactions.
- **⏱️ Automated Lifecycle Jobs**
  - Scheduled workers for payment reminders, carrier tracking reconciliation, auto-delivery, and auto-release.

---

## 🛠️ Technology Stack

| Layer | Technologies |
| :--- | :--- |
| **Frontend & API** | Next.js 14 (App Router), React 18, TypeScript, Tailwind CSS |
| **Database & Auth** | Supabase (PostgreSQL, Row Level Security, Email & OAuth) |
| **Payments & Payouts** | Paystack (Checkout, Bank Resolution, Transfers API, Refunds, Webhooks) |
| **Email & Receipts** | Resend, `html2pdf.js`, Recharts |
| **Deployment & Crons** | Vercel |

---

## 🏗️ Architecture Overview

```text
┌──────────────────────┐       ┌────────────────────────────────────────┐
│   Merchant / Buyer   │       │         Next.js 14 App & API           │
│  Web App & Tracking  ├──────►│  • Auth & RBAC (Supabase JWT + RLS)    │
│  /i/[slug], /track   │       │  • Checkout & Escrow State Machine     │
└──────────────────────┘       │  • SLIN Logistics Adapter Registry     │
                               │  • Developer Gateway (/api/v1/*)       │
┌──────────────────────┐       └───────┬────────────────┬───────────────┘
│   Dispatch Rider     │               │                │
│  Waybill QR Portal   ├───────────────┘                │
└──────────────────────┘                                ▼
                                       ┌────────────────────────────────┐
         ┌─────────────────────────────┤     External Integrations      │
         │                             │  • Supabase Postgres (RLS)     │
         ▼                             │  • Paystack (Hold/Transfer)    │
┌──────────────────────┐               │  • Topship / Terminal Africa   │
│    Vercel Crons      │               │  • Resend (OTP & Reminders)    │
│  Auto-Release, Sync  │               └────────────────────────────────┘
└──────────────────────┘
```

---

## 📸 Screenshots & Demo

> *Coming soon — add screenshots of the Invoice Checkout, Merchant Dashboard, Printable QR Waybill, Rider Portal, and Developer Console, or link a Loom/YouTube walkthrough here.*

- **Live Demo:** `[Add your staging/production URL when live]`
- **Demo Video:** `[Add Loom / YouTube walkthrough link]`

---

## 🚧 Development Status

- **Current Stage:** Feature-complete MVP & security-hardened staging build (passing TypeScript, ESLint, and Next.js production build checks).
- **In Progress:** Production environment rollout, live carrier & Paystack webhook verification, and closed merchant beta testing.
- **Repository Access:** Source code is maintained in a private repository to protect commercial payment and security infrastructure.

---

## 📬 Contact

Built by **Ifetex147** — open to connecting with investors, logistics partners, and engineering teams.
- **GitHub:** [@Ifetex147](https://github.com/Ifetex147)
