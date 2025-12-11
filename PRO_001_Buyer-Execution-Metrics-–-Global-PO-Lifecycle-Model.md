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

### **PO lifecycle**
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

One key challenge was implementing a **clickable KPI card**, which I solved by researching and applying new Power BI features. This made the report much more **user-friendly**, allowing users to filter with a **single click** instead of relying on right-pane filters. I also created the necessary **DAX measures** to display the **selected KPI**, making it easier for users to understand what they are viewing.

## **7.Final Deliverables**

<img width="1326" height="1071" alt="Cancel-showcase" src="https://github.com/user-attachments/assets/a714248e-692c-4585-b2bc-299f4d7d0f4c" />
<img width="1326" height="1071" alt="PushOut-showcase" src="https://github.com/user-attachments/assets/01b1f3eb-a44e-4c5c-bc67-0e284a5e65ed" />
<img width="1326" height="1071" alt="E O-showcase" src="https://github.com/user-attachments/assets/b8a07f57-3f0a-4355-99f1-2c43f765e4ef" />

## **8.Business Impact** 

This solution became part of Jabil’s **global procurement operating model**, **improved early-risk detection by 30–40%**, **reduced delays and excess spending**, **standardized workflows globally**, and strengthened **buyer accountability** through a Power App for logging un-execution reasons.

## **9. Key Takeaways** 

This project taught me the importance of combining **strong governance**, **user-centric design**, and **cross-system integration**. I learned the value of building a **standardized Power BI workflow** using **embedded data sources**, **data-limit parameters**, and **workspace pipelines** to accelerate development, improve **version control**, and avoid errors across **DEV**, **STG**, and **PRD**.

I also learned the importance of viewing the report from the **user’s perspective** and anticipating what information will help them understand it better. Beyond what users explicitly request, focusing on **usability details**,such as **data periods**, **refresh dates**, **row counts**, **clickable KPI cards**, and **built-in user guides**,can greatly improve clarity and increase **user adoption**.

Finally, integrating **Power Apps** to capture **un-execution reasons** and displaying them across report pages made the **PO execution lifecycle** far more **transparent** and **efficient**.

## **10. Room for Improvement**
The report includes **six 13-week summary tables** and **six current-week detail tables**, along with several **bridge tables** to connect them. Because this creates a **complex data model**, it is more efficient to use the **TREATAS** **DAX** function to link the tables rather than building complicated **model relationships**.
















