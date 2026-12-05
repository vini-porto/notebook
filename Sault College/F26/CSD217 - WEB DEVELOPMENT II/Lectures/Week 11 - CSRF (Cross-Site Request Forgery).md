# What this lecture is about

This lecture is about three common attacks on web apps and how to defend against them. The slides start with **[[CSRF]]** (Cross-Site Request Forgery), which takes up most of the time, and then move on to **[[XSS]]** (Cross-Site Scripting) and **[[SQL Injection]]**. Each attack gets a short definition, some vulnerable [[Express]] code, and the code that fixes it.

It builds on [[Week 10 - What is Authentication]]: CSRF only works because the browser sends [[Cookies|session cookies]] automatically, and XSS is the reason the previous lecture warned against keeping tokens in `localStorage`.

```mermaid
mindmap
  root((Web Security))
    CSRF
      Forces actions
      Abuses session cookies
      Anti-CSRF tokens
      SameSite cookies
      Confirmation prompts
    XSS
      Injects scripts
      Reflected
      Stored
      DOM-based
      Escape output
    SQL Injection
      Manipulates queries
      Parameterized queries
      ORMs
      Least privilege
```

# CSRF (Cross-Site Request Forgery)

> [!note] Definition
> **[[CSRF|Cross-Site Request Forgery]]** is an attack that forces a user to execute unwanted actions on a web application in which they are **authenticated** (already logged in).

## How does it work?

CSRF exploits the **trust a web application has in an authenticated user**. Once you log in, the site trusts every request that arrives with your session cookie. The attacker never steals your password or your cookie. They trick your browser into sending a malicious request for them, and your browser attaches the cookie on its own.

> [!important] The core problem
> The server can see *which browser session* sent a request. It cannot tell whether the *person* actually meant to send it.

## The attack step by step

The slides tell the story of Alicia and her bank in five steps.

### Step 1: Alicia logs in

- Alicia logs into her banking site with valid credentials.
- The bank issues a **session cookie**.
- Her browser keeps the session active for future requests.

### Step 2: The attacker lures her to a malicious page

- The attacker posts a link on a forum, disguised as harmless content.
- Alicia clicks it while she is **still logged into her bank**.
- Her browser loads the attacker-controlled page.

### Step 3: The hidden request

- The malicious page contains a **hidden element** that makes the browser send a request to the bank.
- The browser **automatically includes** the bank's session cookie.
- The bank receives a request that looks legitimate.

### Step 4: The bank processes it

- The bank trusts the request because it has a valid session cookie.
- The bank executes the unauthorized action.
- No confirmation is required, because the bank assumes the user initiated it.

### Step 5: The realization

- Alicia only sees the result later, for example an unauthorized transfer.
- She had no sign that anything happened at the time.
- The attack worked because the bank trusted the **browser's session**, not the **user's intent**.

```mermaid
sequenceDiagram
    participant U as Alicia
    participant B as Browser
    participant A as Attacker site
    participant K as Bank
    U->>K: Login with valid credentials
    K-->>B: Session cookie issued
    A->>U: Posts enticing link on forum
    U->>A: Clicks link, loads attacker page
    A->>B: Hidden request element loads
    B->>K: Request sent WITH session cookie
    Note right of K: Request appears valid<br/>Processes action as user
    U->>K: Later checks account
    K-->>U: Shows unexpected transfer
```

The slides also show the same attack as one compact "end to end" diagram: the user has an authenticated session in the browser, the attacker sends a malicious link, the user's browser sends an unintended request to the server, and the server executes the action the attacker wanted.

```mermaid
sequenceDiagram
    participant U as User
    participant B as Browser
    participant A as Attacker
    participant S as Server
    U->>B: Authenticated session
    A->>U: Malicious link
    U->>S: Unintended request
    S-->>A: Action executed
```

## CSRF example: a GET request that moves money

If a banking site processes a **GET** request for a money transfer, the attacker doesn't even need a form. An image tag is enough:

```html
<img src="https://bank.example/transfer?amount=1000&to=attacker" />
```

When the attacker's page loads, the browser tries to download the "image". To do that it sends a `GET` request to `bank.example`, with Alicia's bank cookie attached. The image never shows up, but the transfer goes through. This is the "hidden element" from Step 3.

