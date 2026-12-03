# Pharmaceutical Clinical Trial and Safety Model

## 1. Purpose and Scope

This document describes how the organization manages clinical trials and monitors drug safety throughout the pharmaceutical development lifecycle. It covers how adverse events are captured from study sites, how clinical studies are established and linked to drug products and medical conditions, and how safety signals are detected across the trial portfolio. The scope includes five core business areas: adverse event reporting, clinical study management, drug product tracking, medical indication classification, and study site operations.

## 2. Business Overview

The organization conducts clinical trials at multiple sites worldwide to test drug products for specific medical conditions while tracking adverse events experienced by study participants. Clinical studies serve as the central hub connecting adverse events, drug products, indications, and study sites. Each adverse event belongs to exactly one clinical study and may be reported by a study site and associated with a drug product. Clinical studies investigate drug products and target medical indications, while study sites belong to clinical studies and report adverse events. Medical indications form hierarchical relationships enabling roll-up analysis from specific conditions to broader disease categories.

```mermaid
flowchart LR
  AdverseEvent["Adverse Event"]
  ClinicalStudy["Clinical Study"]
  DrugProduct["Drug Product"]
  Indication["Indication"]
  StudySite["Study Site"]
  
  AdverseEvent -->|"belongs to exactly one"| ClinicalStudy
  AdverseEvent -->|"reported at at most one"| StudySite
  AdverseEvent -->|"associated with at most one"| DrugProduct
  ClinicalStudy -->|"investigates at most one"| DrugProduct
  ClinicalStudy -->|"targets at most one"| Indication
  ClinicalStudy -->|"has many"| StudySite
  Indication -->|"has parent at most one"| Indication
```

**Diagram 1:** Overview knowledge graph showing all five core entities and their relationships. This graph provides a complete view of how adverse events, clinical studies, drug products, indications, and study sites interconnect to support safety surveillance and clinical trial management.

### Legend

```mermaid
flowchart LR
  classDef inferred fill:#fff7e6,stroke:#d48806,stroke-dasharray: 5 5
  
  Solid["Solid border = Supported by ontology"]
  Dashed["Dashed orange = Inferred, needs confirmation"]:::inferred
  
  Solid ~~~ Dashed
```

**Legend:** Solid borders indicate relationships and elements directly supported by the ontology; dashed orange borders indicate inferred elements requiring business confirmation.

## 3. Business Processes

### Process 1: Adverse Event Reporting and Safety Surveillance

**Purpose:** Capture, classify, and analyze adverse events from clinical study sites to ensure participant safety and meet regulatory reporting obligations.

**Trigger:** [Inferred] A study participant experiences an adverse event during trial participation.

**Participants:**
- [Inferred] Study Site Investigator
- [Inferred] Safety Monitor
- [Inferred] Medical Reviewer

**Steps:**
1. Study Site Investigator - Report adverse event from study site [Inferred]
2. Study Site Investigator - Link adverse event to clinical study and study participant [Inferred]
3. Study Site Investigator - Associate adverse event with drug product under investigation [Inferred]
4. Safety Monitor - Record event details including severity, onset date, and outcome [Inferred]
5. Medical Reviewer - Assess causality relationship between adverse event and drug product [Inferred]
6. Medical Reviewer - Determine if adverse event meets serious criteria [Inferred]
7. [Inferred] Decision: Is the adverse event serious?
   - If Yes: Medical Reviewer - Initiate expedited regulatory reporting [Inferred]
   - If No: Safety Monitor - Continue routine monitoring [Inferred]

**Outcome:** [Inferred] Adverse event is documented, assessed for causality and seriousness, and reported to appropriate regulatory authorities if required.

**Rules:**
- Every adverse event must belong to exactly one clinical study
- An adverse event may be reported by at most one study site
- An adverse event may be associated with at most one drug product
- Serious adverse events must be reported to regulators urgently

```mermaid
flowchart TB
  classDef inferred fill:#fff7e6,stroke:#d48806,stroke-dasharray: 5 5
  
  Start((" ")) --> A1
  
  subgraph L1["Study Site Investigator (inferred)"]
    A1["Report adverse event from study site"]:::inferred
    A2["Link adverse event to clinical study and participant"]:::inferred
    A3["Associate adverse event with drug product"]:::inferred
  end
  
  subgraph L2["Safety Monitor (inferred)"]
    B1["Record event details including severity, onset date, and outcome"]:::inferred
    B2["Continue routine monitoring"]:::inferred
  end
  
  subgraph L3["Medical Reviewer (inferred)"]
    C1["Assess causality relationship between event and drug product"]:::inferred
    C2["Determine if adverse event meets serious criteria"]:::inferred
    C3["Initiate expedited regulatory reporting"]:::inferred
  end
  
  A1 --> A2
  A2 --> A3
  A3 --> B1
  B1 --> C1
  C1 --> C2
  C2 --> D{"Is the adverse event serious?"}:::inferred
  D -->|"Yes"| C3
  D -->|"No"| B2
  C3 --> Fin(((" ")))
  B2 --> Fin
```

