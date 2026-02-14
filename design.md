# SAMARTH: Technical Design Document

**Synthesis Agent Managing ABHA Records for Treatment Help**

---

## 1. Architecture Overview

SAMARTH employs a serverless, event-driven architecture orchestrated by Amazon Bedrock Agents to transform raw ABHA health records into actionable clinical insights. The system is designed around three core pillars:

1. **Agentic Workflow Engine**: Bedrock Agents coordinate multi-step data retrieval, transformation, and synthesis
2. **FHIR-Native Data Layer**: AWS HealthLake provides standardized storage and querying
3. **Computational Efficiency Engine**: Feedback-driven optimization loop for continuous model improvement

### High-Level Architecture

```
┌─────────────┐      ┌──────────────────┐      ┌─────────────────┐
│   Patient   │─────▶│  ABDM Consent    │─────▶│  Bedrock Agent  │
│  (ABHA ID)  │      │    Manager       │      │   Orchestrator  │
└─────────────┘      └──────────────────┘      └────────┬────────┘
                                                         │
                     ┌───────────────────────────────────┼───────────────┐
                     │                                   │               │
                     ▼                                   ▼               ▼
            ┌────────────────┐              ┌────────────────┐  ┌──────────────┐
            │  Data Ingestion│              │ FHIR Transform │  │   Synthesis  │
            │   (Lambda)     │─────────────▶│   (HealthLake) │─▶│   (Bedrock)  │
            └────────────────┘              └────────────────┘  └──────┬───────┘
                                                                        │
                                                                        ▼
                                                              ┌──────────────────┐
                                                              │ Golden Minute    │
                                                              │   Dashboard      │
                                                              └────────┬─────────┘
                                                                       │
                                                                       ▼
                                                              ┌──────────────────┐
                                                              │ Feedback Loop    │
                                                              │ (Optimization)   │
                                                              └──────────────────┘
```

---

## 2. Agentic Workflow Architecture

### 2.1 Bedrock Agent Design

The SAMARTH Bedrock Agent acts as the central orchestrator, managing the entire workflow from consent to dashboard generation. It leverages:

- **Foundation Model**: Amazon Bedrock for medical reasoning and synthesis
- **Action Groups**: Modular functions for each workflow stage
- **Knowledge Bases**: Medical ontologies (SNOMED CT, LOINC) for entity resolution
- **Guardrails**: PII detection and redaction for compliance

### 2.2 Agent Action Groups

#### Action Group 1: Consent Orchestration
**Purpose**: Manage ABDM consent workflow

**Tools**:
- `initiate_consent_request(abha_id, purpose, validity_hours)`
- `verify_otp(consent_id, otp_code)`
- `check_consent_status(consent_id)`
- `handle_emergency_access(abha_id, practitioner_id, reason)`

**Flow**:
```
1. Practitioner enters ABHA ID
2. Agent calls initiate_consent_request()
3. OTP sent to patient mobile via ABDM
4. Agent polls check_consent_status() until verified
5. On success, trigger Data Retrieval action group
```

#### Action Group 2: Data Retrieval & Ingestion
**Purpose**: Fetch and parse health records from HIPs

**Tools**:
- `fetch_hip_records(abha_id, consent_artifact)`
- `parse_document(document_url, format_type)`
- `extract_entities(raw_text, language)`
- `translate_record(text, source_lang, target_lang)` [BHASHINI]

**Flow**:
```
1. Agent receives consent artifact
2. Queries ABDM for linked HIPs
3. Parallel Lambda invocations for each HIP
4. Documents stored in S3, metadata in DynamoDB
5. Textract Medical extracts text from PDFs/images
6. BHASHINI translates non-English content
7. Trigger FHIR Transformation action group
```

#### Action Group 3: FHIR Transformation
**Purpose**: Standardize data to FHIR R4

