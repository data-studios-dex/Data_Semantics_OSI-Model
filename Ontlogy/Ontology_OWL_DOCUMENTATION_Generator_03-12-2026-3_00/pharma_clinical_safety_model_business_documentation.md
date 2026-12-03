# Pharma Clinical Safety Model Business Documentation

## 1. Purpose and Scope

This document describes the business operations for pharmaceutical clinical trial management and safety surveillance. It covers how the organization conducts clinical studies to test drug products, enrolls participants at study sites worldwide, monitors adverse events, and analyzes safety data to support regulatory compliance and drug development decisions. The scope includes three core processes: adverse event reporting and classification, clinical study setup and site activation, and product safety signal detection. It also describes five business entities and their relationships: Adverse Event, Clinical Study, Drug Product, Indication, and Study Site.

## 2. Business Overview

This business operates in pharmaceutical clinical trial management and safety surveillance. The organization conducts clinical studies to test drug products for specific medical indications, enrolling participants at study sites worldwide. Throughout these trials, adverse events are monitored and reported to assess drug safety, support regulatory compliance, and detect safety signals. The business supports portfolio analysis across studies, products, therapeutic areas, and geographic locations to inform drug development decisions and post-marketing surveillance.

### Diagram 1: Overview Knowledge Graph

**Caption:** This graph shows the five core business entities and their primary relationships in the pharmaceutical clinical trial and safety surveillance domain.

```mermaid
graph LR
  DrugProduct["Drug Product"]
  ClinicalStudy["Clinical Study"]
  AdverseEvent["Adverse Event"]
  StudySite["Study Site"]
  Indication["Indication"]
  
  DrugProduct -->|"has clinical study<br/>many"| ClinicalStudy
  DrugProduct -->|"has adverse event<br/>many"| AdverseEvent
  ClinicalStudy -->|"investigates<br/>at most one"| DrugProduct
  ClinicalStudy -->|"targets<br/>at most one"| Indication
  ClinicalStudy -->|"has adverse event<br/>many"| AdverseEvent
  ClinicalStudy -->|"has study site<br/>many"| StudySite
  AdverseEvent -->|"belongs to<br/>exactly one"| ClinicalStudy
  AdverseEvent -->|"reported at<br/>at most one"| StudySite
  AdverseEvent -->|"associated with<br/>at most one"| DrugProduct
  StudySite -->|"belongs to<br/>exactly one"| ClinicalStudy
  StudySite -->|"has adverse event<br/>many"| AdverseEvent
  Indication -->|"has clinical study<br/>many"| ClinicalStudy
  Indication -->|"has parent<br/>at most one"| Indication
  Indication -->|"has child<br/>many"| Indication
```

### Legend

**Solid border** = Supported by the ontology  
**Dashed orange border** = [Inferred], needs confirmation

## 3. Business Processes

### 3.1 Adverse Event Reporting and Classification

**Purpose:** Capture and classify adverse events from study sites to maintain regulatory compliance and enable safety surveillance.

**Trigger:** [Inferred] A study participant experiences an adverse event during a clinical trial.

**Participants:**
- [Inferred] Study Site Investigator
- [Inferred] Safety Data Manager
- [Inferred] Medical Reviewer

**Steps:**
1. [Inferred] Study Site Investigator documents the adverse event occurrence, recording event term, onset date, and initial severity assessment. *Uses: Adverse Event, Study Site*
2. [Inferred] Study Site Investigator reports the adverse event to the study sponsor, identifying the study and participant. *Uses: Adverse Event, Clinical Study*
3. [Inferred] Safety Data Manager receives the adverse event report and creates an adverse event record in the safety database. *Uses: Adverse Event*
4. [Inferred] Safety Data Manager links the adverse event to the clinical study, study site, and drug product. *Uses: Adverse Event, Clinical Study, Study Site, Drug Product*
5. [Inferred] Medical Reviewer assesses the adverse event for seriousness based on regulatory criteria. *Uses: Adverse Event*
6. [Inferred] Medical Reviewer evaluates the causality relationship between the adverse event and the drug product. *Uses: Adverse Event, Drug Product*
7. [Inferred] Safety Data Manager records the outcome of the adverse event when resolution information becomes available. *Uses: Adverse Event*

**Outcome:** [Inferred] An adverse event record is created, linked to the study, site, and product, and classified for severity, seriousness, and causality.

**Rules:**
- An adverse event must belong to exactly one clinical study.
- An adverse event is reported by at most one study site.
- An adverse event is associated with at most one drug product.

### Diagram 2: Adverse Event Reporting and Classification Process

**Caption:** This swimlane diagram shows the process for capturing and classifying adverse events from study sites, linking them to studies, sites, and products for regulatory compliance and safety surveillance.

```mermaid
flowchart TB
  classDef inferred fill:#fff7e6,stroke:#d48806,stroke-dasharray: 5 5
  
  Start((" ")) --> A1
  
  subgraph L1["Study Site Investigator [Inferred]"]
    A1["1. Document the adverse<br/>event occurrence"]:::inferred
    A2["2. Report the adverse event<br/>to the study sponsor"]:::inferred
  end
  
  subgraph L2["Safety Data Manager [Inferred]"]
    B1["3. Receive the adverse<br/>event report"]:::inferred
    B2["4. Create an adverse event<br/>record in the safety database"]:::inferred
    B3["5. Link the adverse event to<br/>the clinical study, study site,<br/>and drug product"]:::inferred
    B4["9. Record the outcome of<br/>the adverse event"]:::inferred
  end
  
  subgraph L3["Medical Reviewer [Inferred]"]
    C1["6. Assess the adverse event<br/>for seriousness"]:::inferred
    C2["8. Evaluate the causality<br/>relationship"]:::inferred
  end
  
  A1 --> A2
  A2 --> B1
  B1 --> B2
  B2 --> B3
  B3 --> C1
  C1 --> D{"Serious event?<br/>[Inferred]"}:::inferred
  D -->|"Yes"| E["Proceed to expedited<br/>regulatory reporting<br/>[Inferred]"]:::inferred
  D -->|"No"| F["Proceed to routine<br/>monitoring<br/>[Inferred]"]:::inferred
  E --> C2
  F --> C2
  C2 --> B4
  B4 --> Fin(((" ")))
```

