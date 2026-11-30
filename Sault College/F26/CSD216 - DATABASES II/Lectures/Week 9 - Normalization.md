In [[Week 8 - Physical Database Design]] de-normalization showed up as a performance trick. This week goes back a step and explains what [[Normalization]] actually is, how the normal forms are defined, and how to take a messy real-world document (an invoice) and turn it into a set of clean tables, one normal form at a time.

```mermaid
mindmap
  root((Normalization))
    Goals
      Less redundancy
      Fewer modification problems
      Better data integrity
    Normal forms
      UNF
      1NF
      2NF
      3NF
      Higher forms
    Invoice example
      Identify attributes
      UNF to 1NF
      1NF to 2NF
      2NF to 3NF
      Final ERD
    Denormalization
```

## What is normalization?

> [!note] Definition
> [[Normalization]] is structuring a database in such a way that:
> - [[Data Redundancy|data redundancy]] and **modification problems** are **reduced**, and
> - [[Data Integrity|data integrity]] is **improved**.

In a well normalized database:

- Each piece of information is stored in only **one** field in the entire database.
- [[Primary Key|Primary key]] values **may** be repeated, but only if they are part of a [[Foreign Key|foreign key]].

> [!example] What "one field only" means
> A customer's address should live in exactly one place. If it were also copied into every invoice row, a change of address would need many updates, and if one of them was missed the database would hold two different addresses for the same customer. The customer's ID, on the other hand, can appear in many invoice rows, because there it is a foreign key pointing back to the one real copy of the customer.

> [!important] When to normalize
> Normalization should be done **before** the physical implementation of the database ([[Week 8 - Physical Database Design]]). It can also be done on an existing database if needed, which is the situation from [[Week 3 - Analyzing Existing Databases]].

## Normal forms

> [!note] Definition
> A [[Normal Forms|normal form]] is a table structure that eliminates a certain kind of modification problem.

Normal forms are defined in terms of other normal forms. If a database is in a "higher" normal form, it is also in all the "lower" ones. For example, a database in 3rd normal form is also in 2nd and 1st normal form.

```mermaid
flowchart LR
    UNF[UNF] --> NF1[1NF] --> NF2[2NF] --> NF3[3NF] --> HIGH["Higher forms<br/>(EKNF, BCNF, 4NF, ...)"]
```

Each arrow adds one more rule on top of all the rules before it.

### The full list

