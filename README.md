SQL Database Design — Cade Miller

Business Analytics · Northern Arizona University · Class of 2027

End-to-end relational database project: from business requirements to Oracle SQL implementation. Covers the full design lifecycle that data engineers and BI developers use before any ETL pipeline or dashboard is built.

---

## The Problem

A university student organization needed a database to track club membership, dues payments, and expenses across multiple club types. I gathered requirements, modeled the entities and relationships, and built the full schema in Oracle SQL with integrity constraints.

---

## What I Built

### 1. Requirements & Conceptual Model
Translated business requirements into an Entity-Relationship model identifying four core entities: Students, Clubs, Dues Payments, and Club Expenses.

### 2. EER Diagram (Lucidchart)
Designed a digital Enhanced Entity-Relationship diagram capturing:
- Primary and foreign key relationships
- Generalization/specialization hierarchies
- Cardinality and participation constraints

### 3. Oracle SQL Implementation

| Table | Primary Key | Foreign Keys | CHECK Constraints |
|-------|-------------|-------------|-------------------|
| Student | StudID | — | — |
| Club | ClubID | PresidentID → Student | Type IN ('Honorary','Professional','Social') |
| ClubDuesPayment | DuesPaymentID | StudID → Student, ClubID → Club | — |
| ClubExpenses | ExpenseID | ClubID → Club | ExpenseType IN ('Dues','Food','Travel','Supplies','Misc'), Amount 0–1000 |

### 4. Constraint Testing
Every constraint stress-tested with intentional violation INSERT statements — confirming the database correctly rejects:
- Duplicate primary keys
- Foreign key references to non-existent records
- Values failing CHECK constraints
- NULLs in NOT NULL columns

---

## Why This Matters
Before any BI dashboard or ETL pipeline works, the underlying data model has to be right. This project demonstrates the database design fundamentals that sit beneath every analytics system.

---

## Skills Demonstrated
- Business requirements gathering
- Entity-Relationship and EER modeling
- Relational database design (3NF)
- Oracle SQL DDL (CREATE TABLE, constraints)
- Data integrity validation
- Lucidchart for data modeling diagrams

## Tools
Oracle SQL · Lucidchart · EER Modeling · DDL/DML