**Path Coverage for Adverse Event Reporting and Classification:**

This process uses the following paths:

### Diagram 3: Path - Adverse Event to Study Context

**Caption:** This path connects an adverse event to its clinical study context, enabling phase, sponsor, and indication analysis.

```mermaid
flowchart LR
  AdverseEvent["Adverse Event"]
  ClinicalStudy["Clinical Study"]
  
  AdverseEvent -->|"1. belongs to"| ClinicalStudy
```

| Path | Business question | Route | Basis |
|------|-------------------|-------|-------|
| Adverse Event to Study Context | Which clinical study does this adverse event belong to? | Adverse Event → belongs to → Clinical Study | Ontology |

### Diagram 4: Path - Adverse Event to Study Site

**Caption:** This path connects an adverse event to the study site that reported it, enabling geographic and investigator context analysis.

```mermaid
flowchart LR
  AdverseEvent["Adverse Event"]
  StudySite["Study Site"]
  
  AdverseEvent -->|"1. reported at"| StudySite
```

| Path | Business question | Route | Basis |
|------|-------------------|-------|-------|
| Adverse Event to Study Site | Which study site reported this adverse event? | Adverse Event → reported at → Study Site | Ontology |

### Diagram 5: Path - Adverse Event to Drug Product

**Caption:** This path connects an adverse event to the drug product it is associated with, enabling product-level safety analysis.

```mermaid
flowchart LR
  AdverseEvent["Adverse Event"]
  DrugProduct["Drug Product"]
  
  AdverseEvent -->|"1. associated with"| DrugProduct
```

| Path | Business question | Route | Basis |
|------|-------------------|-------|-------|
| Adverse Event to Drug Product | Which drug product is this adverse event associated with? | Adverse Event → associated with → Drug Product | Ontology |

**Illustrative example (not from the ontology):**

A participant in Study NCT001 at Boston General Hospital experiences nausea after taking Drug A. The site investigator documents the event as mild severity and reports it to the sponsor. The safety data manager creates an adverse event record, links it to Study NCT001, Boston General Hospital, and Drug A. The medical reviewer assesses the event as non-serious and evaluates the causality as probably related to Drug A. The safety data manager records the outcome as recovered after two days.

---

### 3.2 Clinical Study Setup and Site Activation

**Purpose:** Establish a clinical study and activate study sites to begin participant enrollment and data collection.

**Trigger:** [Inferred] A drug product is ready for clinical testing in a specific indication.

**Participants:**
- [Inferred] Clinical Operations Manager
- [Inferred] Site Manager

**Steps:**
1. [Inferred] Clinical Operations Manager creates a clinical study record, identifying the drug product under investigation and the target indication. *Uses: Clinical Study, Drug Product, Indication*
2. [Inferred] Clinical Operations Manager defines study parameters including phase, planned enrollment, and timeline. *Uses: Clinical Study*
3. [Inferred] Site Manager identifies and contracts with study sites in target geographic locations. *Uses: Study Site*
4. [Inferred] Site Manager creates study site records, linking each site to the clinical study and recording investigator information. *Uses: Study Site, Clinical Study*
5. [Inferred] Site Manager activates study sites to begin enrollment. *Uses: Study Site*

**Outcome:** [Inferred] A clinical study is registered with activated study sites ready to enroll participants.

**Rules:**
- A clinical study investigates at most one drug product.
- A clinical study targets at most one medical indication.
- A study site belongs to exactly one clinical study.

### Diagram 6: Clinical Study Setup and Site Activation Process

**Caption:** This swimlane diagram shows the process for establishing a clinical study and activating study sites to begin participant enrollment and data collection.

```mermaid
flowchart TB
  classDef inferred fill:#fff7e6,stroke:#d48806,stroke-dasharray: 5 5
  
  Start((" ")) --> A1
  
  subgraph L1["Clinical Operations Manager [Inferred]"]
    A1["1. Create a clinical study<br/>record, identifying the drug<br/>product and target indication"]:::inferred
    A2["2. Define study parameters<br/>including phase, planned<br/>enrollment, and timeline"]:::inferred
  end
  
  subgraph L2["Site Manager [Inferred]"]
    B1["3. Identify and contract<br/>with study sites in target<br/>geographic locations"]:::inferred
    B2["4. Create study site records,<br/>linking each site to the<br/>clinical study"]:::inferred
    B3["5. Activate study sites to<br/>begin enrollment"]:::inferred
  end
  
  A1 --> A2
  A2 --> B1
  B1 --> B2
  B2 --> B3
  B3 --> Fin(((" ")))
```

**Path Coverage for Clinical Study Setup and Site Activation:**

This process uses the following paths:

### Diagram 7: Path - Clinical Study to Drug Product

**Caption:** This path connects a clinical study to the drug product it investigates, enabling product-level portfolio analysis.

```mermaid
flowchart LR
  ClinicalStudy["Clinical Study"]
  DrugProduct["Drug Product"]
  
  ClinicalStudy -->|"1. investigates"| DrugProduct
```

| Path | Business question | Route | Basis |
|------|-------------------|-------|-------|
| Clinical Study to Drug Product | Which drug product is this clinical study investigating? | Clinical Study → investigates → Drug Product | Ontology |

### Diagram 8: Path - Clinical Study to Indication

**Caption:** This path connects a clinical study to the medical indication it targets, enabling indication-level portfolio analysis.

```mermaid
flowchart LR
  ClinicalStudy["Clinical Study"]
  Indication["Indication"]
  
  ClinicalStudy -->|"1. targets"| Indication
```

| Path | Business question | Route | Basis |
|------|-------------------|-------|-------|
| Clinical Study to Indication | Which medical indication does this clinical study target? | Clinical Study → targets → Indication | Ontology |

