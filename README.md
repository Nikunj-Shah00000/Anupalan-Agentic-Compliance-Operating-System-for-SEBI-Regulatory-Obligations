# 🏛️ Anupalan — Agentic Compliance Operating System for SEBI Regulatory Obligations

> **"From Regulatory Circular → Verified Compliance Action."**
> *An AI-powered multi-agent compliance operating system that transforms SEBI circulars into actionable, evidence-backed compliance workflows.*

---

<p align="center">

![Status](https://img.shields.io/badge/Status-Prototype-success?style=for-the-badge)
![SEBI](https://img.shields.io/badge/Regulatory-SEBI-blue?style=for-the-badge)
![AI](https://img.shields.io/badge/AI-Agentic%20Workflow-purple?style=for-the-badge)
![Supabase](https://img.shields.io/badge/Database-Supabase-green?style=for-the-badge)
![n8n](https://img.shields.io/badge/Automation-n8n-orange?style=for-the-badge)

</p>

---

# 🇮🇳 "Anupalan"

**अनुपालन (Anupalan)** means **Compliance**.

Every time SEBI publishes a circular, regulated entities are expected to understand what changed, identify new obligations, retire obsolete ones, collect evidence, and remain inspection-ready.

Today, that process is still largely manual.

**Anupalan automates the entire lifecycle.**

Instead of simply summarizing circulars, it reasons over regulatory obligations like an AI compliance officer.

---

# The Problem

Every new SEBI circular creates hours—or days—of manual work.

Compliance teams must:

* Read hundreds of pages
* Detect what actually changed
* Identify whether obligations are **new**, **modified**, or **replaced**
* Inform internal teams
* Collect evidence
* Track pending items
* Stay inspection ready

Large institutions have legal teams.

Small and mid-sized intermediaries don't.

Yet they face **exactly the same regulatory obligations.**

---

# Our Solution

Anupalan is an **Agentic Compliance Operating System** that converts regulations into live compliance workflows.

```
          SEBI Circular
                 │
                 ▼
     Regulation Translator Agent
                 │
                 ▼
      Structured Obligations
                 │
                 ▼
        Impact Analyzer Agent
                 │
      ┌──────────┼───────────┐
      │          │           │
     NEW     MODIFIED   REPLACEMENT
      │          │           │
      └──────────┼───────────┘
                 ▼
         Compliance Database
                 │
                 ▼
      Evidence Validation Agent
                 │
                 ▼
      Compliance Score Engine
                 │
                 ▼
      Audit Report Generator
```

---

# Why This Is Different

Most compliance tools:

✅ summarize circulars

❌ do **not** understand regulatory evolution.

Anupalan detects:

* ✅ New obligations
* ✅ Modified obligations
* ✅ **Replacement obligations** (the hardest category)

For example:

```
Power of Attorney (POA)
            │
            ▼
    Replaced by DDPI
```

Instead of keeping both obligations active,

Anupalan automatically marks

```
POA
Status:
SUPERSEDED
```

and creates the new DDPI obligation.

This prevents duplicate compliance work and stale controls.

---

# Real Demonstration

Our prototype was tested on SEBI's official:

> **Master Circular for Stock Brokers**

Comparison performed between

* **17 May 2023**
* **17 June 2025**

The system successfully detected:

* New obligations
* Modified clauses
* Real replacement obligation

including

> **DDPI replacing POA as the client authorization mechanism**

which is precisely the type of regulatory evolution most automation systems fail to recognize.

---

# Multi-Agent Architecture

## Agent 1 — Regulation Translator

Converts raw regulatory text into structured obligations.

Extracts:

* Department Owner
* Evidence Required
* Priority
* Deadline
* Source Clause
* Regulatory Metadata

---

## Agent 2 — Impact Analyzer

Compares newly extracted obligations against every existing obligation.

Outputs

```
NEW

MODIFIED

REPLACEMENT

NO_CHANGE
```

Low-confidence decisions are automatically routed to:

```
PENDING REVIEW
```

instead of making unsafe autonomous decisions.

---

## Agent 3 — Compliance Sentinel

Runs

* whenever evidence is submitted
* every scheduled audit sweep

Instead of saying

> "Evidence insufficient"

it explains

```
Missing signed DDPI document

Expiry date absent

Board approval missing

Incorrect evidence type
```

High-priority gaps are pushed directly to Slack.

---

## Agent 4 — Audit Agent

Produces:

* Live Compliance Score
* Inspection Summary
* Pending Risks
* Evidence Coverage
* Audit-ready Report

Every obligation remains linked back to the exact regulatory clause that created it.

---

# Architecture

```
                SEBI Circular
                       │
                       ▼
               n8n Workflow #1
                (Ingestion)
                       │
                       ▼
         Gemini Regulation Translator
                       │
                       ▼
                Supabase Database
                       │
         Gemini Impact Analyzer
                       │
      ┌────────────────┴───────────────┐
      ▼                                ▼
Update Existing                  Insert New
Obligations                      Obligations
      │
      ▼
  n8n Workflow #2
Compliance Sentinel
      │
      ▼
Slack Alerts
      │
      ▼
Supabase
      │
      ▼
 n8n Workflow #3
   Audit Agent
      │
      ▼
Compliance Dashboard
```

---

# Tech Stack

| Layer                  | Technology           |
| ---------------------- | -------------------- |
| Workflow Orchestration | n8n                  |
| Database               | Supabase PostgreSQL  |
| AI Agents              | Google Gemini        |
| Notifications          | Slack                |
| Frontend *(Planned)*   | Next.js              |
| Regulatory Corpus      | SEBI Master Circular |
| Data Format            | Structured JSON      |

---

# Compliance Knowledge Graph

```
Circulars

        │

        ▼

Obligations

        │

        ▼

Evidence

        │

        ▼

Audit Logs

        │

        ▼

Compliance Scores
```

Everything remains fully traceable.

Every compliance decision has evidence.

Every evidence item has a regulatory source.

---

# Live Compliance Score

Unlike static audit reports,

Anupalan recalculates compliance continuously.

The score changes immediately when:

* a new circular arrives
* evidence is submitted
* obligations are superseded
* regulatory changes are detected

No waiting for manual review.

---

# Target Customers

Designed for

* Stock Brokers
* Investment Advisers
* Depository Participants
* Small & Mid-size SEBI Regulated Entities

Organizations that need enterprise-grade compliance without enterprise-sized compliance teams.

---

# Business Model

### SaaS Subscription

Tiered pricing based on

* intermediary size
* number of tracked obligations

Optional Add-on

* Inspection Ready Export
* Audit Package Generator

---

# Why Judges Should Care

This is **not another chatbot.**

This is an autonomous compliance operating system.

✔ Reads regulations

✔ Understands legal evolution

✔ Detects replacements—not just additions

✔ Validates compliance evidence

✔ Generates audit-ready reports

✔ Maintains a live compliance score

✔ Preserves complete regulatory traceability

---

# Future Roadmap

* Multi-regulator support (RBI, IRDAI, PFRDA)
* Automated circular ingestion from regulator websites
* Email & Microsoft Teams integration
* Risk heatmaps
* Executive dashboards
* Multi-entity compliance management
* Predictive compliance analytics

---

# Built For

**Making regulatory compliance proactive instead of reactive.**

---

<p align="center">

## 🇮🇳 **Anupalan**

### *Turning Regulations into Action.*

**Because compliance shouldn't begin when the inspection notice arrives.**

</p>
