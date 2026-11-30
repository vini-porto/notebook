# JPA and Hibernate

> [!note] Where this lecture fits
> Lecture 07 ("Jakarta Persistence (JPA) and Hibernate: letting a framework map objects to tables") continues the bookstore app from [[Week 6 - JDBC]]. `ProductRepository` already has two implementations: `InMemoryProductRepository` and `JdbcProductRepository`. This lecture adds a third one, `JpaProductRepository`, where a framework writes the SQL for us. As before, `Inventory` and `ConsoleUI` **do not change**.

By the end of the lecture you should be able to:

- explain what an **[[Object-Relational Mapping|ORM]]** does, and the difference between **[[JPA|Jakarta Persistence (JPA)]]** and **[[Hibernate]]**
- map a class hierarchy to tables with **JPA annotations**, and choose an **inheritance strategy**
- configure a **persistence unit** and create an `EntityManagerFactory`
- use an `EntityManager` to **find, merge, and remove** entities, and describe their **lifecycle**
- write **[[JPQL]]** queries, including exact-type queries over a hierarchy
- read a **relationship** mapping and identify its **owning side**
- explain how a framework can **impose rules on the domain model**
- weigh the **trade-offs** of an ORM against hand-written JDBC

```mermaid
mindmap
  root((JPA and Hibernate))
    The idea
      ORM
      JPA is the spec
      Hibernate is the provider
      JDBC underneath
    Mapping
      Entity annotations
      SINGLE_TABLE
      Rules for entity classes
    Setup
      persistence.xml
      hbm2ddl.auto
      Factory and managers
    Working with entities
      Persistence context
      Lifecycle
      Dirty checking
      Transactions
    Queries
      JPQL
      Polymorphic queries
      Native, Criteria, Derived
    Design costs
      Proxies break sealed
      Annotations in the domain
      Identity equals
    Relationships
      Owning side
      Cascade and orphanRemoval
      Lazy loading and N+1
```

---

## Where we left off

At the end of the JDBC lecture, `ProductRepository` had two implementations:

| Implementation | Notes |
|---|---|
| `InMemoryProductRepository` | data lives in a `LinkedHashMap`, gone when the program exits |
| `JdbcProductRepository` | stores products in MySQL, about **225 lines** |

Most of those 225 lines repeat the same few jobs, all done by hand:

- writing `INSERT`, `UPDATE`, `SELECT`, `DELETE`
- binding fields to `?` parameters (`bindColumns`)
- building the right subclass from a row (`mapRow`)
- `NULL` handling, discriminator values, and try/catch/translate

> [!warning] The pain point
> **Every new field means editing four places**: the SQL, `bindColumns`, `mapRow`, and the schema. Forget one and the bug only shows up at runtime.

So the lecture asks:

> [!important] The question
> What if the **mapping** were written down once, and something else wrote the SQL?

---

## Object-Relational Mapping (ORM)

> [!note] Definition
> An **[[Object-Relational Mapping|ORM]]** maps between objects and tables **automatically**, from a description of how they correspond.

- **You** describe the mapping: which class goes to which table, which field goes to which column.
- **The ORM** writes the SQL and builds the objects.
- You work with **objects**; the ORM deals with **rows**.

> [!example] Analogy
> In the JDBC version you were the translator: every time an object went to the database, you translated it into SQL by hand, and translated rows back into objects. With an ORM you write a dictionary once (the mapping), and a professional translator (Hibernate) uses it for every conversation.

### JPA vs Hibernate

These two names are often used as if they were the same thing. They are not.

| | JPA | Hibernate |
|---|---|---|
| What it is | a **specification**: interfaces, annotations, rules | an **implementation** of that specification |
| Package | `jakarta.persistence` | `org.hibernate` |
| You depend on | `EntityManager`, `@Entity`, ... | only at runtime, as the **provider** |
| Alternatives | | EclipseLink, OpenJPA |

- **Jakarta Persistence** has been the official name since 2019. **JPA** is the name people use day to day.
- **Hibernate 7** implements **Jakarta Persistence 3.2**.
- Old tutorials import `javax.persistence`. It is the same API under the old package name.

> [!tip] How to remember it
> JPA is the **contract**, Hibernate is the **company that fulfils it**. Your code is written against the contract, so in theory you could swap Hibernate for EclipseLink without changing your repository code. It is the same idea as coding against `ProductRepository` instead of a concrete class.

### How the pieces fit

```mermaid
flowchart LR
    A["Your code<br/>JpaProductRepository"] -->|calls| B["JPA API<br/>jakarta.persistence"]
    B -.->|implemented by| C["Hibernate<br/>JPA provider"]
    C -->|generates SQL| D["JDBC +<br/>MySQL driver"]
    D <--> E[(MySQL)]
```

- **Same shape as JDBC:** you code against a standard API, and a provider implements it ([[Dependency Inversion Principle]] again).
- Hibernate **uses JDBC underneath**. Everything from the JDBC lecture still happens; you just don't write it.
- `pom.xml` adds `org.hibernate.orm:hibernate-core` and **keeps** the MySQL driver, because Hibernate still needs it to talk to MySQL.

---

## Entities: mapping with annotations

> [!note] Definition
> An **[[Entity (JPA)|entity]]** is a class whose objects are stored as rows in a table.

Instead of SQL, `bindColumns`, and `mapRow`, you put **[[Annotations|annotations]]** on the class. **The annotations are the mapping.**

```java
@Entity
@DiscriminatorValue("MERCHANDISE")
public class Merchandise extends Product {
    @Column(name = "name")
    private String name = "";

    public Merchandise() {
        setStock(0);
    }
    ...
}
```

```java
@Entity
@DiscriminatorValue("APPAREL")
public class Apparel extends Merchandise {
    @Column(name = "apparel_size")
    private String size = "";

    public Apparel() {
    }
    ...
}
```

### The root of the hierarchy

Most of the mapping sits on `Product`, the abstract class at the top:

```java
@Entity
@Table(name = "product")
@Inheritance(strategy = InheritanceType.SINGLE_TABLE)
@DiscriminatorColumn(name = "product_type", length = 20)
public abstract class Product implements SaleableItem {
    @Id
    @Column(name = "product_id", length = 36)
    private String productId = UUID.randomUUID().toString();

    @Column(name = "price", precision = 10, scale = 2, nullable = false)
    private BigDecimal price = toCents(BigDecimal.ZERO);

    @Column(name = "stock")
    private Integer stock = null;   // null means unlimited
    ...
}
```

