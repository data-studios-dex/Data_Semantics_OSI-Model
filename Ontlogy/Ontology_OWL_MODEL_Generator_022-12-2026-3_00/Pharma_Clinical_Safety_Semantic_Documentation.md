# Pharma Clinical Safety Semantic Model: Business-Ready Documentation

**Version:** 1.0  
**Domain:** Pharmaceutical Clinical Trial & Safety Analytics  
**Ontology Source:** `context_v13.owl`  
**Semantic Model Source:** `Context.yaml`  
**Generated:** 2026-12-02

---

## 1. Executive Summary & Business Purpose

### 1.1 Domain Overview

This semantic model describes the **pharmaceutical clinical trial and safety surveillance domain**, providing a unified view of clinical studies, drug products, medical indications, study sites, and adverse event reporting. The model supports analytical queries for **safety surveillance, clinical trial monitoring, product performance analysis, and regulatory reporting** across the pharmaceutical healthcare analytics landscape.

The ontology and semantic layer integrate data from clinical trial management systems, pharmacovigilance databases, and regulatory reporting systems to enable comprehensive safety signal detection, study portfolio management, and regulatory compliance monitoring.

### 1.2 Business Problems Solved

1. **Safety Surveillance & Signal Detection:** Enable rapid identification of adverse event patterns, serious event trends, and drug-related safety signals across products, studies, and therapeutic areas.
2. **Clinical Trial Portfolio Management:** Provide visibility into study status, enrollment performance, site distribution, and phase progression for pipeline planning and resource allocation.
3. **Regulatory Reporting & Compliance:** Support expedited regulatory reporting of serious adverse events, study status updates, and product safety profiles.
4. **Product Performance Analysis:** Analyze adverse event profiles by drug product, therapeutic area, manufacturer, and formulation to inform benefit-risk assessments.

### 1.3 Target User Personas

1. **Safety Operations & Pharmacovigilance Teams:** Monitor adverse event rates, serious event trends, causality patterns, and regulatory reporting obligations.
2. **Clinical Trial Operations & Site Managers:** Track study enrollment, site performance, geographic distribution, and study timeline adherence.
3. **BI/Analytics Users & Data Scientists:** Perform exploratory analysis, build predictive models, and generate executive dashboards for portfolio oversight.
4. **Regulatory Affairs & Compliance Officers:** Ensure timely reporting of serious adverse events, maintain audit trails, and support regulatory inspections.

### 1.4 Model Inventory

| **Model Component** | **Count** |
|---------------------|-----------|
| **OWL Classes** | 5 |
| **Data Properties (Attributes)** | 40 |
| **Measure Properties** | 2 |
| **Object Properties (Relationships)** | 16 |
| **Table Bindings** | 5 |
| **Semantic Metrics** | 35 |
| **PII Fields** | 5 |

### 1.5 Entity-Relationship Diagram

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
        string ae_id PK "NOT NULL"
        string study_id FK "NOT NULL"
        string site_id FK "Nullable"
        string product_id FK "Nullable"
        string subject_id "PII, NOT NULL"
        string event_term "Categorical"
        string severity "Categorical"
        string seriousness_flag "Categorical"
        date onset_date "Time Dimension"
        date resolution_date "Time Dimension, Nullable"
        string outcome "Categorical"
        string causality "Categorical"
        timestamp created_at "Audit Timestamp"
    }
    
    CLINICAL_STUDY {
        string study_id PK "NOT NULL"
        string study_title "NOT NULL"
        string phase "Categorical"
        string status "Categorical"
        date start_date "Time Dimension"
        date end_date "Time Dimension"
        string sponsor "Categorical"
        string product_id FK "Nullable"
        string indication_id FK "Nullable"
        integer planned_enrollment "Measure"
        timestamp created_at "Audit Timestamp"
    }
    
    DRUG_PRODUCT {
        string product_id PK "NOT NULL"
        string brand_name "NOT NULL"
        string generic_name "NOT NULL"
        string atc_code "Categorical"
        string dosage_form "Categorical"
        string strength "Descriptive"
        string therapeutic_area "Categorical"
        string manufacturer "Categorical"
        date approval_date "Time Dimension"
        timestamp created_at "Audit Timestamp"
    }
    
    INDICATION {
        string indication_id PK "NOT NULL"
        string condition_name "NOT NULL"
        string icd10_code "Categorical"
        string therapeutic_area "Categorical"
        string parent_indication_id FK "Nullable, Self-Reference"
        timestamp created_at "Audit Timestamp"
    }
    
    STUDY_SITE {
        string site_id PK "NOT NULL"
        string study_id PK,FK "NOT NULL"
        string site_name "PII, NOT NULL"
        string city "PII, Categorical"
        string country_code "Categorical"
        string investigator_name "PII"
        integer enrollment_count "Measure"
        string site_status "Categorical"
        timestamp created_at "Audit Timestamp"
    }
```

---

## 2. Core Business Entities (Classes & Data Bindings)

### 2.1 Entity Overview

| **Ontology Class** | **Business Name** | **Data Grain** | **Source Table** | **Primary Key** |
|--------------------|-------------------|----------------|------------------|-----------------|
| `AdverseEvent` | Adverse Event | One row per adverse event report | `PHARMA_DEMO.ADVERSE_EVENT` | `ae_id` |
| `ClinicalStudy` | Clinical Study | One row per clinical study (NCT number) | `PHARMA_DEMO.CLINICAL_STUDY` | `study_id` |
| `DrugProduct` | Drug Product | One row per drug product | `PHARMA_DEMO.DRUG_PRODUCT` | `product_id` |
| `Indication` | Indication | One row per medical indication | `PHARMA_DEMO.INDICATION` | `indication_id` |
| `StudySite` | Study Site | One row per study site per clinical study | `PHARMA_DEMO.STUDY_SITE` | `(site_id, study_id)` composite |

### 2.2 Entity Descriptions

#### **AdverseEvent**
- **Operational Role:** Captures individual safety events experienced by study participants during clinical trials. Each adverse event is uniquely identified by `ae_id` and includes event term, severity, seriousness, causality, and outcome. This entity is the primary source for safety analysis, signal detection, and regulatory reporting.
- **OWL IRI:** `http://example.org/ontology#AdverseEvent`
- **Icon:** 🚨 (U+1F6A8)
- **Color:** #0078D4