**Diagram 2:** Adverse Event Reporting and Safety Surveillance process. This swimlane diagram shows how adverse events are captured from study sites, classified by severity and causality, and routed for appropriate regulatory reporting based on seriousness criteria.

**Path: Product Safety Profile Across Studies**

Start with a Drug Product. It has many Clinical Studies that investigate it. Each Clinical Study has many Adverse Events reported by participants. This path enables comprehensive product-level safety surveillance by aggregating all adverse events reported across every clinical trial testing a particular drug. By following this route, safety analysts can identify safety patterns that emerge across different study phases, patient populations, and geographic regions.

```mermaid
flowchart LR
  DrugProduct["Drug Product"]
  ClinicalStudy["Clinical Study"]
  AdverseEvent["Adverse Event"]
  
  DrugProduct -->|"1. has many"| ClinicalStudy
  ClinicalStudy -->|"2. has many"| AdverseEvent
```

**Diagram 3:** Path graph for Product Safety Profile Across Studies.

| Path | Business question | Route | Basis |
|------|-------------------|-------|-------|
| Product Safety Profile Across Studies | What adverse events have been reported for a specific drug product across all clinical studies investigating it? | Drug Product → has many → Clinical Study → has many → Adverse Event | Ontology |

**Path: Geographic Distribution of Safety Events**

Start with a Clinical Study. It has many Study Sites conducting the trial. Each Study Site has many Adverse Events reported from its location. This path reveals the geographic distribution of safety events within a trial, enabling identification of site-specific safety concerns or regional patterns. This analysis helps determine whether adverse events are concentrated at particular sites or distributed across regions.

```mermaid
flowchart LR
  ClinicalStudy["Clinical Study"]
  StudySite["Study Site"]
  AdverseEvent["Adverse Event"]
  
  ClinicalStudy -->|"1. has many"| StudySite
  StudySite -->|"2. has many"| AdverseEvent
```

**Diagram 4:** Path graph for Geographic Distribution of Safety Events.

| Path | Business question | Route | Basis |
|------|-------------------|-------|-------|
| Geographic Distribution of Safety Events | Where are adverse events occurring geographically for a specific clinical study? | Clinical Study → has many → Study Site → has many → Adverse Event | Ontology |

**Illustrative example (not from the ontology):**

A Phase 3 cardiovascular study reports 45 adverse events across 12 sites in North America and Europe. The safety monitor observes that Site 007 in Germany reported 18 events (40% of total) while other sites averaged 2-3 events each. The medical reviewer investigates whether this concentration reflects genuine regional differences, site-specific practices, or data quality issues. Three events at Site 007 are classified as serious, triggering expedited regulatory reports.

---

### Process 2: Clinical Study Setup and Site Activation

**Purpose:** Establish clinical studies and activate study sites to execute clinical trial protocols.

**Trigger:** [Inferred] A drug product requires clinical testing for a specific indication.

**Participants:**
- [Inferred] Clinical Operations Manager
- [Inferred] Site Coordinator

**Steps:**
1. Clinical Operations Manager - Create clinical study for drug product and indication [Inferred]
2. Clinical Operations Manager - Define study phase, enrollment targets, and timeline [Inferred]
3. Site Coordinator - Identify and establish study sites in target geographic locations [Inferred]
4. Site Coordinator - Link study sites to clinical study [Inferred]
5. Site Coordinator - Activate study sites for participant enrollment [Inferred]

**Outcome:** [Inferred] Clinical study is established with activated sites ready to enroll participants.

**Rules:**
- A clinical study investigates at most one drug product
- A clinical study targets at most one medical indication
- A study site belongs to exactly one clinical study
- Planned enrollment is a study-level metric that must not be summed after joining to adverse events or study sites without proper aggregation

```mermaid
flowchart TB
  classDef inferred fill:#fff7e6,stroke:#d48806,stroke-dasharray: 5 5
  
  Start((" ")) --> A1
  
  subgraph L1["Clinical Operations Manager (inferred)"]
    A1["Create clinical study for drug product and indication"]:::inferred
    A2["Define study phase, enrollment targets, and timeline"]:::inferred
  end
  
  subgraph L2["Site Coordinator (inferred)"]
    B1["Identify and establish study sites in target geographic locations"]:::inferred
    B2["Link study sites to clinical study"]:::inferred
    B3["Activate study sites for participant enrollment"]:::inferred
  end
  
  A1 --> A2
  A2 --> B1
  B1 --> B2
  B2 --> B3
  B3 --> Fin(((" ")))
```

**Diagram 5:** Clinical Study Setup and Site Activation process. This swimlane diagram illustrates the sequential steps to establish a clinical trial and activate study sites for participant enrollment.

**Path: Product-Indication Safety Pathway**

Start with a Drug Product. It has many Clinical Studies investigating it. Each Clinical Study targets at most one Indication. This path defines the development program by connecting pharmaceutical products to their target disease conditions through clinical studies. Understanding this connection is fundamental to portfolio strategy, resource allocation, and competitive positioning, as it reveals which therapeutic areas the organization is pursuing.

