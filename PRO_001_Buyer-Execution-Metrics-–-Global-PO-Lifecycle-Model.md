# **Supply Chain — Buyer Execution Metrics**

## **1.Project Overview**

A global PO execution workflow solution built for **100+ Jabil plants** to identify and manage **urgent, unexecuted purchase orders (POs) through PO lifecycle for the current week**.

## **2.Business Problem**

- Before this project, PO execution relied on manual SAP filtering and week-over-week status checks, leading to slow, inconsistent, and error-prone decisions. Delayed execution caused unnecessary purchases across 100+ plants.  
- The organization lacked a **standardized PO risk-identification framework**, making it difficult to flag urgent items or prioritize execution effectively.  
- Without an automated BI solution, plants continued to experience **material delivery delays**, **avoidable purchases**, and recurring **multi-million-dollar financial losses**.

## **3.Role & Responsibility**

- Served as the **Power BI developer**, owning UI/UX and layout design, **DAX**, **data modeling**, and **Power Query** development.  
- Led **report validation** and resolved critical **technical challenges** throughout the build.  
- Developed a **Power App** for users to log and track **non-execution reasons**, enabling better workflow visibility and governance.

## **4.Data Sources & Architecture**

### 1. Source System: SAP
- **Source**: SAP ERP (transactional and master data)
- **Extraction type**: Incremental (posting date / change date)
- **Goal**: Provide reliable, auditable source data for analytics

### 2. Data Ingestion: Talend → Amazon S3
- **Tool**: Talend
- **Process**:
  - Extract data from SAP
  - Apply minimal validation and formatting
  - Load flat files (CSV / Parquet) into **Amazon S3**
- **Design principle**:  
  - No business logic at this stage  
  - Preserve source fidelity

### 3. Landing Layer: Snowflake (Snowpipe)
- **Tool**: Snowpipe
- **Process**:
  - Automatically ingest files from S3
  - Load data into **temporary / landing tables**
- **Purpose**:
  - Raw data preservation
  - Load traceability (file name, load timestamp)
  - Reprocessing and troubleshooting

### 4. Conformed Layer: Standardized SAP Tables
- **Process**:
  - Flatten SAP structures
  - Standardize column names, data types, and keys
  - Deduplicate and filter invalid records
- **Output**:
  - Clean, reusable **conformed tables**
- **Goal**:
  - Establish a single, consistent SAP data foundation

### 5. Business Transformation Layer: SAP Analytics Schema
- **Logic applied**:
  - Business rules and calculations
  - Status mapping and derived fields
  - Snapshot and historical logic
- **Output**:
  - Dedicated **SAP analytics schema** in Snowflake
- **Reason for separation**:
  - Isolate business logic
  - Improve maintainability and reuse
  - Protect upstream layers

### 6. Reporting Views for Power BI

**6.1 13-Week Historical Summary Views**
- Weekly snapshot–based aggregations
- Optimized for trend and KPI analysis
- Reduced row volume for performance

**6.2 Current-Week Detail Views**
- Transaction-level detail
- Near–real-time visibility
- Supports drill-through and root-cause analysis

### 7. Power BI Data Consumption (Power Query)
- **Connection**: Import mode (SQL-based)
- **Power Query role**:
  - Consume Snowflake reporting views
  - Apply light shaping (rename, filter)
  - Avoid complex business logic
- **Best practice**:
  - Keep transformations in Snowflake

### 8. Power BI Data Model
- **Model type**: Star schema
- **Components**:
  - Fact tables (13-week summary, current-week detail)
  - Dimension tables (date, plant, profit center, vendor, etc.)
- **Optimizations**:
  - Minimal relationships
  - Bridge tables where required
  - Measures defined in DAX

### 9. Power BI Report Visualization
- **Report structure**:
  - KPI (base on execution urgency)
  - Executive overview (13-week trends)
  - Operational dashboards (current-week details)
  - Drill-through and filtering paths
- **Design focus**:
  - Clear KPIs
  - Consistent metric definitions
  - Actionable insights for users

### 10. One-Line Architecture Description

> SAP data is extracted via Talend to S3, auto-ingested into Snowflake using Snowpipe, standardized in a conformed layer, transformed in an analytics schema, and exposed through optimized summary and detail views for Power BI reporting.

