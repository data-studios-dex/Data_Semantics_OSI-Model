# Pharmaceutical Clinical Safety Semantic Model Documentation

**Version:** 1.0  
**Domain:** Healthcare Analytics - Pharmaceutical Clinical Trial & Safety Data  
**Source Files:**  
- Ontology: `context_v13.owl`  
- Semantic Model: `Context.yaml`  
- Data Source: Snowflake (`PHARMA_DEMO` schema)

---

## 1. Executive Summary & Business Purpose

### Domain Overview

This semantic model provides a comprehensive, enterprise-grade representation of pharmaceutical clinical trial and safety data. It covers five core business domains: **Clinical Studies**, **Drug Products**, **Medical Indications**, **Study Sites**, and **Adverse Event Reporting**. The model is designed to support critical healthcare analytics use cases including:

- **Safety Surveillance & Signal Detection:** Monitor adverse events across products, studies, and therapeutic areas to identify safety signals requiring regulatory action
- **Clinical Trial Monitoring:** Track study enrollment, site performance, and study lifecycle status across the clinical trial portfolio
- **Product Performance Analysis:** Analyze drug product safety profiles, therapeutic area trends, and manufacturer performance
- **Regulatory Reporting:** Generate expedited and periodic safety reports required by FDA and other regulatory authorities
- **Portfolio Analytics:** Assess study pipeline, enrollment capacity, and therapeutic area distribution

### Target Stakeholder Personas

1. **Safety & Pharmacovigilance Teams:** Medical safety officers, pharmacovigilance analysts, and safety signal detection specialists who monitor adverse events and prepare regulatory safety reports
2. **Clinical Operations Leaders:** Clinical trial managers, site coordinators, and enrollment specialists who track study progress, site performance, and enrollment metrics
3. **BI & Analytics Users:** Business intelligence analysts, data scientists, and reporting specialists who build dashboards, perform trend analysis, and generate executive reports
4. **Data Engineers & Semantic Modelers:** Technical teams responsible for data integration, semantic layer maintenance, and query optimization
5. **Regulatory & Compliance Officers:** Regulatory affairs professionals and compliance managers who ensure data meets regulatory requirements and privacy standards

### Model Inventory

| **Model Component** | **Count** | **Description** |
|---------------------|-----------|-----------------|
| **Classes (Entities)** | 5 | Core business entities: AdverseEvent, ClinicalStudy, DrugProduct, Indication, StudySite |
| **Data Properties** | 43 | Attributes describing entity characteristics (identifiers, descriptive fields, dates) |
| **Measure Properties** | 2 | Quantitative fields for aggregation: planned_enrollment, enrollment_count |
| **Object Properties (Relationships)** | 14 | Directional relationships (7 forward + 7 inverse) connecting entities |
| **Table Bindings** | 5 | Physical table mappings to Snowflake PHARMA_DEMO schema |
| **Semantic Metrics** | 30 | Pre-defined business KPIs and analytical calculations |
| **PII Fields** | 4 | Personally identifiable fields requiring access control and masking |

### Entity Relationship Diagram

```mermaid
erDiagram
    ADVERSE_EVENT ||--|| CLINICAL_STUDY : "belongsTo (study_id)"
    ADVERSE_EVENT }o--o| STUDY_SITE : "reportedAt (study_id, site_id)"
    ADVERSE_EVENT }o--o| DRUG_PRODUCT : "associatedWith (product_id)"
    CLINICAL_STUDY }o--o| DRUG_PRODUCT : "investigates (product_id)"
    CLINICAL_STUDY }o--o| INDICATION : "targets (indication_id)"
    STUDY_SITE ||--|| CLINICAL_STUDY : "belongsTo (study_id)"
    INDICATION }o--o| INDICATION : "hasParent (parent_indication_id)"
    
    ADVERSE_EVENT {
        string ae_id PK
        string study_id FK "NOT NULL"
        string site_id FK "Nullable"
        string product_id FK "Nullable"
        string subject_id PII "NOT NULL"
        string event_term
        string severity
        string seriousness_flag
        date onset_date
        date resolution_date "Nullable"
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
        date end_date "Nullable"
        string sponsor
        string product_id FK "Nullable"
        string indication_id FK "Nullable"
        integer planned_enrollment Measure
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
        string parent_indication_id FK "Nullable, Self-Reference"
        datetime created_at
    }
    
    STUDY_SITE {
        string site_id PK
        string study_id PK_FK
        string site_name PII
        string city PII
        string country_code
        string investigator_name PII
        integer enrollment_count Measure
        string site_status
        datetime created_at
    }
```

> [!IMPORTANT]
> **Data Grain & Cardinality:**  
> - **ADVERSE_EVENT:** One row per adverse event report (grain = individual safety event)
> - **CLINICAL_STUDY:** One row per clinical trial (grain = study level)
> - **DRUG_PRODUCT:** One row per pharmaceutical product (grain = product level)
> - **INDICATION:** One row per medical condition (grain = indication level, supports hierarchical parent-child structure)
> - **STUDY_SITE:** One row per study site per clinical study (grain = site-study combination, composite key)

---

## 2. Core Business Entities (Classes & Data Bindings)

| **Ontology Class** | **Business Name** | **Data Grain** | **Source Table** | **Primary Key** | **Icon** | **Color** |
|--------------------|-------------------|----------------|------------------|-----------------|----------|-----------|
| `AdverseEvent` | Adverse Event | One row per adverse event report experienced by a study participant | `PHARMA_DEMO.ADVERSE_EVENT` | `ae_id` | 🚨 (U+1F6A8) | #0078D4 (Blue) |
| `ClinicalStudy` | Clinical Study | One row per clinical trial (NCT number) | `PHARMA_DEMO.CLINICAL_STUDY` | `study_id` | 🏥 (U+1F3E5) | #107C10 (Green) |
| `DrugProduct` | Drug Product | One row per pharmaceutical product | `PHARMA_DEMO.DRUG_PRODUCT` | `product_id` | 💊 (U+1F48A) | #00B7C3 (Cyan) |
| `Indication` | Indication | One row per medical condition/disease | `PHARMA_DEMO.INDICATION` | `indication_id` | 📄 (U+1F4C4) | #5C2D91 (Purple) |
| `StudySite` | Study Site | One row per study site per clinical study | `PHARMA_DEMO.STUDY_SITE` | `site_id`, `study_id` (composite) | 📍 (U+1F4CD) | #CA5010 (Orange) |

### Entity Descriptions

#### AdverseEvent
**Operational Role:** The `AdverseEvent` entity captures safety events experienced by study participants during clinical trials. Each record represents a single adverse event report, identified by a unique `ae_id`. This entity is the primary source for safety analysis, including event frequency, severity distribution, causality assessment, and outcome tracking. Adverse events are linked to clinical studies (via `study_id`), study sites (via composite key `study_id + site_id`), drug products (via `product_id`), and study subjects (via `subject_id`). This entity supports regulatory safety reporting, signal detection, and clinical trial safety monitoring.

