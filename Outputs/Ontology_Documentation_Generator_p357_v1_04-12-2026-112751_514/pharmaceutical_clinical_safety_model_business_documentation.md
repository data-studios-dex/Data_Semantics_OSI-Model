# Pharmaceutical Clinical Safety Model - Business Documentation

## 1. Purpose and Scope

This documentation describes the pharmaceutical clinical trial safety surveillance and regulatory reporting business. The organization conducts clinical studies to test drug products for specific medical conditions, enrolling participants at study sites worldwide. When participants experience adverse events during trials, these safety incidents are captured, assessed, and reported to regulatory authorities. The business supports safety signal detection, product risk assessment, study monitoring, and portfolio analysis across therapeutic areas to ensure patient safety and regulatory compliance.

## 2. Business Overview

This business operates in pharmaceutical clinical trial safety surveillance and regulatory reporting. The organization conducts clinical studies to test drug products for specific medical conditions, enrolling participants at study sites worldwide. When participants experience adverse events during trials, these safety incidents are captured, assessed for severity and causality, and reported to regulatory authorities. The business supports safety signal detection, product risk assessment, study monitoring, and portfolio analysis across therapeutic areas to ensure patient safety and regulatory compliance.

```mermaid
flowchart LR
    AE[Adverse Event]
    CS[Clinical Study]
    DP[Drug Product]
    IND[Indication]
    SS[Study Site]
    
    AE -->|"belongs to exactly one"| CS
    AE -->|"is reported at at most one"| SS
    AE -->|"is associated with at most one"| DP
    CS -->|"investigates at most one"| DP
    CS -->|"targets at most one"| IND
    SS -->|"belongs to exactly one"| CS
    IND -->|"has parent at most one"| IND
```

**Diagram 1: Core Entity Relationship Overview**

**Legend**: Solid borders indicate elements supported by the ontology; dashed orange borders with orange fill indicate [Inferred] elements requiring business confirmation.

## 3. Business Processes

### Process 1: Adverse Event Reporting and Assessment

**Purpose**: Capture, assess, and document safety events experienced by study participants to fulfill regulatory obligations and detect safety signals.

**Trigger**: [Inferred: A study participant experiences a medical event during trial participation]

**Participants**: [Inferred: Site Investigator], [Inferred: Safety Assessor], [Inferred: Data Manager]

**Steps**:
1. [Inferred: Site Investigator] - [Inferred: Participant reports medical event to study site staff or event is observed during study visit]
2. [Inferred: Site Investigator] - [Inferred: Document event details including medical term, onset date, severity, and outcome]
3. [Inferred: Site Investigator] - [Inferred: Determine if event meets regulatory serious criteria]
4. [Inferred: Safety Assessor] - [Inferred: Assess causality relationship between event and drug product]
5. [Inferred: Data Manager] - [Inferred: Link adverse event to study, site, and product in safety database]

**Outcome**: [Inferred: A documented adverse event record with causality assessment and seriousness determination, available for regulatory reporting and safety analysis]

**Rules**:
- An adverse event must belong to exactly one clinical study
- An adverse event is reported by at most one study site
- An adverse event is associated with at most one drug product

```mermaid
flowchart TB
    classDef inferred fill:#fff7e6,stroke:#d48806,stroke-dasharray: 5 5
    
    Start((" ")) --> A1
    
    subgraph L1["Site Investigator [Inferred]"]
        A1["Participant reports medical event or event is observed [Inferred]"]:::inferred
        A2["Document event details including medical term, onset date, severity, and outcome [Inferred]"]:::inferred
        A3["Determine if event meets regulatory serious criteria [Inferred]"]:::inferred
    end
    
    subgraph L2["Safety Assessor [Inferred]"]
        B1["Assess causality relationship between event and drug product [Inferred]"]:::inferred
    end
    
    subgraph L3["Data Manager [Inferred]"]
        C1["Link adverse event to study, site, and product in safety database [Inferred]"]:::inferred
    end
    
    A1 --> A2
    A2 --> A3
    A3 --> D{"Is the event serious (life-threatening, hospitalization, death, disability)? [Inferred]"}:::inferred
    D -->|"Yes [Inferred]"| E["Flag as serious and initiate expedited reporting [Inferred]"]:::inferred
    D -->|"No [Inferred]"| F["Continue with standard reporting [Inferred]"]:::inferred
    E --> B1
    F --> B1
    B1 --> C1
    C1 --> Fin(((" ")))
```

