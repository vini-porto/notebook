---
tags: [csd214, test2, review, jpa]
---

# 03 – JPA and Hibernate (Lecture 07)

> [!summary] The big idea in one sentence
> Instead of writing SQL and copying fields by hand, you **describe the mapping once with annotations** (this class → this table, this field → this column), and an **ORM** (Hibernate) writes the SQL and builds the objects.

## 1. JPA vs Hibernate
| | JPA (Jakarta Persistence) | Hibernate |
|---|---|---|
| What | a **specification**: interfaces, annotations, rules | an **implementation** (the "provider") |
| Package | `jakarta.persistence` | `org.hibernate` |

- It has the same shape as JDBC: you code against a standard API and a provider implements it.
- **Hibernate uses JDBC underneath**, so the MySQL driver **stays** in `pom.xml`.
- Old tutorials use `javax.persistence`. It's the same API under the old package name.

## 2. Mapping with annotations
```java
@Entity
@Table(name = "product")
@Inheritance(strategy = InheritanceType.SINGLE_TABLE)
@DiscriminatorColumn(name = "product_type")
public abstract class Product {
    @Id @Column(name = "product_id")
    private String productId = UUID.randomUUID().toString();   // id assigned by OUR code
    @Column(name = "stock")
    private Integer stock = null;                               // null = unlimited
}

@Entity
@DiscriminatorValue("APPAREL")
public class Apparel extends Merchandise {
    @Column(name = "apparel_size") private String size = "";
    public Apparel() { }                                        // no-arg constructor
}
```

| Annotation | Meaning |
|---|---|
| `@Entity` | objects of this class are stored |
| `@Table` | in this table |
| `@Id` | the primary key |
| `@Column(name=…)` | this field's column |
| `@Inheritance(SINGLE_TABLE)` | one table for the hierarchy |
| `@DiscriminatorColumn` | the column naming each row's class |
| `@DiscriminatorValue("APPAREL")` | the value stored for **this** class |
| `@Transient` | **don't** store this field |
| `@Enumerated(EnumType.STRING)` | store an enum by its name |
| `@MappedSuperclass` | shares mappings but is **not** an entity: no table, no queries |

## 3. Rules for entity classes ⭐ (the framework shapes your domain)
- **A no-argument constructor** (public or protected). JPA creates an empty object first and fills in its fields afterwards.
- **An `@Id`.**
- **Nothing `final`** (class, methods or stored fields) and **nothing `sealed`**.
  - **Why:** to load objects lazily, Hibernate generates **proxies**, which are **subclasses created at runtime**. A sealed class only allows the subclasses it lists, so you get `IncompatibleClassChangeError: ...$HibernateProxy is not a permitted subclass`. **No setting turns proxies off.**
- Every non-static field is stored **by default**; `@Transient` leaves one out.
- `Serializable` is **not** required.
- `equals` stays based on the **id** (same row = same product). It is no longer `final` and uses the **getter**, because a proxy's own fields are empty.

## 4. Setup
- **`persistence.xml`** defines a **persistence unit**: a named list of entity classes plus settings. A class that's missing from the list gives `Unknown entity type`.
- **`hibernate.hbm2ddl.auto`**, i.e. who owns the schema:

| Value | At startup |
|---|---|
| `create` | drop and recreate the tables (**all data lost**) |
| `update` | add missing tables and columns, **never** drop or change anything |
| `validate` | **check** that the tables match the entities, and **fail** if not |
| `none` | do nothing |

- **In production:** `validate` or `none`, plus a **migration tool** (Flyway).
- **Lab 5 uses `validate`:** `schema.sql` still creates the table, and Hibernate only checks it.
- **Why not `update`?** A typo in `@Column` would quietly **add a new column**.

## 5. EntityManagerFactory vs EntityManager
| | Factory (`EntityManagerFactory`) | `EntityManager` |
|---|---|---|
| Cost | expensive (reads the mappings, checks the schema) | cheap |
| How many | **one per app** | one per **unit of work**, then close it |
| Thread-safe? | yes | **no**, never share one |

Each `EntityManager` has its own **persistence context**: the set of objects it is **currently tracking**. Within one context, `find` with the same id twice returns the **same object**.

## 6. Entity lifecycle ⭐⭐ (the heart of the lecture)
- **Managed:** tracked, and changes are written at commit.
- **Detached:** a plain object again, and changes are **not** tracked.

| Method | Does |
|---|---|
| `find(type, id)` | load by id, or `null` |
| `persist(e)` | track a **new** object → `INSERT`. Fails if the id already exists |
| `merge(e)` | copy the state onto a **managed copy** → upsert. **Returns the copy**; your object stays detached |
| `remove(e)` | delete. The object must be **managed by this EM** |
| `flush()` | run the queued SQL now |