```mermaid
flowchart LR
  DrugProduct["Drug Product"]
  ClinicalStudy["Clinical Study"]
  Indication["Indication"]
  
  DrugProduct -->|"1. has many"| ClinicalStudy
  ClinicalStudy -->|"2. targets at most one"| Indication
```

**Diagram 6:** Path graph for Product-Indication Safety Pathway.

| Path | Business question | Route | Basis |
|------|-------------------|-------|-------|
| Product-Indication Safety Pathway | What medical conditions is a specific drug product being tested for? | Drug Product → has many → Clinical Study → targets at most one → Indication | Ontology |

**Illustrative example (not from the ontology):**

The clinical operations manager establishes Study NCT-2024-001 to test Product XR-500 for Type 2 Diabetes. The study is defined as Phase 2 with a planned enrollment of 240 participants. The site coordinator identifies and activates 8 study sites across the United States, United Kingdom, and Canada. Each site is linked to the study and assigned enrollment targets. Site 001 in Boston is activated first and begins enrolling participants within two weeks.

---

### Process 3: Product Safety Signal Detection

**Purpose:** Analyze adverse events across clinical studies to identify potential safety signals requiring further investigation.

**Trigger:** [Inferred] Periodic safety review cycle or accumulation of adverse events.

**Participants:**
- [Inferred] Safety Analyst
- [Inferred] Medical Safety Officer

**Steps:**
1. Safety Analyst - Retrieve all adverse events associated with drug product [Inferred]
2. Safety Analyst - Analyze adverse events across clinical studies investigating the product [Inferred]
3. Safety Analyst - Examine geographic distribution of adverse events across study sites [Inferred]
4. Safety Analyst - Compare adverse event patterns across indications targeted by studies [Inferred]
5. [Inferred] Decision: Are there concerning safety patterns?
   - If Yes: Safety Analyst - Flag potential safety signal [Inferred]
   - If No: Safety Analyst - Continue routine monitoring [Inferred]
6. Medical Safety Officer - Review flagged safety signals for clinical significance [Inferred]

**Outcome:** [Inferred] Safety signals are identified, prioritized, and escalated for medical evaluation.

**Rules:**
- Every adverse event must belong to exactly one clinical study
- An adverse event may be associated with at most one drug product
- Enrollment count is a site-level metric that must not be summed after joining to adverse events without proper grouping by site

```mermaid
flowchart TB
  classDef inferred fill:#fff7e6,stroke:#d48806,stroke-dasharray: 5 5
  
  Start((" ")) --> A1
  
  subgraph L1["Safety Analyst (inferred)"]
    A1["Retrieve all adverse events associated with drug product"]:::inferred
    A2["Analyze adverse events across clinical studies investigating the product"]:::inferred
    A3["Examine geographic distribution of adverse events across study sites"]:::inferred
    A4["Compare adverse event patterns across indications targeted by studies"]:::inferred
    A5["Flag potential safety signal"]:::inferred
    A6["Continue routine monitoring"]:::inferred
  end
  
  subgraph L2["Medical Safety Officer (inferred)"]
    B1["Review flagged safety signals for clinical significance"]:::inferred
  end
  
  A1 --> A2
  A2 --> A3
  A3 --> A4
  A4 --> D{"Are there concerning safety patterns?"}:::inferred
  D -->|"Yes"| A5
  D -->|"No"| A6
  A5 --> B1
  B1 --> Fin(((" ")))
  A6 --> Fin
```

**Diagram 7:** Product Safety Signal Detection process. This swimlane diagram depicts the analytical workflow for identifying potential safety signals by aggregating adverse events across studies, sites, and indications for a specific drug product.

**Path: Indication-Based Safety Analysis**

Start with an Indication. It has many Clinical Studies targeting that disease condition. Each Clinical Study has many Adverse Events reported by participants. This path supports therapeutic area safety analysis by connecting disease conditions to the adverse events reported in studies targeting those conditions. This enables comparison of safety profiles across different indications and assessment of whether certain adverse events are related to the underlying disease versus the investigational drug.

```mermaid
flowchart LR
  Indication["Indication"]
  ClinicalStudy["Clinical Study"]
  AdverseEvent["Adverse Event"]
  
  Indication -->|"1. has many"| ClinicalStudy
  ClinicalStudy -->|"2. has many"| AdverseEvent
```

**Diagram 8:** Path graph for Indication-Based Safety Analysis.

| Path | Business question | Route | Basis |
|------|-------------------|-------|-------|
| Indication-Based Safety Analysis | What adverse events occur in clinical studies targeting a specific disease category? | Indication → has many → Clinical Study → has many → Adverse Event | Ontology |

**Path: Site-Level Product Safety**

Start with a Study Site. It belongs to exactly one Clinical Study. The Clinical Study investigates at most one Drug Product. The Drug Product has many Adverse Events associated with it. This path enables site-specific safety monitoring for particular drug products, revealing whether certain locations report different safety patterns. This analysis is critical for identifying site training needs, data quality issues, or genuine geographic variations in drug response.

