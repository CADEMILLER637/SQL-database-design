# SQL-database-design
Implemented the full schema in Oracle SQL. Each table was 
created with:
- Primary key constraints
- Foreign key constraints referencing parent tables
- CHECK constraints enforcing valid values

### Tables implemented:
| Table | Primary Key | Foreign Keys | CHECK Constraints |
|---|---|---|---|
| Student | StudID | — | — |
| Club | ClubID | PresidentID → Student | Type IN ('Honorary','Professional','Social') |
| ClubDuesPayment | DuesPaymentID | StudID → Student, ClubID → Club | — |
| ClubExpenses | ExpenseID | ClubID → Club | ExpenseType IN ('Dues','Food','Travel','Supplies','Misc'), ExpenseAmount 0–1000 |

### Constraint testing:
Every constraint was stress-tested by writing intentional 
violation INSERT statements, confirming the database correctly 
rejects:
- Duplicate primary keys
- Foreign key references to non-existent records
- Values failing CHECK constraints
- NULL values in NOT NULL columns

---

## Skills Demonstrated
- Stakeholder requirements gathering and analysis
- Entity-relationship modeling (EER notation)
- Generalization-specialization hierarchies
- Third normal form (3NF) database design
- Oracle SQL DDL (CREATE TABLE with constraints)
- Data integrity validation and constraint testing
- Lucidchart for professional data modeling diagrams

---

## Tools
Oracle SQL · Lucidchart · EER Modeling · DDL/DML