### What each annotation says

| Annotation | Meaning |
|---|---|
| `@Entity` | objects of this class are stored |
| `@Table(name = "product")` | in this table |
| `@Id` | this field is the **[[Primary Key|primary key]]** |
| `@Column(name = ...)` | this field's column, its size, and whether it can be null |
| `@Inheritance(SINGLE_TABLE)` | one table for the whole hierarchy |
| `@DiscriminatorColumn` | the column that names each row's class |
| `@DiscriminatorValue("APPAREL")` | the value stored in that column for this class |

> [!example] Reading the annotations out loud
> On `price`: "store this in the `price` column, as a number with up to 10 digits, 2 of them after the decimal point, and never allow it to be empty." That one line replaces the `price` part of the `CREATE TABLE`, the `setBigDecimal` call in `bindColumns`, and the `getBigDecimal` call in `mapRow`.

### The same table as lab 4

```mermaid
classDiagram
    direction TB
    class Product {
        productId
        price
        stock
    }
    class Ticket {
        description
    }
    class Merchandise {
        name
    }
    class Apparel {
        size
    }
    class product_table["product table"] {
        product_id
        product_type
        price
        stock
        name
        apparel_size
        description
    }
    Product <|-- Ticket
    Product <|-- Merchandise
    Merchandise <|-- Apparel
    Product ..> product_table : maps to
```

The `@Column` names match `schema.sql`, so **the JDBC and JPA versions read and write the same rows**. You could save a product with one repository and load it with the other.

### Inheritance strategies

JPA can map a class hierarchy in three ways. You met the same three ideas in the JDBC lecture, where you had to code them by hand.

| `InheritanceType` | Tables | Trade-off |
|---|---|---|
| `SINGLE_TABLE` | one, plus a discriminator column | fast; subclass columns must be **nullable** |
| `JOINED` | one per class | every read needs **joins** |
| `TABLE_PER_CLASS` | one per concrete class | needs `UNION` to query the parent; **optional** in the spec |

- `SINGLE_TABLE` is the **default**.
- Its cost: a `Ticket` row has no `name`, so the `name` column **can't be `NOT NULL`**.
- `@MappedSuperclass` shares mappings with subclasses but is **not an entity**: it has no table and you can't query it.

```mermaid
flowchart TD
    Q{"How should the hierarchy<br/>become tables?"} --> S["SINGLE_TABLE<br/>1 table + discriminator"]
    Q --> J["JOINED<br/>1 table per class"]
    Q --> T["TABLE_PER_CLASS<br/>1 table per concrete class"]
    S --> S1["Fast reads<br/>subclass columns nullable"]
    J --> J1["Normalized<br/>joins on every read"]
    T --> T1["UNION for parent queries<br/>optional in the spec"]
```

> [!warning] `@MappedSuperclass` is not a lighter `@Entity`
> If `Product` were a `@MappedSuperclass`, you could not write `select p from Product p`, because `Product` would not be an entity. Use it only to share fields, never when you need to query the parent type.

### Rules for entity classes

JPA puts conditions on any class you mark `@Entity`:

- It needs a **no-argument constructor** (`public` or `protected`). JPA builds the object first, then fills in its fields.
- It needs an **`@Id`**. When `@Id` is on a **field**, JPA reads and writes fields directly, without calling getters or setters.
- **Nothing can be `final`**: not the class, not its methods, not its persistent fields.
- Every non-`static` field is mapped **by default**. Use `@Transient` to leave one out.
- JPA already knows how to map `String`, `Integer`, `BigDecimal`, `LocalDate`, `boolean`, enums, and more.
- `Serializable` is **not** required. It only matters when sending detached entities by value. Lab 2 removed it.

> [!tip] Why a no-arg constructor?
> When Hibernate loads a row it does not know which values your constructor expects. So it calls `new Apparel()` with no arguments, then sets `productId`, `price`, `stock`, `name`, and `size` one by one from the columns.

---

## Configuration

### `persistence.xml`

```xml
<!-- src/main/resources/META-INF/persistence.xml -->
<persistence-unit name="bookstore" transaction-type="RESOURCE_LOCAL">
    <class>bookstore.domain.Product</class>
    ...
    <class>bookstore.domain.Merchandise</class>
    <class>bookstore.domain.Apparel</class>
    <properties>
        <property name="hibernate.hbm2ddl.auto" value="update"/>
        <property name="hibernate.show_sql" value="false"/>
    </properties>
</persistence-unit>
```

> [!note] Definition
> A **[[Persistence Unit|persistence unit]]** is a named set of entity classes plus settings. Here it is called `bookstore`.

> [!warning] Forgetting a class
> Add every product class to the `<class>` list, or Hibernate won't know it exists. A new product type that is missing here is not an entity as far as Hibernate is concerned.

### `hbm2ddl.auto`: who owns the schema?

This setting decides what Hibernate does to the tables at startup.

| Value | What Hibernate does at startup |
|---|---|
| `create` | drops the tables and creates them again (**all data lost**) |
| `update` | creates missing tables and columns; never drops anything |
| `validate` | checks the tables match the entities; fails if not |
| `none` | nothing; the schema is managed elsewhere |

- The lab uses `update` (and `create` for one run when you `reset`).
- `update` never changes Hibernate's `CHECK` constraint on `product_type`. So when you add a **new product type, you need a reset**.
- In production, use `validate` or `none`, plus a **migration tool**.
- The standard (provider-independent) setting is `jakarta.persistence.schema-generation.database.action`, with the values `none`, `create`, `drop-and-create`, `drop`. `update` and `validate` are **Hibernate extras**.

> [!warning] `create` deletes your data
> `create` is useful for a clean start in a lab. Leaving it on means every restart wipes the database.

### Connection settings stay out of the XML

The URL, user, and password are not in `persistence.xml`. They come from the same `db.properties` file and environment variables as lab 4, and are passed in code:

```java
// Database.java
public Map<String, String> jpaProperties() {
    return Map.of(
            "jakarta.persistence.jdbc.url", url,
            "jakarta.persistence.jdbc.user", user,
            "jakarta.persistence.jdbc.password", password);
}
```