There are many normal forms and a lot of related terminology. The slides show the table from [Wikipedia: Database normalization](https://en.wikipedia.org/wiki/Database_normalization#Normal_forms). From least normalized to most normalized:

| Abbreviation | Name | Year |
|---|---|---|
| UNF | Unnormalized form | 1970 |
| 1NF | First normal form | 1970 |
| 2NF | Second normal form | 1971 |
| 3NF | Third normal form | 1971 |
| EKNF | Elementary key normal form | 1982 |
| BCNF | Boyce-Codd normal form | 1974 |
| 4NF | Fourth normal form | 1977 |
| ETNF | Essential tuple normal form | 2012 |
| 5NF | Fifth normal form | 1979 |
| DKNF | Domain-key normal form | 1981 |
| 6NF | Sixth normal form | 2003 |

The same table lists the rule each form adds. Each form meets its own rule plus every rule in the rows above it:

| Rule | First form that meets it |
|---|---|
| Primary key (no duplicate tuples) | 1NF (UNF only partly) |
| Atomic columns (cells cannot have tables as values) | 1NF |
| No partial functional dependencies of non-prime attributes on candidate keys | 2NF |
| No transitive functional dependencies of non-prime attributes on candidate keys | 3NF |
| Every non-trivial functional dependency begins with a superkey or ends with an elementary prime attribute | EKNF |
| Every non-trivial functional dependency begins with a superkey | BCNF |
| Every non-trivial multivalued dependency begins with a superkey | 4NF |
| Every join dependency has a superkey component | ETNF |
| Every join dependency has only superkey components | 5NF |
| Every constraint is a consequence of domain constraints and key constraints | DKNF |
| Every join dependency is trivial | 6NF |

> [!tip] What to focus on
> The rest of the lecture only works with **UNF, 1NF, 2NF and 3NF**. Those rows (the first four rules) are the ones to know well. The higher forms are there so you know they exist.

## The normal forms used in this course

### Un-normalized form (UNF)

An un-normalized table has **any** of these issues:

- there are **repeating groups** (of attribute names),
- the attribute values are **not atomic** (not single values),
- there are **"embedded tables"** (tables within tables).

UNF is usually the **starting point**. Most real documents (forms, invoices, spreadsheets) look like this before anyone normalizes them.

> [!example] A repeating group
> `STUDENT(Student_ID, Name, Course_1, Course_2, Course_3)` has a repeating group: the same kind of attribute (a course) is repeated under several names. Storing `"CSD216, CSD201"` in a single `Courses` cell would be the non-atomic version of the same problem.

### First normal form (1NF)

> [!note] Definition
> A relation is in [[First Normal Form|First Normal Form]] if all attributes are [[Functional Dependency|functionally dependent]] on the primary key.

Put another way: for each value of the primary key there is only **one** value for each attribute in the relation.

> [!example] Student_ID
> If you entered a `Student_ID` to search the database, you would expect it to return just **one** set of student attributes: one name, one date of birth, one email. If a search returned three different names for the same ID, the table would not be in 1NF.

### Second normal form (2NF)

> [!note] Definition
> A relation is in [[Second Normal Form|Second Normal Form]] if:
> - it is already in 1NF, and
> - all non-key attributes are **fully** functionally dependent on the **whole** key.

This rule matters when the primary key is a [[Composite Key|compound (composite) key]], made of more than one attribute. If a non-key attribute depends on only *part* of that key, it has a **partial key dependency**, and the relation is not in 2NF.

### Third normal form (3NF)

> [!note] Definition
> A relation is in [[Third Normal Form|Third Normal Form]] if:
> - it is already in 2NF, and
> - there are no functional dependencies between any pair of non-key attributes (there are no [[Transitive Dependency|transitive dependencies]]).

The slide sums this up as:

```
A => B => C
```

`A` (the key) determines `B`, and `B` (a non-key attribute) determines `C`. So `C` depends on the key only indirectly, through `B`. That chain is the transitive dependency 3NF removes.

```mermaid
flowchart LR
    A["A (primary key)"] --> B["B (non-key)"] --> C["C (non-key)"]
    A -.->|"only through B"| C
```

> [!tip] One way to remember 1NF, 2NF, 3NF
> Every non-key attribute must depend on **the key** (1NF), on **the whole key** (2NF), and on **nothing but the key** (3NF).

## Worked example: normalizing an invoice

The rest of the lecture applies the rules to one invoice, step by step.

### The starting document (UNF)

> [!example] The invoice
> **Yorkshire Computer Supplies**, 1 Long Road, Leeds, LS3 3QS, West Yorkshire, UK. Tel: 0113 2832700
>
> Invoice No: **1034**, Invoice Date: **31/1/2015**, Customer No: **C101**
> Invoice Name / Address: **H. Jones**, 9 The Avenue, Harrogate, HG2 7LR
>
> | Item ID | Description | Qty | Price | Amount |
> |---|---|---|---|---|
> | PC1 | Computer | 3 | 500.00 | 1500.00 |
> | MN2 | Monitor | 3 | 200.00 | 600.00 |
> | LP1 | Printer | 1 | 156.00 | 156.00 |
>
> | | |
> |---|---|
> | Subtotal | 2256.00 |
> | Tax @ 20% | 451.20 |
> | Delivery | 35.00 |
> | Total | 2742.20 |

### Step 0: Identify the attributes

Reading the invoice gives this list of attributes. The indented ones are the **repeating group**: they appear once per line item, so one invoice has many of them.

- Invoice_No
- Invoice_Date
- Customer_No
- Invoice_Name
- Invoice_Address
    - Item_ID
    - Description
    - Qty
    - Price
- Subtotal
- Tax
- Delivery
- Total

### Problems with translating it straight into a table

If you copy those attributes into a single `INVOICE` table, the columns `Item_ID`, `Desc`, `Qty`, `Price` and `Amt` are **not atomic**: one cell has to hold more than one attribute value.

| Inv No | Date | Cust No | Inv Name | Inv Addr | Item ID | Desc | Qty | Price | Amt | Sub Tot | Tax | Del | Total |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 1034 | 31/1/15 | C101 | H Jones | 9 The Avenue, Harrogate, HG2 7LR | PC1, MN2, LP1 | Computer, Monitor, Printer | 3, 3, 1 | 500, 200, 156 | 1500, 600, 156 | 2256 | ... | ... | 2742.20 |
| 1035 | ... | ... | ... | ... | ... | ... | ... | ... | ... | ... | ... | ... | ... |

That is an "embedded table" inside a row, which is exactly the UNF problem.

> [!warning] Why this is a problem
> You can't easily ask "how many monitors did we sell?" or update the price of one item, because the values are packed together inside a single cell. Each cell should hold one value.

### Step 1: UNF to 1NF

The slides give five steps:

1. Identify the **primary key** for the relation (you may have to use a [[Surrogate Key|surrogate key]]).
2. Identify the **repeating group** or groups.
3. **Remove** the repeating group completely from the original relation and place it in a **newly created relation**.
4. Make sure the relations are **linked** by putting the primary key of the original relation into the new one as a **foreign key**.
5. Define a **primary key for the new relation**. This usually consists of two attributes: the foreign key and a new primary key.

```mermaid
flowchart TD
    A[Pick the primary key] --> B[Find the repeating group]
    B --> C[Move the group to a new relation]
    C --> D["Copy the original PK into it as a FK"]
    D --> E["New PK = FK + the group's own key"]
```

Applied to the invoice:

- Primary key of the invoice: `Invoice_No`.
- Repeating group: `Item_ID, Description, Qty, Price, Amount`.
- Move the group out, bring `Invoice_No` along as a foreign key, and use `Invoice_No + Item_ID` as the new primary key.

In the notation below, **bold** marks the primary key and *italic* marks a foreign key (the slides underline PKs and italicize FKs).

| Un-normalized form | First normal form |
|---|---|
| **Invoice_No** | **Invoice_No** |
| Date | Date |
| Customer_No | Customer_No |
| Invoice_Name | Invoice_Name |
| Invoice_Address | Invoice_Address |
| (Item_ID | Subtotal |
| Description | Tax |
| Qty | Delivery |
| Price | Total |
| Amount) | |
| Subtotal | ***Invoice_No*** |
| Tax | **Item_ID** |
| Delivery | Description |
| Total | Qty |
| | Price |
| | Amount |

The brackets around `(Item_ID ... Amount)` in the UNF column mark the repeating group. In 1NF there are now two relations:

- `INVOICE(`**Invoice_No**`, Date, Customer_No, Invoice_Name, Invoice_Address, Subtotal, Tax, Delivery, Total)`
- `(`***Invoice_No***`, `**Item_ID**`, Description, Qty, Price, Amount)` with the composite key `Invoice_No + Item_ID`

Each row of the second relation is now one line of one invoice, so every cell holds a single value.

### Step 2: 1NF to 2NF

The second relation has a compound key, so it has to be checked for partial key dependencies. The steps:

1. Identify attributes with **partial key dependencies**.
2. Remove those attributes into a **new relation**.
3. Make the **part of the key** they depend on the primary key of the new relation.

> [!warning] Keep the compound key
> Don't forget to make sure the **original** relation keeps its compound key. Only the partially dependent attributes move out.

To find the partial dependencies, check each non-key attribute against the whole key and against each part of it:

| Non-key attribute | Invoice_No + Item_ID | Invoice_No | Item_ID |
|---|---|---|---|
| Qty | yes | | |
| Description | | | yes |
| Price | | | yes |
| Amount | yes | | |

How to read it:

- `Qty` needs the whole key. Knowing the invoice alone doesn't tell you the quantity (which item?), and knowing the item alone doesn't either (which invoice?). Invoice 1034 bought 3 PC1s; another invoice might buy 1.
- `Amount` also needs the whole key, for the same reason.
- `Description` and `Price` depend only on `Item_ID`. PC1 is always "Computer" at 500.00, whatever invoice it is on. These are **partial key dependencies**.

So `Description` and `Price` move to a new relation keyed by `Item_ID`:

| Un-normalised form | First normal form | Second normal form |
|---|---|---|
| **Invoice_No** | **Invoice_No** | **Invoice_No** |
| Date | Date | Date |
| Customer_No | Customer_No | Customer_No |
| Invoice_Name | Invoice_Name | Invoice_Name |
| Invoice_Address | Invoice_Address | Invoice_Address |
| (Item_ID | Subtotal | Subtotal |
| Description | Tax | Tax |
| Qty | Delivery | Delivery |
| Price | Total | Total |
| Amount) | | |
| Subtotal | ***Invoice_No*** | ***Invoice_No*** |
| Tax | **Item_ID** | ***Item_ID*** |
| Delivery | Description | Qty |
| Total | Qty | Amount |
| | Price | |
| | Amount | **Item_ID** |
| | | Description |
| | | Price |

In 2NF:

- `INVOICE(`**Invoice_No**`, Date, Customer_No, Invoice_Name, Invoice_Address, Subtotal, Tax, Delivery, Total)`
- `(`***Invoice_No***`, `***Item_ID***`, Qty, Amount)`: the compound key stays, and both parts are now foreign keys.
- `(`**Item_ID**`, Description, Price)`

> [!tip] Single-attribute keys
> The `INVOICE` relation didn't change in this step. Its key is just `Invoice_No`, and a single-attribute key has no "part" for anything to depend on, so partial dependencies can only occur when the key is compound.

### Step 3: 2NF to 3NF

Now look for non-key attributes that determine other non-key attributes. The steps:

1. Identify any attributes that are **determined by another non-key attribute**.
2. Remove these attributes to a **new relation**.
3. Set that non-key attribute to be the **primary key** in the new relation.
4. Convert the non-key attribute to a **foreign key** in the original relation.

In the invoice, `Invoice_Address` is determined by `Invoice_Name`, which is not the key. That's the `A => B => C` chain:

```
Invoice_No => Invoice_Name => Invoice_Address
```

So `Invoice_Address` moves into a new relation keyed by `Invoice_Name`, and `Invoice_Name` stays in `INVOICE` as a foreign key.

| Un-Normalised Form UNF | First Normal Form 1NF | Second Normal Form 2NF | Third Normal Form 3NF | Relation name |
|---|---|---|---|---|
| **Invoice_No** | **Invoice_No** | **Invoice_No** | **Invoice_No** | INVOICE |
| Date | Date | Date | Date | |
| Customer_No | Customer_No | Customer_No | Customer_No | |
| Invoice_Name | Invoice_Name | Invoice_Name | *Invoice_Name* | |
| Invoice_Address | Invoice_Address | Invoice_Address | Subtotal | |
| (Item_ID | Subtotal | Subtotal | Tax | |
| Qty | Tax | Tax | Delivery | |
| Description | Delivery | Delivery | Total | |
| Price | Total | Total | | |
| Amount) | | | **Invoice_Name** | INVOICE ADDRESS |
| Subtotal | ***Invoice_No*** | ***Invoice_No*** | Invoice_Address | |
| Tax | **Item_ID** | ***Item_ID*** | | |
| Delivery | Qty | Qty | ***Invoice_No*** | INVOICE ITEM |
| Total | Description | Amount | ***Item_ID*** | |
| | Price | | Qty | |
| | Amount | **Item_ID** | Amount | |
| | | Description | | |
| | | Price | **Item_ID** | ITEM |
| | | | Description | |
| | | | Price | |

The final 3NF design has four relations:

| Relation | Primary key | Foreign keys | Other attributes |
|---|---|---|---|
| INVOICE | Invoice_No | Invoice_Name | Date, Customer_No, Subtotal, Tax, Delivery, Total |
| INVOICE ADDRESS | Invoice_Name | | Invoice_Address |
| INVOICE ITEM | Invoice_No + Item_ID | Invoice_No, Item_ID | Qty, Amount |
| ITEM | Item_ID | | Description, Price |

```mermaid
flowchart LR
    UNF["UNF<br/>1 relation"] -->|"remove repeating group"| NF1["1NF<br/>2 relations"]
    NF1 -->|"remove partial dependencies"| NF2["2NF<br/>3 relations"]
    NF2 -->|"remove transitive dependencies"| NF3["3NF<br/>4 relations"]
```

### Final entity relationship diagram (ERD)

The slides end the example with the [[Entity-Relationship Diagram|ERD]] for the four relations, drawn with crow's foot notation:

- **INVOICE ADDRESS** *appears on* one or many **INVOICE**s; an INVOICE *has a* single INVOICE ADDRESS.
- An **INVOICE** *consists of* one or many **INVOICE ITEM**s; each INVOICE ITEM *belongs to* one INVOICE.
- Each **INVOICE ITEM** *is for* one **ITEM**; an ITEM *is on* one or many INVOICE ITEMs.

```mermaid
erDiagram
    INVOICE_ADDRESS ||--|{ INVOICE : "appears on / has a"
    INVOICE ||--|{ INVOICE_ITEM : "consists of / belongs to"
    ITEM ||--|{ INVOICE_ITEM : "is on / is for"
    INVOICE_ADDRESS {
        string Invoice_Name PK
        string Invoice_Address
    }
    INVOICE {
        int Invoice_No PK
        date Date
        string Customer_No
        string Invoice_Name FK
        decimal Subtotal
        decimal Tax
        decimal Delivery
        decimal Total
    }
    INVOICE_ITEM {
        int Invoice_No PK, FK
        string Item_ID PK, FK
        int Qty
        decimal Amount
    }
    ITEM {
        string Item_ID PK
        string Description
        decimal Price
    }
```

`INVOICE ITEM` is the [[Associative Entity|associative (linking) table]] that resolves the many-to-many relationship between invoices and items, the same pattern from [[Week 5 - Establishing Relationships]].

> [!example] The 3NF design as PostgreSQL DDL
> Using the DDL from [[Week 8 - Physical Database Design]], the four relations could be created like this:
> ```sql
> CREATE TABLE invoice_address (
>     invoice_name    VARCHAR(100) PRIMARY KEY,
>     invoice_address VARCHAR(255) NOT NULL
> );
>
> CREATE TABLE item (
>     item_id     VARCHAR(10) PRIMARY KEY,
>     description VARCHAR(100) NOT NULL,
>     price       NUMERIC(10,2) NOT NULL
> );
>
> CREATE TABLE invoice (
>     invoice_no   INT PRIMARY KEY,
>     date         DATE NOT NULL,
>     customer_no  VARCHAR(10) NOT NULL,
>     invoice_name VARCHAR(100) NOT NULL REFERENCES invoice_address (invoice_name),
>     subtotal     NUMERIC(10,2),
>     tax          NUMERIC(10,2),
>     delivery     NUMERIC(10,2),
>     total        NUMERIC(10,2)
> );
>
> CREATE TABLE invoice_item (
>     invoice_no INT         NOT NULL REFERENCES invoice (invoice_no),
>     item_id    VARCHAR(10) NOT NULL REFERENCES item (item_id),
>     qty        INT         NOT NULL,
>     amount     NUMERIC(10,2),
>     PRIMARY KEY (invoice_no, item_id)
> );
> ```
> Now "Computer, 500.00" is stored once in `item`, and invoice 1034 just has three short rows in `invoice_item` pointing to PC1, MN2 and LP1.

## Denormalization

> [!important] Key idea
> You should always aim to implement a normalized set of tables where possible. But there are occasions when you might consider [[Denormalization|denormalizing]], usually for **performance reasons**.

The slide shows an invoice item table next to a tax table:

**Invoice Item table**

| Item ID | Description | Quantity | Price | Total Price | Tax Code | Tax Amount |
|---|---|---|---|---|---|---|
| A101 | Laptop | 1 | 450 | 450 | 01 | 90 |

**Tax table**

| Tax Code | Tax % |
|---|---|
| 01 | 20 |

`Tax Amount` (90) can be worked out from data that is already stored: `Total Price` (450) times the `Tax %` for tax code 01 (20%). In a fully normalized design you would calculate it each time by joining to the tax table. Storing it in the invoice item table is redundant, but it saves that join and calculation every time the invoice is read.

> [!warning] The cost of denormalizing
> The redundant value can go out of sync. If the tax table changes or someone edits `Total Price` without recalculating, `Tax Amount` becomes wrong. As [[Week 8 - Physical Database Design]] put it: don't denormalize unless performance metrics warrant it.

## Summary

- Normalization reduces data redundancy and modification problems and improves data integrity. Ideally each fact is stored in one field; only key values repeat, as foreign keys.
- Normalize before physical implementation, though it can also be applied to an existing database.
- A normal form is a table structure that removes a certain kind of modification problem. Higher normal forms include all the lower ones.
- UNF: repeating groups, non-atomic values, or embedded tables. Usually the starting point.
- 1NF: every attribute depends on the primary key; one value per attribute per key value.
- 2NF: 1NF plus no partial key dependencies (every non-key attribute depends on the whole key).
- 3NF: 2NF plus no transitive dependencies (no non-key attribute determines another non-key attribute).
- Invoice example: UNF (1 relation) became 1NF (2), then 2NF (3), then 3NF (4): INVOICE, INVOICE ADDRESS, INVOICE ITEM, ITEM.
- Denormalization re-introduces redundancy, usually for performance, and should be a measured exception.

Further reading:
- [Wikipedia: Database normalization, normal forms table](https://en.wikipedia.org/wiki/Database_normalization#Normal_forms)
- [GeeksforGeeks: Normal Forms in DBMS](https://www.geeksforgeeks.org/normal-forms-in-dbms/)
- [GeeksforGeeks: Second Normal Form (2NF)](https://www.geeksforgeeks.org/second-normal-form-2nf/)
- [GeeksforGeeks: Third Normal Form (3NF)](https://www.geeksforgeeks.org/third-normal-form-3nf/)
- [GeeksforGeeks: Denormalization in Databases](https://www.geeksforgeeks.org/denormalization-in-databases/)

## Exercises

### Exercise 1 (Direct application)
Which UNF issue(s) does each table have?

a) `EMPLOYEE(Emp_ID, Name, Phone_1, Phone_2, Phone_3)`
b) `BOOK(ISBN, Title, Authors)` where a row looks like `(978-0, "Databases", "Smith; Lee; Patel")`
c) `ORDER(Order_No, Date, Lines)` where `Lines` holds a small table of products, quantities and prices for that order

> [!success]- Answer key
> a) **Repeating group** of attribute names: `Phone_1`, `Phone_2`, `Phone_3` are the same kind of attribute repeated under different names. What happens when someone has a fourth phone?
> b) **Non-atomic values**: the `Authors` cell holds three values in one field.
> c) **Embedded table**: each order row contains a whole table of lines inside it. This is the same situation as the item lines on the invoice.
>
> Any one of these is enough to make the table un-normalized.

