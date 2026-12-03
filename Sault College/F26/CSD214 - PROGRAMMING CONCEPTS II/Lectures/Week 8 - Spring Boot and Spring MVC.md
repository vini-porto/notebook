# Spring Boot and Spring MVC

> [!note] Where this lecture fits
> Lecture 08 ("Spring Boot and Spring MVC: following one request through a web app") picks up after [[Week 7 - JPA and Hibernate]]. The bookstore stops being a console app. Lab 6 starts from a **new repo** that already contains a finished web app with the same products, and you will be working in code you didn't write. This lecture is the map of that code.

By the end of the lecture you should be able to:

- explain what **[[Spring Framework|Spring]]** and **[[Spring Boot]]** do for an application, and how they use **[[Constructor Injection|constructor injection]]**
- trace an **HTTP request** through the filters, controller, service and repository, and back as HTML
- write a **[[Derived Queries|derived query]]** method on a Spring Data repository
- explain how `@Transactional` makes a service method **all-or-nothing**
- add a column to the schema with a **[[Flyway]] migration**, and explain why applied migrations are never edited
- read a **[[Thymeleaf]]** template, including fragments and escaping
- bind a form to an object, check it with **[[Bean Validation]]**, and answer with **[[Post-Redirect-Get|Post/Redirect/Get]]**

```mermaid
mindmap
  root((Spring Boot and Spring MVC))
    Spring
      Beans
      Constructor injection
      Composition root
      Boot auto-configuration
    A request's journey
      HTTP
      Security filters
      DispatcherServlet
      Controller
      Service
      Exception handlers
    Data
      Spring Data repositories
      Derived queries
      Transactional
      Flyway migrations
    Views
      Model and view name
      Thymeleaf
      Escaping and XSS
      Fragments
    Forms
      Binding
      Bean Validation
      Post Redirect Get
    Testing
      SpringBootTest
      MockMvc
```

---

## Where we left off

**Lab 5's bookstore** was a console app with a `JpaProductRepository`. Three things in it were done by hand:

- `Main` built every object itself with `new`.
- Every method that wrote to the database repeated begin / commit / rollback.
- Hibernate created the tables (`ddl-auto=update`).

**Lab 6** starts from a new repo: the same products, but as a finished **web app**.

- **Part 1:** put back four security protections (that's next lecture's topic).
- **Part 2:** add your niche products to it.

> [!important] The question this lecture answers
> A browser asks for `/cart`. **Which code runs, in what order, and where does the HTML come from?**

---

## Spring

> [!note] Definition
> **Spring** builds your objects and **connects them for you**.

In lab 5, `Main` called every `new`. In lab 6, Spring does that job.

### The Spring family

"Spring" is really a group of projects. Each one takes over a different job:

| Project | What it does | You'll see |
|---|---|---|
| **Spring Framework** | creates and wires objects (**beans**) | `@Service` |
| **[[Spring MVC]]** | maps HTTP requests to methods | `@GetMapping` |
| **[[Spring Data JPA]]** | writes repository classes | `JpaRepository` |
| **[[Spring Security]]** | login, sessions, access rules | `SecurityConfig` |
| **Spring Boot** | configures all of the above | `application.properties` |

### What Boot adds

Spring Boot looks at the libraries listed in `pom.xml` and **configures each one** automatically:

| Boot finds... | ...so it sets up |
|---|---|
| the MySQL driver | a connection pool |
| Thymeleaf | a view engine |
| Spring Security | a login page, with every URL locked |

Boot also does two more things:

- It runs its own **web server** (Tomcat) *inside* the app. You start everything with `mvn spring-boot:run`.
- Settings go in `application.properties`, **not in code**.

> [!tip] Why this matters for Lab 6
> If you add a library to `pom.xml`, Boot may start doing things you never asked for. That is why adding Spring Security immediately locks every URL behind a login page.

### Where it starts

The whole `main` method of the web app is this:

```java
@SpringBootApplication
public class BookstoreApplication {
    public static void main(String[] args) {
        SpringApplication.run(BookstoreApplication.class, args);
    }
}
```

What happens when it runs:

1. `@SpringBootApplication` **scans** this package and every package below it.
2. Each class marked `@Controller`, `@Service` or `@Configuration` becomes a **bean**: Spring creates **one** and keeps it.
3. Each interface that extends `JpaRepository` gets a **generated implementation**, which is also a bean.

> [!important] The composition root moved
> The **[[Composition Root|composition root]]** is the one place where all the objects get built and connected. In lab 5 that was `Main`. Now it is **Spring**.

### What is a bean?

> [!note] Definition
> A **[[Spring Bean|bean]]** is an object that Spring **creates, keeps and hands out**.

```java
@Configuration
class SecurityConfig {
    @Bean
    PasswordEncoder passwordEncoder() {
        return PasswordEncoderFactories.createDelegatingPasswordEncoder();
    }
}
```

There is **one bean per app** by default. Every user's request uses that same object, so a bean must **hold no per-user state**.

