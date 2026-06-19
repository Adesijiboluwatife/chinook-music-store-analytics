Advanced SQL analysis and database optimization scripts for the Chinook Relational Database
# Chinook Music Store Business Analytics & Query Optimization

## 📌 Project Overview
This repository contains a production-ready SQL script designed to solve complex data tracking and extraction problems within the **Chinook Music Store Database**, a highly normalized 11-table relational schema. The analysis transitions from core data querying to advanced window functions and execution plan tuning.

## 🛠️ Technical Stack & Frameworks
- **Database Engine:** MySQL Server 9.7
- **Interface:** MySQL Workbench
- **Advanced Core Concepts:** Multi-Table Joins, Subqueries, Analytical Window Functions (`DENSE_RANK()`), Indexing, and Execution Plan Analysis (`EXPLAIN`).

## 🚀 Key Milestones & Business Use Cases

### 1. Advanced Windowing: Track Catalog Depth Analysis
Instead of collapsing structural records with a standard grouping check, a window-driven ranking partitioning structure was built to identify catalog depth:
```sql
DENSE_RANK() OVER (PARTITION BY t.GenreId ORDER BY t.Milliseconds DESC)