### Exercise 2 (Direct application)
Convert this UNF relation to 1NF using the five steps from the lecture. Show both resulting relations with their keys.

`STUDENT(Student_ID, Student_Name, Program, (Course_Code, Course_Title, Grade))`

The brackets mark the repeating group.

> [!success]- Answer key
> 1. Primary key of the original relation: `Student_ID`.
> 2. Repeating group: `Course_Code, Course_Title, Grade`.
> 3. Remove the group into a new relation.
> 4. Put `Student_ID` into the new relation as a foreign key.
> 5. New primary key = foreign key + the group's own key: `Student_ID + Course_Code`.
>
> Result:
> - `STUDENT(`**Student_ID**`, Student_Name, Program)`
> - `STUDENT_COURSE(`***Student_ID***`, `**Course_Code**`, Course_Title, Grade)` with the composite key `Student_ID + Course_Code`.

### Exercise 3 (Direct application)
Take `STUDENT_COURSE(Student_ID, Course_Code, Course_Title, Grade)` from Exercise 2 (key: `Student_ID + Course_Code`). Fill in a dependency table like the one in the lecture and convert the relation to 2NF.

> [!success]- Answer key
> | Non-key attribute | Student_ID + Course_Code | Student_ID | Course_Code |
> |---|---|---|---|
> | Course_Title | | | yes |
> | Grade | yes | | |
>
> - `Course_Title` depends only on `Course_Code` (CSD216 is "Databases II" for every student). That's a partial key dependency.
> - `Grade` needs both: a grade belongs to one student in one course.
>
> 2NF:
> - `STUDENT_COURSE(`***Student_ID***`, `***Course_Code***`, Grade)` keeps its compound key.
> - `COURSE(`**Course_Code**`, Course_Title)`
> - `STUDENT(`**Student_ID**`, Student_Name, Program)` is unchanged; with a single-attribute key it can't have a partial dependency.