> [!warning] Common mistake
> Don't store something like "the current user's cart" in a field of a `@Service`. Because there is only one `CartService` for the whole app, Alice and Bob would share that field. Per-user data belongs in the database or arrives as a method parameter (like the `username`).

### Where do beans come from?

| Source | Example | What Spring does |
|---|---|---|
| **Class annotations** | `@Service`, `@Controller` | calls the class's constructor |
| **Interface extensions** | `JpaRepository` | generates a class, then calls its constructor |
| **`@Configuration` class** | `SecurityConfig` | calls the `@Bean` methods and keeps the results |

### Constructor injection

```java
@Service
public class CartService {
    private final CartItemRepository items;
    private final ProductService products;
    ...
    CartService(CartItemRepository items, ProductService products, ...) {
```

- This is the same **[[Dependency Injection|dependency injection]]** as in [[Week 4 - Testing and Dependency Injection|the testing lecture]]: dependencies arrive through the constructor.
- Spring reads the **parameter types**, finds a bean of each type, and calls the constructor.
- A class with **one constructor needs no annotation**.
- No `new`, no setters, and the fields stay `final`.

> [!example] Analogy
> Think of Spring as a stage manager. Each actor (bean) lists on a card what props it needs (the constructor parameters). The stage manager reads the card, finds those props, and hands them over before the show starts. The actor never goes looking for anything itself.

### Who writes what now?

| Job | Lab 5 | Lab 6 |
|---|---|---|
| Wire the objects | `Main`, by hand | Spring |
| Repository class | `JpaProductRepository` | **Spring Data** |
| Transactions | begin / commit / rollback | `@Transactional` |
| Create the tables | Hibernate (`update`) | **Flyway** |
| User interface | `ConsoleUI` | controllers + **Thymeleaf** |

> [!important] Key idea
> **The layers are the same.** Only the plumbing between them is Spring's.

### Organized by feature

```
bookstore/
  product/  Product, Book, ...
            ProductRepository
            ProductService
            ProductController
  cart/     CartItem, Sale, ...
            CartService
            CartController
  user/     AppUser, UserService
  security/ SecurityConfig
```

- Each package holds **every layer of one feature** (entity, repository, service, controller together).
- Repositories and controllers are **[[Access Modifiers|package-private]]**. Other features reach `product` only through `ProductService`.
- The compiler enforces the layering: code in `cart` **can't** see `ProductRepository`.
- Dependencies point one way: `cart` uses `product` and `user`.

```mermaid
flowchart LR
    C[cart] --> P[product]
    C --> U[user]
    S[security] -.-> U
```

> [!tip] Reading the layout
> If you want to know everything about the cart, open one folder. If `cart` code needs products, it must go through `ProductService`, so the product rules can't be skipped.

---

## A request's journey

Every request takes the **same path** through the app. What happens between clicking a button and seeing the next page?

### HTTP in one slide

| Request | Response |
|---|---|
| **method**: `GET` reads, `POST` changes | **status**: `200`, `302` (go here), `403`, `404` |
| **path**: `/cart/add/1` | |
| **headers**: `Accept: text/html` | **headers**: `Location: /products` |
| **body**: form fields, `quantity=2` | **body**: the HTML page |

- Each request **stands alone**. [[HTTP]] doesn't remember the last one.
- How Alice stays logged in anyway is next lecture's topic.

> [!note] The status codes used in this lecture
> - `200`: OK, here is the page.
> - `302`: "go here instead". The `Location` header says where.
> - `403`: forbidden.
> - `404`: not found.

### The path through the app

```mermaid
flowchart LR
    B([Browser]) -->|1| F[Security filters]
    F -->|2| D[DispatcherServlet]
    D -->|3| C[Controller]
    C -->|4| S[Service]
    S -->|5| R[(Repository)]
    C -->|6| T[Thymeleaf template]
    T -->|7 HTML| B
```

1. **Security filters** run first, and can refuse the request before our code runs.
2. `DispatcherServlet` picks the controller method that matches the HTTP method and path.
3. The **controller** calls a **service** (4), which uses **repositories** (5).
4. The controller returns a **view name**; **Thymeleaf** renders it (6, 7).

### Servlets and filters

```
Tomcat → filter → filter → ... → DispatcherServlet → CartController.add
```

- A **[[Servlet|servlet]]** is Java's standard class for answering HTTP requests. **Tomcat** calls it.
- A **filter** wraps a servlet. It sees the request **first**, and can stop it there.
  - Spring Security is a chain of filters, so it can refuse a request **before** our code runs.
- Without Spring you would write one servlet per URL, each reading the request by hand.
- Spring MVC registers **one** servlet for every URL: `DispatcherServlet`, the **[[Front Controller Pattern|front controller]]**.

### The dispatcher's job

For every request, `DispatcherServlet`:

1. **Finds** the method whose `@GetMapping` / `@PostMapping` matches. If none matches, it responds with `404`.
2. **Fills** its parameters from the path, the form, and the logged-in user.
3. **Calls** it. If the method throws, it looks for a matching `@ExceptionHandler`.
4. **Answers**: a view name goes to Thymeleaf; `"redirect:..."` sends a `302`.

