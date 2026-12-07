# Pharma Clinical Safety Model – Business Documentation

## 1. Purpose and Scope

This document describes how pharmaceutical companies conduct clinical trials to test drug products, enroll participants at study sites, and monitor adverse events. It supports safety surveillance, clinical trial portfolio management, and regulatory reporting. The model covers five core business entities: Adverse Events, Clinical Studies, Drug Products, Medical Indications, and Study Sites.

## 2. Business Overview

Pharmaceutical companies test drug products in clinical studies to evaluate safety and efficacy for specific medical indications. Studies are conducted at study sites—hospitals, clinics, or research centers—located around the world. When participants experience adverse events during trials, those events are reported by the study sites and assessed by safety physicians. The model connects drug products through clinical studies to the adverse events observed, enabling safety analysis by product, indication, geographic location, and therapeutic area.

**Diagram 1.** Core entities in the Pharma Clinical Safety Model showing how drug products are tested in clinical studies at study sites, targeting medical indications, and generating adverse events.

```mermaid
flowchart LR
  AE[Adverse Event]
  CS[Clinical Study]
  DP[Drug Product]
  IND[Indication]
  SS[Study Site]
  
  AE -->|"belongs to exactly one"| CS
  AE -->|"reported at at most one"| SS
  AE -->|"associated with at most one"| DP
  CS -->|"investigates at most one"| DP
  CS -->|"targets at most one"| IND
  SS -->|"belongs to exactly one"| CS
  IND -->|"has parent at most one"| IND
```

**Legend**
- **Solid border** = Supported by the ontology
- **Dashed orange border** = Inferred, needs confirmation

## 3. Business Processes

### 3.1 Adverse Event Reporting and Triage

**Purpose:** Capture and assess adverse events reported by study sites to ensure patient safety and regulatory compliance.

**Trigger:** [Inferred] A study participant experiences an adverse event during a clinical trial.

**Participants:**
- [Inferred] Study Site Investigator
- [Inferred] Data Manager
- [Inferred] Safety Physician

**Steps:**

1. [Inferred] **Study Site Investigator** reports the adverse event, documenting the event term, onset date, and initial severity assessment. *Entities used: Adverse Event (created), Study Site, Clinical Study.*

2. [Inferred] **Data Manager** links the event to study context, associating the adverse event with the clinical study, drug product, and reporting study site. *Entities used: Adverse Event, Clinical Study, Drug Product, Study Site.*

3. [Inferred] **Safety Physician** assesses severity and seriousness, reviewing the event to determine severity level (Mild, Moderate, Severe) and whether it meets regulatory serious criteria. *Entities used: Adverse Event.*

4. [Inferred] **Safety Physician** determines causality, assessing the relationship between the adverse event and the drug product (Related, Probably Related, Possibly Related, Unlikely Related, Unrelated). *Entities used: Adverse Event, Drug Product.*

5. [Inferred] **Decision Point:** Is the adverse event serious?
   - **Yes** → Continue to step 6
   - **No** → End process

6. [Inferred] **Safety Physician** flags for expedited reporting. Serious adverse events are flagged for expedited regulatory reporting according to regulatory timelines. *Entities used: Adverse Event.*

**Outcome:** The adverse event is documented, assessed for seriousness and causality, and flagged for regulatory reporting if required.

**Rules:**
- An adverse event belongs to exactly one clinical study, establishing the study context for every safety event.
- An adverse event is reported by at most one study site, allowing for events where the reporting site is not identified.
- An adverse event is associated with at most one drug product, allowing for events where the product is not identified.

**Diagram 2.** Adverse Event Reporting and Triage process showing how study sites report safety events and safety physicians assess severity, seriousness, and causality for regulatory compliance.

```mermaid
flowchart TB
  classDef inferred fill:#fff7e6,stroke:#d48806,stroke-dasharray: 5 5
  
  Start((" ")) --> A1
  
  subgraph L1["Study Site Investigator (inferred)"]
    A1["Report adverse event"]:::inferred
  end
  
  subgraph L2["Data Manager (inferred)"]
    B1["Link event to study context"]:::inferred
  end
  
  subgraph L3["Safety Physician (inferred)"]
    C1["Assess severity and seriousness"]:::inferred
    C2["Determine causality"]:::inferred
    C3["Flag for expedited reporting"]:::inferred
  end
  
  A1 --> B1
  B1 --> C1
  C1 --> C2
  C2 --> D{"Is the adverse event serious?"}:::inferred
  D -->|"Yes"| C3
  D -->|"No"| End1(((" ")))
  C3 --> End1
```