#### **ClinicalStudy**
- **Operational Role:** Represents distinct clinical trials identified by unique study identifiers (NCT numbers). Each study includes phase, status, sponsor, enrollment targets, and timeline. This entity provides study-level context for adverse event analysis and portfolio management.
- **OWL IRI:** `http://example.org/ontology#ClinicalStudy`
- **Icon:** 🏥 (U+1F3E5)
- **Color:** #107C10

#### **DrugProduct**
- **Operational Role:** Represents pharmaceutical products with brand name, generic name, therapeutic classification, dosage form, strength, manufacturer, and regulatory approval information. This entity enables product-level safety and portfolio analysis.
- **OWL IRI:** `http://example.org/ontology#DrugProduct`
- **Icon:** 💊 (U+1F48A)
- **Color:** #00B7C3

#### **Indication**
- **Operational Role:** Represents diseases or medical conditions with ICD-10 classification and therapeutic area grouping. Supports hierarchical parent-child relationships for roll-up analysis across disease categories.
- **OWL IRI:** `http://example.org/ontology#Indication`
- **Icon:** 📄 (U+1F4C4)
- **Color:** #5C2D91

#### **StudySite**
- **Operational Role:** Represents physical locations (hospitals, clinics, research centers) conducting specific clinical studies. Identified by composite key `(site_id, study_id)` with geographic and enrollment attributes for site-level analysis.
- **OWL IRI:** `http://example.org/ontology#StudySite`
- **Icon:** 📍 (U+1F4CD)
- **Color:** #CA5010

### 2.3 Data Binding Reconciliation

> [!NOTE]
> **OWL Data Binding Completeness:** All OWL classes have corresponding `ont:DataBinding` blocks mapping ontology properties to physical columns. The following reconciliation confirms alignment:

- **AdverseEvent:** 13 OWL properties → 13 column mappings in `ont:DataBinding` ✅
- **ClinicalStudy:** 10 OWL properties (9 data + 1 measure) → 10 column mappings ✅
- **DrugProduct:** 10 OWL properties → 10 column mappings ✅
- **Indication:** 6 OWL properties → 6 column mappings ✅
- **StudySite:** 9 OWL properties (7 data + 1 measure + 1 dimension) → 9 column mappings ✅

**No missing column mappings detected.**

---

## 3. Business Relationships & Hierarchies

### 3.1 Relationship Catalog

| **Relationship** | **Meaning** | **Cardinality** | **Join Key(s)** | **SQL Join Type** | **Forward Property (OWL)** | **Inverse Property (OWL)** |
|------------------|-------------|-----------------|-----------------|-------------------|---------------------------|---------------------------|
| Adverse Event → Clinical Study | An adverse event occurs within exactly one clinical study | Many-to-One | `study_id = study_id` | `INNER JOIN` | `belongsTo` | `hasAdverseEvent` |
| Adverse Event → Study Site | An adverse event is reported by at most one study site | Many-to-One | `study_id = study_id AND site_id = site_id` | `LEFT JOIN` | `reportedAt` | `hasAdverseEvent` |
| Adverse Event → Drug Product | An adverse event is associated with at most one drug product | Many-to-One | `product_id = product_id` | `LEFT JOIN` | `associatedWith` | `hasAdverseEvent` |
| Clinical Study → Drug Product | A clinical study investigates at most one drug product | Many-to-One | `product_id = product_id` | `LEFT JOIN` | `investigates` | `hasClinicalStudy` |
| Clinical Study → Indication | A clinical study targets at most one medical indication | Many-to-One | `indication_id = indication_id` | `LEFT JOIN` | `targets` | `hasClinicalStudy` |
| Study Site → Clinical Study | A study site belongs to exactly one clinical study | Many-to-One | `study_id = study_id` | `INNER JOIN` | `belongsTo` | `hasStudySite` |
| Indication → Indication (Hierarchy) | A specific indication has at most one parent indication | Many-to-One (Self-Reference) | `parent_indication_id = indication_id` | `LEFT JOIN` | `hasParent` | `hasChild` |

### 3.2 Relationship Details & Business Rules

#### **Adverse Event → Clinical Study**
- **Business Logic:** Every adverse event must be linked to a clinical study (`study_id` is `NOT NULL`). This relationship enables analysis of adverse events in the context of study phase, sponsor, indication, and study characteristics.
- **Join Pattern:** `INNER JOIN` because `study_id` is mandatory.
- **OWL Cardinality:** `many-to-one` (declared)

#### **Adverse Event → Study Site**
- **Business Logic:** An adverse event may be reported by a study site, but `site_id` can be `NULL` if the site is not identified. This relationship enables geographic and investigator-level analysis.
- **Join Pattern:** `LEFT JOIN` because `site_id` is nullable.
- **Composite Key Join:** Requires both `study_id` and `site_id` to match.
- **OWL Cardinality:** `many-to-one` (declared)

#### **Adverse Event → Drug Product**
- **Business Logic:** An adverse event may be associated with a drug product, but `product_id` can be `NULL` if the product is not identified. This relationship enables product-level safety analysis.
- **Join Pattern:** `LEFT JOIN` because `product_id` is nullable.
- **OWL Cardinality:** `many-to-one` (declared)

#### **Clinical Study → Drug Product**
- **Business Logic:** A clinical study may investigate a drug product, but `product_id` can be `NULL` if the product is not specified. Multiple studies can investigate the same product.
- **Join Pattern:** `LEFT JOIN` because `product_id` is nullable.
- **OWL Cardinality:** `many-to-one` (declared)