```mermaid
flowchart LR
  StudySite["Study Site"]
  ClinicalStudy["Clinical Study"]
  DrugProduct["Drug Product"]
  AdverseEvent["Adverse Event"]
  
  StudySite -->|"1. belongs to exactly one"| ClinicalStudy
  ClinicalStudy -->|"2. investigates at most one"| DrugProduct
  DrugProduct -->|"3. has many"| AdverseEvent
```

**Diagram 9:** Path graph for Site-Level Product Safety.

| Path | Business question | Route | Basis |
|------|-------------------|-------|-------|
| Site-Level Product Safety | What adverse events has a specific study site reported for the drug product under investigation? | Study Site → belongs to exactly one → Clinical Study → investigates at most one → Drug Product → has many → Adverse Event | Ontology |

**Path: Hierarchical Indication Analysis**

Start with a specific Indication. It has parent at most one broader Indication. The parent Indication has many Clinical Studies targeting that disease category. Each Clinical Study has many Adverse Events. This path enables roll-up analysis from specific disease subtypes to broader therapeutic categories, allowing safety surveillance at multiple levels of granularity. For example, adverse events from studies of specific cancer types can be aggregated to the broader oncology category.

```mermaid
flowchart LR
  IndicationChild["Indication (specific)"]
  IndicationParent["Indication (broad)"]
  ClinicalStudy["Clinical Study"]
  AdverseEvent["Adverse Event"]
  
  IndicationChild -->|"1. has parent at most one"| IndicationParent
  IndicationParent -->|"2. has many"| ClinicalStudy
  ClinicalStudy -->|"3. has many"| AdverseEvent
```

**Diagram 10:** Path graph for Hierarchical Indication Analysis.

| Path | Business question | Route | Basis |
|------|-------------------|-------|-------|
| Hierarchical Indication Analysis | How do adverse events aggregate from specific disease conditions to broader disease categories? | Indication → has parent at most one → Indication → has many → Clinical Study → has many → Adverse Event | Ontology |

**Illustrative example (not from the ontology):**

During the quarterly safety review, the safety analyst retrieves 127 adverse events associated with Product XR-500 across three Phase 2 studies. Analysis reveals 23 events classified as severe headache, with 18 occurring in the diabetes study and 5 in the hypertension study. Geographic examination shows these events are distributed across 11 sites in 6 countries, ruling out site-specific issues. The safety analyst flags this pattern as a potential safety signal. The medical safety officer reviews the cases and determines that severe headache warrants inclusion in the investigator brochure and enhanced monitoring in ongoing trials.

---

## 4. Business Entities

### Adverse Event

**What it is:** A safety event experienced by a study participant during a clinical trial, capturing details about the event's nature, severity, seriousness, relationship to the drug, and outcome.

**Why it matters:** Adverse events are the primary mechanism for detecting drug safety signals, meeting regulatory reporting obligations, and protecting patient welfare. They provide the evidence base for risk-benefit assessments and regulatory decision-making.

**What it connects to:**
- Belongs to exactly one Clinical Study
- Reported at at most one Study Site
- Associated with at most one Drug Product

**Which processes use it:**
- Adverse Event Reporting and Safety Surveillance
- Product Safety Signal Detection

```mermaid
flowchart LR
  AdverseEvent["Adverse Event"]
  ClinicalStudy["Clinical Study"]
  StudySite["Study Site"]
  DrugProduct["Drug Product"]
  
  AdverseEvent -->|"belongs to exactly one"| ClinicalStudy
  AdverseEvent -->|"reported at at most one"| StudySite
  AdverseEvent -->|"associated with at most one"| DrugProduct
```

**Diagram 11:** Neighbourhood graph for Adverse Event. This graph shows the immediate connections of an adverse event to its clinical study context, reporting site, and associated drug product.

---

### Clinical Study

**What it is:** A distinct clinical trial that tests a drug product for a specific medical condition, characterized by its development phase, operational status, sponsoring organization, and enrollment targets.

**Why it matters:** Clinical studies are the core operational units that generate evidence for drug approval, consume significant resources, and determine product development timelines. They serve as the central hub connecting adverse events, drug products, indications, and study sites.

**What it connects to:**
- Investigates at most one Drug Product
- Targets at most one Indication
- Has many Study Sites
- Has many Adverse Events (reported by participants)

**Which processes use it:**
- Adverse Event Reporting and Safety Surveillance
- Clinical Study Setup and Site Activation
- Product Safety Signal Detection

```mermaid
flowchart LR
  AdverseEvent["Adverse Event"]
  ClinicalStudy["Clinical Study"]
  DrugProduct["Drug Product"]
  Indication["Indication"]
  StudySite["Study Site"]
  
  AdverseEvent -->|"belongs to exactly one"| ClinicalStudy
  ClinicalStudy -->|"investigates at most one"| DrugProduct
  ClinicalStudy -->|"targets at most one"| Indication
  StudySite -->|"belongs to exactly one"| ClinicalStudy
```

**Diagram 12:** Neighbourhood graph for Clinical Study. This graph illustrates how clinical studies serve as the central hub connecting adverse events, drug products, indications, and study sites.

