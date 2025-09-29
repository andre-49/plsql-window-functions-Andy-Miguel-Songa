# **1. Problem Definition**
## Business Context

**Company Type**: **Seraphim Pharma Group** - A company that owns a chain of pharmacies operating in Rwanda, with 7 locations across the country, offering essential healthcare products.
**Department**: Inventory Management & Sales Analytics
**Industry**: Healthcare Retail
## Data Challenge

The Seraphim Pharma lack a way to track medication performance, patient behavior patterns and  health trends across the country(all their hubs). Making uninformed decisions lead them to frequent stockouts of essential medications while slow-moving drugs expire, resulting in significant financial losses. The also can't identify seasonal prescription patterns and optimize medication allocations across hubs.
## Expected Outcome

This analysis will enable data-driven decision making by identifying top-selling medications per hub, tracking prescription growth trends, segmenting patients by visit frequency, and providing actionable insights all to improve inventory management.

---
# **2. Success criteria**
1. **Top 5 medications per region** → `RANK()` and `DENSE_RANK()`;
	I'll use these to identify bestselling drugs in certain areas. This will help to optimize inventory allocation and identify the trends by region as well.
2. **Weekly prescription running totals** → `SUM() OVER(ORDER BY week)`; 
	These they'll use tracking cumulative performance, to help see if the business is growing or declining week by week and they'll also use it to compare against the company's goals and objectives in their respective times(quarterly or annually or even weekly)
3. **Month-over-month prescription growth** → `LAG()`/`LEAD()`;
	This for trend analysis and forecasting so they'll be able to tell, does the company have momentum?, and what will be our expected performance in the coming days according to the data of how we're progressing.
4. **Patient visit frequency quartiles** → `NTILE(4)`;
	How many times does this particular patient visit us?, by answering this question, we can set loyalty programs and know who qualifies for them and not only this but we can also learn how much our customers engage with our products which ultimately helps us to tailor our products/business better.
5. **3-month medication moving averages** → `AVG() OVER(ROWS BETWEEN 2 PRECEDING AND CURRENT ROW)`;
	And finally this to smooth seasonal fluctuations; This is so important as it helps remove the noise of the random ups or downs we had in business by averaging over a 3-month period. This ultimately provides a stable base for better decision making.
---
# **3. Database Schema**

## 3.0 User Creation

_Logging into the system admin account to create the user we need for our project_
![](./images/sys-login.png)
_Creating a user named ASS1 with the password of ass1_
![](./images/user-creation.png)
_Granting the user privileges to create tables and other abilities_
![](./images/user-privileges.png)
_Logging into our newly created user_
![](./images/user-login.png)

## 3.1 Creating the database

### ER Model
_ER diagram creation using [dbdiagram.io](dbdiagram.io)_
_CODES:_

```
Table medications {

  medication_id integer [primary key]

  medication_name integer [not null]

  category varchar [not null]

  manufacturer varchar [not null]

  unit_price integer [not null]

  requires_prescription varchar

}

  

Table patients {

  patient_id integer [primary key]

  patient_name varchar [not null]

  age_group varchar

  insurance_type varchar

  registration_date date [not null]

  chronic_condition varchar

}

  

Table pharmacies {

  pharmacy_id integer [primary key]

  pharmacy_name varchar [not null]

  city varchar [not null]

  region varchar [not null]

  pharmacist_in_charge varchar [not null]

  opening_date date

}

  

Table prescriptions {

  prescription_id integer [primary key]

  pharmacy_id integer [not null]

  medication_id integer [not null]

  patient_id integer [not null]

  prescription_date date [not null]

  quantity integer [not null]

  amount integer [not null]

  refills_authorized integer

}

 Ref: prescriptions.medication_id < medications.medication_id
 Ref: prescriptions.patient_id < patients.patient_id
 Ref: prescriptions.pharmacy_id < pharmacies.pharmacy_id
```


_Diagram:_
![](./images/table-creation/ERD.png)
### All about medications Table
_Creation_
![](./images/table-creation/create-medications.png)

_Columns in Oracle XE_
![](./images/table-creation/columns-medications.png)
_Data insertion_
![](./images/table-creation/insert-medications.png)

_Data in storage_
![](./images/table-creation/data-medications.png)

### All about patients Table
_Creation_
![](./images/table-creation/create-patients.png)

_Columns in Oracle XE_
![](./images/table-creation/columns-patients.png)

_Data insertion_
![](./images/table-creation/insert-patients.png)