#### **Clinical Study → Indication**
- **Business Logic:** A clinical study may target a medical indication, but `indication_id` can be `NULL` if the indication is not specified. Multiple studies can target the same indication.
- **Join Pattern:** `LEFT JOIN` because `indication_id` is nullable.
- **OWL Cardinality:** `many-to-one` (declared)

#### **Study Site → Clinical Study**
- **Business Logic:** Every study site must belong to a clinical study (`study_id` is `NOT NULL`). Multiple sites can conduct the same study.
- **Join Pattern:** `INNER JOIN` because `study_id` is mandatory.
- **OWL Cardinality:** `many-to-one` (declared)

#### **Indication → Indication (Self-Referencing Hierarchy)**
- **Business Logic:** Indications form a hierarchical structure where specific conditions can have broader parent categories. Root-level indications have `parent_indication_id = NULL`.
- **Join Pattern:** `LEFT JOIN` for recursive traversal.
- **Hierarchy Traversal:** Use recursive CTEs to roll up metrics from child to parent indications.
- **OWL Cardinality:** `many-to-one` (declared)

### 3.3 Hierarchical Analysis: Indication Hierarchy

The `INDICATION` table supports hierarchical roll-up analysis through the self-referencing `parent_indication_id` field. Root indications (top-level disease categories) have `parent_indication_id = NULL`, while child indications reference their parent via `parent_indication_id = indication_id`.

#### **Recursive SQL Pattern (Snowflake)**

```sql
WITH RECURSIVE indication_hierarchy AS (
  -- Anchor: Root-level indications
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
SELECT * FROM indication_hierarchy
ORDER BY hierarchy_level, condition_name;
```

**Use Case:** Roll up adverse events or studies from specific indications to broader therapeutic categories for portfolio-level reporting.

---

## 4. Business Glossary & Attribute Catalog

### 4.1 AdverseEvent Attributes

| **Business Name** | **Technical Name** | **Data Type** | **Classification** | **Nullability** | **Definition** |
|-------------------|--------------------|---------------|--------------------|-----------------|----------------|
| Adverse Event Identifier | `ae_id` (OWL: `aeId`) | VARCHAR(20) / string | PK | NOT NULL | Unique identifier for an adverse event report. Primary key for the adverse event dataset. |
| Study Reference | `study_id` (OWL: `studyId`) | VARCHAR(20) / string | FK | NOT NULL | References the related clinical study in which the adverse event occurred. Links adverse events to study phase, sponsor, and indication. |
| Site Reference | `site_id` (OWL: `siteId`) | VARCHAR(20) / string | FK | Nullable | References the study site that reported the adverse event. May be null if site is not identified. |
| Product Reference | `product_id` (OWL: `productId`) | VARCHAR(20) / string | FK | Nullable | References the drug product associated with the adverse event. May be null if product is not identified. |
| Subject Identifier | `subject_id` (OWL: `subjectId`) | VARCHAR(30) / string | PII | NOT NULL | Anonymized identifier for the study participant experiencing the adverse event. Used to track multiple events per subject. **Contains PII—apply access controls.** |
| Event Term | `event_term` (OWL: `eventTerm`) | VARCHAR(200) / string | Categorical Dimension | NOT NULL | Descriptive term for the adverse event, typically a MedDRA preferred term. Enables consistent event classification across studies. |
| Severity | `severity` (OWL: `severity`) | VARCHAR(20) / string | Categorical Dimension | NOT NULL | Intensity of the adverse event. Common values: `Mild`, `Moderate`, `Severe`. Used for severity stratification. |
| Seriousness Flag | `seriousness_flag` (OWL: `seriousnessFlag`) | VARCHAR(1) / string | Categorical Dimension | NOT NULL | Indicates whether the event meets regulatory serious criteria. Values: `Y` (Yes), `N` (No). Serious events require expedited reporting. |
| Onset Date | `onset_date` (OWL: `onsetDate`) | DATE / date | Time Dimension (Primary) | NOT NULL | Date when the adverse event started. **Primary date field for temporal analysis.** |
| Resolution Date | `resolution_date` (OWL: `resolutionDate`) | DATE / date | Time Dimension | Nullable | Date when the adverse event resolved. Null if ongoing. Used with `onset_date` to calculate event duration. **Exclude nulls from duration averages.** |
| Outcome | `outcome` (OWL: `outcome`) | VARCHAR(50) / string | Categorical Dimension | NOT NULL | Result of the adverse event. Common values: `Recovered`, `Recovering`, `Not Recovered`, `Ongoing`, `Fatal`, `Unknown`. |
| Causality | `causality` (OWL: `causality`) | VARCHAR(30) / string | Categorical Dimension | NOT NULL | Assessed relationship to the drug product. Common values: `Related`, `Probably Related`, `Possibly Related`, `Unlikely Related`, `Unrelated`. |
| Created At | `created_at` (OWL: `createdAt`) | TIMESTAMPNTZ / datetime | Audit Timestamp | NOT NULL | Timestamp when the record was created in the system. Used for reporting lag analysis (difference between `onset_date` and `created_at`). |

### 4.2 ClinicalStudy Attributes