---

### Drug Product

**What it is:** A distinct pharmaceutical product with specific formulation characteristics, therapeutic classification, and regulatory approval status.

**Why it matters:** Drug products are the commercial assets being developed and marketed, representing the organization's revenue potential and requiring continuous safety monitoring throughout their lifecycle.

**What it connects to:**
- Has many Clinical Studies (investigating it)
- Has many Adverse Events (associated with it)

**Which processes use it:**
- Adverse Event Reporting and Safety Surveillance
- Clinical Study Setup and Site Activation
- Product Safety Signal Detection

```mermaid
flowchart LR
  DrugProduct["Drug Product"]
  ClinicalStudy["Clinical Study"]
  AdverseEvent["Adverse Event"]
  
  ClinicalStudy -->|"investigates at most one"| DrugProduct
  AdverseEvent -->|"associated with at most one"| DrugProduct
```

**Diagram 13:** Neighbourhood graph for Drug Product. This graph shows how drug products connect to clinical studies that investigate them and adverse events associated with them.

---

### Indication

**What it is:** A disease or medical condition classified using standardized medical coding systems and organized into therapeutic areas, supporting hierarchical parent-child relationships.

**Why it matters:** Indications define the target patient populations for drug products, guide clinical development strategy, and enable portfolio analysis across disease categories. The hierarchical structure allows roll-up analysis from specific conditions to broader therapeutic areas.

**What it connects to:**
- Has parent at most one Indication (broader disease category)
- Has child many Indications (more specific conditions)
- Has many Clinical Studies (targeting it)

**Which processes use it:**
- Clinical Study Setup and Site Activation
- Product Safety Signal Detection

```mermaid
flowchart LR
  Indication["Indication"]
  IndicationParent["Indication (parent)"]
  IndicationChild["Indication (child)"]
  ClinicalStudy["Clinical Study"]
  
  Indication -->|"has parent at most one"| IndicationParent
  IndicationChild -->|"has parent at most one"| Indication
  ClinicalStudy -->|"targets at most one"| Indication
```

**Diagram 14:** Neighbourhood graph for Indication. This graph demonstrates the hierarchical structure of medical indications with parent-child relationships and their connection to clinical studies.

---

### Study Site

**What it is:** A physical location such as a hospital, clinic, or research center where a specific clinical study is conducted, led by a principal investigator and serving a defined geographic area.

**Why it matters:** Study sites are the operational execution points for clinical trials, directly impacting enrollment rates, data quality, and geographic diversity of study populations. Site-level analysis is essential for operational oversight and identifying geographic safety patterns.

**What it connects to:**
- Belongs to exactly one Clinical Study
- Has many Adverse Events (reported from it)

**Which processes use it:**
- Adverse Event Reporting and Safety Surveillance
- Clinical Study Setup and Site Activation
- Product Safety Signal Detection

```mermaid
flowchart LR
  StudySite["Study Site"]
  ClinicalStudy["Clinical Study"]
  AdverseEvent["Adverse Event"]
  
  StudySite -->|"belongs to exactly one"| ClinicalStudy
  AdverseEvent -->|"reported at at most one"| StudySite
```

**Diagram 15:** Neighbourhood graph for Study Site. This graph shows how study sites connect to their parent clinical study and the adverse events they report.

---

## 5. How It All Fits Together

Start with a Drug Product. It has many Clinical Studies investigating it across different phases and sponsors. Each Clinical Study targets at most one Indication, defining which disease condition the trial addresses. The Clinical Study has many Study Sites conducting the trial in different geographic locations. Each Study Site belongs to exactly one Clinical Study and has many Adverse Events reported from its location.

Each Adverse Event belongs to exactly one Clinical Study, establishing the trial context for the safety event. The Adverse Event is reported at at most one Study Site, linking it to a geographic location and principal investigator. The Adverse Event is associated with at most one Drug Product, enabling product-level safety analysis.

An Indication has parent at most one Indication, forming a hierarchical structure. The parent Indication has many child Indications representing more specific disease conditions. Each Indication has many Clinical Studies targeting that disease category, and each Clinical Study has many Adverse Events reported by participants. This hierarchy enables roll-up analysis from specific conditions to broader therapeutic areas.

Following the Product Safety Profile path: start with a Drug Product, which has many Clinical Studies, which have many Adverse Events. This aggregates all safety events across the entire development program for a pharmaceutical product.

Following the Geographic Distribution path: start with a Clinical Study, which has many Study Sites, which have many Adverse Events. This reveals where safety events are occurring geographically within a trial.

Following the Site-Level Product Safety path: start with a Study Site, which belongs to exactly one Clinical Study, which investigates at most one Drug Product, which has many Adverse Events. This enables site-specific safety monitoring for particular products.

## 6. Business Rules and Policies

**Study Context and Relationships**

Every adverse event must belong to exactly one clinical study. This ensures that all safety events are captured within a defined trial context for proper analysis and reporting.

A clinical study investigates at most one drug product. This ensures clarity in attributing study results and adverse events to specific pharmaceutical products.