### Exercise 4 (Applied variation)
This relation is in 2NF. Is it in 3NF? If not, convert it.

`EMPLOYEE(Emp_ID, Emp_Name, Dept_ID, Dept_Name, Dept_Location)`

Assume each department has one name and one location.

> [!success]- Answer key
> It is **not** in 3NF. `Dept_ID` is a non-key attribute that determines `Dept_Name` and `Dept_Location`:
> ```
> Emp_ID => Dept_ID => Dept_Name, Dept_Location
> ```
> That's the `A => B => C` transitive dependency. Following the four 3NF steps:
> 1. Attributes determined by another non-key attribute: `Dept_Name`, `Dept_Location`.
> 2. Move them to a new relation.
> 3. Make `Dept_ID` its primary key.
> 4. Keep `Dept_ID` in `EMPLOYEE` as a foreign key.
>
> - `EMPLOYEE(`**Emp_ID**`, Emp_Name, `*Dept_ID*`)`
> - `DEPARTMENT(`**Dept_ID**`, Dept_Name, Dept_Location)`
>
> Now a department's location is stored once, instead of once per employee.

### Exercise 5 (Applied variation)
A classmate says: "My table is in 3NF but it has repeating groups." Can that be true? Explain using how normal forms are defined.

> [!success]- Answer key
> No. Normal forms are defined in terms of each other: 3NF requires the table to be in 2NF, and 2NF requires 1NF. Repeating groups are a UNF issue, so a table with them isn't in 1NF, which means it can't be in 2NF or 3NF either. A database in a higher normal form is always in all the lower ones.