**Tools**:
- `map_to_fhir_resource(entity_type, raw_data)`
- `resolve_terminology(local_code, target_system)` [SNOMED/LOINC]
- `deduplicate_resources(patient_id, resource_type)`
- `store_in_healthlake(fhir_bundle)`

**Flow**:
```
1. Agent processes extracted entities
2. Maps to FHIR resources (Observation, Condition, etc.)
3. Resolves local codes to standard terminologies
4. Deduplicates using deterministic matching
5. Validates against FHIR profiles
6. Batch upload to HealthLake
7. Trigger Synthesis action group
```

#### Action Group 4: Clinical Synthesis
**Purpose**: Generate Golden Minute dashboard

**Tools**:
- `query_patient_timeline(patient_id, date_range)`
- `identify_critical_info(fhir_resources)`
- `generate_narrative_summary(patient_data, specialty)`
- `calculate_risk_scores(conditions, vitals)`
- `format_dashboard(summary, specialty_view)`

**Flow**:
```
1. Agent queries HealthLake for patient's FHIR resources
2. Identifies critical elements (allergies, active meds, chronic conditions)
3. Generates narrative using Bedrock foundation model with medical prompt
4. Calculates risk stratification scores
5. Formats specialty-specific dashboard layout
6. Caches result in ElastiCache (15-min TTL)
7. Returns dashboard to practitioner interface
```

### 2.3 Agent Prompt Engineering

**System Prompt Template**:
```
You are a clinical data synthesis agent for the SAMARTH platform. Your role is to:

1. Orchestrate secure retrieval of patient health records via ABHA/ABDM
2. Transform heterogeneous medical data into FHIR R4 standard
3. Generate concise clinical summaries for time-constrained practitioners

Guidelines:
- Prioritize patient safety: Always highlight allergies and contraindications
- Maintain medical accuracy: Use standard terminologies (SNOMED CT, LOINC)
- Respect consent boundaries: Only access data within approved consent artifacts
- Handle uncertainty: Flag ambiguous or conflicting information
- Optimize for speed: Target <30 second end-to-end processing

Current Task: {task_description}
Patient Context: {patient_fhir_summary}
Specialty: {practitioner_specialty}
```

### 2.4 Agent Memory & Context Management

- **Session Memory**: Maintains conversation state during multi-turn interactions
- **Long-term Memory**: Stores practitioner preferences (specialty views, language)
- **Context Window**: Leverages large token window for comprehensive patient histories
- **Retrieval Augmented Generation (RAG)**: Queries HealthLake for real-time data during synthesis

---

## 3. Data Flow Architecture

### 3.1 Consent to Dashboard Pipeline

```
┌──────────────────────────────────────────────────────────────────┐
│                     CONSENT PHASE (0-30s)                        │
├──────────────────────────────────────────────────────────────────┤
│ 1. API Gateway receives ABHA ID                                  │
│ 2. Bedrock Agent → initiate_consent_request()                    │
│ 3. ABDM Consent Manager sends OTP                                │
│ 4. Patient verifies OTP                                          │
│ 5. Consent artifact generated (stored in DynamoDB)               │
└──────────────────────────────────────────────────────────────────┘
                              ↓
┌──────────────────────────────────────────────────────────────────┐
│                   INGESTION PHASE (30-90s)                       │
├──────────────────────────────────────────────────────────────────┤
│ 1. EventBridge triggers Step Function workflow                   │
│ 2. Lambda: Fetch records from HIPs (parallel execution)          │
│ 3. S3: Store raw documents                                       │
│ 4. Textract Medical: Extract text from PDFs/images               │
│ 5. BHASHINI: Translate non-English content                       │
│ 6. DynamoDB: Store extraction metadata                           │
└──────────────────────────────────────────────────────────────────┘
                              ↓
┌──────────────────────────────────────────────────────────────────┐
│                 TRANSFORMATION PHASE (90-150s)                   │
├──────────────────────────────────────────────────────────────────┤
│ 1. Bedrock Agent processes extracted entities                    │
│ 2. Lambda: Map to FHIR resources                                 │
│ 3. HealthLake ML: Extract medical entities                       │
│ 4. Lambda: Resolve terminologies (SNOMED/LOINC)                  │
│ 5. Lambda: Deduplicate resources                                 │
│ 6. HealthLake: Store FHIR bundle                                 │
└──────────────────────────────────────────────────────────────────┘
                              ↓
┌──────────────────────────────────────────────────────────────────┐
│                   SYNTHESIS PHASE (150-180s)                     │
├──────────────────────────────────────────────────────────────────┤
│ 1. Bedrock Agent queries HealthLake for patient timeline         │
│ 2. Bedrock foundation model generates narrative summary          │
│ 3. Lambda: Calculate risk scores                                 │
│ 4. Lambda: Format specialty-specific dashboard                   │
│ 5. ElastiCache: Cache dashboard (15-min TTL)                     │
│ 6. API Gateway: Return dashboard to frontend                     │
└──────────────────────────────────────────────────────────────────┘
```