```java
// Main.java
EntityManagerFactory emf =
        Persistence.createEntityManagerFactory("bookstore", database.jpaProperties());
ProductRepository repository = new JpaProductRepository(emf);
```

- `jakarta.persistence.*` settings work with **any provider**.
- `hibernate.*` settings only work with Hibernate.

---

## Factory and managers

```mermaid
flowchart TD
    F["EntityManagerFactory<br/>one per application<br/>slow to create"] --> E1["EntityManager<br/>save"]
    F --> E2["EntityManager<br/>findById"]
    F --> E3["EntityManager<br/>findAll"]
    E1 --- P1[("persistence<br/>context")]
    E2 --- P2[("persistence<br/>context")]
    E3 --- P3[("persistence<br/>context")]
```

| | `EntityManagerFactory` | `EntityManager` |
|---|---|---|
| What it does | reads the mappings, checks the schema, opens connections | does the actual work: find, save, delete, query |
| Cost | expensive | cheap |
| How many | **create once** per application | one per **unit of work**, then close it |
| Thread-safe? | **yes** | **no**, never share one |

- Each `EntityManager` has its own **persistence context**.

> [!example] Analogy
> The factory is a restaurant kitchen: expensive to build, you only have one. Each `EntityManager` is one waiter's notepad for one table's order. You throw the page away when the table leaves, and two waiters never write on the same page.

---

## The persistence context

> [!note] Definition
> The **[[Persistence Context|persistence context]]** is the set of entity objects an `EntityManager` is **currently tracking**.

The lecture asks: *if you change a tracked object, do you need to tell JPA?* The answer comes after the API and the lifecycle.

### The `EntityManager` API

| Method | What it does |
|---|---|
| `find(type, id)` | load by primary key, or return `null` |
| `persist(entity)` | track a **new** object; `INSERT` at commit |
| `merge(entity)` | copy its state onto a **tracked** copy; upsert at commit |
| `remove(entity)` | delete a tracked object at commit |
| `flush()` | run the queued SQL **now**, inside the transaction |
| `clear()` / `detach(entity)` | stop tracking everything / one object |
| `createQuery(jpql, type)` | build a JPQL query |

### The entity lifecycle

```mermaid
stateDiagram-v2
    state "New (just constructed)" as New
    state "Managed (tracked by an EntityManager)" as Managed
    state "Detached (EntityManager closed)" as Detached
    state "Removed (deleted at commit)" as Removed
    [*] --> New : new Apparel(...)
    [*] --> Managed : find() / query
    New --> Managed : persist()
    Managed --> Detached : close() / clear()
    Detached --> Managed : merge() returns a managed copy
    Managed --> Removed : remove()
    Removed --> [*] : commit
```

- **Managed:** changes are tracked and written at commit.
- **Detached:** a plain Java object again. Changes are **not** tracked.
- `merge` returns a **managed copy**. The object you passed in never becomes managed.

> [!warning] Common mistake with `merge`
> ```java
> em.merge(product);
> product.setStock(5);   // changes the detached original: ignored
> ```
> Keep working with the **returned** object: `Product saved = em.merge(product);`

### Dirty checking

```java
try (EntityManager em = emf.createEntityManager()) {
    em.getTransaction().begin();
    Apparel shirt = em.find(Apparel.class, id);   // managed
    shirt.setStock(4);                            // no save call...
    em.getTransaction().commit();                 // ...UPDATE product SET stock = 4 ...
}
```

- At commit, Hibernate compares each managed object with the state it had when it was loaded. That comparison is called **[[Dirty Checking|dirty checking]]**, and any difference becomes an `UPDATE`.
- So the answer to the question above: **no**. A managed object's changes are saved automatically.
- Inside one persistence context, calling `find` twice with the same id returns **the same object**. The persistence context works as a **first-level cache**.

### Every result is detached

In our repository, things work differently:

- Each `JpaProductRepository` method opens an `EntityManager` and **closes it** before returning.
- So every product it returns is **detached**, just like the new objects `JdbcProductRepository` builds.
- Remember **Leak 1** from the [[Week 5 - The Repository Pattern|Repository lecture]]:

```java
Product bag = repository.findById(id).orElseThrow();
bag.setStock(3);
// forgot repository.save(bag)  ->  the change is lost
```

> [!important] Same rule as before
> **Change it, then save it.** Dirty checking only helps while the `EntityManager` is open, and the repository closes it before you ever see the object.

---

## Transactions

Every **write** happens inside a [[Database Transactions|transaction]]:

```java
EntityTransaction tx = em.getTransaction();
tx.begin();
Product saved = em.merge(product);
tx.commit();          // or tx.rollback() if anything failed
```

**[[ACID]]** from the JDBC lecture still applies. JPA wraps the JDBC calls `setAutoCommit(false)`, `commit`, and `rollback`.

### A repository transaction?

There are two different ideas of "a transaction":

| | Unit of work | One write |
|---|---|---|
| Covers | stock **and** sale | one `save` |
| Decided by | a **service** | JPA's rules |
| In JDBC | `setAutoCommit(false)` | **auto-commit** |

- The JDBC lecture's rule is about the **unit of work**: only a service knows which steps belong together.
- JPA writes **nothing** outside a transaction, so each writing repository method starts a small transaction of its own.

### The catch

- Each repository method opens its **own** `EntityManager` and transaction.
- So two `save` calls **can't roll back together**. If selling a product means lowering stock and recording a sale, and the second save fails, the first one has already been committed.
- Spring fixes this in lab 6:
  - `@Transactional` goes on the **service** method and sets the boundary.
  - [[Spring Data]] repository methods **join** that transaction instead of starting their own.

```mermaid
flowchart LR
    subgraph Now["Lab 5: JpaProductRepository"]
        A1["save(stock)"] --> T1["tx 1 commit"]
        A2["save(sale)"] --> T2["tx 2 fails"]
    end
    subgraph Later["Lab 6: Spring"]
        S["@Transactional service method"] --> B1["save(stock)"]
        S --> B2["save(sale)"]
        B1 --> T3["one tx: both or neither"]
        B2 --> T3
    end
```

### When does the SQL run?

