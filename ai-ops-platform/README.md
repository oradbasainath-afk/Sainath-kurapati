# AI Operations Platform — Architecture & Design

An enterprise, serverless AI operations platform built on AWS that transforms manual infrastructure and ERP management into autonomous, intelligent operations. Powered by **Amazon Bedrock (Claude)** with zero model training or fine-tuning required.

---

## Key Outcomes (Sanitized Reference Metrics)

| Metric | Value |
| :--- | :--- |
| **Support Tickets Processed** | 1,500+ / month (automated triage, classification & routing) |
| **API Endpoints Monitored** | 33 endpoints via CloudWatch Synthetics & alert rules |
| **Estimated Monthly Run Rate** | ~$150 / month across 13 serverless applications |
| **Estimated Effort Saved** | 200+ engineer-hours / month (~100x ROI) |
| **ML Infrastructure Required** | Zero (no GPUs, no SageMaker endpoints, no fine-tuning) |

---

## Architecture Principles

1. **Serverless-First:** Every component runs on AWS Lambda. No servers to patch, manage, or scale. Cold starts are acceptable since workflows are asynchronous or non-sub-second.
2. **Two-Lambda Isolation Pattern:** Splits VPC-bound database access from internet-facing LLM calls. The **AI Lambda** stays outside the VPC for fast Bedrock calls; the **DB Lambda** stays inside the VPC for secure read-only ERP access. Neither function has access to the other's domain.
3. **Single-Page Frontends:** Dashboards are built as lightweight, single-file HTML/CSS/JS apps served from S3/CloudFront—no build pipelines or heavy frontend frameworks to maintain.
4. **AI as a Stateless API:** Bedrock is called as a stateless inference service. Domain intelligence lives in structured prompts, schema context, and knowledge base retrieval. Models can be swapped by changing a single configuration string.
5. **Config Over Code:** Engineer rosters, routing keywords, and alert rules live in DynamoDB and are editable via dashboards—no code deployments required for operational updates.

---

## High-Level Platform Architecture

```mermaid
flowchart TB
  subgraph UI["User Interfaces"]
    W[AI Chat Widget]
    S[Slack Bot]
    D[7 Single-Page Dashboards]
    T[Ticketing System Comments]
  end

  subgraph API["API & Edge Layer"]
    CF[CloudFront + ACM TLS]
    WAF[AWS WAF - VPN IPs Only]
    APIGW[API Gateway HTTP APIs]
  end

  subgraph COMPUTE["Compute Layer (AWS Lambda)"]
    AI[AI Agents & Chat Lambda<br/>No VPC / Bedrock IAM]
    DB[DB Monitor & Tuner Lambda<br/>In VPC / Secrets Manager]
    SS[Self-Service & Automation Lambdas]
    MON[API Canary & Alert Rules]
  end

  subgraph INTEL["Intelligence Layer (Amazon Bedrock)"]
    CL[Claude Haiku / Sonnet]
    KB[Bedrock Knowledge Base<br/>SOPs & Resolved Tickets]
  end

  subgraph DATA["Data & State Layer"]
    ORA[(ERP Database - Read-Only)]
    DDB[(DynamoDB - 8 Tables)]
    RS[(Analytics Warehouse)]
    S3[(S3 Cache & Static Assets)]
  end

  UI --> CF --> WAF --> APIGW
  APIGW --> AI
  APIGW --> DB
  APIGW --> SS
  AI --> CL
  AI --> KB
  DB --> ORA
  DB --> DDB
  AI --> DDB
  SS --> ORA
  SS --> RS
  MON --> S3