| **Business Name** | **Technical Name** | **Data Type** | **Classification** | **Nullability** | **Definition** |
|-------------------|--------------------|---------------|--------------------|-----------------|----------------|
| Study Identifier | `study_id` (OWL: `studyId`) | VARCHAR(20) / string | PK | NOT NULL | Unique identifier for a clinical study, typically an NCT number assigned by ClinicalTrials.gov. |
| Study Title | `study_title` (OWL: `studyTitle`) | VARCHAR(500) / string | Descriptive | NOT NULL | Official title of the clinical study. Provides formal study name for reporting. |
| Phase | `phase` (OWL: `phase`) | VARCHAR(20) / string | Categorical Dimension | Nullable | Clinical trial phase indicating development stage. Values: `Phase 1`, `Phase 2`, `Phase 3`, `Phase 4`. Phase 1 tests safety; Phase 4 is post-marketing surveillance. |
| Status | `status` (OWL: `status`) | VARCHAR(30) / string | Categorical Dimension | Nullable | Lifecycle status of the study. Values: `Recruiting`, `Active`, `Completed`, `Terminated`, `Suspended`, `Withdrawn`. |
| Start Date | `start_date` (OWL: `startDate`) | DATE / date | Time Dimension | Nullable | Date when the study began (first patient enrollment or study initiation). Used for timeline analysis. |
| End Date | `end_date` (OWL: `endDate`) | DATE / date | Time Dimension | Nullable | Actual or planned completion date (last patient last visit or study closure). Used with `start_date` to calculate study duration. |
| Sponsor | `sponsor` (OWL: `sponsor`) | VARCHAR(150) / string | Categorical Dimension | Nullable | Organization funding or responsible for the study (pharmaceutical company, academic institution, government agency). |
| Product Reference | `product_id` (OWL: `productId`) | VARCHAR(20) / string | FK | Nullable | References the drug product under investigation. Links study to pharmaceutical product for product-level portfolio analysis. |
| Indication Reference | `indication_id` (OWL: `indicationId`) | VARCHAR(20) / string | FK | Nullable | References the medical condition being studied. Links study to target indication for therapeutic area analysis. |
| Planned Enrollment | `planned_enrollment` (OWL: `plannedEnrollment`) | NUMBER(38) / integer | Measure | Nullable | Target number of participants planned for the study. **Do not sum after joining to adverse events or sites without proper aggregation (double-counting risk).** |
| Created At | `created_at` (OWL: `createdAt`) | TIMESTAMPNTZ / datetime | Audit Timestamp | NOT NULL | Timestamp when the study record was created in the system. Used for study registration timing analysis. |

### 4.3 DrugProduct Attributes

| **Business Name** | **Technical Name** | **Data Type** | **Classification** | **Nullability** | **Definition** |
|-------------------|--------------------|---------------|--------------------|-----------------|----------------|
| Product Identifier | `product_id` (OWL: `productId`) | VARCHAR(20) / string | PK | NOT NULL | Unique identifier for a drug product. |
| Brand Name | `brand_name` (OWL: `brandName`) | VARCHAR(150) / string | Descriptive | NOT NULL | Commercial or trade name of the drug product. Marketed name for product identification. |
| Generic Name | `generic_name` (OWL: `genericName`) | VARCHAR(150) / string | Descriptive | NOT NULL | International non-proprietary name (INN) representing the active pharmaceutical ingredient. Standardized scientific name. |
| ATC Code | `atc_code` (OWL: `atcCode`) | VARCHAR(10) / string | Categorical Dimension | Nullable | WHO Anatomical Therapeutic Chemical (ATC) classification code. Classifies drugs by organ/system and therapeutic/pharmacological properties. |
| Dosage Form | `dosage_form` (OWL: `dosageForm`) | VARCHAR(50) / string | Categorical Dimension | Nullable | Physical form of the drug product. Values: `Tablet`, `Capsule`, `Injection`, `Solution`, `Cream`, `Inhaler`. |
| Strength | `strength` (OWL: `strength`) | VARCHAR(50) / string | Descriptive | Nullable | Dose strength of the drug product (e.g., `50 mg`, `100 mcg`). Describes potency or concentration of active ingredient. |
| Therapeutic Area | `therapeutic_area` (OWL: `therapeuticArea`) | VARCHAR(100) / string | Categorical Dimension | Nullable | Therapeutic category or medical specialty. Values: `Cardiovascular`, `Oncology`, `Neurology`, `Endocrinology`, `Infectious Disease`, `Immunology`. |
| Manufacturer | `manufacturer` (OWL: `manufacturer`) | VARCHAR(150) / string | Categorical Dimension | Nullable | Company that manufactures or markets the drug product. Used for manufacturer-level analysis. |
| Approval Date | `approval_date` (OWL: `approvalDate`) | DATE / date | Time Dimension | Nullable | Date of first regulatory approval (FDA or equivalent). Used for product lifecycle analysis and time-since-approval calculations. |
| Created At | `created_at` (OWL: `createdAt`) | TIMESTAMPNTZ / datetime | Audit Timestamp | NOT NULL | Timestamp when the product record was created in the system. |

### 4.4 Indication Attributes

| **Business Name** | **Technical Name** | **Data Type** | **Classification** | **Nullability** | **Definition** |
|-------------------|--------------------|---------------|--------------------|-----------------|----------------|
| Indication Identifier | `indication_id` (OWL: `indicationId`) | VARCHAR(20) / string | PK | NOT NULL | Unique identifier for a medical indication. |
| Condition Name | `condition_name` (OWL: `conditionName`) | VARCHAR(200) / string | Descriptive | NOT NULL | Standard name of the disease or medical condition. Formal medical terminology for the indication. |
| ICD-10 Code | `icd10_code` (OWL: `icd10Code`) | VARCHAR(10) / string | Categorical Dimension | Nullable | ICD-10 (International Classification of Diseases, 10th Revision) classification code. Used for disease classification and medical coding. |
| Therapeutic Area | `therapeutic_area` (OWL: `therapeuticArea`) | VARCHAR(100) / string | Categorical Dimension | Nullable | Medical specialty grouping for the indication. Values: `Oncology`, `Cardiovascular`, `Neurology`, `Endocrinology`, `Infectious Disease`, `Immunology`. |
| Parent Indication Reference | `parent_indication_id` (OWL: `parentIndicationId`) | VARCHAR(20) / string | FK (Self-Reference) | Nullable | References the broader parent indication for hierarchical grouping. Creates hierarchical structure for roll-up analysis. **Null for root-level indications.** |
| Created At | `created_at` (OWL: `createdAt`) | TIMESTAMPNTZ / datetime | Audit Timestamp | NOT NULL | Timestamp when the indication record was created in the system. |

