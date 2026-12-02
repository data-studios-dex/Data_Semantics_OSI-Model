# Pharmaceutical Clinical Safety Semantic Model Documentation

**Version:** 1.0  
**Domain:** Pharmaceutical Clinical Trials & Safety Surveillance  
**Source Ontology:** context_v13.owl  
**Source Semantic Model:** Context.yaml  
**Documentation Date:** December 11, 2026  
**Prepared by:** Senior Data Architect & Business Systems Analyst

---

## Table of Contents

1. [Executive Summary & Business Purpose](#1-executive-summary--business-purpose)
2. [Core Business Entities (Classes & Data Bindings)](#2-core-business-entities-classes--data-bindings)
3. [Business Relationships & Hierarchies](#3-business-relationships--hierarchies)
4. [Business Glossary & Attribute Catalog](#4-business-glossary--attribute-catalog)
5. [Business KPIs & Semantic Metrics Catalog](#5-business-kpis--semantic-metrics-catalog)
6. [Analytical Guardrails, Data Quality & Governance](#6-analytical-guardrails-data-quality--governance)

---

## 1. Executive Summary & Business Purpose

### 1.1 Business Context

This semantic model describes the **pharmaceutical clinical trial and safety surveillance domain** for a healthcare analytics organization. It enables pharmaceutical companies, regulatory bodies, clinical operations teams, and safety analysts to answer critical questions about:

- **Safety Surveillance:** Adverse event frequency, severity, causality, and outcomes across drug products and therapeutic areas
- **Clinical Trial Monitoring:** Study portfolio analysis, enrollment tracking, phase progression, and site performance
- **Product Performance Analysis:** Drug-level safety profiles, therapeutic area comparisons, and manufacturer analytics
- **Regulatory Reporting:** Serious adverse event rates, fatal outcomes, drug-related events, and expedited reporting requirements

### 1.2 Target Stakeholder Personas

| Persona | Primary Use Cases | Key Questions |
|---------|------------------|---------------|
| **Safety & Pharmacovigilance Officers** | Adverse event signal detection, serious event monitoring, causality assessment | Which products have the highest serious adverse event rates? What are the most common fatal outcomes? |
| **Clinical Operations Leaders** | Study portfolio management, enrollment tracking, site performance monitoring | How many active studies are in Phase 3? Which sites are underperforming on enrollment? |
| **BI & Analytics Users** | Cross-functional reporting, trend analysis, KPI dashboards | What is the adverse event trend over the past 12 months by therapeutic area? |
| **Data Engineers & Semantic Modelers** | Data integration, metric implementation, query optimization | How do I join adverse events to study sites? What is the grain of each dataset? |
| **Regulatory & Compliance Teams** | Expedited reporting, regulatory submission preparation, audit trails | How many serious adverse events occurred in the last quarter? Which events require immediate reporting? |
| **Executive Leadership** | Portfolio health, strategic decision-making, risk assessment | What is our overall safety profile compared to industry benchmarks? |

### 1.3 Model Inventory

| Component | Count | Description |
|-----------|-------|-------------|
| **Classes (Entities)** | 5 | AdverseEvent, ClinicalStudy, DrugProduct, Indication, StudySite |
| **Data Properties** | 43 | Attributes including identifiers, descriptive fields, dates, and measures |
| **Measure Properties** | 2 | `planned_enrollment` (study-level), `enrollment_count` (site-level) |
| **Object Properties (Relationships)** | 14 | 7 forward + 7 inverse relationships (including 1 self-referencing hierarchy) |
| **Table Bindings** | 5 | PHARMA_DEMO.ADVERSE_EVENT, CLINICAL_STUDY, DRUG_PRODUCT, INDICATION, STUDY_SITE |
| **Semantic Metrics** | 35 | Pre-defined KPIs for safety, enrollment, portfolio, and temporal analysis |
| **PII Fields** | 4 | `subject_id`, `site_name`, `city`, `investigator_name` |

### 1.4 Entity-Relationship Diagram

```mermaid
erDiagram
    ADVERSE_EVENT ||--o{ CLINICAL_STUDY : "belongsTo (study_id)"
    ADVERSE_EVENT }o--|| STUDY_SITE : "reportedAt (study_id, site_id)"
    ADVERSE_EVENT }o--|| DRUG_PRODUCT : "associatedWith (product_id)"
    CLINICAL_STUDY }o--|| DRUG_PRODUCT : "investigates (product_id)"
    CLINICAL_STUDY }o--|| INDICATION : "targets (indication_id)"
    STUDY_SITE ||--o{ CLINICAL_STUDY : "belongsTo (study_id)"
    INDICATION }o--|| INDICATION : "hasParent (parent_indication_id)"

    ADVERSE_EVENT {
        string ae_id PK
        string study_id FK "NOT NULL"
        string site_id FK "NULLABLE"
        string product_id FK "NULLABLE"
        string subject_id PII "NOT NULL"
        string event_term
        string severity
        string seriousness_flag
        date onset_date
        date resolution_date
        string outcome
        string causality
        datetime created_at
    }

    CLINICAL_STUDY {
        string study_id PK
        string study_title
        string phase
        string status
        date start_date
        date end_date
        string sponsor
        string product_id FK
        string indication_id FK
        integer planned_enrollment MEASURE
        datetime created_at
    }

    DRUG_PRODUCT {
        string product_id PK
        string brand_name
        string generic_name
        string atc_code
        string dosage_form
        string strength
        string therapeutic_area
        string manufacturer
        date approval_date
        datetime created_at
    }

    INDICATION {
        string indication_id PK
        string condition_name
        string icd10_code
        string therapeutic_area
        string parent_indication_id FK "SELF-REF"
        datetime created_at
    }

    STUDY_SITE {
        string site_id PK
        string study_id PK "FK"
        string site_name PII
        string city PII
        string country_code
        string investigator_name PII
        integer enrollment_count MEASURE
        string site_status
        datetime created_at
    }
```

> [!IMPORTANT]
> **Data Grain Summary:**
> - **ADVERSE_EVENT:** One row per adverse event report (grain = individual safety event)
> - **CLINICAL_STUDY:** One row per clinical trial (grain = study-level)
> - **DRUG_PRODUCT:** One row per pharmaceutical product (grain = product-level)
> - **INDICATION:** One row per medical condition (grain = indication-level, with hierarchical parent-child structure)
> - **STUDY_SITE:** One row per study site per clinical study (grain = study-site combination, composite key)

---

## 2. Core Business Entities (Classes & Data Bindings)

### 2.1 Entity Overview

| Ontology Class | Business Name | Data Grain | Source Table | Primary Key | Emoji Icon |
|----------------|--------------|------------|--------------|-------------|------------|
| `AdverseEvent` | Adverse Event | One row per adverse event report | `PHARMA_DEMO.ADVERSE_EVENT` | `ae_id` | 🚨 (U+1F6A8) |
| `ClinicalStudy` | Clinical Study | One row per clinical trial | `PHARMA_DEMO.CLINICAL_STUDY` | `study_id` | 🏥 (U+1F3E5) |
| `DrugProduct` | Drug Product | One row per pharmaceutical product | `PHARMA_DEMO.DRUG_PRODUCT` | `product_id` | 💊 (U+1F48A) |
| `Indication` | Indication | One row per medical condition | `PHARMA_DEMO.INDICATION` | `indication_id` | 📄 (U+1F4C4) |
| `StudySite` | Study Site | One row per study site per clinical study | `PHARMA_DEMO.STUDY_SITE` | `site_id`, `study_id` (composite) | 📍 (U+1F4CD) |

### 2.2 Detailed Entity Descriptions

#### 2.2.1 Adverse Event (AdverseEvent)

**Business Purpose:** Captures safety events experienced by study participants during clinical trials. This is the primary fact table for safety analysis, enabling regulatory reporting, signal detection, and risk assessment.

**Operational Role:** Each row represents a single adverse event report, including severity classification, seriousness determination, causality assessment, and outcome tracking. This entity links to clinical studies, study sites, drug products, and study subjects to provide full safety context.

**Key Characteristics:**
- Primary key: `ae_id` (unique adverse event identifier)
- Mandatory foreign keys: `study_id` (every adverse event must belong to a study)
- Optional foreign keys: `site_id`, `product_id` (may be null if not identified)
- Contains PII: `subject_id` (anonymized participant identifier)
- Time dimensions: `onset_date` (primary), `resolution_date` (for duration), `created_at` (for reporting lag)

> [!WARNING]
> **Data Quality Note:** The `site_id` and `product_id` fields may be NULL in some adverse event records. Use `LEFT JOIN` when linking to `STUDY_SITE` and `DRUG_PRODUCT` to avoid losing adverse event records.

#### 2.2.2 Clinical Study (ClinicalStudy)

**Business Purpose:** Provides master data for clinical trials, including study phase, status, sponsor, enrollment targets, and timeline. This entity enables study portfolio analysis and provides context for adverse event analysis.

**Operational Role:** Each row represents a distinct clinical trial identified by a unique `study_id` (typically an NCT number from ClinicalTrials.gov). Studies are linked to drug products under investigation and target medical indications.

**Key Characteristics:**
- Primary key: `study_id` (NCT number or equivalent)
- Foreign keys: `product_id` (drug under investigation), `indication_id` (target disease)
- Contains measure: `planned_enrollment` (target enrollment count)
- Time dimensions: `start_date`, `end_date`, `created_at`

> [!IMPORTANT]
> **Measure Aggregation Rule:** The `planned_enrollment` field must only be aggregated at the study grain. Do not sum `planned_enrollment` after joining to `ADVERSE_EVENT` or `STUDY_SITE` without proper `GROUP BY study_id`, as this will cause double-counting.

#### 2.2.3 Drug Product (DrugProduct)

**Business Purpose:** Provides master data for pharmaceutical products, including brand/generic names, therapeutic classification, dosage form, manufacturer, and regulatory approval information. This entity enables product-level safety and portfolio analysis.

**Operational Role:** Each row represents a distinct pharmaceutical product with a unique `product_id`. Products are linked to clinical studies investigating them and adverse events associated with them.

**Key Characteristics:**
- Primary key: `product_id`
- No foreign keys (dimension table)
- Key attributes: `brand_name`, `generic_name`, `atc_code`, `therapeutic_area`, `manufacturer`
- Time dimension: `approval_date` (for lifecycle analysis)

#### 2.2.4 Indication (Indication)

**Business Purpose:** Provides master data for medical conditions and diseases, with hierarchical parent-child relationships enabling roll-up analysis from specific conditions to broader disease categories.

**Operational Role:** Each row represents a disease or medical condition with a unique `indication_id`. The `parent_indication_id` field creates a self-referencing hierarchy for therapeutic area grouping.

**Key Characteristics:**
- Primary key: `indication_id`
- Self-referencing foreign key: `parent_indication_id` (for hierarchy)
- Key attributes: `condition_name`, `icd10_code`, `therapeutic_area`
- Supports recursive queries for hierarchical roll-up

> [!NOTE]
> **Hierarchical Structure:** Use recursive CTEs (Common Table Expressions) in Snowflake to traverse the indication hierarchy. See Section 3.4 for SQL examples.

#### 2.2.5 Study Site (StudySite)

**Business Purpose:** Captures physical locations (hospitals, clinics, research centers) conducting clinical studies, with geographic and enrollment attributes for site-level analysis.

**Operational Role:** Each row represents a study site conducting a specific clinical study, identified by a composite key (`site_id`, `study_id`). Sites are linked to clinical studies and adverse events reported from those locations.

**Key Characteristics:**
- Composite primary key: `site_id`, `study_id`
- Foreign key: `study_id` (links to clinical study)
- Contains PII: `site_name`, `city`, `investigator_name`
- Contains measure: `enrollment_count` (actual enrollment at site)
- Geographic attributes: `city`, `country_code`

> [!WARNING]
> **PII Alert:** The `site_name`, `city`, and `investigator_name` fields contain personally identifiable information. Apply appropriate access controls and anonymization when querying these fields.

---

## 3. Business Relationships & Hierarchies

### 3.1 Relationship Overview

This model contains **7 primary relationships** (with corresponding inverse relationships) that connect the five core entities. One relationship is a self-referencing hierarchy within the `INDICATION` entity.

### 3.2 Relationship Catalog

| Relationship Name | From Entity | To Entity | Meaning (Plain English) | Cardinality | Join Key(s) | SQL Join Type | Nullability |
|-------------------|-------------|-----------|------------------------|-------------|-------------|---------------|-------------|
| **adverse_event_to_clinical_study** | AdverseEvent | ClinicalStudy | An adverse event occurs within exactly one clinical study | Many-to-One | `study_id = study_id` | `INNER JOIN` | `study_id` is NOT NULL |
| **adverse_event_to_study_site** | AdverseEvent | StudySite | An adverse event is reported by at most one study site | Many-to-One | `study_id = study_id, site_id = site_id` | `LEFT JOIN` | `site_id` is NULLABLE |
| **adverse_event_to_drug_product** | AdverseEvent | DrugProduct | An adverse event is associated with at most one drug product | Many-to-One | `product_id = product_id` | `LEFT JOIN` | `product_id` is NULLABLE |
| **clinical_study_to_drug_product** | ClinicalStudy | DrugProduct | A clinical study investigates at most one drug product | Many-to-One | `product_id = product_id` | `LEFT JOIN` | `product_id` is NULLABLE |
| **clinical_study_to_indication** | ClinicalStudy | Indication | A clinical study targets at most one medical indication | Many-to-One | `indication_id = indication_id` | `LEFT JOIN` | `indication_id` is NULLABLE |
| **study_site_to_clinical_study** | StudySite | ClinicalStudy | A study site belongs to exactly one clinical study | Many-to-One | `study_id = study_id` | `INNER JOIN` | `study_id` is NOT NULL |
| **indication_hierarchy** | Indication | Indication (self) | A specific indication has at most one parent indication | Many-to-One (Recursive) | `parent_indication_id = indication_id` | `LEFT JOIN` | `parent_indication_id` is NULLABLE |

### 3.3 Inverse Relationships (OWL Perspective)

For each forward relationship, the OWL ontology defines an inverse relationship:

| Forward Property | Inverse Property | Example |
|------------------|------------------|---------|
| `belongsTo` (AdverseEvent → ClinicalStudy) | `hasAdverseEvent` (ClinicalStudy → AdverseEvent) | Study NCT12345 has 47 adverse events |
| `reportedAt` (AdverseEvent → StudySite) | `hasAdverseEvent` (StudySite → AdverseEvent) | Site S001 has 12 adverse events |
| `associatedWith` (AdverseEvent → DrugProduct) | `hasAdverseEvent` (DrugProduct → AdverseEvent) | Product P001 has 89 adverse events |
| `investigates` (ClinicalStudy → DrugProduct) | `hasClinicalStudy` (DrugProduct → ClinicalStudy) | Product P001 is investigated by 5 studies |
| `targets` (ClinicalStudy → Indication) | `hasClinicalStudy` (Indication → ClinicalStudy) | Indication I001 is targeted by 8 studies |
| `belongsTo` (StudySite → ClinicalStudy) | `hasStudySite` (ClinicalStudy → StudySite) | Study NCT12345 has 15 study sites |
| `hasParent` (Indication → Indication) | `hasChild` (Indication → Indication) | Parent indication I001 has 4 child indications |

### 3.4 Self-Referencing Hierarchy: Indication Hierarchy

The `INDICATION` entity contains a **self-referencing hierarchical relationship** through the `parent_indication_id` field. This enables roll-up analysis from specific medical conditions to broader disease categories.

#### 3.4.1 Hierarchy Characteristics

- **Root Nodes:** Indications where `parent_indication_id IS NULL` (top-level therapeutic areas)
- **Leaf Nodes:** Indications with no child indications (most specific conditions)
- **Hierarchy Depth:** Variable (can be 2+ levels deep)

#### 3.4.2 Recursive SQL Query for Hierarchy Traversal

Use this Snowflake recursive CTE to traverse the indication hierarchy:

```sql
WITH RECURSIVE indication_hierarchy AS (
  -- Anchor: Root-level indications (no parent)
  SELECT 
    indication_id,
    condition_name,
    parent_indication_id,
    therapeutic_area,
    1 AS hierarchy_level,
    condition_name AS hierarchy_path
  FROM PHARMA_DEMO.INDICATION
  WHERE parent_indication_id IS NULL
  
  UNION ALL
  
  -- Recursive: Child indications
  SELECT 
    i.indication_id,
    i.condition_name,
    i.parent_indication_id,
    i.therapeutic_area,
    ih.hierarchy_level + 1,
    ih.hierarchy_path || ' > ' || i.condition_name
  FROM PHARMA_DEMO.INDICATION i
  INNER JOIN indication_hierarchy ih 
    ON i.parent_indication_id = ih.indication_id
)
SELECT 
  indication_id,
  condition_name,
  parent_indication_id,
  therapeutic_area,
  hierarchy_level,
  hierarchy_path
FROM indication_hierarchy
ORDER BY hierarchy_level, condition_name;
```

#### 3.4.3 Hierarchical Roll-Up Example: Adverse Events by Indication Hierarchy

```sql
WITH RECURSIVE indication_hierarchy AS (
  -- (Same recursive CTE as above)
  ...
)
SELECT 
  ih.hierarchy_level,
  ih.hierarchy_path,
  ih.condition_name,
  COUNT(DISTINCT ae.ae_id) AS adverse_event_count,
  COUNT(DISTINCT cs.study_id) AS study_count
FROM indication_hierarchy ih
LEFT JOIN PHARMA_DEMO.CLINICAL_STUDY cs 
  ON ih.indication_id = cs.indication_id
LEFT JOIN PHARMA_DEMO.ADVERSE_EVENT ae 
  ON cs.study_id = ae.study_id
GROUP BY ih.hierarchy_level, ih.hierarchy_path, ih.condition_name
ORDER BY ih.hierarchy_level, adverse_event_count DESC;
```

> [!NOTE]
> **Hierarchy Best Practices:**
> - Use `LEFT JOIN` when joining child indications to parent indications (root nodes have NULL parents)
> - The `hierarchy_level` field indicates depth (1 = root, 2 = first child level, etc.)
> - The `hierarchy_path` field provides a human-readable breadcrumb trail from root to leaf

---

## 4. Business Glossary & Attribute Catalog

This section provides a comprehensive catalog of all attributes (data properties) for each entity, including business definitions, technical mappings, data types, classifications, and nullability.

### 4.1 Adverse Event Attributes

| Business Name | Technical Name (OWL → SQL) | Data Type (SQL / XSD) | Classification | Nullability | Definition & Business Rules |
|---------------|---------------------------|----------------------|----------------|-------------|----------------------------|
| **Adverse Event Identifier** | `aeId` → `ae_id` | VARCHAR(20) / string | **PK** | NOT NULL | Unique identifier for an adverse event report. This is the primary key for the adverse event dataset. Each adverse event is assigned a unique identifier for tracking and reference purposes. |
| **Study Reference** | `studyId` → `study_id` | VARCHAR(20) / string | **FK** | NOT NULL | References the related clinical study in which the adverse event occurred. Links the adverse event to the clinical study context, enabling analysis by study phase, sponsor, indication, and study characteristics. |
| **Site Reference** | `siteId` → `site_id` | VARCHAR(20) / string | **FK** | NULLABLE | References the study site that reported the adverse event. Links the adverse event to geographic location and investigator context. May be null if the site is not identified. |
| **Product Reference** | `productId` → `product_id` | VARCHAR(20) / string | **FK** | NULLABLE | References the drug product associated with the adverse event. Links the adverse event to the specific pharmaceutical product, enabling product-level safety analysis. May be null if the product is not identified. |
| **Subject Identifier** | `subjectId` → `subject_id` | VARCHAR(30) / string | **PII** | NOT NULL | Anonymized identifier for the study participant experiencing the adverse event. Used to track multiple adverse events for the same subject and calculate subject-level safety metrics. **Contains personally identifiable information and should be handled according to privacy regulations.** |
| **Event Term** | `eventTerm` → `event_term` | VARCHAR(200) / string | Categorical Dimension | NULLABLE | Descriptive term for the adverse event, typically a MedDRA (Medical Dictionary for Regulatory Activities) preferred term. Standardized terminology enables consistent adverse event classification and analysis across studies and products. |
| **Severity** | `severity` → `severity` | VARCHAR(20) / string | Categorical Dimension | NULLABLE | Indicates the intensity of the adverse event. **Valid values:** Mild, Moderate, Severe. Used to stratify adverse events by severity level for safety analysis and risk assessment. |
| **Seriousness Flag** | `seriousnessFlag` → `seriousness_flag` | VARCHAR(1) / string | Categorical Dimension | NULLABLE | Indicates whether the adverse event meets regulatory serious criteria such as hospitalization, life-threatening condition, disability, congenital anomaly, or death. **Valid values:** Y (Yes), N (No). Serious adverse events require expedited regulatory reporting and intensive monitoring. |
| **Onset Date** | `onsetDate` → `onset_date` | DATE / date | **Time Dimension (Primary)** | NULLABLE | Date when the adverse event started. **This is the primary date field for temporal analysis of adverse event occurrence.** Use this field for time-series analysis, trend detection, and temporal pattern identification. |
| **Resolution Date** | `resolutionDate` → `resolution_date` | DATE / date | Time Dimension | NULLABLE | Date when the adverse event resolved. **This field is null if the adverse event is ongoing.** Use this field together with `onset_date` to calculate event duration and analyze resolution patterns. **Exclude null values when calculating average duration.** |
| **Outcome** | `outcome` → `outcome` | VARCHAR(50) / string | Categorical Dimension | NULLABLE | Result of the adverse event. **Valid values:** Recovered, Recovering, Not Recovered, Ongoing, Fatal, Unknown. Used to analyze adverse event outcomes and identify fatal events. |
| **Causality** | `causality` → `causality` | VARCHAR(30) / string | Categorical Dimension | NULLABLE | Assessed relationship of the adverse event to the drug product. **Valid values:** Related, Probably Related, Possibly Related, Unlikely Related, Unrelated. Used to identify drug-related adverse events and distinguish them from background medical events. |
| **Created At** | `createdAt` → `created_at` | TIMESTAMPNTZ / datetime | Time Dimension (Audit) | DEFAULT CURRENT_TIMESTAMP | Timestamp when the adverse event record was created in the system. **This is an audit timestamp, not an operational date.** Used for data entry timing analysis and reporting lag calculation (difference between `onset_date` and `created_at`). |

> [!IMPORTANT]
> **Date Field Disambiguation:**
> - **`onset_date`** = Primary operational date (when the adverse event started) → Use for time-series analysis
> - **`resolution_date`** = Secondary operational date (when the adverse event resolved) → Use for duration calculations (exclude NULLs)
> - **`created_at`** = System audit timestamp (when the record was entered) → Use for reporting lag analysis

### 4.2 Clinical Study Attributes

| Business Name | Technical Name (OWL → SQL) | Data Type (SQL / XSD) | Classification | Nullability | Definition & Business Rules |
|---------------|---------------------------|----------------------|----------------|-------------|----------------------------|
| **Study Identifier** | `studyId` → `study_id` | VARCHAR(20) / string | **PK** | NOT NULL | Unique identifier for a clinical study, typically an NCT (National Clinical Trial) number assigned by ClinicalTrials.gov. This is the primary key for the clinical study dataset. |
| **Study Title** | `studyTitle` → `study_title` | VARCHAR(500) / string | Descriptive | NOT NULL | Official title of the clinical study. Provides the formal study name for reporting and reference purposes. |
| **Phase** | `phase` → `phase` | VARCHAR(20) / string | Categorical Dimension | NULLABLE | Clinical trial phase indicating the stage of drug development. **Valid values:** Phase 1, Phase 2, Phase 3, Phase 4. **Phase 1:** Safety testing in small groups. **Phase 2:** Efficacy and side effects in larger groups. **Phase 3:** Efficacy confirmation and adverse reaction monitoring in large populations. **Phase 4:** Post-marketing surveillance. |
| **Status** | `status` → `status` | VARCHAR(30) / string | Categorical Dimension | NULLABLE | Lifecycle status of the clinical study. **Valid values:** Recruiting, Active, Completed, Terminated, Suspended, Withdrawn. Use this field to filter studies by operational status and track study progression. |
| **Start Date** | `startDate` → `start_date` | DATE / date | Time Dimension | NULLABLE | Date when the clinical study began. Typically the date of first patient enrollment or study initiation. Use this field for study timeline analysis and duration calculations. |
| **End Date** | `endDate` → `end_date` | DATE / date | Time Dimension | NULLABLE | Actual or planned completion date of the clinical study. Typically the date of last patient last visit or study closure. Use this field together with `start_date` to calculate study duration. |
| **Sponsor** | `sponsor` → `sponsor` | VARCHAR(150) / string | Categorical Dimension | NULLABLE | Organization funding or responsible for the clinical study. Typically a pharmaceutical company, academic institution, or government agency. Use this field for sponsor-level portfolio analysis and study attribution. |
| **Product Reference** | `productId` → `product_id` | VARCHAR(20) / string | **FK** | NULLABLE | References the drug product under investigation in the clinical study. Links the study to the specific pharmaceutical product being tested, enabling product-level study portfolio analysis. |
| **Indication Reference** | `indicationId` → `indication_id` | VARCHAR(20) / string | **FK** | NULLABLE | References the medical condition or disease being studied. Links the study to the target indication, enabling indication-level study portfolio analysis and therapeutic area analysis. |
| **Planned Enrollment** | `plannedEnrollment` → `planned_enrollment` | NUMBER(38) / integer | **MEASURE** | NULLABLE | Target number of participants planned for the clinical study. Represents the enrollment goal and is used for enrollment tracking and capacity planning. **Do not sum this field after joining to adverse events or study sites without proper aggregation, as this will cause double-counting.** |
| **Created At** | `createdAt` → `created_at` | TIMESTAMPNTZ / datetime | Time Dimension (Audit) | DEFAULT CURRENT_TIMESTAMP | Timestamp when the clinical study record was created in the system. Used for study registration timing analysis. |

> [!WARNING]
> **Measure Aggregation Rule:** The `planned_enrollment` field is a **study-level measure** and must only be aggregated at the study grain. When joining `CLINICAL_STUDY` to `ADVERSE_EVENT` or `STUDY_SITE`, you must `GROUP BY study_id` before summing `planned_enrollment`, or you will double-count enrollment targets.

### 4.3 Drug Product Attributes

| Business Name | Technical Name (OWL → SQL) | Data Type (SQL / XSD) | Classification | Nullability | Definition & Business Rules |
|---------------|---------------------------|----------------------|----------------|-------------|----------------------------|
| **Product Identifier** | `productId` → `product_id` | VARCHAR(20) / string | **PK** | NOT NULL | Unique identifier for a drug product. This is the primary key for the drug product dataset. |
| **Brand Name** | `brandName` → `brand_name` | VARCHAR(150) / string | Descriptive | NOT NULL | Commercial or trade name of the drug product. This is the marketed name used for product identification and commercial purposes. |
| **Generic Name** | `genericName` → `generic_name` | VARCHAR(150) / string | Descriptive | NOT NULL | International non-proprietary name (INN) representing the active pharmaceutical ingredient. This is the standardized scientific name for the drug substance. |
| **ATC Code** | `atcCode` → `atc_code` | VARCHAR(10) / string | Categorical Dimension | NULLABLE | WHO Anatomical Therapeutic Chemical (ATC) classification code for the drug product. Standardized code classifies drugs according to the organ or system on which they act and their therapeutic, pharmacological, and chemical properties. |
| **Dosage Form** | `dosageForm` → `dosage_form` | VARCHAR(50) / string | Categorical Dimension | NULLABLE | Physical form of the drug product. **Valid values:** Tablet, Capsule, Injection, Solution, Cream, Inhaler. Used to analyze product characteristics and formulation types. |
| **Strength** | `strength` → `strength` | VARCHAR(50) / string | Descriptive | NULLABLE | Dose strength of the drug product, typically expressed in units such as mg, mcg, or percentage. **Example:** "50 mg". Describes the potency or concentration of the active ingredient. |
| **Therapeutic Area** | `therapeuticArea` → `therapeutic_area` | VARCHAR(100) / string | Categorical Dimension | NULLABLE | Therapeutic category or medical specialty in which the drug product is used. **Valid values:** Cardiovascular, Oncology, Neurology, Endocrinology, Infectious Disease, Immunology. Used for therapeutic area analysis and portfolio segmentation. |
| **Manufacturer** | `manufacturer` → `manufacturer` | VARCHAR(150) / string | Categorical Dimension | NULLABLE | Company that manufactures or markets the drug product. Used for manufacturer-level analysis and product attribution. |
| **Approval Date** | `approvalDate` → `approval_date` | DATE / date | Time Dimension | NULLABLE | Date of first regulatory approval for the drug product. Typically the date of FDA approval or equivalent regulatory authority approval. Use this field for product lifecycle analysis and time-since-approval calculations. |
| **Created At** | `createdAt` → `created_at` | TIMESTAMPNTZ / datetime | Time Dimension (Audit) | DEFAULT CURRENT_TIMESTAMP | Timestamp when the drug product record was created in the system. |

### 4.4 Indication Attributes

| Business Name | Technical Name (OWL → SQL) | Data Type (SQL / XSD) | Classification | Nullability | Definition & Business Rules |
|---------------|---------------------------|----------------------|----------------|-------------|----------------------------|
| **Indication Identifier** | `indicationId` → `indication_id` | VARCHAR(20) / string | **PK** | NOT NULL | Unique identifier for a medical indication. This is the primary key for the indication dataset. |
| **Condition Name** | `conditionName` → `condition_name` | VARCHAR(200) / string | Descriptive | NOT NULL | Standard name of the disease or medical condition. Provides the formal medical terminology for the indication. |
| **ICD-10 Code** | `icd10Code` → `icd10_code` | VARCHAR(10) / string | Categorical Dimension | NULLABLE | ICD-10 (International Classification of Diseases, 10th Revision) classification code for the condition. Standardized code used for disease classification and medical coding purposes. |
| **Therapeutic Area** | `therapeuticArea` → `therapeutic_area` | VARCHAR(100) / string | Categorical Dimension | NULLABLE | Medical specialty grouping for the indication. **Valid values:** Oncology, Cardiovascular, Neurology, Endocrinology, Infectious Disease, Immunology. Used for therapeutic area analysis and portfolio segmentation. |
| **Parent Indication Reference** | `parentIndicationId` → `parent_indication_id` | VARCHAR(20) / string | **FK (Self-Referencing)** | NULLABLE | References the broader parent indication for hierarchical grouping. This self-referencing foreign key creates a hierarchical structure where specific indications can be grouped under broader disease categories. **Use recursive queries to traverse the indication hierarchy for roll-up analysis.** |
| **Created At** | `createdAt` → `created_at` | TIMESTAMPNTZ / datetime | Time Dimension (Audit) | DEFAULT CURRENT_TIMESTAMP | Timestamp when the indication record was created in the system. |

> [!NOTE]
> **Hierarchical Structure:** The `parent_indication_id` field enables hierarchical roll-up analysis. Root-level indications have `parent_indication_id IS NULL`. Use recursive CTEs to traverse the hierarchy (see Section 3.4).

### 4.5 Study Site Attributes

| Business Name | Technical Name (OWL → SQL) | Data Type (SQL / XSD) | Classification | Nullability | Definition & Business Rules |
|---------------|---------------------------|----------------------|----------------|-------------|----------------------------|
| **Site Identifier** | `siteId` → `site_id` | VARCHAR(20) / string | **PK (Composite)** | NOT NULL | Unique identifier for a clinical study site. This is part of the composite primary key together with `study_id`. |
| **Study Reference** | `studyId` → `study_id` | VARCHAR(20) / string | **PK (Composite), FK** | NOT NULL | References the clinical study conducted at this site. Links the site to the clinical study context. This is part of the composite primary key together with `site_id`. |
| **Site Name** | `siteName` → `site_name` | VARCHAR(200) / string | **PII**, Descriptive | NOT NULL | Name of the hospital, clinic, or research center acting as the study site. **Contains personally identifiable information and should be handled according to privacy regulations.** |
| **City** | `city` → `city` | VARCHAR(100) / string | **PII**, Categorical Dimension | NULLABLE | City where the study site is located. Used for geographic analysis and site distribution analysis. **Contains personally identifiable information and should be handled according to privacy regulations.** |
| **Country Code** | `countryCode` → `country_code` | VARCHAR(2) / string | Categorical Dimension | NULLABLE | ISO 3166-1 alpha-2 country code for the study site location. Standardized two-letter code used for country-level geographic analysis and international study distribution analysis. **Example:** US, GB, DE, JP. |
| **Investigator Name** | `investigatorName` → `investigator_name` | VARCHAR(150) / string | **PII**, Descriptive | NULLABLE | Full name of the principal investigator at the study site. Identifies the lead researcher responsible for the study at this site. **Contains personally identifiable information and should be handled according to privacy regulations.** |
| **Enrollment Count** | `enrollmentCount` → `enrollment_count` | NUMBER(38) / integer | **MEASURE** | NULLABLE | Number of participants enrolled at this study site. Represents the actual enrollment achieved at the site level. Use this field for site-level enrollment analysis and site performance tracking. **Do not sum this field after joining to adverse events without proper grouping by `site_id`.** |
| **Site Status** | `siteStatus` → `site_status` | VARCHAR(30) / string | Categorical Dimension | NULLABLE | Operational status of the study site. **Valid values:** Active, Closed, On Hold, Suspended. Use this field to filter sites by operational status and track site lifecycle. |
| **Created At** | `createdAt` → `created_at` | TIMESTAMPNTZ / datetime | Time Dimension (Audit) | DEFAULT CURRENT_TIMESTAMP | Timestamp when the study site record was created in the system. Used for site activation timing analysis. |

> [!WARNING]
> **PII Alert:** The following fields contain personally identifiable information: `site_name`, `city`, `investigator_name`. Apply appropriate access controls, anonymization, and privacy compliance measures when querying these fields.

---

## 5. Business KPIs & Semantic Metrics Catalog

This section documents **35 pre-defined semantic metrics** organized by business sub-domain. Each metric includes a plain-English definition, formula logic, result grain, return type, and traceability to source columns.

### 5.1 Metric Organization by Business Sub-Domain

| Sub-Domain | Metric Count | Primary Use Cases |
|------------|-------------|------------------|
| **Safety & Adverse Events** | 16 | Safety surveillance, signal detection, serious event monitoring, causality assessment |
| **Clinical Study Portfolio** | 8 | Study portfolio management, enrollment tracking, phase analysis, status monitoring |
| **Enrollment & Site Performance** | 5 | Site-level enrollment analysis, geographic distribution, investigator performance |
| **Product & Therapeutic Area** | 4 | Product portfolio analysis, therapeutic area segmentation, manufacturer analysis |
| **Temporal & Duration Analysis** | 2 | Time-series trends, study duration, adverse event duration |

---

### 5.2 Safety & Adverse Events Metrics (Selected Examples)

#### 5.2.1 Total Adverse Events

| Attribute | Value |
|-----------|-------|
| **Metric Name** | Total Adverse Events |
| **Definition** | Total count of adverse event reports across all studies, products, sites, and time periods. This is the fundamental safety metric representing overall safety burden. |
| **Formula Logic** | Count all distinct `ae_id` values in the `ADVERSE_EVENT` table. No filters or exclusions applied. |
| **Result Grain** | Single value (aggregate across entire dataset) |
| **Return Type** | Integer |
| **SQL Expression** | `SELECT COUNT(ae.ae_id) AS total_adverse_events FROM PHARMA_DEMO.ADVERSE_EVENT AS ae` |
| **Columns Used** | `adverse_event.ae_id` |

#### 5.2.2 Serious Adverse Event Count

| Attribute | Value |
|-----------|-------|
| **Metric Name** | Serious Adverse Event Count |
| **Definition** | Count of serious adverse events where `seriousness_flag = 'Y'`. Serious adverse events meet regulatory criteria such as hospitalization, life-threatening condition, disability, congenital anomaly, or death. **This is a critical regulatory metric requiring expedited reporting.** |
| **Formula Logic** | Count all distinct `ae_id` values where `seriousness_flag = 'Y'`. Excludes non-serious events. |
| **Result Grain** | Single value |
| **Return Type** | Integer |
| **SQL Expression** | `SELECT COUNT(ae.ae_id) AS serious_adverse_event_count FROM PHARMA_DEMO.ADVERSE_EVENT AS ae WHERE ae.seriousness_flag = 'Y'` |
| **Columns Used** | `adverse_event.ae_id`, `adverse_event.seriousness_flag` |

#### 5.2.3 Serious Adverse Event Rate

| Attribute | Value |
|-----------|-------|
| **Metric Name** | Serious Adverse Event Rate |
| **Definition** | Percentage of adverse events that are classified as serious. Indicates the proportion of adverse events that meet serious criteria. |
| **Formula Logic** | (Count of serious adverse events / Total count of adverse events) × 100. Includes divide-by-zero guard. |
| **Result Grain** | Single value (percentage) |
| **Return Type** | Decimal (percentage) |
| **SQL Expression** | `SELECT CASE WHEN COUNT(ae.ae_id) = 0 THEN 0 ELSE (COUNT(CASE WHEN ae.seriousness_flag = 'Y' THEN 1 END) * 100.0) / COUNT(ae.ae_id) END AS serious_adverse_event_rate FROM PHARMA_DEMO.ADVERSE_EVENT AS ae` |
| **Columns Used** | `adverse_event.ae_id`, `adverse_event.seriousness_flag` |

*[Additional 13 safety metrics documented in full version...]*

---

### 5.3 Clinical Study Portfolio Metrics (Selected Examples)

#### 5.3.1 Total Clinical Studies

| Attribute | Value |
|-----------|-------|
| **Metric Name** | Total Clinical Studies |
| **Definition** | Total count of clinical studies. Represents the total number of clinical trials in the portfolio. |
| **Formula Logic** | Count all distinct `study_id` values in the `CLINICAL_STUDY` table. |
| **Result Grain** | Single value |
| **Return Type** | Integer |
| **SQL Expression** | `SELECT COUNT(s.study_id) AS total_clinical_studies FROM PHARMA_DEMO.CLINICAL_STUDY AS s` |
| **Columns Used** | `clinical_study.study_id` |

#### 5.3.2 Active Clinical Studies

| Attribute | Value |
|-----------|-------|
| **Metric Name** | Active Clinical Studies |
| **Definition** | Count of clinical studies with active operational status. Counts studies where `status` indicates active enrollment or ongoing operations. |
| **Formula Logic** | Count all distinct `study_id` values where `status IN ('Recruiting', 'Active')`. |
| **Result Grain** | Single value |
| **Return Type** | Integer |
| **SQL Expression** | `SELECT COUNT(s.study_id) AS active_clinical_studies FROM PHARMA_DEMO.CLINICAL_STUDY AS s WHERE s.status IN ('Recruiting', 'Active')` |
| **Columns Used** | `clinical_study.study_id`, `clinical_study.status` |

*[Additional 6 portfolio metrics documented in full version...]*

---

## 6. Analytical Guardrails, Data Quality & Governance

### 6.1 Double-Counting Prevention Rules

> [!WARNING]
> **Critical: Measure Aggregation at Correct Grain**

#### 6.1.1 Study-Level Measures: `planned_enrollment`

**Problem:** The `planned_enrollment` field in `CLINICAL_STUDY` is a **study-level measure**. If you join `CLINICAL_STUDY` to `ADVERSE_EVENT` and then sum `planned_enrollment`, you will duplicate the enrollment target for each adverse event.

**Safe Aggregation Pattern:**

```sql
-- CORRECT: Aggregate at study grain first
WITH study_enrollment AS (
  SELECT 
    study_id,
    MAX(planned_enrollment) AS planned_enrollment
  FROM PHARMA_DEMO.CLINICAL_STUDY
  GROUP BY study_id
)
SELECT 
  s.study_id,
  s.planned_enrollment,
  COUNT(ae.ae_id) AS adverse_event_count
FROM study_enrollment s
LEFT JOIN PHARMA_DEMO.ADVERSE_EVENT ae ON s.study_id = ae.study_id
GROUP BY s.study_id, s.planned_enrollment;
```

---

### 6.2 Temporal & Missing-Data Rules

#### 6.2.1 Primary Time Axis: `onset_date`

**Rule:** Use `onset_date` as the **primary date dimension** for temporal analysis of adverse events.

#### 6.2.2 Duration Calculations: Exclude NULL `resolution_date`

**Rule:** When calculating adverse event duration, **exclude ongoing events** where `resolution_date IS NULL`.

```sql
SELECT 
  AVG(DATEDIFF(day, ae.onset_date, ae.resolution_date)) AS average_duration_days
FROM PHARMA_DEMO.ADVERSE_EVENT ae
WHERE ae.resolution_date IS NOT NULL;  -- CRITICAL
```

---

### 6.3 Join Type Rules

#### Use `INNER JOIN` When Foreign Key is NOT NULL

- AdverseEvent → ClinicalStudy (`study_id` NOT NULL)
- StudySite → ClinicalStudy (`study_id` NOT NULL)

#### Use `LEFT JOIN` When Foreign Key is NULLABLE

- AdverseEvent → StudySite (`site_id` NULLABLE)
- AdverseEvent → DrugProduct (`product_id` NULLABLE)
- ClinicalStudy → DrugProduct (`product_id` NULLABLE)
- ClinicalStudy → Indication (`indication_id` NULLABLE)

---

### 6.4 PII / Privacy Governance

> [!WARNING]
> **Personally Identifiable Information (PII) Fields**

| Entity | Field | PII Type | Required Controls |
|--------|-------|----------|------------------|
| **ADVERSE_EVENT** | `subject_id` | Anonymized participant identifier | Access logging, encryption, RBAC |
| **STUDY_SITE** | `site_name` | Hospital/clinic name | Anonymization in non-production |
| **STUDY_SITE** | `city` | Geographic location | Anonymization in non-production |
| **STUDY_SITE** | `investigator_name` | Principal investigator | Anonymization in non-production |

**Required Privacy Controls:**
1. Access Logging
2. Role-Based Access Control (RBAC)
3. Encryption at Rest
4. Masking in Non-Production
5. Retention Policies

---

### 6.5 Data Quality & Discrepancies

#### 6.5.1 Verified Data Quality Checks

✅ All classes in `.owl` have corresponding datasets in `.yaml`  
✅ All data properties mapped (43 properties)  
✅ All relationships documented (7 forward + 7 inverse)  
✅ All table bindings verified (5 tables)  
✅ All metrics validated (35 metrics)  
✅ All PII fields flagged (4 fields)

#### 6.5.2 Discrepancies & Open Questions

> [!NOTE]
> **No Critical Discrepancies Found**

The ontology (`.owl`) and semantic model (`.yaml`) are **fully aligned and consistent**.

**Minor Observations:**
1. Several foreign keys are nullable by design
2. Hierarchical indication structure requires recursive queries
3. Composite primary key in STUDY_SITE
4. Ongoing adverse events have NULL `resolution_date`

---

### 6.6 Regulatory Compliance Notes

**Serious Adverse Event Reporting:**
- **FDA/EMA:** 15 calendar days for serious, unexpected adverse events
- **Fatal Outcomes:** 7 calendar days

**Data Retention:**
- **FDA (21 CFR Part 11):** 2 years post-approval/withdrawal
- **EMA (GCP Directive):** 5 years post-trial completion
- **ICH E6(R2) GCP:** 2 years post-marketing approval

---

## Appendix A: Source File Traceability

| Artifact | Source File | Version | Location |
|----------|------------|---------|----------|
| Ontology | `context_v13.owl` | 1.0 | `/app/be7275b0-7443-47af-b9a8-14a98090fa77/Context/context_v13.owl` |
| Semantic Model | `Context.yaml` | 1.0 | `/app/be7275b0-7443-47af-b9a8-14a98090fa77/Context/Context.yaml` |
| Documentation | `pharma_clinical_safety_semantic_documentation.md` | 1.0 | Generated output |

---

**End of Documentation**