## Vulnerable code

```js
// Express.js route
app.get('/transfer', (req, res) => {
  processTransfer(req.query.amount, req.query.to);
});
```

This route changes data (it moves money) inside a `GET` handler, reading the values from the query string (`req.query`). Any page on the internet can trigger it with an `<img>`, a link, or a redirect.

> [!warning] Rule from the slides
> Never, ever, ***ever*** make changes or take actions from a `GET` request.
>
> `GET` is for *reading* data. Anything that creates, updates, deletes, or transfers should use `POST`, `PUT`, `PATCH`, or `DELETE` (see [[HTTP Methods]] and [[REST]]). Switching to `POST` alone doesn't fully stop CSRF, because an attacker can still build a hidden form that auto-submits. You still need the defenses below.

## Prevention overview

The slides list three defenses:

| Defense | Idea |
|---|---|
| **Anti-CSRF tokens** | The server requires a secret random value with each request. The attacker's page can't know it. |
| **[[SameSite]] cookies** | The browser doesn't attach the session cookie to requests that start on another site. (Covered in [[Week 10 - What is Authentication]].) |
| **Confirmation prompts** | Sensitive actions ask the user to confirm (for example, re-entering a password), so a silent forged request isn't enough. |

## Token-based defense

A **[[CSRF Token]]** is a random value the server generates and gives to its own pages. Every state-changing request must send it back. The bank's real page knows the token. The attacker's page doesn't, and because of the [[Same-Origin Policy]] it can't read the bank's pages to find it. A forged request arrives without the right token, and the server rejects it.

In a classic HTML form, the token goes in a hidden input:

```html
<input type="hidden" name="csrf_token" value="{token}" />
```

The server fills in `{token}` when it renders the page. The slides say you can send the token **as a body parameter** (like the hidden input above) **or as a header**.

### Sending the token from JavaScript

With `fetch`, the slides do it in two parts. First, ask the server for a token:

```js
async fetchToken() {
  try {
    const response = await fetch('/api/csrf-token', {
      method: 'GET',
      credentials: 'include'   // important for cookie-based tokens
    });

    const data = await response.json();
    return csrfToken = data.token;
  } catch (err) {
    console.error('Failed to fetch CSRF token:', err);
    return '';
  }
}
```

- `GET /api/csrf-token` is fine as a `GET` because it only *reads* a token. It doesn't change anything.
- `credentials: 'include'` makes the browser send cookies with the request, so the server can link the token to *your* session.
- If anything fails, it logs the error and returns an empty string.

Then send the token in a custom header with the protected request:

```js
let csrfToken = await fetchToken();
const response = await fetch('/api/protected-action', {
  method: 'POST',
  credentials: 'include',
  headers: {
    'Content-Type': 'application/json',
    'X-CSRF-Token': csrfToken   // backend-defined header name
  },
  body: JSON.stringify({ action: 'do_something_important' })
});
```

- The action uses `POST`, following the "no actions on GET" rule.
- `X-CSRF-Token` is just a name. The backend decides which header it reads.
- The cookie proves *which session* is making the request, and the token proves the request came from *your own page*. The server needs both.

```mermaid
sequenceDiagram
    participant P as Your page
    participant S as Server
    participant E as Evil page
    P->>S: GET /api/csrf-token (cookie)
    S-->>P: { token: "a8f3..." }
    P->>S: POST /api/protected-action<br/>cookie + X-CSRF-Token
    Note right of S: Token matches session
    S-->>P: 200 OK
    E->>S: POST /api/protected-action<br/>cookie, no token
    Note right of S: Token missing
    S-->>E: 403 Forbidden
```

> [!tip] Small detail in the slide code
> `fetchToken()` is written as a method (it would sit inside a class or object), and it both assigns to `csrfToken` and returns the value. Returning `data.token` is enough, since the caller already does `let csrfToken = await fetchToken();`.