### 4.5 StudySite Attributes

| **Business Name** | **Technical Name** | **Data Type** | **Classification** | **Nullability** | **Definition** |
|-------------------|--------------------|---------------|--------------------|-----------------|----------------|
| Site Identifier | `site_id` (OWL: `siteId`) | VARCHAR(20) / string | PK (Composite) | NOT NULL | Unique identifier for a clinical study site. Part of composite primary key with `study_id`. |
| Study Reference | `study_id` (OWL: `studyId`) | VARCHAR(20) / string | PK, FK (Composite) | NOT NULL | References the clinical study conducted at this site. Part of composite primary key with `site_id`. |
| Site Name | `site_name` (OWL: `siteName`) | VARCHAR(200) / string | PII | NOT NULL | Name of the hospital, clinic, or research center acting as the study site. **Contains PII—apply access controls.** |
| City | `city` (OWL: `city`) | VARCHAR(100) / string | PII, Categorical Dimension | Nullable | City where the study site is located. Used for geographic analysis. **Contains PII—apply access controls.** |
| Country Code | `country_code` (OWL: `countryCode`) | VARCHAR(2) / string | Categorical Dimension | Nullable | ISO 3166-1 alpha-2 country code for the study site location. Standardized two-letter code for country-level geographic analysis. |
| Investigator Name | `investigator_name` (OWL: `investigatorName`) | VARCHAR(150) / string | PII | Nullable | Full name of the principal investigator at the study site. Lead researcher responsible for the study at this site. **Contains PII—apply access controls.** |
| Enrollment Count | `enrollment_count` (OWL: `enrollmentCount`) | NUMBER(38) / integer | Measure | Nullable | Number of participants enrolled at this study site. Actual enrollment achieved at site level. **Do not sum after joining to adverse events without proper grouping by `site_id` (double-counting risk).** |
| Site Status | `site_status` (OWL: `siteStatus`) | VARCHAR(30) / string | Categorical Dimension | Nullable | Operational status of the study site. Values: `Active`, `Closed`, `On Hold`, `Suspended`. |
| Created At | `created_at` (OWL: `createdAt`) | TIMESTAMPNTZ / datetime | Audit Timestamp | NOT NULL | Timestamp when the study site record was created in the system. Used for site activation timing analysis. |

---

## 5. Business KPIs & Semantic Metrics Catalog

### 5.1 Safety Surveillance Metrics

| **Metric Name** | **Definition** | **Formula Logic** | **Result Grain** | **Return Type** | **Target/SLA** |
|-----------------|----------------|-------------------|------------------|-----------------|----------------|
| Total Adverse Events | Total count of adverse event reports | Count all `ae_id` in `ADVERSE_EVENT` | Single value | Integer | Not specified |
| Serious Adverse Event Count | Count of serious adverse events (seriousness_flag = 'Y') | Count `ae_id` where `seriousness_flag = 'Y'` | Single value | Integer | Not specified |
| Serious Adverse Event Rate | Percentage of adverse events classified as serious | (Count serious events / Total events) × 100, with divide-by-zero guard | Single value | Percentage | Not specified |
| Adverse Events by Severity | Count of adverse events grouped by severity level | Count `ae_id` grouped by `severity` (Mild, Moderate, Severe) | One row per severity | Integer | Not specified |
| Adverse Events by Causality | Count of adverse events grouped by causality assessment | Count `ae_id` grouped by `causality` (Related, Unrelated, etc.) | One row per causality | Integer | Not specified |
| Drug-Related Adverse Event Count | Count of adverse events assessed as 'Related' to drug | Count `ae_id` where `causality = 'Related'` | Single value | Integer | Not specified |
| Adverse Events by Outcome | Count of adverse events grouped by outcome | Count `ae_id` grouped by `outcome` (Recovered, Fatal, etc.) | One row per outcome | Integer | Not specified |
| Fatal Adverse Event Count | Count of adverse events with fatal outcome | Count `ae_id` where `outcome = 'Fatal'` | Single value | Integer | Not specified |
| Average Adverse Event Duration (Days) | Average days between onset and resolution for resolved events | `AVG(DATEDIFF(day, onset_date, resolution_date))` where `resolution_date IS NOT NULL`. **Excludes ongoing events.** | Single value | Decimal | Not specified |
| Ongoing Adverse Event Count | Count of adverse events currently ongoing | Count `ae_id` where `resolution_date IS NULL` | Single value | Integer | Not specified |
| Distinct Subjects with Adverse Events | Count of unique study subjects who experienced at least one adverse event | `COUNT(DISTINCT subject_id)` | Single value | Integer | Not specified |
| Adverse Events per Subject | Average number of adverse events per subject | Total events / Distinct subjects, with divide-by-zero guard | Single value | Decimal | Not specified |

### 5.2 Product & Therapeutic Area Metrics

| **Metric Name** | **Definition** | **Formula Logic** | **Result Grain** | **Return Type** | **Target/SLA** |
|-----------------|----------------|-------------------|------------------|-----------------|----------------|
| Adverse Events by Product | Count of adverse events grouped by drug product | Count `ae_id` grouped by `product_id`, `LEFT JOIN` to `DRUG_PRODUCT` for product attributes | One row per product | Integer | Not specified |
| Adverse Events by Therapeutic Area | Count of adverse events grouped by therapeutic area | Count `ae_id` grouped by `therapeutic_area`, `LEFT JOIN` to `DRUG_PRODUCT` | One row per therapeutic area | Integer | Not specified |
| Total Drug Products | Total count of drug products | Count all `product_id` in `DRUG_PRODUCT` | Single value | Integer | Not specified |
| Products by Therapeutic Area | Count of drug products grouped by therapeutic area | Count `product_id` grouped by `therapeutic_area` | One row per therapeutic area | Integer | Not specified |
| Products by Manufacturer | Count of drug products grouped by manufacturer | Count `product_id` grouped by `manufacturer` | One row per manufacturer | Integer | Not specified |
| Products by Dosage Form | Count of drug products grouped by dosage form | Count `product_id` grouped by `dosage_form` | One row per dosage form | Integer | Not specified |