**Diagram 2: Adverse Event Reporting and Assessment Process**

**Path: Geographic Safety Signal Detection**

```mermaid
flowchart LR
    SS[Study Site] -->|"1. reports many"| AE[Adverse Event]
    AE -->|"2. is associated with at most one"| DP[Drug Product]
```

**Diagram 3: Geographic Safety Signal Detection Path**

| Hop | From Entity | Relationship | To Entity | Business Question Answered |
|-----|-------------|--------------|-----------|---------------------------|
| 1 | Study Site | reports many | Adverse Event | Which study sites are reporting adverse events? |
| 2 | Adverse Event | is associated with at most one | Drug Product | What products are involved in those adverse events? |

This path supports geographic safety analysis by connecting site locations to the adverse events they report and the products under investigation. Regulators and sponsors use this to detect regional safety patterns, investigate site-specific reporting practices, assess whether adverse events cluster in certain geographies due to genetic or environmental factors, and ensure consistent safety monitoring across international study networks.

**Illustrative example (not from the ontology)**:
Site 101 in Boston reports an adverse event (headache, moderate severity) for a participant in Study ABC. The event is assessed as possibly related to Product X. The safety team reviews all events from Boston sites to determine if geographic factors influence safety patterns.

---

### Process 2: Clinical Study Setup and Site Activation

**Purpose**: Establish a clinical study and activate study sites to enable participant enrollment and data collection.

**Trigger**: [Inferred: Regulatory approval received to initiate a clinical study]

**Participants**: [Inferred: Study Manager], [Inferred: Site Coordinator]

**Steps**:
1. [Inferred: Study Manager] - [Inferred: Create clinical study record with protocol details, phase, and enrollment targets]
2. [Inferred: Study Manager] - [Inferred: Link study to drug product under investigation and target indication]
3. [Inferred: Site Coordinator] - [Inferred: Identify and select study sites based on geographic distribution and investigator expertise]
4. [Inferred: Site Coordinator] - [Inferred: Create study site records linking sites to the clinical study]
5. [Inferred: Site Coordinator] - [Inferred: Activate sites to begin enrollment]

**Outcome**: [Inferred: Active study sites ready to enroll participants and conduct study procedures]

**Rules**:
- A clinical study investigates at most one drug product
- A clinical study targets at most one medical indication
- A study site belongs to exactly one clinical study

```mermaid
flowchart TB
    classDef inferred fill:#fff7e6,stroke:#d48806,stroke-dasharray: 5 5
    
    Start((" ")) --> A1
    
    subgraph L1["Study Manager [Inferred]"]
        A1["Create clinical study record with protocol details, phase, and enrollment targets [Inferred]"]:::inferred
        A2["Link study to drug product under investigation and target indication [Inferred]"]:::inferred
    end
    
    subgraph L2["Site Coordinator [Inferred]"]
        B1["Identify and select study sites based on geographic distribution and investigator expertise [Inferred]"]:::inferred
        B2["Create study site records linking sites to the clinical study [Inferred]"]:::inferred
        B3["Activate sites to begin enrollment [Inferred]"]:::inferred
    end
    
    A1 --> A2
    A2 --> B1
    B1 --> B2
    B2 --> B3
    B3 --> Fin(((" ")))
```

**Diagram 4: Clinical Study Setup and Site Activation Process**

**Path: Site Performance and Safety Reporting**

```mermaid
flowchart LR
    SS[Study Site] -->|"1. belongs to exactly one"| CS[Clinical Study]
    CS -->|"2. investigates at most one"| DP[Drug Product]
    SS -->|"3. reports many"| AE[Adverse Event]
```

**Diagram 5: Site Performance and Safety Reporting Path**

| Hop | From Entity | Relationship | To Entity | Business Question Answered |
|-----|-------------|--------------|-----------|---------------------------|
| 1 | Study Site | belongs to exactly one | Clinical Study | Which clinical study is a site conducting? |
| 2 | Clinical Study | investigates at most one | Drug Product | What product is being tested in that study? |
| 3 | Study Site | reports many | Adverse Event | What adverse events has that site reported? |