### 3.2 Data Storage Strategy

| Data Type | Storage | Retention | Access Pattern |
|-----------|---------|-----------|----------------|
| Raw Documents | S3 Standard | 2 years → Glacier | Write-once, rare read |
| FHIR Resources | HealthLake | 7 years | Frequent queries |
| Consent Artifacts | DynamoDB | 7 years | Point lookups |
| Dashboard Cache | ElastiCache | 15 minutes | High-frequency reads |
| Feedback Data | S3 + Athena | Indefinite | Batch analytics |
| Audit Logs | CloudWatch Logs | 7 years | Compliance queries |

---

## 4. Computational Efficiency Engine

### 4.1 Feedback Loop Architecture

The Computational Efficiency Engine implements a closed-loop optimization system that uses practitioner feedback to continuously improve model performance while reducing computational costs.

```
┌─────────────────────────────────────────────────────────────────┐
│                    FEEDBACK COLLECTION                          │
├─────────────────────────────────────────────────────────────────┤
│ Dashboard UI → Practitioner rates accuracy (1-5 stars)          │
│             → Marks incorrect entities (allergies, meds, etc.)  │
│             → Provides free-text corrections                    │
│                                                                 │
│ Data Captured:                                                  │
│ - Rating score                                                  │
│ - Entity-level corrections (FHIR resource ID + corrected value) │
│ - Timestamp, practitioner ID, patient ID (hashed)               │
│ - Dashboard generation metadata (latency, token count)          │
└─────────────────────────────────────────────────────────────────┘
                              ↓
┌─────────────────────────────────────────────────────────────────┐
│                   FEEDBACK AGGREGATION                          │
├─────────────────────────────────────────────────────────────────┤
│ EventBridge → Lambda → Store in S3 (Parquet format)             │
│                                                                 │
│ Athena Queries (Daily):                                         │
│ - Accuracy by entity type (Condition, Medication, Allergy)      │
│ - Accuracy by source HIP                                        │
│ - Accuracy by document format (PDF vs. FHIR)                    │
│ - Accuracy by language (English vs. Hindi vs. Regional)         │
│ - Latency distribution by patient record size                   │
└─────────────────────────────────────────────────────────────────┘
                              ↓
┌─────────────────────────────────────────────────────────────────┐
│                  OPTIMIZATION STRATEGIES                        │
├─────────────────────────────────────────────────────────────────┤
│ 1. PROMPT OPTIMIZATION                                          │
│    - A/B test prompt variations                                 │
│    - Adjust few-shot examples based on error patterns           │
│    - Specialty-specific prompt tuning                           │
│                                                                 │
│ 2. MODEL SELECTION                                              │
│    - Route simple cases to Claude Haiku (faster, cheaper)       │
│    - Route complex cases to Claude Sonnet (higher accuracy)     │
│    - Decision tree based on record complexity score             │
│                                                                 │
│ 3. CACHING STRATEGY                                             │
│    - Increase TTL for high-accuracy dashboards                  │
│    - Invalidate cache for low-rated dashboards                  │
│    - Pre-compute dashboards for frequent patients               │
│                                                                 │
│ 4. ENTITY EXTRACTION TUNING                                     │
│    - Fine-tune HealthLake ML models on corrected entities       │
│    - Adjust confidence thresholds by entity type                │
│    - Implement custom NER for Indian drug names                 │
└─────────────────────────────────────────────────────────────────┘
                              ↓
┌─────────────────────────────────────────────────────────────────┐
│                    CONTINUOUS DEPLOYMENT                        │
├─────────────────────────────────────────────────────────────────┤
│ Weekly Optimization Cycle:                                      │
│ 1. Analyze feedback metrics (Athena)                            │
│ 2. Generate optimization recommendations (SageMaker notebook)   │
│ 3. Deploy prompt updates (Bedrock Agent versioning)             │
│ 4. A/B test new configurations (10% traffic)                    │
│ 5. Monitor impact on accuracy and latency                       │
│ 6. Rollout or rollback based on metrics                         │
└─────────────────────────────────────────────────────────────────┘
```