```mermaid
sequenceDiagram
    participant R as JpaProductRepository
    participant EM as EntityManager
    participant PC as Persistence context
    participant DB as MySQL
    R->>EM: tx.begin()
    R->>EM: merge(apparel)
    EM->>DB: SELECT ... WHERE product_id = ?
    EM->>PC: copy fields onto a managed Apparel
    EM-->>R: managed copy
    R->>EM: tx.commit()
    EM->>PC: what changed?
    EM->>DB: INSERT or UPDATE product ...
    Note over EM,DB: SQL runs at flush time, not when merge() is called
```

- Hibernate **queues** changes and **flushes** them at commit (or earlier, right before a query that needs them).
- Set `hibernate.show_sql` to `true` to see every statement Hibernate sends.

> [!tip] Debugging tip
> If something "isn't being saved", turn on `show_sql` first. You will see whether Hibernate sent an `UPDATE` at all, and when.

---

## JPQL

> [!note] Definition
> **[[JPQL]] (Jakarta Persistence Query Language)** looks like SQL, but works on **entities and fields** instead of tables and columns.

```java
em.createQuery("select p from Product p", Product.class).getResultList();

em.createQuery("select m from Merchandise m where m.name = :name", Merchandise.class)
  .setParameter("name", name)
  .getResultList();
```

- `Merchandise` and `name` are **Java names** (class and field). Hibernate translates them to `product` and `name` columns.
- **Named parameters** (`:name`) are bound the same way as `?` in JDBC, so they are safe from [[SQL Injection]].

> [!warning] Don't concatenate in JPQL either
> `"... where m.name = '" + name + "'"` has the same injection problem as concatenated SQL. Always use `:name` and `setParameter`.

### Queries are polymorphic

```java
em.createQuery("select m from Merchandise m", Merchandise.class)
```

- This returns `Merchandise` **and** `Apparel` objects, because an `Apparel` **is a** `Merchandise` ([[Polymorphism]]).
- Our contract says `findByType(Merchandise.class)` returns **exactly** that type. So compare the class itself with `type(p)`:

```java
em.createQuery("select p from Product p where type(p) = :type", Product.class)
  .setParameter("type", type)
  .getResultList()
```

- It is the same idea as `getClass() == type` in memory, and `product_type = ?` in JDBC.
- The **[[Contract Testing|contract test]]** catches an implementation that gets this wrong.

| Implementation | How "exactly this type" is checked |
|---|---|
| In memory | `p.getClass() == type` |
| JDBC | `WHERE product_type = ?` |
| JPA | `where type(p) = :type` |

### Other ways to query

| Option | Example | Use it when |
|---|---|---|
| **JPQL** | `select p from Product p where p.price < :max` | most queries |
| **Native SQL** | `em.createNativeQuery("SELECT ...", Product.class)` | you need a database-specific feature JPQL lacks |
| **Criteria API** | `cb.lessThan(root.get("price"), max)` | the query is built from optional filters at runtime |
| **Derived** (lab 6) | `findAllByOrderBySoldAtDescIdAsc()` | the method name *is* the query |

---

## `JpaProductRepository`

### Saving

```java
public class JpaProductRepository implements ProductRepository {
    private final EntityManagerFactory emf;

    public JpaProductRepository(EntityManagerFactory emf) { this.emf = emf; }

    @Override
    public Product save(Product product) {
        EntityManager em = emf.createEntityManager();
        EntityTransaction tx = em.getTransaction();
        try {
            tx.begin();
            Product saved = em.merge(product);   // INSERT or UPDATE by @Id
            tx.commit();
            return saved;
        } catch (PersistenceException e) {
            if (tx.isActive()) tx.rollback();
            throw new RepositoryException("Could not save product " + product.getProductId(), e);
        } finally {
            em.close();
        }
    }
```

The structure: open a manager, begin, do the work, commit, and on failure roll back and translate the exception. The `finally` block always closes the manager.

### Why `merge`, not `persist`?

- `persist` means "this is **new**". It always `INSERT`s, and fails if the id already exists.
- Our ids are **assigned by us** (a UUID created in `Product`), so JPA can't tell a new product from an existing one just by looking at the id.
- `merge` checks first, then inserts **or** updates. That is the **upsert** our contract asks of `save`.
- Compare `JdbcProductRepository.save`: `exists(...) ? UPDATE : INSERT`. Same idea, with no hand-written SQL.

### Choosing an id

| Strategy | Set by | Known |
|---|---|---|
| **assigned** (`Product`) | our code | at construction |
| `IDENTITY` (every lab 6 entity) | the database | after the `INSERT` |
| `SEQUENCE` | a database sequence | at `persist` |
| `UUID` | the provider | at `persist` |

- The last three are written as `@GeneratedValue(strategy = ...)`.
- With a generated id, `null` means **new**, so you call `persist`; otherwise `merge`.
- With an assigned id, the id is known **before** saving, which keeps lab 2's `equals` simple.

### Reading

```java
@Override
public Optional<Product> findById(String productId) {
    try (EntityManager em = emf.createEntityManager()) {
        return Optional.ofNullable(em.find(Product.class, productId));
    }
}

@Override
public List<Product> findAll() {
    try (EntityManager em = emf.createEntityManager()) {
        return em.createQuery("select p from Product p", Product.class).getResultList();
    }
}

@Override
public long count() {
    try (EntityManager em = emf.createEntityManager()) {
        return em.createQuery("select count(p) from Product p", Long.class).getSingleResult();
    }
}
```

- Reads don't need a transaction, so `EntityManager` goes in a [[Try-with-resources|try-with-resources]] block.
- `find` returns `null` when nothing matches; `Optional.ofNullable` turns that into the `Optional` our interface promises.
- Notice there is no `mapRow`: Hibernate builds the right subclass from `product_type`.

### Deleting

```java
@Override
public boolean deleteById(String productId) {
    EntityManager em = emf.createEntityManager();
    EntityTransaction tx = em.getTransaction();
    try {
        tx.begin();
        Product product = em.find(Product.class, productId);
        if (product != null) {
            em.remove(product);   // remove needs a managed object
        }
        tx.commit();
        return product != null;
    } catch (PersistenceException e) {
        if (tx.isActive()) tx.rollback();
        throw new RepositoryException("Could not delete product " + productId, e);
    } finally {
        em.close();
    }
}
```