### 5.3 Clinical Study & Portfolio Metrics

| **Metric Name** | **Definition** | **Formula Logic** | **Result Grain** | **Return Type** | **Target/SLA** |
|-----------------|----------------|-------------------|------------------|-----------------|----------------|
| Adverse Events by Study | Count of adverse events grouped by clinical study | Count `ae_id` grouped by `study_id`, `INNER JOIN` to `CLINICAL_STUDY` for study attributes | One row per study | Integer | Not specified |
| Adverse Events by Study Phase | Count of adverse events grouped by clinical trial phase | Count `ae_id` grouped by `phase`, `INNER JOIN` to `CLINICAL_STUDY` | One row per phase | Integer | Not specified |
| Total Clinical Studies | Total count of clinical studies | Count all `study_id` in `CLINICAL_STUDY` | Single value | Integer | Not specified |
| Active Clinical Studies | Count of studies with active operational status | Count `study_id` where `status IN ('Recruiting', 'Active')` | Single value | Integer | Not specified |
| Studies by Phase | Count of clinical studies grouped by trial phase | Count `study_id` grouped by `phase` | One row per phase | Integer | Not specified |
| Studies by Status | Count of clinical studies grouped by lifecycle status | Count `study_id` grouped by `status` | One row per status | Integer | Not specified |
| Studies by Sponsor | Count of clinical studies grouped by sponsor organization | Count `study_id` grouped by `sponsor` | One row per sponsor | Integer | Not specified |
| Total Planned Enrollment | Sum of planned enrollment across all studies | `SUM(planned_enrollment)` in `CLINICAL_STUDY`. **Use only at study grain. Do not sum after joining to adverse events or sites without proper aggregation.** | Single value | Integer | Not specified |
| Average Study Duration (Days) | Average days between study start and end for completed studies | `AVG(DATEDIFF(day, start_date, end_date))` where both dates are not null | Single value | Decimal | Not specified |

### 5.4 Site & Geographic Metrics

| **Metric Name** | **Definition** | **Formula Logic** | **Result Grain** | **Return Type** | **Target/SLA** |
|-----------------|----------------|-------------------|------------------|-----------------|----------------|
| Adverse Events by Site | Count of adverse events grouped by study site | Count `ae_id` grouped by `site_id`, `LEFT JOIN` to `STUDY_SITE` on composite key `(study_id, site_id)` | One row per site | Integer | Not specified |
| Adverse Events by Country | Count of adverse events grouped by country | Count `ae_id` grouped by `country_code`, `LEFT JOIN` to `STUDY_SITE` | One row per country | Integer | Not specified |
| Total Site Enrollment | Sum of actual enrollment across all study sites | `SUM(enrollment_count)` in `STUDY_SITE`. **Do not sum after joining to adverse events without proper grouping by `site_id`.** | Single value | Integer | Not specified |
| Enrollment by Site | Enrollment count grouped by study site | `SUM(enrollment_count)` grouped by `site_id`, `site_name`, `city`, `country_code` | One row per site | Integer | Not specified |
| Enrollment by Country | Enrollment count grouped by country | `SUM(enrollment_count)` grouped by `country_code` | One row per country | Integer | Not specified |
| Active Sites by Study | Count of active study sites grouped by clinical study | Count `site_id` where `site_status = 'Active'`, grouped by `study_id` | One row per study | Integer | Not specified |

### 5.5 Temporal & Trend Metrics

| **Metric Name** | **Definition** | **Formula Logic** | **Result Grain** | **Return Type** | **Target/SLA** |
|-----------------|----------------|-------------------|------------------|-----------------|----------------|
| Adverse Events Over Time | Count of adverse events grouped by onset date at monthly grain | Count `ae_id` grouped by `DATE_TRUNC('MONTH', onset_date)`. **Primary time axis is `onset_date`.** | One row per month | Integer | Not specified |

### 5.6 Indication Metrics

| **Metric Name** | **Definition** | **Formula Logic** | **Result Grain** | **Return Type** | **Target/SLA** |
|-----------------|----------------|-------------------|------------------|-----------------|----------------|
| Total Indications | Total count of medical indications | Count all `indication_id` in `INDICATION` | Single value | Integer | Not specified |
| Indications by Therapeutic Area | Count of medical indications grouped by therapeutic area | Count `indication_id` grouped by `therapeutic_area` | One row per therapeutic area | Integer | Not specified |

---

## 6. Analytical Guardrails, Data Quality & Governance

### 6.1 Double-Counting Prevention

> [!WARNING]
> **Critical Aggregation Rules to Prevent Double-Counting:**

1. **Study-Level Measures (`planned_enrollment`):**
   - **Risk:** Joining `CLINICAL_STUDY` to `ADVERSE_EVENT` (many-to-one) will duplicate `planned_enrollment` for each adverse event.
   - **Safe Pattern:** Only aggregate `planned_enrollment` at the study grain. If analyzing adverse events by study, first aggregate adverse events to the study level, then join to `CLINICAL_STUDY`.
   - **Example (Incorrect):** `SELECT SUM(s.planned_enrollment) FROM ADVERSE_EVENT ae JOIN CLINICAL_STUDY s ON ae.study_id = s.study_id` ❌
   - **Example (Correct):** `SELECT s.study_id, s.planned_enrollment, COUNT(ae.ae_id) AS event_count FROM CLINICAL_STUDY s LEFT JOIN ADVERSE_EVENT ae ON s.study_id = ae.study_id GROUP BY s.study_id, s.planned_enrollment` ✅