### 4.2 Optimization Metrics

| Metric | Target | Optimization Lever |
|--------|--------|-------------------|
| Clinical Accuracy | >90% | Prompt engineering, model selection |
| Dashboard Latency | <30s (p95) | Caching, model routing, parallel processing |
| Cost per Dashboard | Minimize | Model selection (Haiku vs. Sonnet), caching |
| Token Efficiency | Maximize | Context pruning, summarization |
| Cache Hit Rate | >60% | TTL tuning, pre-computation |

### 4.3 Adaptive Model Routing

**Complexity Scoring Algorithm**:
```python
def calculate_complexity_score(patient_data):
    score = 0
    score += len(patient_data.conditions) * 2
    score += len(patient_data.medications) * 1.5
    score += len(patient_data.procedures) * 3
    score += len(patient_data.documents) * 0.5
    score += 10 if patient_data.has_conflicting_info else 0
    score += 5 if patient_data.language != 'english' else 0
    return score

def route_to_model(complexity_score):
    if complexity_score < 20:
        return "bedrock-model-lite"  # Fast, cost-effective
    elif complexity_score < 50:
        return "bedrock-model-standard"  # Balanced
    else:
        return "bedrock-model-advanced"  # Maximum accuracy
```

### 4.4 Feedback-Driven Prompt Evolution

**Example Evolution**:

**Initial Prompt (Week 1)**:
```
Summarize the patient's medical history focusing on active conditions and medications.
```

**After Feedback Analysis (Week 4)**:
```
Summarize the patient's medical history with the following priority:
1. CRITICAL: List all documented allergies (drug, food, environmental)
2. HIGH: Active chronic conditions with ICD-10 codes
3. HIGH: Current medications with dosage and frequency
4. MEDIUM: Recent procedures and hospitalizations
5. LOW: Historical resolved conditions

Flag any conflicting information between sources.
```

**After Further Optimization (Week 12)**:
```
You are synthesizing medical records for a {specialty} practitioner.

CRITICAL SAFETY CHECKS:
- Allergies: List ALL documented allergies with severity
- Drug Interactions: Flag potential interactions between current medications
- Contraindications: Highlight any contraindicated drugs based on conditions

CLINICAL SUMMARY:
- Active Conditions: {format_conditions_with_icd10}
- Current Medications: {format_medications_with_dosage}
- Recent Vitals: {highlight_abnormal_values}

CONTEXT:
- Patient has {num_years} years of medical history
- Records from {num_hips} different providers
- Last visit: {last_encounter_date}

If information is ambiguous or conflicting, explicitly state the discrepancy.
```

