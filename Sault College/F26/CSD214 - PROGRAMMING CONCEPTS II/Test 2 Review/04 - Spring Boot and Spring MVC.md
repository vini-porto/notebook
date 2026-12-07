---
tags: [csd214, test2, review, spring]
---

# 04 – Spring Boot and Spring MVC (Lecture 08)

> [!summary] The big idea in one sentence
> The layers are **the same** as in the console app (UI → rules → repository). Spring takes over the **plumbing between them**: it creates and connects the objects, writes the repositories, runs the transactions and turns web requests into method calls.

## 1. Who writes what now?
| Job | Lab 5 (console) | Lab 6 (web) |
|---|---|---|
| Wire the objects | `Main`, by hand with `new` | **Spring** |
| Repository class | `JpaProductRepository` | **Spring Data** writes it |
| Transactions | begin/commit/rollback | `@Transactional` |
| Create the tables | Hibernate / `schema.sql` | **Flyway** |
| User interface | `ConsoleUI` | controllers + **Thymeleaf** |

| Project | Does | You'll see |
|---|---|---|
| Spring Framework | creates and wires objects (**beans**) | `@Service` |
| Spring MVC | maps HTTP requests to methods | `@GetMapping` |
| Spring Data JPA | writes repository classes | `JpaRepository` |
| Spring Security | login, sessions, access rules | `SecurityConfig` |
| **Spring Boot** | **configures all of the above** | `application.properties` |

**What Boot adds:** it looks at the libraries in `pom.xml` and configures each one.
- MySQL driver → a connection pool.
- Thymeleaf → a view engine.
- Spring Security → a login page, with **every URL locked**.

It also runs its own web server (**Tomcat**) inside the app.

## 2. Beans and constructor injection ⭐
```java
@SpringBootApplication                 // scans THIS package and the ones below it
public class BookstoreApplication {
    public static void main(String[] args) { SpringApplication.run(BookstoreApplication.class, args); }
}
```
- A **bean** is an object Spring **creates, keeps and hands out**. There is **one per app** by default, so a bean must **hold no per-user state**. A field like `List<CartItem> cart` inside a service would be shared by *every* user.
- **Where beans come from:**
  1. **class annotations** (`@Service`, `@Controller`, `@Configuration`): Spring calls the constructor;
  2. **interfaces that extend `JpaRepository`**: Spring generates a class;
  3. **`@Bean` methods** inside a `@Configuration` class.
- **The composition root is now Spring.**

```java
@Service
public class CartService {
    private final CartItemRepository items;   // fields stay final
    private final ProductService products;
    CartService(CartItemRepository items, ProductService products) { ... }  // one constructor: no annotation needed
}
```
Spring reads the **parameter types**, finds a bean of each type and calls the constructor. There's no `new` and no setters. It's the **same dependency injection** as Lecture 04.

## 3. Organized by feature
```
bookstore/
  product/   Product, Book, ProductRepository, ProductService, ProductController
  cart/      CartItem, Sale, CartService, CartController
  user/      AppUser, UserService
  security/  SecurityConfig
```
- Each package holds **every layer** of one feature.
- Repositories and controllers are **package-private**, so `cart` **can't even see** `ProductRepository` and must go through `ProductService`. **The compiler enforces the layering.**

## 4. A request's journey ⭐⭐
**HTTP basics:**
- **GET** reads; **POST** changes something.
- Status codes: **200** OK, **302** "go here" (redirect), **403** forbidden, **404** not found.
- **Each request stands alone**: HTTP doesn't remember the previous one.

```
Browser → Tomcat → security FILTERS → DispatcherServlet → Controller → Service → Repository
                                                                ↓
                                     HTML  ←  Thymeleaf  ←  view name
```
1. **Security filters** run **first** and can refuse a request **before any of our code runs**. A *filter* wraps a servlet and sees the request first.
2. **`DispatcherServlet`** (the **front controller**, one servlet for every URL) **finds** the method whose mapping matches. If none matches, it returns **404**. It **fills** the parameters, **calls** the method, and **answers**: a view name goes to Thymeleaf, and `"redirect:..."` sends a 302. You never write or call it.
3. The **controller** is **thin**. It only **translates**: HTTP in, a service call, HTTP out. No stock checks and no SQL.
4. The **service** holds the **rules** and the **transaction**.
5. The **repository** stores the data.