### Exercise 6 (Applied variation)
Normalize this library loan slip from UNF to 3NF. Show the relations at each stage and name the final relations.

> Loan No: L501, Loan Date: 2026-11-02
> Member No: M77, Member Name: R. Silva, Member Phone: 705-555-0142
>
> | Book ID | Title | Due Date |
> |---|---|---|
> | B10 | SQL Basics | 2026-11-16 |
> | B22 | Data Modeling | 2026-11-16 |

Assume a member's name and phone depend on the member number, and a book's title depends on the book ID. Each loan has one member.

> [!success]- Answer key
> **UNF:** `LOAN(`**Loan_No**`, Loan_Date, Member_No, Member_Name, Member_Phone, (Book_ID, Title, Due_Date))`
>
> **1NF** (remove the repeating group, carry `Loan_No` as FK, compound key):
> - `LOAN(`**Loan_No**`, Loan_Date, Member_No, Member_Name, Member_Phone)`
> - `LOAN_BOOK(`***Loan_No***`, `**Book_ID**`, Title, Due_Date)`
>
> **2NF** (check `LOAN_BOOK` for partial dependencies):
> | Non-key attribute | Loan_No + Book_ID | Loan_No | Book_ID |
> |---|---|---|---|
> | Title | | | yes |
> | Due_Date | yes | | |
>
> (Here both books share a due date, but a due date is set per book on a loan, so it needs the whole key.)
> - `LOAN(`**Loan_No**`, Loan_Date, Member_No, Member_Name, Member_Phone)`
> - `LOAN_BOOK(`***Loan_No***`, `***Book_ID***`, Due_Date)`
> - `BOOK(`**Book_ID**`, Title)`
>
> **3NF** (in `LOAN`, `Member_No` determines `Member_Name` and `Member_Phone`):
> - `LOAN(`**Loan_No**`, Loan_Date, `*Member_No*`)`
> - `MEMBER(`**Member_No**`, Member_Name, Member_Phone)`
> - `LOAN_BOOK(`***Loan_No***`, `***Book_ID***`, Due_Date)`
> - `BOOK(`**Book_ID**`, Title)`
>
> This has the same shape as the invoice: LOAN is INVOICE, MEMBER plays the role of INVOICE ADDRESS, LOAN_BOOK is INVOICE ITEM, and BOOK is ITEM.

