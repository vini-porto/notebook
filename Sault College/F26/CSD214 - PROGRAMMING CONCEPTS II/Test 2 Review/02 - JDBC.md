---
tags: [csd214, test2, review, jdbc]
---

# 02 – JDBC (Lecture 06)

> [!summary] The big idea in one sentence
> **JDBC** (`java.sql`) is Java's standard way to **send SQL to a database and read rows back**. You write every statement and every field ↔ column copy **by hand**.

## 1. How the pieces fit
- `Connection`, `PreparedStatement` and `ResultSet` are **interfaces**. A vendor's **driver** (e.g. `mysql-connector-j` in `pom.xml`) implements them.
- Your code never names a MySQL class. **JDBC is itself an example of DIP.** Changing database = changing the **driver + URL**, *mostly*.
- The abstraction **leaks**: each database speaks a slightly different **SQL dialect** (`INSERT ... ON DUPLICATE KEY UPDATE` is MySQL-only).
- Modern drivers **register themselves**, so the old `Class.forName(...)` call isn't needed.
- URL: `jdbc:mysql://db:3306/csd214-labs` (protocol : driver : host : port : database). Settings live in `db.properties`, and environment variables override them. **Passwords never go in Git.**

## 2. CRUD and the core methods

| Operation | SQL | JDBC method | Returns |
|---|---|---|---|
| Create | `INSERT` | `executeUpdate()` | number of rows affected |
| Read | `SELECT` | `executeQuery()` | a `ResultSet` |
| Update | `UPDATE` | `executeUpdate()` | number of rows affected |
| Delete | `DELETE` | `executeUpdate()` | number of rows affected |

The life of a query: **open → prepare → bind → execute → read → CLOSE**

```java
String sql = "SELECT name, price FROM product WHERE product_type = ?";
try (Connection conn = database.getConnection();
     PreparedStatement ps = conn.prepareStatement(sql)) {
    ps.setString(1, "MERCHANDISE");              // parameters start at 1, not 0!
    try (ResultSet rs = ps.executeQuery()) {
        while (rs.next()) {                      // starts BEFORE the first row
            String name = rs.getString("name");
            BigDecimal price = rs.getBigDecimal("price");
        }
    }
}
```

- A `ResultSet` is a **cursor**, not a list. It starts **before** the first row, and `next()` moves forward, returning `false` when there are no more rows. For a single row, use `if (rs.next())`.
- **try-with-resources** closes everything **in reverse order, even when an exception is thrown**. If you forget to close, it works in a quick test and then fails with **"Too many connections"** after a few hundred requests.

## 3. Types and the NULL trap ⭐

| SQL | Java |
|---|---|
| `VARCHAR` | `String` |
| `INT` | `int` / `Integer` |
| `DECIMAL(10,2)` | `BigDecimal` (that's why money isn't `double`) |
| `DATE` | `LocalDate` (`java.util.Date` is a moment in time, and the time part gets silently dropped) |

```java
int stock = rs.getInt("stock");                        // NULL becomes 0 → "unlimited" turns into "sold out"!
Integer stock = rs.getObject("stock", Integer.class);  // NULL stays null ✔
if (p.getStock() == null) ps.setNull(4, Types.INTEGER); // writing has the same problem in reverse
```
A primitive **can't hold null**, and there is **no error**. The data is just wrong.

## 4. SQL injection ⭐

```java
String sql = "SELECT * FROM product WHERE name = '" + name + "'";   // ❌
```
A user types `' OR '1'='1` and the database receives `WHERE name = '' OR '1'='1'`, so **every row matches**. The input was treated as **code**, not **data**. The name `O'Brien` also breaks the SQL.

```java
String sql = "SELECT * FROM product WHERE name = ?";                 // ✔
ps.setString(1, name);   // SQL and values travel SEPARATELY
```
**Rule: never concatenate user input into SQL.** A test that searches for `O'Brien` catches the bug right away.

## 5. Objects vs tables (the impedance mismatch)
Objects have identity, **inheritance** and references. Tables have primary keys, **no inheritance** and foreign keys.