This path connects site operations to product safety by showing which products are being tested at each location and what safety events those sites are reporting. Study operations teams use this to monitor site-level safety reporting quality, identify sites with unusual adverse event patterns that may indicate reporting issues or protocol deviations, and allocate monitoring resources to sites requiring additional oversight.

**Illustrative example (not from the ontology)**:
Site 205 in London belongs to Study XYZ, which investigates Product Y for cardiovascular indications. The site has reported five adverse events over three months. Operations teams compare this reporting rate to other sites in Study XYZ to assess whether Site 205 requires additional monitoring support.

---

### Process 3: Product Safety Signal Detection

**Purpose**: Analyze adverse event data across studies to identify safety signals that may require regulatory action or risk mitigation.

**Trigger**: [Inferred: Periodic safety review cycle or threshold number of adverse events reached]

**Participants**: [Inferred: Safety Analyst], [Inferred: Medical Reviewer]

**Steps**:
1. [Inferred: Safety Analyst] - [Inferred: Retrieve all adverse events associated with the drug product across all studies]
2. [Inferred: Safety Analyst] - [Inferred: Filter to drug-related adverse events using causality assessment]
3. [Inferred: Safety Analyst] - [Inferred: Analyze event patterns by severity, seriousness, and outcome]
4. [Inferred: Medical Reviewer] - [Inferred: Conduct clinical assessment of safety signal significance]
5. [Inferred: Medical Reviewer] - [Inferred: Determine if signal requires regulatory reporting or risk mitigation action]

**Outcome**: [Inferred: Safety signal assessment with recommendations for product labeling updates, risk management, or regulatory reporting]

**Rules**:
- An adverse event is associated with at most one drug product
- A clinical study investigates at most one drug product

```mermaid
flowchart TB
    classDef inferred fill:#fff7e6,stroke:#d48806,stroke-dasharray: 5 5
    
    Start((" ")) --> A1
    
    subgraph L1["Safety Analyst [Inferred]"]
        A1["Retrieve all adverse events associated with the drug product across all studies [Inferred]"]:::inferred
        A2["Filter to drug-related adverse events using causality assessment [Inferred]"]:::inferred
        A3["Analyze event patterns by severity, seriousness, and outcome [Inferred]"]:::inferred
    end
    
    subgraph L2["Medical Reviewer [Inferred]"]
        B1["Conduct clinical assessment of safety signal significance [Inferred]"]:::inferred
        B2["Determine if signal requires regulatory reporting or risk mitigation action [Inferred]"]:::inferred
    end
    
    A1 --> A2
    A2 --> A3
    A3 --> D{"Does analysis reveal a potential safety signal (unexpected frequency or severity)? [Inferred]"}:::inferred
    D -->|"Yes [Inferred]"| E["Escalate to medical review [Inferred]"]:::inferred
    D -->|"No [Inferred]"| F["Document findings and continue monitoring [Inferred]"]:::inferred
    E --> B1
    F --> Fin(((" ")))
    B1 --> B2
    B2 --> Fin
```

**Diagram 6: Product Safety Signal Detection Process**

**Path: Product Safety Profile Across Studies**

```mermaid
flowchart LR
    DP[Drug Product] -->|"1. is investigated by many"| CS[Clinical Study]
    CS -->|"2. has many"| AE[Adverse Event]
```

**Diagram 7: Product Safety Profile Across Studies Path**

| Hop | From Entity | Relationship | To Entity | Business Question Answered |
|-----|-------------|--------------|-----------|---------------------------|
| 1 | Drug Product | is investigated by many | Clinical Study | What clinical studies are investigating this drug product? |
| 2 | Clinical Study | has many | Adverse Event | What adverse events have been reported in those studies? |

This path enables comprehensive product-level safety surveillance by aggregating all adverse events reported across every clinical trial testing the drug. Pharmaceutical companies use this to identify safety signals, prepare regulatory submissions, update product labeling, and make risk-benefit assessments that determine whether a product continues development or reaches the market.