```java
@Controller
@RequestMapping("/cart")                       // class path + method path = URL
class CartController {
    @PostMapping("/add/{productId}")           // POST /cart/add/1
    String add(@PathVariable long productId, Principal user, RedirectAttributes redirect) {
        carts.add(user.getName(), productId);  // username from Principal, NEVER from the request
        redirect.addFlashAttribute("message", "Added to your cart");
        return "redirect:/products";
    }
}
```

| Parameter | Filled from |
|---|---|
| `@PathVariable long id` | part of the path, e.g. `/cart/items/{id}` |
| `@RequestParam int quantity` | a form field, or `?quantity=2` |
| `Principal user` | the **logged-in user** |
| `Model model` | data passed to the template |
| `RedirectAttributes` | **flash** messages that survive **one** redirect |

**From exception to page:** the service throws a **named exception**, and the **web layer** decides what the user sees.
```java
@ExceptionHandler(OutOfStockException.class)          // in CartController
String outOfStock(OutOfStockException e, RedirectAttributes r) {
    r.addFlashAttribute("error", e.getMessage()); return "redirect:/cart";
}
@ResponseStatus(HttpStatus.NOT_FOUND)                 // thrown by any service → a 404 page
public class NotFoundException extends RuntimeException { }
```

## 5. Spring Data ⭐
```java
interface ProductRepository extends JpaRepository<Product, Long> { }   // that's the whole repository
```
- It already has `save`, `findById` (returns an **Optional**), `findAll`, `delete`, `count` and `existsById`. Spring **generates the class at startup**.
- It's the **same repository pattern** as Lab 4. Only the implementation moved.

**Derived queries:** Spring reads the **method name** and writes the JPQL.
```java
Optional<CartItem> findByUserUsernameAndProductId(String username, Long productId);
```
- `UserUsername` is a **property path**: `cartItem.user.username`, which is a join to `app_user`.
- The parameters fill the conditions **in order**, not by their names.
- A **misspelled property stops the app at startup**, and the error names it.
- Prefixes: `findBy`, `existsBy`, `countBy`, `deleteBy`. Conditions: `PriceLessThan`, `...And...`. Ordering: `OrderBySoldAtDesc`.
- Return types: `Optional<T>` (one), `List<T>` (many), `boolean`, `long`.
- If the name gets too long, write the JPQL yourself with `@Query`.

## 6. `@Transactional` ⭐
```java
@Transactional
public BigDecimal checkout(String username) {
    for (CartItem item : cart.items()) {
        item.getProduct().removeStock(item.getQuantity());   // no save() call!
        sales.save(new Sale(item, now));
    }
    items.deleteAll(cart.items());
}
```
- There is **one transaction around the whole method**, and every repository call **joins** it.
- An **exception rolls back EVERYTHING** (stock, sales and cart), which fixes Lab 5's "catch".
- The products are **managed** inside the transaction, so the changed stock is saved **at commit** without `save()` (dirty checking).

## 7. Flyway: the schema is code ⭐
**Why not `ddl-auto=update`?**
- It only **adds**. It never drops, renames or changes anything, and the `CHECK` on `product_type` never learns about a new type.
- Spring Session's tables have **no entity**, so they need SQL anyway.
- Nothing records **what** changed or **when**.

```properties
spring.jpa.hibernate.ddl-auto=validate     # Flyway CREATES, Hibernate only CHECKS
```

- A **migration** is a SQL script named `V<version>__<description>.sql`, e.g. `V2__add_merchandise.sql`.
- At startup, Flyway runs every script that hasn't run yet, **in version order**, and records each one with a **checksum** in `flyway_schema_history`.
- **Change the schema by ADDING a new script. Never edit an applied one.**
- New columns get **no `NOT NULL`**, because every other type's rows leave them empty (single table).
- Names use snake_case: `apparelSize` → `apparel_size`.

| Startup error mentions | Cause | Fix |
|---|---|---|
| **checksum mismatch** | an applied script was **edited** | undo the edit and put the change in a new script |
| **missing column** | an entity field has no column | add it in a migration |
| **wrong column type** | e.g. an `int` field with a `VARCHAR` column | fix the migration or the field |

