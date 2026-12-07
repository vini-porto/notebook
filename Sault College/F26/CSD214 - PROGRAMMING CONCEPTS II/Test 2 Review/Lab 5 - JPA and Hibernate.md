---
tags: [csd214, test2, review, lab]
---

# Lab 5 – Persist with JPA and Hibernate

> [!summary] What the lab tried to do
> Lab 4 worked, but every niche type meant edits in **five places** of `JdbcProductRepository`. Lab 5 adds a **third implementation**, `JpaProductRepository`. You **annotate the classes** to describe the mapping, and Hibernate writes the SQL.
>
> **The goal:** let a framework do the object ↔ table mapping, and **understand what it demands from your classes in return**. Theory: [[03 - JPA and Hibernate]].

By the end:
- your niche classes are **entities** mapped onto the **same `product` table** as Lab 4, so **JDBC and JPA read and write the same rows**;
- `JpaProductRepository` needed **no changes** for your niche types;
- **one contract test suite** runs against all **three** repositories.

## How it did it, part by part

| Part | What you did | Key idea |
|---|---|---|
| 1. Add Hibernate | `hibernate-core` in `pom.xml`; a `persistence.xml` with the **persistence unit** `bookstore` | `hbm2ddl.auto=validate`: `schema.sql` still **creates** the table, and Hibernate only **checks** it and refuses to start if a column is missing or the wrong type. Passwords stay in `db.properties` (via `jpaProperties()`), never in the XML. |
| 2. Unseal the hierarchy (refactoring) | removed `sealed`, `permits`, `final`; `DesignTest` now checks the **opposite** of Lab 3 | Hibernate's **proxies are runtime subclasses**, so sealed classes break and the JPA spec forbids `final`. **`ProductForm` switches over the `ProductType` enum** instead of the class, because an enum's constants are always known and the compiler still checks every case. |
| 3. JpaProductRepository, test-first | wrote `findAll`, `count`, `deleteById` | `save` → **`merge`** in a transaction; `findById` → `find` (reading needs no transaction); `findByType` → JPQL with `type(p)`. **Every method opens and closes its own `EntityManager`**, so everything it returns is **detached**. |
| 4. Map your niche types | `@Entity` on **every** class (abstract ones too), `@DiscriminatorValue` on **concrete** classes only, `@Column` on every field, `@Enumerated(EnumType.STRING)` on enums, each class listed in `persistence.xml` | All the knowledge moved **from the repository onto the classes**, as annotations. |
| 5. Switch the app | `Main` creates an `EntityManagerFactory` and `new JpaProductRepository(emf)`; closes the factory at the end | The Lab 4 products are still there, because JPA reads the rows JDBC wrote. |

```java
// deleteById: find and remove with the SAME EntityManager, in one transaction
tx.begin();
Product product = em.find(Product.class, productId);   // managed by THIS em
if (product != null) em.remove(product);
tx.commit();
```

## The lab's deliverable questions (exam material!)
- **Why can't `deleteById` call `findById(id)` and pass the result to `remove`?**
  `findById` closed its own EntityManager, so the result is **detached**, and `remove` needs an object **managed by this EntityManager**.
- **You changed nothing in `JpaProductRepository` for your types. Where did that knowledge go?**
  Into the **annotations on the entity classes** (plus their entries in `persistence.xml`).
- **Why does adding a product run a `select` before the `insert`?**
  `merge` must find out whether a row with that id **already exists**, because the ids are assigned by our code. It's the same check `JdbcProductRepository.save` did with `exists()`.
- **You comment out `inventory.update(item)` in `editItem()`. Is the edit kept?**
  **No.** The product the form edited is **detached** (its EM was closed), so dirty checking never saw it. **`Inventory.update` is still needed with JPA.**

## Error messages → causes (perfect matching-question material)
| You see | It means |
|---|---|
| `Unknown entity type 'bookstore.domain.Apparel'` | the class isn't in `persistence.xml`, or has no `@Entity` |
| `Schema validation: missing column [apparel_sz]` | the `@Column` name doesn't match `schema.sql`, or the table needs a reset |
| `Schema validation: missing column [size]` | the field has **no** `@Column`, so Hibernate looks for a column named after the field |
| `wrong column type ... found [int] but expecting [varchar]` | the Java type doesn't match the SQL type |
| `found [varchar] but expecting [tinyint]` on an enum | the enum field is missing `@Enumerated(EnumType.STRING)` |
| `Unknown discriminator value ... APPAREL` | no entity claims that `product_type` value (missing class or `@DiscriminatorValue`) |
| `Unknown product_type: Apparel` (in `writesWhatJdbcReads`) | there's no `@DiscriminatorValue`, so Hibernate wrote the class **name** |
| a field comes back `''`, `0` or `null` | its class (often an **abstract parent**) has no `@Entity`, so its fields **aren't saved, with no error**, or the field is `@Transient` |
| `IncompatibleClassChangeError ... $HibernateProxy is not a permitted subclass` | a class is still **sealed** |
| `the switch expression does not cover all possible input values` | `ProductForm` has no `case` for one of your `ProductType` constants |
| JPA tests **skipped** | the test DB is unreachable (and skipped counts as failing in this lab) |

## JPQL used in the lab
| Query | Returns |
|---|---|
| `select p from Product p` | every product, of every type |
| `select p from Magazine p` | Magazines **including DiscMags** (polymorphic!) |
| `select p from Product p where type(p) = :type` | **exactly** that class |
| `select count(p) from Product p` | a `Long` |

> [!check] Memorize from Lab 5
> - `@Entity` on **all** classes; `@DiscriminatorValue` **only on concrete** classes (abstract ones never have rows, like `Publication`).
> - A parent without `@Entity` → **no error**, but its fields aren't saved.
> - Unsealed because of **proxies**; `ProductForm` switches over the **enum**.
> - `merge` → a SELECT before the INSERT; results are **detached** → you still need `save`/`update`.
> - `remove` needs a managed object → `find` first in the same EM.
> - `validate`: `schema.sql` creates, Hibernate checks.