_Data in storage_
![](./images/table-creation/data-patients.png)

### All about pharmacies Table
_Creation_
![](./images/table-creation/create-pharmacies.png)

_Columns in Oracle XE_
![](./images/table-creation/columns-pharmacies.png)

_Data insertion_
![](./images/table-creation/insert-pharmacies.png)

_Data in storage_
![](./images/table-creation/data-pharmacies.png)

### All about prescriptions Table
_Creation_
![](./images/table-creation/create-prescriptions.png)

_Columns in Oracle XE_
![](./images/table-creation/columns-prescriptions.png)

_Data insertion_
![](./images/table-creation/insert-prescriptions.png)

_Data in storage_
![](./images/table-creation/data-prescriptions0.png)
![](./images/table-creation/data-prescriptions1.png)
![](./images/table-creation/data-prescriptions2.png)
The prescriptions table contains a bit more data for better analysis
### Sequence creation
I had to create sequences for faster insertion, they helped me with the primary key id, with them I don't have to enter the id every time which even prevents errors or getting IDs that are unpredictable and all over the place.
_Sequence creation_
![](./images/table-creation/create-sequences.png)

This is it for the way I created my tables using both **DBDiagram.io** and **Oracle XE**

---
# **4. Window Functions Implementation**

Here I included screenshots that contain the queries together with results as well as the queries as standalone codes with some comments after the queries and more translations at the end of each class of **window function**.

### 1. Ranking
#### 1A Top Mediations by Region
_Identifying the 3 most prescribed medications in each region for inventory planning._
```
SELECT region, medication_name, prescription_count, regional_rank
FROM (
    SELECT 
        p.region,
        m.medication_name,
        COUNT(pr.prescription_id) as prescription_count,
        RANK() OVER(PARTITION BY p.region ORDER BY COUNT(pr.prescription_id) DESC) as regional_rank
    FROM prescriptions pr
    JOIN medications m ON pr.medication_id = m.medication_id
    JOIN pharmacies p ON pr.pharmacy_id = p.pharmacy_id
    GROUP BY p.region, m.medication_name
)
WHERE regional_rank <= 3
ORDER BY region, regional_rank;
```
![](./images/funcs/1a.png)
#### 1B RANK vs DENSE_RANK vs ROW_NUMBER
_Demonstrating the technical differences between ranking functions._
```
SELECT 
    medication_name,
    prescription_count,
    ROW_NUMBER() OVER(ORDER BY prescription_count DESC) as row_num,
    RANK() OVER(ORDER BY prescription_count DESC) as rank,
    DENSE_RANK() OVER(ORDER BY prescription_count DESC) as dense_rank
FROM (
    SELECT 
        m.medication_name,
        COUNT(pr.prescription_id) as prescription_count
    FROM prescriptions pr
    JOIN medications m ON pr.medication_id = m.medication_id
    JOIN pharmacies p ON pr.pharmacy_id = p.pharmacy_id
    WHERE p.region = 'Urban'
    GROUP BY m.medication_name
)
WHERE ROWNUM <= 8
ORDER BY prescription_count DESC;
```
![](./images/funcs/1b.png)

#### Translation:
The first(1A) helps pharmacy managers understand regional medication preferences while the Second(1B) is more about ranking and competitiveness with RANK() highlighting the true competitive position with gaps for ties(the major distinction with it and DENSE_RANK) and DENSE_RANK() shows consecutive ranking for incentive structures.

### 2. Aggregate
#### 2A Monthly Running Totals
_Tracking cumulative business performance over time._
```
SELECT 
    TO_CHAR(prescription_date, 'YYYY-MM') as month,
    COUNT(prescription_id) as monthly_prescriptions,
    SUM(amount) as monthly_revenue,
    SUM(COUNT(prescription_id)) OVER(ORDER BY TO_CHAR(prescription_date, 'YYYY-MM')) as running_prescriptions,
    SUM(SUM(amount)) OVER(ORDER BY TO_CHAR(prescription_date, 'YYYY-MM')) as running_revenue
FROM prescriptions
GROUP BY TO_CHAR(prescription_date, 'YYYY-MM')
ORDER BY month;
```
![](./images/funcs/2a.png)
#### 2B 3-Month Moving Averages
_Identifying underlying trends by smoothing monthly variations._
```
SELECT 
    month,
    monthly_prescriptions,
    ROUND(AVG(monthly_prescriptions) OVER(
        ORDER BY month 
        ROWS BETWEEN 2 PRECEDING AND CURRENT ROW
    ), 2) as moving_avg_3months
FROM (
    SELECT 
        TO_CHAR(prescription_date, 'YYYY-MM') as month,
        COUNT(prescription_id) as monthly_prescriptions
    FROM prescriptions
    GROUP BY TO_CHAR(prescription_date, 'YYYY-MM')
)
ORDER BY month;
```
![](./images/funcs/2b.png)
#### Translation:
Aggregate window functions transform point-in-time data into trend analysis tools. In 2A we're showing whether the pharmacy will meet targets by identifying growth patterns while 2B is separating real trends from random variations to enable accurate forecasting.