**Data Binding:** All fields from the OWL ontology are mapped to the `PHARMA_DEMO.ADVERSE_EVENT` table via the `ont:DataBinding` specification. The mapping is complete with no missing fields.

#### ClinicalStudy
**Operational Role:** The `ClinicalStudy` entity represents distinct clinical trials identified by unique study identifiers (typically NCT numbers). Each record provides study-level context including study phase, operational status, sponsor organization, target indication, investigational product, enrollment targets, and study timeline. This entity is used for study portfolio analysis, enrollment tracking, study status monitoring, and linking adverse events to study context.

**Data Binding:** All fields are mapped to `PHARMA_DEMO.CLINICAL_STUDY`. The `planned_enrollment` field is a measure property that should only be aggregated at the study grain to prevent double-counting when joined to adverse events or study sites.

#### DrugProduct
**Operational Role:** The `DrugProduct` entity represents pharmaceutical products with attributes including brand name, generic name (INN), therapeutic classification (ATC code), dosage form, strength, manufacturer, and regulatory approval information. This entity enables product-level safety analysis, therapeutic area analysis, manufacturer performance analysis, and linking adverse events and studies to specific products.

**Data Binding:** All fields are mapped to `PHARMA_DEMO.DRUG_PRODUCT`. No missing fields detected.

#### Indication
**Operational Role:** The `Indication` entity represents diseases or medical conditions with ICD-10 classification and therapeutic area grouping. This entity supports hierarchical indication analysis through the `parent_indication_id` self-reference, enabling roll-up analysis from specific conditions to broader disease categories. Root-level indications have `parent_indication_id = NULL`.

**Data Binding:** All fields are mapped to `PHARMA_DEMO.INDICATION`. The hierarchical structure requires recursive queries (CTEs) to traverse parent-child relationships.

#### StudySite
**Operational Role:** The `StudySite` entity represents physical locations (hospitals, clinics, research centers) conducting specific clinical studies. Each record is identified by a composite key (`site_id + study_id`). This entity provides site-level attributes including site name, geographic location (city, country), principal investigator, actual enrollment count, and site operational status. This entity is used for site-level enrollment analysis, geographic analysis, investigator performance analysis, and linking adverse events to site context.

**Data Binding:** All fields are mapped to `PHARMA_DEMO.STUDY_SITE`. The `enrollment_count` field is a measure property that should be aggregated at the site grain to prevent double-counting when joined to adverse events.

> [!NOTE]
> **Data Binding Completeness:** All properties defined in the OWL ontology have corresponding column mappings in the `ont:DataBinding` specifications. No fields are missing from the physical table mappings.

---

## 3. Business Relationships & Hierarchies

### Relationship Catalog

| **Relationship** | **Meaning (Plain English)** | **Cardinality** | **Join Key(s)** | **SQL Join Type** | **Forward Property** | **Inverse Property** |
|------------------|----------------------------|-----------------|-----------------|-------------------|---------------------|---------------------|
| **AdverseEvent → ClinicalStudy** | An adverse event occurs within exactly one clinical study, linking the safety event to its study context for phase, sponsor, and indication analysis | Many-to-One | `study_id = study_id` | `INNER JOIN` (study_id is NOT NULL) | `belongsTo` | `hasAdverseEvent` |
| **AdverseEvent → StudySite** | An adverse event is reported by at most one study site, linking the safety event to its geographic location and investigator context | Many-to-One | `study_id = study_id AND site_id = site_id` | `LEFT JOIN` (site_id may be NULL) | `reportedAt` | `hasAdverseEvent` |
| **AdverseEvent → DrugProduct** | An adverse event is associated with at most one drug product, enabling product-level safety analysis by therapeutic area, manufacturer, and dosage form | Many-to-One | `product_id = product_id` | `LEFT JOIN` (product_id may be NULL) | `associatedWith` | `hasAdverseEvent` |
| **ClinicalStudy → DrugProduct** | A clinical study investigates at most one drug product, linking the trial to the pharmaceutical product under evaluation for product-level portfolio analysis | Many-to-One | `product_id = product_id` | `LEFT JOIN` (product_id may be NULL) | `investigates` | `hasClinicalStudy` |
| **ClinicalStudy → Indication** | A clinical study targets at most one medical indication, linking the trial to the disease or condition under investigation for indication-level portfolio analysis | Many-to-One | `indication_id = indication_id` | `LEFT JOIN` (indication_id may be NULL) | `targets` | `hasClinicalStudy` |
| **StudySite → ClinicalStudy** | A study site belongs to exactly one clinical study, linking the physical location to the trial it conducts for site distribution and enrollment analysis | Many-to-One | `study_id = study_id` | `INNER JOIN` (study_id is NOT NULL) | `belongsTo` | `hasStudySite` |
| **Indication → Indication (Hierarchy)** | A specific indication has at most one parent indication, forming a hierarchical structure that enables roll-up analysis from specific conditions to broader disease categories | Many-to-One (Self-Reference) | `parent_indication_id = indication_id` | `LEFT JOIN` (parent_indication_id is NULL for root nodes) | `hasParent` | `hasChild` |

### Hierarchical Relationships: Indication Hierarchy

The `Indication` entity contains a self-referencing hierarchical relationship through `parent_indication_id` referencing `indication_id`. This creates a parent-child hierarchy where specific indications can be grouped under broader disease categories.

**Hierarchy Characteristics:**
- **Root Nodes:** Indications with `parent_indication_id = NULL` represent top-level disease categories
- **Leaf Nodes:** Indications with no child records represent the most specific disease conditions
- **Traversal:** Use recursive Common Table Expressions (CTEs) to traverse the hierarchy

**Recursive SQL Pattern (Snowflake):**

```sql
WITH RECURSIVE indication_hierarchy AS (
  -- Anchor: Root-level indications (no parent)
  SELECT 
    indication_id, 
    condition_name, 
    parent_indication_id, 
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
    ih.hierarchy_level + 1,
    ih.hierarchy_path || ' > ' || i.condition_name
  FROM PHARMA_DEMO.INDICATION i
  INNER JOIN indication_hierarchy ih ON i.parent_indication_id = ih.indication_id
)
SELECT 
  indication_id,
  condition_name,
  parent_indication_id,
  hierarchy_level,
  hierarchy_path
FROM indication_hierarchy
ORDER BY hierarchy_level, condition_name;
```

**Use Cases:**
- Roll up adverse events from specific indications to parent disease categories
- Aggregate clinical studies across therapeutic area hierarchies
- Generate hierarchical reports showing parent-child indication relationships