### Exercise 7 (Challenge)
Go back to the 1NF version of the invoice, where `Description` and `Price` are still stored in the invoice-line relation. The store sells PC1 on 4,000 different invoices. Describe three concrete modification problems this design causes, and explain how the 2NF design fixes each one.

> [!success]- Answer key
> In 1NF, "Computer" and 500.00 are stored once per invoice line, so 4,000 times for PC1.
>
> 1. **Changing data:** if the description changes to "Desktop Computer", 4,000 rows must be updated. Miss one and the database has two different descriptions for PC1, which is a data integrity failure.
> 2. **Adding data:** a new item (say a keyboard, KB1) can't be recorded until it appears on an invoice, because the relation's key is `Invoice_No + Item_ID` and there's no invoice to attach it to.
> 3. **Removing data:** if the only invoice that contains LP1 is deleted, the fact that LP1 is a "Printer" costing 156.00 is lost along with it.
>
> In 2NF, `ITEM(Item_ID, Description, Price)` stores each item's details once. A description change is one update, a new item can be added before anyone buys it, and deleting an invoice only deletes its `INVOICE ITEM` rows, not the item itself. This is what "a normal form eliminates a certain kind of modification problem" means in practice.

### Exercise 8 (Challenge)
In the 3NF invoice design, `Price` lives in `ITEM`. Next month PC1's price rises from 500.00 to 550.00. What happens to old invoice 1034 when someone reprints it? Look at which attributes the lecture kept in `INVOICE ITEM` and explain how they relate to this problem. Is this a case for the kind of denormalization shown at the end of the lecture?