The `reset` profile drops everything and reruns all the scripts. That's fine on your machine and **never** in production.

## 8. Views: Thymeleaf
```java
@GetMapping({"/", "/products"})
String list(Model model) {
    model.addAttribute("products", products.findAll());
    return "product/list";                 // templates/product/list.html
}
```
```html
<tr th:each="product : ${products}">
  <td th:text="${product.name}">Dune</td>                        <!-- calls getName() -->
  <td><a th:href="@{/admin/products/{id}(id=${product.id})}">Edit</a></td>
</tr>
```
- `th:each` loops, `th:if` shows or hides, `th:text` replaces the content, and `@{...}` builds a URL.
- **`th:text` ESCAPES `< > &` and quotes**, so a product named `<script>steal()</script>` is shown as text. **`th:utext` does NOT escape**, so the script **runs in every visitor's browser**. That's **XSS**. **Never show user data unescaped.**
- **Fragments:** a named piece of a template that you pull in with `th:replace`. The `discmag` fragment includes `magazine`, mirroring `DiscMag extends Magazine`.

## 9. Forms: bind, validate, redirect ⭐
```html
<form th:object="${product}" th:action="@{...}" method="post">
  <input th:field="*{title}">      <!-- sets name="title" and value from getTitle() -->
  <span th:errors="*{title}"></span>
```
On POST, Spring sees `title=Dune` and calls `product.setTitle("Dune")`. The field name must match a **property** (a getter and a setter).

```java
@PostMapping("/new/{type}")
String save(@Valid @ModelAttribute("product") Product product,
            BindingResult result) {           // MUST come right after the @ModelAttribute
    if (result.hasErrors()) return "product/form";   // show the form AGAIN, directly
    products.save(product);
    return "redirect:/products";                      // success → redirect
}
```
- **Bean Validation:** `@NotBlank` (text), `@NotNull`, `@PositiveOrZero`, `@Size`, `@Min`. `@Valid` checks them, failures go into `BindingResult`, and `th:errors` shows each one.
- **Post/Redirect/Get (PRG):** after a **successful** POST, answer with a **redirect**. A refresh then repeats the harmless GET, not the purchase.
- **Exception:** a form **with errors** is shown again **directly**, without a redirect, because a redirect would lose the typed values and the errors.

## 10. Testing the whole app
- `@SpringBootTest` starts the **whole app**: every bean and every filter.
- `MockMvc` sends requests **without a real server or browser**.
- The `test` profile swaps MySQL for **H2 in memory** (a fake DB), and Flyway runs the real migrations on it.

**Version watch:** the course uses Spring Boot 4 and Security 7.
- `javax.` → `jakarta.`
- `WebSecurityConfigurerAdapter` → a `SecurityFilterChain` bean
- `antMatchers` → `requestMatchers`

> [!warning] 🎯 Exam traps
> - "The controller checks the stock" → **False**: rules live in the **service**.
> - "Spring calls a no-arg constructor, then setters" → **False**: constructor injection.
> - "Each repository call commits on its own" inside `@Transactional` → **False**: they all join one transaction.
> - "Parameters of a derived query match by name" → **False**: they match by order.
> - "Redirect after a failed validation too" → **False**: show the form directly.
> - "Spring strips `<script>` from input" → **False**: protection happens at **output** (`th:text`).
> - "Edit `V1__create_tables.sql` to add a column" → **checksum mismatch**, and the app won't start.

> [!check] Memorize
> - Request path: **filters → DispatcherServlet → controller (thin) → service (rules + @Transactional) → repository → view**.
> - Beans: one per app, **constructor injection**, no per-user state.
> - Package-private repositories/controllers → the compiler enforces the layers.
> - `JpaRepository<Entity, Id>` + **derived queries** (property paths, parameters in order, errors at startup).
> - `@Transactional` on the **service** = all or nothing.
> - Flyway: `V<n>__desc.sql`, checksum, **add, never edit**, no NOT NULL, `ddl-auto=validate`.
> - `th:text` escapes; `th:utext` = XSS.
> - `@Valid` + `BindingResult` right after the object; **PRG** after success.
