---
tags: [csd214, test2, review, lab]
---

# Lab 4 – Repositories and JDBC

> [!summary] What the lab tried to do
> Give the bookstore a **memory that outlasts the program**, in two halves:
> 1. **Parts 1–3:** put storage **behind an interface** (`ProductRepository`), starting with an in-memory version.
> 2. **Parts 4–6:** write a **second implementation with JDBC** that stores products in MySQL. Then switch the app over with a **one-line change in `Main`**.
>
> **The goal:** depend on an abstraction, not on how data is stored. Theory: [[01 - Repository Pattern]] and [[02 - JDBC]].

```
bookstore
├── domain       Product + subclasses
├── inventory    Inventory: the RULES (no longer stores anything)
├── repository   ProductRepository + InMemory… + Jdbc…      (new)
├── database     Database: connection settings + schema.sql   (new)
└── ui.console   ConsoleUI, ProductForm, ConsoleInput
```

## How it did it, part by part

| Part | What you did | Why it matters for the test |
|---|---|---|
| 1. Dates | `java.util.Date` → **`LocalDate`** | A magazine's issue date is a **calendar day**, while `Date` is a **moment in time**. A SQL `DATE` holds only a day. `LocalDate` is immutable and maps straight to `DATE`. (Careful: `Calendar` months start at 0, `LocalDate` months start at 1.) |
| 2. Repository, test-first | `ProductRepository` + `ProductRepositoryContractTest` (abstract) + `InMemoryProductRepository` with a **LinkedHashMap** | Tests are written **once against the interface**, and each implementation gets a tiny subclass. Every niche class's `toString()` must list **every field**, or the contract test can't notice a lost field. |
| 3. Inventory uses it | `Inventory(ProductRepository)` via the constructor (DI); `update()` and `sell()` call `save`; `ConsoleUI.editItem()` calls `inventory.update(item)` | The new rule: **after changing a product, always save it**. A **spy** (an in-memory repository that records every `save`) tests this. |
| 4. MySQL | one `product` table for **every** type (single table), with a `product_type` column; type-specific columns **allow NULL** | NULL is needed because a Ticket row has no `author`, and so on. |
| 5. JdbcProductRepository | `TYPE_NAMES`, `INSERT`/`UPDATE`, `bindColumns`, `mapRow`, `?` parameters, `RepositoryException` | Each new niche type meant changes in **five places**. That pain is the reason for Lab 5. |
| 6. Switch | `new InMemoryProductRepository()` → `new JdbcProductRepository(database)` in `Main` | **Only one line changed**, thanks to DIP + OCP + LSP. |

## The five places each niche type needed (JDBC)
1. `schema.sql`: a nullable column per field.
2. `TYPE_NAMES`: class → a stable discriminator value (`"APPAREL"`).
3. `INSERT` and `UPDATE`: **the same columns in the same order**, with `product_id` **last** in both, so that **one `bindColumns` can bind either statement**.
4. `bindColumns`: set every column to NULL first, then fill what applies (`if (p instanceof Merchandise m) ...`).
5. `mapRow`: read the discriminator, build the right subclass, and read nullable numbers with `getObject(..., Integer.class)`.

## The lab's deliverable questions (exam material!)
- **How does one abstract test class check every future implementation?**
  The abstract class holds all the tests; each subclass only answers "how do I create an empty repository?" (`createRepository()`).
- **Why does `assertSameProduct` compare the class, the id AND `toString()`?**
  - `equals` only compares `productId`, so a lost field would still pass `assertEquals`.
  - `assertSame` fails against a database, because `findById` returns a **new object**.
- **SQL injection with `O'Brien`:** with concatenation, the apostrophe ends the string and the SQL breaks. Nastier input like `' OR '1'='1` becomes code.
- **Why `getObject("stock", Integer.class)` and not `getInt`?** `getInt` turns NULL ("unlimited") into **0** ("sold out"). The contract test with a ticket of unlimited stock catches it.
- **Why translate `SQLException` into `RepositoryException`?** Otherwise `Inventory` and `ConsoleUI` would have to know about JDBC (DIP), and the interface would leak.
- **Which classes didn't change when you switched to MySQL?** `Inventory`, `ConsoleUI`, `ProductForm` and the domain. That's **DIP**: they depend on the interface. Adding the storage was **OCP**.
- **The experiment** (very likely as a test question): comment out the `save` in `Inventory.sell()`.
  - **`InventoryStorageTest` (the spy) fails**, because it checks that `save` was called.
  - **`InventoryTest` still passes**, because the in-memory repository holds **the same object**, so the lowered stock is already "stored".
  - **In the real app**, the stock goes back to its old value after a restart, because the database only knows about a change when it's told.

> [!check] Memorize from Lab 4
> - `Main` is the composition root, and switching storage = 1 line.
> - Contract test = an abstract class + one subclass per implementation.
> - `LinkedHashMap`: lookup by id + insertion order + replace in place.
> - Change → **save** (the spy test catches a missing save, the in-memory test doesn't).
> - INSERT/UPDATE use the same column order, with `product_id` last.
> - Use `LocalDate` for a day; `DATE` drops the time.
