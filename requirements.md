# SAMARTH: Requirements Document
**Synthesis Agent Managing ABHA Records for Treatment Help**

## 1. Project Overview
SAMARTH is an AI-powered healthcare platform designed to mitigate "Information Overload" in Indian healthcare. It synthesizes longitudinal patient medical records via ABHA integration into a concise, 30-second "Golden Minute" clinical dashboard for high-volume OPD settings.

---

## 2. Functional Requirements

### 2.1 ABHA Integration & Consent
* **ID Validation:** Accept and validate ABHA ID as the primary patient identifier.
* **Data Retrieval:** Fetch health records from linked Health Information Providers (HIPs) via ABDM protocols.
* **Consent Management:** * Initiate requests through the ABDM Consent Manager.
    * Verify patient consent via OTP.
    * Create time-bound consent artifacts with granular permissions.
    * Support emergency access protocols with post-facto consent.

### 2.2 Data Ingestion & Standardization
* **Pipeline:** Trigger serverless ingestion (AWS Lambda) upon consent approval.
* **Multi-format Support:** Parse PDF, DICOM, HL7, and FHIR.
* **Linguistic Processing:** Handle multi-lingual records using the **BHASHINI** stack.
* **FHIR Mapping:** Convert all ingested data to FHIR R4 standard (SNOMED CT, LOINC, ICD-10) and store in **AWS HealthLake**.

### 2.3 "Golden Minute" Dashboard
* **AI Synthesis:** Generate clinical summaries using **Amazon Bedrock (Claude 3.5 Sonnet)**.
* **Core Insights:** Display demographics, clinical narratives, active medications, allergy alerts, and vital trends.
* **Specialization:** Support specialty-specific views (e.g., Cardiology vs. Pediatrics).
* **Portability:** Enable export to FHIR bundles or PDF.

### 2.4 Feedback & Optimization
* **Practitioner Input:** Collect ratings on dashboard accuracy.
* **Correction Loop:** Allow doctors to mark incorrect or missing info.
* **Continuous Learning:** Aggregate feedback to recalibrate model weights for improved synthesis.

---

## 3. Non-Functional Requirements

| Category | Requirement |
| :--- | :--- |
| **Performance** | Dashboard generation < 30 seconds; low-latency FHIR queries. |
| **Scalability** | Support for 10M+ patient records with auto-scaling compute. |
| **Security** | End-to-end encryption, MFA, and Bedrock Guardrails for PII redaction. |
| **Compliance** | DPDPA 2023 (Consent/Erasure), HIPAA (PHI protection), and ABDM Guidelines. |
| **Sovereignty** | All data processing and storage must remain within the **AWS India Region**. |
| **Availability** | Multi-AZ deployment with automated failover and disaster recovery. |

---

## 4. Technical Stack

* **Generative AI:** Amazon Bedrock (Claude 3.5 Sonnet), Bedrock Agents.
* **Clinical Data:** AWS HealthLake, Amazon Textract Medical.
* **Language:** BHASHINI Integration.
* **Serverless:** AWS Lambda, AWS Step Functions, Amazon EventBridge.
* **Storage:** Amazon S3, Amazon ElastiCache, Amazon OpenSearch.
* **Security:** Amazon Cognito, AWS KMS, AWS Secrets Manager, AWS WAF.

---

## 5. User Personas

1.  **OPD Physician:** Needs rapid history retrieval to manage high patient volumes (e.g., 50+ patients/day).
2.  **Patient:** Requires a unified view of medical history across different providers without maintaining paper files.
3.  **Hospital Administrator:** Focused on reducing medical errors and ensuring regulatory compliance.

---

## 6. Project Constraints & Scope

### 6.1 Constraints
* Dependent on ABDM API uptime and ABHA adoption rates.
* Must operate strictly within AWS service quotas for the India region.

### 6.2 Success Metrics (KPIs)
* **Synthesis Accuracy:** >90% clinical entity extraction accuracy.
* **Time Savings:** 50% reduction in time spent by physicians reviewing historical records.
* **Consent Success:** >95% OTP verification success rate for linked ABHA accounts.

### 6.3 Out of Scope (Phase 1)
* E-prescribing and pharmacy integration.
* Predictive analytics for long-term disease forecasting.
* Wearable/IoT device real-time streaming.

---

## Glossary
* **ABHA:** Ayushman Bharat Health Account.
* **ABDM:** Ayushman Bharat Digital Mission.
* **FHIR:** Fast Healthcare Interoperability Resources.
* **PII:** Personally Identifiable Information.