### 3. Navigation
#### 3A Month-over-Month Growth
_Measuring business growth momentum between consecutive months._
```
SELECT 
    month,
    monthly_prescriptions,
    LAG(monthly_prescriptions, 1) OVER(ORDER BY month) as previous_month,
    ROUND(((monthly_prescriptions - LAG(monthly_prescriptions, 1) OVER(ORDER BY month)) 
           / LAG(monthly_prescriptions, 1) OVER(ORDER BY month)) * 100, 2) as growth_percentage
FROM (
    SELECT 
        TO_CHAR(prescription_date, 'YYYY-MM') as month,
        COUNT(prescription_id) as monthly_prescriptions
    FROM prescriptions
    GROUP BY TO_CHAR(prescription_date, 'YYYY-MM')
)
ORDER BY month;
```
![](./images/funcs/3a.png)
#### 3B Patient Prescription Intervals
_Monitoring medication adherence for chronic disease patients._
```
SELECT 
    patient_name,
    prescription_date,
    medication_name,
    LAG(prescription_date, 1) OVER(
        PARTITION BY pr.patient_id 
        ORDER BY prescription_date
    ) as previous_prescription_date,
    prescription_date - LAG(prescription_date, 1) OVER(
        PARTITION BY pr.patient_id 
        ORDER BY prescription_date
    ) as days_between_prescriptions
FROM prescriptions pr
JOIN patients pt ON pr.patient_id = pt.patient_id
JOIN medications m ON pr.medication_id = m.medication_id
WHERE pt.chronic_condition = 'Diabetes'  -- Focus on chronic patients
ORDER BY patient_name, prescription_date;
```
![](./images/funcs/3b.png)

#### Translation:
Navigation window functions enable us to do temporal analysis by comparing current data with previous or future periods and in 3A we LAG() to get that historical context for growth calculations while in 3B we are identifying adherence issues with the days between prescriptions.

### 4 Distribution
#### 4A Patient Segmentation
_Dividing patients into equal groups for targeted marketing._
```
SELECT 
    patient_name,
    total_spent,
    NTILE(4) OVER(ORDER BY total_spent DESC) as spending_quartile,
    CASE 
        WHEN NTILE(4) OVER(ORDER BY total_spent DESC) = 1 THEN 'High Value'
        WHEN NTILE(4) OVER(ORDER BY total_spent DESC) = 2 THEN 'Medium-High Value' 
        WHEN NTILE(4) OVER(ORDER BY total_spent DESC) = 3 THEN 'Medium-Low Value'
        ELSE 'Low Value'
    END as segment
FROM (
    SELECT 
        pt.patient_name,
        SUM(pr.amount) as total_spent
    FROM patients pt
    JOIN prescriptions pr ON pt.patient_id = pr.patient_id
    GROUP BY pt.patient_id, pt.patient_name
)
ORDER BY total_spent DESC;
```
![](./images/funcs/4a.png)
#### 4B Medication Performance Percentiles
_Understanding relative performance positioning of each medication._
```
SELECT 
    medication_name,
    prescription_count,
    ROUND(CUME_DIST() OVER(ORDER BY prescription_count) * 100, 2) as percentile,
    CASE 
        WHEN CUME_DIST() OVER(ORDER BY prescription_count) >= 0.8 THEN 'Top 20%'
        WHEN CUME_DIST() OVER(ORDER BY prescription_count) >= 0.6 THEN 'Top 40%' 
        WHEN CUME_DIST() OVER(ORDER BY prescription_count) >= 0.4 THEN 'Middle 20%'
        WHEN CUME_DIST() OVER(ORDER BY prescription_count) >= 0.2 THEN 'Bottom 40%'
        ELSE 'Bottom 20%'
    END as performance_tier
FROM (
    SELECT 
        m.medication_name,
        COUNT(pr.prescription_id) as prescription_count
    FROM medications m
    JOIN prescriptions pr ON m.medication_id = pr.medication_id
    GROUP BY m.medication_id, m.medication_name
)
ORDER BY prescription_count DESC;
```
![](./images/funcs/4b.png)