> [!important] Key idea
> **We never write the `DispatcherServlet` or call it.** We write the controllers it calls.

### Step 2: matching a method

```java
@Controller
@RequestMapping("/cart")
class CartController {
    @GetMapping                                // GET  /cart
    String show(Principal user, Model model) { ... }

    @PostMapping("/add/{productId}")          // POST /cart/add/1
    String add(@PathVariable long productId, Principal user, ...) { ... }

    @PostMapping("/checkout")                 // POST /cart/checkout
    String checkout(Principal user, ...) { ... }
}
```

- The class's path plus the method's path gives the URL (`/cart` + `/add/{productId}` = `/cart/add/1`).
- Spring fills the parameters:

| Parameter | Filled from |
|---|---|
| `@PathVariable` | a piece of the path (`{productId}` → `1`) |
| `@RequestParam` | a form field |
| `Principal` | the **logged-in user** |

### Step 3: a thin controller

```java
@PostMapping("/add/{productId}")
String add(@PathVariable long productId, Principal user, RedirectAttributes redirect) {
    carts.add(user.getName(), productId);
    redirect.addFlashAttribute("message", "Added to your cart");
    return "redirect:/products";
}
```

- The controller **translates**: HTTP in, a service call, HTTP out.
- No stock checks, no SQL. The rules live in the **service**, as they did in the console app.
- The username comes from `Principal`, **never from the request**.

> [!warning] Never trust the request for identity
> If the username came from a form field or the URL, anyone could type in someone else's name and add items to their cart. `Principal` is filled by Spring Security from the login, so the user can't fake it.

### Step 4: the service

```java
@Transactional
public void add(String username, long productId) {
    Product product = products.find(productId);
    CartItem item = items.findByUserUsernameAndProductId(username, productId)
            .orElseGet(() -> new CartItem(users.find(username), product));
    int quantity = item.getId() == null ? 1 : item.getQuantity() + 1;
    if (!product.hasStock(quantity)) {
        throw new OutOfStockException(product.getName());
    }
    item.setQuantity(quantity);
    items.save(item);
}
```

- **Fetch, ask the domain, save**: the same shape as `Inventory.sell` in the console app.
- If the user has no cart line for this product yet, `orElseGet` creates a new `CartItem`. A new item has no id yet, so its quantity starts at 1; otherwise it goes up by 1.
- A broken rule is a **named exception** (`OutOfStockException`), not a message.

### From exception to page

```java
// in CartController: any handler above that runs out of stock lands here
@ExceptionHandler(OutOfStockException.class)
String outOfStock(OutOfStockException e, RedirectAttributes redirect) {
    redirect.addFlashAttribute("error", e.getMessage());
    return "redirect:/cart";
}
```

```java
@ResponseStatus(HttpStatus.NOT_FOUND)
public class NotFoundException extends RuntimeException { ... }
```

- The service **throws**; the **web layer** decides what the user sees.
- A `NotFoundException` thrown from any service becomes a **404** page, because of `@ResponseStatus`.

> [!tip] Why split it this way?
> The service doesn't know it's running in a web app. It just says "out of stock". The controller decides that "out of stock" means "go back to the cart and show a red message". The same service could serve a different interface without changing.

```mermaid
flowchart TD
    A[Controller calls service] --> B{Service throws?}
    B -->|No| C[Controller returns view or redirect]
    B -->|OutOfStockException| D["@ExceptionHandler in CartController"]
    D --> E["Flash 'error', redirect:/cart"]
    B -->|NotFoundException| F["@ResponseStatus: 404 page"]
```

---

## Spring Data

> [!note] Key idea
> **You write the interface. Spring writes the class.**

Lab 5's `JpaProductRepository` was a page of `EntityManager` code. Where did it go?

### A whole repository

```java
interface ProductRepository extends JpaRepository<Product, Long> {
}
```

That's the whole file.

- `JpaRepository<Entity, IdType>` already declares `save`, `findById`, `findAll`, `delete`, `count`, `existsById`, and more.
- At startup Spring generates a class that implements them using an `EntityManager`.
- The **[[Repository Pattern|repository pattern]]** is the same as lab 4's ([[Week 5 - The Repository Pattern]]). Only the place where the implementation lives has changed.
- `findById` returns `Optional<Product>`, so the **service** decides what "missing" means (for example, throwing `NotFoundException`).

### Derived queries

```java
interface CartItemRepository extends JpaRepository<CartItem, Long> {
    List<CartItem> findByUserUsernameOrderById(String username);

    Optional<CartItem> findByUserUsernameAndProductId(String username, Long productId);
}
```

Spring reads the **method name** and writes the [[JPQL]] for you.

`findBy` + `UserUsername` + `And` + `ProductId`:

- `UserUsername` is a **property path**: `cartItem.user.username`. Following it means a join to the `app_user` table.
- The parameters fill the conditions **in order** (`username` first, then `productId`).
- A misspelled property stops the app **at startup**, with the name in the error. You find the mistake right away instead of at runtime.