**Illustrative example (not from the ontology)**:
Product Z is investigated in three clinical studies (Phase 1, Phase 2, Phase 3). Across all three studies, 45 adverse events have been reported. The safety team reviews all 45 events to identify patterns, with particular attention to serious events and those assessed as drug-related.

---

**Path: Indication-Based Safety Comparison**

```mermaid
flowchart LR
    IND[Indication] -->|"1. is targeted by many"| CS[Clinical Study]
    CS -->|"2. has many"| AE[Adverse Event]
```

**Diagram 8: Indication-Based Safety Comparison Path**

| Hop | From Entity | Relationship | To Entity | Business Question Answered |
|-----|-------------|--------------|-----------|---------------------------|
| 1 | Indication | is targeted by many | Clinical Study | What clinical studies target this medical condition? |
| 2 | Clinical Study | has many | Adverse Event | What adverse events occur in those studies? |

This path enables disease-specific safety analysis by linking medical conditions to the adverse events observed in studies targeting those conditions. Clinicians and researchers use this to understand the safety profile of treatments for specific diseases, compare safety across different drugs targeting the same indication, and distinguish treatment-related adverse events from underlying disease symptoms.

**Illustrative example (not from the ontology)**:
Indication "Type 2 Diabetes" is targeted by four clinical studies. Across these studies, 120 adverse events have been reported. Medical reviewers analyze whether events like hypoglycemia are treatment-related or reflect the underlying disease progression.

---

**Path: Hierarchical Indication Safety Analysis**

```mermaid
flowchart LR
    IND1[Indication] -->|"1. has child many"| IND2[Indication]
    IND2 -->|"2. is targeted by many"| CS[Clinical Study]
    CS -->|"3. has many"| AE[Adverse Event]
```

**Diagram 9: Hierarchical Indication Safety Analysis Path**

| Hop | From Entity | Relationship | To Entity | Business Question Answered |
|-----|-------------|--------------|-----------|---------------------------|
| 1 | Indication | has child many | Indication | What specific sub-conditions belong to this broad disease category? |
| 2 | Indication | is targeted by many | Clinical Study | What clinical studies target those specific conditions? |
| 3 | Clinical Study | has many | Adverse Event | What adverse events occur in those studies? |

This path enables hierarchical disease analysis by traversing from broad disease categories down to specific conditions and their associated adverse events. Medical affairs teams use this to understand safety patterns across disease hierarchies, compare safety profiles between related conditions, and prepare comprehensive safety documentation for disease areas rather than individual indications.

**Illustrative example (not from the ontology)**:
Parent Indication "Cardiovascular Disease" has child indications "Hypertension" and "Heart Failure." Studies targeting both child indications report adverse events. Portfolio teams aggregate these events to understand the overall safety profile for the cardiovascular therapeutic area.

## 4. Business Entities

### Adverse Event

An adverse event is a safety incident experienced by a study participant during a clinical trial. This matters because adverse events are the primary safety signals that drive regulatory decisions, product labeling, risk management, and may trigger study modifications or market withdrawals.

**What it connects to**:
- Belongs to exactly one Clinical Study
- Is reported at at most one Study Site
- Is associated with at most one Drug Product

**Which processes use it**:
- Adverse Event Reporting and Assessment (created and assessed)
- Product Safety Signal Detection (analyzed for patterns)

```mermaid
flowchart LR
    CS[Clinical Study]
    SS[Study Site]
    DP[Drug Product]
    AE[Adverse Event]
    
    AE -->|"belongs to exactly one"| CS
    AE -->|"is reported at at most one"| SS
    AE -->|"is associated with at most one"| DP
```

**Diagram 10: Adverse Event Entity Neighbourhood**

---

### Clinical Study

A clinical study is a distinct clinical trial conducted to evaluate a drug product's safety and efficacy for a medical condition. This matters because studies are the controlled environments where drug safety and effectiveness are scientifically demonstrated before regulatory approval and market access.

**What it connects to**:
- Investigates at most one Drug Product
- Targets at most one Indication
- Has many Study Sites (inverse: Study Site belongs to exactly one Clinical Study)
- Has many Adverse Events (inverse: Adverse Event belongs to exactly one Clinical Study)

