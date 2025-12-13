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

**SAP data** is extracted via Talend to S3, auto-ingested into Snowflake using Snowpipe, standardized in a **conformed layer**, transformed in an **SAP analytics schema**, and exposed through optimized **summary** and **detail views** for Power BI reporting.

🔗[Data Source -> ETL -> Power BI](https://github.com/RuipingWang06/Career_Project_Portfolio_Ruiping/blob/main/PRO_001_Buyer%20Execution%20Metrics_Data%20Sources%20%26%20Architecture.md)


## **5.Technical Solution**

Designed and implemented a **global, governed PO lifecycle analytics solution** that provides end-to-end visibility across procurement execution.

- Built a **unified PO lifecycle data model** integrating PRs, push-outs, pull-ins, cancellations, E&O, and past-due POs into a single source of truth.
- Implemented **bucketization logic** based on MRP delivery dates and lead times to automatically classify PO urgency levels.
- Defined **standardized PO execution stages**, enabling consistent tracking and comparison across sites and buyers.
- Developed **13-week historical trend** and **Pareto analyses** to help managers quickly identify execution gaps and priority drivers.
- Created **PO item–level detail views linked to KPIs**, allowing users to drill from high-level metrics directly to actionable SAP execution.
- Integrated a **Power App workflow** to capture user-input reasons for unexecuted POs, enabling accountability and closed-loop follow-ups.

🔗[Power Query & Data Model & Dax](https://github.com/RuipingWang06/Career_Project_Portfolio_Ruiping/blob/main/PRO_001_Buyer%20Execution%20Metrics_Technical%20Solution.md)

## **6.Challenges & How You Solved Them**

**Challenge 1:**  
Users had to rely on the right-hand filter pane to manually apply filters in order to view corresponding detail data, resulting in a workflow that was inefficient and unintuitive.

**Solution 1:**  
Leveraged newly released **Power BI interactive features** to build **clickable KPI cards**, enabling single-click navigation to relevant detail views and eliminating reliance on right-pane filters.

**Challenge 2:**  
KPIs and detailed tables could not be displayed on a single screen, causing confusion about which KPI the detailed data was associated with.

**Solution 2:**  
Implemented a **dynamic DAX measure** to display the currently selected KPI name in the detail table title, ensuring clear context and significantly improving usability.

## **7.Report Scope & Key Concepts**

This report analyzes the end-to-end purchase order (PO) lifecycle.
Key business terms used throughout the report include:

- **Purchase Request (PR):** The initial request for materials or services before a purchase order is created.
- **Past Due PO:** Orders that should have been delivered based on the committed delivery date but remain open or unreceived.
- **Push-out PO:** Orders with delivery dates postponed to a later date, typically to balance inventory levels or respond to reduced demand.
- **Pull-in PO:** Orders where buyers request suppliers to deliver earlier than originally scheduled.
- **Canceled PO:** Orders that are no longer required and have been officially canceled prior to delivery.
- **E&O Reason Code:** Codes explaining why materials became excess or obsolete, helping identify root causes and prevent future waste.

## **8.Final Deliverables**

<img width="1326" height="1071" alt="Cancel-showcase" src="https://github.com/user-attachments/assets/a714248e-692c-4585-b2bc-299f4d7d0f4c" />
<img width="1326" height="1071" alt="PushOut-showcase" src="https://github.com/user-attachments/assets/01b1f3eb-a44e-4c5c-bc67-0e284a5e65ed" />
<img width="1326" height="1071" alt="E O-showcase" src="https://github.com/user-attachments/assets/b8a07f57-3f0a-4355-99f1-2c43f765e4ef" />

## **9.Business Impact** 

- Adopted into Jabil’s **global procurement operating model**, standardizing PO execution workflows across all sites.  
- **Improved early-risk detection by 30–40%**, reducing delays and preventing excess spending.  
- Enhanced **buyer accountability** by integrating a Power App to capture and track un-execution reasons.

## **10. Key Takeaways** 

- Learned the importance of combining **data governance**, **user-centric design**, and **cross-system integration** to deliver scalable BI solutions.  
- Established a **standardized Power BI development workflow** using embedded data sources, data-limit parameters, and workspace pipelines, improving version control and reducing errors across **DEV → STG → PRD** environments.  
- Improved usability by designing from the **user’s perspective**, incorporating practical details—data periods, refresh dates, row counts, clickable KPI cards, and built-in user guides—to increase clarity and **user adoption**.  
- Integrated **Power Apps** to capture un-execution reasons and visualized them across report pages, making the **PO execution lifecycle** significantly more **transparent** and **efficient**.

## **11. Room for Improvement**
- The report contains **six 13-week summary tables** and **six current-week detail tables**, supported by several bridge tables, resulting in a highly **complex data model**.  
- To optimize performance and simplify the model, I used the **TREATAS** DAX function to virtually relate tables, avoiding unnecessary or overly complex physical relationships.
