### 11. Report Subject Divide
- **PO lifecycle**
- **Purchase Request (PR)** is the first step before creating a Purchase Order — it shows what materials or services are being requested but not yet ordered.
- **Past Due** means the PO should have been delivered already, but it’s still not received or closed.
- **Pushout PO** are orders that have been delayed to a later delivery date, usually to balance inventory or adjust to lower demand.
- **Cancel POs** are orders that are no longer needed and have been officially canceled before delivery.
- **Pull-in PO** are orders where buyers ask suppliers to deliver earlier than the original schedule.
- **E&O Reason Code** shows why certain materials became excess or obsolete, helping to identify and prevent waste.

### 12. KPI Definition Sample
**Week 1 Priority / bucket**
- **Definition:**  
Displayed together on the dashboard card but split in tables and trends.
MRP Delivery Date between (Current Date + Cancel LT)
and (Current Date + Cancel LT + 8 days)
- **Executable Cancel No Demand**  
Exception Message = 20
- **Purpose:**  
Identifies short-term or immediate cancellation actions that should be prioritized by buyers.

**Un-Executed / Result**
- **Definition:**  
Cancel actions still pending at the end of the week (**Sunday**), where:  
Exception Message = 20 or 21
AND none of the other result conditions (Received, Partial Received, Cancelled, Cancel Not Allowed, Not Needed) are met
- **Purpose:**  
Indicates cancellation requests that remain **unexecuted** or **pending buyer action**.

## **5.Technical Solution**

- Built a **global PO lifecycle model** integrating PRs, Push-outs, Pull-ins, Cancellations, E&O, and Past-Due POs into a single governed structure.  
- Implemented **bucketization logic** using MRP Delivery Date and lead time to automatically classify urgency levels.  
- Defined standardized **PO status stages**, enabling clear **end-to-end visibility** across the entire execution process.


## **6.Challenges & How You Solved Them**

- Implemented a **clickable KPI card** by leveraging newly released Power BI features, replacing the need for right-pane filters.  
- Enhanced usability by enabling **single-click KPI filtering**, significantly improving report navigation and user experience.  
- Developed supporting **DAX measures** to dynamically display the **selected KPI**, ensuring clarity and reducing user confusion.

## **7.Final Deliverables**

<img width="1326" height="1071" alt="Cancel-showcase" src="https://github.com/user-attachments/assets/a714248e-692c-4585-b2bc-299f4d7d0f4c" />
<img width="1326" height="1071" alt="PushOut-showcase" src="https://github.com/user-attachments/assets/01b1f3eb-a44e-4c5c-bc67-0e284a5e65ed" />
<img width="1326" height="1071" alt="E O-showcase" src="https://github.com/user-attachments/assets/b8a07f57-3f0a-4355-99f1-2c43f765e4ef" />

## **8.Business Impact** 

- Adopted into Jabil’s **global procurement operating model**, standardizing PO execution workflows across all sites.  
- **Improved early-risk detection by 30–40%**, reducing delays and preventing excess spending.  
- Enhanced **buyer accountability** by integrating a Power App to capture and track un-execution reasons.

## **9. Key Takeaways** 

- Learned the importance of combining **data governance**, **user-centric design**, and **cross-system integration** to deliver scalable BI solutions.  
- Established a **standardized Power BI development workflow** using embedded data sources, data-limit parameters, and workspace pipelines, improving version control and reducing errors across **DEV → STG → PRD** environments.  
- Improved usability by designing from the **user’s perspective**, incorporating practical details—data periods, refresh dates, row counts, clickable KPI cards, and built-in user guides—to increase clarity and **user adoption**.  
- Integrated **Power Apps** to capture un-execution reasons and visualized them across report pages, making the **PO execution lifecycle** significantly more **transparent** and **efficient**.

## **10. Room for Improvement**
- The report contains **six 13-week summary tables** and **six current-week detail tables**, supported by several bridge tables, resulting in a highly **complex data model**.  
- To optimize performance and simplify the model, I used the **TREATAS** DAX function to virtually relate tables, avoiding unnecessary or overly complex physical relationships.
















