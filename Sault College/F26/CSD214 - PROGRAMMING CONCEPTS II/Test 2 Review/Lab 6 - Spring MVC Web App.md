---
tags: [csd214, test2, review, lab]
---

# Lab 6 – Your Niche Products in a Spring MVC Web App

> [!summary] What the lab tried to do
> You get a **finished, secured bookstore web app** (Spring Boot 4, Security 7) in a **new repo**: code you didn't write.
> - **Part 1, "take it out, put it back":** four security protections were **removed**. For each one you **see** the attack work, **fix** it, **prove** it with a test, and **explain** it.
> - **Part 2:** add your niche product types to the web app.
>
> Theory: [[04 - Spring Boot and Spring MVC]] and [[05 - Web Security]].

At the start, **five tests fail**, and they're your checklist:
`aPostWithoutTheCsrfTokenIsRejected`, `theLogoutFormCarriesTheCsrfToken`, `onlyAdminsCanOpenAdminPages`, `usersCannotChangeEachOthersCarts`, `disablingAUserLogsThemOutAndStopsTheirLogin`.

To act as two users at once, use a normal window and a **private window**, because they **don't share cookies**.

## Part 1: the four fixes ⭐⭐ (the most likely lab questions)

### 1. CSRF: forged requests
- **See it:** `csrf-demo/free-book.html`, served on `localhost:9000`, holds two ordinary forms that POST to `/cart/add/1` and `/cart/checkout`. Alice opens it and **buys Dune without knowing**: her browser added her `SESSION` cookie. From `127.0.0.1:9000` nothing happens.
- **Fix it:** turn CSRF protection back on in `SecurityConfig`. **Log out** then breaks with **403**, because its form in `layout.html` used a plain `action`. Change it to **`th:action`**, which adds the hidden `_csrf` field.
- **Explain it:**
  1. **What does the `_csrf` field prove that the cookie doesn't?** That the request came **from our page**. The attacker's page can't read our pages (same-origin policy), so it can't learn the token.
  2. **Why is Log out a POST form?** If GET `/logout` worked, `<img src=".../logout">` on any page would log you out. Spring never checks the token on GET, because a GET shouldn't change anything.
  3. **Why did the attack work from `localhost:9000` but not from `127.0.0.1:9000`?** `SameSite=Lax`: **the port isn't part of the site**, so `localhost:9000` counts as the same site as `localhost:8080`, while `127.0.0.1` is a different site. We keep the token because SameSite is enforced by the **browser** and "same site" is **wide**.