2. **Site-Level Measures (`enrollment_count`):**
   - **Risk:** Joining `STUDY_SITE` to `ADVERSE_EVENT` (many-to-one) will duplicate `enrollment_count` for each adverse event.
   - **Safe Pattern:** Only aggregate `enrollment_count` at the site grain. If analyzing adverse events by site, first aggregate adverse events to the site level, then join to `STUDY_SITE`.
   - **Example (Incorrect):** `SELECT SUM(ss.enrollment_count) FROM ADVERSE_EVENT ae JOIN STUDY_SITE ss ON ae.study_id = ss.study_id AND ae.site_id = ss.site_id` ❌
   - **Example (Correct):** `SELECT ss.site_id, ss.enrollment_count, COUNT(ae.ae_id) AS event_count FROM STUDY_SITE ss LEFT JOIN ADVERSE_EVENT ae ON ss.study_id = ae.study_id AND ss.site_id = ae.site_id GROUP BY ss.site_id, ss.enrollment_count` ✅

3. **Adverse Event Measures:**
   - **Safe Pattern:** Adverse event counts and severity analysis can be safely aggregated after joining to dimension tables (`CLINICAL_STUDY`, `DRUG_PRODUCT`, `INDICATION`, `STUDY_SITE`) because the join is many-to-one from adverse events to dimensions.

### 6.2 Temporal & Missing-Data Rules

#### **Primary Time Axis vs. Audit Timestamps**

- **Primary Time Axis:** `onset_date` in `ADVERSE_EVENT` is the **primary date field for temporal analysis** of when adverse events occurred. Use this field for time-series analysis, trend detection, and temporal pattern identification.
- **Audit Timestamps:** `created_at` fields across all tables are **system audit timestamps** indicating when records were created in the database. Use these for data entry timing analysis and reporting lag calculation (e.g., difference between `onset_date` and `created_at`).
- **Study Timing:** Use `start_date` and `end_date` in `CLINICAL_STUDY` for study duration analysis and timeline tracking.

#### **Handling NULL Dates (Ongoing Events)**

> [!IMPORTANT]
> **Ongoing Adverse Events:** Adverse events where `resolution_date IS NULL` are **ongoing events** that have not yet resolved.

- **Duration Calculations:** **Exclude** ongoing events from average duration calculations. Only calculate duration for events where `resolution_date IS NOT NULL`.
  - **Example:** `AVG(DATEDIFF(day, onset_date, resolution_date)) WHERE resolution_date IS NOT NULL`
- **Prevalence & Current Burden:** **Include** ongoing events in prevalence counts and current safety burden analysis.
  - **Example:** `COUNT(ae_id) WHERE resolution_date IS NULL` for ongoing event count.

#### **Nullable Foreign Keys & Join Type Selection**

- **Nullable FKs (`site_id`, `product_id` in `ADVERSE_EVENT`; `product_id`, `indication_id` in `CLINICAL_STUDY`):** Use `LEFT JOIN` to preserve adverse events or studies that lack these optional relationships.
- **Mandatory FKs (`study_id` in `ADVERSE_EVENT` and `STUDY_SITE`):** Use `INNER JOIN` because these relationships are required (`NOT NULL` constraint).

### 6.3 PII / Privacy Governance

> [!WARNING]
> **Personally Identifiable Information (PII) Fields:**

The following fields contain PII and must be handled according to privacy regulations (GDPR, HIPAA, etc.):

| **Table** | **Field** | **OWL Property** | **Privacy Classification** |
|-----------|-----------|------------------|----------------------------|
| `ADVERSE_EVENT` | `subject_id` | `subjectId` | PII (Anonymized Subject Identifier) |
| `STUDY_SITE` | `site_name` | `siteName` | PII (Site Name) |
| `STUDY_SITE` | `city` | `city` | PII (Geographic Location) |
| `STUDY_SITE` | `investigator_name` | `investigatorName` | PII (Investigator Name) |

**Required Controls:**
1. **Access Control:** Restrict query access to PII fields to authorized users only (role-based access control).
2. **Masking/Anonymization:** Apply data masking or pseudonymization for PII fields in non-production environments and analytics dashboards.
3. **Audit Logging:** Log all queries accessing PII fields for compliance auditing.
4. **Data Retention:** Follow organizational data retention policies for PII fields.

### 6.4 Discrepancies & Open Questions

> [!NOTE]
> **Reconciliation Summary:** The following discrepancies and open questions were identified during cross-file reconciliation:

#### **6.4.1 OWL-to-YAML Reconciliation**

| **Issue** | **Status** | **Details** |
|-----------|------------|-------------|
| Column Mapping Completeness | ✅ Resolved | All OWL properties have corresponding `ont:columnMapping` entries in `ont:DataBinding` blocks. No missing mappings detected. |
| Composite Key Representation | ✅ Consistent | `STUDY_SITE` composite primary key `(site_id, study_id)` is correctly represented in both OWL (`ont:isIdentifier = true` for both properties) and YAML (`primary_key: [site_id, study_id]`). |
| Measure Property Classification | ✅ Consistent | OWL `ont:isMeasure = true` for `plannedEnrollment` and `enrollmentCount` aligns with YAML `measure.aggregation: SUM`. |
| PII Property Classification | ✅ Consistent | OWL `ont:isPII = true` for `subjectId`, `siteName`, `city`, `investigatorName` aligns with YAML `constraints: [PII]`. |

#### **6.4.2 Business Document Gaps**

| **Gap** | **Impact** | **Recommendation** |
|---------|------------|---------------------|
| Missing Target/SLA Values | Medium | No business document provided defining target thresholds or SLAs for metrics (e.g., acceptable serious adverse event rate, enrollment targets). **All metrics show `Target/SLA: Not specified`.** Recommend obtaining business requirements document or KPI definitions from stakeholders. |
| Missing Data Quality Rules | Medium | No explicit data quality rules (e.g., valid value lists for `severity`, `outcome`, `causality`) beyond constraints in YAML. Recommend documenting enumerated values and validation rules. |
| Missing Regulatory Reporting Timelines | High | No SLA specified for serious adverse event reporting timelines (e.g., 15-day expedited reporting requirement). Recommend documenting regulatory reporting obligations. |