**Path: Product Safety Profile by Indication**

This path connects a drug product through its clinical studies to the medical indications being treated and the adverse events observed during those trials. It enables pharmaceutical companies to understand the safety profile of a product in the context of specific diseases.

**Diagram 3.** Path showing how to find adverse events associated with a drug product when used for a specific indication by traversing through clinical studies.

```mermaid
flowchart LR
  DP[Drug Product]
  CS[Clinical Study]
  IND[Indication]
  AE[Adverse Event]
  
  CS -->|"1. investigates at most one"| DP
  CS -->|"2. targets at most one"| IND
  CS -->|"3. has many"| AE
```

| Path | Business question | Route |
|------|------------------|-------|
| Product Safety Profile by Indication | What adverse events are associated with a drug product when used for a specific indication? | Clinical Study investigates at most one Drug Product; Clinical Study targets at most one Indication; Clinical Study has many Adverse Events |

**Illustrative example (not from the ontology):**

A pharmaceutical company reviews the safety profile of Product X for heart failure. They identify all clinical studies investigating Product X that target heart failure as the indication. Across these studies, they compile all adverse events to understand the product's safety profile in this specific patient population.

### 3.2 Clinical Study Safety Monitoring

**Purpose:** Continuously monitor adverse events across all study sites conducting a clinical study to identify safety signals and ensure participant protection.

**Trigger:** [Inferred] A clinical study is active and enrolling participants.

**Participants:**
- [Inferred] Safety Physician
- [Inferred] Medical Monitor
- [Inferred] Regulatory Affairs Specialist

**Steps:**

1. [Inferred] **Safety Physician** reviews adverse events by study, examining all adverse events reported within a clinical study to identify patterns or clusters. *Entities used: Clinical Study, Adverse Event, Drug Product.*

2. [Inferred] **Decision Point:** Is there a potential safety signal?
   - **Yes** → Continue to step 3
   - **No** → Return to step 1

3. [Inferred] **Medical Monitor** analyzes adverse events by site, examining whether adverse events are concentrated at specific study sites, which may indicate site-specific factors or reporting issues. *Entities used: Adverse Event, Study Site, Clinical Study.*

4. [Inferred] **Safety Physician** assesses product-level risk, evaluating whether the adverse events represent a product-level safety concern that extends beyond the individual study. *Entities used: Drug Product, Adverse Event, Clinical Study.*

5. [Inferred] **Medical Monitor** investigates indication-specific factors, considering whether the adverse events are related to the target indication or underlying patient population characteristics. *Entities used: Clinical Study, Indication, Adverse Event.*

6. [Inferred] **Regulatory Affairs Specialist** determines reporting requirements, deciding whether the safety signal requires formal communication to regulatory authorities or study site investigators. *Entities used: Adverse Event, Clinical Study, Drug Product.*

**Outcome:** Safety signals are detected, investigated, and communicated to regulatory authorities and study sites as needed.

**Rules:**
- A clinical study investigates at most one drug product, establishing clear product attribution for each trial.
- A clinical study targets at most one medical indication, defining the primary disease or condition under investigation.
- A study site belongs to exactly one clinical study, establishing the study context for each physical location.

**Diagram 4.** Clinical Study Safety Monitoring process showing continuous review of adverse events across study sites to detect safety signals and determine regulatory reporting requirements.

```mermaid
flowchart TB
  classDef inferred fill:#fff7e6,stroke:#d48806,stroke-dasharray: 5 5
  
  Start((" ")) --> A1
  
  subgraph L1["Safety Physician (inferred)"]
    A1["Review adverse events by study"]:::inferred
    A2["Assess product-level risk"]:::inferred
  end
  
  subgraph L2["Medical Monitor (inferred)"]
    B1["Analyze adverse events by site"]:::inferred
    B2["Investigate indication-specific factors"]:::inferred
  end
  
  subgraph L3["Regulatory Affairs Specialist (inferred)"]
    C1["Determine reporting requirements"]:::inferred
  end
  
  A1 --> D1{"Is there a potential safety signal?"}:::inferred
  D1 -->|"Yes"| B1
  D1 -->|"No"| A1
  B1 --> A2
  A2 --> B2
  B2 --> C1
  C1 --> End1(((" ")))
```

**Path: Geographic Safety Signal Detection**

This path links drug products to the geographic locations where adverse events are being reported through study sites. It enables safety teams to detect geographic clustering of adverse events and investigate site-specific factors.

**Diagram 5.** Path showing how to identify study sites reporting adverse events for a particular drug product through clinical study relationships.

