# 🎯 **1. Complete BigQuery Interview Roadmap (Step-by-Step)**

This covers *exactly* what companies expect: Google, AWS, Walmart, EY, Deloitte, Snowflake, DXC, Accenture, etc.

---

## **PHASE 1 – BigQuery Foundations (2–3 days)**

✔ What is BigQuery?
✔ Separation of storage & compute
✔ Columnar storage (Capacitor)
✔ Pricing model (on-demand vs flat-rate)
✔ Regions (multi-regional vs regional)
✔ Types of tables

* Native
* External
* Temporary
* Materialized views
  ✔ Public datasets

**Goal:** Understand how BigQuery works.

---

## **PHASE 2 – SQL Mastery for BigQuery (5–7 days)**

Focus on:

### **Core SQL**

* Joins
* Window functions
* GROUP BY & HAVING
* Subqueries
* Common Table Expressions (CTEs)
* ARRAY and STRUCT types (VERY BIGQUERY SPECIFIC)

### **BigQuery-Specific SQL**

* ARRAY functions (UNNEST, GENERATE_ARRAY)
* STRUCTs
* WITH OFFSET
* QUALIFY clause
* SAFE functions (SAFE_DIVIDE)
* Analytic functions (LAG, LEAD, RANK)

**Goal:** Be interview-ready with SQL.

---

## **PHASE 3 – BigQuery Data Engineering (3–5 days)**

### **1. Partitioning**

* Ingestion-time partition
* Creation-time partition
* Integer/Date/Timestamp partition
* Partition pruning
* Partition decorators

### **2. Clustering**

* When to cluster
* How clustering impacts performance
* Combining partition + clustering

### **3. Table Types**

* Native tables
* External tables (GCS)
* Materialized views
* Snapshot tables
* Temporary tables

### **4. Data Loading Strategies**

* Batch load
* Streaming inserts
* File formats: Parquet, ORC, Avro
* Best practices

---

## **PHASE 4 – Optimization & Cost Control (2–3 days)**

### **BigQuery Cost Optimization Topics**

* Avoid SELECT *
* Use WHERE with partition filters
* Use clustering
* Use preview rows
* Table expiration
* Frequent query caching
* Storage cost tiers

### **Performance Optimization**

* Slot usage explanation
* Query stages
* Shuffling & repartitioning
* Broadcast join vs Shuffle join

---

## **PHASE 5 – BigQuery Advanced (optional but good in interviews)**

✔ BI Engine
✔ Materialized views refresh
✔ BigQuery ML (basic models)
✔ BigQuery Omni (multi-cloud)
✔ Data Transfer Service

---

# 🎯 **2. Top 50 BigQuery Data Engineer Interview Questions**

Grouped properly.

---

## **A. BigQuery Basics**

1. What makes BigQuery serverless?
2. Explain separation of storage and compute.
3. What is BigQuery Capacitor?
4. What is a dataset vs project?
5. Difference between on-demand and flat-rate pricing.
6. When to use multi-regional vs regional datasets?
7. What is a slot in BigQuery?
8. How query caching works?

---

## **B. Storage & Table Design**

9. What are the different table types in BigQuery?
10. What are partitioned tables?
11. What is ingestion-time partitioning?
12. What is clustering? When to use it?
13. Partitioned table vs clustered table
14. What is a snapshot table?
15. What is a table decorator?
16. What is the difference between temporary and permanent tables?

---

## **C. SQL & Query Execution**

17. What is the QUALIFY clause?
18. Explain UNNEST() with examples.
19. Difference between ARRAY and STRUCT.
20. What is a window function?
21. How does BigQuery perform joins internally?
22. Broadcast join vs shuffle join.
23. SAFE functions – when and why?
24. What are analytical functions?

---

## **D. Data Loading & Pipelines**

25. How to load data into BigQuery?
26. Difference between batch load and streaming insert.
27. Supported file formats: Avro, Parquet, ORC, CSV, JSON.
28. What happens internally during a load job?
29. What is the `bq load` command?
30. What is Data Transfer Service?

---

## **E. Optimization & Cost**

31. How to reduce BigQuery query cost?
32. What is partition pruning?
33. How clustering reduces cost?
34. Why is SELECT * bad?
35. What is BI Engine?
36. How to analyze execution plan?
37. What is slot reservation?
38. How to limit scanned bytes?

---

## **F. Security**

39. IAM roles for BigQuery
40. Dataset-level permissions
41. Table-level ACL
42. Column-level security
43. Row-level security

---

## **G. Advanced**

44. BigQuery ML: supported models
45. What is BigQuery Omni?
46. What is BigLake?
47. External table vs federated query
48. What is materialized view?
49. How materialized views refresh?
50. Architecture of BigQuery internal storage.

---

# 🎯 **3. SQL Practice Tasks (ALL Runnable in Sandbox)**

You can run these using **BigQuery Public Datasets** (no charge).

---

## **Dataset to use:**

`bigquery-public-data.samples.natality`
`bigquery-public-data.stackoverflow.posts_questions`
`bigquery-public-data.crypto_ethereum.transactions`
`bigquery-public-data.google_analytics_sample.ga_sessions_*`

---

## 🔥 **LEVEL 1 SQL Tasks – Basics**

1. Count number of birth records in `natality`.
2. Find the average weight of babies born in 2010.
3. List top 10 heaviest babies.
4. Count how many questions were posted per year on StackOverflow.

---

## 🔥 **LEVEL 2 – Joins & Aggregations**

5. Find number of questions asked per programming tag.
6. Get total transactions per Ethereum address.
7. Find average gas price per day in Ethereum dataset.
8. Count unique visitors in Google Analytics sessions.

---

## 🔥 **LEVEL 3 – Window Functions**

9. Rank questions by score for each year.
10. Get running total of babies born per month.
11. Find top 3 transactions per block (Ethereum).
12. Calculate moving average of gas prices.

---

## 🔥 **LEVEL 4 – Arrays & Structs (Important for BigQuery Interview)**

13. UNNEST GA sessions hits table.
14. Extract product views from nested repeated fields.
15. Write a query using ARRAY_AGG() to create a list of tags.
16. Create a STRUCT of baby name + weight.

---

## 🔥 **LEVEL 5 – Partition & Cluster Concept Tasks**

(Not runnable in sandbox → but conceptual only)

17. Create a partitioned table on date.
18. Show how clustering on `country, gender` improves performance.
19. Explain how partition pruning works on SELECT queries.
20. Write DDL to create a partitioned + clustered table.

---