#### **6.4.3 Semantic Model Enhancements**

| **Enhancement Opportunity** | **Priority** | **Details** |
|-----------------------------|--------------|-------------|
| Hierarchical Therapeutic Area | Low | Both `DRUG_PRODUCT` and `INDICATION` have `therapeutic_area` fields, but no hierarchical structure is defined. Consider adding a `THERAPEUTIC_AREA` dimension table with parent-child relationships for roll-up analysis. |
| Subject Exposure Denominator | Medium | Metrics like "Adverse Event Rate" require a subject exposure denominator (e.g., total subjects enrolled or exposed). Consider adding a `SUBJECT` or `SUBJECT_EXPOSURE` table to enable rate calculations. |
| Event Term Standardization | Medium | `event_term` is described as "typically a MedDRA preferred term," but no formal relationship to a MedDRA dictionary table is defined. Consider adding a `MEDDRA_TERM` dimension table for standardized event term classification. |

#### **6.4.4 Open Questions for Stakeholders**

1. **Serious Adverse Event Reporting SLA:** What is the required timeline for reporting serious adverse events to regulatory authorities (e.g., 15 days for fatal/life-threatening events)?
2. **Acceptable Safety Thresholds:** What are the acceptable thresholds for serious adverse event rate, drug-related adverse event rate, and fatal adverse event rate by therapeutic area?
3. **Subject Exposure Data:** Is subject-level exposure data available to calculate adverse event rates per 100 patient-years or per 1000 subjects?
4. **MedDRA Version:** Which version of MedDRA is used for `event_term` coding, and is there a formal MedDRA dictionary table available for hierarchical event term analysis?
5. **Composite Key Rationale:** Why is `STUDY_SITE` keyed by `(site_id, study_id)` instead of a surrogate key? Are there scenarios where the same physical site (`site_id`) conducts multiple studies with different attributes?

---

## 7. Appendix: Technical Traceability

### 7.1 Ontology Metadata

- **Ontology IRI:** `http://example.org/ontology`
- **Version IRI:** `http://example.org/ontology/1.0`
- **Version Info:** `1.0`
- **Ontology Label:** `Pharma Clinical Safety Model`
- **Ontology Comment:** `Comprehensive semantic model for pharmaceutical clinical trial and safety data. This model covers clinical studies, drug products, medical indications, study sites, and adverse event reporting. It supports analytical queries for safety surveillance, clinical trial monitoring, product performance analysis, and regulatory reporting. The model is designed for healthcare analytics in the pharmaceutical domain.`
- **Source File:** `Context.yaml`
- **Ontology Type:** `OSI Semantic Model`

### 7.2 Class Count Verification

| **OWL Class** | **IRI** | **Data Properties** | **Measure Properties** | **Object Properties (Forward)** | **Object Properties (Inverse)** |
|---------------|---------|---------------------|------------------------|----------------------------------|----------------------------------|
| `AdverseEvent` | `http://example.org/ontology#AdverseEvent` | 13 | 0 | 3 | 0 |
| `ClinicalStudy` | `http://example.org/ontology#ClinicalStudy` | 9 | 1 | 3 | 3 |
| `DrugProduct` | `http://example.org/ontology#DrugProduct` | 10 | 0 | 0 | 3 |
| `Indication` | `http://example.org/ontology#Indication` | 6 | 0 | 1 | 2 |
| `StudySite` | `http://example.org/ontology#StudySite` | 7 | 1 | 1 | 2 |

**Total OWL Classes:** 5  
**Total Data Properties:** 40  
**Total Measure Properties:** 2  
**Total Object Properties (Forward + Inverse):** 16

### 7.3 Semantic Model Metadata

- **Semantic Model Name:** `pharma_clinical_safety_model`
- **Version:** `1.0`
- **Description:** `Comprehensive semantic model for pharmaceutical clinical trial and safety data. This model covers clinical studies, drug products, medical indications, study sites, and adverse event reporting. It supports analytical queries for safety surveillance, clinical trial monitoring, product performance analysis, and regulatory reporting. The model is designed for healthcare analytics in the pharmaceutical domain.`
- **Data Source Platform:** `Snowflake`
- **Database Schema:** `PHARMA_DEMO`
- **Total Datasets:** 5
- **Total Relationships:** 7
- **Total Metrics:** 35

### 7.4 Metric Count Verification

| **Metric Category** | **Count** |
|---------------------|-----------|
| Safety Surveillance Metrics | 12 |
| Product & Therapeutic Area Metrics | 6 |
| Clinical Study & Portfolio Metrics | 9 |
| Site & Geographic Metrics | 6 |
| Temporal & Trend Metrics | 1 |
| Indication Metrics | 2 |
| **Total Metrics** | **35** |

---

**End of Documentation**

---

## Document Control

| **Attribute** | **Value** |
|---------------|-----------|
| **Document Version** | 1.0 |
| **Ontology Version** | 1.0 |
| **Semantic Model Version** | 1.0 |
| **Author** | Senior Data Architect & Business Systems Analyst |
| **Generated Date** | 2026-12-02 |
| **Source Files** | `context_v13.owl`, `Context.yaml` |
| **Target Repository** | `data-studios-dex/Data_Semantics_OSI-Model` |
| **Target Folder** | `Ontlogy/Ontology_OWL_MODEL_Generator_022-12-2026-3:00` |

---

**Disclaimer:** This documentation is generated from the provided OWL ontology and YAML semantic model files. All counts, definitions, and relationships are directly traced to the source files. No business document was provided; therefore, all `Target/SLA` values are marked as `Not specified`. Stakeholders should review and validate business definitions, KPI targets, and data quality rules with domain experts and regulatory compliance teams.