### Diagram 9: Path - Study Site to Clinical Study

**Caption:** This path connects a study site to the clinical study it belongs to, enabling site distribution and enrollment analysis.

```mermaid
flowchart LR
  StudySite["Study Site"]
  ClinicalStudy["Clinical Study"]
  
  StudySite -->|"1. belongs to"| ClinicalStudy
```

| Path | Business question | Route | Basis |
|------|-------------------|-------|-------|
| Study Site to Clinical Study | Which clinical study does this study site belong to? | Study Site → belongs to → Clinical Study | Ontology |

**Illustrative example (not from the ontology):**

A pharmaceutical company plans to test Drug B for Condition X. The clinical operations manager creates a Phase 2 study record, links it to Drug B and Condition X, and defines a planned enrollment of 200 participants. The site manager identifies three sites: London Hospital, Paris Clinic, and Berlin Research Center. The site manager creates site records for each location, links them to the study, records the principal investigators, and activates all three sites for enrollment.

---

### 3.3 Product Safety Signal Detection

**Purpose:** Identify potential safety signals for a drug product by analyzing adverse event patterns across studies and sites.

**Trigger:** [Inferred] Adverse event data accumulates for a drug product across multiple studies.

**Participants:**
- [Inferred] Safety Analyst
- [Inferred] Medical Safety Officer

**Steps:**
1. [Inferred] Safety Analyst retrieves all adverse events associated with the drug product across all clinical studies. *Uses: Drug Product, Adverse Event, Clinical Study*
2. [Inferred] Safety Analyst analyzes adverse event patterns by severity, seriousness, causality, and event term. *Uses: Adverse Event*
3. [Inferred] Safety Analyst examines geographic distribution of adverse events by study site location. *Uses: Adverse Event, Study Site*
4. [Inferred] Safety Analyst compares adverse event rates across different indications and therapeutic areas. *Uses: Indication, Clinical Study*
5. [Inferred] Medical Safety Officer reviews identified patterns to determine if they constitute safety signals requiring action. *Uses: Adverse Event, Drug Product*

**Outcome:** [Inferred] Safety signals are identified for further investigation or regulatory action.

**Rules:**
- A drug product can have many adverse events associated with it across studies and subjects.
- A drug product can be investigated by many clinical studies across different phases and sponsors.

### Diagram 10: Product Safety Signal Detection Process

**Caption:** This swimlane diagram shows the process for identifying potential safety signals for a drug product by analyzing adverse event patterns across studies and sites.

```mermaid
flowchart TB
  classDef inferred fill:#fff7e6,stroke:#d48806,stroke-dasharray: 5 5
  
  Start((" ")) --> A1
  
  subgraph L1["Safety Analyst [Inferred]"]
    A1["1. Retrieve all adverse events<br/>associated with the drug<br/>product across all studies"]:::inferred
    A2["2. Analyze adverse event<br/>patterns by severity,<br/>seriousness, causality,<br/>and event term"]:::inferred
    A3["3. Examine geographic<br/>distribution of adverse<br/>events by study site"]:::inferred
    A4["4. Compare adverse event<br/>rates across different<br/>indications"]:::inferred
  end
  
  subgraph L2["Medical Safety Officer [Inferred]"]
    B1["5. Review identified patterns<br/>to determine if they<br/>constitute safety signals"]:::inferred
  end
  
  A1 --> A2
  A2 --> A3
  A3 --> A4
  A4 --> B1
  B1 --> D{"Safety signal<br/>confirmed?<br/>[Inferred]"}:::inferred
  D -->|"Yes"| E["Proceed to regulatory<br/>reporting and risk<br/>mitigation<br/>[Inferred]"]:::inferred
  D -->|"No"| F["Continue routine<br/>monitoring<br/>[Inferred]"]:::inferred
  E --> Fin(((" ")))
  F --> Fin
```

**Path Coverage for Product Safety Signal Detection:**

This process uses the following paths:

### Diagram 11: Path - Product Safety Profile Across Studies

**Caption:** This path connects a pharmaceutical product to all safety events reported in any clinical trial testing that product, enabling comprehensive safety profile aggregation.

```mermaid
flowchart LR
  DrugProduct["Drug Product"]
  ClinicalStudy["Clinical Study"]
  AdverseEvent["Adverse Event"]
  
  DrugProduct -->|"1. has clinical study"| ClinicalStudy
  ClinicalStudy -->|"2. has adverse event"| AdverseEvent
```

| Path | Business question | Route | Basis |
|------|-------------------|-------|-------|
| Product Safety Profile Across Studies | What is the complete safety profile for a drug product across all clinical studies testing it? | Drug Product → has clinical study → Clinical Study → has adverse event → Adverse Event | Ontology |

### Diagram 12: Path - Geographic Safety Signal Detection

**Caption:** This path traces adverse events for a drug product back to the physical locations where they were reported, enabling geographic pattern identification.

```mermaid
flowchart LR
  DrugProduct["Drug Product"]
  AdverseEvent["Adverse Event"]
  StudySite["Study Site"]
  
  DrugProduct -->|"1. has adverse event"| AdverseEvent
  AdverseEvent -->|"2. reported at"| StudySite
```

| Path | Business question | Route | Basis |
|------|-------------------|-------|-------|
| Geographic Safety Signal Detection | Where are adverse events occurring geographically for a specific drug product? | Drug Product → has adverse event → Adverse Event → reported at → Study Site | Ontology |

### Diagram 13: Path - Indication-Level Safety Analysis

**Caption:** This path connects a disease condition to all adverse events reported in studies targeting that condition, enabling therapeutic area safety profiling.

```mermaid
flowchart LR
  Indication["Indication"]
  ClinicalStudy["Clinical Study"]
  AdverseEvent["Adverse Event"]
  
  Indication -->|"1. has clinical study"| ClinicalStudy
  ClinicalStudy -->|"2. has adverse event"| AdverseEvent
```

