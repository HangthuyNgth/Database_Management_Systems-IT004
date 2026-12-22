#  Relational Database Systems & SQL Analytics (Sales & Academic Management)
This repository contains the complete SQL scripts for designing, implementing, and querying two comprehensive relational database systems developed as part of a Database Systems course:
1. **Sales Management System** (Retail & Customer Analytics)
2. **Academic Management System** (Student Performance & Educational Administration)

---

##  Project Architecture & ERD Diagrams

Both databases follow a fully normalized relational structure (3NF) to enforce referential integrity and optimize query performance:

### 1. Sales Management Database
* **CUSTOMER** - Customer profiles and spending volume tracking
* **EMPLOYEE** - Staff directory and employment records
* **PRODUCT** - Product catalog, unit pricing, and origin details
* **INVOICE** - Sales transaction headers
* **INVOICE_DETAIL** - Line-item transaction breakdown

### 2. Academic Management Database
* **HOCVIEN (Student)** - Student profiles, demographic data, and class enrollment
* **LOP (Class)** - Class details, student capacity, and homeroom teachers
* **KHOA (Faculty)** - Faculty departments and department heads
* **GIAOVIEN (Teacher)** - Faculty staff records, academic titles, and salary coefficients
* **MONHOC (Course)** - Course curriculum, theory/practical credits, and managing faculty
* **DIEUKIEN (Prerequisite)** - Course dependency rules
* **GIANGDAY (Teaching Assignment)** - Course scheduling per class, semester, and year
* **KETQUATHI (Exam Result)** - Exam scores, attempt tracking, and pass/fail statuses

![Database ERD Diagram](./assets/01_database_erd_diagram.png)

---

##  Tech Stack & Core Concepts
* **Language:** SQL (Data Definition Language & Data Manipulation Language)
* **Database Engine:** MS SQL Server
* **Core Concepts:** 3NF Normalization, Complex Constraints & Triggers, Multi-table `JOIN`s, Correlated Subqueries, Aggregations (`GROUP BY`, `HAVING`), Window Functions (`RANK`, `DENSE_RANK`), Set Operations.

---

##  Key Business & Academic Analytics Solved

### Sales Domain:
1. **Revenue Analytics:** Calculating daily/monthly revenue trends and average order values
2. **Customer Segmentation:** Ranking top customers by lifetime spending and classifying loyalty tiers (VIP vs. Regular)
3. **Inventory & Product Metrics:** Identifying top-selling items vs. zero-sales inventory
4. **Staff Performance:** Evaluating sales revenue generated per employee

### 🎓 Academic Domain:
1. **Student Academic Performance:** Computing overall GPA, tracking exam attempts, and auto-assigning academic standing (Honor Roll, Pass, Probation)
2. **Course & Prerequisite Tracking:** Verifying student eligibility based on course prerequisites
3. **Faculty Workload Analysis:** Tracking teaching load per instructor across semesters and academic years
4. **Failure Rate Analytics:** Identifying high-difficulty courses based on first-attempt failure rates