**Dirty checking:** there is **no `update` method**.
```java
em.getTransaction().begin();
Apparel shirt = em.find(Apparel.class, id);   // managed
shirt.setStock(4);                            // no save call…
em.getTransaction().commit();                 // …UPDATE runs here, at commit
```

**The trap: every repository result is detached.** Each `JpaProductRepository` method opens an `EntityManager` and **closes it before returning**. So the objects it returns are detached, like the new objects JDBC builds. **Rule: change it, then save it** (Leak 1 again).

```java
tx.begin();
em.merge(product);       // the managed COPY is returned (and ignored!)
product.setStock(5);     // product is still detached → not saved
tx.commit();             // database keeps the old stock
// ✔  Product saved = em.merge(product); saved.setStock(5);
```

**Why `merge` and not `persist` in `save`?** The ids are **assigned by us** (a UUID), so JPA can't tell new from existing by looking at the id. `merge` **checks first** (that's the **SELECT before the INSERT** you see with `show_sql`) and then inserts or updates. It's the same as the JDBC `exists ? UPDATE : INSERT`.

**Id strategies:**
- *assigned* (our code, e.g. `Product`);
- `IDENTITY` (the database assigns it after the INSERT; **every Lab 6 entity uses this**);
- `SEQUENCE`;
- `UUID`.

With a generated id, `null` means **new**.

## 7. Transactions
Every **write** must be inside a transaction: `tx.begin()` … `tx.commit()`, or `rollback()` on failure.

**The catch:** each repository method starts **its own** transaction, so two `save` calls **can't roll back together**. Spring fixes this in Lab 6: put `@Transactional` on the **service** method, and the repository calls **join** that one transaction.

## 8. JPQL
```java
em.createQuery("select m from Merchandise m where m.name = :name", Merchandise.class)
  .setParameter("name", name).getResultList();
```
- It uses **class and field names**, not table and column names.
- `:name` parameters are safe from injection. **Concatenating is still unsafe.**
- **JPQL is polymorphic:** `select m from Merchandise m` also returns **Apparel**. For the exact type, use `where type(p) = :type`. This matches `getClass() == type` in memory and `product_type = ?` in JDBC.
- Other ways to query:
  - **native SQL**, for a database-only feature;
  - the **Criteria API**, for queries built from optional filters at runtime;
  - **derived queries** (Lab 6).

## 9. Relationships (know the vocabulary)
```java
@OneToMany(mappedBy = "order", cascade = CascadeType.ALL, orphanRemoval = true)
private List<OrderLine> lines;                 // inverse side
@ManyToOne(fetch = FetchType.LAZY)
private CustomerOrder order;                   // OWNING side: holds the foreign key
```
- The **owning side** has the foreign key. In one-to-many, that's the **many** side. `mappedBy` goes on the **other** side.
- **cascade:** an operation on the order also applies to its lines.
- **orphanRemoval:** a line removed from the list is **deleted**.
- **Lazy loading:** the field is a proxy until first use, and then a SELECT runs.
  - **N+1 problem:** 100 lines, touch each `product` → **101 queries**.
  - **`LazyInitializationException`:** a lazy field touched **after the EM closed**.
  - That's why Lab 6's `Sale` **copies** the product's name and price: no lazy loading, and the price stays as it was when sold.

## 10. JDBC or JPA?
- **JDBC:** lots of code, full control, few surprises.
- **JPA:** little code, many concepts, and surprises (lazy loading, flush timing, proxies). The domain also has to follow the framework's rules.

> [!warning] 🎯 Exam traps
> - "Hibernate replaces JDBC, so remove the driver" → **False**.
> - "A setting turns proxies off so you can keep `sealed`" → **False**.
> - "Dirty checking saves any changed object at the next commit, anywhere" → only **managed** objects of **that** EM.
> - "`merge` makes the object you pass managed" → **False**: it returns a managed **copy**.
> - "Commit flushes every object the code touched" → only managed ones.
> - "`validate` adds missing columns" → **False**: it only checks.
> - "Entities must implement `Serializable`" → **False**.

> [!check] Memorize
> - JPA is the spec; Hibernate is the provider, built on JDBC.
> - Entity rules: **no-arg constructor, @Id, nothing final or sealed** (because of proxies).
> - One factory; one EM per unit of work (not thread-safe).
> - **Managed** = saved at commit. **Detached** = needs `merge`. `merge` returns the managed copy.
> - `remove` needs a managed object, so you must `find` first in the same EM.
> - JPQL is polymorphic → `type(p) = :type`.
> - The owning side has the FK; `mappedBy` goes on the other side.
> - N+1 queries; `LazyInitializationException` after the EM closes.