```mermaid
flowchart LR
  DP[Drug Product]
  CS[Clinical Study]
  SS[Study Site]
  AE[Adverse Event]
  
  CS -->|"1. investigates at most one"| DP
  SS -->|"2. belongs to exactly one"| CS
  AE -->|"3. reported at at most one"| SS
  AE -->|"4. associated with at most one"| DP
```

| Path | Business question | Route |
|------|------------------|-------|
| Geographic Safety Signal Detection | Which study sites are reporting adverse events for a particular drug product? | Clinical Study investigates at most one Drug Product; Study Site belongs to exactly one Clinical Study; Adverse Event reported at at most one Study Site; Adverse Event associated with at most one Drug Product |

**Illustrative example (not from the ontology):**

A safety team notices an increase in adverse events for Product Y. They trace the events to study sites in a specific region. Investigation reveals that sites in that region serve an older patient population, explaining the higher event rate.

### 3.3 Product Safety Portfolio Review

**Purpose:** Evaluate the safety profile of a drug product across all clinical studies and indications to support regulatory submissions and risk management.

**Trigger:** [Inferred] A pharmaceutical sponsor prepares for a regulatory milestone or periodic safety review.

**Participants:**
- [Inferred] Safety Physician
- [Inferred] Regulatory Affairs Specialist

**Steps:**

1. [Inferred] **Safety Physician** identifies all studies for product, finding all clinical studies investigating the drug product across different phases and indications. *Entities used: Drug Product, Clinical Study.*

2. [Inferred] **Safety Physician** compiles adverse events across studies, aggregating all adverse events associated with the drug product from all clinical studies. *Entities used: Drug Product, Adverse Event, Clinical Study.*

3. [Inferred] **Safety Physician** analyzes by indication, examining whether adverse event patterns differ by indication, which may reflect disease-specific factors or different patient populations. *Entities used: Clinical Study, Indication, Adverse Event.*

4. [Inferred] **Safety Physician** analyzes by therapeutic area, using the indication hierarchy to roll up adverse events to broader therapeutic areas to identify category-level patterns. *Entities used: Indication, Adverse Event.*

5. [Inferred] **Regulatory Affairs Specialist** documents safety profile, preparing comprehensive safety documentation summarizing the product's risk profile for regulatory submissions. *Entities used: Drug Product, Adverse Event, Clinical Study, Indication.*

**Outcome:** A comprehensive safety assessment is completed, identifying key risks and informing product labeling and risk management strategies.

**Rules:**
- A clinical study investigates at most one drug product, establishing clear product attribution for each trial.
- A clinical study targets at most one medical indication, defining the primary disease or condition under investigation.
- A specific indication has at most one parent indication, creating a single-parent hierarchical structure for disease classification.

**Diagram 6.** Product Safety Portfolio Review process showing how pharmaceutical sponsors compile and analyze adverse events across all clinical studies to support regulatory submissions and risk management.

```mermaid
flowchart TB
  classDef inferred fill:#fff7e6,stroke:#d48806,stroke-dasharray: 5 5
  
  Start((" ")) --> A1
  
  subgraph L1["Safety Physician (inferred)"]
    A1["Identify all studies for product"]:::inferred
    A2["Compile adverse events across studies"]:::inferred
    A3["Analyze by indication"]:::inferred
    A4["Analyze by therapeutic area"]:::inferred
  end
  
  subgraph L2["Regulatory Affairs Specialist (inferred)"]
    B1["Document safety profile"]:::inferred
  end
  
  A1 --> A2
  A2 --> A3
  A3 --> A4
  A4 --> B1
  B1 --> End1(((" ")))
```

**Path: Sponsor Safety Portfolio**

This path connects a sponsor's portfolio of clinical studies to the drug products under investigation and all adverse events reported across those trials. It enables pharmaceutical companies to monitor safety signals across their entire development pipeline.

**Diagram 7.** Path showing how to compile the complete safety profile across all products and studies for a pharmaceutical sponsor.

```mermaid
flowchart LR
  CS[Clinical Study]
  DP[Drug Product]
  AE[Adverse Event]
  
  CS -->|"1. investigates at most one"| DP
  CS -->|"2. has many"| AE
  AE -->|"3. associated with at most one"| DP
```

| Path | Business question | Route |
|------|------------------|-------|
| Sponsor Safety Portfolio | What is the complete safety profile across all products and studies for a pharmaceutical sponsor? | Clinical Study investigates at most one Drug Product; Clinical Study has many Adverse Events; Adverse Event associated with at most one Drug Product |