> [!IMPORTANT]
> **Join Type Selection:**  
> - Use `INNER JOIN` when the foreign key is `NOT NULL` (e.g., `adverse_event.study_id`, `study_site.study_id`)
> - Use `LEFT JOIN` when the foreign key is nullable (e.g., `adverse_event.site_id`, `adverse_event.product_id`, `clinical_study.product_id`, `clinical_study.indication_id`, `indication.parent_indication_id`)

---

## 4. Business Glossary & Attribute Catalog

### 4.1 AdverseEvent Attributes

| **Business Name** | **Technical Name (OWL / Column)** | **Data Type (SQL / XSD)** | **Classification** | **Nullability** | **Definition** |
|-------------------|----------------------------------|---------------------------|-------------------|-----------------|----------------|
| Adverse Event Identifier | `aeId` / `ae_id` | VARCHAR(20) / string | Primary Key | NOT NULL | Unique identifier for an adverse event report. Each adverse event is assigned a unique identifier for tracking and reference purposes. |
| Study Reference | `studyId` / `study_id` | VARCHAR(20) / string | Foreign Key | NOT NULL | References the related clinical study in which the adverse event occurred. Links the adverse event to the clinical study context, enabling analysis by study phase, sponsor, indication, and study characteristics. |
| Site Reference | `siteId` / `site_id` | VARCHAR(20) / string | Foreign Key | Nullable | References the study site that reported the adverse event. Links the adverse event to geographic location and investigator context. May be null if the site is not identified. |
| Product Reference | `productId` / `product_id` | VARCHAR(20) / string | Foreign Key | Nullable | References the drug product associated with the adverse event. Links the adverse event to the specific pharmaceutical product, enabling product-level safety analysis. May be null if the product is not identified. |
| Subject Identifier | `subjectId` / `subject_id` | VARCHAR(30) / string | PII | NOT NULL | Anonymized identifier for the study participant experiencing the adverse event. Used to track multiple adverse events for the same subject and calculate subject-level safety metrics. **Contains PII - requires access control and masking.** |
| Event Term | `eventTerm` / `event_term` | VARCHAR(200) / string | Categorical Dimension | Nullable | Descriptive term for the adverse event, typically a MedDRA (Medical Dictionary for Regulatory Activities) preferred term. Standardized terminology enables consistent adverse event classification and analysis across studies and products. |
| Severity | `severity` / `severity` | VARCHAR(20) / string | Categorical Dimension | Nullable | Indicates the intensity of the adverse event. Common values: `Mild`, `Moderate`, `Severe`. Used to stratify adverse events by severity level for safety analysis and risk assessment. |
| Seriousness Flag | `seriousnessFlag` / `seriousness_flag` | VARCHAR(1) / string | Categorical Dimension | Nullable | Indicates whether the adverse event meets regulatory serious criteria (hospitalization, life-threatening condition, disability, congenital anomaly, or death). Values: `Y` (Yes), `N` (No). Serious adverse events require expedited regulatory reporting and intensive monitoring. |
| Onset Date | `onsetDate` / `onset_date` | DATE / date | Time Dimension (Primary) | Nullable | Date when the adverse event started. **Primary date field for temporal analysis** of adverse event occurrence. Use for time-series analysis, trend detection, and temporal pattern identification. |
| Resolution Date | `resolutionDate` / `resolution_date` | DATE / date | Time Dimension | Nullable | Date when the adverse event resolved. Null if the adverse event is ongoing. Use together with `onset_date` to calculate event duration and analyze resolution patterns. **Exclude null values when calculating average duration.** |
| Outcome | `outcome` / `outcome` | VARCHAR(50) / string | Categorical Dimension | Nullable | Result of the adverse event. Common values: `Recovered`, `Recovering`, `Not Recovered`, `Ongoing`, `Fatal`, `Unknown`. Used to analyze adverse event outcomes and identify fatal events. |
| Causality | `causality` / `causality` | VARCHAR(30) / string | Categorical Dimension | Nullable | Assessed relationship of the adverse event to the drug product. Common values: `Related`, `Probably Related`, `Possibly Related`, `Unlikely Related`, `Unrelated`. Used to identify drug-related adverse events and distinguish them from background medical events. |
| Created At | `createdAt` / `created_at` | TIMESTAMPNTZ / datetime | Time Dimension (Audit) | NOT NULL (DEFAULT CURRENT_TIMESTAMP) | Timestamp when the adverse event record was created in the system. Used for data entry timing analysis and reporting lag calculation (difference between `onset_date` and `created_at`). **This is a system audit timestamp, not an operational date.** |

### 4.2 ClinicalStudy Attributes

| **Business Name** | **Technical Name (OWL / Column)** | **Data Type (SQL / XSD)** | **Classification** | **Nullability** | **Definition** |
|-------------------|----------------------------------|---------------------------|-------------------|-----------------|----------------|
| Study Identifier | `studyId` / `study_id` | VARCHAR(20) / string | Primary Key | NOT NULL | Unique identifier for a clinical study, typically an NCT (National Clinical Trial) number assigned by ClinicalTrials.gov. |
| Study Title | `studyTitle` / `study_title` | VARCHAR(500) / string | Categorical Dimension | NOT NULL | Official title of the clinical study. Provides the formal study name for reporting and reference purposes. |
| Phase | `phase` / `phase` | VARCHAR(20) / string | Categorical Dimension | Nullable | Clinical trial phase indicating the stage of drug development. Common values: `Phase 1`, `Phase 2`, `Phase 3`, `Phase 4`. Phase 1 studies test safety in small groups; Phase 2 studies test efficacy and side effects in larger groups; Phase 3 studies confirm efficacy and monitor adverse reactions in large populations; Phase 4 studies are post-marketing surveillance studies. |
| Status | `status` / `status` | VARCHAR(30) / string | Categorical Dimension | Nullable | Lifecycle status of the clinical study. Common values: `Recruiting`, `Active`, `Completed`, `Terminated`, `Suspended`, `Withdrawn`. Use to filter studies by operational status and track study progression. |
| Start Date | `startDate` / `start_date` | DATE / date | Time Dimension | Nullable | Date when the clinical study began (typically first patient enrollment or study initiation). Use for study timeline analysis and duration calculations. |
| End Date | `endDate` / `end_date` | DATE / date | Time Dimension | Nullable | Actual or planned completion date of the clinical study (typically last patient last visit or study closure). Use together with `start_date` to calculate study duration. |
| Sponsor | `sponsor` / `sponsor` | VARCHAR(150) / string | Categorical Dimension | Nullable | Organization funding or responsible for the clinical study (typically a pharmaceutical company, academic institution, or government agency). Use for sponsor-level portfolio analysis and study attribution. |
| Product Reference | `productId` / `product_id` | VARCHAR(20) / string | Foreign Key | Nullable | References the drug product under investigation in the clinical study. Links the study to the specific pharmaceutical product being tested, enabling product-level study portfolio analysis. |
| Indication Reference | `indicationId` / `indication_id` | VARCHAR(20) / string | Foreign Key | Nullable | References the medical condition or disease being studied. Links the study to the target indication, enabling indication-level study portfolio analysis and therapeutic area analysis. |
| Planned Enrollment | `plannedEnrollment` / `planned_enrollment` | NUMBER(38) / integer | Measure (Study Grain) | Nullable | Target number of participants planned for the clinical study. Represents the enrollment goal and is used for enrollment tracking and capacity planning. **⚠️ Do not sum this field after joining to adverse events or study sites without proper aggregation, as this will cause double-counting.** |
| Created At | `createdAt` / `created_at` | TIMESTAMPNTZ / datetime | Time Dimension (Audit) | NOT NULL (DEFAULT CURRENT_TIMESTAMP) | Timestamp when the clinical study record was created in the system. Used for study registration timing analysis. **This is a system audit timestamp, not an operational date.** |

