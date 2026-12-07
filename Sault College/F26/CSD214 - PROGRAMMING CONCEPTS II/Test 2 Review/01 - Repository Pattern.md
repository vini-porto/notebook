---
tags: [csd214, test2, review, repository]
---

# 01 – The Repository Pattern (Lecture 05)

> [!summary] The big idea in one sentence
> A **repository** is an object that *looks like a collection* of your domain objects ("put it in, get it back by id, list them, remove one"), but **hides where they are really stored**: memory, a file, MySQL…

## 1. The problem it solves

**Persistence** means data **outlives the program** that created it. In Lab 3, `Inventory` kept products in an `ArrayList`, so quitting the app lost everything.

The naive fix is to put SQL directly inside `Inventory.sell()`. That creates four problems:

| Problem | Why |
|---|---|
| **SRP broken** | `Inventory` now changes for 3 reasons: the selling rules, the table layout, and the database product |
| **DIP broken** | high-level policy (selling) depends on a low-level detail (SQL) |
| **Hard to test** | every `Inventory` test now needs a running database |
| **Duplication** | `sell`, `findById` and `findByType` all repeat the same row → object code |

> *"The business rule is buried in storage code."*

## 2. The interface (memorize the design decisions)

```java
public interface ProductRepository {
    /** Inserts the product, or replaces the stored one with the same productId. */
    Product save(Product product);                       // upsert
    Optional<Product> findById(String productId);        // may be missing
    List<Product> findAll();
    /** Products of EXACTLY this type. Asking for Merchandise does not return Apparel. */
    <T extends Product> List<T> findByType(Class<T> type);
    boolean deleteById(String productId);                // true if something was deleted
    long count();
}
```

| Decision | Reason |
|---|---|
| `save` is an **upsert** | callers don't need to track whether an object is "new" |
| `Optional` for "not found" | the **type forces** callers to handle a missing product instead of meeting a surprise `null` |
| `boolean` from `deleteById` | "nothing to delete" is **not an error** |
| **Domain types only** | no `Connection`, `ResultSet` or `SQLException` in any signature |
| **Comments are the contract** | "exactly this type" is a promise **every** implementation must keep |

## 3. The in-memory implementation and injection

```java
public class InMemoryProductRepository implements ProductRepository {
    // LinkedHashMap: fast lookup by id + keeps insertion order + put() on an existing key replaces it in place
    private final Map<String, Product> products = new LinkedHashMap<>();

    public Product save(Product p) { products.put(p.getProductId(), p); return p; }
    public Optional<Product> findById(String id) { return Optional.ofNullable(products.get(id)); }
    public <T extends Product> List<T> findByType(Class<T> type) {
        return products.values().stream()
                .filter(p -> p.getClass() == type)   // EXACT class, not instanceof
                .map(type::cast).toList();
    }
    public boolean deleteById(String id) { return products.remove(id) != null; }
}
```

`Inventory` **receives** the repository through its constructor. This is **dependency injection**:

```java
public Inventory(ProductRepository products) { this.products = products; }
```

**`Main`** is the **composition root**: the **one place** that picks the implementation. Switching to MySQL is a **one-line change** there.

## 4. SOLID connections

- **SRP:** `Inventory` holds the rules; the repository holds the storage.
- **DIP:** every dependency arrow points **toward the policy**. The interface belongs with the code that **uses** it.
- **OCP:** a new storage technology means **adding a class**, not editing `Inventory`.
- **ISP:** split the interface (e.g. a read-only `ProductReader`) **only when a real client needs it**, not in advance.
- **LSP, the most important one here:** `Inventory` works with *any* repository **only if every implementation behaves the same**. *Implementing an interface ≠ honouring its contract.*

## 5. Leaky abstractions ⭐ (very testable)

**Leak 1: object identity**
```java
Product bag = repository.findById(id).orElseThrow();
bag.setStock(3);
// forgot repository.save(bag)
repository.findById(id).orElseThrow().getStock();   // ???
```
- **In memory:** the map returns **the same object**, so the answer is **3**. The bug is **invisible**.
- **Database:** it builds a **new object from the row**, so the change is **lost**.
- **Rule: after changing a product, always `save` it.** That's why `Inventory.sell()` ends with `products.save(product)`.

Other leaks:
- **Errors:** a map never fails, but a database can be down.
- **Order:** `findAll` order differs between implementations.
- **Cost:** `findAll` on 10 million rows is expensive.
- **Concurrency:** two users can edit the same product at once.

## 6. Testing: two questions, two kinds of test

1. Does `Inventory` follow its **rules**? Test it with a **fake** (the in-memory repository): fast and repeatable.
2. Does each repository **keep its contract**? Use a **contract test**.

**Contract test** = an abstract test class with all the tests, written **once** against the interface. Each implementation gets a tiny subclass:
```java
class InMemoryProductRepositoryTest extends ProductRepositoryContractTest {
    @Override protected ProductRepository createRepository() {
        return new InMemoryProductRepository();   // "how do I make an empty one?"
    }
}
```
> **A contract test is LSP made executable.**

**Comparing what comes back** (Lab 4 deliverable):
- `assertSame(saved, found)` fails against a database, because the result is a new object.
- `assertEquals(saved, found)` uses `equals`, which **only compares `productId`**, so a lost `name` field would still pass.
- So `assertSameProduct` compares the **class, the id and `toString()`** (which lists every field).
- *"Choose assertions that would fail for the bug you're worried about."*

**Test doubles** (a matching-question favourite):

| Double | What it does |
|---|---|
| **Dummy** | fills a parameter; never used |
| **Stub** | returns canned answers |
| **Fake** | a real working implementation with a shortcut (memory instead of a DB) |
| **Mock** | records calls so the test can verify them |
| **Spy** | a real object that also records how it was used (Lab 4's `InventoryStorageTest`) |

## 7. Related patterns

| Pattern | Idea |
|---|---|
| **Repository** | a collection of domain objects, in domain language |
| **DAO** | wraps access to a table; closer to the storage (often used loosely as a synonym) |
| **Active Record** | the object saves itself: `bag.save()` |

Active Record is simple and popular (Rails, Laravel), but `Merchandise` would get **two reasons to change** (its rules + storage). It puts database I/O back into the domain.

> [!warning] 🎯 Exam traps: "Common Mistakes" from the slide
> - **Business rules in the repository:** "`save` also lowers the stock" belongs in `Inventory`.
> - **Storage leaking out:** `findByQuery(String sql)`, `ResultSet findAll()`, `throws SQLException`.
> - **A method per screen:** `findProductsForTheSaleMenuSortedByPriceWithStock()`.
> - **A generic interface too early:** `Repository<T, ID>` before a second type needs it.
> - The `save` at the end of `sell()` is **not redundant**. It only *looks* redundant in memory.

> [!check] Memorize
> - Repository = a **collection-like** interface in **domain language**.
> - Upsert `save`, `Optional` `findById`, `boolean` `deleteById`, **no storage types**.
> - Inject it, and choose it in **one place** (`Main`, the composition root).
> - **Change it → save it.**
> - Callers are tested with a **fake**; implementations with a **contract test** (LSP).
