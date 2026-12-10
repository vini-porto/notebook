Up to now, every database in this course has been built to run a business day to day: record an order, update a customer, store a grade. This week is about a second kind of database, one built to help people *understand* the business and make long-term decisions. The lecture covers [[OLTP]] vs [[OLAP]], what a [[Data Warehouse]] is, how its schemas differ from the normalized schemas of [[Week 9 - Normalization]], how data gets into it ([[ETL]]), and the tools people use to analyze it.

The lesson objectives from the slides:

- Explain the difference between
  - OLTP and OLAP processing
  - Data Warehouses, Data Marts, Data Lakes
- Explain why Data Warehouses are usually separate from operational databases
- Describe the common schemas used in Data Warehouses and how they differ from the schemas used in operational databases
- Define "Business Intelligence"
- Describe the common tools used to analyze data

```mermaid
mindmap
  root((Analytical Database Design))
    Operational vs Analytical
      OLTP
      OLAP
      Decision levels
    Data Warehouse
      Subject oriented
      Integrated
      Time variant
      Non-volatile
    Schemas
      Star
      Snowflake
      Fact constellation
      Facts and dimensions
      Surrogate keys and indexing
      Changing dimensions
    ETL
      Extraction
      Transformation
      Loading
    Data Marts and Data Lakes
    Business Intelligence
      Pivot tables
      SQL
```

## Two main types of database

The slides split databases into two families: **operational** and **analytical**.

### Operational databases

An [[Operational Database|operational database]] serves *day-to-day operational concerns*. It stores moment-to-moment data updates, for example recording new orders in an e-commerce system or tracking user activity on an LMS (like the course site you use for this class).

- Data is *dynamic* and constantly changing.
- There is a high volume of reads **and** writes.
- It is **highly normalized** to eliminate [[Modification Anomalies|modification problems]].
- It is part of an **online transaction processing ([[OLTP]])** system.

### Analytical databases

An [[Analytical Database|analytical database]] serves *high-level, long-term decision-making* purposes. It stores historical data and records how data changes over time. It may store **snapshots** of operational database data.

- Data is *static*: it rarely changes once inserted.
- There is a low volume of writes.
- It is **denormalized and highly indexed** to improve performance.
- It is part of an **online analytical processing ([[OLAP]])** system.

| | Operational (OLTP) | Analytical (OLAP) |
|---|---|---|
| Purpose | Day-to-day operations | Long-term decision making |
| Data stored | Current state, moment-to-moment updates | History, changes over time, snapshots |
| Data behaviour | Dynamic, constantly changing | Static, rarely changes once inserted |
| Workload | High volume of reads and writes | Low volume of writes, mostly reads |
| Design | Highly normalized | Denormalized and highly indexed |
| Example | Recording a new order | "Which region sold the most last year?" |

> [!important] The core idea of this lecture
> The two families are optimized for opposite jobs. OLTP is built so that *writing* is safe and correct. OLAP is built so that *reading and summarizing* large amounts of history is fast. That difference is why most of the rules from earlier weeks (normalize everything, keep indexes few) get turned around in a Data Warehouse.

### Decision making in business

The slides connect the two families to two levels of business decisions:

| | Low-level decisions | High-level decisions |
|---|---|---|
| Timeframe | Short | Long |
| Concern | Day-to-day operations | Business strategy and goals |
| Served by | OLTP systems (operational databases) | OLAP systems (analytical databases) |

> [!example] Same store, two kinds of decisions
> - Low-level: "Is the PS4 controller in stock right now so I can sell it to this customer?" The answer comes from the operational database.
> - High-level: "Should we stock more gaming accessories in Ontario next year?" The answer comes from years of sales history in the analytical database.

## Data Warehouse

The slides use the classic definition by Bill Inmon:

> [!note] Definition (Inmon 1996)
> "A **Data Warehouse** is a *subject-oriented*, *integrated*, *time-variant*, and *nonvolatile* collection of data in support of management's decision-making process."

Each of the four adjectives has its own slide.

### Subject oriented

The basic entities of a Data Warehouse are the **subjects** that are relevant to decision making, such as *product*, *customer* and *order*. Data that isn't relevant to decision making is left out. For example, user login information that doesn't matter for decisions is not included.

### Integrated

Data from **many sources and formats** is transformed into a **consistent structure** before being added to the Data Warehouse. OLTP databases are only *one* possible source. Emails, legacy databases, spreadsheets, flat files and so on can also be sources.

### Time-variant

The data is usually a **history of snapshots** of the data sources at regular points in time. This is different from OLTP, which usually stores only the *most recent state* of the data.

> [!example] Time-variant in practice
> The operational database says a product costs $41.99 today. The Data Warehouse can tell you it cost $35.99 in 2018, $39.99 in 2019 and $41.99 from 2020 onwards, so you can see how price changes affected sales.

### Non-volatile

Once data is in a Data Warehouse it **rarely changes**. Apart from the initial loading of data, Data Warehouses are primarily **read-only**.

| Property | In one sentence |
|---|---|
| Subject oriented | Organized around business subjects that matter for decisions; irrelevant data is left out |
| Integrated | Many sources and formats, cleaned into one consistent structure |
| Time-variant | Keeps a history of snapshots, not just the latest state |
| Non-volatile | Loaded, then mostly read; rarely updated |

> [!tip] Memory trick
> **S-I-T-N**: "**S**ubjects **I**n **T**ime, **N**ever changing." Subject oriented, Integrated, Time-variant, Non-volatile.

### Why keep the warehouse separate from the operational database?

The lecture objectives ask why Data Warehouses are usually separate from operational databases. The answer follows from the slides above:

- They need **opposite designs**: the operational database is highly normalized for safe writes, while the warehouse is denormalized and heavily indexed for fast reads. One schema can't be both.
- The warehouse **integrates many sources** (emails, spreadsheets, legacy systems), not only the operational database.
- The warehouse keeps **history**, while the operational database keeps only the current state.
- Big analytical queries over years of history would compete with the high volume of everyday reads and writes the operational system has to handle.