| Path | Business question | Route | Basis |
|------|-------------------|-------|-------|
| Indication-Level Safety Analysis | What adverse events occur in clinical trials targeting a specific medical condition? | Indication → has clinical study → Clinical Study → has adverse event → Adverse Event | Ontology |

### Diagram 14: Path - Study Site Performance and Safety

**Caption:** This path connects a study site through its clinical study and the drug product being tested to the adverse events, enabling site-level safety reporting pattern analysis.

```mermaid
flowchart LR
  StudySite["Study Site"]
  ClinicalStudy["Clinical Study"]
  DrugProduct["Drug Product"]
  AdverseEvent["Adverse Event"]
  
  StudySite -->|"1. belongs to"| ClinicalStudy
  ClinicalStudy -->|"2. investigates"| DrugProduct
  DrugProduct -->|"3. has adverse event"| AdverseEvent
```

| Path | Business question | Route | Basis |
|------|-------------------|-------|-------|
| Study Site Performance and Safety | What is the relationship between a study site's enrollment and its adverse event reporting? | Study Site → belongs to → Clinical Study → investigates → Drug Product → has adverse event → Adverse Event | Ontology |

### Diagram 15: Path - Therapeutic Area Portfolio Safety

**Caption:** This path traces from a disease indication through the studies targeting it and the products being tested to the adverse events, enabling therapeutic area portfolio analysis.

```mermaid
flowchart LR
  Indication["Indication"]
  ClinicalStudy["Clinical Study"]
  DrugProduct["Drug Product"]
  AdverseEvent["Adverse Event"]
  
  Indication -->|"1. has clinical study"| ClinicalStudy
  ClinicalStudy -->|"2. investigates"| DrugProduct
  DrugProduct -->|"3. has adverse event"| AdverseEvent
```

| Path | Business question | Route | Basis |
|------|-------------------|-------|-------|
| Therapeutic Area Portfolio Safety | What is the safety experience across all products and studies in a therapeutic area? | Indication → has clinical study → Clinical Study → investigates → Drug Product → has adverse event → Adverse Event | Ontology |

### Diagram 16: Path - Hierarchical Indication Safety Roll-up

**Caption:** This path navigates the disease hierarchy from specific conditions to broader categories and then to the adverse events, enabling roll-up safety analysis across disease hierarchies.

```mermaid
flowchart LR
  IndicationChild["Indication<br/>(specific)"]
  IndicationParent["Indication<br/>(broader)"]
  ClinicalStudy["Clinical Study"]
  AdverseEvent["Adverse Event"]
  
  IndicationChild -->|"1. has parent"| IndicationParent
  IndicationParent -->|"2. has clinical study"| ClinicalStudy
  ClinicalStudy -->|"3. has adverse event"| AdverseEvent
```

| Path | Business question | Route | Basis |
|------|-------------------|-------|-------|
| Hierarchical Indication Safety Roll-up | How do adverse events aggregate from specific disease subtypes to broader disease categories? | Indication → has parent → Indication → has clinical study → Clinical Study → has adverse event → Adverse Event | Ontology |

**Illustrative example (not from the ontology):**

A safety analyst retrieves all adverse events for Drug C across three Phase 3 studies. The analyst identifies a pattern of liver enzyme elevations classified as serious in 5% of participants. The analyst examines the geographic distribution and finds that 80% of these events were reported from sites in Asia. The analyst compares rates across indications and finds the pattern is consistent across Condition Y and Condition Z. The medical safety officer reviews the findings, confirms a safety signal, and initiates regulatory reporting and label update procedures.

---

## 4. Business Entities

### 4.1 Adverse Event

**What it is:**  
A safety event experienced by a study participant during a clinical trial, capturing the nature of the event, its severity, seriousness, relationship to the drug, and outcome.

**Why it matters:**  
Adverse events are the primary data source for drug safety assessment, regulatory reporting, and risk-benefit evaluation. They enable the organization to monitor participant safety, detect safety signals, fulfill regulatory obligations, and inform clinical and commercial decisions about drug products.

**What it connects to:**
- Belongs to exactly one Clinical Study
- Reported at at most one Study Site
- Associated with at most one Drug Product

**Which processes use it:**
- Adverse Event Reporting and Classification
- Product Safety Signal Detection

### Diagram 17: Adverse Event Neighbourhood Graph

**Caption:** This graph shows the Adverse Event entity and all entities it directly connects to, representing the safety surveillance data capture context.

```mermaid
graph LR
  AdverseEvent["Adverse Event"]
  ClinicalStudy["Clinical Study"]
  StudySite["Study Site"]
  DrugProduct["Drug Product"]
  
  AdverseEvent -->|"belongs to<br/>exactly one"| ClinicalStudy
  AdverseEvent -->|"reported at<br/>at most one"| StudySite
  AdverseEvent -->|"associated with<br/>at most one"| DrugProduct
  ClinicalStudy -->|"has adverse event<br/>many"| AdverseEvent
  StudySite -->|"has adverse event<br/>many"| AdverseEvent
  DrugProduct -->|"has adverse event<br/>many"| AdverseEvent
```

---

### 4.2 Clinical Study

**What it is:**  
A distinct clinical trial that tests a drug product for a specific medical condition, characterized by its phase of development, operational status, sponsor organization, and enrollment targets.

**Why it matters:**  
Clinical studies are the core operational units that generate safety and efficacy data to support regulatory approval and market access. They represent the primary investment vehicle for drug development and the organizational context for all safety surveillance activities.

**What it connects to:**
- Investigates at most one Drug Product
- Targets at most one Indication
- Has many Adverse Events
- Has many Study Sites

**Which processes use it:**
- Adverse Event Reporting and Classification
- Clinical Study Setup and Site Activation
- Product Safety Signal Detection

### Diagram 18: Clinical Study Neighbourhood Graph

**Caption:** This graph shows the Clinical Study entity and all entities it directly connects to, representing the core operational hub of clinical trials.