A clinical study targets at most one medical indication. This maintains focus on specific disease conditions and enables clear indication-level portfolio analysis.

A study site belongs to exactly one clinical study. This establishes clear operational responsibility and prevents ambiguity in site-level enrollment and adverse event reporting.

**Why these matter:** These rules create a clear organizational structure that prevents ambiguity in safety attribution, enables accurate portfolio analysis, and ensures regulatory compliance by maintaining unambiguous relationships between trials, products, and disease conditions.

**Optional Associations**

An adverse event may be reported by at most one study site, but site identification is not mandatory. This accommodates situations where the reporting site cannot be determined or is not applicable.

An adverse event may be associated with at most one drug product, but product identification is not mandatory. This allows for reporting of adverse events where the specific product cannot be identified.

**Why these matter:** These rules provide flexibility for real-world reporting scenarios while maintaining data integrity, ensuring that adverse events can be captured even when complete information is unavailable.

**Hierarchical Structure**

A specific indication has at most one parent indication in the disease hierarchy. This creates a clean hierarchical structure for roll-up analysis without multiple inheritance complexity.

**Why this matters:** This rule enables straightforward aggregation of safety and efficacy data from specific disease subtypes to broader therapeutic categories, supporting both detailed signal detection and high-level portfolio risk assessment.

**Data Integrity for Metrics**

Planned enrollment is a study-level metric that must not be summed after joining to adverse events or study sites without proper aggregation, as this will cause double-counting.

Enrollment count is a site-level metric that must not be summed after joining to adverse events without proper grouping by site, to prevent double-counting of enrolled participants.

**Why these matter:** These rules protect the integrity of enrollment metrics and ensure accurate reporting of study capacity and site performance, which are critical for resource allocation and operational planning.

**Regulatory Reporting**

Serious adverse events must be reported to regulators urgently. This ensures compliance with regulatory obligations for expedited safety reporting.

**Why this matters:** This rule protects patient safety and maintains regulatory compliance by ensuring that events meeting serious criteria receive appropriate urgent attention and regulatory notification.

## 7. Business Glossary

**Adverse Event**  
A safety event experienced by a study participant during a clinical trial, capturing event term, severity, seriousness, causality, and outcome for regulatory safety surveillance and signal detection.

**ATC Code**  
WHO Anatomical Therapeutic Chemical classification code that classifies drugs according to the organ or system on which they act and their therapeutic, pharmacological, and chemical properties.

**Brand Name**  
The commercial or trade name of a drug product used for product identification and commercial purposes.

**Causality**  
The assessed relationship of an adverse event to the drug product, with values such as Related, Probably Related, Possibly Related, Unlikely Related, and Unrelated, used to identify drug-related adverse events and distinguish them from background medical events.

**Clinical Study**  
A distinct clinical trial encompassing study phase, status, sponsor, enrollment targets, and timeline for portfolio analysis and study monitoring.

**Condition Name**  
The standard name of the disease or medical condition, providing formal medical terminology for the indication.

**Country Code**  
Two-letter country code for the study site location, used for country-level geographic analysis and international study distribution analysis.

**Dosage Form**  
The physical form of a drug product such as Tablet, Capsule, Injection, Solution, Cream, or Inhaler, used to analyze product characteristics and formulation types.

**Drug Product**  
A distinct pharmaceutical product with brand name, generic name, therapeutic classification, dosage form, strength, manufacturer, and regulatory approval information for product-level safety and portfolio analysis.

**Enrollment Count**  
The number of participants enrolled at a study site, representing actual enrollment achieved at the site level for site performance tracking.

**Event Term**  
A descriptive term for the adverse event enabling consistent adverse event classification and analysis across studies and products.

**Generic Name**  
The international non-proprietary name representing the active pharmaceutical ingredient, providing the standardized scientific name for the drug substance.

**ICD-10 Code**  
International Classification of Diseases classification code for a condition, used for disease classification and medical coding purposes.

**Indication**  
A disease or medical condition with classification and therapeutic area grouping, supporting hierarchical parent-child relationships for roll-up analysis across disease categories.

**Investigator Name**  
The full name of the principal investigator at the study site, identifying the lead researcher responsible for the study at that location.

**Manufacturer**  
The company that manufactures or markets the drug product, used for manufacturer-level analysis and product attribution.

**Onset Date**  
The date when an adverse event started, serving as the primary date for temporal analysis of adverse event occurrence, trend detection, and temporal pattern identification.

**Outcome**  
The result of an adverse event, with values such as Recovered, Recovering, Not Recovered, Ongoing, Fatal, and Unknown, used to analyze adverse event outcomes and identify fatal events.

**Phase**  
The clinical trial phase indicating the stage of drug development, with values including Phase 1, Phase 2, Phase 3, and Phase 4.

**Planned Enrollment**  
The target number of participants planned for a clinical study, representing the enrollment goal used for enrollment tracking and capacity planning.

**Resolution Date**  
The date when an adverse event resolved, used together with onset date to calculate event duration and analyze resolution patterns.