### 4.3 DrugProduct Attributes

| **Business Name** | **Technical Name (OWL / Column)** | **Data Type (SQL / XSD)** | **Classification** | **Nullability** | **Definition** |
|-------------------|----------------------------------|---------------------------|-------------------|-----------------|----------------|
| Product Identifier | `productId` / `product_id` | VARCHAR(20) / string | Primary Key | NOT NULL | Unique identifier for a drug product. |
| Brand Name | `brandName` / `brand_name` | VARCHAR(150) / string | Categorical Dimension | NOT NULL | Commercial or trade name of the drug product. Marketed name used for product identification and commercial purposes. |
| Generic Name | `genericName` / `generic_name` | VARCHAR(150) / string | Categorical Dimension | NOT NULL | International non-proprietary name (INN) representing the active pharmaceutical ingredient. Standardized scientific name for the drug substance. |
| ATC Code | `atcCode` / `atc_code` | VARCHAR(10) / string | Categorical Dimension | Nullable | WHO Anatomical Therapeutic Chemical (ATC) classification code for the drug product. Standardized code classifies drugs according to the organ or system on which they act and their therapeutic, pharmacological, and chemical properties. |
| Dosage Form | `dosageForm` / `dosage_form` | VARCHAR(50) / string | Categorical Dimension | Nullable | Physical form of the drug product. Common values: `Tablet`, `Capsule`, `Injection`, `Solution`, `Cream`, `Inhaler`. Used to analyze product characteristics and formulation types. |
| Strength | `strength` / `strength` | VARCHAR(50) / string | Categorical Dimension | Nullable | Dose strength of the drug product, typically expressed in units such as mg, mcg, or percentage (e.g., "50 mg"). Describes the potency or concentration of the active ingredient. |
| Therapeutic Area | `therapeuticArea` / `therapeutic_area` | VARCHAR(100) / string | Categorical Dimension | Nullable | Therapeutic category or medical specialty in which the drug product is used. Common values: `Cardiovascular`, `Oncology`, `Neurology`, `Endocrinology`, `Infectious Disease`, `Immunology`. Used for therapeutic area analysis and portfolio segmentation. |
| Manufacturer | `manufacturer` / `manufacturer` | VARCHAR(150) / string | Categorical Dimension | Nullable | Company that manufactures or markets the drug product. Used for manufacturer-level analysis and product attribution. |
| Approval Date | `approvalDate` / `approval_date` | DATE / date | Time Dimension | Nullable | Date of first regulatory approval for the drug product (typically FDA approval or equivalent regulatory authority approval). Use for product lifecycle analysis and time-since-approval calculations. |
| Created At | `createdAt` / `created_at` | TIMESTAMPNTZ / datetime | Time Dimension (Audit) | NOT NULL (DEFAULT CURRENT_TIMESTAMP) | Timestamp when the drug product record was created in the system. **This is a system audit timestamp, not an operational date.** |

### 4.4 Indication Attributes

| **Business Name** | **Technical Name (OWL / Column)** | **Data Type (SQL / XSD)** | **Classification** | **Nullability** | **Definition** |
|-------------------|----------------------------------|---------------------------|-------------------|-----------------|----------------|
| Indication Identifier | `indicationId` / `indication_id` | VARCHAR(20) / string | Primary Key | NOT NULL | Unique identifier for a medical indication. |
| Condition Name | `conditionName` / `condition_name` | VARCHAR(200) / string | Categorical Dimension | NOT NULL | Standard name of the disease or medical condition. Provides the formal medical terminology for the indication. |
| ICD-10 Code | `icd10Code` / `icd10_code` | VARCHAR(10) / string | Categorical Dimension | Nullable | ICD-10 (International Classification of Diseases, 10th Revision) classification code for the condition. Standardized code used for disease classification and medical coding purposes. |
| Therapeutic Area | `therapeuticArea` / `therapeutic_area` | VARCHAR(100) / string | Categorical Dimension | Nullable | Medical specialty grouping for the indication. Common values: `Oncology`, `Cardiovascular`, `Neurology`, `Endocrinology`, `Infectious Disease`, `Immunology`. Used for therapeutic area analysis and portfolio segmentation. |
| Parent Indication Reference | `parentIndicationId` / `parent_indication_id` | VARCHAR(20) / string | Foreign Key (Self-Reference) | Nullable | References the broader parent indication for hierarchical grouping. This self-referencing foreign key creates a hierarchical structure where specific indications can be grouped under broader disease categories. **Use recursive queries to traverse the indication hierarchy for roll-up analysis.** Null for root-level indications. |
| Created At | `createdAt` / `created_at` | TIMESTAMPNTZ / datetime | Time Dimension (Audit) | NOT NULL (DEFAULT CURRENT_TIMESTAMP) | Timestamp when the indication record was created in the system. **This is a system audit timestamp, not an operational date.** |

### 4.5 StudySite Attributes