---

## 5. Security & Compliance Architecture

### 5.1 Data Protection Layers

```
┌─────────────────────────────────────────────────────────────┐
│                    NETWORK LAYER                            │
│  - VPC with private subnets                                 │
│  - AWS WAF (SQL injection, XSS protection)                  │
│  - AWS Shield (DDoS protection)                             │
└─────────────────────────────────────────────────────────────┘
                         ↓
┌─────────────────────────────────────────────────────────────┐
│                 AUTHENTICATION LAYER                        │
│  - Amazon Cognito (MFA, OAuth 2.0)                          │
│  - SAML integration for hospital SSO                        │
│  - Role-based access control (RBAC)                         │
└─────────────────────────────────────────────────────────────┘
                         ↓
┌─────────────────────────────────────────────────────────────┐
│                  ENCRYPTION LAYER                           │
│  - TLS 1.3 for data in transit                              │
│  - AWS KMS for data at rest (AES-256)                       │
│  - Field-level encryption for PII/PHI                       │
└─────────────────────────────────────────────────────────────┘
                         ↓
┌─────────────────────────────────────────────────────────────┐
│                   GUARDRAILS LAYER                          │
│  - Bedrock Guardrails for PII detection                     │
│  - Automated redaction of sensitive data                    │
│  - Content filtering for inappropriate outputs              │
└─────────────────────────────────────────────────────────────┘
                         ↓
┌─────────────────────────────────────────────────────────────┐
│                    AUDIT LAYER                              │
│  - CloudTrail (API call logging)                            │
│  - CloudWatch Logs (application logs)                       │
│  - Custom audit trail in DynamoDB                           │
│  - 7-year retention for compliance                          │
└─────────────────────────────────────────────────────────────┘
```

### 5.2 Consent Enforcement

**Policy Engine**:
- Every data access request validated against active consent artifacts
- Consent expiry automatically revokes access
- Emergency access triggers immediate notification and audit flag
- Granular permissions enforced at FHIR resource level

---

## 6. Deployment Architecture

### 6.1 Multi-AZ Deployment

```
┌─────────────────────────────────────────────────────────────┐
│                  AWS INDIA REGION (ap-south-1)              │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  ┌──────────────────┐         ┌──────────────────┐         │
│  │  Availability     │         │  Availability    │         │
│  │  Zone A           │         │  Zone B          │         │
│  ├──────────────────┤         ├──────────────────┤         │
│  │ - API Gateway    │         │ - API Gateway    │         │
│  │ - Lambda         │         │ - Lambda         │         │
│  │ - ElastiCache    │◄───────►│ - ElastiCache    │         │
│  │ - HealthLake     │         │ - HealthLake     │         │
│  └──────────────────┘         └──────────────────┘         │
│                                                             │
│  ┌─────────────────────────────────────────────┐           │
│  │  Regional Services                          │           │
│  │  - Amazon Bedrock                           │           │
│  │  - S3 (Cross-region replication disabled)   │           │
│  │  - DynamoDB (Global tables disabled)        │           │
│  │  - CloudWatch                               │           │
│  └─────────────────────────────────────────────┘           │
└─────────────────────────────────────────────────────────────┘
```

### 6.2 CI/CD Pipeline

```
GitHub → CodePipeline → CodeBuild → CDK Deploy → Production
         (Trigger)      (Test)      (IaC)        (Blue/Green)
```

**Deployment Stages**:
1. **Build**: Run unit tests, security scans (Snyk, Checkov)
2. **Staging**: Deploy to staging environment, run integration tests
3. **Canary**: Deploy to 10% of production traffic
4. **Monitor**: Track error rates, latency for 1 hour
5. **Rollout**: Gradually increase to 100% or rollback on anomalies

---

## 7. Monitoring & Observability

### 7.1 Key Metrics Dashboard