> [!success]- Answer key
> If the reprint recalculated `Amount` from `Qty × ITEM.Price`, invoice 1034 would show 3 × 550 = 1650 for the computers instead of the 1500 the customer was actually charged.
>
> The lecture's 3NF design keeps `Amount` in `INVOICE ITEM` (and `Subtotal`, `Tax`, `Total` in `INVOICE`). Those stored values record what was charged at the time, so the old invoice still shows 1500.00 even after the price in `ITEM` changes.
>
> This is close to the denormalization slide: `Tax Amount` there is stored even though it could be computed from `Total Price` and the tax table. The difference is the reason. On the slide it's done for **performance** (avoid the join and calculation). Here the stored value also protects **history**, because the source value (the current price) can change later. Either way it's a deliberate choice, and the risk is the same: if someone edits `Qty` without updating `Amount`, the two disagree.

## Feynman practice

Write the answers in your own words. Don't look at the note while writing step 1.

### Feynman: Why normalize at all?

- [ ] **1. Explain it as if to a 12-year-old.** Imagine a class where every student keeps their own copy of the teacher's phone number in their notebook. The teacher gets a new number. What goes wrong? How would "keep the number in one place and just point to it" fix it, and how does that match "each piece of information in only one field" and "primary keys may repeat as foreign keys"?
- [ ] **2. Find the gaps.** Reread what you wrote. Mark with `[?]` any word a 12-year-old wouldn't understand (for example "redundancy", "data integrity", "modification problem", "foreign key").
- [ ] **3. Go back to the source and simplify.** For each `[?]`, write an analogy or example. Why do the slides say to normalize *before* physical implementation?
- [ ] **4. Organize and test.** Rewrite the explanation in 3 to 5 sentences. Could you explain it to someone in 2 minutes?

### Feynman: UNF and 1NF

- [ ] **1. Explain it as if to a 12-year-old.** Picture a box of crayons where one slot holds three crayons taped together. Why is that annoying when you want just the blue one? Connect that to a cell holding "PC1, MN2, LP1". What does it mean that searching one Student_ID should return only one set of answers?
- [ ] **2. Find the gaps.** Mark with `[?]` terms like "atomic", "repeating group", "embedded table", "functionally dependent".
- [ ] **3. Go back to the source and simplify.** For each `[?]`, use the invoice. Which attributes formed the repeating group, and why did the new relation need `Invoice_No` as part of its key?
- [ ] **4. Organize and test.** Rewrite in 3 to 5 sentences. Can you list the five steps from UNF to 1NF from memory?

### Feynman: 2NF and partial dependencies

- [ ] **1. Explain it as if to a 12-year-old.** A line on a receipt is identified by "which receipt + which product". Does the name of a product change depending on which receipt it's printed on? Does the quantity? Use that to explain why `Description` and `Price` moved out but `Qty` and `Amount` stayed.
- [ ] **2. Find the gaps.** Mark with `[?]` terms like "compound key", "partial key dependency", "whole key", "non-key attribute".
- [ ] **3. Go back to the source and simplify.** For each `[?]`, use the dependency table from the lecture (the one with ticks under `Invoice_No + Item_ID`, `Invoice_No`, `Item_ID`). Why can a relation with a one-column key never break 2NF?
- [ ] **4. Organize and test.** Rewrite in 3 to 5 sentences. Why must the original relation keep its compound key?

### Feynman: 3NF and transitive dependencies

- [ ] **1. Explain it as if to a 12-year-old.** Your student number tells the school your homeroom, and your homeroom tells them which floor you're on. Is your floor really a fact about *you*, or about your homeroom? Use this to explain `A => B => C`.
- [ ] **2. Find the gaps.** Mark with `[?]` terms like "transitive dependency", "determines", "non-key attribute".
- [ ] **3. Go back to the source and simplify.** For each `[?]`, use the invoice: which attribute determined `Invoice_Address`, and where did each one end up in 3NF?
- [ ] **4. Organize and test.** Rewrite in 3 to 5 sentences. Could you explain "the key, the whole key, and nothing but the key" to a classmate?