```mermaid
graph LR
  ClinicalStudy["Clinical Study"]
  DrugProduct["Drug Product"]
  Indication["Indication"]
  AdverseEvent["Adverse Event"]
  StudySite["Study Site"]
  
  ClinicalStudy -->|"investigates<br/>at most one"| DrugProduct
  ClinicalStudy -->|"targets<br/>at most one"| Indication
  ClinicalStudy -->|"has adverse event<br/>many"| AdverseEvent
  ClinicalStudy -->|"has study site<br/>many"| StudySite
  DrugProduct -->|"has clinical study<br/>many"| ClinicalStudy
  Indication -->|"has clinical study<br/>many"| ClinicalStudy
  AdverseEvent -->|"belongs to<br/>exactly one"| ClinicalStudy
  StudySite -->|"belongs to<br/>exactly one"| ClinicalStudy
```

---

### 4.3 Drug Product

**What it is:**  
A pharmaceutical product with a specific brand name, active ingredient, dosage form, and therapeutic classification, manufactured by a specific company and approved by regulatory authorities.

**Why it matters:**  
Drug products are the commercial assets under development and surveillance. All safety data must be analyzed at the product level for regulatory decision-making, label updates, risk management, and portfolio strategy. Drug products represent the organization's revenue potential and regulatory compliance obligations.

**What it connects to:**
- Has many Clinical Studies
- Has many Adverse Events

**Which processes use it:**
- Adverse Event Reporting and Classification
- Clinical Study Setup and Site Activation
- Product Safety Signal Detection

### Diagram 19: Drug Product Neighbourhood Graph

**Caption:** This graph shows the Drug Product entity and all entities it directly connects to, representing the immediate business context of pharmaceutical products.

```mermaid
graph LR
  DrugProduct["Drug Product"]
  ClinicalStudy["Clinical Study"]
  AdverseEvent["Adverse Event"]
  
  DrugProduct -->|"has clinical study<br/>many"| ClinicalStudy
  DrugProduct -->|"has adverse event<br/>many"| AdverseEvent
  ClinicalStudy -->|"investigates<br/>at most one"| DrugProduct
  AdverseEvent -->|"associated with<br/>at most one"| DrugProduct
```

---

### 4.4 Indication

**What it is:**  
A disease or medical condition classified by standardized medical coding systems and organized into therapeutic areas, with hierarchical relationships between specific conditions and broader disease categories.

**Why it matters:**  
Indications define the target patient populations and therapeutic markets for drug products. They enable portfolio strategy, competitive analysis, therapeutic area resource allocation, and disease-specific safety profiling. The hierarchical structure supports executive roll-up reporting and strategic decision-making across disease categories.

**What it connects to:**
- Has many Clinical Studies
- Has at most one parent Indication
- Has many child Indications

**Which processes use it:**
- Clinical Study Setup and Site Activation
- Product Safety Signal Detection

### Diagram 20: Indication Neighbourhood Graph

**Caption:** This graph shows the Indication entity and all entities it directly connects to, including its hierarchical self-relationship and connection to clinical studies.

```mermaid
graph LR
  Indication["Indication"]
  ClinicalStudy["Clinical Study"]
  IndicationParent["Indication<br/>(parent)"]
  IndicationChild["Indication<br/>(child)"]
  
  Indication -->|"has clinical study<br/>many"| ClinicalStudy
  Indication -->|"has parent<br/>at most one"| IndicationParent
  Indication -->|"has child<br/>many"| IndicationChild
  ClinicalStudy -->|"targets<br/>at most one"| Indication
```

---

### 4.5 Study Site

**What it is:**  
A physical location such as a hospital, clinic, or research center where a clinical study is conducted, led by a principal investigator and enrolling a specific number of participants.

**Why it matters:**  
Study sites are the operational delivery points for clinical trials. Their geographic distribution, enrollment performance, and safety reporting patterns are critical for study execution, monitoring, quality assurance, and geographic risk assessment. Site performance directly impacts study timelines and data quality.

**What it connects to:**
- Belongs to exactly one Clinical Study
- Has many Adverse Events

**Which processes use it:**
- Adverse Event Reporting and Classification
- Clinical Study Setup and Site Activation
- Product Safety Signal Detection

### Diagram 21: Study Site Neighbourhood Graph

**Caption:** This graph shows the Study Site entity and all entities it directly connects to, representing the geographic operational delivery context.

```mermaid
graph LR
  StudySite["Study Site"]
  ClinicalStudy["Clinical Study"]
  AdverseEvent["Adverse Event"]
  
  StudySite -->|"belongs to<br/>exactly one"| ClinicalStudy
  StudySite -->|"has adverse event<br/>many"| AdverseEvent
  ClinicalStudy -->|"has study site<br/>many"| StudySite
  AdverseEvent -->|"reported at<br/>at most one"| StudySite
```

---

## 5. How It All Fits Together

Start with a **Drug Product**. It has many **Clinical Studies** that test it across different phases and indications. Each Clinical Study investigates at most one Drug Product and targets at most one **Indication**. An Indication can have a parent Indication, creating a disease hierarchy that rolls up from specific conditions to broader therapeutic areas.

Each Clinical Study has many **Study Sites** where the trial is conducted. A Study Site belongs to exactly one Clinical Study and represents a physical location with a principal investigator and enrollment capacity.

As participants enroll at Study Sites, **Adverse Events** occur. Each Adverse Event belongs to exactly one Clinical Study, is reported at at most one Study Site, and is associated with at most one Drug Product. This creates a network where safety data flows from sites through studies back to products.

To build a complete safety profile, follow the Drug Product to its Clinical Studies, then to the Adverse Events reported in those studies. To detect geographic patterns, follow the Drug Product to its Adverse Events, then to the Study Sites that reported them. To analyze therapeutic area safety, follow an Indication to its Clinical Studies, then to the Adverse Events in those studies.

The hierarchical structure of Indications enables roll-up analysis: follow a specific Indication to its parent Indication, then to the Clinical Studies targeting that broader category, then to the Adverse Events in those studies. This allows executives to view safety data at different levels of granularity, from specific disease subtypes to broad therapeutic areas.

