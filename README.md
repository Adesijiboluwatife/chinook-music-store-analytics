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
usiness Impact: Permitted store management to systematically target underutilized track inventory across secondary genres for curated recommendation pathways without fracturing table rows.

2. Handling the "2021 Data Trap"
Problem: Testing query logic against industry benchmarks for historical periods originally returned NULL fields.

Resolution: Performed a data distribution audit using LIMIT to explore raw timestamps. Discovered a systematic shift where the database transaction history resides entirely in 2021, allowing query ranges to be adjusted successfully to capture a clean transactional timeline.

3. Query Performance Tuning (EXPLAIN)
To move from query writing to full database management, index optimizations were benchmarked before and after deployment:

Pre-Optimization: Lookups on localized parameters triggered expensive Full Table Scans (type: ALL).

Post-Optimization: Deployed a B-Tree index on heavy lookup paths (CREATE INDEX idx_customer_country ON customer(Country)). Using EXPLAIN confirmed that execution plans successfully transitioned to an efficient range index lookup (type: ref), dropping scanned records to target single-digit bounds instantly.