### Reading a method name

| Part | Examples | Means |
|---|---|---|
| Start | `findBy`, `existsBy`, `countBy`, `deleteBy` | what to return or do |
| Condition | `UserUsername`, `PriceLessThan`, `...And...` | `where ... = ?` (or `<`, ...) |
| Order | `OrderBySoldAtDesc` | `order by` |
| Return type | `Optional<T>`, `List<T>`, `boolean`, `long` | one, many, yes/no, a count |

> [!example] Reading a long name
> `findAllByOrderBySoldAtDescIdAsc()` returns every sale, newest first (and by id when two sales have the same time).
>
> If a name gets too long to read, write the JPQL yourself with `@Query`.

---

## `@Transactional`

```java
@Transactional
public BigDecimal checkout(String username) {
    Cart cart = cart(username);
    LocalDateTime now = LocalDateTime.now();
    for (CartItem item : cart.items()) {
        item.getProduct().removeStock(item.getQuantity());   // no save() call!
        sales.save(new Sale(item, now));
    }
    items.deleteAll(cart.items());
    return cart.total();
}
```

- There is **one [[Transactions|transaction]] around the whole method**. Every repository call inside it **joins** that transaction.
- An exception rolls **everything** back. This fixes "the catch" from the JPA lecture, where each repository call had its own transaction.
- The products are **managed** entities, so their changed stock is saved at commit even without a `save()` call (dirty checking, from the JPA lecture).

> [!example] All or nothing
> Checkout does three kinds of writes: lower stock, record sales, empty the cart. If the program crashed after lowering stock but before recording the sale, the books would vanish with no sale on record. With `@Transactional`, either all three happen or none of them do.

---

## Flyway

> [!note] Key idea
> **The schema is code**, in version control.

Lab 5 let Hibernate create the tables. Why stop?

### Why not `update`?

- `update` **adds** tables and columns, but never drops, renames or changes them.
  - Remove a field and its column stays forever.
  - The `CHECK` constraint on `product_type` never learns about a new type.
- Spring Session's tables have **no entity**, so they need SQL anyway.
- Nothing records **what** changed, or **when**.

The fix, in `application.properties`:

```properties
spring.flyway.locations=classpath:db/migration,classpath:db/sample
spring.jpa.hibernate.ddl-auto=validate
```

**Flyway creates** the tables; Hibernate only **checks** that the entities match them.

### Migrations

```
src/main/resources/db/
  migration/V1__create_tables.sql     the schema
  sample/V1_1__sample_data.sql        demo data (tests leave it out)
```

- A **migration** is an SQL script named `V<version>__<description>.sql` (two underscores).
- At startup Flyway runs each script that hasn't run yet, **in version order**.
- It records each one, with a **[[Checksum|checksum]]**, in the `flyway_schema_history` table.
- Every database gets the same schema by running the same scripts.

```mermaid
flowchart TD
    A[App starts] --> B[Flyway reads flyway_schema_history]
    B --> C{Script already applied?}
    C -->|Yes| D{Checksum still matches?}
    D -->|Yes| E[Skip it]
    D -->|No| X[Stop: checksum mismatch]
    C -->|No| F[Run it, record version and checksum]
    E --> G[Hibernate validates entities against tables]
    F --> G
```

> [!note] What is a checksum?
> A short fingerprint calculated from the file's contents. If even one character in the script changes, the fingerprint changes. That's how Flyway notices someone edited a script it already ran.

### Changing the schema

```sql
-- V2__add_merchandise.sql
-- Every type shares the product table, so these columns stay nullable.
ALTER TABLE product ADD COLUMN name VARCHAR(255);         -- Merchandise
ALTER TABLE product ADD COLUMN apparel_size VARCHAR(20);  -- Apparel
```

- Change the schema by **adding** the next script, never by editing an old one.
- **No `NOT NULL`**: every other type's rows leave these columns empty (all product types share one table).
- Field `apparelSize` → column `apparel_size` (snake_case).

> [!warning] Never edit an applied migration
> Your database and your teammates' databases already ran V1. Editing V1 doesn't re-run it anywhere; it just makes the checksum stop matching, and the app refuses to start. Put the change in a new script.

### When the app won't start

| Message mentions | Cause | Fix |
|---|---|---|
| checksum mismatch | an applied script was **edited** | undo the edit; put the change in a new script |
| missing column `...` | an entity field has no column | add it in a migration |
| wrong column type | `int` field, `VARCHAR` column | fix the migration or the field |

You can also **reset** the database using the `reset` profile:

```bash
# drop everything, rerun every SQL script
mvn spring-boot:run -Dspring-boot.run.profiles=reset
```

> [!warning] Reset deletes all the data
> On your machine, fine. **In production, never.**

---

## Views

> [!note] Key idea
> The controller picks a view; **Thymeleaf** turns it into HTML.

### Model and view

```java
@GetMapping({"/", "/products"})
String list(Model model) {
    model.addAttribute("products", products.findAll());
    model.addAttribute("types", ProductType.values());
    return "product/list";       // templates/product/list.html
}
```