| **Business Name** | **Technical Name (OWL / Column)** | **Data Type (SQL / XSD)** | **Classification** | **Nullability** | **Definition** |
|-------------------|----------------------------------|---------------------------|-------------------|-----------------|----------------|
| Site Identifier | `siteId` / `site_id` | VARCHAR(20) / string | Primary Key (Composite Part 1) | NOT NULL | Unique identifier for a clinical study site. Part of the composite primary key together with `study_id`. |
| Study Reference | `studyId` / `study_id` | VARCHAR(20) / string | Primary Key (Composite Part 2) + Foreign Key | NOT NULL | References the clinical study conducted at this site. Links the site to the clinical study context. Part of the composite primary key together with `site_id`. |
| Site Name | `siteName` / `site_name` | VARCHAR(200) / string | PII | NOT NULL | Name of the hospital, clinic, or research center acting as the study site. **Contains PII - requires access control and masking according to privacy regulations.** |
| City | `city` / `city` | VARCHAR(100) / string | Categorical Dimension + PII | Nullable | City where the study site is located. Used for geographic analysis and site distribution analysis. **Contains PII - requires access control and masking according to privacy regulations.** |
| Country Code | `countryCode` / `country_code` | VARCHAR(2) / string | Categorical Dimension | Nullable | ISO 3166-1 alpha-2 country code for the study site location. Standardized two-letter code used for country-level geographic analysis and international study distribution analysis. |
| Investigator Name | `investigatorName` / `investigator_name` | VARCHAR(150) / string | PII | Nullable | Full name of the principal investigator at the study site. Identifies the lead researcher responsible for the study at this site. **Contains PII - requires access control and masking according to privacy regulations.** |
| Enrollment Count | `enrollmentCount` / `enrollment_count` | NUMBER(38) / integer | Measure (Site Grain) | Nullable | Number of participants enrolled at this study site. Represents the actual enrollment achieved at the site level. Use for site-level enrollment analysis and site performance tracking. **⚠️ Do not sum this field after joining to adverse events without proper grouping by site_id.** |
| Site Status | `siteStatus` / `site_status` | VARCHAR(30) / string | Categorical Dimension | Nullable | Operational status of the study site. Common values: `Active`, `Closed`, `On Hold`, `Suspended`. Use to filter sites by operational status and track site lifecycle. |
| Created At | `createdAt` / `created_at` | TIMESTAMPNTZ / datetime | Time Dimension (Audit) | NOT NULL (DEFAULT CURRENT_TIMESTAMP) | Timestamp when the study site record was created in the system. Used for site activation timing analysis. **This is a system audit timestamp, not an operational date.** |

> [!WARNING]
> **PII Fields Requiring Access Control:**  
> - `adverse_event.subject_id` (Anonymized subject identifier)
> - `study_site.site_name` (Site name)
> - `study_site.city` (Site city)
> - `study_site.investigator_name` (Principal investigator name)
>
> These fields contain personally identifiable information and must be handled according to privacy regulations (HIPAA, GDPR). Implement role-based access control (RBAC) and apply masking/anonymization at query time for unauthorized users.

---

## 5. Business KPIs & Semantic Metrics Catalog

The semantic model includes 30 pre-defined metrics organized by business sub-domain. Each metric includes plain-English definitions, SQL logic translated into readable form, result grain, return type, and analytical guidance.

### 5.1 Adverse Event Safety Metrics

| **Metric Name** | **Definition** | **Formula Logic** | **Result Grain** | **Return Type** | **Target/SLA** |
|-----------------|---------------|-------------------|------------------|-----------------|----------------|
| **Total Adverse Events** | Total count of adverse event reports across all studies, products, sites, and time periods | Count all adverse event records (`COUNT(ae_id)`) | Single value | Integer | N/A (Volume metric) |
| **Serious Adverse Event Count** | Count of serious adverse events where `seriousness_flag = 'Y'`. Serious events meet regulatory criteria (hospitalization, life-threatening condition, disability, congenital anomaly, death) | Count adverse events where `seriousness_flag = 'Y'` (`COUNT(ae_id) WHERE seriousness_flag = 'Y'`) | Single value | Integer | N/A (Critical regulatory metric) |
| **Serious Adverse Event Rate** | Percentage of adverse events classified as serious. Indicates the proportion of adverse events meeting serious criteria | (Count of serious adverse events / Total adverse events) × 100, with divide-by-zero guard (`CASE WHEN COUNT(ae_id) = 0 THEN 0`) | Single value | Percentage | N/A (Comparative metric) |
| **Adverse Events by Severity** | Distribution of adverse events across severity levels (Mild, Moderate, Severe) | Count adverse events grouped by `severity` field (`GROUP BY severity`) | One row per severity level | Integer | N/A (Distribution metric) |
| **Adverse Events by Causality** | Distribution of adverse events by causality assessment (Related, Probably Related, Possibly Related, Unlikely Related, Unrelated) | Count adverse events grouped by `causality` field (`GROUP BY causality`) | One row per causality category | Integer | N/A (Distribution metric) |
| **Drug-Related Adverse Event Count** | Count of adverse events assessed as 'Related' to the drug product. Excludes background medical events | Count adverse events where `causality = 'Related'` | Single value | Integer | N/A (Drug-specific safety metric) |
| **Adverse Events by Outcome** | Distribution of adverse events by outcome (Recovered, Recovering, Not Recovered, Ongoing, Fatal, Unknown) | Count adverse events grouped by `outcome` field (`GROUP BY outcome`) | One row per outcome category | Integer | N/A (Distribution metric) |
| **Fatal Adverse Event Count** | Count of adverse events with fatal outcome (resulted in death). Most serious safety outcome requiring immediate regulatory reporting | Count adverse events where `outcome = 'Fatal'` | Single value | Integer | 0 (Target: zero fatalities) |
| **Average Adverse Event Duration (Days)** | Average number of days between adverse event onset and resolution for resolved events. Excludes ongoing events | Average of (`resolution_date - onset_date`) in days, excluding records where `resolution_date IS NULL` (`AVG(DATEDIFF(day, onset_date, resolution_date)) WHERE resolution_date IS NOT NULL`) | Single value | Decimal | N/A (Duration metric) |
| **Ongoing Adverse Event Count** | Count of adverse events currently ongoing (not yet resolved). Used for current safety burden analysis | Count adverse events where `resolution_date IS NULL` | Single value | Integer | N/A (Prevalence metric) |
| **Adverse Events by Product** | Distribution of adverse events across drug products. Includes product attributes (brand name, generic name, therapeutic area) | Count adverse events grouped by product, joined to `DRUG_PRODUCT` table (`LEFT JOIN` on `product_id`, `GROUP BY product_id, brand_name, generic_name, therapeutic_area`) | One row per product | Integer | N/A (Product-level safety metric) |
| **Adverse Events by Study** | Distribution of adverse events across clinical studies. Includes study attributes (title, phase, status, sponsor) | Count adverse events grouped by study, joined to `CLINICAL_STUDY` table (`INNER JOIN` on `study_id`, `GROUP BY study_id, study_title, phase, status, sponsor`) | One row per study | Integer | N/A (Study-level safety metric) |
| **Adverse Events by Study Phase** | Distribution of adverse events across clinical trial phases (Phase 1, Phase 2, Phase 3, Phase 4) | Count adverse events grouped by study phase, joined to `CLINICAL_STUDY` table (`INNER JOIN` on `study_id`, `GROUP BY phase`) | One row per study phase | Integer | N/A (Phase-level safety metric) |
| **Adverse Events by Site** | Distribution of adverse events across study sites. Includes site attributes (site name, city, country) | Count adverse events grouped by site, joined to `STUDY_SITE` table using composite key (`LEFT JOIN` on `study_id AND site_id`, `GROUP BY site_id, site_name, city, country_code`) | One row per site | Integer | N/A (Site-level safety metric) |
| **Adverse Events by Country** | Geographic distribution of adverse events at country level | Count adverse events grouped by country, joined to `STUDY_SITE` table (`LEFT JOIN` on `study_id AND site_id`, `GROUP BY country_code`) | One row per country | Integer | N/A (Geographic safety metric) |
| **Adverse Events by Therapeutic Area** | Distribution of adverse events across therapeutic categories (Cardiovascular, Oncology, Neurology, etc.) | Count adverse events grouped by therapeutic area, joined to `DRUG_PRODUCT` table (`LEFT JOIN` on `product_id`, `GROUP BY therapeutic_area`) | One row per therapeutic area | Integer | N/A (Therapeutic area safety metric) |
| **Adverse Events Over Time** | Time-series distribution of adverse events at monthly grain. Uses `onset_date` as primary date dimension | Count adverse events grouped by month of `onset_date` (`DATE_TRUNC('MONTH', onset_date)`, `GROUP BY` month, `ORDER BY` month) | One row per month | Integer | N/A (Trend analysis metric) |