**Seriousness Flag**  
An indicator of whether an adverse event meets regulatory serious criteria such as hospitalization, life-threatening condition, disability, congenital anomaly, or death, determining whether expedited regulatory reporting is required.

**Severity**  
The intensity of an adverse event, with common values including Mild, Moderate, and Severe, used to stratify adverse events by severity level for safety analysis and risk assessment.

**Site Status**  
The operational status of a study site, with values such as Active, Closed, On Hold, and Suspended, used to filter sites by operational status and track site lifecycle.

**Sponsor**  
The organization funding or responsible for a clinical study, typically a pharmaceutical company, academic institution, or government agency, used for sponsor-level portfolio analysis and study attribution.

**Status**  
The lifecycle status of a clinical study, with values including Recruiting, Active, Completed, Terminated, Suspended, and Withdrawn, used to filter studies by operational status and track study progression.

**Strength**  
The dose strength of a drug product, describing the potency or concentration of the active ingredient.

**Study Site**  
A physical location such as a hospital, clinic, or research center conducting a specific clinical study, with geographic and enrollment attributes for site-level analysis.

**Study Title**  
The official title of a clinical study, providing the formal study name for reporting and reference purposes.

**Therapeutic Area**  
A medical specialty grouping or therapeutic category such as Cardiovascular, Oncology, Neurology, Endocrinology, Infectious Disease, or Immunology, used for therapeutic area analysis and portfolio segmentation.

## 8. Open Questions for Business Review

**Theme 1: Process Triggers and Initiation Criteria**

1. **What specific event or condition triggers the Adverse Event Reporting process?** Does reporting begin when the investigator observes the event, when the participant reports it, or at a scheduled assessment? Which role makes the initial determination that an event requires reporting? *(Applies to: Adverse Event Reporting and Safety Surveillance)* — Owner: Study Site Investigator

2. **What triggers the Clinical Study Setup process?** Is it a formal development decision, regulatory milestone, or budget approval? What documentation must exist before study setup begins? *(Applies to: Clinical Study Setup and Site Activation)* — Owner: Clinical Operations Manager

3. **What defines the periodic safety review cycle for Product Safety Signal Detection?** Is it calendar-based, event-count-based, or triggered by specific safety concerns? What threshold of accumulated events initiates an unscheduled review? *(Applies to: Product Safety Signal Detection)* — Owner: Safety Analyst

**Theme 2: Role Definitions and Responsibilities**

4. **Who fulfills the Study Site Investigator, Safety Monitor, and Medical Reviewer roles?** Are these distinct individuals or can one person hold multiple roles? What qualifications are required for each role? *(Applies to: Adverse Event Reporting and Safety Surveillance)* — Owner: Clinical Operations Manager

5. **Who performs the Clinical Operations Manager and Site Coordinator functions?** Are these centralized corporate roles or distributed across regions? What is the reporting relationship between these roles? *(Applies to: Clinical Study Setup and Site Activation)* — Owner: Clinical Operations Manager

6. **Who serves as the Safety Analyst and Medical Safety Officer?** Are these internal staff or external consultants? What medical or scientific qualifications are required? *(Applies to: Product Safety Signal Detection)* — Owner: Medical Safety Officer

**Theme 3: Decision Criteria and Thresholds**

7. **What specific criteria determine whether an adverse event meets "serious" criteria?** Does this follow FDA definitions, ICH guidelines, or internal standards? Who has authority to override or appeal seriousness determinations? *(Applies to: Adverse Event Reporting and Safety Surveillance)* — Owner: Medical Reviewer

8. **What constitutes "concerning safety patterns" in signal detection?** Are there quantitative thresholds (event rates, statistical tests) or qualitative assessments? What level of evidence is required to flag a potential signal? *(Applies to: Product Safety Signal Detection)* — Owner: Safety Analyst

**Theme 4: Process Steps and Sequencing**

9. **How is causality assessment performed in step 5 of Adverse Event Reporting?** What methodology, criteria, or algorithm is used? Is this a standardized approach across all studies? *(Applies to: Adverse Event Reporting and Safety Surveillance)* — Owner: Medical Reviewer

10. **What does "activate study sites" mean in step 5 of Clinical Study Setup?** Does this include regulatory approvals, ethics committee approvals, investigator training, or all of these? What deliverables confirm activation? *(Applies to: Clinical Study Setup and Site Activation)* — Owner: Site Coordinator

**Theme 5: Entity Relationships and Business Rules**

11. **Why can an adverse event be associated with "at most one" drug product rather than exactly one?** Under what circumstances would an adverse event not be associated with any product? Are there multi-product studies not represented in the current model? *(Applies to: Adverse Event entity)* — Owner: Medical Safety Officer

12. **Why can a clinical study target "at most one" indication rather than exactly one?** Are there studies without a target indication, or is this accommodating future expansion to multi-indication studies? *(Applies to: Clinical Study entity)* — Owner: Clinical Operations Manager

**Theme 6: Critical Gaps**

13. **How are study participants (subjects) tracked across multiple adverse events and treatment assignments?** The current model references subjects but does not define them as entities. What subject-level analysis is required? *(Applies to: All processes)* — Owner: Clinical Operations Manager

