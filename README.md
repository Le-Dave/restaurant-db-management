# 📘 Restaurant Management System

**Department:** Menu Management

---

## 👨‍💻 Authors

- **David Nahum**
- **Neriya Hornchik**

## 🏢 Project Domain

- **System:** Restaurant Management System
- **Unit:** Menu Management Department

---

## 📌 Table of Contents

### Stage A: Database Design and Foundation

1.  [Overview](#-overview)
2.  [System Interface](#-system-interface)
3.  [ERD and DSD Diagrams](#-erd-and-dsd-diagrams)
4.  [Data Structure Description](#-data-structure-description)
5.  [Design Decisions](#-design-decisions)
6.  [Data Insertion Methods](#-data-insertion-methods)
7.  [Backup and Restore](#-backup-and-restore)

### Stage B: Advanced Queries and Data Integrity

8. [Comparative SELECT Queries](#-comparative-select-queries)
9. [Additional SELECT Queries](#-additional-select-queries)
10. [DELETE Queries](#-delete-queries)
11. [UPDATE Queries](#-update-queries)
12. [Database Constraints and Changes](#-database-constraints-and-changes)
13. [Transaction Control](#-transaction-control-rollback--commit)
14. [Backup and Restore - Stage B](#-backup-and-restore---stage-b)

### Stage C: Integration and Views

15. [Integration Overview](#-integration-overview)
16. [Reverse Engineering Algorithm](#-reverse-engineering-algorithm)
17. [Stage C Diagrams](#-stage-c-diagrams)
18. [Integration Decisions](#-integration-decisions)
19. [Integration Process and Commands](#-integration-process-and-commands)
20. [Views](#-views)
21. [Backup - Stage C](#-backup---stage-c)

### Stage D: Programming (PL/pgSQL)

22. [Programming Overview](#-programming-overview)
23. [Table Changes - AlterTable](#-table-changes---altertable)
24. [Functions](#-functions)
25. [Procedures](#-procedures)
26. [Triggers](#-triggers)
27. [Main Programs](#-main-programs)
28. [Backup - Stage D](#-backup---stage-d)

### Stage E: Graphical User Interface (GUI)

29. [GUI Overview](#-gui-overview)
30. [Tools and Approach](#-tools-and-approach)
31. [Running Instructions](#-running-instructions)
32. [Application Screenshots](#-application-screenshots)

---

# 🏁 Stage A: Database Design and Foundation

## 📃 Overview

The **Menu Management Department** is the backbone of the restaurant's operational workflow. The system is designed to manage the full lifecycle of a dish, from its broad category down to the granular technical details of its recipe and ingredients.

**Core Functions:**

- Organize menu items into logical categories.
- Define precise technical recipes for the kitchen staff.
- Link recipes to the ingredient inventory for future tracking.
- Keep a full audit record of every change (price, availability) made to the menu.

---

## 🖥️ System Interface

_Built with Google AI Studio_

Below are the concept screens representing the "top-down" design of the application:

**Dashboard**

![App Screen 1](./Stage%20A/Screenshots/App1.png)

**Menu Management**

![App Screen 2](./Stage%20A/Screenshots/App2.png)

**Live Menu View**

![App Screen 3](./Stage%20A/Screenshots/App3.png)

**Menu Analytics**

![App Screen 4](./Stage%20A/Screenshots/App4.png)

### 🔗 Interactive Prototype

The interactive application design built in Google AI Studio is accessible via the following link:
[**View the interactive Menu Management prototype**](https://aistudio.google.com/apps/fea1348c-0085-43f5-a3fc-40957a48e11b?showPreview=true&showAssistant=true)

---

## 📂 ERD and DSD Diagrams

### ERD (Entity-Relationship Diagram)

The ERD represents the conceptual logical entities and the relationships between them.

![ERD Diagram](./Stage%20A/ERD%20Menu%20Managment%20Department%205786.png)

### DSD (Data Schema Diagram)

The DSD (relational schema) shows the physical table structures, including primary and foreign keys.

![DSD Diagram](./Stage%20A/DSD%20Menu%20Managment%20Department%205786-Relational%20Schema.png)

---

## 🗃️ Data Structure Description

The database consists of **6 tables** designed to handle everything from high-level menu organization down to granular ingredient measurements.

### 1. MENU_CATEGORY

This table serves as the top-level organizational structure of the menu.

- **category_id (Primary Key):** auto-incremented unique integer (Serial) identifying each category.
- **category_name:** unique descriptive name (e.g., 'Main Courses', 'Beverages').
  - _Constraint:_ must be unique and contain at least 2 characters.
- **description (Optional):** short text describing the category contents.

### 2. INGREDIENT

Represents the raw materials available in the restaurant's inventory.

- **ingredient_id (Primary Key):** unique identifier for each raw ingredient.
- **ingredient_name:** ingredient name (e.g., 'Sea Salt', 'Organic Flour').
  - _Constraint:_ must be unique to prevent inventory duplicates.
- **unit:** standard measurement unit for this ingredient (e.g., 'kg', 'grams', 'liters', 'pieces').

### 3. MENU_ITEM

The central entity of the system, representing the dishes sold to customers.

- **menu_item_id (Primary Key):** unique identifier for each dish.
- **item_name:** commercial name of the dish.
  - _Constraint:_ must be unique.
- **price:** item selling price.
  - _Constraint:_ must be greater than 0.
- **description (Optional):** commercial description to be shown on the menu.
- **is_available:** boolean flag indicating whether the dish is currently orderable.
- **added_date:** date the item was first put on the menu.
  - _Constraint:_ cannot be in the future (<= current date).
- **calories (Optional):** total caloric value for nutritional info.
  - _Constraint:_ must be greater than or equal to 0.
- **category_id (Foreign Key):** links the item to its parent category.

### 4. RECIPE

An extension of a menu item providing the technical cooking data.

- **recipe_id (Primary Key):** unique identifier for the recipe.
- **instructions:** detailed step-by-step preparation instructions.
  - _Constraint:_ must contain at least 10 characters to ensure sufficient detail.
- **menu_item_id (Foreign Key / Unique):** links the recipe to exactly one menu item, maintaining a **1:1 relationship**.

### 5. RECIPE_INGREDIENT

An associative table that defines the specific composition of each recipe. It enables the many-to-many relationship between recipes and ingredients.

- **recipe_ingredient_id (Primary Key):** unique identifier for each composition row.
- **quantity:** exact ingredient quantity needed for the recipe.
  - _Constraint:_ must be greater than 0.
- **recipe_id (Foreign Key):** reference to the composed recipe.
- **ingredient_id (Foreign Key):** reference to the raw ingredient used.

### 6. MENU_CHANGE_LOG

An audit table tracking every administrative change made to the menu over time.

- **change_id (Primary Key):** unique identifier for the log record.
- **change_description (Optional):** explanation of what changed (e.g., 'Price update', 'Name fix').
- **change_date:** timestamp of when the change was made.
- **menu_item_id (Foreign Key):** reference to the specific menu item that changed.

---

## 🧠 Design Decisions

- **3NF Normalization:** the schema is fully normalized to third normal form to prevent data duplication and ensure integrity.
- **Identifying relationships:** we used identifying relationships for `Recipe` and `Log` because they cannot exist without a parent `Menu_Item`.
- **Data integrity:** we implemented `CHECK` constraints on price (>0), calories (>=0) and quantity (>0) to prevent logical data-entry errors.
- **Temporal tracking:** we included `added_date` and `change_date` to satisfy the requirement for meaningful date attributes.

---

## 📥 Data Insertion Methods

The database was populated with more than **41,000 records** using three different methods:

### ✅ Method A: Mockaroo (SQL scripts)

Used to generate 500 realistic records for categories, menu items and recipes.

![Mockaroo screenshot](./Stage%20A/Screenshots/Mockaroo.png)

![Mockaroo screenshot](./Stage%20A/Screenshots/Mockaroo_pgAdmin.png)

### ✅ Method B: Data import (CSV)

The `Ingredient` table was populated by importing an external `ingredients.csv` file using pgAdmin's import tool.

![pgAdmin import](./Stage%20A/Screenshots/Ingredient_csv.png)

![pgAdmin import](./Stage%20A/Screenshots/Ingredient_csv_IMPORT.png)

### ✅ Method C: Python script

A custom Python script was developed to generate high-volume data (**20,000 rows each**) for the associative table and the audit log.

![Python run](./Stage%20A/Screenshots/PythonScript.png)

![Python run](./Stage%20A/Screenshots/PythonScript_pgAdmin.png)

---

## 💾 Backup and Restore

To ensure project safety and portability, a full database backup was performed and tested.

1.  **Backup process:** a compressed `.tar` archive was created.

![Backup success](./Stage%20A/Screenshots/Backup.png)

2.  **Restore test:** the backup was successfully restored to a new database named `DB_Test_Restore`.

![Restore verification](./Stage%20A/Screenshots/Restore.png)

---

# 🚀 Stage B: Advanced Queries and Data Integrity

## 🔍 Comparative SELECT Queries

_Running each query in two versions for performance analysis._

### Query 1: Items added in 2024 with category names

**What it does:** this query identifies every dish introduced during 2024. It extracts the year from `added_date` and joins to show the category name instead of a numeric id.

**Version A (JOIN):**

```sql
SELECT mi.item_name, mi.price, mc.category_name, EXTRACT(YEAR FROM mi.added_date) AS year_added
FROM MENU_ITEM mi
JOIN MENU_CATEGORY mc ON mi.category_id = mc.category_id
WHERE EXTRACT(YEAR FROM mi.added_date) = 2024;
```

![Query 1 result](./Stage%20B/Screenshots/Select_1_VersA.png)

**Version B (scalar subquery):**

```sql
SELECT item_name, price,
       (SELECT category_name FROM MENU_CATEGORY mc WHERE mc.category_id = mi.category_id) AS category_name,
       EXTRACT(YEAR FROM added_date) AS year_added
FROM MENU_ITEM mi
WHERE EXTRACT(YEAR FROM added_date) = 2024;
```

![Query 1 result](./Stage%20B/Screenshots/Select_1_VersB.png)

**Efficiency comparison:** **Version A (JOIN)** is more efficient. In PostgreSQL, JOIN lets the optimizer use a "Hash Join" algorithm to process both tables in a single pass. Version B uses a "scalar subquery", forcing the engine to perform a separate lookup for every row in the menu_item table — performance degrades as data volume grows.

### Query 2: Ingredients used in more than 20 recipes

**What it does:** this query scans the 20,000-row RECIPE_INGREDIENT table to find "high-use" ingredients flexible enough to appear in more than 20 different dishes.

**Version A (GROUP BY / HAVING):**

```sql
SELECT i.ingredient_name, i.unit, COUNT(ri.recipe_id) AS total_recipes
FROM INGREDIENT i
JOIN RECIPE_INGREDIENT ri ON i.ingredient_id = ri.ingredient_id
GROUP BY i.ingredient_name, i.unit
HAVING COUNT(ri.recipe_id) > 20;
```

![Query 2 result](./Stage%20B/Screenshots/Select_2_VersA.png)

**Version B (scalar subquery):**

```sql
SELECT i.ingredient_name, i.unit,
       (SELECT COUNT(*) FROM RECIPE_INGREDIENT ri WHERE ri.ingredient_id = i.ingredient_id) AS total_recipes
FROM INGREDIENT i
WHERE (SELECT COUNT(*) FROM RECIPE_INGREDIENT ri WHERE ri.ingredient_id = i.ingredient_id) > 20;
```

![Query 2 result](./Stage%20B/Screenshots/Select_2_VersB.png)

**Efficiency comparison:** **Version A (GROUP BY / HAVING)** is preferable because it uses "Hash Aggregation", scanning the associative table only once to count every occurrence. Version B computes the count twice per row (once for the SELECT and once for the WHERE), leading to massive duplication.

### Query 3: Items priced above the average in their category

**What it does:** a business-analysis tool to find items that are expensive relative to their peers. It computes the average price of each category and filters dishes that exceed that value.

**Version A (derived table + JOIN):**

```sql
SELECT mi.item_name, mi.price, ROUND(sub.avg_cat_price, 2) AS category_average
FROM MENU_ITEM mi
JOIN (SELECT category_id, AVG(price) AS avg_cat_price FROM MENU_ITEM GROUP BY category_id) sub
  ON mi.category_id = sub.category_id
WHERE mi.price > sub.avg_cat_price;
```

![Query 3 result](./Stage%20B/Screenshots/Select_3_VersA.png)

**Version B (scalar subquery):**

```sql
SELECT mi.item_name, mi.price,
       (SELECT ROUND(AVG(price), 2) FROM MENU_ITEM mi2 WHERE mi2.category_id = mi.category_id) AS category_average
FROM MENU_ITEM mi
WHERE mi.price > (SELECT AVG(price) FROM MENU_ITEM mi3 WHERE mi3.category_id = mi.category_id);
```

![Query 3 result](./Stage%20B/Screenshots/Select_3_VersB.png)

**Efficiency comparison:** **Version A (derived table + JOIN)** is very efficient because it computes the average for each of the 500 categories exactly once. Version B is O(N²), running a full scan and average computation per dish — the worst-performing option.

### Query 4: Static items in 2026 (no changes)

**What it does:** this query identifies dishes that were stable and underwent no price or availability changes during 2026, by checking the absence of log records.

**Version A (NOT EXISTS):**

```sql
SELECT mi.item_name, mi.added_date, mi.price
FROM MENU_ITEM mi
WHERE NOT EXISTS (
    SELECT 1
    FROM MENU_CHANGE_LOG mcl
    WHERE mcl.menu_item_id = mi.menu_item_id
    AND EXTRACT(YEAR FROM mcl.change_date) = 2026
);
```

![Query 4 result](./Stage%20B/Screenshots/Select_4_VersA.png)

**Version B (LEFT JOIN / IS NULL):**

```sql
SELECT mi.item_name, mi.added_date, mi.price
FROM MENU_ITEM mi
LEFT JOIN MENU_CHANGE_LOG mcl ON mi.menu_item_id = mcl.menu_item_id
    AND EXTRACT(YEAR FROM mcl.change_date) = 2026
WHERE mcl.change_id IS NULL;
```

![Query 4 result](./Stage%20B/Screenshots/Select_4_VersB.png)

**Efficiency comparison:** **Version A (NOT EXISTS)** is faster in PostgreSQL because it uses "Anti-Join" logic. The engine stops looking for a specific item the moment it finds its first 2026 log record. Version B must join every item with every record first and then filter, using more memory and CPU.

---

## 📊 Additional SELECT Queries

### Query 5: Monthly update statistics

**What it does:** counts the total menu changes made in each month of 2024 to help management understand workload distribution.

```sql
SELECT EXTRACT(MONTH FROM change_date) AS month_num,
       TO_CHAR(change_date, 'Month') AS month_name,
       COUNT(*) AS updates_count
FROM MENU_CHANGE_LOG
WHERE EXTRACT(YEAR FROM change_date) = 2024
GROUP BY month_num, month_name
ORDER BY month_num;
```

![Query 5 result](./Stage%20B/Screenshots/Select_5.png)

### Query 6: Chef's technical sheet

**What it does:** joins four tables to produce a detailed cooking guide including item name, preparation instructions, specific ingredients and quantities for every cheap available dish.

```sql
SELECT mi.item_name, r.instructions, i.ingredient_name, ri.quantity, i.unit
FROM MENU_ITEM mi
JOIN RECIPE r ON mi.menu_item_id = r.menu_item_id
JOIN RECIPE_INGREDIENT ri ON r.recipe_id = ri.recipe_id
JOIN INGREDIENT i ON ri.ingredient_id = i.ingredient_id
WHERE mi.is_available = TRUE AND mi.price < 30
ORDER BY mi.item_name;
```

![Query 6 result](./Stage%20B/Screenshots/Select_6.png)

### Query 7: High-calorie categories report

**What it does:** ranks menu categories by the average caloric content of their dishes, providing data to design healthier menu options.

```sql
SELECT mc.category_name,
       ROUND(AVG(mi.calories), 0) AS avg_calories,
       COUNT(mi.menu_item_id) AS total_items
FROM MENU_CATEGORY mc
JOIN MENU_ITEM mi ON mc.category_id = mi.category_id
WHERE mi.calories IS NOT NULL
GROUP BY mc.category_name
HAVING COUNT(mi.menu_item_id) >= 1
ORDER BY avg_calories DESC
LIMIT 5;
```

![Query 7 result](./Stage%20B/Screenshots/Select_7.png)

### Query 8: Weekend changes audit

**What it does:** lists every change made on Fridays and Saturdays to monitor weekend administrative activity and meet security requirements.

```sql
SELECT mi.item_name, mcl.change_description,
       TO_CHAR(mcl.change_date, 'Day') AS day_name,
       mcl.change_date
FROM MENU_CHANGE_LOG mcl
JOIN MENU_ITEM mi ON mcl.menu_item_id = mi.menu_item_id
WHERE EXTRACT(DOW FROM mcl.change_date) IN (5, 6) -- 5=Friday, 6=Saturday
ORDER BY mcl.change_date DESC;
```

![Query 8 result](./Stage%20B/Screenshots/Select_8.png)

---

## 🗑️ DELETE Queries

### Delete 1: Administrative log archiving

**What it does:** removes change-log records older than two years to keep database performance up and free storage space.

```sql
DELETE FROM MENU_CHANGE_LOG
WHERE change_date < CURRENT_DATE - INTERVAL '2 years';
```

**Before:**

![Before delete 1](./Stage%20B/Screenshots/Delete_1_Bef.png)

**After:**

![After delete 1](./Stage%20B/Screenshots/Delete_1_Aft.png)

### Delete 2: Clean up empty categories

**What it does:** deletes menu categories that contain no dishes at all, ensuring an orderly and logical menu structure.

```sql
DELETE FROM MENU_CATEGORY
WHERE category_id NOT IN (SELECT DISTINCT category_id FROM MENU_ITEM);
```

**Before:**

![Before delete 2](./Stage%20B/Screenshots/Delete_2_Bef.png)

**After:**

![After delete 2](./Stage%20B/Screenshots/Delete_2_Aft.png)

### Delete 3: Simplify recipe ingredients

**What it does:** removes ingredient rows from recipes where the required quantity is below 0.005, simplifying technical sheets for the kitchen staff.

```sql
DELETE FROM RECIPE_INGREDIENT
WHERE quantity < 0.005;
```

**Before:**

![Before delete 3](./Stage%20B/Screenshots/Delete_3_Bef.png)

**After:**

![After delete 3](./Stage%20B/Screenshots/Delete_3_Aft.png)

## ✏️ UPDATE Queries

### Update 1: Beef inflation price adjustment

**What it does:** raises the price by 12% for every dish containing "Beef" as a recipe ingredient, in response to market cost fluctuations.

```sql
UPDATE MENU_ITEM
SET price = price * 1.12
WHERE menu_item_id IN (
    SELECT r.menu_item_id
    FROM RECIPE r
    JOIN RECIPE_INGREDIENT ri ON r.recipe_id = ri.recipe_id
    JOIN INGREDIENT i ON ri.ingredient_id = i.ingredient_id
    WHERE i.ingredient_name LIKE '%Beef%'
);
```

**Before:**

![Before update 1](./Stage%20B/Screenshots/Update_1_Bef.png)

**After:**

![After update 1](./Stage%20B/Screenshots/Update_1_Aft.png)

### Update 2: Seasonal BBQ availability cleanup

**What it does:** sets is_available to False for all items in the BBQ category that have not been updated in over two years.

```sql
UPDATE MENU_ITEM
SET is_available = FALSE
WHERE category_id IN (SELECT category_id FROM MENU_CATEGORY WHERE category_name LIKE '%BBQ%')
AND added_date < CURRENT_DATE - INTERVAL '2 years';
```

**Before:**

![Before update 2](./Stage%20B/Screenshots/Update_2_Bef.png)

**After:**

![After update 2](./Stage%20B/Screenshots/Update_2_Aft.png)

### Update 3: Normalize morning log descriptions

**What it does:** auto-fills empty log descriptions with a standard "Routine morning system check" note for every update made before 10:00 AM.

```sql
UPDATE MENU_CHANGE_LOG
SET change_description = 'Routine morning system check'
WHERE change_description IS NULL
AND EXTRACT(HOUR FROM change_date) < 10;
```

**Before:**

![Before update 3](./Stage%20B/Screenshots/Update_3_Bef.png)

**After:**

![After update 3](./Stage%20B/Screenshots/Update_3_Aft.png)

---

## 🛡️ Database Constraints and Changes

### Constraint 1: Standard measurement units

**What it does:** uses ALTER TABLE to restrict the `unit` column of the Ingredient table to a predefined list of culinary units (kg, grams, ml, etc.), preventing typos on data entry.

```sql
ALTER TABLE INGREDIENT ADD CONSTRAINT check_unit_standard
CHECK (unit IN ('kg', 'grams', 'ml', 'liters', 'pieces', 'oz'));
```

**Violation test:**

```sql
INSERT INTO INGREDIENT (ingredient_name, unit)
VALUES ('Test Ingredient', 'box');
```

![Constraint 1 error](./Stage%20B/Screenshots/New_Constraint_1.png)

### Constraint 2: Price safety cap ($500)

**What it does:** enforces a $500 price ceiling for every menu item to prevent catastrophic typos (e.g., $1000 instead of $10.00).

```sql
ALTER TABLE MENU_ITEM ADD CONSTRAINT check_max_price CHECK (price < 500);
```

**Violation test:**

```sql
INSERT INTO MENU_ITEM (item_name, price, is_available, added_date, category_id)
VALUES ('Gold Burger', 650.00, TRUE, CURRENT_DATE, 1);
```

![Constraint 2 error](./Stage%20B/Screenshots/New_Constraint_2.png)

### Constraint 3: Minimum item-name length

**What it does:** ensures every dish name in `MENU_ITEM` is at least 3 characters long. This prevents non-descriptive placeholders (like "A" or "TBD") and keeps the customer menu professional.

```sql
ALTER TABLE MENU_ITEM ADD CONSTRAINT check_item_name_length CHECK (LENGTH(item_name) >= 3);
```

**Violation test:**

```sql
INSERT INTO MENU_ITEM (item_name, price, is_available, added_date, category_id)
VALUES ('A', 15.00, TRUE, CURRENT_DATE, 1);
```

![Constraint 3 error](./Stage%20B/Screenshots/New_Constraint_3.png)

### Constraint 4: Historical log-date validation

**What it does:** verifies that no `MENU_CHANGE_LOG` record is dated before January 1, 2020 (the system launch year). This preserves historical integrity by preventing logs with impossibly early dates from being recorded by mistake.

```sql
ALTER TABLE MENU_CHANGE_LOG ADD CONSTRAINT check_valid_log_date
CHECK (change_date >= '2020-01-01');
```

**Violation test:**

```sql
INSERT INTO MENU_CHANGE_LOG (change_description, change_date, menu_item_id)
VALUES ('Legacy change', '1995-01-01', 1);
```

![Constraint 4 error](./Stage%20B/Screenshots/New_Constraint_4.png)

---

## 🔄 Transaction Control (Rollback & Commit)

### 🔙 ROLLBACK transaction

**What it does:** demonstrates using the ROLLBACK command to cancel changes made during a transaction. This ensures data integrity by letting users discard erroneous or unwanted changes before they are permanently saved. Our example: simulating an admin error — an unintended $50 increase across the whole menu.

```sql
-- Step 1: Baseline check — view the original prices of the first 5 items
SELECT menu_item_id, item_name, price
FROM MENU_ITEM
ORDER BY menu_item_id
LIMIT 5;

-- Step 2: Start the transaction
BEGIN;

-- Step 3: Simulate the error (unintended price raise)
UPDATE MENU_ITEM
SET price = price + 50;

-- Step 4: Verify the "distorted" state
-- Prices are now inflated.
SELECT menu_item_id, item_name, price
FROM MENU_ITEM
ORDER BY menu_item_id
LIMIT 5;

-- Step 5: Cancel the transaction and revert the changes
ROLLBACK;

-- Step 6: Final check — verify prices are back to their original values
SELECT menu_item_id, item_name, price
FROM MENU_ITEM
ORDER BY menu_item_id
LIMIT 5;
```

**Original state:** - _prices are correct._

![Rollback proof](./Stage%20B/Screenshots/Rollback_1.png)

**State after UPDATE (before ROLLBACK):** - _prices are inflated._

![Rollback proof](./Stage%20B/Screenshots/Rollback_2.png)

**After ROLLBACK:** - _prices back to normal._

![Rollback proof](./Stage%20B/Screenshots/Rollback_3.png)

### ✅ COMMIT transaction

**What it does:** demonstrates using the COMMIT command to permanently save changes made during a transaction. Our example: management applies a permanent +100 calorie adjustment for nutritional updates.

```sql
-- Step 1: Baseline check — view current calorie counts of the first 5 items
SELECT menu_item_id, item_name, calories
FROM MENU_ITEM
WHERE calories IS NOT NULL
ORDER BY menu_item_id
LIMIT 5;

-- Step 2: Start the transaction
BEGIN;

-- Step 3: Apply the update (nutritional adjustment)
UPDATE MENU_ITEM
SET calories = calories + 100
WHERE calories IS NOT NULL;

-- Step 4: Verify the "distorted" state inside the transaction
SELECT menu_item_id, item_name, calories
FROM MENU_ITEM
WHERE calories IS NOT NULL
ORDER BY menu_item_id
LIMIT 5;

-- Step 5: Persist the changes permanently to the database
COMMIT;

-- Step 6: Final check — confirm the +100 calories adjustment is persisted
SELECT menu_item_id, item_name, calories
FROM MENU_ITEM
WHERE calories IS NOT NULL
ORDER BY menu_item_id
LIMIT 5;
```

**Original state:** - _calorie counts are correct._

![Commit proof](./Stage%20B/Screenshots/Commit_1.png)

**State after UPDATE (before COMMIT):** - _calorie counts increased._

![Commit proof](./Stage%20B/Screenshots/Commit_2.png)

**After COMMIT:** - _changes permanently saved to the database._

![Commit proof](./Stage%20B/Screenshots/Commit_3.png)

---

## 💾 Backup and Restore - Stage B

Final backup of the stage in `.tar` format.

![Backup 2](./Stage%20B/Screenshots/Backup2.png)

---

# 🔗 Stage C: Integration and Views

## 🧩 Integration Overview

In this stage we performed an **integration using Method A (Fusion)**. We received a backup of another team's system — **Kitchen Operations** — and merged it with our own system — **Menu Management** — into a single unified database.

The two departments complement each other in the real world: our department defines **which dishes exist** (menu, recipes, ingredients), while the Kitchen Operations department records the **actual execution** (which chefs prepared dishes, at which stations, hygiene inspections).

The received system contains **6 entities**:

| Table | Description |
|---|---|
| `kitchen_station` | Kitchen work stations |
| `chef` | Chefs (including hire date and station assignment) |
| `kitchen_order` | Kitchen orders |
| `food_prep_log` | Food preparation log (20,000+ records) |
| `hygiene_inspection` | Hygiene inspections |
| `preparation_task` | Preparation tasks |

---

## 🔄 Reverse Engineering Algorithm

From the received backup (a `.sql` file with `CREATE TABLE` statements and data) we reconstructed the DSD, and from it performed **Reverse Engineering** to produce the ERD. The algorithm:

```
INPUT  : set of tables with columns, primary keys (PK) and foreign keys (FK).
OUTPUT : ERD diagram (entities, attributes, relationships, cardinalities).

STEP 1 — Classify each table:
  (a) Associative table (M:N):
       IF the PK is composed entirely of FKs (two or more FKs)
       => NOT an entity, but an M:N relationship.
  (b) Weak entity:
       IF the PK includes an FK to another table (partially borrowed key)
       => weak entity, connected via an identifying relationship.
  (c) Strong entity:
       OTHERWISE (PK = own standalone identifier) => strong entity.

STEP 2 — Create one entity per table of type (b) or (c).
        Non-FK columns become attributes; the PK becomes the identifier.

STEP 3 — Handle FKs that are not part of the PK:
        Each FK = a 1:N relationship. "1" side = referenced table;
        "N" side = table holding the FK.

STEP 4 — Handle associative tables (1a):
        Create an M:N relationship between the referenced entities;
        remaining columns become attributes of the relationship.

STEP 5 — Determine cardinality / participation:
        FK NOT NULL => total participation. FK nullable => partial participation.
        FK UNIQUE   => the relationship becomes 1:1.

STEP 6 — Give each relationship a meaningful (verb) name.
```

**Applied result:** in all 6 tables of the received department, the PK is a standalone identifier — no PK composed of FKs and no borrowed PK. Conclusion: **6 strong entities connected by 7 one-to-many relationships**, with no M:N and no weak entities (unlike our own system, which contains the weak entity `RECIPE` and the associative table `RECIPE_INGREDIENT`).

---

## 🖼️ Stage C Diagrams

**DSD of the new department (Kitchen):**

![Kitchen DSD](./Stage%20C/DSD_kitchen_received.png)

**ERD of the new department (reverse-engineering result):**

![Kitchen ERD](./Stage%20C/ERD_kitchen_received.png)

**Integrated ERD (after merging — 12 entities):**

![Integrated ERD](./Stage%20C/ERD_integrated.png)

**DSD after integration:**

![Integrated DSD](./Stage%20C/DSD_after_integration.png)

---

## 🧠 Integration Decisions

1. **Junction point = `MENU_ITEM`.** Both departments share the concept of a "dish". In the received `food_prep_log` table, the `menu_item_id` column was a free integer **without an FK**, pointing at a dish that did not exist on their side. This is the only natural and semantic junction point.
2. **No entity merging.** The departments are complementary (menu design vs. kitchen execution), not overlapping, so all 12 entities are kept.
3. **No name collisions.** Our tables (`menu_*`, `recipe*`, `ingredient`) and theirs (`kitchen_*`, `chef`, `food_prep_log`, etc.) have distinct names — no renaming needed.
4. **`kitchen_order.order_id` stays a free attribute.** It references a customer order, a concept absent from both departments — so no bridge is possible on that side.
5. **Key-generation strategies preserved.** Our tables use `SERIAL`, theirs use `GENERATED BY DEFAULT AS IDENTITY` — each kept as is.
6. **Data reconciliation.** Every `menu_item_id` in `food_prep_log` must reference an existing row in our `MENU_ITEM`, otherwise the FK creation would fail. Check: our `MENU_ITEM` contains ids `1..500`, while `food_prep_log.menu_item_id` ranges only within `1..100`. Therefore **all references are valid** and no reconciliation was required — the verification query returned `orphan_menu_item_refs = 0`.
7. **Representing the 1:1 relationship between `RECIPE` and `MENU_ITEM`.** The 1:1 between `RECIPE` and `MENU_ITEM` is implemented in reality with the foreign key `menu_item_id` in the `RECIPE` table (declared `NOT NULL UNIQUE`). In the ERDPlus tool, due to a tool limitation, the same relationship is shown with the foreign key on the `MENU_ITEM` side — both forms are fully equivalent for a 1:1 relationship, expressing the same "one-to-one" constraint.

---

## ⚙️ Integration Process and Commands

The integration was done in two steps, **without recreating any existing table** (as required):

**1. Restore the received backup into the existing database.** The original file was UTF-16 encoded and contained `OWNER TO "myUser"` commands (a role that does not exist on our side). We therefore converted it to UTF-8 and removed the `OWNER` lines, then restored:

```bash
docker cp backup_kitchen_utf8.sql PostgreSQL_DB:/tmp/kitchen.sql
docker exec PostgreSQL_DB psql -U MyUser -d DB5786David -f /tmp/kitchen.sql
```

After the restore we had **12 tables** sitting side by side (6 menu + 6 kitchen), including `food_prep_log` with 20,010 records.

**2. Run `Integrate.sql`** — create the **bridge** using `ALTER TABLE` commands only:

```sql
-- Turn menu_item_id into a real FK pointing at our menu
ALTER TABLE food_prep_log
    ADD CONSTRAINT fk_food_prep_log_menu_item
    FOREIGN KEY (menu_item_id) REFERENCES menu_item (menu_item_id)
    ON DELETE CASCADE;

ALTER TABLE food_prep_log ALTER COLUMN menu_item_id SET NOT NULL;

CREATE INDEX idx_food_prep_log_menu_item ON food_prep_log (menu_item_id);
```

`ON DELETE CASCADE` was chosen for consistency with our existing log table (`menu_change_log`): when a dish is deleted from the menu, the related kitchen preparation records are deleted as well.

**Post-integration verification:** all 12 tables exist, and the constraint `fk_food_prep_log_menu_item` was successfully created. In addition, **all Stage B queries were re-run on the integrated database and executed without errors** (8 SELECT queries + 3 DELETE + 3 UPDATE, the latter inside a transaction with ROLLBACK to avoid modifying data).

---

## 👁️ Views

**Two views** were written, one from the perspective of each original department. Both views combine 3 tables, and the first exploits **the integration bridge**.

### View 1 (Menu-management perspective) — `v_menu_kitchen_activity`

**Description:** for every menu dish, the view shows how the kitchen actually uses it — how many times it was prepared, the average preparation time and the last preparation date, together with category and price. Uses `LEFT JOIN` so dishes that were never prepared still appear (with 0). Combines `menu_item` + `menu_category` + `food_prep_log` (the bridge).

```sql
CREATE OR REPLACE VIEW v_menu_kitchen_activity AS
SELECT mi.menu_item_id, mi.item_name, mc.category_name, mi.price, mi.is_available,
       COUNT(fpl.log_id) AS times_prepared,
       ROUND(AVG(fpl.preparation_time), 1) AS avg_prep_time,
       MAX(fpl.prep_date) AS last_prepared
FROM menu_item mi
JOIN menu_category mc ON mi.category_id = mc.category_id
LEFT JOIN food_prep_log fpl ON fpl.menu_item_id = mi.menu_item_id
GROUP BY mi.menu_item_id, mi.item_name, mc.category_name, mi.price, mi.is_available;
```

**`SELECT *` sample (10 rows):**

```text
 menu_item_id |          item_name          |        category_name        | price  | is_available | times_prepared | avg_prep_time | last_prepared
--------------+-----------------------------+-----------------------------+--------+--------------+----------------+---------------+---------------
            1 | Table Cloth 90x90 White 1   | Dips & Spreads 68           | 107.77 | f            |            209 |          58.7 | 2026-02-24
            2 | Green Scrubbie Pad H.duty 2 | Baking Ingredients 308      |  23.70 | f            |            174 |          60.1 | 2026-02-28
            3 | Bread Base - Goodhearth 3   | Specialty Grains 125        |  79.03 | t            |            187 |          62.1 | 2026-02-28
            4 | Longos - Lasagna Beef 4     | Home Appliances 395         |  11.24 | f            |            223 |          64.8 | 2026-02-25
            5 | Creme De Cacao Mcguines 5   | Solar Power Accessories 264 |  34.17 | f            |            194 |          60.1 | 2026-02-28
            6 | Nut - Walnut, Chopped 6     | Camping Equipment 183       |  13.29 | f            |            193 |          67.7 | 2026-02-28
            7 | Glass Clear 8 Oz 7          | Car Cleaning 339            |  12.42 | t            |            198 |          60.7 | 2026-02-27
            8 | Tea - Herbal Orange Spice 8 | Fresh Mushrooms 237         |  39.76 | f            |            189 |          60.0 | 2026-02-27
            9 | Versatainer Nc - 888 9      | Whole Grain Breads 198      |  43.58 | f            |            193 |          64.5 | 2026-02-24
           10 | Chambord Royal 10           | Savory Breakfast Options 28 |  61.98 | f            |            184 |          59.7 | 2026-02-27
```

**Query 1 on the view — top 10 most-prepared dishes:**

```sql
SELECT item_name, category_name, times_prepared, avg_prep_time
FROM v_menu_kitchen_activity
ORDER BY times_prepared DESC
LIMIT 10;
```

```text
            item_name            |     category_name      | times_prepared | avg_prep_time
---------------------------------+------------------------+----------------+---------------
 Soup Campbells Turkey Veg. 72   | Healthy Snacks 444     |            237 |          59.1
 Muffin Carrot - Individual 41   | Dairy Spreads 202      |            229 |          56.8
 Cheese - Le Cheve Noir 11       | Mobile Accessories 151 |            228 |          61.8
 Flour - Semolina 36             | Journals 423           |            227 |          61.4
 Mousse - Mango 86               | Frozen Meals 485       |            226 |          59.7
 ...
```

**Query 2 on the view — available dishes that have never been prepared (removal candidates):**

```sql
SELECT item_name, category_name, price
FROM v_menu_kitchen_activity
WHERE times_prepared = 0 AND is_available = TRUE
ORDER BY price DESC
LIMIT 10;
```

```text
             item_name             |         category_name          | price
-----------------------------------+--------------------------------+--------
 Cheese - Mozzarella, Shredded 210 | Frozen Vegan Meals 175         | 111.85
 Wine - Chardonnay Mondavi 114     | Healthy Snacks 444             | 111.33
 Tabasco Sauce, 2 Oz 243           | Salsas and Dips 51             | 111.05
 ...
```

### View 2 (Kitchen-operations perspective) — `v_chef_workload`

**Description:** for every chef, the view shows their workload — assigned station, shift status, number of logged preparations and average preparation time. Combines `chef` + `kitchen_station` + `food_prep_log`.

```sql
CREATE OR REPLACE VIEW v_chef_workload AS
SELECT c.chef_id, c.first_name || ' ' || c.last_name AS chef_name,
       c.specialization, ks.station_name, c.is_on_shift,
       COUNT(fpl.log_id) AS total_preparations,
       ROUND(AVG(fpl.preparation_time), 1) AS avg_prep_time
FROM chef c
LEFT JOIN kitchen_station ks ON c.current_station_id = ks.station_id
LEFT JOIN food_prep_log fpl ON fpl.chef_id = c.chef_id
GROUP BY c.chef_id, c.first_name, c.last_name, c.specialization, ks.station_name, c.is_on_shift;
```

**`SELECT *` sample (10 rows):**

```text
 chef_id |            chef_name            | specialization |   station_name   | is_on_shift | total_preparations | avg_prep_time
---------+---------------------------------+----------------+------------------+-------------+--------------------+---------------
       1 | Clerissa Fallanche              | Butcher        | Saute Station    | t           |                418 |          63.3
       2 | Norby Grice                     | Poissonnier    | Grill Station    | f           |                388 |          63.5
       3 | De witt Murricanes              | Saucier        | Butcher Station  | f           |                402 |          63.2
       4 | Kore Bowdrey                    | Butcher        | Deep Fry Station | f           |                401 |          61.1
       5 | Mattias Sponer                  | Line Cook      | Pasta Station    | f           |                380 |          59.3
       6 | Luise Aumerle                   | Executive Chef | Soup Station     | f           |                401 |          62.3
       7 | Cornie Howick                   | Line Cook      | Grill Station    | t           |                430 |          60.8
       8 | Ailee Le Breton De La Vieuville | Barista        | Sushi Station    | t           |                429 |          60.9
       9 | Emlyn Vanetti                   | Saucier        | Butcher Station  | f           |                374 |          65.0
      10 | Hadlee Jeandillou               | Butcher        | Pastry Station   | t           |                382 |          61.1
```

**Query 1 on the view — top 10 busiest chefs:**

```sql
SELECT chef_name, station_name, total_preparations, avg_prep_time
FROM v_chef_workload
ORDER BY total_preparations DESC
LIMIT 10;
```

```text
            chef_name            |  station_name   | total_preparations | avg_prep_time
---------------------------------+-----------------+--------------------+---------------
 Norean Ocklin                   | Pastry Station  |                448 |          59.3
 Edyth Alliker                   | Sushi Station   |                439 |          58.2
 Cornie Howick                   | Grill Station   |                430 |          60.8
 Reece MacLoughlin               | Pasta Station   |                430 |          62.6
 Dewain Epp                      | Plating Station |                430 |          61.8
 ...
```

**Query 2 on the view — total load by station (number of chefs and total preparations):**

```sql
SELECT station_name, COUNT(*) AS chefs_count,
       SUM(total_preparations) AS station_total_preparations
FROM v_chef_workload
WHERE station_name IS NOT NULL
GROUP BY station_name
ORDER BY station_total_preparations DESC;
```

```text
   station_name   | chefs_count | station_total_preparations
------------------+-------------+----------------------------
 Grill Station    |           6 |                       2445
 Plating Station  |           8 |                       2424
 Pasta Station    |           7 |                       2377
 Beverage Station |           7 |                       2364
 ...
 Pizza Station    |           1 |                          0
```

---

## 💾 Backup - Stage C

An updated backup of the **integrated** database (12 tables + the bridge) was saved in `.tar` format under the name `backup3`.

```bash
docker exec PostgreSQL_DB pg_dump -U MyUser -d DB5786David -F t -f /tmp/backup3.tar
```

![Backup 3](./Stage%20C/Screenshots/Backup3.png)

---

# 🧬 Stage D: Programming (PL/pgSQL)

## 💡 Programming Overview

In this stage we wrote PL/pgSQL programs on the **extended** database (the 12 tables from Stage C). We wrote **2 functions, 2 procedures, 2 triggers (at least one on UPDATE) and 2 main programs** each calling one function and one procedure. The programs exploit the integration bridge (`food_prep_log.menu_item_id → menu_item`) and combine every required programming element: **implicit and explicit cursors, returning a Ref Cursor, DML commands, branching, loops, exceptions, and records**.

| File | Type | Main elements |
|---|---|---|
| `fn_menu_item_kitchen_stats.sql` | Function | Record, implicit cursor, branching, Exception |
| `fn_get_chef_preparations.sql` | Function | Ref Cursor, Exception |
| `sp_apply_category_price_increase.sql` | Procedure | DML (UPDATE), branching, Exception |
| `sp_archive_old_prep_logs.sql` | Procedure | Explicit cursor, loop, DML (DELETE), Exception |
| `trg_log_price_change.sql` | Trigger (UPDATE) | DML (INSERT), branching, OLD/NEW |
| `trg_maintain_times_prepared.sql` | Trigger (INSERT/DELETE) | TG_OP branching, DML (UPDATE) |
| `main_program_1.sql` | Main program | Calls a procedure + a function |
| `main_program_2.sql` | Main program | Calls a procedure + a function (Ref Cursor) |

---

## 🔧 Table Changes - AlterTable

For the programs we added a `times_prepared` counter column to the `menu_item` table, automatically maintained by the trigger `trg_maintain_times_prepared`. All changes were saved in `AlterTable.sql`:

```sql
ALTER TABLE menu_item ADD COLUMN IF NOT EXISTS times_prepared INTEGER NOT NULL DEFAULT 0;

UPDATE menu_item mi
SET times_prepared = COALESCE((SELECT COUNT(*) FROM food_prep_log f
                               WHERE f.menu_item_id = mi.menu_item_id), 0);

ALTER TABLE menu_item ADD CONSTRAINT chk_times_prepared_non_negative CHECK (times_prepared >= 0);
```

Execution: `ALTER TABLE` + `UPDATE 500` (populating the counter for all 500 items).

---

## ⚙️ Functions

### Function 1 — `fn_menu_item_kitchen_stats(p_menu_item_id)`

**Description:** for a given menu item, returns a "fact sheet" combining menu data (name, category, price) with kitchen data (how many times prepared, average preparation time) and a computed popularity label. Uses a **Record**, an **implicit cursor** (SELECT INTO), **branching** to set popularity, and raises an **Exception** if the item does not exist.

```sql
CREATE OR REPLACE FUNCTION fn_menu_item_kitchen_stats(p_menu_item_id INTEGER)
RETURNS TABLE (item_name VARCHAR, category_name VARCHAR, price NUMERIC,
               times_prepared INTEGER, avg_prep_time NUMERIC, popularity_label TEXT)
LANGUAGE plpgsql AS $$
DECLARE rec RECORD; v_label TEXT;
BEGIN
    SELECT mi.item_name, mc.category_name, mi.price, mi.times_prepared,
           ROUND(AVG(f.preparation_time), 1) AS avg_pt
    INTO rec
    FROM menu_item mi
    JOIN menu_category mc ON mi.category_id = mc.category_id
    LEFT JOIN food_prep_log f ON f.menu_item_id = mi.menu_item_id
    WHERE mi.menu_item_id = p_menu_item_id
    GROUP BY mi.item_name, mc.category_name, mi.price, mi.times_prepared;

    IF NOT FOUND THEN
        RAISE EXCEPTION 'Menu item % does not exist', p_menu_item_id;
    END IF;

    IF rec.times_prepared = 0 THEN v_label := 'Never prepared';
    ELSIF rec.times_prepared < 100 THEN v_label := 'Low';
    ELSIF rec.times_prepared < 200 THEN v_label := 'Medium';
    ELSE v_label := 'High'; END IF;

    RETURN QUERY SELECT rec.item_name, rec.category_name, rec.price,
                        rec.times_prepared, rec.avg_pt, v_label;
END; $$;
```

**Proof of execution — normal call:**
```text
SELECT * FROM fn_menu_item_kitchen_stats(1);

         item_name         |   category_name   | price  | times_prepared | avg_prep_time | popularity_label
---------------------------+-------------------+--------+----------------+---------------+------------------
 Table Cloth 90x90 White 1 | Dips & Spreads 68 | 107.77 |            209 |          58.7 | High
```

**Proof of execution — exception raised (item does not exist):**
```text
SELECT * FROM fn_menu_item_kitchen_stats(999999);

ERROR:  Menu item 999999 does not exist
CONTEXT: PL/pgSQL function fn_menu_item_kitchen_stats(integer) line 21 at RAISE
```

### Function 2 — `fn_get_chef_preparations(p_chef_id)`

**Description:** returns a **Ref Cursor** over every preparation logged by a given chef, enriched with the dish names (kitchen↔menu bridge). Raises an **Exception** if the chef does not exist.

```sql
CREATE OR REPLACE FUNCTION fn_get_chef_preparations(p_chef_id INTEGER)
RETURNS refcursor
LANGUAGE plpgsql AS $$
DECLARE v_exists BOOLEAN; v_cursor refcursor := 'chef_prep_cursor';
BEGIN
    SELECT EXISTS (SELECT 1 FROM chef WHERE chef_id = p_chef_id) INTO v_exists;
    IF NOT v_exists THEN
        RAISE EXCEPTION 'Chef % does not exist', p_chef_id;
    END IF;

    OPEN v_cursor FOR
        SELECT f.log_id, mi.item_name, f.preparation_time, f.prep_date
        FROM food_prep_log f
        JOIN menu_item mi ON mi.menu_item_id = f.menu_item_id
        WHERE f.chef_id = p_chef_id
        ORDER BY f.prep_date DESC;
    RETURN v_cursor;
END; $$;
```

**Proof of execution (in the same transaction):**
```text
BEGIN;
SELECT fn_get_chef_preparations(1);   -- returns 'chef_prep_cursor'
FETCH 5 IN chef_prep_cursor;

 log_id |            item_name            | preparation_time | prep_date
--------+---------------------------------+------------------+------------
  14504 | Milk - Condensed 34             |               58 | 2026-02-27
  13411 | Chinese Foods - Chicken Wing 23 |               38 | 2026-02-26
  17259 | Sauce - Soya, Light 87          |                6 | 2026-02-25
  12822 | Sardines 55                     |               80 | 2026-02-25
   9220 | Bread - Bagels, Plain 52        |               97 | 2026-02-25
```

---

## ⚙️ Procedures

### Procedure 1 — `sp_apply_category_price_increase(p_category_id, p_percent)`

**Description:** raises the prices of every item in a given category by a given percent. Includes **validation + branching + Exception** (invalid percent / nonexistent category), a **DML (UPDATE)** command, and reports how many rows were updated. Every price update also fires the `trg_log_price_change` trigger.

```sql
CREATE OR REPLACE PROCEDURE sp_apply_category_price_increase(
    p_category_id INTEGER, p_percent NUMERIC)
LANGUAGE plpgsql AS $$
DECLARE v_cat_name VARCHAR; v_count INTEGER;
BEGIN
    IF p_percent <= 0 OR p_percent > 100 THEN
        RAISE EXCEPTION 'Invalid percent %, must be between 0 and 100', p_percent;
    END IF;
    SELECT category_name INTO v_cat_name FROM menu_category WHERE category_id = p_category_id;
    IF NOT FOUND THEN
        RAISE EXCEPTION 'Category % does not exist', p_category_id;
    END IF;
    UPDATE menu_item SET price = ROUND(price * (1 + p_percent / 100.0), 2)
    WHERE category_id = p_category_id;
    GET DIAGNOSTICS v_count = ROW_COUNT;
    RAISE NOTICE 'Applied % percent increase to % item(s) in category "%"',
                 p_percent, v_count, v_cat_name;
END; $$;
```

**Proof of execution (also showing the `trg_log_price_change` trigger kicking in):**
```text
CALL sp_apply_category_price_increase(68, 10);
NOTICE:  Applied 10 percent increase to 3 item(s) in category "Dips & Spreads 68"

SELECT change_description FROM menu_change_log WHERE menu_item_id=1 ORDER BY change_id DESC LIMIT 2;
          change_description
--------------------------------------
 Price changed from 107.77 to 118.55     <-- auto-created by the trigger
 Changed display name on digital menu
```

### Procedure 2 — `sp_archive_old_prep_logs(p_cutoff_date)`

**Description:** deletes (archives) every `food_prep_log` record older than a cutoff date, using an **explicit cursor** declared `FOR UPDATE`, a **loop**, and a **DML (DELETE ... WHERE CURRENT OF)** command. Includes an **Exception block** with re-raise. Each deletion fires the `trg_maintain_times_prepared` trigger.

```sql
CREATE OR REPLACE PROCEDURE sp_archive_old_prep_logs(p_cutoff_date DATE)
LANGUAGE plpgsql AS $$
DECLARE
    cur_old CURSOR FOR
        SELECT log_id, menu_item_id, prep_date FROM food_prep_log
        WHERE prep_date < p_cutoff_date FOR UPDATE;
    rec RECORD; v_deleted INTEGER := 0;
BEGIN
    IF p_cutoff_date > CURRENT_DATE THEN
        RAISE EXCEPTION 'Cutoff date % cannot be in the future', p_cutoff_date;
    END IF;
    OPEN cur_old;
    LOOP
        FETCH cur_old INTO rec;
        EXIT WHEN NOT FOUND;
        DELETE FROM food_prep_log WHERE CURRENT OF cur_old;
        v_deleted := v_deleted + 1;
    END LOOP;
    CLOSE cur_old;
    RAISE NOTICE 'Archived (deleted) % preparation log(s) older than %', v_deleted, p_cutoff_date;
EXCEPTION WHEN OTHERS THEN
    RAISE NOTICE 'Error during archive: %', SQLERRM;
    RAISE;
END; $$;
```

**Proof of execution (inside a transaction with ROLLBACK to avoid altering the data):**
```text
BEGIN;
CALL sp_archive_old_prep_logs(DATE '2025-02-01');
NOTICE:  Archived (deleted) 1459 preparation log(s) older than 2025-02-01
ROLLBACK;
```

---

## ⚡ Triggers

### Trigger 1 — `trg_log_price_change` (AFTER UPDATE on `menu_item`)

**Description:** the mandatory UPDATE trigger. Every time a menu item's price is updated, a tracking row is automatically written to `menu_change_log` (old price → new). Uses **branching** (only when the price actually changed), **OLD/NEW**, and a **DML (INSERT)** command.

```sql
CREATE OR REPLACE FUNCTION trg_fn_log_price_change()
RETURNS TRIGGER LANGUAGE plpgsql AS $$
BEGIN
    IF NEW.price IS DISTINCT FROM OLD.price THEN
        INSERT INTO menu_change_log (change_description, change_date, menu_item_id)
        VALUES (format('Price changed from %s to %s', OLD.price, NEW.price),
                CURRENT_TIMESTAMP, NEW.menu_item_id);
    END IF;
    RETURN NEW;
END; $$;

CREATE TRIGGER trg_log_price_change AFTER UPDATE ON menu_item
FOR EACH ROW EXECUTE FUNCTION trg_fn_log_price_change();
```

**Proof of execution:** see the Procedure 1 output above — after the price update, the row `Price changed from 107.77 to 118.55` was automatically created in `menu_change_log`. Database verification (pgAdmin): the new row (`change_id 20005`) was created by the trigger with today's date, without any manual write.

![Trigger proof — automatic price-change log](./Stage%20D/Screenshots/picture_2.png)

### Trigger 2 — `trg_maintain_times_prepared` (AFTER INSERT/DELETE on `food_prep_log`)

**Description:** keeps the `menu_item.times_prepared` counter in sync with the kitchen log: a new preparation → +1; a deleted record → −1. Uses **branching on `TG_OP`** and a **DML (UPDATE)** command.

```sql
CREATE OR REPLACE FUNCTION trg_fn_maintain_times_prepared()
RETURNS TRIGGER LANGUAGE plpgsql AS $$
BEGIN
    IF TG_OP = 'INSERT' THEN
        UPDATE menu_item SET times_prepared = times_prepared + 1
        WHERE menu_item_id = NEW.menu_item_id;
        RETURN NEW;
    ELSIF TG_OP = 'DELETE' THEN
        UPDATE menu_item SET times_prepared = times_prepared - 1
        WHERE menu_item_id = OLD.menu_item_id;
        RETURN OLD;
    END IF;
    RETURN NULL;
END; $$;

CREATE TRIGGER trg_maintain_times_prepared AFTER INSERT OR DELETE ON food_prep_log
FOR EACH ROW EXECUTE FUNCTION trg_fn_maintain_times_prepared();
```

**Proof of execution (INSERT increases the counter, then ROLLBACK):**
```text
BEGIN;
SELECT times_prepared AS before FROM menu_item WHERE menu_item_id=1;   -->  209
INSERT INTO food_prep_log (chef_id, menu_item_id, preparation_time, prep_date)
VALUES (1,1,30,CURRENT_DATE);
SELECT times_prepared AS after FROM menu_item WHERE menu_item_id=1;    -->  210
ROLLBACK;
```

---

## 🚀 Main Programs

### Main program 1 — `main_program_1.sql`

**Description:** calls **one procedure + one function**: first `sp_apply_category_price_increase` (raising the prices of item 1's category by 10%), then `fn_menu_item_kitchen_stats` to display the updated fact sheet of item 1.

```sql
DO $$
DECLARE v_item_id INTEGER := 1; v_cat_id INTEGER; rec RECORD;
BEGIN
    SELECT category_id INTO v_cat_id FROM menu_item WHERE menu_item_id = v_item_id;
    RAISE NOTICE '=== MAIN PROGRAM 1 : item % (category %) ===', v_item_id, v_cat_id;
    CALL sp_apply_category_price_increase(v_cat_id, 10);
    FOR rec IN SELECT * FROM fn_menu_item_kitchen_stats(v_item_id) LOOP
        RAISE NOTICE 'Item: % | Category: % | Price: % | Prepared % time(s) | Avg time: % | Popularity: %',
            rec.item_name, rec.category_name, rec.price, rec.times_prepared, rec.avg_prep_time, rec.popularity_label;
    END LOOP;
END; $$;
```

**Proof of execution:**
```text
NOTICE:  === MAIN PROGRAM 1 : item 1 (category 68) ===
NOTICE:  Applied 10 percent increase to 3 item(s) in category "Dips & Spreads 68"
NOTICE:  Item: Table Cloth 90x90 White 1 | Category: Dips & Spreads 68 | Price: 118.55 | Prepared 209 time(s) | Avg time: 58.7 | Popularity: High
```

**Database verification (pgAdmin):** item 1's price was updated to `118.55` (a 10% raise from 107.77), and the new `times_prepared` column shows 209 — proof that the procedure and the schema change were actually persisted to the database.

![Database-change proof — price and preparation counter](./Stage%20D/Screenshots/picture_1.png)

### Main program 2 — `main_program_2.sql`

**Description:** calls **one procedure + one function**: first `sp_archive_old_prep_logs` (a safe, old cutoff date), then consumes the **Ref Cursor** returned from `fn_get_chef_preparations` and prints chef 1's first 5 preparations.

```sql
DO $$
DECLARE v_cursor refcursor; rec RECORD; v_count INTEGER := 0;
BEGIN
    RAISE NOTICE '=== MAIN PROGRAM 2 : archive old logs + chef #1 preparations ===';
    CALL sp_archive_old_prep_logs(DATE '2024-01-01');
    v_cursor := fn_get_chef_preparations(1);
    LOOP
        FETCH v_cursor INTO rec;
        EXIT WHEN NOT FOUND;
        v_count := v_count + 1;
        RAISE NOTICE 'Log %: % | % min | %', rec.log_id, rec.item_name, rec.preparation_time, rec.prep_date;
        EXIT WHEN v_count >= 5;
    END LOOP;
    CLOSE v_cursor;
    RAISE NOTICE 'Displayed % preparation(s) for chef #1', v_count;
END; $$;
```

**Proof of execution:**
```text
NOTICE:  === MAIN PROGRAM 2 : archive old logs + chef #1 preparations ===
NOTICE:  Archived (deleted) 0 preparation log(s) older than 2024-01-01
NOTICE:  Log 14504: Milk - Condensed 34 | 58 min | 2026-02-27
NOTICE:  Log 13411: Chinese Foods - Chicken Wing 23 | 38 min | 2026-02-26
NOTICE:  Log 17259: Sauce - Soya, Light 87 | 6 min | 2026-02-25
NOTICE:  Log 12822: Sardines 55 | 80 min | 2026-02-25
NOTICE:  Log 9220: Bread - Bagels, Plain 52 | 97 min | 2026-02-25
NOTICE:  Displayed 5 preparation(s) for chef #1
```

---

## 💾 Backup - Stage D

An updated backup of the database (including the `times_prepared` column, the functions, the procedures and the triggers) was saved in `.tar` format under the name `backup4`.

```bash
docker exec PostgreSQL_DB pg_dump -U MyUser -d DB5786David -F t -f /tmp/backup4.tar
```

![Backup 4](./Stage%20D/Screenshots/Backup4.png)

---

# 🖥️ Stage E: Graphical User Interface (GUI)

## 🎯 GUI Overview

In this stage we built a **desktop application** with a graphical interface connected to the integrated database (the 12 tables from Stages A–D). The app gives full access to every table with **4 CRUD operations** (read, create, update, delete), and also runs Stage B queries and Stage D programs (functions / procedures) directly from the screens.

**Key principles implemented:**
- **No IDs shown.** In every table, instead of a foreign-key value, the value it points to is displayed (e.g., instead of `category_id = 68`, `"Dips & Spreads 68"` is shown).
- **Update flow:** the user selects a record (providing the key), the system **automatically loads the rest of the fields**, then the user edits and saves.
- **Foreign keys are picked from name dropdowns** (combobox), so the user never needs to know internal ids.
- **User-friendly display** with a dark theme, styled buttons and a navigation sidebar.

## 🛠️ Tools and Approach

| Component | Technology |
|---|---|
| Language | **Python 3.11** |
| GUI | **customtkinter** (modern Tkinter — dark theme, rounded corners) |
| Database connection | **psycopg2** (to `localhost:5432`) |

**Architecture (folder `Stage E/app`):**
- `main.py` — entry point: login screen, dashboard and navigation.
- `db.py` — database access layer (connection, fetch, DML, procedure calls).
- `schema.py` — metadata for the 12 tables: columns, keys, and how to display names instead of foreign keys.
- `crud_view.py` — **a single generic CRUD screen** that works for all 12 tables (including resolving foreign keys to names and the update flow).
- `programs_view.py` — screen to run Stage B queries and Stage D programs.

Working approach: the interface is **metadata-driven** — every table is described once in `schema.py`, and the generic CRUD screen automatically builds the grid, the forms, and the foreign-key dropdowns. That is how all 12 tables are supported with a single uniform codebase.

## 📖 Running Instructions

1. Make sure Docker is running and the database is up: `docker compose up -d`.
2. Install dependencies: `pip install -r requirements.txt` (inside `Stage E/app`).
3. Run: `python main.py`.
4. Log in with `MyUser` / `password` (actual PostgreSQL authentication).

(Full instructions in [`Stage E/HOW_TO_RUN.md`](./Stage%20E/HOW_TO_RUN.md).)

## 📸 Application Screenshots

**Login screen:**

![Login screen](./Stage%20E/Screenshots/login.png)

**Dashboard — navigation to all tables:**

![Dashboard](./Stage%20E/Screenshots/dashboard.png)

**Table screen (CRUD) — note: no ids visible, and the category is displayed as a name:**

![Table screen](./Stage%20E/Screenshots/menu_items.png)

**Update form — the user picks a record and the fields are loaded automatically:**

![Update form](./Stage%20E/Screenshots/edit_form.png)

**Queries & Programs screen — Stage B queries and Stage D programs:**

![Queries and programs](./Stage%20E/Screenshots/programs.png)
