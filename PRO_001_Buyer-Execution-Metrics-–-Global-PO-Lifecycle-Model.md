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

### **Data Sources**

SAP -> Talend load data to S3 -> Snow Pipe create temp table in snowflake landing layer -> Flat Load data to conformed layer -> Transform data with logic extract data to SAP schema -> Create "13 history weeks Summary views" for  and "current week" detail views for Power BI report use

Power query (SQL) Consume data -> data model -> Report visualization

### **Report Subject Divide**
- **PO lifecycle**
- **Purchase Request (PR)** is the first step before creating a Purchase Order — it shows what materials or services are being requested but not yet ordered.
- **Past Due** means the PO should have been delivered already, but it’s still not received or closed.
- **Pushout PO** are orders that have been delayed to a later delivery date, usually to balance inventory or adjust to lower demand.
- **Cancel POs** are orders that are no longer needed and have been officially canceled before delivery.
- **Pull-in PO** are orders where buyers ask suppliers to deliver earlier than the original schedule.
- **E&O Reason Code** shows why certain materials became excess or obsolete, helping to identify and prevent waste.

### **Most Urgent PO / Bucket**
**Week 1 Priority**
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
