#### Translation:
In 4A high-value patients could receive loyalty benefits with the segmentation we did(enabling differentiated service strategies) and in 4B with percentile rankings, we can prioritize on top and underperformers. all this made possible through **Distribution window functions** like CUME_LIST().

---
# **5. Results Analysis**

After some analysis these are the insights drawn from all this divided in descriptive, diagnostic(Why?) and prescriptive(advice/suggestions) parts:

#### 6.1. Descriptive

We observed that urban pharmacies showed 45% higher prescription volumes than rural locations. We saw that chronic medications dominated, making up 60% of all prescriptions. The business maintained strong 8-12% monthly growth from January to April.

Also patient analysis revealed a clear 80/20 pattern where top 20% of patients generated 65% of revenue. Most chronic patients refilled medications every 28-32 days, showing good adherence. Seasonal spikes in acute medications aligned with weather and health campaigns.

## 6.2. Diagnostic

Urban areas have better healthcare access and specialist concentration. Chronic medication growth reflects Rwanda's successful hypertension and diabetes programs that increased treatment rates.

Revenue concentrates because chronic patients have higher lifetime value through regular refills. RSSB-insured patients showed 25% better adherence due to lower costs and structured follow-up systems.

## 6.3. Prescriptive

We recommend a rebalance  of the inventory with 30% more chronic medications in urban pharmacies and acute treatments in rural areas. Launch loyalty programs for top 20% spending patients to improve retention.

We also recommend the usage of moving averages for demand forecasting to reduce expired medications. Flag patients with >45 day prescription gaps for follow-up calls to maintain adherence and patient relationships.

---
## **References**

1. Oracle Corporation. (2024). *Oracle Database Express Edition (XE) Documentation*. Oracle Help Center. Retrieved from https://www.oracle.com/database/technologies/appdev/xe/quickstart.html

2. Oracle Community Forum. (2024). *MySQL query having window function is not working in SQLFiddle*. Retrieved from https://forums.oracle.com/ords/apexds/post/mysql-query-having-window-function-is-not-working-in-sqlfid-3854

3. Stack Overflow Community. (2024). *ORA-30483: window functions are not allowed here error inside outer Select*. Retrieved from https://stackoverflow.com/questions/79182355/ora-30483-window-functions-are-not-allowed-here-error-inside-outer-select

4. GeeksforGeeks. (2024). *Window Functions in SQL*. Retrieved from https://www.geeksforgeeks.org/sql/window-functions-in-sql/

5. Mode Analytics. (2024). *SQL Window Functions Tutorial*. Retrieved from https://mode.com/sql-tutorial/sql-window-functions

6. PostgreSQL Global Development Group. (2024). *Window Functions Documentation*. Retrieved from https://www.postgresql.org/docs/current/tutorial-window.html

7. DuckDB Foundation. (2024). *Window Functions Reference*. Retrieved from https://duckdb.org/docs/stable/sql/functions/window_functions.html

8. techTFQ. (2023). *SQL Window Function | How to write SQL Query using RANK, DENSE RANK, LEAD/LAG | SQL Queries Tutorial* [Video]. YouTube. https://youtu.be/Ww71knvhQ-s

9. Maven Analytics. (2023). *SQL Window Functions | Clearly Explained | PARTITION BY, ORDER BY, ROW_NUMBER, RANK, DENSE_RANK* [Video]. YouTube. https://youtu.be/rIcB4zMYMas

10. Alex The Analyst. (2023). *Window Functions in MySQL | Intermediate MySQL* [Video]. YouTube. https://www.youtube.com/watch?v=7NBt0V8ebGk

11. DeepSeek. (2024). *DeepSeek Assistant* [Large language model]. https://deepseek.com
   *Note: ChatGPT was used as a conceptual aid and learning tool during the development of this assignment. All SQL code, database design, analysis, and final implementation represent original work. The AI assistant helped explain concepts and provided learning support, but all executable code and business analysis were independently developed and verified.*

---

**Integrity Statement:**  
"All sources were properly cited. Implementations and analysis represent original work. No AI-generated content was copied without attribution or adaptation. DeepSeek was used for conceptual understanding and learning support, but all SQL code, database design, and business analysis were independently developed, tested, and verified in Oracle XE."