- The **model** is a map of named values for the template.
- The returned string is a **view name**: a template under `src/main/resources/templates/`.
- `"redirect:/products"` is not a view: it sends a `302` instead.

### Thymeleaf

```html
<p th:if="${products.empty}">No products yet.</p>
<tr th:each="product : ${products}">
    <td th:text="${product.name}">Dune</td>
    <td th:text="${'$' + product.price}">$24.99</td>
    <td><a th:href="@{/admin/products/{id}(id=${product.id})}">Edit</a></td>
</tr>
```

A template is **plain HTML** with `th:` attributes:

| Syntax | What it does |
|---|---|
| `${...}` | reads from the model; `product.name` calls `getName()` |
| `th:each` | loops |
| `th:if` | shows or hides |
| `th:text` | replaces the content |
| `@{...}` | builds a URL; `{id}` is filled from `(id=...)` |

The Thymeleaf library replaces the `th:` attributes, so the response the browser gets is **pure HTML**.

> [!tip] The placeholder text
> "Dune" and "$24.99" in the template are only placeholders. If you open the file directly in a browser, you see them. When Thymeleaf renders it, `th:text` replaces them with real data.

### `th:text` escapes

Suppose a product is named `<script>steal()</script>`.

| Attribute | Sends the browser | Browser |
|---|---|---|
| `th:text` | `&lt;script&gt;steal()...` | shows the text |
| `th:utext` | `<script>steal()</script>` | **runs** the script |

- **[[Cross-Site Scripting|Cross-site scripting (XSS)]]**: data shown as HTML runs as code, in every visitor's browser.
- `th:text` **escapes** `<`, `>`, `&` and quotes, turning them into harmless codes like `&lt;`. The bookstore never uses `th:utext`.

> [!warning] Rule
> **Never show user data unescaped.**

### Fragments

```html
<!-- templates/product/fields.html -->
<th:block th:fragment="magazine">
    <th:block th:replace="~{product/fields :: publication}"></th:block>
    <label>Order quantity <input th:field="*{orderQty}"></label>
    ...
</th:block>
<th:block th:fragment="discmag">
    <th:block th:replace="~{product/fields :: magazine}"></th:block>
    <label><input type="checkbox" th:field="*{hasDisc}"> Disc</label>
</th:block>
```

- A **fragment** is a named piece of a template; `th:replace` pulls it in.
- `discmag` includes `magazine`, the same way `DiscMag extends Magazine`. The form fields follow the class hierarchy ([[Inheritance]]).
- `layout.html`'s `head` and `header` fragments appear on every page.

---

## Forms

> [!note] Key idea
> A form's fields become an object's **setter calls**.

### Binding

```html
<form th:object="${product}" th:action="..." method="post">
    <input th:field="*{title}">
```

What the browser gets:

```html
<input id="title" name="title" value="Dune">
```

- `th:field="*{title}"` sets the input's `name` and its current `value` from `product.getTitle()`. The `*{...}` means "a property of the `th:object`".
- On the `POST`, Spring sees `title=Dune` and calls `product.setTitle("Dune")`.
- The field name must match a **property** of the class: a getter and a setter. A typo is an error when the page renders.

```mermaid
flowchart LR
    A["product.getTitle()"] -->|renders| B["input name=title value=Dune"]
    B -->|user submits| C["POST body: title=Dune"]
    C -->|Spring binds| D["product.setTitle(Dune)"]
```

### Bean Validation

```java
public class Book extends Publication {
    @NotBlank
    private String author;
```

```html
<input th:field="*{author}">
<span th:errors="*{author}"></span>
```

```java
@PostMapping({"/new/{type}", "/{id}"})
String save(@Valid @ModelAttribute("product") Product product,
            BindingResult result, ...) {
    if (result.hasErrors()) {
        return "product/form";
    }
    products.save(product);
    ...
```

- Rules are **annotations** on the fields: `@NotBlank`, `@NotNull`, `@PositiveOrZero`, `@Size`, `@Min`.
- `@Valid` checks them; failures go in `BindingResult`.
- `th:errors` shows each error beside its field.
- If there are errors, the controller returns the **form view again** (not a redirect), so the user sees what they typed plus the messages.

### Post/Redirect/Get

```mermaid
sequenceDiagram
    participant B as Browser
    participant S as Bookstore
    B->>S: POST /cart/add/1
    Note right of S: CartService.add(...)
    S-->>B: 302 Found, Location: /products
    B->>S: GET /products
    S-->>B: 200 OK, product list + "Added to your cart"
    Note over B,S: Refresh repeats the GET, not the POST
```

- After a successful `POST`, answer with a **redirect**, not a page.
- **Refresh** then repeats the harmless `GET`, not the purchase.
- A **flash attribute** survives exactly one redirect. That's how the "Added to your cart" message reaches the next page.
- A form with errors is the exception: show it again **directly**, with the errors.