## 6. Business Rules and Policies

**Adverse Event to Clinical Study:**  
An adverse event must belong to exactly one clinical study. Every safety event is reported within the context of a single clinical trial.  
*Why it matters:* This ensures that every adverse event can be analyzed within its study context, including phase, sponsor, indication, and study design. It prevents orphaned safety data and enables accurate study-level safety reporting.

**Adverse Event to Study Site:**  
An adverse event is reported by at most one study site. A safety event may not have an identified reporting site.  
*Why it matters:* This enables geographic safety analysis and site performance monitoring while acknowledging that some events may not have site attribution. It supports identification of site-specific safety patterns and investigator reporting behavior.

**Adverse Event to Drug Product:**  
An adverse event is associated with at most one drug product. A safety event may not have an identified product.  
*Why it matters:* This enables product-level safety analysis and regulatory reporting while acknowledging that some events may not be attributable to a specific product. It supports product safety profile development and competitive safety benchmarking.

**Clinical Study to Drug Product:**  
A clinical study investigates at most one drug product. A trial focuses on testing a single pharmaceutical product.  
*Why it matters:* This ensures clear product attribution for all study data and simplifies product-level portfolio analysis. It reflects the typical clinical trial design where a single product is tested against placebo or standard of care.

**Clinical Study to Indication:**  
A clinical study targets at most one medical indication. A trial is designed to test a product for a specific disease or condition.  
*Why it matters:* This enables indication-level portfolio analysis and therapeutic area resource allocation. It reflects the regulatory requirement that each trial has a specific indication for approval purposes.

**Study Site to Clinical Study:**  
A study site belongs to exactly one clinical study. Each site record is specific to a single trial.  
*Why it matters:* This ensures that site performance metrics, enrollment data, and safety reporting patterns are accurately attributed to the correct study. It prevents confusion when the same physical location participates in multiple trials.

**Indication Hierarchy:**  
An indication has at most one parent indication. The disease hierarchy is organized as a tree structure where each specific condition can have only one broader parent category.  
*Why it matters:* This enables unambiguous roll-up reporting from specific diseases to therapeutic areas. It prevents double-counting when aggregating safety data across disease categories and supports executive portfolio views.

## 7. Business Glossary

**Adverse Event Identifier:** Unique reference for an adverse event report, serving as the primary tracking number for safety events throughout the reporting and analysis lifecycle.

**Subject Identifier:** Anonymized reference for a study participant experiencing an adverse event, used to track multiple events for the same person while protecting privacy in accordance with data protection regulations.

**Event Term:** Descriptive term for the adverse event. MedDRA (Medical Dictionary for Regulatory Activities) is a standardized medical terminology used for consistent classification of adverse events across studies and products.

**Severity:** The intensity of an adverse event, commonly classified as Mild, Moderate, or Severe, used to stratify events by impact level and inform clinical decision-making.

**Seriousness Flag:** Indicator of whether an adverse event meets regulatory serious criteria such as hospitalization, life-threatening condition, disability, congenital anomaly, or death, requiring expedited reporting to regulatory authorities.

**Onset Date:** Date when the adverse event started, used as the primary temporal reference for time-series analysis and trend detection in safety surveillance.

**Resolution Date:** Date when the adverse event resolved, used with onset date to understand event duration and analyze resolution patterns for different event types.

**Outcome:** Result of the adverse event, including categories such as Recovered, Recovering, Not Recovered, Ongoing, Fatal, and Unknown, used to assess the clinical impact and resolution of safety events.

**Causality:** Assessed relationship of the adverse event to the drug product, ranging from Related to Unrelated, used to distinguish drug-related events from background medical events and inform regulatory reporting decisions.

**Study Identifier:** Unique reference for a clinical study. NCT numbers are assigned by ClinicalTrials.gov, a public registry of clinical trials maintained by the U.S. National Library of Medicine.

**Study Title:** Official title of the clinical study providing the formal study name for reporting and reference purposes in regulatory submissions and scientific publications.

**Phase:** Clinical trial phase indicating the stage of drug development. Phase 1 studies test safety in small groups of healthy volunteers or patients. Phase 2 studies test efficacy and safety in larger groups of patients. Phase 3 studies confirm efficacy in large populations. Phase 4 studies are post-marketing surveillance studies conducted after regulatory approval.

**Status:** Lifecycle status of the clinical study, including Recruiting, Active, Completed, Terminated, Suspended, and Withdrawn, used to track study progression and operational status.

**Sponsor:** Organization funding or responsible for the clinical study, typically a pharmaceutical company, academic institution, or government agency, accountable for study conduct and regulatory compliance.

**Planned Enrollment:** Target number of participants planned for the clinical study, representing the enrollment goal for capacity planning and resource allocation.

**Brand Name:** Commercial or trade name of the drug product used for marketing and product identification in commercial and clinical contexts.

**Generic Name:** International non-proprietary name representing the active pharmaceutical ingredient, providing the standardized scientific name recognized by regulatory authorities worldwide.

**ATC Code:** WHO Anatomical Therapeutic Chemical classification code. The ATC system classifies drugs according to the organ or system on which they act and their therapeutic, pharmacological, and chemical properties, enabling international comparison and analysis.

**Dosage Form:** Physical form of the drug product, including Tablet, Capsule, Injection, Solution, Cream, and Inhaler, describing how the drug is administered to patients.

**Strength:** Dose strength of the drug product, typically expressed in units such as mg, mcg, or percentage, describing the potency or concentration of the active ingredient.

**Therapeutic Area:** Therapeutic category or medical specialty in which the drug product is used, including Cardiovascular, Oncology, Neurology, Endocrinology, Infectious Disease, and Immunology, used for portfolio segmentation and resource allocation.

**Manufacturer:** Company that manufactures or markets the drug product, responsible for product quality and regulatory compliance.

**Approval Date:** Date of first regulatory approval for the drug product. FDA approval refers to approval by the U.S. Food and Drug Administration, the regulatory authority responsible for protecting public health by ensuring the safety and efficacy of drugs in the United States.