### 2. Admin pages: the URL rule
- **See it:** as Alice, type `/admin/users`, `/admin/sales` and `/admin/products/new/book`. Two are refused, but the **product form opens**. Saving it is refused.
- **Fix it:** add `.requestMatchers("/admin/**").hasRole("ADMIN")` **before** `anyRequest()`. In the wrong place, the app won't start: `Can't configure requestMatchers after anyRequest`.
- **Explain it:**
  1. **What refused the two pages?** **`@PreAuthorize("hasRole('ADMIN')")`** on their **service methods**. Showing the product form calls **no protected method**; only **saving** does (`ProductService.save`).
  2. **Why have both layers?** A new admin page whose service method lacks the annotation is still protected by the **URL rule**. And only the URL rule stops Alice **from seeing** the form at all.

### 3. Cart ownership (IDOR)
- **See it:** Bob inspects his **Remove** button and changes the id in `/cart/items/{id}/delete` to Alice's. Alice's item disappears.
- **Fix it:** add `findByIdAndUserUsername(id, username)` to `CartItemRepository` (Spring writes the query **from the name**) and use it in `CartService.item()`. Bob now gets **404**, from `NotFoundException` with `@ResponseStatus(NOT_FOUND)`.
- **Explain it:**
  1. **Why didn't `@PreAuthorize("#username == authentication.name")` stop Bob?** The controller passes **Bob's own name** (from `Principal`), so the check passes. It checks **who is asking**, not **whose row** the item is, and `item()` looked the item up **by id only**.
  2. **Why 404 instead of 403?** A 403 would tell Bob **that id exists**. Trying ids 1, 2, 3, … he'd map everyone's items. With 404, someone else's row looks the same as a missing one.

### 4. Sessions: disabling a user
- **See it:** an admin disables Alice, and she **keeps browsing**. The `SPRING_SESSION` table has one row per logged-in browser, with the user in `PRINCIPAL_NAME`.
- **Fix it:** call the existing (greyed-out, unused) **`endSessions(username)`** in the **two places** where an admin changes a user: **disabling** and **changing their role**.
- **Explain it:**
  1. **Why didn't disabling Alice work by itself?** At login Spring **copied** her role and enabled flag into her session, and it reads `app_user` again only at her **next login**.
  2. **Why is the fix possible?** Her cookie holds only a **random id**, and the session lives in the DB, so the server can **delete** it. If the cookie held a **signed "alice, USER"** token, the server would have nothing to delete, and the token would stay valid until it expired.

## Part 2: your niche product line
**Step 1, port your classes** to `bookstore.product`:

| Do | What |
|---|---|
| **Change** | `package bookstore.domain` → `bookstore.product` |
| **Delete** | constructors that pass price or stock up (`super(title, price, copies)`), because **the form sets every field with setters**; `sellItem()` (now `Product.removeStock()`); your own `equals`, `hashCode`, `toString`; any `productId` (ids are now a **`Long id` assigned by the DB**) |
| **Keep** | fields, getters and setters, `@Entity`, `@DiscriminatorValue`, `@Column(name=…)`, the **no-arg constructor** |
| **Add** | `getType()` in **every** creatable class (returns its `ProductType`); `getName()` at the top of your hierarchy (shown in the list, cart and sales) |
| **Validate** | annotations instead of old input checks: `@NotBlank` for text, `@NotNull` for other required fields, `@PositiveOrZero`/`@Min` for numbers |
| **Stock** | `null` = unlimited (like `Ticket`); set it to 0 in the constructor if your products are counted |

**Step 2:** add one `ProductType` constant per **creatable** class, e.g. `MERCHANDISE("Merchandise", Merchandise::new)`. The **New** links come from this enum.

**Step 3:** add a **fragment** per type in `templates/product/fields.html`, named after the constant **in lowercase**. A subclass includes its parent's fragment first. Every `th:field="*{x}"` must match a property.

**Step 4: a migration**, `V2__add_<niche>.sql`
```sql
ALTER TABLE product ADD COLUMN brand VARCHAR(255);   -- no NOT NULL!
```
- **Never edit `V1__create_tables.sql`**: Flyway remembers its **checksum**, and the app won't start. This is also an **automatic 75% cap** in the rubric.
- Don't use `NOT NULL`, because other types' rows leave the column empty.
- Use snake_case (`orderQty` → `order_qty`), and `@Column(name=…)` for confusing names or SQL keywords (`size`, `type`, `order`, `rank`).
- Prefer **`Integer`/`Double`/`Boolean`** to primitives, because **a primitive can't hold NULL**.
- `reset` profile: `mvn spring-boot:run -Dspring-boot.run.profiles=reset` deletes all the data.

**Step 5 (optional): sample data** goes in `db/sample/V2_1__sample_<niche>.sql`. **Version numbers are shared across both folders**, so it must **not** be another `V2`.

**Guardrail tests:**
- `ProductTypeTest` fails if a class has no constant, a fragment is missing or misnamed, or a `th:field` doesn't match.
- `ProductTest.everyTypeMakesItsOwnClass` fails if `getType()` isn't overridden.

## Common Lab 6 errors → causes (from the cheat sheets)
| You see | Usually means |
|---|---|
| `Error resolving template [product/lisst]` | the returned view name doesn't match a file under `templates/` |
| `An Errors/BindingResult argument is expected immediately after the model attribute` | `BindingResult` is in the wrong position |
| `Neither BindingResult nor plain target object for bean name 'thing'` | `th:object` names something that isn't in the model |
| **403** on a form you just submitted | no CSRF token: use `th:action` |
| **403** on a page | a URL rule or `@PreAuthorize` refused you |
| **405** `Request method 'POST' is not supported` | the form's method and the mapping don't match |
| **400** `Required request parameter 'quantity' is not present` | the form has no field with that name |
| **400** `Failed to convert … to required type 'int'` | a `@RequestParam` got text it can't convert |
| the login page when you expected a page | you're not logged in, or your session ended |

> [!check] Memorize from Lab 6
> - The 4 fixes: **CSRF on + `th:action` on logout**, **`/admin/**` ADMIN rule before `anyRequest`**, **`findByIdAndUserUsername` → 404**, **`endSessions` on disable + role change**.
> - Porting: delete price/stock constructors, `sellItem`, `equals`/`hashCode`, `productId`; add `getType`, `getName`, validation.
> - Migration `V2__…`, no NOT NULL, never edit V1, sample = `V2_1`.
> - Wrapper types for nullable columns.