### Data Warehouse software

Many Data Warehouse platforms are available commercially, and all the major cloud providers have one:

| Platform | Data Warehouse product |
|---|---|
| Amazon | Redshift |
| Google | BigQuery |
| Microsoft | Synapse |
| Oracle | Oracle Autonomous Data Warehouse |
| Snowflake | Snowflake |

> [!important] You don't need a special product
> A Data Warehouse **can also be a plain relational database with a specific schema**. What makes it a warehouse is the design (the schemas below), not the brand of software.

> [!warning] Snowflake the company vs snowflake the schema
> "Snowflake" in the table above is a company and product. The **snowflake schema** in the next section is a design pattern. They share a name but are different things.

## Data Warehouse schemas

Unlike OLTP databases, which are usually highly normalized, Data Warehouse schemas are **usually denormalized**. The slides present three schemas.

- **[[Star Schema]]**: a central *fact* table related to several *dimension* tables via [[Foreign Key|foreign keys]].
- **[[Snowflake Schema]]**: like a star, but some dimension tables are split into further tables. Useful
  - if dimension tables become too large, and
  - if certain attributes of dimension tables are rarely used in queries.
- **[[Fact Constellation Schema]]**: several fact tables (covered further down).

### Star schema

The slide's star schema is about products sold. The fact table `Fact_ProductSold` sits in the middle and points to five dimension tables:

```mermaid
erDiagram
    Fact_ProductSold }o--|| Dim_Time : TimeKey
    Fact_ProductSold }o--|| Dim_Product : ProductKey
    Fact_ProductSold }o--|| Dim_SalesPerson : SalesPersonKey
    Fact_ProductSold }o--|| Dim_Region : RegionKey
    Fact_ProductSold }o--|| Dim_Customer : CustomerKey
    Fact_ProductSold {
        int TimeKey FK
        int ProductKey FK
        int SalesPersonKey FK
        int RegionKey FK
        int CustomerKey FK
        int QuantitySold
        decimal Price
    }
    Dim_Time {
        int TimeKey PK
        datetime DateTime
        int Quarter
    }
    Dim_Product {
        int ProductKey PK
        string Number
        string Name
        string Category
    }
    Dim_SalesPerson {
        int SalesPersonKey PK
        int EmployeeId
        string Name
    }
    Dim_Region {
        int RegionKey PK
        string Name
        string Province
        string Country
    }
    Dim_Customer {
        int CustomerKey PK
        int CustomerId
        string Name
    }
```

Drawn this way, the fact table is the center and the dimensions are the points of a star, which is where the name comes from.

> [!note] Denormalization in the star
> Look at `Dim_Region`: it stores `Name`, `Province` **and** `Country` in one table. In a normalized OLTP design, Province and Country would be separate tables (a region belongs to a province, which belongs to a country). Here they are repeated in each region row so a query never needs extra joins to find a region's country.

> [!warning] Slide typo
> On the slide, `Dim_Customer`'s key is labelled `*SalesPersonKey`. Given the fact table's `CustomerKey` foreign key, it is almost certainly meant to be `CustomerKey`. The diagram above uses `CustomerKey`.

### Snowflake schema

The snowflake version keeps the same fact table but **normalizes some dimensions** into chains of smaller tables:

- `Dim_Product` now has a `CategoryKey` that points to a new `Dim_ProductCategory` (CategoryKey, Code, Name).
- `Dim_Region` now has a `ProvinceKey` that points to `Dim_Province` (ProvinceKey, Name, CountryKey), which points to `Dim_Country` (CountryKey, Name).

```mermaid
flowchart LR
    F[Fact_ProductSold] --> T[Dim_Time]
    F --> SP[Dim_SalesPerson]
    F --> C[Dim_Customer]
    F --> P[Dim_Product]
    P --> PC[Dim_ProductCategory]
    F --> R[Dim_Region]
    R --> PR[Dim_Province]
    PR --> CO[Dim_Country]
```

The branches spreading out from the dimensions look like the arms of a snowflake.

| | Star schema | Snowflake schema |
|---|---|---|
| Dimension tables | One table per dimension, denormalized | Some dimensions split into several tables |
| Joins needed | Fewer (fact to dimension only) | More (dimension to sub-dimension) |
| When to use | Default choice | Dimension tables too large, or some dimension attributes rarely used |

> [!tip] Why "rarely used attributes" leads to snowflaking
> If almost no report asks for a product category's `Code`, there's no reason to repeat it in every product row. Moving it into `Dim_ProductCategory` keeps `Dim_Product` smaller, and the few queries that need it can still join to get it.

### What is a fact?

A **[[Fact Table|fact]]** is a *measurement* that needs to be recorded for *decision-making needs*. One fact table may store multiple measurements that are all related to the same dimensions.

In `Fact_ProductSold`, the measurements are `QuantitySold` and `Price`. Both describe the same event (a product sold at a given time, by a given salesperson, in a given region, to a given customer), so they share one fact table.

### Fact granularity

[[Granularity]] is the level of detail of each fact row. There is a performance trade-off:

- Facts that are too **low-level** (high in detail) need **more storage**, and **queries may be slower**.
- It is sometimes worth choosing a **higher level of granularity** (lower detail) to improve space requirements and query performance.

The slide compares two versions of the star schema:

| Lower-level granularity (more detail) | Higher-level granularity (less detail) |
|---|---|
| Fact has `TimeKey`, `ProductKey`, `SalesPersonKey`, `RegionKey`, `CustomerKey` | Fact has `TimeKey`, `SalesPersonKey`, `RegionKey`, `CustomerKey` (no `ProductKey`) |
| `Dim_Product` exists | `Dim_Product` is removed |
| One row per product per sale | Product detail is rolled up |

The slide's note: *if the goal of analysis is salesperson performance, perhaps specific product info is unnecessary.*

> [!example] Granularity in numbers
> Suppose a salesperson closes one sale of 5 different products. At the detailed level that's 5 fact rows. Without the product dimension, it can be stored as 1 row with the totals. Across millions of sales, that's a big difference in storage and query speed. The cost is that you can no longer ask "which product sold best?" from this table.