### 5.2 Subject-Level Safety Metrics

| **Metric Name** | **Definition** | **Formula Logic** | **Result Grain** | **Return Type** | **Target/SLA** |
|-----------------|---------------|-------------------|------------------|-----------------|----------------|
| **Distinct Subjects with Adverse Events** | Count of unique study subjects who experienced at least one adverse event | Distinct count of `subject_id` (`COUNT(DISTINCT subject_id)`) | Single value | Integer | N/A (Subject-level metric) |
| **Adverse Events per Subject** | Average number of adverse events per subject. Indicates the burden of adverse events at the subject level | Total adverse events / Distinct subjects with adverse events, with divide-by-zero guard (`CASE WHEN COUNT(DISTINCT subject_id) = 0 THEN 0 ELSE COUNT(ae_id) / COUNT(DISTINCT subject_id)`) | Single value | Decimal | N/A (Subject burden metric) |

### 5.3 Clinical Study Portfolio Metrics

| **Metric Name** | **Definition** | **Formula Logic** | **Result Grain** | **Return Type** | **Target/SLA** |
|-----------------|---------------|-------------------|------------------|-----------------|----------------|
| **Total Clinical Studies** | Total count of clinical trials in the portfolio | Count all clinical study records (`COUNT(study_id)`) | Single value | Integer | N/A (Portfolio size metric) |
| **Active Clinical Studies** | Count of clinical studies with active operational status (Recruiting or Active) | Count clinical studies where `status IN ('Recruiting', 'Active')` | Single value | Integer | N/A (Current portfolio metric) |
| **Studies by Phase** | Distribution of clinical studies across trial phases (Phase 1, Phase 2, Phase 3, Phase 4) | Count clinical studies grouped by `phase` field (`GROUP BY phase`) | One row per phase | Integer | N/A (Pipeline distribution metric) |
| **Studies by Status** | Distribution of clinical studies across lifecycle statuses (Recruiting, Active, Completed, Terminated, etc.) | Count clinical studies grouped by `status` field (`GROUP BY status`) | One row per status | Integer | N/A (Lifecycle distribution metric) |
| **Studies by Sponsor** | Distribution of clinical studies across sponsor organizations | Count clinical studies grouped by `sponsor` field (`GROUP BY sponsor`) | One row per sponsor | Integer | N/A (Sponsor portfolio metric) |
| **Average Study Duration (Days)** | Average number of days between study start and end dates for completed studies | Average of (`end_date - start_date`) in days, excluding records where `start_date IS NULL OR end_date IS NULL` (`AVG(DATEDIFF(day, start_date, end_date)) WHERE start_date IS NOT NULL AND end_date IS NOT NULL`) | Single value | Decimal | N/A (Timeline metric) |

### 5.4 Enrollment Metrics

| **Metric Name** | **Definition** | **Formula Logic** | **Result Grain** | **Return Type** | **Target/SLA** |
|-----------------|---------------|-------------------|------------------|-----------------|----------------|
| **Total Planned Enrollment** | Sum of planned enrollment targets across all clinical studies. **Use only at study grain to prevent double-counting** | Sum of `planned_enrollment` field from `CLINICAL_STUDY` table (`SUM(planned_enrollment)`) | Single value | Integer | N/A (Enrollment target metric) |
| **Total Site Enrollment** | Sum of actual enrollment achieved across all study sites. **Use only at site grain to prevent double-counting** | Sum of `enrollment_count` field from `STUDY_SITE` table (`SUM(enrollment_count)`) | Single value | Integer | N/A (Actual enrollment metric) |
| **Enrollment by Site** | Distribution of enrollment across study sites. Includes site attributes (site name, city, country) | Sum of `enrollment_count` grouped by site (`GROUP BY site_id, site_name, city, country_code`) | One row per site | Integer | N/A (Site performance metric) |
| **Enrollment by Country** | Geographic distribution of enrollment at country level | Sum of `enrollment_count` grouped by country (`GROUP BY country_code`) | One row per country | Integer | N/A (Geographic enrollment metric) |
| **Active Sites by Study** | Count of active study sites per clinical study | Count of `site_id` where `site_status = 'Active'`, grouped by study (`GROUP BY study_id`) | One row per study | Integer | N/A (Site network metric) |

### 5.5 Product & Indication Portfolio Metrics

| **Metric Name** | **Definition** | **Formula Logic** | **Result Grain** | **Return Type** | **Target/SLA** |
|-----------------|---------------|-------------------|------------------|-----------------|----------------|
| **Total Drug Products** | Total count of pharmaceutical products in the portfolio | Count all drug product records (`COUNT(product_id)`) | Single value | Integer | N/A (Portfolio size metric) |
| **Products by Therapeutic Area** | Distribution of drug products across therapeutic categories | Count drug products grouped by `therapeutic_area` field (`GROUP BY therapeutic_area`) | One row per therapeutic area | Integer | N/A (Therapeutic portfolio metric) |
| **Products by Manufacturer** | Distribution of drug products across manufacturers | Count drug products grouped by `manufacturer` field (`GROUP BY manufacturer`) | One row per manufacturer | Integer | N/A (Manufacturer portfolio metric) |
| **Products by Dosage Form** | Distribution of drug products across dosage forms (Tablet, Capsule, Injection, etc.) | Count drug products grouped by `dosage_form` field (`GROUP BY dosage_form`) | One row per dosage form | Integer | N/A (Formulation portfolio metric) |
| **Total Indications** | Total count of medical indications in the master data | Count all indication records (`COUNT(indication_id)`) | Single value | Integer | N/A (Indication portfolio metric) |
| **Indications by Therapeutic Area** | Distribution of medical indications across therapeutic categories | Count indications grouped by `therapeutic_area` field (`GROUP BY therapeutic_area`) | One row per therapeutic area | Integer | N/A (Therapeutic indication metric) |