**Path: Indication Hierarchy Safety Analysis**

This path enables aggregation of adverse events from clinical studies targeting specific medical conditions up through the indication hierarchy to broader disease categories. It supports therapeutic area safety analysis.

**Diagram 8.** Path showing how adverse events roll up from specific conditions to broader disease categories through the indication hierarchy.

```mermaid
flowchart LR
  CS[Clinical Study]
  IND1[Indication]
  IND2[Indication]
  AE[Adverse Event]
  
  CS -->|"1. targets at most one"| IND1
  IND1 -->|"2. has parent at most one"| IND2
  CS -->|"3. has many"| AE
```

| Path | Business question | Route |
|------|------------------|-------|
| Indication Hierarchy Safety Analysis | How do adverse events roll up from specific conditions to broader disease categories? | Clinical Study targets at most one Indication; Indication has parent at most one Indication; Clinical Study has many Adverse Events |

**Path: Site Performance and Safety Reporting**

This path connects study sites to the adverse events they report within the context of the clinical studies they conduct. It enables clinical operations teams to monitor site-level safety reporting patterns.

**Diagram 9.** Path showing how to monitor adverse event reporting patterns by study site within the context of clinical studies.

```mermaid
flowchart LR
  SS[Study Site]
  CS[Clinical Study]
  AE[Adverse Event]
  
  SS -->|"1. belongs to exactly one"| CS
  AE -->|"2. reported at at most one"| SS
  AE -->|"3. belongs to exactly one"| CS
```

| Path | Business question | Route |
|------|------------------|-------|
| Site Performance and Safety Reporting | How many adverse events is each study site reporting relative to their enrollment? | Study Site belongs to exactly one Clinical Study; Adverse Event reported at at most one Study Site; Adverse Event belongs to exactly one Clinical Study |

**Path: Product Development Timeline and Safety**

This path links drug products to their clinical studies and the adverse events observed in those trials. By analyzing adverse events across studies of different phases, pharmaceutical companies can track how the safety profile evolves.

**Diagram 10.** Path showing how the adverse event profile evolves as a drug product progresses through clinical development phases.

```mermaid
flowchart LR
  DP[Drug Product]
  CS[Clinical Study]
  AE[Adverse Event]
  
  CS -->|"1. investigates at most one"| DP
  CS -->|"2. has many"| AE
```

| Path | Business question | Route |
|------|------------------|-------|
| Product Development Timeline and Safety | How does the adverse event profile evolve as a drug product progresses through clinical development phases? | Clinical Study investigates at most one Drug Product; Clinical Study has many Adverse Events |

**Illustrative example (not from the ontology):**

A pharmaceutical company prepares a regulatory submission for Product Z. They compile all adverse events from Phase 1, Phase 2, and Phase 3 studies. They analyze events by the three indications tested and roll up the analysis to the broader therapeutic area to identify any category-level concerns.

## 4. Business Entities

### 4.1 Adverse Event

**What it is:** A safety event experienced by a study participant during a clinical trial.

**Why it matters:** Tracking adverse events is essential for patient safety, regulatory compliance, and understanding the risk profile of drug products under investigation.

**What it connects to:**
- Belongs to exactly one Clinical Study, establishing the study context for every safety event
- Reported at at most one Study Site, linking the event to its geographic location and investigator context
- Associated with at most one Drug Product, enabling product-level safety analysis

**Which processes use it:**
- Adverse Event Reporting and Triage
- Clinical Study Safety Monitoring
- Product Safety Portfolio Review

**Diagram 11.** Neighbourhood graph showing all entities directly connected to Adverse Event, including the clinical study context, reporting site, and associated drug product.

```mermaid
flowchart LR
  AE[Adverse Event]
  CS[Clinical Study]
  SS[Study Site]
  DP[Drug Product]
  
  AE -->|"belongs to exactly one"| CS
  AE -->|"reported at at most one"| SS
  AE -->|"associated with at most one"| DP
```

### 4.2 Clinical Study

**What it is:** A distinct clinical trial testing a drug product for a medical indication.

**Why it matters:** Clinical studies are the primary mechanism for evaluating drug safety and efficacy, and they represent significant investment and strategic portfolio decisions for pharmaceutical sponsors.

**What it connects to:**
- Investigates at most one Drug Product, establishing clear product attribution for each trial
- Targets at most one Indication, defining the primary disease or condition under investigation
- Has many Study Sites, representing the physical locations conducting the trial
- Has many Adverse Events, capturing all safety events reported during the trial