> [!important] `remove` needs a managed object
> You can't pass a detached product to `remove`. The method first calls `find` (which returns a managed object) and removes that.

### What didn't change

- The `ProductRepository` **interface**. JPA is a third implementation behind it ([[Open-Closed Principle|OCP]]).
- `Inventory` and `ConsoleUI`: not one line changed ([[Dependency Inversion Principle|DIP]]).
- `RepositoryException`: `PersistenceException` is translated, just like `SQLException` was.
- The **contract test**: one new 25-line subclass runs every test against JPA ([[Liskov Substitution Principle|LSP]]).
- The begin/commit/rollback code **is** repeated in every writing method. Lab 6 has none of it: Spring Data and `@Transactional` handle it.

### The contract test, third time

```java
class JpaProductRepositoryTest extends ProductRepositoryContractTest {
    private static EntityManagerFactory emf;   // slow to create, so tests share one

    @Override
    protected ProductRepository createRepository() {
        if (emf == null) {
            Database database = Database.fromProperties();
            Assumptions.assumeTrue(database.isReachable(), "MySQL is not reachable");
            emf = Persistence.createEntityManagerFactory("bookstore", database.jpaProperties());
        }
        try (EntityManager em = emf.createEntityManager()) {
            em.getTransaction().begin();
            em.createQuery("delete from Product").executeUpdate();   // every test starts empty
            em.getTransaction().commit();
        }
        return new JpaProductRepository(emf);
    }
}
```

- The factory is `static` and created once, because it is slow to build.
- `Assumptions.assumeTrue` **skips** (does not fail) the tests when MySQL isn't running.
- A JPQL bulk `delete` empties the table so each test starts clean.

---

## The framework shapes the domain

The lecture's question here: *what does Hibernate need from **our** classes?*

### Sealed classes break

If you annotate the sealed hierarchy from lab 3 and start Hibernate, you get:

```text
IncompatibleClassChangeError: Failed listed permitted subclass check:
class bookstore.domain.Merchandise$HibernateProxy
is not a permitted subclass of bookstore.domain.Merchandise
```

### Why: proxies

```mermaid
classDiagram
    class Merchandise {
        <<sealed, permits Apparel>>
    }
    class Apparel {
        <<final>>
    }
    class Merchandise_HibernateProxy["Merchandise$HibernateProxy"] {
        <<generated at runtime>>
    }
    Merchandise <|-- Apparel : allowed
    Merchandise <|-- Merchandise_HibernateProxy : rejected by the JVM
```

- To load objects **lazily**, Hibernate generates a **subclass** of each entity at startup. This [[Proxy Pattern|proxy]] is a stand-in that loads its data the first time you use it.
- A [[Sealed Classes|sealed class]] only allows the subclasses it **lists**, so the JVM rejects the generated proxy.
- No setting turns the proxies off.
- So lab 5 removes `sealed`, `permits`, and `final`.

### Losing sealing: the `ProductForm` switch

- Lab 3's `switch (product)` relied on sealing so the compiler could check that every class was covered.
- Now it switches over the `ProductType` **[[Enums|enum]]**, whose constants are always known:

```java
// A switch expression: it must cover every constant. Leave out APPAREL and it doesn't compile.
private Product fill(Product product) {
    return switch (ProductType.of(product)) {
        case MERCHANDISE -> fillMerchandise((Merchandise) product);
        case APPAREL -> fillApparel((Apparel) product);
        ...
    };
}
```

- Only a switch **expression** must be exhaustive over an enum. A switch *statement* need not be.
- Bonus: `Apparel` can't quietly fall into `case Merchandise` any more. It has its own constant.

> [!warning] Statement vs expression
> If you write `switch (...) { case ...: ... }` as a statement, a missing enum constant compiles fine and silently does nothing. Use the `return switch (...) { ... };` expression form to keep the compiler check.

### A design trade-off

Persistence annotations now live **inside the domain classes**. `Merchandise` now carries table and column names. Is that a [[Single Responsibility Principle|SRP]] problem?

| Arguments for annotations | Arguments against |
|---|---|
| annotations are **metadata**; the class has no persistence *code* | the domain now depends on `jakarta.persistence` |
| the mapping sits next to the field it describes | the framework dictates **class design** (no `sealed`, no `final`, no-arg constructors) |

The alternative is an XML mapping file (`orm.xml`) that keeps the domain classes clean. Most teams accept annotations.

### Identity and `equals`

Same product means **same row**. Lab 2 chose **identity equality**: two products are equal when they have the same `productId`.

```java
@Override
public boolean equals(Object o) {          // lab 5: no longer final
    if (this == o) return true;
    if (!(o instanceof Product other)) return false;
    return getProductId().equals(other.getProductId());
}
```

- Reloaded or edited, a product is still **equal** to itself: same row, same id.
- Content equality (comparing every field) would break this, and could lose edited products in a `HashSet`.
- Lab 5 drops `final` (a proxy must override the method) and uses the **getter**, because a proxy's own fields are empty until it loads.

> [!example] Why the getter matters
> If `other` is a Hibernate proxy that hasn't loaded yet, `other.productId` (the field) might be `null`. `other.getProductId()` goes through the proxy, which knows its id or loads it, so the comparison works.

### Tests that change with the framework

- **`DesignTest`** (provided): checks that no entity class is `sealed` or `final`, and that only `Product` defines `equals`.
- **`ProductTypeTest`** (provided): can't walk a sealed hierarchy any more, so it finds the product classes another way.
- **`ProductFormTest`**: unchanged. It still has one test per type, because the compiler only proves that every **constant** has a case.

> [!important] Key idea
> A framework adds rules. **Tests are how we keep those rules from being broken by accident.**

---

## Relationships

The bookstore has a single entity hierarchy. What about an **order** with **lines**?

### Mapping a relationship

```java
@Entity
public class CustomerOrder {                       // ORDER is an SQL keyword
    @Id @GeneratedValue private Long id;

    @OneToMany(mappedBy = "order", cascade = CascadeType.ALL, orphanRemoval = true)
    private List<OrderLine> lines = new ArrayList<>();
}

@Entity
public class OrderLine {
    @Id @GeneratedValue private Long id;

    @ManyToOne(fetch = FetchType.LAZY)
    private CustomerOrder order;     // owning side: the order_id foreign key

    @ManyToOne(fetch = FetchType.LAZY)
    private Product product;         // unidirectional: Product has no list of lines
}
```