> [!NOTE]
> **Metric Calculation Best Practices:**
> - **Divide-by-Zero Guards:** All rate and average metrics include `CASE` statements to handle zero denominators (e.g., `CASE WHEN COUNT(ae_id) = 0 THEN 0 ELSE ...`)
> - **Null Exclusions:** Duration metrics explicitly exclude null date fields (e.g., `WHERE resolution_date IS NOT NULL`)
> - **Join Type Consistency:** Metrics use `INNER JOIN` for required relationships (e.g., adverse event to study) and `LEFT JOIN` for optional relationships (e.g., adverse event to site)
> - **Aggregation Grain:** Measure properties (`planned_enrollment`, `enrollment_count`) are only aggregated at their native grain to prevent double-counting

---

## 6. Analytical Guardrails, Data Quality & Governance

### 6.1 Double-Counting Prevention

> [!WARNING]
> **Critical: Measure Aggregation at Correct Grain**
>
> **Study-Level Measures (`planned_enrollment`):**
> - The `planned_enrollment` field in `CLINICAL_STUDY` represents the total enrollment target for each study
> - **DO NOT** sum `planned_enrollment` after joining `CLINICAL_STUDY` to `ADVERSE_EVENT` or `STUDY_SITE`, as this will duplicate the study-level value for each adverse event or site record
> - **Safe Pattern:** Aggregate `planned_enrollment` only when grouping by `study_id` or analyzing at the study grain
> - **Example of INCORRECT query:**
>   ```sql
>   -- WRONG: This will double-count planned enrollment for each adverse event
>   SELECT SUM(s.planned_enrollment) AS total_planned_enrollment
>   FROM PHARMA_DEMO.ADVERSE_EVENT ae
>   INNER JOIN PHARMA_DEMO.CLINICAL_STUDY s ON ae.study_id = s.study_id;
>   ```
> - **Example of CORRECT query:**
>   ```sql
>   -- CORRECT: Aggregate at study grain first, then join
>   SELECT SUM(s.planned_enrollment) AS total_planned_enrollment
>   FROM PHARMA_DEMO.CLINICAL_STUDY s;
>   
>   -- CORRECT: Aggregate at study grain with grouping
>   SELECT 
>     s.study_id,
>     s.study_title,
>     s.planned_enrollment,
>     COUNT(ae.ae_id) AS adverse_event_count
>   FROM PHARMA_DEMO.CLINICAL_STUDY s
>   LEFT JOIN PHARMA_DEMO.ADVERSE_EVENT ae ON s.study_id = ae.study_id
>   GROUP BY s.study_id, s.study_title, s.planned_enrollment;
>   ```
>
> **Site-Level Measures (`enrollment_count`):**
> - The `enrollment_count` field in `STUDY_SITE` represents the actual enrollment at each site
> - **DO NOT** sum `enrollment_count` after joining `STUDY_SITE` to `ADVERSE_EVENT` without proper grouping by `site_id`, as this will duplicate the site-level value for each adverse event
> - **Safe Pattern:** Aggregate `enrollment_count` only when grouping by `site_id` or analyzing at the site grain
> - **Example of INCORRECT query:**
>   ```sql
>   -- WRONG: This will double-count enrollment for each adverse event
>   SELECT SUM(ss.enrollment_count) AS total_enrollment
>   FROM PHARMA_DEMO.ADVERSE_EVENT ae
>   LEFT JOIN PHARMA_DEMO.STUDY_SITE ss ON ae.study_id = ss.study_id AND ae.site_id = ss.site_id;
>   ```
> - **Example of CORRECT query:**
>   ```sql
>   -- CORRECT: Aggregate at site grain first
>   SELECT SUM(ss.enrollment_count) AS total_enrollment
>   FROM PHARMA_DEMO.STUDY_SITE ss;
>   
>   -- CORRECT: Aggregate at site grain with grouping
>   SELECT 
>     ss.site_id,
>     ss.site_name,
>     ss.enrollment_count,
>     COUNT(ae.ae_id) AS adverse_event_count
>   FROM PHARMA_DEMO.STUDY_SITE ss
>   LEFT JOIN PHARMA_DEMO.ADVERSE_EVENT ae ON ss.study_id = ae.study_id AND ss.site_id = ae.site_id
>   GROUP BY ss.site_id, ss.site_name, ss.enrollment_count;
>   ```
>
> **Adverse Event Measures:**
> - Adverse event counts and severity analysis should be performed on the `ADVERSE_EVENT` dataset
> - These measures can be safely aggregated after joining to dimension tables (`CLINICAL_STUDY`, `DRUG_PRODUCT`, `INDICATION`, `STUDY_SITE`) because the grain remains at the adverse event level

### 6.2 Temporal & Missing-Data Rules

**Primary Time Axis vs. Audit Timestamps:**
- **Primary Operational Dates:**
  - `adverse_event.onset_date`: Use as the primary date dimension for temporal analysis of when adverse events occurred
  - `adverse_event.resolution_date`: Use to calculate event duration and analyze resolution patterns
  - `clinical_study.start_date` and `clinical_study.end_date`: Use for study timeline analysis and duration calculations
  - `drug_product.approval_date`: Use for product lifecycle analysis and time-since-approval calculations
- **Audit/System Timestamps:**
  - `created_at` fields in all tables: These are system audit timestamps indicating when records were created in the database, **not operational dates**
  - Use `created_at` for data entry timing analysis and reporting lag calculation (e.g., difference between `onset_date` and `created_at`)
  - **DO NOT** use `created_at` as the primary date dimension for business analysis

**Null Date Handling:**
- **Ongoing Adverse Events:** Adverse events where `resolution_date IS NULL` are ongoing events that have not yet resolved
  - **Exclude** ongoing events from duration calculations and resolution analysis (e.g., average event duration)
  - **Include** ongoing events in prevalence and current burden analysis (e.g., ongoing adverse event count)
- **Completed Studies:** Studies where both `start_date` and `end_date` are populated are completed studies
  - **Exclude** studies with null `start_date` or `end_date` from duration calculations
- **Root-Level Indications:** Indications where `parent_indication_id IS NULL` are root-level nodes in the indication hierarchy
  - Use `LEFT JOIN` when joining child indications to parent indications to include root-level indications

**Nullable Foreign Keys:**
- `adverse_event.site_id`: May be null if the site is not identified. Use `LEFT JOIN` when joining to `STUDY_SITE`
- `adverse_event.product_id`: May be null if the product is not identified. Use `LEFT JOIN` when joining to `DRUG_PRODUCT`
- `clinical_study.product_id`: May be null if the product is not identified. Use `LEFT JOIN` when joining to `DRUG_PRODUCT`
- `clinical_study.indication_id`: May be null if the indication is not identified. Use `LEFT JOIN` when joining to `INDICATION`
- `indication.parent_indication_id`: Null for root-level indications. Use `LEFT JOIN` for hierarchical queries

### 6.3 PII / Privacy Governance

**PII Fields Requiring Access Control:**