**Which processes use it:**
- Adverse Event Reporting and Triage
- Clinical Study Safety Monitoring
- Product Safety Portfolio Review

**Diagram 12.** Neighbourhood graph showing all entities directly connected to Clinical Study, including the drug product under investigation, target indication, study sites, and adverse events.

```mermaid
flowchart LR
  CS[Clinical Study]
  DP[Drug Product]
  IND[Indication]
  SS[Study Site]
  AE[Adverse Event]
  
  CS -->|"investigates at most one"| DP
  CS -->|"targets at most one"| IND
  SS -->|"belongs to exactly one"| CS
  CS -->|"has many"| AE
```

### 4.3 Drug Product

**What it is:** A pharmaceutical product with brand name, generic name, therapeutic classification, and regulatory approval information.

**Why it matters:** Drug products are the commercial and scientific assets being developed, and their safety and efficacy profiles determine market success and patient outcomes.

**What it connects to:**
- Investigated by many Clinical Studies across different phases and sponsors
- Associated with many Adverse Events reported across trials

**Which processes use it:**
- Adverse Event Reporting and Triage
- Clinical Study Safety Monitoring
- Product Safety Portfolio Review

**Diagram 13.** Neighbourhood graph showing all entities directly connected to Drug Product, including clinical studies investigating the product and adverse events associated with it.

```mermaid
flowchart LR
  DP[Drug Product]
  CS[Clinical Study]
  AE[Adverse Event]
  
  CS -->|"investigates at most one"| DP
  AE -->|"associated with at most one"| DP
```

### 4.4 Indication

**What it is:** A disease or medical condition targeted by clinical studies and treated by drug products.

**Why it matters:** Indications define the therapeutic markets, patient populations, and clinical development strategies for pharmaceutical portfolios.

**What it connects to:**
- Targeted by many Clinical Studies across different sponsors and phases
- Has parent at most one Indication, forming a hierarchical structure for roll-up analysis from specific conditions to broader disease categories

**Which processes use it:**
- Clinical Study Safety Monitoring
- Product Safety Portfolio Review

**Diagram 14.** Neighbourhood graph showing all entities directly connected to Indication, including clinical studies targeting the indication and the hierarchical parent-child relationships.

```mermaid
flowchart LR
  IND[Indication]
  CS[Clinical Study]
  IND2[Indication]
  
  CS -->|"targets at most one"| IND
  IND -->|"has parent at most one"| IND2
```

### 4.5 Study Site

**What it is:** A physical location such as a hospital, clinic, or research center that conducts a clinical study.

**Why it matters:** Study sites are responsible for enrolling participants, administering treatments, and reporting adverse events, making them critical operational partners in clinical research.

**What it connects to:**
- Belongs to exactly one Clinical Study, establishing the study context for each physical location
- Reports many Adverse Events from its location

**Which processes use it:**
- Adverse Event Reporting and Triage
- Clinical Study Safety Monitoring

**Diagram 15.** Neighbourhood graph showing all entities directly connected to Study Site, including the clinical study it belongs to and adverse events reported from that location.

```mermaid
flowchart LR
  SS[Study Site]
  CS[Clinical Study]
  AE[Adverse Event]
  
  SS -->|"belongs to exactly one"| CS
  AE -->|"reported at at most one"| SS
```

## 5. How It All Fits Together

Start with a **Drug Product**. It is investigated by many **Clinical Studies** across different phases and sponsors. Each clinical study targets at most one **Indication**, defining the disease or condition under investigation. An indication has at most one parent indication, creating a hierarchy from specific conditions to broader disease categories.

A clinical study is conducted at many **Study Sites**—hospitals, clinics, or research centers—located around the world. Each study site belongs to exactly one clinical study, establishing the study context for each physical location.

During a trial, participants may experience **Adverse Events**. Each adverse event belongs to exactly one clinical study, establishing the study context for every safety event. An adverse event is reported at at most one study site, linking the event to its geographic location and investigator context. An adverse event is associated with at most one drug product, enabling product-level safety analysis.

By following these connections, pharmaceutical companies can analyze adverse events by product, by indication, by therapeutic area, by study phase, and by geographic location. They can detect safety signals, monitor site performance, compile comprehensive safety profiles for regulatory submissions, and track how safety profiles evolve as products progress through clinical development.

## 6. Business Rules and Policies

**Study Context and Attribution**

1. An adverse event belongs to exactly one clinical study, establishing the study context for every safety event. *Why it matters:* This ensures that every adverse event can be analyzed in the context of the study phase, sponsor, and indication.