> [!example] Why it matters
> Without the redirect, the page you see after checkout is the answer to a `POST`. Pressing F5 asks the browser to send that `POST` again, and you might buy the same books twice. With PRG, the last request is a `GET /products`, which is safe to repeat.

---

## Testing the whole app

```java
@SpringBootTest
@AutoConfigureMockMvc
@ActiveProfiles("test")
class ShoppingTest {
    @Autowired
    private MockMvc mvc;
```

- `@SpringBootTest` starts the **whole app**: every bean, every filter.
- `MockMvc` sends requests to it **without** a real server or browser.
- The `test` profile swaps MySQL for **H2**, an in-memory database, and Flyway runs the real migrations on it: a **fake** database ([[Test Doubles]]).
- The lab's tests are your checklist. The next lecture shows how to read them.

---

## Watch the version

Lab 6 uses **Spring Boot 4** and **Spring Security 7**, both released in the last year. Most answers online, and many AI answers, are for Spring Boot 2 or 3.

| If you see | It's old. Now it's |
|---|---|
| `import javax.persistence...` | `jakarta.persistence...` |
| `WebSecurityConfigurerAdapter` | a `SecurityFilterChain` bean |
| `antMatchers(...)` | `requestMatchers(...)` |

> [!tip] The repo is your best example
> Copy its patterns before you copy from a tutorial.

---

## Key takeaways

- **Spring** creates the beans and wires them through their **constructors**; **Boot** configures the libraries.
- A request passes **security filters**, then the **controller**, **service** and **repository**, then a **Thymeleaf** view.
- **Spring Data** writes repositories, including **derived queries** from method names.
- `@Transactional` on a service method makes it **all-or-nothing**.
- **Flyway** migrations are the schema's history: **add** a script, never edit one.
- `th:text` **escapes**; forms **bind**, **validate**, and **redirect** after a POST.
- Next: **security**, meaning who you are and what you may do.

Extra reading: [Spring guide: Serving web content with Spring MVC](https://spring.io/guides/gs/serving-web-content), [Spring Data JPA: query methods](https://docs.spring.io/spring-data/jpa/reference/jpa/query-methods.html), [Baeldung: derived query methods](https://www.baeldung.com/spring-data-derived-queries), [Baeldung: database migrations with Flyway](https://www.baeldung.com/database-migrations-with-flyway), [Thymeleaf tutorial](https://www.thymeleaf.org/doc/tutorials/3.1/usingthymeleaf.html), [Baeldung: validation in Spring Boot](https://www.baeldung.com/spring-boot-bean-validation), [OWASP: cross-site scripting](https://owasp.org/www-community/attacks/xss/), [MDN: overview of HTTP](https://developer.mozilla.org/en-US/docs/Web/HTTP/Overview), [Wikipedia: Post/Redirect/Get](https://en.wikipedia.org/wiki/Post/Redirect/Get).

---

## Exercises

### Exercise 1 (Direct application)
For each request, give the full URL and the method that `DispatcherServlet` calls in `CartController`: (a) `GET /cart`, (b) `POST /cart/add/7`, (c) `POST /cart/checkout`, (d) `GET /cart/checkout`.

> [!success]- Answer key
> The class has `@RequestMapping("/cart")`, so every method's path starts with `/cart`.
> (a) `show(...)`, from `@GetMapping` with no extra path.
> (b) `add(...)`, from `@PostMapping("/add/{productId}")`; `@PathVariable long productId` gets `7`.
> (c) `checkout(...)`, from `@PostMapping("/checkout")`.
> (d) Nothing matches: `/cart/checkout` only has a **POST** mapping, and the HTTP method is part of the match. The dispatcher's step 1 says that with no matching method, the answer is a `404` (Spring may report it as "method not allowed", but the point is that no controller method runs).

### Exercise 2 (Direct application)
Write a derived query method on `ProductRepository` that returns every product cheaper than a given price, cheapest first. Then write one that answers "does any product have this name?".

> [!success]- Answer key
> ```java
> List<Product> findByPriceLessThanOrderByPriceAsc(BigDecimal price);
> boolean existsByName(String name);
> ```
> Read them with the table: `findBy` returns results, `PriceLessThan` is `where price < ?`, `OrderByPriceAsc` is `order by price asc`, and `List<Product>` means many. `existsBy` + `boolean` is a yes/no question. If `price` or `name` were misspelled, the app would fail at startup with the property name in the error.

### Exercise 3 (Direct application)
A teammate wrote this. What is wrong with it, and why?

```java
@Service
public class CartService {
    private String currentUser;
    ...
}
```

> [!success]- Answer key
> A bean is created **once per app**, and every request uses the same object. If Alice's request sets `currentUser = "alice"` and Bob's request then sets it to `"bob"`, Alice's next step may run as Bob. A bean must hold no per-user state. The username should come from `Principal` in the controller and be passed into the service method as a parameter, as `add(String username, long productId)` does.

### Exercise 4 (Applied variation)
A user submits the "new book" form with the author left empty. Walk through what happens, from `@Valid` to what the user sees. Why doesn't the controller redirect here?

> [!success]- Answer key
> Spring binds the form fields to a `Product` (a `Book`) with setter calls. `@Valid` checks the annotations; `@NotBlank` on `author` fails, so the error goes into `BindingResult`. The controller sees `result.hasErrors()` is true and returns `"product/form"`, the view name, so Thymeleaf renders the form again. `th:field` fills each input with what the user typed, and `<span th:errors="*{author}">` shows the message next to the author field. `products.save` is never called.
> It doesn't redirect because a redirect would start a new request, and the typed values and error messages would be lost. PRG applies after a **successful** POST; a form with errors is the exception and is shown again directly.

### Exercise 5 (Applied variation)
Your schema has `V1__create_tables.sql`, `V1_1__sample_data.sql` (in `db/sample`) and `V2__add_merchandise.sql`. You realize `apparel_size` should be `VARCHAR(30)`. A classmate says "just change the 20 to 30 in V2". What happens if you do, and what should you do instead?

> [!success]- Answer key
> V2 has already run on your database, so Flyway recorded it in `flyway_schema_history` with a checksum. Editing the file changes its checksum, so the next startup fails with a **checksum mismatch**, and the column would not change anyway because Flyway doesn't re-run applied scripts. Undo the edit and add a new script, for example `V3__widen_apparel_size.sql`, that alters the column. Every database (yours, your teammates', the test H2 database) then gets the same change by running the same scripts.