### Feynman: Denormalization

- [ ] **1. Explain it as if to a 12-year-old.** You could work out your total score every time someone asks by adding up all your test marks, or you could write the total on the front of your folder. What's faster? What goes wrong if you change one test mark and forget the total?
- [ ] **2. Find the gaps.** Mark with `[?]` terms like "performance", "redundant", "join".
- [ ] **3. Go back to the source and simplify.** For each `[?]`, use the Laptop row: where does the 90 come from, and which other table would you need without it?
- [ ] **4. Organize and test.** Rewrite in 3 to 5 sentences, including when you *should* and *should not* denormalize.

## Flashcards

Copy the block below into a `.txt` file and import it into Anki (File > Import), mapping column 1 to Front, column 2 to Back, and column 3 to Tags.

```
#separator:tab
#html:false
#tags column:3
What is normalization?	Structuring a database so that data redundancy and modification problems are reduced and data integrity is improved.	csd216 week-09
In a well normalized database, how many fields hold each piece of information?	Only one field in the entire database.	csd216 week-09
When may primary key values be repeated in a normalized database?	When they are part of a foreign key.	csd216 week-09
When should normalization be done?	Before physical implementation, though it can also be done on an existing database if needed.	csd216 week-09
What is a normal form?	A table structure that eliminates a certain kind of modification problem.	csd216 week-09
If a database is in 3NF, which other normal forms is it in?	2NF and 1NF (a higher normal form includes all lower ones).	csd216 week-09
List the normal forms from least to most normalized.	UNF, 1NF, 2NF, 3NF, EKNF, BCNF, 4NF, ETNF, 5NF, DKNF, 6NF.	csd216 week-09
What does BCNF stand for?	Boyce-Codd normal form.	csd216 week-09
Name the three issues that make a table un-normalized.	Repeating groups of attribute names; non-atomic attribute values; embedded tables (tables within tables).	csd216 week-09
What does "atomic" mean for an attribute value?	It is a single value, not a list or table of values.	csd216 week-09
What is usually the starting point of normalization?	The un-normalized form (UNF).	csd216 week-09
When is a relation in 1NF?	When all attributes are functionally dependent on the primary key: one value per attribute for each primary key value.	csd216 week-09
What should searching for one Student_ID return in a 1NF table?	Just one set of student attributes.	csd216 week-09
When is a relation in 2NF?	When it is in 1NF and all non-key attributes are fully functionally dependent on the whole key.	csd216 week-09
What is a partial key dependency?	A non-key attribute that depends on only part of a compound primary key.	csd216 week-09
When is a relation in 3NF?	When it is in 2NF and there are no functional dependencies between any pair of non-key attributes (no transitive dependencies).	csd216 week-09
What does A => B => C represent in the 3NF slide?	A transitive dependency: the key A determines non-key B, which determines non-key C.	csd216 week-09
Step 1 of UNF to 1NF?	Identify the primary key (you may need a surrogate key).	csd216 week-09
What do you do with a repeating group when moving to 1NF?	Remove it completely and place it in a new relation, linked by the original PK as a foreign key.	csd216 week-09
What is the primary key of the new relation created in 1NF usually made of?	Two attributes: the foreign key and a new primary key.	csd216 week-09
What are the three steps from 1NF to 2NF?	Identify attributes with partial key dependencies; move them to a new relation; make the part key they depend on its primary key.	csd216 week-09
When converting to 2NF, what must the original relation keep?	Its compound key.	csd216 week-09
What are the four steps from 2NF to 3NF?	Find attributes determined by another non-key attribute; move them to a new relation; make that non-key attribute its PK; turn it into a FK in the original relation.	csd216 week-09
In the invoice example, what was the repeating group?	Item_ID, Description, Qty, Price, Amount.	csd216 week-09
In the invoice example, which attributes depend on the whole key Invoice_No + Item_ID?	Qty and Amount.	csd216 week-09
In the invoice example, which attributes depend only on Item_ID?	Description and Price.	csd216 week-09
In the invoice example, which transitive dependency was removed for 3NF?	Invoice_No => Invoice_Name => Invoice_Address.	csd216 week-09
What are the four 3NF relations in the invoice example?	INVOICE, INVOICE ADDRESS, INVOICE ITEM, ITEM.	csd216 week-09
In the final invoice ERD, what is the relationship between INVOICE and INVOICE ITEM?	One invoice consists of one or many invoice items; each item line belongs to one invoice.	csd216 week-09
What is denormalization?	Deliberately re-introducing redundancy into a normalized design, usually for performance reasons.	csd216 week-09
In the denormalization slide, why is Tax Amount redundant?	It can be calculated from Total Price and the Tax % in the Tax table (450 x 20% = 90).	csd216 week-09
```

## Tags

#databases #normalization #normal_forms #1NF #2NF #3NF #functional_dependency #partial_dependency #transitive_dependency #denormalization #erd #datamodeling #database_design #CSD216