2. A study site belongs to exactly one clinical study, establishing the study context for each physical location. *Why it matters:* This enables site-level enrollment and safety reporting analysis within the correct study context.

3. A clinical study investigates at most one drug product, establishing clear product attribution for each trial. *Why it matters:* This supports product-level portfolio analysis and ensures that study results can be attributed to the correct pharmaceutical product.

4. A clinical study targets at most one medical indication, defining the primary disease or condition under investigation. *Why it matters:* This enables indication-level portfolio analysis and ensures that study results can be interpreted in the context of the target patient population.

**Safety Event Reporting**

5. An adverse event is reported by at most one study site, allowing for events where the reporting site is not identified. *Why it matters:* This supports geographic safety analysis while accommodating cases where the reporting site is unknown or not captured.

6. An adverse event is associated with at most one drug product, allowing for events where the product is not identified. *Why it matters:* This enables product-level safety analysis while accommodating cases where product attribution is uncertain or not applicable.

**Disease Classification**

7. A specific indication has at most one parent indication, creating a single-parent hierarchical structure for disease classification. *Why it matters:* This enables roll-up analysis from specific conditions to broader therapeutic areas, supporting portfolio analysis at multiple levels of granularity.

## 7. Business Glossary

**Adverse Event:** A safety event experienced by a study participant during a clinical trial, capturing event term, severity, seriousness, causality, and outcome for regulatory safety surveillance and signal detection.

**ATC Code:** WHO Anatomical Therapeutic Chemical classification code that classifies drugs according to the organ or system on which they act and their therapeutic, pharmacological, and chemical properties.

**Brand Name:** Commercial or trade name of a drug product used for product identification and commercial purposes.

**Causality:** Assessed relationship of an adverse event to the drug product, with values such as Related, Probably Related, Possibly Related, Unlikely Related, and Unrelated.

**Clinical Study:** A distinct clinical trial encompassing study phase, status, sponsor, enrollment targets, and timeline for portfolio analysis and study monitoring.

**Condition Name:** Standard name of the disease or medical condition represented by an indication.

**Country Code:** ISO 3166-1 alpha-2 country code for study site location used for country-level geographic analysis.

**Dosage Form:** Physical form of a drug product such as Tablet, Capsule, Injection, Solution, Cream, and Inhaler.

**Drug Product:** A distinct pharmaceutical product with brand name, generic name, therapeutic classification, dosage form, strength, manufacturer, and regulatory approval information for product-level safety and portfolio analysis.

**Event Term:** Descriptive term for an adverse event, typically a MedDRA preferred term, enabling consistent adverse event classification and analysis.

**Generic Name:** International non-proprietary name representing the active pharmaceutical ingredient of a drug product.

**ICD-10 Code:** International Classification of Diseases, 10th Revision classification code for a medical condition used for disease classification and medical coding.

**Indication:** A disease or medical condition with ICD-10 classification and therapeutic area grouping, supporting hierarchical parent-child relationships for roll-up analysis across disease categories.

**Investigator Name:** Full name of the principal investigator at a study site who is the lead researcher responsible for the study at that location.

**Manufacturer:** Company that manufactures or markets a drug product.

**MedDRA:** Medical Dictionary for Regulatory Activities providing standardized medical terminology for adverse event classification.

**Onset Date:** Date when an adverse event started, used as the primary date for temporal analysis of adverse event occurrence.

**Outcome:** Result of an adverse event with values including Recovered, Recovering, Not Recovered, Ongoing, Fatal, and Unknown.

**Phase:** Clinical trial phase indicating the stage of drug development, with values including Phase 1, Phase 2, Phase 3, and Phase 4.

**Resolution Date:** Date when an adverse event resolved, used together with onset date to understand event duration.

**Seriousness:** Whether an adverse event meets regulatory serious criteria such as hospitalization, life-threatening condition, disability, congenital anomaly, or death.

**Severity:** Intensity of an adverse event with values including Mild, Moderate, and Severe.

**Site Status:** Operational status of a study site with values such as Active, Closed, On Hold, and Suspended.

**Sponsor:** Organization funding or responsible for a clinical study, typically a pharmaceutical company, academic institution, or government agency.

**Status:** Lifecycle status of a clinical study with values including Recruiting, Active, Completed, Terminated, Suspended, and Withdrawn.

**Strength:** Dose strength of a drug product typically expressed in units such as mg, mcg, or percentage.

**Study Site:** A physical location such as a hospital, clinic, or research center conducting a specific clinical study, with geographic and enrollment information for site-level analysis.