```mermaid
classDiagram
    class CustomerOrder {
        Long id
        List~OrderLine~ lines
    }
    class OrderLine {
        Long id
        CustomerOrder order
        Product product
    }
    class Product
    CustomerOrder "1" <--> "*" OrderLine : bidirectional, mappedBy = order
    OrderLine "*" --> "1" Product : unidirectional
```

The class is called `CustomerOrder` because `ORDER` is a reserved word in SQL (`ORDER BY`).

### Relationship rules

| Annotation | Example | Default fetch |
|---|---|---|
| `@OneToOne` | customer, loyalty card | eager |
| `@OneToMany` / `@ManyToOne` | order, lines | lazy / eager |
| `@ManyToMany` | books, authors | lazy |

- **Bidirectional:** both sides refer to each other (`CustomerOrder.lines` and `OrderLine.order`). **Unidirectional:** only one side does (`OrderLine.product`).
- The **owning side** is the one that holds the **[[Foreign Key|foreign key]]**. In one-to-many, that is the **many** side (`OrderLine`, with the `order_id` column).
- `mappedBy` goes on the **other** side and names the owning field (`mappedBy = "order"`).
- `@Embeddable` marks a value object that is stored in its owner's table, such as an `Address`.

> [!tip] Finding the owning side
> Ask "which table has the foreign key column?" Each order line row stores which order it belongs to, so `OrderLine.order` owns the relationship. The side with `mappedBy` is just a mirror of it.

### Cascades and loading

- **`cascade`:** an operation on the order also applies to its lines (`PERSIST`, `REMOVE`, `ALL`, ...). Save the order and its lines get saved too.
- **`orphanRemoval`:** a line removed from the list is **deleted** from the database, not just unlinked.
- **[[Lazy Loading|Lazy loading]]:** `product` is a proxy until first used. Then a `SELECT` runs.
- **[[N+1 Problem|N+1 problem]]:** load 100 order lines, touch each `product`, and you get **101 queries** (1 for the lines, plus 1 per product).
- **`LazyInitializationException`:** thrown when a lazy field is touched after the `EntityManager` has closed.

> [!warning] Lazy loading and our repository
> Our repository closes the `EntityManager` before returning. A lazy field that wasn't loaded inside the method can't be loaded later, so touching it throws `LazyInitializationException`.

> [!example] Lab 6's choice
> Lab 6's `Sale` **copies** the product's name and price instead of linking to `Product`. The lecture leaves the "why?" for you. Two hints from this section: a copy never triggers lazy loading or N+1, and a sale should keep the price it was sold at even if the product's price changes later.

---

## JDBC or JPA?

| | JDBC | JPA / Hibernate |
|---|---|---|
| Code to write | a lot: SQL, binding, mapping | annotations and a little JPQL |
| Control over SQL | complete | indirect (`show_sql`, native queries) |
| Learning curve | small API, lots of code | small code, lots of concepts |
| Surprises | few: it does what you wrote | lazy loading, flush timing, proxies |
| Domain model | untouched | annotated; framework rules apply |

> [!important] An ORM doesn't replace SQL
> You still need to know **[[SQL]]**: to read what `show_sql` prints, to write native queries, and to debug. Many projects use both JDBC and JPA.

---

## Looking ahead

**Lab 6** is a finished **Spring MVC web app**, in a new repo. You add your niche products to it.

- `ProductRepository extends JpaRepository<Product, Long>`: Spring writes the implementation, so there is no `JpaProductRepository`.
- `@Transactional` on a **service** method: checkout saves stock, sales, and the emptied cart in **one** transaction.
- No `persistence.xml` or `Database` class, just `application.properties`. **Flyway** creates the tables.
- Forms are checked with **Bean Validation** (`@NotBlank`, `@Valid`). Registration binds to a small form object, but the product form binds straight to `Product`. The lecture asks: why is one safe and not the other?

---

## Key takeaways

- An **ORM** writes the SQL from a description of the mapping.
- **Jakarta Persistence (JPA)** is the spec; **Hibernate** is the provider, and it uses **JDBC** underneath.
- **Annotations** map the hierarchy onto the lab 4 table (`SINGLE_TABLE`).
- One **factory** per app; one `EntityManager` per **unit of work**.
- **Managed** objects are saved at commit; **detached** ones need `merge`.
- **JPQL** is **polymorphic**: use `type(p)` for an exact class.
- In a **relationship**, the side with the foreign key **owns** it.
- Hibernate's **proxies** rule out `sealed` and `final` entities.
- Next: **Spring**, which takes over the repositories, the transactions, and the wiring.