### What is a dimension?

A **[[Dimension Table|dimension]]** is:

- the *context* for a fact,
- what allows facts to be **aggregated** for analysis (example: *which region had most sales?*),
- often **denormalized** to speed up queries.

> [!example] Using a dimension to aggregate facts
> "Which region had the most sales?" is a `GROUP BY` on a column from the region dimension:
> ```sql
> SELECT r.Name AS Region,
>        SUM(f.QuantitySold * f.Price) AS TotalSales
> FROM Fact_ProductSold f
> JOIN Dim_Region r ON f.RegionKey = r.RegionKey
> GROUP BY r.Name
> ORDER BY TotalSales DESC;
> ```
> The fact table supplies the numbers. The dimension supplies the "by what" you group on. Swap `Dim_Region` for `Dim_Time` and you get sales by quarter instead.

> [!tip] Quick test: fact or dimension?
> If you'd **add it up, average it or count it**, it's a fact (QuantitySold, Price). If you'd **group by it or filter by it**, it's a dimension attribute (Region name, Quarter, Product category).

### What if one fact table isn't enough?

It may be necessary to use **multiple fact tables**, which leads to a **[[Fact Constellation Schema]]** (sometimes called a *galaxy schema*).

- The basic schema stays the same: every fact table contains a set of measurements and is related to several dimension tables via foreign keys.
- Two fact tables **may share some dimensions**.

The slide adds a second fact table, `Fact_WholesaleProductPurchased` (TimeKey, ProductKey, WholesalerKey, QuantityPurchased, Price), next to `Fact_ProductSold`:

```mermaid
flowchart LR
    W[Fact_WholesaleProductPurchased] --> WH[Dim_Wholesaler]
    W --> T[Dim_Time]
    W --> P[Dim_Product]
    S[Fact_ProductSold] --> T
    S --> P
    S --> SP[Dim_SalesPerson]
    S --> C[Dim_Customer]
    S --> R[Dim_Region]
    P --> PC[Dim_ProductCategory]
    R --> PR[Dim_Province]
    PR --> CO[Dim_Country]
```

`Dim_Time` and `Dim_Product` are **shared**: both "what we bought from wholesalers" and "what we sold to customers" are measured by time and product. That lets you compare purchases and sales for the same product in the same quarter.

### Surrogate keys and indexing

**[[Surrogate Key|Surrogate keys]]**

Using surrogate keys is important in Data Warehouses because the *natural identifiers* in a business may **change and/or be re-used over time**. A warehouse keeps years of history, so a product code that gets re-used for a different product would mix two products' history together. A surrogate key (like `ProductKey` 192398) belongs only to the warehouse and never changes meaning.

**[[Indexes|Indexing]]**

- Any columns of dimension tables that are used to **filter or sort** in queries should be indexed.
- The usual disadvantage of indexes (**slower writes**) is less of a concern, because writes are not a primary activity in Data Warehouses.

```sql
-- Columns often used in WHERE / ORDER BY in reports
CREATE INDEX idx_region_province ON Dim_Region (Province);
CREATE INDEX idx_time_quarter    ON Dim_Time (Quarter);
CREATE INDEX idx_product_cat     ON Dim_Product (Category);
```

> [!warning] Opposite advice from OLTP
> In an operational database, you add indexes carefully because every `INSERT` and `UPDATE` has to update them too. In a warehouse, data is loaded and then mostly read, so indexing generously is the normal approach. Don't carry the OLTP rule over without thinking.

### What if a dimension value needs to change?

Sometimes a value in a dimension row changes, for example a product moves to a different category. You need to decide:

1. **Is the history of that change important?**
2. If so, **how should that history be modelled?**

```mermaid
flowchart TD
    A[Dimension value changes] --> B{Is history important?}
    B -->|No| C[Update the row directly]
    B -->|Yes| D{Changes frequent?}
    D -->|No| E[Add a new row per change]
    D -->|No| F[Separate history dimension table]
    D -->|Yes| G[Split frequently changing columns into their own table]
```

**Option 1: history is NOT important.** The row data can be changed directly.

| ProductKey | Code | Name | Category |
|---|---|---|---|
| 192398 | PS4C | PS4 Controller | Accessory |

...becomes...

| ProductKey | Code | Name | Category |
|---|---|---|---|
| 192398 | PS4C | PS4 Controller | **Gaming** |

Old sales of the controller will now be reported under "Gaming" too, because the old category is gone.

**Option 2: history IS important, add a row per change.** You also need some extra columns to store change information.

| ProductKey | Code | Name | Category | StartDate | EndDate | Current |
|---|---|---|---|---|---|---|
| 192398 | PS4C | PS4 Controller | Accessory | 2018-01-23 | | 1 |

...becomes...

| ProductKey | Code | Name | Category | StartDate | EndDate | Current |
|---|---|---|---|---|---|---|
| 192398 | PS4C | PS4 Controller | Accessory | 2018-01-23 | 2019-12-31 | 0 |
| 201913 | PS4C | PS4 Controller | Gaming | 2020-01-01 | | 1 |

> [!note] How to read this table (from the slide)
> - Both rows represent the **same product** (same `Code` PS4C), but each row has its **own surrogate key**.
> - `StartDate` and `EndDate` show **when each row is in effect**.
> - The `Current` column enables **quick retrieval of the most up-to-date** product info.
>
> Sales made in 2018 point to key 192398 (Accessory); sales made from 2020 point to 201913 (Gaming). History stays correct. This is also where surrogate keys earn their keep: the natural identifier PS4C appears twice, so it can't be the primary key.

```sql
-- Latest info for every product
SELECT ProductKey, Code, Name, Category
FROM Dim_Product
WHERE Current = 1;
```

**Option 3: history IS important, use a separate history table.** Add a dimension table that holds the historical data, and keep the main dimension table up to date with the most recent info.

