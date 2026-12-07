---
tags: [csd214, test2, review, security]
---

# 05 – Web Application Security (Lecture 09)

> [!summary] The big idea in one sentence
> On **every** request the app must answer two questions: **who are you?** (authentication) and **may you do this?** (authorization). It must also make sure nobody can **pretend to be you** (stolen sessions, CSRF) or **sneak code into the page** (XSS).

The OWASP Top 10 risks, as they apply to the bookstore:

| Risk | Example in the bookstore | Defence |
|---|---|---|
| **Broken access control (#1)** | Alice edits Bob's cart | layered checks |
| Authentication failures | sessions that never end | server-side sessions |
| Injection, including **XSS** | a product name that runs as a script | escaping |
| **CSRF** (forged requests) | another site buys a book for you | token + `SameSite` |

## 1. Authentication vs authorization ⭐
| | Authentication | Authorization |
|---|---|---|
| Asks | **who** is this? | **may** they do this? |
| Checked with | a password, at login | roles, ownership |
| Failure | redirect to `/login` (or `401`) | **`403 Forbidden`** |

Authorization **depends on** authentication, but **logged in ≠ allowed**.

## 2. Storing passwords
```
admin   {bcrypt}$2a$10$N9qo8uLOickgx2ZMRZoMye...
```
- Store a **hash**, a **one-way** function. At login, the app hashes what was typed and compares the two hashes. You **can't decrypt** a hash.
- A **salt** (random, **per user**) makes equal passwords hash differently.
- **BCrypt is deliberately SLOW**: fine for one login, ruinous for guessing billions of passwords.
- `{bcrypt}` names the algorithm, so it can be changed later without breaking old hashes.
- **Login:** `formLogin()` handles `POST /login` itself. It asks the `UserDetailsService` for the user, compares the hash, checks whether the user is `disabled`, and stores the result **in the session**.

## 3. Cookies and sessions ⭐
HTTP forgets you after every request. How does Alice stay logged in?
```
response:  Set-Cookie: SESSION=7f3a...; Path=/; HttpOnly
request:   Cookie: SESSION=7f3a...        ← the browser sends it back AUTOMATICALLY, every time
```
- At login, the server creates a **session** and sends its **random id** in a cookie. **Whoever holds the cookie IS Alice.**
- Users can edit their cookies, so **never trust what's inside one**.

| Cookie flag | Means |
|---|---|
| `HttpOnly` | JavaScript **can't read** the cookie, so an injected script can't steal it |
| `SameSite=Lax` | the browser **leaves the cookie off POSTs started by other sites** |
| `Secure` | sent **only over HTTPS** |
| no `Max-Age`/`Expires` | deleted when the browser closes |

**Where the session lives:** in the **database** (Spring Session JDBC, table `SPRING_SESSION`, column `PRINCIPAL_NAME`). Sessions survive a restart, and the server **can delete one**.

**A session is a SNAPSHOT:**
- At login, Spring **copies** Alice's role and enabled flag into her session, and it **doesn't read `app_user` again until her next login**.
- So if an admin demotes or disables Alice, **nothing changes** for the session she already has.
- **Fix:** every change that must take effect **now** must **end the user's sessions** (`endSessions(username)` deletes her rows). Her next click finds no session, and she has to log in again with the new row.

**Session id vs signed token (JWT):**

| | Session id (the bookstore) | JWT |
|---|---|---|
| Cookie holds | a random id | "alice, USER", signed |
| Log Alice out now | **delete her rows** | **can't**: the token stays valid until it expires |

> *A server can only revoke what it **stores**.*

## 4. CSRF: Cross-Site Request Forgery ⭐⭐
The attack: logged-in Alice opens a page on **another site**, and that page submits a form **to the bookstore**. **Her browser attaches her cookie automatically**, so the bookstore sees an ordinary request from Alice.
```html
<form action="http://localhost:8080/cart/checkout" method="post"></form>   <!-- on evil site -->
<script>document.forms[0].submit()</script>
```
There's no password and no cookie in the page. The attacker can't **read** the bookstore's pages; they only need to **send** to it.

**Defence 1: the token**
```html
<form action="/cart/checkout" method="post">
  <input type="hidden" name="_csrf" value="kW3x9bQ...">   <!-- secret, tied to the session -->
```
- Every POST must send the token back, or it gets **403**.
- The attacker's page **can't learn the token**, because the **same-origin policy** stops one site from reading another site's pages.
- **The cookie proves WHICH BROWSER sent the request; the token proves it came from OUR PAGE.**
- `th:action="@{...}"` adds the hidden `_csrf` field **automatically**. A plain `action="..."` has **no token**, so the POST gets 403. That's exactly the Lab 6 logout bug.
- Spring checks the token **by default**. Turning it off "to make a form work" removes the protection.

**Defence 2: GET changes nothing**
- Spring checks the token on POST, PUT and DELETE, **never on GET**.
- That's safe only if a GET **changes nothing**. Otherwise `<img src="http://localhost:8080/logout">` on any page would log you out.
- That's why **even Log out is a POST form**.

**Defence 3: `SameSite=Lax`**
- A **"site" = scheme + domain, WITHOUT the port.** So `localhost:9000` and `localhost:8080` are the **SAME** site, while `127.0.0.1` is a **different** one.
- That's why the Lab 6 attack worked from `localhost:9000` but not from `127.0.0.1:9000`.
- **Why keep the token too?**
  - `SameSite` is enforced by the **browser**, and old browsers, odd settings or bugs can skip it.
  - "Same site" is **wide**: every port and every subdomain (`blog.example.com` = `shop.example.com`).
  - The token is checked by **our server, always**.
  - This is **defence in depth**.

## 5. Access control in layers ⭐⭐
| Layer | Asks | Example |
|---|---|---|
| **URL rules** (`SecurityConfig`) | may this user open this **path**? | `/admin/**` needs ADMIN |
| **`@PreAuthorize`** (service methods) | may this user call this **method**? | only admins save products |
| **Scoped query** | is this **row** theirs? | only your own cart items |

**Each layer assumes the others might have a gap.**

**URL rules:**
```java
http.authorizeHttpRequests(auth -> auth
    .requestMatchers("/", "/products", "/login", "/register", "/css/**").permitAll()
    .requestMatchers("/admin/**").hasRole("ADMIN")
    .anyRequest().authenticated());          // MUST be last
```
- Rules are checked **top to bottom, and the FIRST match wins**. Put specific rules first and general ones after.
- A rule after `anyRequest()` means the **app won't start**: `Can't configure requestMatchers after anyRequest`.
- `hasRole("ADMIN")` checks for `ROLE_ADMIN`. A refusal happens **before the controller runs**.

**Method rules:**
```java
@Service
@PreAuthorize("#username == authentication.name")    // applies to every method of the class
public class CartService {
    @PreAuthorize("hasRole('ADMIN')")                 // replaces the class rule
    public List<Sale> allSales() { ... }
}
```
- They're turned on by `@EnableMethodSecurity` and checked on **every call, whichever controller made it**.
- They can read the **parameters** (`#username`) and the logged-in user (`authentication`).
- A failure throws `AccessDeniedException`, which becomes **403**.

**Why both layers?**
- A teammate adds a new `/manage/...` page but forgets `@PreAuthorize` on the service: the **URL rule** still stops customers.
- A customer page calls an admin method by mistake: **`@PreAuthorize`** still stops it, because the rule travels with the method.
- A read-only admin page with no method rule: only the **URL rule** stops customers from **seeing** the form.
- *One forgotten annotation shouldn't be a breach.*

**Hiding isn't protecting:** `sec:authorize="hasRole('ADMIN')"` only removes a link **from the page**. Anyone can still **type the URL** or edit a form in DevTools. **The server must check every request.**

## 6. Whose row is it? IDOR ⭐⭐
```
POST /cart/items/3/delete    ← Alice's item
POST /cart/items/4/delete    ← whose is 4?
```
- An **id in a URL is user input**: anyone can change it.
- The URL rule only checks "logged in".
- `#username == authentication.name` **passes**, because the controller passes the **requester's own** name. It checks **who is asking**, not **whose row** id 4 is. Only the data knows that.
- This is an **Insecure Direct Object Reference (IDOR)**.

**Fix: a scoped query.** Put the **owner in the query**, so another user's row is never found:
```java
orders.findById(orderId)                                // ❌ any order
orders.findByIdAndCustomerUsername(orderId, username)   // ✔ only mine (username from Principal)
```
**Answer 404, not 403.** A 403 **confirms the row exists**, so by trying ids one by one an attacker could map every order. With a scoped query, someone else's row and a missing row **look the same**: 404.

## 7. Over-posting
Binding calls a setter for **every** request field that matches a property:
```
POST /register    username=mallory&password=hunter22&role=ADMIN   → setRole(ADMIN)!
```
- **Fix 1:** bind to a **form object** with only the allowed fields: `record RegistrationForm(@NotBlank String username, @NotBlank String password) {}`.
- **Fix 2:** **no setter** for what must not change. For example, `Product` has no `setId`, so a crafted `id` does nothing.

## 8. XSS, again, and CSP
- **First** escape the output (`th:text`). **Second**, limit the damage: `HttpOnly` stops a script **reading** the cookie, but the script can still **act as the user** inside the page.
- **Content Security Policy:** a **response header** saying where scripts may come from. With `default-src 'self'`, an injected inline `<script>` doesn't run.
  - The **browser** enforces it.
  - It's a **backstop, not a fix**: escaping still comes first.
  - `'unsafe-inline'` undoes most of the protection.

## 9. Testing security with MockMvc
```java
private static final RequestPostProcessor ADMIN = user("admin").roles("ADMIN");
var newTicket = post("/admin/products/new/ticket").with(ADMIN).param("price", "5.00");
mvc.perform(newTicket).andExpect(status().isForbidden());                 // no token → 403
mvc.perform(newTicket.with(csrf())).andExpect(redirectedUrl("/products")); // same request + token → OK
```
| Tool | Does |
|---|---|
| `.with(user("bob").roles("USER"))` | act as a logged-in user, **no password** |
| `@WithMockUser` | the same, for a test that calls a **service** directly |
| `.with(csrf())` | include a valid token |
| `status().isForbidden()`, `isNotFound()`, `redirectedUrl(...)` | check the result |

**What the tests can't show:** MockMvc has **no browser**, so there's no `SameSite`, no same-origin policy and no JavaScript. The tests prove **the server refuses**; the browser part needs a real browser. That's why each lab exercise starts with "see it".

> [!warning] 🎯 Exam traps
> - "403 after login means authentication failed" → **False**: that's **authorization**.
> - "Passwords are encrypted so the admin can recover them" → **False**: they're hashed.
> - "BCrypt is used because it's fast" → **False**: it's deliberately **slow**.
> - "`localhost:9000` is a different site from `localhost:8080`" → **False**: the port doesn't count.
> - "SameSite alone is enough, so drop the token" → **False**: defence in depth.
> - "Spring checks the CSRF token on GET" → **False**: never on GET.
> - "`HttpOnly` stops CSRF" → **False**: it limits **XSS** cookie theft.
> - "`sec:authorize` blocks the URL" → **False**: it only hides the link.
> - "`@PreAuthorize("#username == authentication.name")` stops Bob from deleting Alice's item" → **False**: the scoped query does.
> - "Spring sorts URL rules by specificity" → **False**: first match wins, and `anyRequest` goes last.
> - "Changing a user's role takes effect immediately" → **False**: the session is a snapshot, so you need `endSessions`.

> [!check] Memorize
> - Authentication = who (→ /login); authorization = what (→ 403).
> - BCrypt: a **slow, salted hash**.
> - The cookie holds only a **random id**; the session lives on the **server** (`SPRING_SESSION`); session = snapshot → `endSessions`.
> - CSRF = **token** (`th:action`) + **SameSite=Lax** + **no changes on GET**. The cookie proves the browser; the token proves our page.
> - Site = scheme + domain (no port).
> - Layers: **URL rules** (top to bottom, first match, `anyRequest` last) + **`@PreAuthorize`** + **scoped queries** (→ **404**, not 403).
> - Over-posting → a form object or no setter.
> - XSS → `th:text` first, CSP as a backstop, `HttpOnly` to protect the cookie.
> - MockMvc: `user(...)`, `csrf()`; no browser.