**Single-table inheritance** (the bookstore's choice):
- the whole hierarchy goes in **one** `product` table;
- a **discriminator** column (`product_type`) says which class each row is;
- columns that don't apply to a type are **NULL**, so every type-specific column must **allow NULL**.

| Strategy | Trade-off |
|---|---|
| Single table | simple and fast; many nullable columns |
| Table per concrete class | no unused columns; "find all" must combine tables |
| Joined | normalized; every read needs joins |

- **Discriminator values** are stable constants you control (`"APPAREL"`), **not** `getClass().getName()`. Rename a class and every old row would break.
- `bindColumns` (object → row) starts every column as NULL, then fills in what applies. `mapRow` (row → object) reads the discriminator first, then builds the right subclass.
- `mapRow` switches over a **String**, so the compiler can't check that every type is covered and a `default` is required.

## 6. Exception translation
```java
public class RepositoryException extends RuntimeException {      // UNCHECKED
    public RepositoryException(String message, Throwable cause) { super(message, cause); }
}
...
} catch (SQLException e) {
    throw new RepositoryException("Could not save product " + id, e);   // keep the cause!
}
```
- `SQLException` is **checked** and part of `java.sql`. If it were in the interface, JDBC would leak (DIP violated), and the in-memory version would have to pretend it could throw it.
- **Wrap it, keep the cause, add context.** If you forget `e`, the real reason disappears from the stack trace.

## 7. Transactions ⭐

**ACID:**
- **Atomic:** all of it or none of it.
- **Consistent:** valid state → valid state.
- **Isolated:** others don't see half-finished work.
- **Durable:** survives a crash once committed.

By default JDBC is in **auto-commit** mode: **each statement is its own transaction**.
```java
try (Connection conn = database.getConnection()) {
    conn.setAutoCommit(false);
    try {
        reduceStock(conn, productId);   // UPDATE
        recordSale(conn, productId);    // INSERT
        conn.commit();                  // both happen
    } catch (SQLException e) {
        conn.rollback();                // neither happens
        throw e;
    }
}
```
- Both steps must use the **same `Connection`**.
- try-with-resources **closes**; it does **not** roll back.
- **Who decides where a transaction starts?** Not the repository. A **service** does (see Lecture 08).

## 8. Schema, pools and tests
- `CREATE TABLE IF NOT EXISTS` **never changes an existing table**. A new field doesn't get its column.
  - A reset script that drops the table works for development and is **unacceptable** for real data.
  - Real projects use **migrations** (Flyway): numbered scripts, each applied once.
- **Connection pool** (HikariCP, Spring's default): connections are borrowed and returned instead of opened each time. Code written with `getConnection()` + try-with-resources **doesn't change**.
- **Don't mock JDBC.** A mock test only repeats the implementation and can't catch typos in column names, bad SQL, wrong parameter order or the NULL trap. Test JDBC with **integration tests against a real DB**, reusing the **contract test**.
  - `assumeTrue(database.isReachable())`: with no DB, tests are **skipped**, not failed.
  - `DELETE FROM product` before each test keeps tests independent.

> [!warning] 🎯 Exam traps
> - "try-with-resources rolls back on an exception" → **False**: it only closes.
> - "JDBC groups all statements on a connection into one transaction" → **False**: auto-commit is ON.
> - "The driver escapes quotes for you in a plain `Statement`" → **False**.
> - "Parameters start at 0" → **False**: they start at **1**. It **compiles** but fails at runtime.
> - "`getInt` throws on NULL" → **False**: it silently returns 0.
> - "Raise `max_connections`" to fix a leak → it only **delays** the problem.
> - "Make `RepositoryException` checked to force callers to handle it" → **False**: the lecture keeps it unchecked.

> [!check] Memorize
> - `executeQuery` → `ResultSet`; `executeUpdate` → number of rows.
> - Indexes start at **1**; the cursor starts **before** row 1.
> - **try-with-resources** for Connection, Statement and ResultSet.
> - **`?` parameters**, never `+`.
> - Use **`getObject(col, Integer.class)`** for nullable numbers.
> - Translate to an **unchecked** `RepositoryException(msg, e)`.
> - Auto-commit is on by default; for a unit of work use `setAutoCommit(false)` + `commit`/`rollback` on **one** connection.