**Which processes use it**:
- Clinical Study Setup and Site Activation (created and configured)
- Adverse Event Reporting and Assessment (context for safety events)
- Product Safety Signal Detection (source of aggregated safety data)

```mermaid
flowchart LR
    AE[Adverse Event]
    DP[Drug Product]
    IND[Indication]
    SS[Study Site]
    CS[Clinical Study]
    
    AE -->|"belongs to exactly one"| CS
    CS -->|"investigates at most one"| DP
    CS -->|"targets at most one"| IND
    SS -->|"belongs to exactly one"| CS
```

**Diagram 11: Clinical Study Entity Neighbourhood**

---

### Drug Product

A drug product is a pharmaceutical product with commercial and scientific names, therapeutic classification, formulation characteristics, manufacturing attribution, and regulatory approval history. This matters because products are the assets under development and commercialization, representing significant investment and generating the safety data that determines market viability and commercial success.

**What it connects to**:
- Is investigated by many Clinical Studies (inverse: Clinical Study investigates at most one Drug Product)
- Is associated with many Adverse Events (inverse: Adverse Event is associated with at most one Drug Product)

**Which processes use it**:
- Clinical Study Setup and Site Activation (linked to studies)
- Adverse Event Reporting and Assessment (linked to safety events)
- Product Safety Signal Detection (subject of safety analysis)

```mermaid
flowchart LR
    AE[Adverse Event]
    CS[Clinical Study]
    DP[Drug Product]
    
    AE -->|"is associated with at most one"| DP
    CS -->|"investigates at most one"| DP
```

**Diagram 12: Drug Product Entity Neighbourhood**

---

### Indication

An indication is a disease or medical condition classified by international standards and organized hierarchically within therapeutic areas. This matters because indications define the target patient populations and disease categories that drive development strategy, portfolio planning, and market opportunity assessment.

**What it connects to**:
- Is targeted by many Clinical Studies (inverse: Clinical Study targets at most one Indication)
- Has parent at most one Indication (hierarchical self-relationship)
- Has child many Indications (inverse of has parent)

**Which processes use it**:
- Clinical Study Setup and Site Activation (linked to studies as target condition)

```mermaid
flowchart LR
    CS[Clinical Study]
    IND[Indication]
    
    CS -->|"targets at most one"| IND
    IND -->|"has parent at most one"| IND
```

**Diagram 13: Indication Entity Neighbourhood**

---

### Study Site

A study site is a physical research location such as a hospital or clinic that conducts a specific clinical study. This matters because sites are the operational units that enroll patients and generate safety data, with site performance directly impacting study timelines and data quality.

**What it connects to**:
- Belongs to exactly one Clinical Study
- Reports many Adverse Events (inverse: Adverse Event is reported at at most one Study Site)

**Which processes use it**:
- Clinical Study Setup and Site Activation (created and activated)
- Adverse Event Reporting and Assessment (reports safety events)

```mermaid
flowchart LR
    AE[Adverse Event]
    CS[Clinical Study]
    SS[Study Site]
    
    AE -->|"is reported at at most one"| SS
    SS -->|"belongs to exactly one"| CS
```

**Diagram 14: Study Site Entity Neighbourhood**

## 5. How It All Fits Together

Start with a Drug Product. It is investigated by many Clinical Studies, each targeting at most one Indication. Each Clinical Study has many Study Sites that belong to exactly one Clinical Study. Each Study Site reports many Adverse Events. Each Adverse Event belongs to exactly one Clinical Study and is associated with at most one Drug Product, creating a complete loop from product through studies and sites back to product-level safety events.

An Indication has parent at most one Indication, forming a hierarchy. Each Indication is targeted by many Clinical Studies, which have many Adverse Events, enabling therapeutic area safety analysis across disease hierarchies.

A Study Site belongs to exactly one Clinical Study, which investigates at most one Drug Product. The same Study Site reports many Adverse Events, connecting geographic locations to both the products under investigation and the safety events observed at those locations.

## 6. Business Rules and Policies

**Study and Event Integrity**
- An adverse event must belong to exactly one clinical study. **Why it matters**: Ensures every safety event is attributed to a specific trial context for regulatory traceability and prevents orphaned safety data.