**Therapeutic Area:** Medical specialty grouping for indications or therapeutic category for drug products, with values including Cardiovascular, Oncology, Neurology, Endocrinology, Infectious Disease, and Immunology.

## 8. Open Questions for Business Review

**Process Triggers and Initiation (Applies to: Adverse Event Reporting and Triage, Clinical Study Safety Monitoring, Product Safety Portfolio Review)**

1. What event or condition triggers the start of the Adverse Event Reporting and Triage process? Does it begin when the study site first observes the event, when the participant reports symptoms, or at another point? *Owner: Clinical Operations Lead*

2. What event or condition triggers the start of Clinical Study Safety Monitoring? Is it when the study reaches a certain enrollment threshold, at regular calendar intervals, or triggered by specific safety events? *Owner: Safety Surveillance Lead*

3. What event or condition triggers the Product Safety Portfolio Review process? Is it tied to regulatory milestones, periodic review cycles, or ad-hoc requests? *Owner: Regulatory Affairs Director*

**Roles and Responsibilities (Applies to: All three processes)**

4. Are the Study Site Investigator, Data Manager, Safety Physician, Medical Monitor, and Regulatory Affairs Specialist roles accurately named and assigned to the correct steps in each process? Should any steps be performed by different roles? *Owner: Clinical Operations Lead*

5. Does the Safety Physician role perform both severity assessment and causality determination in practice, or are these responsibilities split across different roles? *Owner: Safety Surveillance Lead*

**Decision Criteria (Applies to: Adverse Event Reporting and Triage, Clinical Study Safety Monitoring)**

6. What specific criteria determine whether an adverse event is classified as "serious" in step 5 of Adverse Event Reporting and Triage? Does this follow regulatory definitions (hospitalization, life-threatening, disability, congenital anomaly, death) or include additional company-specific criteria? *Owner: Safety Physician*

7. What specific criteria or thresholds determine whether there is a "potential safety signal" in step 2 of Clinical Study Safety Monitoring? Is this based on event frequency, severity patterns, statistical thresholds, or clinical judgment? *Owner: Safety Surveillance Lead*

**Missing Entities and Relationships**

8. Should the model include a Participant entity to track patient-level information such as demographics, enrollment date, and treatment assignment? This would enable per-patient event rate calculations and patient-level safety analysis. *Owner: Clinical Data Manager*

9. Should the model capture treatment assignment information (investigational product, placebo, active comparator) to enable comparative safety analysis between treatment arms within a study? *Owner: Biostatistics Lead*

10. Should the model include regulatory reporting timelines and submission dates to track compliance with expedited reporting requirements for serious adverse events? *Owner: Regulatory Affairs Specialist*

**Process Completeness**

11. Does the Clinical Study Safety Monitoring process require additional steps for communicating safety findings to study sites, ethics committees, or data safety monitoring boards? *Owner: Medical Monitor*

12. Does the Product Safety Portfolio Review process require additional steps for risk-benefit assessment, safety labeling updates, or risk management plan revisions? *Owner: Regulatory Affairs Director*

**Entity Relationships**

13. Can an adverse event be associated with multiple drug products in combination therapy studies, or does the "at most one" relationship accurately reflect business practice? *Owner: Safety Physician*

14. Can a clinical study investigate multiple drug products in combination or comparison studies, or does the "at most one" relationship accurately reflect the scope of studies in the portfolio? *Owner: Clinical Development Lead*

**Site and Geographic Analysis**

15. Should the model capture site activation dates, first enrollment dates, and site closure dates to enable site lifecycle analysis and enrollment performance tracking over time? *Owner: Clinical Operations Lead*

## 9. Review Checklist

**Adverse Event Reporting and Triage Process**

1. Confirm that the six steps accurately reflect the sequence of activities from initial event reporting through expedited reporting flagging, and identify any missing steps.
2. Verify that the Study Site Investigator, Data Manager, and Safety Physician roles are correctly assigned to each step, and confirm whether additional roles participate.
3. Confirm the decision criteria for determining whether an adverse event is classified as serious, and verify that this aligns with regulatory definitions.
4. Verify that the process outcome—documented event with seriousness and causality assessment—matches the intended business result.
5. Confirm that the relationships "belongs to exactly one Clinical Study," "reported at at most one Study Site," and "associated with at most one Drug Product" accurately reflect how adverse events are linked to other entities.

**Clinical Study Safety Monitoring Process**