14. **How is regulatory reporting tracked and managed after a serious adverse event is flagged?** The current model does not represent submission status, regulatory feedback, or reporting timelines. What compliance tracking is needed? *(Applies to: Adverse Event Reporting and Safety Surveillance)* — Owner: Medical Safety Officer

15. **How are treatment assignments, randomization, and dose levels captured?** Without this information, how can adverse events be analyzed by treatment group or dose-response relationships established? *(Applies to: Product Safety Signal Detection)* — Owner: Safety Analyst

## 9. Review Checklist

**Process: Adverse Event Reporting and Safety Surveillance**
- Are the seven process steps complete and in the correct sequence?
- Do the three participant roles (Study Site Investigator, Safety Monitor, Medical Reviewer) accurately reflect your organization's structure?
- Does the decision point "Is the adverse event serious?" correctly route events to expedited reporting versus routine monitoring?
- Are the relationships between Adverse Event, Clinical Study, Study Site, and Drug Product correctly represented?
- Does the rule "serious adverse events must be reported to regulators urgently" align with your regulatory obligations?

**Process: Clinical Study Setup and Site Activation**
- Are the five process steps complete and in the correct sequence?
- Do the two participant roles (Clinical Operations Manager, Site Coordinator) accurately reflect your organization's structure?
- Does the relationship between Clinical Study, Drug Product, and Indication correctly represent how studies are established?
- Does the relationship between Clinical Study and Study Site correctly represent site activation?
- Does the rule "a study site belongs to exactly one clinical study" align with your operational model?

**Process: Product Safety Signal Detection**
- Are the six process steps complete and in the correct sequence?
- Do the two participant roles (Safety Analyst, Medical Safety Officer) accurately reflect your organization's structure?
- Does the decision point "Are there concerning safety patterns?" correctly route to signal flagging versus routine monitoring?
- Do the four analytical paths (product-level, geographic, indication-based, hierarchical) cover your safety surveillance needs?
- Does the rule about enrollment count aggregation align with your reporting practices?

**Path: Product Safety Profile Across Studies**
- Does the route Drug Product → Clinical Study → Adverse Event correctly represent how you aggregate product-level safety data?
- Is this the primary path for comprehensive product safety surveillance?
- Are there additional hops or entities needed to answer the business question?

**Path: Geographic Distribution of Safety Events**
- Does the route Clinical Study → Study Site → Adverse Event correctly represent how you analyze geographic safety patterns?
- Does this path enable identification of site-specific concerns?
- Are country-level or region-level groupings needed beyond individual sites?

**Path: Indication-Based Safety Analysis**
- Does the route Indication → Clinical Study → Adverse Event correctly represent how you analyze safety by disease category?
- Does this path enable comparison across indications?
- Are therapeutic area groupings sufficient or are more granular disease classifications needed?

**Path: Product-Indication Safety Pathway**
- Does the route Drug Product → Clinical Study → Indication correctly represent your development programs?
- Does this path support portfolio strategy and resource allocation decisions?
- Are there products tested for multiple indications that this model does not accommodate?

**Path: Site-Level Product Safety**
- Does the route Study Site → Clinical Study → Drug Product → Adverse Event correctly represent site-specific product safety monitoring?
- Does this path enable identification of site training needs or data quality issues?
- Are there direct site-to-product relationships not captured by this path?

**Path: Hierarchical Indication Analysis**
- Does the route Indication → parent Indication → Clinical Study → Adverse Event correctly represent therapeutic area roll-up?
- Does the parent-child relationship support the levels of granularity you need?
- Are there indications with multiple parents that this model does not accommodate?

**Entity: Adverse Event**
- Is the description of what an adverse event is accurate and complete?
- Are the three relationships (belongs to Clinical Study, reported at Study Site, associated with Drug Product) correct?
- Are the three processes that use adverse events (Adverse Event Reporting, Product Safety Signal Detection, and the implied role in Clinical Study Setup) complete?
- Does the neighbourhood graph correctly show all immediate connections?

**Entity: Clinical Study**
- Is the description of what a clinical study is accurate and complete?
- Are the four relationships (investigates Drug Product, targets Indication, has Study Sites, has Adverse Events) correct?
- Are the three processes that use clinical studies complete?
- Does the neighbourhood graph correctly show all immediate connections?

**Entity: Drug Product**
- Is the description of what a drug product is accurate and complete?
- Are the two relationships (has Clinical Studies, has Adverse Events) correct?
- Are the three processes that use drug products complete?
- Does the neighbourhood graph correctly show all immediate connections?

**Entity: Indication**
- Is the description of what an indication is accurate and complete?
- Are the three relationships (has parent Indication, has child Indications, has Clinical Studies) correct?
- Are the two processes that use indications complete?
- Does the neighbourhood graph correctly show the hierarchical structure and study connections?

**Entity: Study Site**
- Is the description of what a study site is accurate and complete?
- Are the two relationships (belongs to Clinical Study, has Adverse Events) correct?
- Are the three processes that use study sites complete?
- Does the neighbourhood graph correctly show all immediate connections?