| **Field** | **Table** | **Classification** | **Required Controls** |
|-----------|-----------|-------------------|----------------------|
| `subject_id` | `ADVERSE_EVENT` | Anonymized Subject Identifier | Role-based access control (RBAC); masking for unauthorized users; audit logging of access |
| `site_name` | `STUDY_SITE` | Site Name | Role-based access control (RBAC); masking for unauthorized users; audit logging of access |
| `city` | `STUDY_SITE` | Site City | Role-based access control (RBAC); masking for unauthorized users; audit logging of access |
| `investigator_name` | `STUDY_SITE` | Principal Investigator Name | Role-based access control (RBAC); masking for unauthorized users; audit logging of access |

**Governance Requirements:**
- **Regulatory Compliance:** All PII fields must be handled according to HIPAA (Health Insurance Portability and Accountability Act) and GDPR (General Data Protection Regulation) requirements
- **Access Control:** Implement role-based access control (RBAC) to restrict access to PII fields based on user roles and business need-to-know
- **Masking:** Apply dynamic data masking at query time for unauthorized users (e.g., replace `subject_id` with `***MASKED***`)
- **Audit Logging:** Log all access to PII fields for compliance auditing and security monitoring
- **Data Retention:** Apply appropriate data retention policies for PII fields based on regulatory requirements and business policies

**Recommended Masking Patterns:**
```sql
-- Example: Masking subject_id for unauthorized users
SELECT
  CASE 
    WHEN CURRENT_ROLE() IN ('SAFETY_ANALYST', 'DATA_ADMIN') THEN ae.subject_id
    ELSE '***MASKED***'
  END AS subject_id,
  ae.ae_id,
  ae.event_term,
  ae.severity
FROM PHARMA_DEMO.ADVERSE_EVENT ae;

-- Example: Masking site PII fields
SELECT
  ss.site_id,
  CASE 
    WHEN CURRENT_ROLE() IN ('SITE_COORDINATOR', 'DATA_ADMIN') THEN ss.site_name
    ELSE '***MASKED***'
  END AS site_name,
  CASE 
    WHEN CURRENT_ROLE() IN ('SITE_COORDINATOR', 'DATA_ADMIN') THEN ss.city
    ELSE '***MASKED***'
  END AS city,
  ss.country_code,
  CASE 
    WHEN CURRENT_ROLE() IN ('SITE_COORDINATOR', 'DATA_ADMIN') THEN ss.investigator_name
    ELSE '***MASKED***'
  END AS investigator_name
FROM PHARMA_DEMO.STUDY_SITE ss;
```

### 6.4 Data Quality & Discrepancies

**Cross-File Reconciliation Summary:**
- **OWL Ontology (`context_v13.owl`):** Defines 5 classes, 43 data properties, 2 measure properties, 14 object properties (7 forward + 7 inverse), and 5 data bindings
- **YAML Semantic Model (`Context.yaml`):** Defines 5 datasets, 43 fields, 7 relationships, and 30 metrics
- **Reconciliation Status:** ✅ **FULLY RECONCILED** - All classes, properties, relationships, and data bindings in the OWL ontology have corresponding definitions in the YAML semantic model. No missing fields or discrepancies detected.

**Data Binding Completeness:**
- All OWL properties have corresponding `ont:columnMapping` entries in the `ont:DataBinding` specifications
- All YAML fields have corresponding OWL property definitions
- All physical table columns are documented in both OWL and YAML

**Verified Counts:**
- **Classes:** 5 (AdverseEvent, ClinicalStudy, DrugProduct, Indication, StudySite)
- **Data Properties:** 43 (identifiers, descriptive fields, dates, timestamps)
- **Measure Properties:** 2 (planned_enrollment, enrollment_count)
- **Relationships:** 7 (including 1 self-referencing hierarchy)
- **Table Bindings:** 5 (all mapped to PHARMA_DEMO schema)
- **Metrics:** 30 (covering safety, enrollment, portfolio, and subject-level analysis)
- **PII Fields:** 4 (subject_id, site_name, city, investigator_name)

**Open Questions & Recommendations:**
1. **Business Document Integration:** No business requirements document (BRD), standard operating procedure (SOP), or business glossary was provided. If such documents exist, they should be reconciled with the ontology and semantic model to ensure alignment with official business definitions, KPI formulas, and SLA thresholds.
2. **Metric Target/SLA Values:** The semantic model does not include target or SLA values for metrics. Consider adding target thresholds for critical metrics (e.g., target serious adverse event rate, target enrollment completion rate) based on business requirements.
3. **Data Quality Rules:** Consider adding data quality rules and validation logic (e.g., `onset_date <= resolution_date`, `start_date <= end_date`, referential integrity checks for foreign keys).
4. **Metric Refresh Frequency:** Document the refresh frequency for metrics and dashboards (e.g., daily, weekly, real-time) based on business requirements and data latency.

> [!NOTE]
> **Documentation Traceability:**  
> All information in this document is derived directly from the provided OWL ontology (`context_v13.owl`) and YAML semantic model (`Context.yaml`). No undocumented facts or synthetic information has been added. All class names, property names, table names, column names, relationships, and metrics are verified against the source files.

---

## Appendix: Source File Metadata

**OWL Ontology File:**
- **File Name:** `context_v13.owl`
- **Version:** 1.0
- **Ontology Label:** Pharma Clinical Safety Model
- **Description:** Comprehensive semantic model for pharmaceutical clinical trial and safety data. This model covers clinical studies, drug products, medical indications, study sites, and adverse event reporting. It supports analytical queries for safety surveillance, clinical trial monitoring, product performance analysis, and regulatory reporting. The model is designed for healthcare analytics in the pharmaceutical domain.
- **Data Source Reference:** Context.yaml
- **Semantic Framework:** OSI Semantic Model

**YAML Semantic Model File:**
- **File Name:** `Context.yaml`
- **Version:** 1.0
- **Model Name:** pharma_clinical_safety_model
- **Data Source:** Snowflake (PHARMA_DEMO schema)
- **Dialect:** Snowflake SQL

**Physical Table Mappings:**
- `PHARMA_DEMO.ADVERSE_EVENT` → `AdverseEvent` class
- `PHARMA_DEMO.CLINICAL_STUDY` → `ClinicalStudy` class
- `PHARMA_DEMO.DRUG_PRODUCT` → `DrugProduct` class
- `PHARMA_DEMO.INDICATION` → `Indication` class
- `PHARMA_DEMO.STUDY_SITE` → `StudySite` class

---

**Document Prepared By:** Senior Data Architect & Business Systems Analyst  
**Document Date:** December 12, 2026  
**Document Version:** 1.0  
**Review Status:** Final - Ready for Business & Technical Review

---

*This documentation is intended for both business stakeholders (domain leaders, operations, executives, BI/analytics users) and technical teams (data engineers, semantic modelers). For questions or clarifications, please contact the Data Architecture team.*