6. Confirm that the six steps accurately reflect the continuous monitoring cycle from event review through reporting determination, and identify any missing steps.
7. Verify that the Safety Physician, Medical Monitor, and Regulatory Affairs Specialist roles are correctly assigned to each step, and confirm whether additional roles participate.
8. Confirm the decision criteria for identifying a potential safety signal, and verify that this reflects actual clinical judgment or statistical thresholds used in practice.
9. Verify that the process outcome—safety signals detected, investigated, and communicated—matches the intended business result.
10. Confirm that the relationships "investigates at most one Drug Product," "targets at most one Indication," and "belongs to exactly one Clinical Study" accurately reflect study design and site assignment.

**Product Safety Portfolio Review Process**

11. Confirm that the five steps accurately reflect the portfolio review sequence from study identification through safety documentation, and identify any missing steps.
12. Verify that the Safety Physician and Regulatory Affairs Specialist roles are correctly assigned to each step, and confirm whether additional roles participate.
13. Verify that the process outcome—comprehensive safety assessment with risk identification—matches the intended business result.
14. Confirm that the indication hierarchy relationship "has parent at most one Indication" accurately reflects how disease categories are structured for roll-up analysis.

**Product Safety Profile by Indication Path**

15. Confirm that the path from Drug Product through Clinical Study to Indication and Adverse Event accurately reflects how safety analysis is performed for specific therapeutic uses.
16. Verify that the business question "What adverse events are associated with a drug product when used for a specific indication?" matches a real analytical need.

**Geographic Safety Signal Detection Path**

17. Confirm that the path from Drug Product through Clinical Study and Study Site to Adverse Event accurately reflects how geographic safety analysis is performed.
18. Verify that the business question "Which study sites are reporting adverse events for a particular drug product?" matches a real operational or safety surveillance need.

**Sponsor Safety Portfolio Path**

19. Confirm that the path from Clinical Study through Drug Product to Adverse Event accurately reflects how sponsors compile safety profiles across their development pipeline.
20. Verify that the business question "What is the complete safety profile across all products and studies?" matches a real portfolio management or regulatory need.

**Indication Hierarchy Safety Analysis Path**

21. Confirm that the path from Clinical Study through Indication hierarchy to Adverse Event accurately reflects how therapeutic area roll-up analysis is performed.
22. Verify that the business question "How do adverse events roll up from specific conditions to broader disease categories?" matches a real analytical need.

**Site Performance and Safety Reporting Path**

23. Confirm that the path from Study Site through Clinical Study to Adverse Event accurately reflects how site-level performance monitoring is performed.
24. Verify that the business question "How many adverse events is each study site reporting relative to their enrollment?" matches a real operational monitoring need.

**Product Development Timeline and Safety Path**

25. Confirm that the path from Drug Product through Clinical Study to Adverse Event accurately reflects how safety profiles are tracked across development phases.
26. Verify that the business question "How does the adverse event profile evolve as a drug product progresses through clinical development phases?" matches a real product development need.

**Adverse Event Entity**

27. Confirm that the relationships "belongs to exactly one Clinical Study," "reported at at most one Study Site," and "associated with at most one Drug Product" accurately reflect how adverse events are linked in practice.
28. Verify that the three processes using Adverse Event—Adverse Event Reporting and Triage, Clinical Study Safety Monitoring, and Product Safety Portfolio Review—represent the complete set of processes that create or use adverse events.

**Clinical Study Entity**

29. Confirm that the relationships "investigates at most one Drug Product" and "targets at most one Indication" accurately reflect study design constraints, particularly for combination therapy or multi-indication studies.
30. Verify that the three processes using Clinical Study accurately represent how studies are used across reporting, monitoring, and portfolio review activities.

**Drug Product Entity**

31. Confirm that the relationships "investigated by many Clinical Studies" and "associated with many Adverse Events" accurately reflect how products are tested and monitored for safety.
32. Verify that the three processes using Drug Product accurately represent how products are tracked across reporting, monitoring, and portfolio review activities.

**Indication Entity**

33. Confirm that the relationship "has parent at most one Indication" accurately reflects the disease classification hierarchy used for therapeutic area analysis.
34. Verify that the two processes using Indication—Clinical Study Safety Monitoring and Product Safety Portfolio Review—represent the complete set of processes that use indication information.

**Study Site Entity**

35. Confirm that the relationships "belongs to exactly one Clinical Study" and "reports many Adverse Events" accurately reflect site assignment and reporting responsibilities.
36. Verify that the two processes using Study Site—Adverse Event Reporting and Triage and Clinical Study Safety Monitoring—represent the complete set of processes that use site information.