**Site Reporting Accountability**
- An adverse event is reported by at most one study site. **Why it matters**: Establishes clear accountability for safety reporting and enables site-level performance monitoring, though some events may lack site attribution.

**Product Safety Attribution**
- An adverse event is associated with at most one drug product. **Why it matters**: Enables product-level safety aggregation while acknowledging that some events may not be linked to a specific product.

**Study Scope Definition**
- A clinical study investigates at most one drug product. **Why it matters**: Simplifies study design and safety analysis by focusing each trial on a single product, though some studies may be non-drug or exploratory.
- A clinical study targets at most one medical indication. **Why it matters**: Defines the disease focus for each trial, enabling indication-level portfolio analysis, though some studies may be exploratory without a specific indication.

**Site Operational Integrity**
- A study site must belong to exactly one clinical study. **Why it matters**: Prevents operational confusion and ensures clear assignment of site resources, enrollment targets, and monitoring responsibilities.

**Indication Hierarchy**
- An indication has at most one parent indication. **Why it matters**: Creates a single-parent hierarchical structure for disease classification, enabling roll-up analysis from specific conditions to broader therapeutic areas.

## 7. Business Glossary

**Adverse Event**: A safety event experienced by a study participant during a clinical trial, capturing event term, severity, seriousness, causality, and outcome for regulatory safety surveillance and signal detection.

**ATC Code**: The Anatomical Therapeutic Chemical classification system assigns codes to drugs according to the organ or system on which they act and their therapeutic, pharmacological, and chemical properties.

**Brand Name**: Commercial or trade name of a drug product used for product identification and commercial purposes.

**Causality**: Assessed relationship of an adverse event to the drug product, with values including Related, Probably Related, Possibly Related, Unlikely Related, and Unrelated, used to identify drug-related adverse events and distinguish them from background medical events.

**Clinical Study**: A distinct clinical trial encompassing study phase, operational status, sponsoring organization, enrollment targets, and timeline for portfolio analysis and study monitoring.

**Condition Name**: Standard name of a disease or medical condition providing the formal medical terminology for an indication.

**Country Code**: Two-letter country code for study site location used for country-level geographic analysis, following international standards.

**Dosage Form**: Physical form of a drug product such as Tablet, Capsule, Injection, Solution, Cream, or Inhaler.

**Drug Product**: A distinct pharmaceutical product with brand name, generic name, therapeutic classification, dosage form, strength, manufacturer, and regulatory approval information for product-level safety and portfolio analysis.

**Event Term**: Descriptive term for an adverse event, typically using standardized medical terminology, enabling consistent adverse event classification and analysis across studies and products.

**Generic Name**: International non-proprietary name representing the active pharmaceutical ingredient, the standardized scientific name for the drug substance.

**ICD-10 Code**: The International Classification of Diseases, 10th Revision, provides standardized classification codes for diseases and medical conditions used in healthcare and research.

**Indication**: A disease or medical condition with international classification and therapeutic area grouping, supporting hierarchical parent-child relationships for roll-up analysis across disease categories.

**Investigator Name**: Full name of the principal investigator at a study site identifying the lead researcher responsible for the study at that location.

**Manufacturer**: Company that manufactures or markets a drug product.

**Outcome**: Result of an adverse event with values including Recovered, Recovering, Not Recovered, Ongoing, Fatal, and Unknown.

**Phase**: Clinical trial phase indicating the stage of drug development, with values including Phase 1 (safety testing in small groups), Phase 2, Phase 3, and Phase 4 (post-marketing surveillance).

**Seriousness Flag**: Indicator of whether an adverse event meets regulatory serious criteria such as hospitalization, life-threatening condition, disability, congenital anomaly, or death.

**Severity**: Intensity of an adverse event with common values Mild, Moderate, and Severe, used to stratify adverse events for safety analysis and risk assessment.

**Site Status**: Operational status of a study site with values including Active, Closed, On Hold, and Suspended.

**Sponsor**: Organization funding or responsible for a clinical study, typically a pharmaceutical company, academic institution, or government agency.

**Status**: Lifecycle status of a clinical study with values including Recruiting, Active, Completed, Terminated, Suspended, and Withdrawn.