**Frequent changes.** Options 2 and 3 work well for **infrequent changes**. If changes happen often:

- Storing a whole new row per change can cause **unacceptable space usage**.
- The specific columns that change frequently can be **split into their own table** to reduce redundant data.

The slide's example keeps product info that rarely changes in one table, and moves `Price` (which changes often) into a separate table:

| ProductKey | Code | Name |
|---|---|---|
| 192398 | PS4C | PS4 Controller |
| 234711 | XBC | Xbox Controller |

| ProductKey | Price | StartDate | EndDate | Current |
|---|---|---|---|---|
| 192398 | 35.99 | 2018-01-01 | 2019-02-28 | 0 |
| 192398 | 39.99 | 2019-03-01 | 2019-12-31 | 0 |
| 234711 | 34.99 | 2018-01-01 | 2019-12-31 | 0 |
| 192398 | 41.99 | 2020-01-01 | | 1 |
| 234711 | 39.99 | 2020-01-01 | | 1 |

The controller changed price three times, but its `Code` and `Name` were stored only once. Only the small price rows repeat.

> [!tip] Name you'll see outside class
> The slides don't name these techniques, but in industry they're called **Slowly Changing Dimensions (SCD)**. Overwriting is usually called *Type 1*, adding a row per change *Type 2*, and a separate history table *Type 4*. See [GeeksforGeeks: Slowly Changing Dimensions](https://www.geeksforgeeks.org/slowly-changing-dimensions/).

## Getting data into a Data Warehouse: ETL

Data reaches the warehouse through **Extraction, Transformation and Loading ([[ETL]])**. The slides stress two things:

- It is **very labour intensive**.
- It is best done on an **ongoing, iterative basis**.

The slide diagram has three zones: *Sources*, *ETL* and *Data Warehouse*.

```mermaid
flowchart LR
    subgraph Sources
        A[(OLTP Databases)]
        B[Files]
        C[Emails]
        D[Spreadsheets]
    end
    subgraph Staging Tools
        S[(Staging DB)]
    end
    A --> S
    B --> S
    C --> S
    D --> S
    S -->|"Transform + Load"| DW[(Data Warehouse)]
```

### Extraction

- Data may come from a wide range of **sources** and may be in many different formats.
- **All data relevant to making business decisions** can be in play.
- Common practice is to dump data from all sources into a common **[[Staging Area|staging area]]**.
- The staging area *facilitates* Transformation and Loading. **No OLAP queries should be performed against the staging area.**

> [!warning] The staging area is not the warehouse
> The staging DB holds raw, not-yet-cleaned data. Running reports on it would give wrong or inconsistent answers. It is a workbench for ETL only.

### Transformation

The slides list four kinds of transformation:

| Step | What it does | Examples from the slides |
|---|---|---|
| **Formatting** | Converts data from different sources into a consistent format for the warehouse | All dates in `yyyy-mm-dd`; names as "Lastname, Firstname"; phone numbers, addresses, etc. in one consistent format |
| **Cleansing** | Deals with missing, incorrect or invalid values | Fix known typos in a product name; remove or correct invalid phone numbers |
| **Aggregation & Merging** | Recognizes and merges references to the same entity in different sources | The operational DB has a product's attributes while a salesperson's spreadsheet has notes on the same product; two entries for the same customer in a customer relationship management (CRM) system |
| **Enrichment** | Adds or derives data not found in primary sources | Calculate a salesperson's years of service from their start date; import a product's MSRP from the manufacturer's API |

> [!example] One customer, three sources
> - The OLTP database has `SMITH, JOHN` with birthdate `03/04/1990`.
> - A spreadsheet has `John Smith`, phone `(705) 555-0199`.
> - The CRM has `Jon Smith` with the same phone.
>
> Formatting turns the names into "Smith, John" and the date into `1990-03-04` (assuming the source used month/day). Cleansing fixes the typo "Jon". Merging recognizes all three as one customer and creates a single `Dim_Customer` row. Enrichment could add an "age group" column calculated from the birthdate.

### Loading

Once transformation is complete, the data can be **loaded** into the Data Warehouse schema (the star, snowflake or constellation tables).

### Documentation

> [!important] From the slides
> It is **extremely important** to document the details of the transformation process thoroughly.

If nobody knows that "Accessory" and "Acc." were merged, or that invalid phone numbers were deleted, nobody can trust or reproduce the numbers in the reports later.

## Data Marts

A **[[Data Mart]]** is a focused copy of a **portion** of the Data Warehouse that serves a **particular department or group** within an organization.

- Using a Data Mart instead of the main Data Warehouse can **increase performance** (in both of them, since the mart's users no longer load the main warehouse) and **simplify querying** for end users.
- **Dependent** Data Marts retrieve data **from the Data Warehouse**.
- **Independent** Data Marts pull data **directly from the primary sources**, like the process for the Data Warehouse.

```mermaid
flowchart LR
    SRC[(Primary sources)] --> DW[(Data Warehouse)]
    DW --> DM1[(Dependent mart: Sales)]
    DW --> DM2[(Dependent mart: HR)]
    SRC --> DM3[(Independent mart: Marketing)]
```

> [!example] Data Mart in practice
> The sales team only cares about `Fact_ProductSold` with time, region and salesperson. A sales data mart holds just that portion, so their reports are simpler to write and run faster, and the big warehouse has less load.

## Data Lakes

A **[[Data Lake]]** is a system used to store **raw data** (source data, sensor data, log data, relevant files, etc.) that may then be used as the source for analytics and machine learning.

### Data Warehouses vs Data Lakes

| Data Warehouse | Data Lake |
|---|---|
| Data in a pre-defined schema | Stores raw data of all kinds |
| Hard to change | Easily adapts to new requirements |
| Excellent query performance | Reduced query performance |
| Well-known toolset | Higher learning curve |
| Most useful for decision makers | Most useful for data scientists |

> [!tip] Analogy
> A warehouse is like a supermarket: products are cleaned, labelled and placed on the right shelf, so anyone can find what they need fast. A lake is like the farm: everything is there in its raw form, more flexible, but you need expertise to turn it into something useful.

### Warehouse vs Mart vs Lake

| | Data Warehouse | Data Mart | Data Lake |
|---|---|---|---|
| Scope | Whole organization | One department or group | Whole organization |
| Data | Cleaned, integrated, structured | A focused portion of warehouse data | Raw, any format |
| Main users | Decision makers | A specific department | Data scientists |

## Business Intelligence (BI)

**[[Business Intelligence]]** refers to the set of tools and techniques for analyzing data to discover useful patterns and make accurate predictions.

- A Data Warehouse or Data Lake is often the **foundation** of Business Intelligence.
- Some BI tools let business staff **visually create and run queries** against a Data Warehouse without needing deep knowledge of databases.

```mermaid
flowchart LR
    S[(Sources)] -->|ETL| DW[(Data Warehouse / Data Lake)]
    DW --> PT[Pivot tables and visual BI tools]
    DW --> SQ[SQL ad-hoc queries]
    PT --> D[Business decisions]
    SQ --> D
```

### Common tools for analyzing data

**[[Pivot Table|Pivot tables]]** are a common tool to summarize and inspect data across multiple dimensions.

The slide shows a BI tool's pivot table with these settings:

- **Rows**: Month the order was created
- **Columns**: Order status (cancelled, shipped, waiting payment), then User gender (f, m)
- **Values**: Count of Order id

A small part of the result:

| Order created at | cancelled f | cancelled m | shipped f | shipped m | waiting payment f | waiting payment m |
|---|---|---|---|---|---|---|
| Jan 2017 | 31 | 15 | 30 | | 25 | 12 |
| Feb 2017 | 36 | 19 | 27 | 22 | 44 | 16 |
| Mar 2017 | 41 | 19 | 71 | 6 | 62 | 25 |

Each cell counts the orders for one month, one status and one gender. The user only drags fields into Rows, Columns and Values; the tool writes the query.

**[[SQL]]**: more advanced users can write **ad-hoc queries** against the Data Warehouse using SQL. The pivot table above could be produced roughly like this:

```sql
SELECT DATE_TRUNC('month', o.created_at) AS order_month,
       o.status,
       u.gender,
       COUNT(o.order_id) AS order_count
FROM orders o
JOIN users u ON o.user_id = u.user_id
GROUP BY order_month, o.status, u.gender
ORDER BY order_month;
```

(`DATE_TRUNC` is PostgreSQL syntax; other databases have their own date functions. The table names here are only illustrative.) See [W3Schools: SQL GROUP BY](https://www.w3schools.com/sql/sql_groupby.asp) and [PostgreSQL: Aggregate functions](https://www.postgresql.org/docs/current/functions-aggregate.html).

## Summary

- **OLTP** (operational) databases run the business day to day: dynamic data, many reads and writes, highly normalized.
- **OLAP** (analytical) databases support long-term decisions: historical, static data, few writes, denormalized and highly indexed.
- A **Data Warehouse** is subject oriented, integrated, time-variant and non-volatile. It can be a commercial product or a plain relational database with the right schema.
- Warehouse schemas are **star**, **snowflake** and **fact constellation**, built from **fact** tables (measurements) and **dimension** tables (context).
- Granularity is a trade-off between detail and storage/speed. Surrogate keys protect history; indexing dimension columns is cheap because writes are rare.
- Changed dimension values can be overwritten (no history), added as new rows, kept in a history table, or split into their own table if they change often.
- **ETL** (extract into staging, transform by formatting, cleansing, merging and enriching, then load) fills the warehouse. Document the transformations.
- **Data Marts** are departmental portions of the warehouse (dependent or independent). **Data Lakes** store raw data for data scientists.
- **Business Intelligence** tools, such as pivot tables and SQL, turn warehouse data into decisions.

Further reading:
- [GeeksforGeeks: Difference between OLTP and OLAP](https://www.geeksforgeeks.org/difference-between-olap-and-oltp-in-dbms/)
- [GeeksforGeeks: Star schema in data warehouse modeling](https://www.geeksforgeeks.org/star-schema-in-data-warehouse-modeling/)
- [GeeksforGeeks: Snowflake schema in data warehouse model](https://www.geeksforgeeks.org/snowflake-schema-in-data-warehouse-model/)
- [GeeksforGeeks: ETL process in data warehouse](https://www.geeksforgeeks.org/etl-process-in-data-warehouse/)

## Exercises

### Exercise 1 (Direct application)
Classify each task as OLTP or OLAP: (a) a cashier scans a product and the stock count drops by one; (b) the CFO compares profit per province over the last five years; (c) a student submits an assignment on the LMS; (d) marketing checks which month of the year has the most cancelled orders.

> [!success]- Answer key
> - (a) **OLTP**. A moment-to-moment write that supports day-to-day operations.
> - (b) **OLAP**. Long timeframe, historical data, strategic decision.
> - (c) **OLTP**. User activity on an LMS is the slide's own operational example.
> - (d) **OLAP**. Summarizing historical orders by a time dimension to plan strategy, exactly what the pivot table example does.

### Exercise 2 (Direct application)
For each statement, name which of Inmon's four properties of a Data Warehouse it describes: (a) "After the nightly load, nobody updates these rows"; (b) "Spreadsheets from the sales team and the CRM database are combined into one customer table"; (c) "Employee password reset logs are not copied into the warehouse"; (d) "We keep a snapshot of every product's price at the end of each month".

> [!success]- Answer key
> - (a) **Non-volatile**. Apart from loading, the warehouse is primarily read-only.
> - (b) **Integrated**. Many sources and formats are transformed into one consistent structure.
> - (c) **Subject oriented**. Data not relevant to decision making (like login information) is left out.
> - (d) **Time-variant**. The warehouse holds a history of snapshots at regular points in time, not just the current state.

### Exercise 3 (Direct application)
A gym chain wants a warehouse to analyze class attendance. Each attendance record has: the member, the class type (yoga, spin...), the instructor, the branch location, the date, the number of minutes attended and the fee paid. Identify the fact table, its measurements and the dimension tables for a star schema.

> [!success]- Answer key
> - **Fact table**: `Fact_ClassAttendance`, one row per attendance.
> - **Measurements (facts)**: `MinutesAttended` and `FeePaid`. Both are numbers you'd sum or average, and both relate to the same dimensions, so one fact table can store both.
> - **Dimensions**: `Dim_Member`, `Dim_ClassType`, `Dim_Instructor`, `Dim_Branch`, `Dim_Time`. These give the context and are what you'd group or filter by ("attendance by branch", "fees by quarter").
> - The fact table holds a foreign key to each dimension's surrogate key (MemberKey, ClassTypeKey, InstructorKey, BranchKey, TimeKey).

### Exercise 4 (Applied variation)
In the gym star schema, `Dim_Branch` stores BranchName, City, Province and Country in one table. Reports almost never use Country, and the table is getting large because many branch-specific fields were added. Should the design change? Describe the result and name the schema.

> [!success]- Answer key
> Yes, this is the situation the slides give for a **snowflake schema**: a dimension table that is too large, and attributes that are rarely used in queries. Split the location hierarchy out of `Dim_Branch`: `Dim_Branch` (BranchKey, BranchName, CityKey, ...) → `Dim_City` (CityKey, Name, ProvinceKey) → `Dim_Province` (ProvinceKey, Name, CountryKey) → `Dim_Country` (CountryKey, Name), just like `Dim_Region → Dim_Province → Dim_Country` on the slide. The fact table doesn't change. The trade-off is extra joins for the few queries that need province or country.

### Exercise 5 (Applied variation)
The gym's warehouse stores one fact row per member per class. Management says the only thing they analyze is instructor performance per branch per month. Storage costs and slow reports are a problem. What would you change, and what do you lose?

> [!success]- Answer key
> Choose a **higher level of granularity**. For example, store one fact row per instructor, per branch, per month (with totals like `TotalMinutes`, `TotalFees`, `AttendanceCount`), and drop the `Dim_Member` (and possibly `Dim_ClassType`) dimension from this fact table. This matches the slide's salesperson example: if the goal is salesperson (here, instructor) performance, specific product (member) info may be unnecessary. You gain less storage and faster queries. You lose the ability to answer member-level questions, such as "which members attend most often?", from this fact table.

### Exercise 6 (Applied variation)
A customer in `Dim_Customer` (CustomerKey 5001, CustomerId C-77, Name Ana Lima, City Sudbury) moves to Sault Ste. Marie on 2026-03-01. The business wants sales reports by city to stay historically correct. Show the dimension rows after the change, and write the SQL to get each customer's current city.

> [!success]- Answer key
> History is important, and moving is an infrequent change, so use **a new row per change** with StartDate, EndDate and Current columns:
>
> | CustomerKey | CustomerId | Name | City | StartDate | EndDate | Current |
> |---|---|---|---|---|---|---|
> | 5001 | C-77 | Ana Lima | Sudbury | (original date) | 2026-02-28 | 0 |
> | 5874 | C-77 | Ana Lima | Sault Ste. Marie | 2026-03-01 | | 1 |
>
> Both rows are the same customer (same CustomerId) but have different **surrogate keys**. Old sales still point to 5001 (Sudbury), new sales point to 5874, so city reports stay correct for each period.
> ```sql
> SELECT CustomerId, Name, City
> FROM Dim_Customer
> WHERE Current = 1;
> ```
> If history did not matter, you would simply update City in row 5001, and all of Ana's past sales would then appear under Sault Ste. Marie.

### Exercise 7 (Applied variation)
During ETL for an online store, you find these problems. Name the transformation step for each: (a) some dates are `12/03/2025` and others `2025-03-12`; (b) "Wireles Mouse" appears in 200 rows; (c) the same supplier appears as "ACME Inc." in the ERP and "Acme Incorporated" in an emailed invoice; (d) you add each product's shipping weight class from the courier's API; (e) phone numbers like `000-000-0000` are present.

> [!success]- Answer key
> - (a) **Formatting**: convert all dates to one consistent format such as `yyyy-mm-dd`.
> - (b) **Cleansing**: fix a known typo in a product name.
> - (c) **Aggregation & Merging**: recognize two references to the same entity from different sources and merge them.
> - (d) **Enrichment**: add data not found in the primary sources (like importing MSRP from a manufacturer's API).
> - (e) **Cleansing**: remove or correct invalid phone numbers.
>
> And every one of these decisions should be written down, since the slides say documenting the transformation process thoroughly is extremely important.

### Exercise 8 (Challenge)
The store from the e-commerce examples also starts tracking product **returns** (TimeKey, ProductKey, CustomerKey, ReturnReasonKey, QuantityReturned, RefundAmount). Management wants to compare sales and returns for the same product and quarter. Extend the warehouse design, name the resulting schema, and explain how the comparison becomes possible.

> [!success]- Answer key
> Add a second fact table `Fact_ProductReturned` (TimeKey, ProductKey, CustomerKey, ReturnReasonKey, QuantityReturned, RefundAmount) and a new `Dim_ReturnReason`. With two fact tables, the design becomes a **fact constellation schema**. Both fact tables **share** `Dim_Time`, `Dim_Product` and `Dim_Customer`, the same way the slide's `Fact_WholesaleProductPurchased` shares `Dim_Time` and `Dim_Product` with `Fact_ProductSold`. Because the dimensions are shared, you can summarize each fact table by product and quarter separately and then match the results on the same ProductKey and quarter, for example to get a return rate per product per quarter. Each fact table still follows the basic rule: measurements plus foreign keys to dimensions.

### Exercise 9 (Challenge)
A hospital network has: an operational patient system, lab results arriving as CSV files, doctors' notes as free text, and heart monitor readings every second. The finance department wants monthly cost reports; a research team wants to train a model to predict complications. Propose an architecture using the concepts from this lecture, and justify each part.

> [!success]- Answer key
> - **Data Lake** for the raw sensor readings, free-text notes and raw CSVs. The research team are data scientists, and the lake stores raw data of all kinds for analytics and machine learning, adapting easily to new requirements.
> - **ETL** from the patient system and lab CSVs into a **staging area**, then formatting (dates, names), cleansing (invalid values), merging (the same patient in the patient system and lab files) and enrichment (e.g. age from birthdate), then loading. No reports run against staging. Transformations are documented.
> - **Data Warehouse** with a star schema (for example `Fact_Treatment` with cost measurements and dimensions such as Time, Department, Procedure, Patient) for well-structured, fast, repeatable reports.
> - A **dependent Data Mart** for finance, holding only the cost-related portion of the warehouse, so their monthly reports are simpler and faster and don't load the main warehouse.
> - **BI tools** such as pivot tables for finance staff (no deep database knowledge needed) and **SQL** ad-hoc queries for analysts.
> - The operational patient system stays a separate, normalized OLTP database so day-to-day care isn't slowed by analysis.

## Feynman practice

Write the answers in your own words. Don't look at the note while writing step 1.

### Feynman: OLTP vs OLAP

- [ ] **1. Explain it as if to a 12-year-old.** A school cafeteria has a cash register that records every lunch sold, and a principal who decides at the end of the year whether to add a pizza day. Which one is OLTP and which is OLAP? Why would it be a bad idea for the principal to run their big year-long reports on the cash register while lunch is being served?
- [ ] **2. Find the gaps.** Reread what you wrote. Mark with `[?]` any word a 12-year-old wouldn't understand (for example "normalized", "historical", "snapshot", "denormalized").
- [ ] **3. Go back to the source and simplify.** For each `[?]`, write an analogy or example. Why does a database built for fast, safe writes end up slow for big summaries, and the other way round?
- [ ] **4. Organize and test.** Rewrite the explanation in 3 to 5 sentences. Could you explain to a classmate in 2 minutes why Data Warehouses are kept separate from operational databases?

### Feynman: The four properties of a Data Warehouse

- [ ] **1. Explain it as if to a 12-year-old.** Imagine a family photo album. How is it "subject oriented" (which photos make it in?), "integrated" (photos from phones, film and grandma's box), "time-variant" (one photo per birthday) and "non-volatile" (you don't redraw old photos)?
- [ ] **2. Find the gaps.** Mark with `[?]` terms like "subject", "integrated", "time-variant", "non-volatile", "decision making".
- [ ] **3. Go back to the source and simplify.** For each `[?]`, use the slide examples (user login info left out; emails and spreadsheets as sources; OLTP keeping only the latest state). Why does OLTP *not* have the time-variant property?
- [ ] **4. Organize and test.** Rewrite in 3 to 5 sentences. Can you recite Inmon's definition and give one example per property?

### Feynman: Facts, dimensions and granularity

- [ ] **1. Explain it as if to a 12-year-old.** A sports scoreboard shows "points scored". What extra information (which player, which game, which quarter) lets you answer "who scored the most in the second half"? Which part is the fact and which parts are dimensions? What happens if you only record each game's total score instead of every basket?
- [ ] **2. Find the gaps.** Mark with `[?]` terms like "measurement", "aggregate", "granularity", "dimension".
- [ ] **3. Go back to the source and simplify.** For each `[?]`, use `Fact_ProductSold`. Why did removing `Dim_Product` make sense when the goal was salesperson performance?
- [ ] **4. Organize and test.** Rewrite in 3 to 5 sentences. Given a new business (a movie theatre), could you name its fact table and four dimensions in 2 minutes?

### Feynman: Star vs snowflake vs fact constellation

- [ ] **1. Explain it as if to a 12-year-old.** Draw the three shapes on paper: one center with points (star), points that branch again (snowflake), and two centers that share some points (constellation). What does each center and each point stand for?
- [ ] **2. Find the gaps.** Mark with `[?]` terms like "denormalized", "foreign key", "shared dimension".
- [ ] **3. Go back to the source and simplify.** For each `[?]`, use the slide tables (`Dim_Region` vs `Dim_Region → Dim_Province → Dim_Country`). Why would anyone snowflake a dimension if it adds joins?
- [ ] **4. Organize and test.** Rewrite in 3 to 5 sentences, naming one reason to use each schema.

### Feynman: Handling changes in dimension tables

- [ ] **1. Explain it as if to a 12-year-old.** Your school moves you from "Grade 6" to "Grade 7". If the school just erases "6" and writes "7", what happens to last year's report cards when someone asks "how did Grade 6 students do?" How would adding a new line with dates fix that?
- [ ] **2. Find the gaps.** Mark with `[?]` terms like "surrogate key", "StartDate/EndDate", "Current flag", "redundant data".
- [ ] **3. Go back to the source and simplify.** For each `[?]`, use the PS4 Controller example. Why does the new row get a new ProductKey but keep the code PS4C? Why split Price into its own table when it changes often?
- [ ] **4. Organize and test.** Rewrite in 3 to 5 sentences covering all four options (overwrite, new row, history table, split columns) and when to pick each.

### Feynman: ETL

- [ ] **1. Explain it as if to a 12-year-old.** Making a class yearbook: you collect photos and info from every student in different ways (email, paper, USB stick), sort them on a big table, fix spelling, combine duplicates, add things like "years at this school", then print the final book. Match each part to Extraction, staging, the four transformation steps, and Loading.
- [ ] **2. Find the gaps.** Mark with `[?]` terms like "staging area", "cleansing", "merging", "enrichment", "iterative".
- [ ] **3. Go back to the source and simplify.** For each `[?]`, use one slide example. Why should no OLAP queries run against the staging area? Why is documentation "extremely important"?
- [ ] **4. Organize and test.** Rewrite in 3 to 5 sentences. Can you list the four transformation steps with one example each from memory?

## Flashcards

Copy the block below into a `.txt` file and import it into Anki (File > Import), mapping column 1 to Front, column 2 to Back, and column 3 to Tags.

```
#separator:tab
#html:false
#tags column:3
What does OLTP stand for, and what kind of database is part of it?	Online Transaction Processing; operational databases.	csd216 week-11
What does OLAP stand for, and what kind of database is part of it?	Online Analytical Processing; analytical databases.	csd216 week-11
Why are operational databases highly normalized?	To eliminate modification problems, since data changes constantly with many reads and writes.	csd216 week-11
Why are analytical databases denormalized and highly indexed?	To improve read/query performance; data rarely changes and writes are few.	csd216 week-11
Which decision level is served by OLTP systems?	Low-level: short timeframe, day-to-day operational concerns.	csd216 week-11
Which decision level is served by OLAP systems?	High-level: long timeframe, business strategy and goals.	csd216 week-11
What is Inmon's (1996) definition of a Data Warehouse?	A subject-oriented, integrated, time-variant, and nonvolatile collection of data in support of management's decision-making process.	csd216 week-11
What does "subject oriented" mean for a Data Warehouse?	Its basic entities are subjects relevant to decision making (product, customer, order); irrelevant data is left out.	csd216 week-11
What does "integrated" mean for a Data Warehouse?	Data from many sources and formats is transformed into a consistent structure before being added.	csd216 week-11
What does "time-variant" mean for a Data Warehouse?	It holds a history of snapshots of the sources at regular points in time, unlike OLTP which keeps only the latest state.	csd216 week-11
What does "non-volatile" mean for a Data Warehouse?	Once loaded, data rarely changes; the warehouse is primarily read-only.	csd216 week-11
Name the Data Warehouse products of Amazon, Google and Microsoft.	Redshift, BigQuery, Synapse.	csd216 week-11
Does a Data Warehouse require special commercial software?	No; it can be a plain relational database with a specific schema.	csd216 week-11
What is a star schema?	A central fact table related to several dimension tables via foreign keys.	csd216 week-11
When is a snowflake schema useful?	When dimension tables become too large, or certain dimension attributes are rarely used in queries.	csd216 week-11
What is a fact in a Data Warehouse?	A measurement that needs to be recorded for decision-making needs.	csd216 week-11
Can one fact table store more than one measurement?	Yes, if all the measurements relate to the same dimensions (e.g. QuantitySold and Price).	csd216 week-11
What is the cost of very low-level (high-detail) fact granularity?	More storage is required and queries may be slower.	csd216 week-11
What is a dimension in a Data Warehouse?	The context for a fact; it allows facts to be aggregated (e.g. which region had most sales?). Often denormalized.	csd216 week-11
What is a fact constellation schema?	A schema with multiple fact tables, each related to dimension tables, where fact tables may share dimensions.	csd216 week-11
Why are surrogate keys important in Data Warehouses?	Natural business identifiers may change and/or be re-used over time.	csd216 week-11
Which dimension columns should be indexed in a Data Warehouse?	Any columns used to filter or sort in queries.	csd216 week-11
Why are slower writes from indexes less of a concern in a warehouse?	Writes are not a primary activity in Data Warehouses.	csd216 week-11
What two questions must you ask when a dimension value changes?	Is the history of the change important? If so, how should that history be modelled?	csd216 week-11
How do you handle a dimension change when history is NOT important?	Change the row data directly.	csd216 week-11
What extra columns are added when keeping history with a new row per change?	StartDate, EndDate (when the row is in effect) and Current (quick retrieval of the latest info).	csd216 week-11
Besides adding a row per change, what other approach keeps dimension history?	A separate dimension table with historical data, keeping the main dimension table up to date.	csd216 week-11
How do you handle dimension columns that change frequently?	Split those columns into their own table to reduce redundant data and space usage.	csd216 week-11
What does ETL stand for?	Extraction, Transformation, Loading.	csd216 week-11
What is the staging area used for in ETL?	A common dump area for data from all sources that facilitates Transformation and Loading.	csd216 week-11
Should OLAP queries be run against the staging area?	No; it only facilitates Transformation and Loading.	csd216 week-11
Name the four kinds of ETL transformation.	Formatting, Cleansing, Aggregation & Merging, Enrichment.	csd216 week-11
What is the Formatting step in ETL?	Converting data from different sources into a consistent format (e.g. dates in yyyy-mm-dd).	csd216 week-11
What is the Cleansing step in ETL?	Dealing with missing, incorrect or invalid values (e.g. fixing product name typos).	csd216 week-11
What is the Aggregation & Merging step in ETL?	Recognizing and merging references to the same entity in different sources.	csd216 week-11
What is the Enrichment step in ETL?	Adding or deriving data not found in primary sources (e.g. years of service from start date).	csd216 week-11
What part of ETL is it extremely important to document?	The details of the transformation process.	csd216 week-11
What is a Data Mart?	A focused copy of a portion of the Data Warehouse serving a particular department or group.	csd216 week-11
What is the difference between dependent and independent Data Marts?	Dependent marts get data from the Data Warehouse; independent marts pull directly from primary sources.	csd216 week-11
What is a Data Lake?	A system storing raw data (source, sensor, log data, files) used as a source for analytics and machine learning.	csd216 week-11
Who benefits most from a Data Warehouse vs a Data Lake?	Warehouse: decision makers. Lake: data scientists.	csd216 week-11
What is Business Intelligence?	The set of tools and techniques for analyzing data to discover useful patterns and make accurate predictions.	csd216 week-11
What is often the foundation of Business Intelligence?	A Data Warehouse or Data Lake.	csd216 week-11
What is a pivot table used for?	Summarizing and inspecting data across multiple dimensions.	csd216 week-11
How do advanced users query a Data Warehouse directly?	By writing ad-hoc SQL queries.	csd216 week-11
```

## Tags

#databases #datawarehouse #olap #oltp #analytical_databases #star_schema #snowflake_schema #fact_constellation #fact_table #dimension_table #granularity #surrogate_keys #indexing #etl #data_mart #data_lake #business_intelligence #pivot_tables #sql #database_design #datamodeling #CSD216