Extra reading: [Jakarta Persistence specification](https://jakarta.ee/specifications/persistence/), [Hibernate ORM documentation](https://hibernate.org/orm/documentation/), [GeeksforGeeks: Hibernate tutorial](https://www.geeksforgeeks.org/java/hibernate-tutorial/), [Baeldung: Hibernate inheritance mapping](https://www.baeldung.com/hibernate-inheritance), [Baeldung: Hibernate entity lifecycle](https://www.baeldung.com/hibernate-entity-lifecycle), [Baeldung: eager vs lazy loading](https://www.baeldung.com/hibernate-lazy-eager-loading).

---

## Exercises

### Exercise 1 (Direct application)
For each annotation, say what it tells JPA, in one sentence: `@Entity`, `@Table(name = "product")`, `@Id`, `@Column(name = "price", precision = 10, scale = 2, nullable = false)`, `@DiscriminatorValue("APPAREL")`.

> [!success]- Answer key
> `@Entity`: objects of this class are stored as rows. `@Table`: they go in the `product` table. `@Id`: this field is the primary key. The `@Column` on `price`: the field is stored in the `price` column as a decimal with up to 10 digits, 2 after the point, and can't be null. `@DiscriminatorValue("APPAREL")`: rows for this class have `APPAREL` in the discriminator column (`product_type`), which is how Hibernate knows to build an `Apparel` when it reads the row back.

### Exercise 2 (Direct application)
A teammate sets `hibernate.hbm2ddl.auto` to `create` "so the tables are always right" and pushes it to the production config. What happens on the next restart, and what should production use instead?

> [!success]- Answer key
> `create` drops the tables and creates them again at startup, so **all data is lost** on every restart. Production should use `validate` (check the tables match the entities and fail if not) or `none`, and manage schema changes with a migration tool. `update` is fine for the lab, but it never drops anything and won't change the `CHECK` constraint on `product_type`, so it can't handle every change either.

### Exercise 3 (Direct application)
Name the lifecycle state of `p` at each comment:

```java
Apparel p = new Apparel();                 // (a)
try (EntityManager em = emf.createEntityManager()) {
    em.getTransaction().begin();
    em.persist(p);                         // (b)
    em.getTransaction().commit();
}                                          // (c)
```

> [!success]- Answer key
> (a) **New**: just constructed, no `EntityManager` knows about it. (b) **Managed**: `persist` makes the `EntityManager` track it, and an `INSERT` runs at commit. (c) **Detached**: the `EntityManager` closed at the end of the try-with-resources block, so `p` is a plain object again and later changes are not tracked.

### Exercise 4 (Applied variation)
`findByType(Merchandise.class)` is implemented as `em.createQuery("select m from Merchandise m", Merchandise.class)`. The database contains one `Merchandise` and two `Apparel`. How many results come back, why is that wrong for our contract, and how do you fix it?

> [!success]- Answer key
> Three: JPQL queries are polymorphic, so `select m from Merchandise m` returns every `Merchandise` including subclasses, and an `Apparel` **is a** `Merchandise`. The contract says `findByType` returns **exactly** that type, so only one result is correct. Fix it by comparing the class: `select p from Product p where type(p) = :type` with `.setParameter("type", type)`. The contract test is what would catch the bug.

### Exercise 5 (Applied variation)
Explain why `JpaProductRepository.save` uses `merge` and not `persist`. Would your answer change if `Product` used `@Id @GeneratedValue(strategy = GenerationType.IDENTITY) private Long id;`?

> [!success]- Answer key
> `persist` always means "this is new": it inserts and fails if the id exists. `Product`'s id is a UUID assigned in the constructor, so a brand-new product and an already-saved one both have an id, and JPA can't tell them apart by looking. `merge` checks first and then inserts or updates, which is the upsert `save` promises (like `exists(...) ? UPDATE : INSERT` in JDBC).
> With a generated `IDENTITY` id, the id is `null` until the database assigns it after the `INSERT`. Then `null` means new, so you could call `persist` when the id is `null` and `merge` otherwise.

### Exercise 6 (Applied variation, from the lecture: Predict the SQL)

```java
try (EntityManager em = emf.createEntityManager()) {
    em.getTransaction().begin();
    Apparel shirt = new Apparel("M", "Reading T-Shirt", new BigDecimal("25.00"), 10);
    em.persist(shirt);
    shirt.setStock(9);
    Apparel same = em.find(Apparel.class, shirt.getProductId());
    em.getTransaction().commit();
}
shirt.setStock(8);
```

1. Which SQL statements run, and when?
2. Is `same == shirt`?
3. What is `stock` in the database at the end? Why?

> [!success]- Answer key
> 1. Nothing runs at `persist`, `setStock(9)`, or `find`: Hibernate queues the work. At **commit** it flushes and inserts the shirt. Because `stock` changed after `persist`, dirty checking also notices the change, and Hibernate may send it as a separate `UPDATE` after the `INSERT`. Turn on `hibernate.show_sql` to see exactly what is sent. `find` sends **no** `SELECT`, because the shirt is already in the persistence context.
> 2. **Yes.** Inside one persistence context, `find` with the same id returns the same object (first-level cache).
> 3. **9.** The shirt was managed when `setStock(9)` ran, so dirty checking saved it at commit. `setStock(8)` happens after the `EntityManager` closed, when the shirt is **detached**, so nothing tracks it and the database never sees 8.

### Exercise 7 (Applied variation)
A service does this with `JpaProductRepository`:

```java
product.setStock(product.getStock() - 1);
productRepository.save(product);
saleRepository.save(new Sale(product));   // throws RepositoryException
```

What is in the database afterwards? Why doesn't `save`'s `rollback()` help, and how does lab 6 fix it?

> [!success]- Answer key
> The stock is lowered but no sale is recorded. Each `save` opens its own `EntityManager` and its own transaction, so the first one has already committed by the time the second fails. The `rollback()` in the second `save` can only undo the second transaction. Two `save` calls can't roll back together. Lab 6 puts `@Transactional` on the **service** method, which sets one transaction boundary around the whole unit of work, and Spring Data repository methods join that transaction instead of starting their own.

### Exercise 8 (Challenge, from the lecture: Map a `Customer`)
From the Repository lecture, a `Customer` has an id, a name, a unique email, and a points balance.

1. Write the `Customer` entity with JPA annotations. What should the `@Id` be, assigned or generated? How do you make `email` unique and required?
2. Write the JPQL for `findByEmail`. What should it return when there's no match?
3. Which methods of `JpaProductRepository` could a `JpaCustomerRepository` copy almost unchanged? What does that suggest?

> [!success]- Answer key
> 1. One possible answer:
> ```java
> @Entity
> @Table(name = "customer")
> public class Customer {
>     @Id
>     @Column(name = "customer_id", length = 36)
>     private String customerId = UUID.randomUUID().toString();
>
>     @Column(name = "name", nullable = false)
>     private String name = "";
>
>     @Column(name = "email", nullable = false, unique = true)
>     private String email = "";
>
>     @Column(name = "points", nullable = false)
>     private int points = 0;
>
>     protected Customer() { }   // JPA needs a no-arg constructor
>     ...
> }
> ```
> Either id strategy works. An **assigned** UUID (like `Product`) is known at construction, keeps identity `equals` simple, and forces `save` to use `merge`. A **generated** `Long` with `IDENTITY` (like every lab 6 entity) is set by the database after the `INSERT`, so `null` means new. `nullable = false, unique = true` on `@Column` makes `email` required and unique. The class must not be `final` and needs a no-arg constructor.
> 2. `em.createQuery("select c from Customer c where c.email = :email", Customer.class).setParameter("email", email)`. When nothing matches, the repository should return `Optional.empty()`, like `findById`. One way is `getResultList()` and return `Optional` of the first element if the list isn't empty. Always use the named parameter, never concatenation.
> 3. `findById`, `findAll`, `count`, `deleteById`, and `save` are nearly identical: only the entity class (and the JPQL entity name) changes. That suggests a **generic** repository, something like `JpaRepository<T, ID>`, which is exactly what Spring Data gives you in lab 6 (`ProductRepository extends JpaRepository<Product, Long>`).

### Exercise 9 (Challenge)
A student keeps the lab 3 hierarchy (`sealed abstract class Product permits Ticket, Merchandise`, `final class Apparel`) and adds `@Entity` annotations. Hibernate fails at startup with `IncompatibleClassChangeError`. Explain the cause, and list everything that has to change in the domain and in `ProductForm` to keep the compiler's exhaustiveness check.

> [!success]- Answer key
> Hibernate generates a proxy subclass of each entity at startup (for example `Merchandise$HibernateProxy`) so it can load objects lazily. A sealed class only permits the subclasses it lists, so the JVM rejects the proxy. A `final` class or method can't be subclassed or overridden at all. No setting turns proxies off.
> Changes: remove `sealed` and `permits`, remove `final` from entity classes, methods (including `equals`), and persistent fields, and make `equals` use `getProductId()` instead of the field, because a proxy's fields are empty. In `ProductForm`, replace `switch (product)` (which relied on sealing) with a switch **expression** over the `ProductType` enum, so leaving out a constant is a compile error. `DesignTest` then checks that no entity is `sealed` or `final`.

### Exercise 10 (Challenge)
A report lists 100 order lines and prints each line's product name. It takes 101 queries. Then someone "fixes" it by moving the code after the repository method returns, and it throws `LazyInitializationException`. Explain both problems using the mapping in the relationships section, and say why lab 6's `Sale` copies the product's name and price.

> [!success]- Answer key
> `OrderLine.product` is `@ManyToOne(fetch = FetchType.LAZY)`, so each line's product is a proxy. One query loads the 100 lines; touching each `product` runs one `SELECT` per line, so 1 + 100 = 101 queries: the N+1 problem. Moving the access after the repository returns doesn't help, because the `EntityManager` is closed by then and a lazy proxy can't load anymore, which is exactly when `LazyInitializationException` is thrown.
> If a `Sale` stores its own copy of the name and price, printing a report never touches `Product`, so there is no lazy loading, no N+1, and no exception. The copy also records the price at the time of sale, which shouldn't change when the product's current price changes later.

---

## Feynman practice

Write each answer in your own words before looking back at the notes.

### Feynman: ORM, JPA, and Hibernate

- [ ] **1. Explain it to a 12-year-old.** You used to translate every object into SQL by hand. What is the "dictionary" you now write once, and who does the translating? Why are there two names (JPA and Hibernate) for what looks like one tool?
- [ ] **2. Find your gaps.** ==Highlight== "specification", "provider", "entity", "annotation", "discriminator".
- [ ] **3. Go back and simplify.** Why does Hibernate still need the MySQL driver? How is "JPA vs Hibernate" the same shape as "`java.sql` vs the MySQL driver"?
- [ ] **4. Organize and test.** In 3-5 sentences, explain how one `@Column` line replaces work that used to live in four places.

### Feynman: The persistence context and the entity lifecycle

- [ ] **1. Explain it to a 12-year-old.** An `EntityManager` keeps a list of objects it's "watching". What happens to an object you change while it's being watched, and what happens after the watcher goes home?
- [ ] **2. Find your gaps.** ==Highlight== "managed", "detached", "dirty checking", "flush", "first-level cache".
- [ ] **3. Go back and simplify.** Why does `merge` return a different object from the one you passed in? Why does dirty checking not help users of `JpaProductRepository`?
- [ ] **4. Organize and test.** In 3-5 sentences, walk through the "Predict the SQL" exercise and explain each answer using the lifecycle.

### Feynman: Transactions and the unit of work

- [ ] **1. Explain it to a 12-year-old.** Selling a book means lowering stock and writing down the sale. Why is it bad if each step makes its own "all or nothing" promise instead of sharing one?
- [ ] **2. Find your gaps.** ==Highlight== "unit of work", "commit", "rollback", "transaction boundary", "join a transaction".
- [ ] **3. Go back and simplify.** Why can only a service decide which steps belong together? What does `@Transactional` on a service method change?
- [ ] **4. Organize and test.** In 3-5 sentences, explain why JPA needs a transaction for every write and why that is not the same as the unit of work.

### Feynman: JPQL and polymorphic queries

- [ ] **1. Explain it to a 12-year-old.** If you ask for "all merchandise" in a store, do you expect T-shirts too? How do you ask for "only things that are exactly merchandise and nothing more specific"?
- [ ] **2. Find your gaps.** ==Highlight== "polymorphic", "named parameter", "`type(p)`", "Criteria API", "derived query".
- [ ] **3. Go back and simplify.** Show how the same "exact type" check looks in memory, in JDBC, and in JPA.
- [ ] **4. Organize and test.** In 3-5 sentences, explain when you would choose JPQL, native SQL, the Criteria API, or a derived query.

### Feynman: The framework shapes the domain

- [ ] **1. Explain it to a 12-year-old.** Hibernate secretly creates a "stand-in" child of your class. Why would a class that only allows a fixed list of children refuse it?
- [ ] **2. Find your gaps.** ==Highlight== "proxy", "lazy", "sealed", "exhaustive", "identity equality", "owning side".
- [ ] **3. Go back and simplify.** Why does `equals` use `getProductId()` instead of the field? What do you lose by removing `sealed`, and how does the `ProductType` enum win it back?
- [ ] **4. Organize and test.** In 3-5 sentences, give the arguments for and against putting persistence annotations in domain classes, and say which side most teams choose.

---

## Flashcards

An Anki import file for this lecture is at `Flashcards/jpa-hibernate-flashcards.txt` (tab-separated, tags in column 3). In Anki: **File > Import**, select the file, and check the field mapping.

---

## Tags

#computer_science #programming #java #jpa #jakarta_persistence #hibernate #orm #jdbc #sql #mysql #databases #persistence #entity #annotations #inheritance_mapping #single_table #persistence_context #entity_lifecycle #dirty_checking #transactions #acid #jpql #polymorphism #repository_pattern #proxies #lazy_loading #n_plus_one #sealed_classes #relationships #contract_testing #solid #software_design #spring #csd214 #study_notes