**Strength**: Dose strength of a drug product expressed in units such as mg, mcg, or percentage, describing the potency or concentration of the active ingredient.

**Study Site**: A physical location such as a hospital, clinic, or research center conducting a specific clinical study, with geographic and enrollment information for site-level analysis.

**Study Title**: Official title of a clinical study providing the formal study name for reporting and reference purposes.

**Therapeutic Area**: Medical specialty grouping for indications or drug products with values including Oncology, Cardiovascular, Neurology, Endocrinology, Infectious Disease, and Immunology, used for therapeutic area analysis and portfolio segmentation.

## 8. Open Questions for Business Review

**Process Triggers (applies to all three processes)**
1. **Question**: What specific event or condition triggers the Adverse Event Reporting and Assessment process? Is it always participant-initiated, or can it be triggered by scheduled assessments, laboratory results, or investigator observations?  
   **Owner**: [Inferred: Safety Operations Lead]

2. **Question**: What regulatory approval milestones or internal governance decisions trigger the Clinical Study Setup and Site Activation process? Are there pre-conditions beyond regulatory approval?  
   **Owner**: [Inferred: Clinical Operations Director]

3. **Question**: What defines the periodic safety review cycle for Product Safety Signal Detection? Is it calendar-based, event-count-based, or triggered by regulatory requirements?  
   **Owner**: [Inferred: Head of Pharmacovigilance]

**Role Definitions (applies to all three processes)**
4. **Question**: Are the roles Site Investigator, Safety Assessor, Data Manager, Study Manager, Site Coordinator, Safety Analyst, and Medical Reviewer the correct business titles? Do these roles exist in your organization, or should they be renamed to match actual job functions?  
   **Owner**: [Inferred: Human Resources / Organizational Design Lead]

**Decision Criteria (applies to Process 1 and Process 3)**
5. **Question**: What are the specific regulatory criteria for determining if an adverse event is serious? Does this follow FDA, EMA, or ICH definitions, and are there organization-specific interpretations?  
   **Owner**: [Inferred: Regulatory Affairs Lead]

6. **Question**: What constitutes a "potential safety signal" in the Product Safety Signal Detection process? What thresholds, statistical methods, or clinical judgment criteria are used to determine unexpected frequency or severity?  
   **Owner**: [Inferred: Head of Pharmacovigilance]

**Process Steps and Sequence**
7. **Question**: In the Adverse Event Reporting and Assessment process, does causality assessment always occur after seriousness determination, or can these steps happen in parallel or in reverse order?  
   **Owner**: [Inferred: Safety Operations Lead]

8. **Question**: In the Clinical Study Setup and Site Activation process, must the drug product and indication be linked to the study before site selection begins, or can these steps occur in a different order?  
   **Owner**: [Inferred: Clinical Operations Director]

9. **Question**: In the Product Safety Signal Detection process, what happens after "Document findings and continue monitoring"? Is there a feedback loop, escalation path, or periodic re-review?  
   **Owner**: [Inferred: Head of Pharmacovigilance]

**Entity Relationships and Cardinality**
10. **Question**: The model shows that an adverse event is associated with "at most one" drug product. In combination therapy trials where participants receive multiple products, how is product attribution handled? Should the model support many-to-many relationships?  
    **Owner**: [Inferred: Clinical Data Standards Lead]

11. **Question**: The model shows that a study site belongs to "exactly one" clinical study. Can a physical location conduct multiple studies simultaneously? If so, should Study Site represent a site-study combination rather than a physical location?  
    **Owner**: [Inferred: Site Management Lead]

**Process Outcomes**
12. **Question**: What specific deliverables, documentation, or system updates constitute the outcome of each process? For example, does Adverse Event Reporting produce a case report form, a system entry, or a regulatory submission?  
    **Owner**: [Inferred: Quality Assurance Lead]

**Therapeutic Area Grouping**
13. **Question**: The model indicates that therapeutic area grouping for portfolio analysis comes from drug product information. Is there also a therapeutic area hierarchy for indications, and if so, how does it relate to the parent-child indication hierarchy?  
    **Owner**: [Inferred: Portfolio Strategy Lead]