### Exercise 6 (Applied variation)
Explain why `checkout` can call `item.getProduct().removeStock(...)` without ever calling `save` on the product, and what happens to the stock if `sales.save(...)` throws an exception for the second item in the cart.

> [!success]- Answer key
> `@Transactional` puts one transaction around the whole method. The products loaded inside it are **managed** entities, so Hibernate notices the changed stock and writes it at commit (dirty checking). If `sales.save` throws for the second item, the exception rolls back **everything** in the transaction: the stock removed for the first item, the first `Sale`, and nothing gets deleted from the cart. The database looks as if checkout never started.

### Exercise 7 (Challenge, from the lecture: Trace a request)
Alice changes the quantity of *Dune* in her cart to 3 and clicks **Update**.

1. What are the method and path of the request? (Look at `cart.html`.)
2. List, in order, each class and method the request passes through.
3. Where is the transaction, and what would roll back if something failed?
4. What status does the response have? What does the browser do next?
5. What happens if only 2 copies are in stock? Which code decides what Alice sees?

> [!success]- Answer key
> 1. It changes data, so it is a **POST**. The exact path comes from the form's `th:action` in `cart.html`; it will start with `/cart` because `CartController` is mapped to `/cart`. Check the template to get the exact path.
> 2. Tomcat → **security filters** (is Alice logged in?) → `DispatcherServlet` (matches the `@PostMapping` and fills the parameters: the item or product id from the path, the quantity from the form, Alice from `Principal`) → the `CartController` method → a `CartService` method → `CartItemRepository` (a derived query to find Alice's item, then `save`).
> 3. The transaction is on the **service** method (`@Transactional`). If anything inside it throws, every database change made in that method is rolled back, so the quantity stays as it was.
> 4. On success, the controller returns `"redirect:/cart"` (with a flash message), so the response is a **302** with `Location: /cart`. The browser then sends `GET /cart`, `CartController.show` builds the model, and Thymeleaf renders the cart page with a `200`. That's Post/Redirect/Get.
> 5. The service asks the domain (`product.hasStock(3)`), gets `false`, and throws `OutOfStockException`. The transaction rolls back. The **`@ExceptionHandler(OutOfStockException.class)`** in `CartController` catches it, adds a flash `error` with the message, and redirects to `/cart`. So the service decides *that* it failed, and the web layer decides *what Alice sees*.

### Exercise 8 (Challenge, from the lecture: Add a field)
`Book` gets an `isbn`: required text, at most 13 characters.

1. Which annotations go on the field?
2. Write the migration. What's its file name?
3. Which template file changes? Write the new `<label>`.
4. Will existing books break? What do their rows hold in the new column?
5. You named the column `ISBN_NUMBER` by mistake. What happens at startup?

> [!success]- Answer key
> 1. `@NotBlank` (required text) and `@Size(max = 13)`:
>    ```java
>    @NotBlank
>    @Size(max = 13)
>    private String isbn;
>    ```
>    plus a getter and a setter, so the form can bind to it.
> 2. The next version after `V2`, in `db/migration`, for example `V3__add_book_isbn.sql`:
>    ```sql
>    -- Every type shares the product table, so the column stays nullable.
>    ALTER TABLE product ADD COLUMN isbn VARCHAR(13);
>    ```
>    No `NOT NULL`, because magazines, merchandise and the other types share the table and leave it empty. The "required" rule lives in Bean Validation instead.
> 3. `templates/product/fields.html`, in the book's fragment:
>    ```html
>    <label>ISBN <input th:field="*{isbn}"></label>
>    <span th:errors="*{isbn}"></span>
>    ```
> 4. They won't break when loaded: their rows hold `NULL` in the new column. But since the field is `@NotBlank`, saving one of those books through the form will fail validation until someone types an ISBN.
> 5. The field `isbn` maps to the column `isbn`. With `ddl-auto=validate`, Hibernate checks the entities against the tables and finds no `isbn` column, so the app **won't start** (the "missing column" row of the troubleshooting table). Because V3 has already run, don't edit it: add a `V4` script that renames the column, or reset your local database with the `reset` profile if V3 only ever ran on your machine.

### Exercise 9 (Challenge)
A teammate wants to show product descriptions with formatting, so they change `th:text="${product.description}"` to `th:utext`. Descriptions can be typed by any admin. Explain the risk and what an attacker could do.

> [!success]- Answer key
> `th:utext` sends the text unescaped, so the browser treats it as HTML. If a description contains `<script>steal()</script>`, the script **runs in every visitor's browser** that opens the page: cross-site scripting (XSS). `th:text` would send `&lt;script&gt;...`, which the browser just shows as text. The lecture's rule is to never show user data unescaped, and the bookstore never uses `th:utext`.

---

## Feynman practice

Write each answer in your own words before looking back at the notes. Mark any word a 12-year-old wouldn't understand with ==highlight==.

### Feynman: Spring, beans and constructor injection

- [ ] **1. Explain it to a 12-year-old.** In lab 5, `Main` built every object with `new`. Who builds them now, and how does `CartService` end up holding a `CartItemRepository` it never created?
- [ ] **2. Find your gaps.** ==Highlight== "bean", "composition root", "component scan", "dependency injection", "auto-configuration".
- [ ] **3. Go back and simplify.** Why must a bean hold no per-user state? What changes for you when Boot finds Spring Security in `pom.xml`?
- [ ] **4. Organize and test.** In 3-5 sentences, explain the three places beans come from and what Spring calls in each case.

### Feynman: A request's journey

- [ ] **1. Explain it to a 12-year-old.** A browser asks for `/cart`. Describe the trip like a letter going through a mail room: who opens it first, who decides where it goes, who does the work, and who writes the reply?
- [ ] **2. Find your gaps.** ==Highlight== "servlet", "filter", "front controller", "`@PathVariable`", "`Principal`", "view name".
- [ ] **3. Go back and simplify.** Why does the controller stay thin? Why does the username come from `Principal` and never from the request?
- [ ] **4. Organize and test.** In 3-5 sentences, explain how `OutOfStockException` thrown in the service becomes a red message on the cart page.

### Feynman: Spring Data and `@Transactional`

- [ ] **1. Explain it to a 12-year-old.** You write an empty interface and a method called `findByUserUsernameAndProductId`. How does Spring know what SQL to run?
- [ ] **2. Find your gaps.** ==Highlight== "property path", "derived query", "`Optional`", "joins a transaction", "managed".
- [ ] **3. Go back and simplify.** Why is it good that a misspelled property stops the app at startup? Why does `checkout` not need to call `save` on each product?
- [ ] **4. Organize and test.** In 3-5 sentences, explain what "all-or-nothing" means for checkout and what would go wrong without it.

### Feynman: Flyway migrations

- [ ] **1. Explain it to a 12-year-old.** The schema is a diary that only gets new pages. Why can't you go back and rewrite an old page?
- [ ] **2. Find your gaps.** ==Highlight== "migration", "checksum", "`flyway_schema_history`", "`validate`", "nullable".
- [ ] **3. Go back and simplify.** List what `ddl-auto=update` can't do. Why do the new product columns have no `NOT NULL`?
- [ ] **4. Organize and test.** In 3-5 sentences, explain what happens at startup when there is one new script, and when an old script was edited.

### Feynman: Views and forms

- [ ] **1. Explain it to a 12-year-old.** Why does a form become a list of setter calls? Why should refreshing the page after buying something not buy it again?
- [ ] **2. Find your gaps.** ==Highlight== "model", "escaping", "XSS", "fragment", "binding", "`BindingResult`", "flash attribute".
- [ ] **3. Go back and simplify.** Show the difference between `th:text` and `th:utext` with the `<script>steal()</script>` product. When does a POST *not* end in a redirect?
- [ ] **4. Organize and test.** In 3-5 sentences, walk through Post/Redirect/Get for "add to cart", naming each request and status code.

---

## Flashcards

An Anki import file for this lecture is at `Flashcards/spring-boot-spring-mvc-flashcards.txt` (tab-separated, tags in column 3). In Anki: **File > Import**, select the file, and check the field mapping.

---

## Tags

#computer_science #programming #java #spring #spring_boot #spring_mvc #spring_data_jpa #spring_security #beans #dependency_injection #constructor_injection #composition_root #http #servlets #filters #dispatcher_servlet #front_controller #controllers #services #repository_pattern #derived_queries #jpql #transactions #flyway #database_migrations #thymeleaf #xss #web_security #forms #bean_validation #post_redirect_get #mockmvc #integration_testing #web_development #csd214 #study_notes