> [!note] OWASP reference
> The slides point to [OWASP's CSRF page](https://owasp.org/www-community/attacks/csrf). The full prevention guide is the [OWASP CSRF Prevention Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Cross-Site_Request_Forgery_Prevention_Cheat_Sheet.html).

# XSS (Cross-Site Scripting)

> [!note] Definition
> **[[XSS|Cross-Site Scripting]]** lets attackers **inject malicious scripts** into webpages viewed by other users.

If an attacker gets their JavaScript to run on your site, it runs with your site's permissions. It can read the page, read `localStorage`, and send requests as the user.

The slides name three types:

| Type | Where the malicious input lives |
|---|---|
| **Reflected XSS** | In the request (URL or form). The server immediately "reflects" it back in the response. |
| **Stored XSS** | In the database. It is saved once and shown to every user who views it. |
| **DOM-based XSS** | Only in the browser. Client-side JavaScript puts it into the page. |

```mermaid
flowchart TD
    I[Untrusted user input] --> R{Where does it go?}
    R -->|Straight back in the response| RX[Reflected XSS]
    R -->|Saved, shown to others later| SX[Stored XSS]
    R -->|Into the DOM by client JS| DX[DOM-based XSS]
    RX --> F[Fix: escape before output]
    SX --> F
    DX --> F2[Fix: never use innerHTML with input]
```

## Reflected XSS

> [!note] Definition
> **Reflected XSS** happens when user input is immediately returned in a response **without proper output encoding**.

The pattern:

1. The application reads a GET/POST parameter.
2. It injects it directly into the HTML output.
3. It sends that HTML back to the browser.

```js
const express = require("express");
const app = express();

app.get("/search", (req, res) => {
  const query = req.query.q; // never trust stuff sent by the user
  res.send(`
    <html>
      <body>
        <h1>Search results for: ${query}</h1>
      </body>
    </html>
  `);
});
```

> [!example] The attack
> The attacker sends the victim a link like:
> ```
> /search?q=<script>alert('hacked')</script>
> ```
> The server puts `q` straight into the `<h1>`, so the browser receives a real `<script>` tag and runs it. A real attacker would send the user's data to their own server instead of showing an alert.

### Escaping data: the fix

```js
const express = require("express");
const escape = require("escape-html");
const app = express();

app.get("/search", (req, res) => {
  const query = escape(req.query.q);
  res.send(`
    <html>
      <body>
        <h1>Search results for: ${query}</h1>
      </body>
    </html>
  `);
});
```

The [`escape-html`](https://www.npmjs.com/package/escape-html) package converts the characters that have a special meaning in HTML into safe **[[HTML Entities]]**:

| Character | Becomes |
|---|---|
| `<` | `&lt;` |
| `>` | `&gt;` |
| `"` | `&quot;` |
| `'` | `&#39;` |
| `&` | `&amp;` |

So `<script>` becomes `&lt;script&gt;`. The browser *displays* the text `<script>` on the page instead of running it.

## Stored XSS

> [!note] Definition
> **Stored XSS** happens when an attacker's input is **saved to a database** and later displayed to other users without being sanitized, either on save or on render.

This one is more dangerous than reflected XSS. The attacker doesn't need to trick anyone into clicking a link: every person who opens the page runs the script.

```js
const express = require("express");
const app = express();
app.use(express.urlencoded({ extended: true }));

let comments = []; // pretend this is a database

app.post("/comment", (req, res) => {
  comments.push({ text: req.body.text }); // stored unsanitized
  res.redirect("/comments");
});

app.get("/comments", (req, res) => {
  const rendered = comments.map(c => `<li>${c.text}</li>`).join("");
  res.send(`
    <html>
      <body>
        <ul>${rendered}</ul>
      </body>
    </html>
  `);
});
```

- `express.urlencoded(...)` lets Express read form data into `req.body`.
- `POST /comment` saves whatever text was sent, as is.
- `GET /comments` builds an `<li>` for every comment and drops the raw text into the HTML.

If someone posts `<script>...</script>` as a comment, it gets saved, and from then on it runs for **every visitor** of `/comments`.

### How to fix stored XSS

```js
const escape = require("escape-html");

app.get("/comments", (req, res) => {
  const rendered = comments.map(c => `<li>${escape(c.text)}</li>`).join("");
  res.send(`
    <html>
      <body>
        <ul>${rendered}</ul>
      </body>
    </html>
  `);
});
```

The only change is `escape(c.text)` when rendering each comment.

> [!important] Rule from the slides
> Clean it before you store it, or before you render it: **any** user-provided input.

## DOM-based XSS

Here the server never sees the malicious data. The page's own JavaScript reads something from the URL and writes it into the page:

```html
<!DOCTYPE html>
<html>
<body>
  <div id="output"></div>
  <script>
    const input = location.hash.substring(1); // users could make up this url
    // adding anything they want to, including script tags
    document.getElementById("output").innerHTML = input; // and this is real bad
  </script>
</body>
</html>
```

- `location.hash` is the part of the URL after `#`. `.substring(1)` removes the `#` itself.
- Anyone can write a URL with any hash, so `input` is completely attacker controlled.
- `innerHTML` **parses the string as HTML**, so any tags inside it become real elements on the page.

> [!example] The attack
> ```
> page.html#<img src=x onerror="alert(document.cookie)">
> ```
> The broken image fires `onerror`, and the attacker's code runs.

> [!tip] Fixing DOM XSS
> Use `textContent` instead of `innerHTML` when you only want to show text. `textContent` never parses HTML, so `<img ...>` is displayed as plain characters. This is the same idea as escaping, and it's why [[lit-html]] bindings escape data by default (see [[Week 8 - Reactive Programming with Lit HTML and React]]).
> ```js
> document.getElementById("output").textContent = input;
> ```

> [!note] OWASP link
> [OWASP: Cross Site Scripting (XSS)](https://owasp.org/www-community/attacks/xss)

# SQL Injection

> [!note] Definition
> **[[SQL Injection]]** happens when attacker-controlled input **modifies database queries**.

The slides illustrate it with the famous **xkcd "Exploits of a Mom"** comic. A school calls a mother because their computer system broke. She explains that she named her son `Robert'); DROP TABLE Students;--`, also known as "Little Bobby Tables". The school has lost all its student records, and she says she hopes they've learned to **sanitize their database inputs**. The name closes the real SQL statement early, adds a second command that deletes the `Students` table, and `--` turns the rest of the original query into a comment.

## Risks

- **Data theft** (reading data you shouldn't, like every user's record)
- **Modification or loss of data** (changing or deleting rows or whole tables)
- **[[Privilege Escalation]]** (for example, logging in as an admin)
- **Full system compromise**

## Vulnerable SQL: building queries with strings

```js
const query = `SELECT * FROM users WHERE name = '${ username }'`;
```

The user's text is pasted directly inside the SQL. The database can't tell which part was written by the developer and which part came from the user.

### Example payload

```js
await fetch('/login', {
  method: 'POST',
  headers: {
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    username: "' OR 1 = 1; --"
  })
});
```

Put that username into the template and the query becomes:

```sql
SELECT * FROM users WHERE name = '' OR 1 = 1; --'
```

| Piece | Effect |
|---|---|
| `'` | Closes the string the developer opened |
| `OR 1 = 1` | Always true, so **every row** matches |
| `;` | Ends the statement |
| `--` | Starts a SQL comment, so the leftover `'` is ignored |

The login query now returns all users, and the attacker may be logged in as the first one (often the admin).

## Vulnerable code: string concatenation

```js
const query = "SELECT * FROM accounts WHERE id = " + req.query.id;
```

Same problem, written with `+`. A request like `/accounts?id=1 OR 1=1` returns every account. Since there are no quotes here, the attacker doesn't even need to close a string first.

```mermaid
flowchart LR
    U[User input] --> C{How is it added to SQL?}
    C -->|String concatenation| V[Input becomes SQL code]
    V --> X([Attacker controls the query])
    C -->|Parameter placeholder| P[Input stays data]
    P --> S([Query does what the developer wrote])
```

## Safe example: parameterized queries

```js
const stmt = db.prepare('SELECT * FROM accounts WHERE id = ?');
stmt.run(req.query.id);
```

A **[[Parameterized Query|parameterized query]]** (also called a prepared statement) sends the SQL and the values **separately**. The `?` is a placeholder. The database compiles the query first and only then plugs in the value, treating it strictly as **data**. If someone sends `1 OR 1=1`, the database looks for an account whose id is literally the string `"1 OR 1=1"`, finds nothing, and that's the end of it.

## Fixing the earlier example with the `postgres` library

```js
import postgres from 'postgres';

const sql = postgres({ /* options */ });

async function getUser(username) {
  const users = await sql`
    SELECT * FROM users WHERE name = ${ username }
  `;
  console.log(users);
}

getUser();
```

This looks like the vulnerable template string, but there's one difference: the `sql` before the backtick. That makes it a **[[Tagged Template Literals|tagged template]]**. The `postgres` library receives the SQL pieces and the `${username}` values separately and turns them into a parameterized query for you. Every `${...}` is sent as a parameter and never pasted into the SQL text.

> [!warning] Easy to confuse
> `` `SELECT ... '${username}'` `` (plain template string) is **vulnerable**.
> `` sql`SELECT ... ${username}` `` (tagged with `sql`) is **safe**.
> The `sql` tag is what makes the difference. Also notice the safe version has no quotes around `${username}`; the library handles that.

(The slide calls `getUser()` with no argument, so `username` would be `undefined`. In real code you would pass the name in.)

## Or use an ORM

```js
Account.findOne({ where: { id: req.query.id } });
```

An **[[ORM]]** (Object-Relational Mapper), such as **[[Prisma]]**, lets you query the database with JavaScript objects instead of writing SQL. The ORM builds parameterized queries behind the scenes, so user input is treated as data.

> [!note]
> The slide says "like Prisma", but this exact `Account.findOne({ where: ... })` syntax is closer to Sequelize. In Prisma the same query would be `prisma.account.findUnique({ where: { id } })`. The idea is the same in both.

## Prevention

The slides sum up SQL injection defense in three points:

- **Use parameterized queries** (prepared statements, tagged templates, or an ORM).
- **Escape inputs.**
- **Enforce [[Principle of Least Privilege|least privilege]]**: the database user your app connects with should only have the permissions it needs. If the app never drops tables, its database account shouldn't be able to, so even a successful injection does less damage.

> [!note] OWASP
> [OWASP: SQL Injection](https://owasp.org/www-community/attacks/SQL_Injection)

# Combined defense strategy

No single fix covers everything. The slides recommend **layered defenses** (also called [[Defense in Depth]]):

| Layer | Helps against |
|---|---|
| **Input validation** (check the type, length and format of what comes in, e.g. with [[Joi]]) | SQL injection, XSS |
| **Sanitization / escaping** (make data safe before it goes into HTML or SQL) | XSS, SQL injection |
| **Session protection** (CSRF tokens, `SameSite`, `HttpOnly`, `Secure` cookies) | CSRF, cookie theft through XSS |
| **Secure coding frameworks** (ORMs, `sql` tags, lit-html auto-escaping) | All three, by making the safe way the default |

# Putting it all together

| Attack | What it does | Main defense |
|---|---|---|
| **CSRF** | **Forces actions** using the victim's logged-in session | Anti-CSRF tokens, SameSite cookies, confirmation prompts, no actions on `GET` |
| **XSS** | **Injects scripts** into pages other users view | Escape output, avoid `innerHTML` with user input |
| **SQL Injection** | **Manipulates queries** sent to the database | Parameterized queries / ORMs, least privilege |

> [!important]
> Understanding these attacks is critical for secure application development. All three come from the same mistake: **trusting something you shouldn't**. CSRF trusts the cookie, XSS trusts input shown as HTML, and SQL injection trusts input pasted into a query.

> [!warning] Common mix-up: CSRF vs XSS
> In **CSRF**, the attacker's code runs on **their own site** and can't read your site. It only *sends* requests blindly.
> In **XSS**, the attacker's code runs **on your site**, so it can read the page and do anything the user can. A site with an XSS hole can be used to get around CSRF tokens too, because the script can read the token from the page.

# Exercises

### Exercise 1 (Direct application): Spot the CSRF problem

A social network has this route:

```js
app.get('/delete-account', (req, res) => {
  deleteUser(req.session.userId);
  res.send('Account deleted');
});
```

Write one line of HTML an attacker could put on their own site to delete the account of any logged-in visitor, and explain why it works.

> [!success]- Answer key
> ```html
> <img src="https://social.example/delete-account" />
> ```
> When the victim's browser loads the attacker's page, it tries to fetch the "image" by sending a `GET` to `/delete-account`. The browser attaches the victim's session cookie automatically, so `req.session.userId` is the victim's id and the server deletes the account. The route breaks the lecture's rule: never take actions on a `GET` request. The image just fails to load, so the victim notices nothing.

### Exercise 2 (Direct application): Escape the output

Fix this route so it isn't vulnerable to reflected XSS, and say what the browser shows when someone visits `/hello?name=<b>Sam</b>` after your fix.

```js
app.get('/hello', (req, res) => {
  res.send(`<p>Hello, ${req.query.name}!</p>`);
});
```

> [!success]- Answer key
> ```js
> const escape = require('escape-html');
>
> app.get('/hello', (req, res) => {
>   res.send(`<p>Hello, ${escape(req.query.name)}!</p>`);
> });
> ```
> `escape` turns `<b>Sam</b>` into `&lt;b&gt;Sam&lt;/b&gt;`. The browser shows the literal text `Hello, <b>Sam</b>!` instead of a bold "Sam". If the name had been a `<script>` tag, it would also appear as text and never run.

### Exercise 3 (Direct application): Parameterize the query

Rewrite this line using a prepared statement like in the slides:

```js
const query = "SELECT * FROM products WHERE category = '" + req.query.cat + "'";
```

> [!success]- Answer key
> ```js
> const stmt = db.prepare('SELECT * FROM products WHERE category = ?');
> stmt.run(req.query.cat);
> ```
> The `?` is a placeholder, and the value is sent separately. Notice there are no quotes around `?`: the database knows it's a value, so quoting is handled for you. An input like `' OR 1=1 --` is now searched as a literal category name and matches nothing.

### Exercise 4 (Applied variation): Trace the injection

The login query is built like this:

```js
const query = `SELECT * FROM users WHERE name = '${username}' AND password = '${password}'`;
```

An attacker types `admin' --` as the username and `anything` as the password. Write the final SQL string and explain what happens.

> [!success]- Answer key
> ```sql
> SELECT * FROM users WHERE name = 'admin' --' AND password = 'anything'
> ```
> The `'` after `admin` closes the name string. `--` comments out the rest of the line, including the password check. The query becomes "find the user called admin", so the attacker logs in as admin without knowing the password. That is the **privilege escalation** risk from the slides. A parameterized query or the `sql` tagged template would treat `admin' --` as a strange but harmless username.

### Exercise 5 (Applied variation): Protect a form with a CSRF token

The bank changes `/transfer` to `POST`. An attacker's page now contains:

```html
<form action="https://bank.example/transfer" method="POST" id="f">
  <input type="hidden" name="amount" value="1000">
  <input type="hidden" name="to" value="attacker">
</form>
<script>document.getElementById('f').submit();</script>
```

(a) Does switching to `POST` stop this attack? (b) Which defense from the slides stops it, and why can't the attacker get around it?

> [!success]- Answer key
> (a) No. The hidden form submits itself as soon as the page loads, and the browser still attaches the bank cookie. `POST` stops the `<img>` trick but not this one.
>
> (b) An **anti-CSRF token**. The bank's real form includes `<input type="hidden" name="csrf_token" value="{token}" />`, and the server rejects any transfer without the correct token. The attacker can't put the right value in their form, because the token is random, tied to Alicia's session, and only appears on the bank's own pages, which the attacker's site can't read. A `SameSite=Strict` or `Lax` session cookie would also block it, because the browser wouldn't send the cookie with a cross-site `POST`.

### Exercise 6 (Applied variation): Stored or reflected?

Classify each case as reflected, stored or DOM-based XSS, and name the fix.

1. A forum saves posts and shows them on the home page without escaping.
2. A page runs `document.querySelector('#msg').innerHTML = new URLSearchParams(location.search).get('msg');`
3. An error page shows `Unknown page: ${req.path}` straight from the server.

> [!success]- Answer key
> 1. **Stored XSS.** The input is saved and shown to other users later. Fix: escape on render (`escape(post.text)`) or clean it before saving.
> 2. **DOM-based XSS.** Client-side JavaScript takes part of the URL and puts it in the DOM with `innerHTML`. The server never sees it in the HTML. Fix: use `textContent` instead.
> 3. **Reflected XSS.** The server echoes part of the request straight back in its response. Fix: `escape(req.path)`.

### Exercise 7 (Challenge): Review a whole route

Find every security problem in this route. For each one, name the attack and give the fix.

```js
app.get('/rename', (req, res) => {
  const name = req.query.name;
  db.run("UPDATE users SET name = '" + name + "' WHERE id = " + req.session.userId);
  res.send(`<p>Your new name is ${name}</p>`);
});
```

> [!success]- Answer key
> 1. **CSRF.** The route changes data on a `GET`, so `<img src="/rename?name=hacked">` on any site renames the logged-in victim. Fix: make it `POST` and require a CSRF token (plus `SameSite` cookies).
> 2. **SQL injection.** `name` is concatenated into the SQL. A name like `x', role = 'admin` would also change the user's role. Fix: `db.prepare("UPDATE users SET name = ? WHERE id = ?").run(name, req.session.userId)`.
> 3. **Reflected XSS.** `name` goes into HTML without escaping. Fix: `escape(name)`. Because the name is also saved, unescaped output anywhere else the name is shown would be **stored XSS** too, so escape it everywhere it's rendered.
>
> A single short route can have all three bugs at once, which is why the slides recommend layered defenses.

### Exercise 8 (Challenge): Least privilege in practice

Your Express app only reads and inserts rows in the `orders` and `products` tables. An attacker finds an SQL injection bug and sends `1; DROP TABLE orders; --`. Explain how the "enforce least privilege" rule changes the outcome, even though the bug is still there.

> [!success]- Answer key
> If the app connects to the database with an account that only has `SELECT` and `INSERT` on `orders` and `products`, the database refuses the `DROP TABLE` command, because that user has no permission to drop tables. The injection still exists and should still be fixed with a parameterized query, but the damage is limited. Without least privilege (for example, connecting as the database admin), the same bug could delete tables or read every other table, which is the "full system compromise" risk from the slides. Least privilege is one layer of the combined defense strategy, and its job is to limit what a successful attack can do.

# External resources

- [OWASP: Cross Site Request Forgery (CSRF)](https://owasp.org/www-community/attacks/csrf)
- [OWASP: CSRF Prevention Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Cross-Site_Request_Forgery_Prevention_Cheat_Sheet.html)
- [OWASP: Cross Site Scripting (XSS)](https://owasp.org/www-community/attacks/xss)
- [OWASP: SQL Injection](https://owasp.org/www-community/attacks/SQL_Injection)
- [MDN: Cross-site request forgery (CSRF)](https://developer.mozilla.org/en-US/docs/Web/Security/Attacks/CSRF)
- [MDN: Cross-site scripting (XSS)](https://developer.mozilla.org/en-US/docs/Web/Security/Attacks/XSS)
- [MDN: SQL injection](https://developer.mozilla.org/en-US/docs/Glossary/SQL_Injection)
- [MDN: `Element.innerHTML` security considerations](https://developer.mozilla.org/en-US/docs/Web/API/Element/innerHTML#security_considerations)
- [MDN: `Node.textContent`](https://developer.mozilla.org/en-US/docs/Web/API/Node/textContent)
- [MDN: Tagged templates](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Template_literals#tagged_templates)
- [W3Schools: SQL Injection](https://www.w3schools.com/sql/sql_injection.asp)
- [GeeksforGeeks: What is Cross-Site Request Forgery (CSRF)?](https://www.geeksforgeeks.org/what-is-cross-site-request-forgery-csrf/)
- [npm: escape-html](https://www.npmjs.com/package/escape-html)
- [xkcd 327: Exploits of a Mom](https://xkcd.com/327/)

# Tags

#webdevelopment #backend #frontend #security #websecurity #csrf #xss #sqlinjection #express #nodejs #javascript #owasp