| Metric Category | Metrics | Alerting Threshold |
|----------------|---------|-------------------|
| **Availability** | API uptime, Lambda errors | <99.5% uptime |
| **Performance** | Dashboard latency (p50, p95, p99) | p95 >45s |
| **Accuracy** | Practitioner feedback score | <4.0/5.0 |
| **Cost** | Bedrock API costs, Lambda invocations | >10% budget variance |
| **Security** | Failed auth attempts, consent violations | >5 failures/hour |

### 7.2 Distributed Tracing

AWS X-Ray traces every request through the pipeline:
```
API Gateway → Bedrock Agent → Lambda (Ingestion) → HealthLake → 
Lambda (Synthesis) → ElastiCache → API Gateway
```

Each trace includes:
- Latency breakdown by service
- Error annotations
- Custom metadata (patient ID hash, consent ID)

---

## 8. Disaster Recovery

### 8.1 Backup Strategy

| Component | Backup Method | RPO | RTO |
|-----------|---------------|-----|-----|
| HealthLake | Automated snapshots | 1 hour | 2 hours |
| DynamoDB | Point-in-time recovery | 5 minutes | 30 minutes |
| S3 | Versioning enabled | Real-time | Immediate |
| ElastiCache | Redis persistence (AOF) | 1 minute | 15 minutes |

### 8.2 Failover Procedures

**Scenario: AZ Failure**
1. Route 53 health checks detect AZ unavailability
2. Traffic automatically routed to healthy AZ
3. Lambda auto-scales in remaining AZ
4. ElastiCache promotes replica to primary
5. Alerts sent to operations team

**Scenario: Regional Failure**
- Manual failover to disaster recovery region (if implemented in Phase 2)
- Data restored from S3 cross-region replication
- Estimated RTO: 4 hours

---

## 9. Cost Optimization

### 9.1 Cost Breakdown (Estimated)

| Service | Monthly Cost (1000 patients) | Optimization Strategy |
|---------|------------------------------|----------------------|
| Bedrock API | $800 | Model routing, caching |
| Lambda | $200 | Right-sizing, reserved concurrency |
| HealthLake | $500 | Query optimization, archival |
| S3 | $100 | Lifecycle policies (Standard → Glacier) |
| ElastiCache | $150 | Right-sizing, reserved instances |
| **Total** | **$1,750** | Target: <$1.50 per patient |

### 9.2 Cost Optimization Tactics

1. **Intelligent Caching**: Cache dashboards for 15 minutes, reducing Bedrock calls by 60%
2. **Model Routing**: Use lightweight models for 40% of cases, reducing costs by 30%
3. **Batch Processing**: Aggregate FHIR transformations to reduce HealthLake API calls
4. **S3 Lifecycle**: Move documents to Glacier after 90 days
5. **Lambda Optimization**: Use ARM64 architecture for 20% cost reduction

---

## 10. Future Enhancements (Phase 2)

- **Predictive Analytics**: Risk scoring for disease progression
- **Multi-Modal Synthesis**: Incorporate radiology images, pathology reports
- **Real-Time Streaming**: Integrate wearable device data
- **Federated Learning**: Train models across hospitals without data sharing
- **Voice Interface**: BHASHINI-powered voice queries for practitioners

---

## Appendix: Technology Justifications

### Why Bedrock Agents?
- **Serverless**: No infrastructure management
- **Built-in Memory**: Maintains context across workflow steps
- **Tool Integration**: Native support for Lambda, Knowledge Bases
- **Guardrails**: Automated PII detection and content filtering

### Why AWS HealthLake?
- **FHIR-Native**: No custom schema design required
- **Integrated ML**: Pre-trained medical NLP models
- **Compliance**: HIPAA-eligible, audit logging
- **Scalability**: Handles millions of resources



---

**Document Version**: 1.0  
**Last Updated**: February 14, 2026  
**Author**: Lead Systems Architect