**Condition Name:** Standard name of the disease or medical condition, providing formal medical terminology for the indication in clinical and regulatory documentation.

**ICD-10 Code:** International Classification of Diseases, 10th Revision classification code for the condition. ICD-10 is a standardized system for classifying diseases and health conditions maintained by the World Health Organization, used for medical coding and health statistics worldwide.

**Parent Indication:** Broader parent indication for hierarchical grouping, creating a structure where specific indications are grouped under broader disease categories for roll-up analysis and portfolio reporting.

**Site Name:** Name of the hospital, clinic, or research center acting as the study site, identifying the physical location where the clinical trial is conducted.

**Country Code:** ISO 3166-1 alpha-2 country code for the study site location. ISO 3166-1 alpha-2 is an international standard for two-letter country codes, used for country-level geographic analysis and international study distribution analysis.

**Investigator Name:** Full name of the principal investigator at the study site, identifying the lead researcher responsible for the study conduct, participant safety, and data quality at that location.

**Enrollment Count:** Number of participants actually enrolled at a study site, used for site-level enrollment analysis and performance tracking against planned enrollment targets.

**Site Status:** Operational status of the study site, including Active, Closed, On Hold, and Suspended, used to track site operational readiness and enrollment capacity.

## 8. Open Questions for Business Review

**Triggers and Initiating Events (applies to all three processes):**

1. **What specific event or condition triggers the start of Adverse Event Reporting and Classification?** The documentation states [Inferred] that a participant experiencing an adverse event triggers the process, but the exact notification mechanism, timing requirements, and responsible party need confirmation. *Owner: Clinical Operations Manager and Safety Data Manager*

2. **What specific event or condition triggers the start of Clinical Study Setup and Site Activation?** The documentation states [Inferred] that a drug product being ready for clinical testing triggers the process, but the approval criteria, decision authority, and readiness checklist need confirmation. *Owner: Clinical Operations Manager*

3. **What specific event or condition triggers the start of Product Safety Signal Detection?** The documentation states [Inferred] that adverse event data accumulation triggers the process, but the specific thresholds, timing intervals, and triggering criteria need confirmation. *Owner: Safety Analyst and Medical Safety Officer*

**Roles and Responsibilities (applies to all three processes):**

4. **Are the roles Study Site Investigator, Safety Data Manager, Medical Reviewer, Clinical Operations Manager, Site Manager, Safety Analyst, and Medical Safety Officer the actual job titles used in the organization?** All participant roles in the three processes are marked [Inferred] and need confirmation of actual titles, responsibilities, and organizational placement. *Owner: Clinical Operations Manager and Safety Data Manager*

**Decision Criteria:**

5. **What are the specific regulatory criteria used to assess whether an adverse event is serious in step 5 of Adverse Event Reporting and Classification?** The process includes [Inferred] decision logic about serious events requiring expedited reporting, but the exact criteria (hospitalization, life-threatening, disability, etc.) and decision authority need confirmation. *Owner: Medical Reviewer*

6. **What are the specific criteria used to determine if an identified pattern constitutes a safety signal requiring action in step 5 of Product Safety Signal Detection?** The process includes [Inferred] decision logic about safety signal confirmation, but the statistical thresholds, clinical significance criteria, and decision authority need confirmation. *Owner: Medical Safety Officer*

**Process Steps and Sequences:**

7. **Are the seven steps in Adverse Event Reporting and Classification complete and in the correct sequence?** All steps are marked [Inferred], including the parallel flow after the seriousness decision and the timing of outcome recording. *Owner: Safety Data Manager*

8. **Are the five steps in Clinical Study Setup and Site Activation complete and in the correct sequence?** All steps are marked [Inferred], including the division of responsibilities between Clinical Operations Manager and Site Manager. *Owner: Clinical Operations Manager*

9. **Are the five steps in Product Safety Signal Detection complete and in the correct sequence?** All steps are marked [Inferred], including the analysis sequence and the final review step. *Owner: Safety Analyst*

**Process Outcomes:**

10. **What is the expected outcome of Adverse Event Reporting and Classification?** The documentation states [Inferred] that an adverse event record is created, linked, and classified, but the specific deliverables, quality criteria, and downstream handoffs need confirmation. *Owner: Safety Data Manager*

11. **What is the expected outcome of Clinical Study Setup and Site Activation?** The documentation states [Inferred] that a clinical study is registered with activated sites, but the specific completion criteria, approval requirements, and readiness gates need confirmation. *Owner: Clinical Operations Manager*

12. **What is the expected outcome of Product Safety Signal Detection?** The documentation states [Inferred] that safety signals are identified for further investigation or regulatory action, but the specific deliverables, escalation procedures, and action requirements need confirmation. *Owner: Medical Safety Officer*

**High-Impact Gaps:**

13. **How are dose and exposure information captured and used in safety analysis?** The ontology does not capture actual dose administered or cumulative drug exposure, which is critical for dose-response safety analysis and exposure-adjusted adverse event rates. This prevents dose-related safety signal detection. *Owner: Safety Analyst and Medical Safety Officer*

14. **What are the regulatory reporting requirements and timelines for serious adverse events?** The ontology does not specify expedited reporting timelines, submission requirements, or regulatory obligations. This information is essential for compliance and operational workflow design. *Owner: Medical Reviewer and Medical Safety Officer*

15. **How is regulatory approval status and risk management information tracked?** The ontology does not track regulatory approval status, label warnings, risk evaluation strategies, or regulatory actions taken based on safety data. This limits visibility into regulatory risk and product lifecycle status. *Owner: Clinical Operations Manager*

## 9. Review Checklist

**Adverse Event Reporting and Classification Process:**
- [ ] Confirm the trigger: What specific event or notification starts this process?
- [ ] Validate all seven steps: Are they complete, in the correct sequence, and assigned to the right roles?
- [ ] Verify the decision criteria: What specific regulatory criteria determine if an event is serious?
- [ ] Review the participants: Are Study Site Investigator, Safety Data Manager, and Medical Reviewer the actual job titles?
- [ ] Confirm the outcome: What deliverables are produced and handed off to downstream processes?
- [ ] Validate the rules: Do the cardinality constraints (exactly one study, at most one site, at most one product) reflect actual business practice?

