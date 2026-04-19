# 🏦 VeriLoan AI — Agentic AI Video Call-Based Loan Origination System

> **Hackathon Idea Document** | Problem Statement 3 — Agentic AI Video Call-Based Onboarding

---

## 📌 Table of Contents

1. [Executive Summary](#executive-summary)
2. [Problem We're Solving](#problem-were-solving)
3. [Our Solution — VeriLoan AI](#our-solution--veriloan-ai)
4. [High-Level Architecture](#high-level-architecture)
5. [End-to-End System Flow](#end-to-end-system-flow)
6. [Component Deep Dives](#component-deep-dives)
   - [AI Orchestration Agent](#1-ai-orchestration-agent)
   - [Video Call Engine](#2-video-call-engine)
   - [Multi-Modal Data Capture](#3-multi-modal-data-capture)
   - [Risk & Intelligence Layer](#4-risk--intelligence-layer)
   - [Offer Engine](#5-offer-engine)
   - [Audit & Compliance Vault](#6-audit--compliance-vault)
7. [Data Flow Diagram](#data-flow-diagram)
8. [AI/ML Pipeline](#aiml-pipeline)
9. [Fraud Detection System](#fraud-detection-system)
10. [Tech Stack](#tech-stack)
11. [How We Address Judging Criteria](#how-we-address-judging-criteria)
12. [Prototype Scope (What Can Be Built in Round 2)](#prototype-scope)
13. [Differentiators & Innovation](#differentiators--innovation)

---

## Executive Summary

**VeriLoan AI** is an end-to-end, agentic AI-powered loan origination platform that replaces traditional form-filling and manual KYC with an intelligent, real-time video call experience. A conversational AI agent conducts the onboarding session, simultaneously capturing identity, intent, consent, and risk signals — generating a personalized loan offer within minutes, fully audit-ready and compliant.

---

## Problem We're Solving

| Challenge | Impact |
|---|---|
| High drop-off in digital loan forms | Lost customers mid-journey |
| Manual KYC = high ops cost | Slow, error-prone processing |
| Fraud via fake identity/location spoofing | Financial and reputational risk |
| No real-time intent validation | Misrepresentation of income/purpose |
| Rigid, non-personalized offers | Poor conversion & customer experience |

---

## Our Solution — VeriLoan AI

VeriLoan AI converts the entire loan origination journey into a **2–4 minute AI-conducted video call** that:

- Greets and guides the customer conversationally
- Captures identity, income, consent, and intent in real-time
- Runs fraud, risk, and policy checks in parallel
- Delivers a personalized loan offer **before the call ends**
- Stores everything in a tamper-proof audit vault

---

## High-Level Architecture

```mermaid
graph TB
    subgraph Customer["👤 Customer Side"]
        A[Customer receives link\nvia SMS / WhatsApp / Email]
        B[Opens secure video session\nin browser or app]
    end

    subgraph CallEngine["🎥 Video Call Engine"]
        C[WebRTC Video/Audio Stream]
        D[Session Manager]
        E[Geo-location Capture]
    end

    subgraph AI_Agent["🤖 Agentic AI Orchestrator"]
        F[Conversation Manager\nLLM-based]
        G[STT Engine\nSpeech-to-Text]
        H[Computer Vision\nAge & Liveness Detection]
        I[Intent & Consent Extractor]
    end

    subgraph Intelligence["🧠 Intelligence Layer"]
        J[Risk Scoring Engine]
        K[Fraud Detection Module]
        L[Policy Rules Engine]
        M[LLM Classification &\nContextual Understanding]
    end

    subgraph DataSources["🗄️ Data Sources"]
        N[Bureau Data]
        O[Internal Loan History]
        P[Policy Config Store]
    end

    subgraph Output["📋 Outputs"]
        Q[Personalized Loan Offer]
        R[Eligibility Decision]
        S[Audit Log & Consent Trail]
    end

    A --> B --> C
    C --> D
    C --> G
    C --> H
    D --> E
    G --> I
    G --> F
    H --> K
    I --> M
    F --> Q
    M --> J
    J --> L
    L --> Q
    N --> J
    O --> J
    P --> L
    Q --> S
    K --> S
    E --> K
```

---

## End-to-End System Flow

```mermaid
flowchart TD
    Start([📲 Customer clicks secure link]) --> Session[Initialize Video Session\nGenerate unique session token]
    Session --> Geo[Capture Geo-location\n& Device Fingerprint]
    Geo --> LiveCheck{Geo/Device\nAnomaly?}
    LiveCheck -- Yes --> FraudAlert[🚨 Flag for Review\nEnd session or escalate]
    LiveCheck -- No --> VideoStart[Start Live Video + Audio Stream]

    VideoStart --> Liveness[Computer Vision:\nLiveness Detection\n+ Age Estimation]
    Liveness --> LivenessCheck{Liveness\nVerified?}
    LivenessCheck -- Fail --> End1([❌ Session Terminated])
    LivenessCheck -- Pass --> STT[Speech-to-Text Engine\nActivated]

    STT --> AgentGreet[AI Agent Greets Customer\nand begins guided Q&A]

    AgentGreet --> Capture[Capture:\n• Employment\n• Income declaration\n• Loan purpose\n• Explicit verbal consent]

    Capture --> AutoFill[Auto-fill Application Form\nfrom Extracted Data]
    AutoFill --> BureauFetch[Fetch Bureau Data\n& Internal Records]

    BureauFetch --> RiskScore[Run ML Risk Scoring\n& Propensity Models]
    RiskScore --> PolicyCheck[Apply Policy Rules\nEligibility Engine]

    PolicyCheck --> LLMLayer[LLM Intelligence Layer:\n• Normalize unstructured input\n• Customer persona classification\n• Confidence scoring]

    LLMLayer --> OfferGen[Generate Personalized\nLoan Offer:\n• Loan Amount\n• Tenure\n• Interest Rate\n• EMI Structure]

    OfferGen --> PresentOffer[AI Agent presents offer\nto customer on call]
    PresentOffer --> ConsentConfirm[Customer gives verbal\nacceptance / rejection]

    ConsentConfirm --> AuditLog[📁 Log everything to\nAudit Vault:\n• Video recording\n• Transcript\n• Decisions\n• Geo-data]

    AuditLog --> End2([✅ Journey Complete])
```

---

## Component Deep Dives

### 1. AI Orchestration Agent

The brain of the system — a multi-step LLM-powered agent that:

- Conducts the video call conversation in a natural, adaptive manner
- Asks follow-up questions based on prior answers (e.g., if income seems inconsistent with employment type)
- Detects hesitation, inconsistency, or evasion in responses
- Maintains conversation state across the entire session

```mermaid
stateDiagram-v2
    [*] --> Greeting
    Greeting --> IdentityCheck : Customer responds
    IdentityCheck --> EmploymentCapture : Identity verified
    IdentityCheck --> Escalation : Liveness failed
    EmploymentCapture --> IncomeCapture
    IncomeCapture --> LoanPurposeCapture
    LoanPurposeCapture --> ConsentCapture
    ConsentCapture --> OfferPresentation : All checks pass
    ConsentCapture --> Rejection : Policy violation
    OfferPresentation --> Accepted : Customer accepts
    OfferPresentation --> Declined : Customer declines
    Accepted --> [*]
    Declined --> [*]
    Rejection --> [*]
    Escalation --> [*]
```

---

### 2. Video Call Engine

Built on **WebRTC** for real-time, low-latency video communication.

| Feature | Implementation |
|---|---|
| Video streaming | WebRTC P2P or SFU |
| Session security | End-to-end encryption, signed tokens |
| Recording | Server-side with encrypted storage |
| Connection quality | Adaptive bitrate, fallback to audio-only |
| Multi-device support | Browser + mobile PWA |

---

### 3. Multi-Modal Data Capture

The system processes **three simultaneous streams** during the call:

```mermaid
graph LR
    subgraph Streams["Live Streams"]
        V[🎥 Video Feed]
        A[🎤 Audio Feed]
        M[📍 Session Metadata]
    end

    subgraph Processing["Processing Layer"]
        CV[Computer Vision:\n• Liveness Detection\n• Age Estimation\n• Expression Analysis]
        STT[Speech-to-Text:\n• Real-time transcription\n• Key entity extraction\n• Consent marker detection]
        META[Metadata Processing:\n• Geo-location\n• Device fingerprint\n• IP reputation check]
    end

    subgraph Output["Structured Output"]
        D1[Age Score + Liveness Flag]
        D2[Structured Transcript\n+ Extracted Fields]
        D3[Risk Signals\nfrom Metadata]
    end

    V --> CV --> D1
    A --> STT --> D2
    M --> META --> D3
```

#### Entities Extracted via STT + NLP:

- `employment_type` — salaried / self-employed / business owner
- `employer_name` — normalized company name
- `monthly_income` — numeric, with confidence score
- `loan_purpose` — personal / medical / education / business
- `consent_given` — boolean, timestamped
- `inconsistency_flags` — e.g., stated income vs. declared job role

---

### 4. Risk & Intelligence Layer

```mermaid
graph TD
    Input1[STT Extracted Data] --> Normalizer
    Input2[Bureau Records] --> Normalizer
    Input3[Internal History] --> Normalizer
    Input4[Geo + Device Data] --> Normalizer

    Normalizer[LLM Normalizer:\nResolves ambiguities,\nstandardizes fields] --> RiskEngine

    subgraph RiskEngine["Risk Scoring Engine"]
        ML1[Credit Score Model]
        ML2[Fraud Propensity Model]
        ML3[Income Stability Model]
    end

    RiskEngine --> Aggregator[Score Aggregator\nWeighted composite score]
    Aggregator --> Policy[Policy Rules Engine\nHard eligibility rules]
    Policy --> Band{Risk Band}

    Band -- Low Risk --> OfferA[Premium Offer:\nHigh amount, low rate]
    Band -- Medium Risk --> OfferB[Standard Offer:\nMid amount, standard rate]
    Band -- High Risk --> OfferC[Conservative Offer\nor Referral]
    Band -- Reject --> Reject[Declination with reason]
```

---

### 5. Offer Engine

The Offer Engine generates fully personalized loan structures using risk band + LLM persona classification:

**Input Signals:**
- Risk band (Low / Medium / High)
- LLM-classified customer persona (e.g., "Young professional, first loan, stable income")
- Bureau score and repayment history
- Stated loan purpose and amount

**Offer Output Structure:**

```json
{
  "eligible_amount": 500000,
  "tenure_options": [12, 24, 36],
  "interest_rate": 10.5,
  "emi_options": [45000, 24000, 17000],
  "offer_validity": "72 hours",
  "special_conditions": "No processing fee for digital onboarding"
}
```

---

### 6. Audit & Compliance Vault

Every session generates a complete, immutable audit record:

| Record Type | Contents |
|---|---|
| Video Recording | Encrypted, timestamped, stored for N years |
| STT Transcript | Full verbatim + entity-tagged version |
| Consent Record | Timestamp, audio clip of verbal consent |
| Decision Log | Risk scores, policy results, offer generated |
| Geo & Device Log | Location, IP, device fingerprint |
| Agent Actions Log | Every AI decision and why it was made |

---

## Data Flow Diagram

```mermaid
flowchart LR
    Customer -->|Video + Audio + Location| Ingestion

    subgraph Ingestion["Data Ingestion Layer"]
        WR[WebRTC Server]
        GEO[Geo Capture API]
    end

    subgraph Processing["Real-Time Processing"]
        STT_SVC[STT Microservice]
        CV_SVC[Computer Vision Service]
        NLP[NLP Entity Extractor]
        FRAUD[Fraud Signal Detector]
    end

    subgraph Intelligence["Intelligence & Decisioning"]
        LLM_SVC[LLM Orchestration Service]
        RISK[Risk Scoring Engine]
        POLICY[Policy Engine]
        OFFER[Offer Generator]
    end

    subgraph Storage["Storage Layer"]
        VAULT[Encrypted Audit Vault]
        DB[Application Database]
        BUREAU[Bureau Data Cache]
    end

    WR --> STT_SVC
    WR --> CV_SVC
    GEO --> FRAUD
    CV_SVC --> FRAUD
    STT_SVC --> NLP
    NLP --> LLM_SVC
    FRAUD --> LLM_SVC
    LLM_SVC --> RISK
    BUREAU --> RISK
    RISK --> POLICY
    POLICY --> OFFER
    OFFER -->|Loan offer displayed on call| Customer
    LLM_SVC --> VAULT
    OFFER --> DB
    WR --> VAULT
```

---

## AI/ML Pipeline

```mermaid
graph TD
    A[Raw Video + Audio Input] --> B[Pre-processing:\nNoise reduction, frame sampling]

    B --> C1[CV Pipeline]
    B --> C2[STT Pipeline]

    subgraph C1["Computer Vision Pipeline"]
        D1[Face Detection\nMediaPipe / OpenCV]
        D2[Liveness Check\nAnti-spoofing model]
        D3[Age Estimation\nCNN Regression Model]
        D1 --> D2 --> D3
    end

    subgraph C2["Speech-to-Text Pipeline"]
        E1[Audio Segmentation]
        E2[ASR Model\ne.g. Whisper / Azure STT]
        E3[NER / IE\nExtract key entities]
        E4[Consent Phrase Detector\nKeyword + semantic matching]
        E1 --> E2 --> E3 --> E4
    end

    D3 --> F[Feature Aggregation Layer]
    E4 --> F

    F --> G[LLM Context Builder\nStructured prompt with all signals]

    G --> H[LLM Inference\nGPT-4 / Claude / Gemini]

    H --> I1[Customer Classification\nRisk persona, confidence]
    H --> I2[Inconsistency Detection\nFlagged mismatches]
    H --> I3[Normalized Application Data]

    I1 --> J[Risk + Policy Engine]
    I2 --> J
    I3 --> J

    J --> K[Offer Generation]
```

---

## Fraud Detection System

Fraud is detected across **three dimensions** simultaneously:

```mermaid

graph TD
    subgraph GeoFraud["📍 Location Fraud"]
        G1[GPS coordinates captured]
        G2[IP Geolocation cross-check]
        G3{Location\nMismatch?}
        G1 --> G3
        G2 --> G3
        G3 -- Yes --> FR[🚨 Fraud Signal]
        G3 -- No --> OK1[✅ Clear]
    end

    subgraph IdentityFraud["👤 Identity Fraud"]
        I1[Declared age from form]
        I2[Estimated age from CV]
        I3{Age delta\n> threshold?}
        I1 --> I3
        I2 --> I3
        I3 -- Yes --> FR
        I3 -- No --> OK2[✅ Clear]
    end

    subgraph BehaviorFraud["🧠 Behavioral Fraud"]
        B1[Response consistency check\nvia LLM]
        B2[Hesitation / contradiction detection]
        B3{Anomaly\nScore > 0.7?}
        B1 --> B3
        B2 --> B3
        B3 -- Yes --> FR
        B3 -- No --> OK3[✅ Clear]
    end

    FR --> FraudScore[Composite Fraud Score]
    OK1 --> FraudScore
    OK2 --> FraudScore
    OK3 --> FraudScore

    FraudScore --> Decision{Score\nThreshold}
    Decision -- High --> Reject[Reject / Escalate to Human]
    Decision -- Medium --> Flag[Flag for Manual Review]
    Decision -- Low --> Proceed[Proceed Normally]
```

---

## Tech Stack

| Layer | Technology Options |
|---|---|
| **Frontend / Call UI** | React.js + WebRTC (simple-peer or mediasoup) |
| **Backend / API** | FastAPI (Python) or Node.js |
| **Video Infrastructure** | WebRTC SFU (LiveKit / Jitsi / Agora) |
| **Speech-to-Text** | OpenAI Whisper (open-source) / Azure Cognitive Services |
| **Computer Vision** | OpenCV + DeepFace / InsightFace for age estimation |
| **LLM** | OpenAI GPT-4o / Anthropic Claude / Gemini |
| **Risk/ML Models** | Scikit-learn / XGBoost / custom scoring |
| **Fraud Detection** | Custom rule engine + ML anomaly detection |
| **Database** | PostgreSQL (structured) + S3/MinIO (video/audio) |
| **Audit Vault** | Append-only log store (DynamoDB / Postgres partitioned) |
| **Orchestration** | LangChain / LangGraph for agent workflows |

---

## How We Address Judging Criteria

| Criteria | Our Approach |
|---|---|
| **End-to-End Digitisation** | Zero paper, zero form-filling — entire journey in one video call |
| **Accuracy & Compliance** | Verbal consent recorded + timestamped; KYC via CV liveness; full audit trail |
| **Risk Mitigation** | 3-dimensional fraud detection (geo, identity, behavioral); LLM inconsistency flags |
| **Intelligence & Personalization** | LLM persona classification drives offer customization; context-aware agent questions |
| **Scalability & Reliability** | Microservices architecture; WebRTC SFU supports thousands of concurrent calls; async processing |

---

## Prototype Scope

Below are all components ranked from **easiest to implement** to **most complex**. Select what fits your time and skill set:

### 🟢 Tier 1 — Core (Must Have, Feasible in Hackathon)

- [ ] WebRTC video call UI (customer-facing interface)
- [ ] AI Agent conducts conversation using LLM (GPT-4o or Claude)
- [ ] Real-time Speech-to-Text (Whisper API)
- [ ] Entity extraction from transcript (employment, income, loan purpose)
- [ ] Basic rule-based eligibility engine
- [ ] Simple loan offer generation and display on call

### 🟡 Tier 2 — Enhanced (Adds Strong Differentiation)

- [ ] Geo-location capture and IP cross-check for fraud signal
- [ ] Computer Vision: Liveness detection (DeepFace)
- [ ] Computer Vision: Age estimation (InsightFace / DeepFace)
- [ ] LLM-based inconsistency detection
- [ ] Auto-fill application form from transcript data

### 🔴 Tier 3 — Advanced (If Time Permits)

- [ ] Full ML risk scoring model (even a mock/demo version with XGBoost)
- [ ] Audit vault with video recording + encrypted storage
- [ ] Persona classification and dynamic offer customization
- [ ] Behavioral fraud detection (hesitation / contradiction scoring)

---

## Differentiators & Innovation

1. **Agentic AI Conversation** — Not just a form wizard. The AI agent adapts its questions based on live responses, creating a natural interview-style experience.

2. **Parallel Processing** — Video, audio, and metadata are processed simultaneously, not sequentially — cutting latency dramatically.

3. **Three-Layer Fraud Detection** — Most systems check one signal. We cross-validate location, identity, and behavior simultaneously.

4. **Offer Before Hangup** — The loan offer is generated and presented within the same call — no "we'll get back to you" delays.

5. **Explainable Decisions** — Every decision (approval, rejection, offer amount) is explained in plain language to the customer and stored in the audit vault.

6. **Fully Auditable by Design** — Every interaction creates a structured, tamper-proof audit record from day one, not as an afterthought.

---

*Document prepared for Hackathon Round 1 — Idea Submission*