**Site Selection Criteria**
14. **Question**: In the Clinical Study Setup and Site Activation process, what specific criteria beyond "geographic distribution and investigator expertise" guide site selection? Are there enrollment capacity, regulatory compliance, or past performance requirements?  
    **Owner**: [Inferred: Site Management Lead]

**Expedited Reporting Requirements**
15. **Question**: When a serious adverse event triggers "expedited reporting," what are the specific timelines, recipients, and reporting formats required? Does this vary by region, study phase, or event type?  
    **Owner**: [Inferred: Regulatory Affairs Lead]

## 9. Review Checklist

**Process: Adverse Event Reporting and Assessment**
- Are the five process steps in the correct sequence, or do any steps occur in parallel or in a different order?
- Do the three participant roles (Site Investigator, Safety Assessor, Data Manager) accurately reflect your organization's responsibilities and job titles?
- Is the decision point about seriousness determination the only decision in this process, or are there additional decision points for causality assessment, reporting urgency, or data quality?
- Do the three business rules (event belongs to one study, reported by at most one site, associated with at most one product) correctly represent your business constraints?

**Process: Clinical Study Setup and Site Activation**
- Are the five process steps in the correct sequence, or can study-product linking, indication targeting, and site selection occur in a different order?
- Do the two participant roles (Study Manager, Site Coordinator) accurately reflect your organization's responsibilities and job titles?
- Are there additional steps for regulatory submissions, ethics committee approvals, or contract negotiations that should be included?

**Process: Product Safety Signal Detection**
- Are the five process steps in the correct sequence, or do retrieval, filtering, and analysis occur in a different order or iteratively?
- Do the two participant roles (Safety Analyst, Medical Reviewer) accurately reflect your organization's responsibilities and job titles?
- Is the decision point about signal detection the only decision in this process, or are there additional decision points for escalation, regulatory notification, or risk mitigation?

**Path: Product Safety Profile Across Studies**
- Does this path correctly represent how your organization aggregates adverse events across all studies for a single drug product?
- Are there additional entities or relationships needed to complete this analysis, such as study phase, enrollment numbers, or exposure duration?

**Path: Geographic Safety Signal Detection**
- Does this path correctly represent how your organization analyzes safety events by geographic location and links them to products?
- Are country-level information sufficient, or do you need region, state, or city-level geographic analysis?

**Path: Indication-Based Safety Comparison**
- Does this path correctly represent how your organization analyzes safety events for specific medical conditions?
- Should this path include the drug product to compare safety across different products targeting the same indication?

**Path: Site Performance and Safety Reporting**
- Does this path correctly represent how your organization monitors site-level safety reporting and links sites to products under investigation?
- Are there additional site performance measures (enrollment rate, data quality, protocol deviations) that should be included?

**Path: Hierarchical Indication Safety Analysis**
- Does this path correctly represent how your organization rolls up safety data from specific conditions to broader disease categories?
- Is the parent-child indication hierarchy sufficient, or do you need multiple levels of hierarchy or cross-cutting therapeutic area groupings?

**Entity: Adverse Event**
- Does the description of what an Adverse Event is and why it matters align with your business understanding?
- Are the three relationships (belongs to study, reported at site, associated with product) complete, or are there additional relationships to participants, investigators, or regulatory submissions?

**Entity: Clinical Study**
- Does the description of what a Clinical Study is and why it matters align with your business understanding?
- Are the four relationships (investigates product, targets indication, has sites, has adverse events) complete, or are there additional relationships to sponsors, protocols, or regulatory authorities?

**Entity: Drug Product**
- Does the description of what a Drug Product is and why it matters align with your business understanding?
- Are the two relationships (investigated by studies, associated with adverse events) complete, or are there additional relationships to manufacturers, therapeutic areas, or regulatory approvals?

**Entity: Indication**
- Does the description of what an Indication is and why it matters align with your business understanding?
- Are the three relationships (targeted by studies, has parent, has children) complete, or are there additional relationships to therapeutic areas, disease classifications, or patient populations?

**Entity: Study Site**
- Does the description of what a Study Site is and why it matters align with your business understanding?
- Are the two relationships (belongs to study, reports adverse events) complete, or are there additional relationships to investigators, geographic regions, or enrollment targets?