**Clinical Study Setup and Site Activation Process:**
- [ ] Confirm the trigger: What specific approval or decision starts this process?
- [ ] Validate all five steps: Are they complete, in the correct sequence, and assigned to the right roles?
- [ ] Review the participants: Are Clinical Operations Manager and Site Manager the actual job titles?
- [ ] Confirm the outcome: What completion criteria and approval gates apply before sites can begin enrollment?
- [ ] Validate the rules: Do the cardinality constraints (at most one product, at most one indication, exactly one study per site) reflect actual business practice?

**Product Safety Signal Detection Process:**
- [ ] Confirm the trigger: What specific thresholds or timing intervals start this process?
- [ ] Validate all five steps: Are they complete, in the correct sequence, and assigned to the right roles?
- [ ] Verify the decision criteria: What specific thresholds and clinical criteria determine if a pattern is a safety signal?
- [ ] Review the participants: Are Safety Analyst and Medical Safety Officer the actual job titles?
- [ ] Confirm the outcome: What deliverables, escalation procedures, and regulatory actions result from confirmed safety signals?

**Product Safety Profile Across Studies Path:**
- [ ] Verify the path route: Does Drug Product → has clinical study → Clinical Study → has adverse event → Adverse Event accurately represent how safety profiles are aggregated?
- [ ] Confirm the business question: Is "What is the complete safety profile for a drug product across all clinical studies testing it?" the actual analytical question?
- [ ] Validate the relationship cardinalities: Does "has clinical study many" and "has adverse event many" reflect actual data patterns?

**Geographic Safety Signal Detection Path:**
- [ ] Verify the path route: Does Drug Product → has adverse event → Adverse Event → reported at → Study Site accurately represent how geographic patterns are identified?
- [ ] Confirm the business question: Is "Where are adverse events occurring geographically for a specific drug product?" the actual analytical question?
- [ ] Validate the relationship cardinalities: Does "reported at at most one" reflect actual reporting practices?

**Indication-Level Safety Analysis Path:**
- [ ] Verify the path route: Does Indication → has clinical study → Clinical Study → has adverse event → Adverse Event accurately represent therapeutic area safety profiling?
- [ ] Confirm the business question: Is "What adverse events occur in clinical trials targeting a specific medical condition?" the actual analytical question?
- [ ] Validate the relationship cardinalities: Does "has clinical study many" and "has adverse event many" reflect actual data patterns?

**Study Site Performance and Safety Path:**
- [ ] Verify the path route: Does Study Site → belongs to → Clinical Study → investigates → Drug Product → has adverse event → Adverse Event accurately represent site-level analysis?
- [ ] Confirm the business question: Is "What is the relationship between a study site's enrollment and its adverse event reporting?" the actual analytical question?
- [ ] Validate the relationship chain: Does this four-hop path reflect how site performance is actually analyzed?

**Therapeutic Area Portfolio Safety Path:**
- [ ] Verify the path route: Does Indication → has clinical study → Clinical Study → investigates → Drug Product → has adverse event → Adverse Event accurately represent portfolio analysis?
- [ ] Confirm the business question: Is "What is the safety experience across all products and studies in a therapeutic area?" the actual analytical question?
- [ ] Validate the relationship chain: Does this three-hop path reflect how portfolio decisions are actually made?

**Hierarchical Indication Safety Roll-up Path:**
- [ ] Verify the path route: Does Indication → has parent → Indication → has clinical study → Clinical Study → has adverse event → Adverse Event accurately represent hierarchical roll-up?
- [ ] Confirm the business question: Is "How do adverse events aggregate from specific disease subtypes to broader disease categories?" the actual analytical question?
- [ ] Validate the hierarchical structure: Does "has parent at most one" reflect the actual disease hierarchy design?

**Adverse Event Entity:**
- [ ] Verify the definition: Is "A safety event experienced by a study participant" accurate and complete?
- [ ] Confirm the relationships: Does Adverse Event connect to exactly one Clinical Study, at most one Study Site, and at most one Drug Product in practice?
- [ ] Validate the usage: Is Adverse Event used in Adverse Event Reporting and Classification and Product Safety Signal Detection as described?

**Clinical Study Entity:**
- [ ] Verify the definition: Is "A distinct clinical trial that tests a drug product for a specific medical condition" accurate and complete?
- [ ] Confirm the relationships: Does Clinical Study connect to at most one Drug Product, at most one Indication, many Adverse Events, and many Study Sites in practice?
- [ ] Validate the usage: Is Clinical Study used in all three processes as described?

**Drug Product Entity:**
- [ ] Verify the definition: Is "A pharmaceutical product with a specific brand name, active ingredient, dosage form, and therapeutic classification" accurate and complete?
- [ ] Confirm the relationships: Does Drug Product connect to many Clinical Studies and many Adverse Events in practice?
- [ ] Validate the usage: Is Drug Product used in all three processes as described?

**Indication Entity:**
- [ ] Verify the definition: Is "A disease or medical condition classified by standardized medical coding systems" accurate and complete?
- [ ] Confirm the relationships: Does Indication connect to many Clinical Studies, at most one parent Indication, and many child Indications in practice?
- [ ] Validate the hierarchical structure: Does the tree structure with single parent accurately represent disease classification?
- [ ] Validate the usage: Is Indication used in Clinical Study Setup and Site Activation and Product Safety Signal Detection as described?

**Study Site Entity:**
- [ ] Verify the definition: Is "A physical location such as a hospital, clinic, or research center where a clinical study is conducted" accurate and complete?
- [ ] Confirm the relationships: Does Study Site connect to exactly one Clinical Study and many Adverse Events in practice?
- [ ] Validate the usage: Is Study Site used in all three processes as described?