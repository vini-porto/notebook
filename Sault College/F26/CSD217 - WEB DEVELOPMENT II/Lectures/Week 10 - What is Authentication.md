# What this lecture is about

Almost every real web app has to answer two questions about the person making a request: who are you, and what are you allowed to do? The first one is **[[Authentication]]**, the second is **[[Authorization]]**. This lecture covers both, then shows how an [[Express]] server and a [[lit-html]] frontend handle logins, passwords, [[Cookies]], [[JWT]]s, refresh tokens and password resets. It ends with the two attacks you have to keep in mind while doing all this: [[CSRF]] and [[XSS]].

```mermaid
mindmap
  root((Auth))
    Authentication
      Who are you?
      Identity Providers
      bcrypt password hashing
    Authorization
      What can you do?
      Roles
      Scopes
    After login
      Session cookies
      JWTs
      Refresh tokens
    Security
      Cookie flags
      CSRF
      XSS
      Password reset
      Auditing and revocation
```

# Authentication

> [!note] Definition
> **[[Authentication]]** is the process of proving identity. It answers the question *"Who are you?"*. The result is usually a **credential**, such as a session token or a [[JWT]].

The slides show the classic session-based login as a diagram between a browser (laptop) and a server:

1. The browser sends the username and password (`GET /login.html HTTP/2` in the slide).
2. The server verifies the credentials and creates a **session**.
3. The server answers with `SET COOKIE`, containing a session ID such as `123XYZ`.
4. The browser saves the cookie and adds it to every later request.
5. The browser asks for `GET /profile.html`, sending the session ID along.
6. The server looks the session ID up in its **session store** and, if it is valid, returns `profile.html`.

```mermaid
sequenceDiagram
    participant B as Browser
    participant S as Server
    B->>S: Username + Password
    Note right of S: Verify credentials<br/>Create session
    S-->>B: Set-Cookie: session=123XYZ
    Note left of B: Save cookie<br/>Send it on later requests
    B->>S: GET /profile.html (cookie 123XYZ)
    Note right of S: Look up 123XYZ<br/>in session store
    S-->>B: profile.html
```

# Authorization

> [!note] Definition
> **[[Authorization]]** decides what an authenticated user is allowed to do. It answers *"What can you do?"*. Rules are defined per resource or per action, often using **roles** or **scopes**.

## Authentication vs authorization

| Authentication | Authorization |
|---|---|
| Verifies a user's identity before giving them permission to access a system, account, or file. | Verifies a user's *access level* to a system, account, or file. |
| Its main purpose is to confirm ("authenticate") who the user is. It also keeps out suspicious or malicious users, because their identities can't be verified. | Makes sure only authorized users reach the assets they need, and only to the extent the system allows. |
| Most mechanisms check the user's credentials before access: username and password, security questions, or a one-time pin (**[[OTP]]**) sent to their phone. | Systems can use several strategies, such as **[[RBAC]]** (Role-Based Access Control) and **[[ABAC]]** (Attribute-Based Access Control). |
| Credential-based authentication compares what the user typed with a database record. If they match exactly, the user gets in. | |

> [!important] Order matters
> Authentication always comes first. The server can't decide what you may do until it knows who you are.

> [!example] Everyday analogy
> At an airport, showing your passport is authentication. Your boarding pass deciding which plane (and which seat) you can board is authorization.

## Typical flows

The slides describe both flows as a chain of steps.

**Authentication flow:** user submits credentials, server verifies them, server issues a token, client stores the token, and every later request carries that token.

**Authorization flow:** the token contains claims or role information, the server extracts the claims, checks them against the rule for the resource, and then allows or denies the request.

```mermaid
flowchart LR
    subgraph Authentication
    A1[User submits credentials] --> A2[Server verifies]
    A2 --> A3[Server issues token]
    A3 --> A4[Client stores token]
    A4 --> A5[Later requests carry token]
    end
    subgraph Authorization
    B1[Server extracts claims] --> B2{Claim matches rule?}
    B2 -->|Yes| B3([Allow])
    B2 -->|No| B4([Deny])
    end
    A5 --> B1
```

# Identity Providers (IDPs)

> [!note] Definition
> An **[[Identity Provider]]** (IDP) is a service that authenticates users and issues tokens. Common IDPs are Google, GitHub, Auth0 and Azure AD.

When you click "Sign in with Google", your app hands the hard part (checking passwords, storing them safely) to Google. The slides put it as "they delegate the heavy lifting of credential verification."

## Using Google OAuth 2.0 with Express

This example uses **[[Passport.js]]** with the `passport-google-oauth20` strategy to log users in through Google using [[OAuth 2.0]].

```js
const express = require('express');
const passport = require('passport');
const GoogleStrategy = require('passport-google-oauth20').Strategy;

passport.use(new GoogleStrategy({
    clientID: 'GOOGLE_CLIENT_ID',
    clientSecret: 'GOOGLE_CLIENT_SECRET',
    callbackURL: '/auth/google/callback'
  },
  function(accessToken, refreshToken, profile, cb) {
    // Find or create user in in-memory store
    const user = { id: profile.id, name: profile.displayName };
    users.set(user.id, user);
    return cb(null, user);
  }
));

passport.serializeUser((user, cb) => cb(null, user.id));
passport.deserializeUser((id, cb) => cb(null, users.get(id)));

const app = express();
app.use(passport.initialize());
app.use(passport.session());

app.get('/auth/google',
  passport.authenticate('google', { scope: ['profile'] })
);

app.get('/auth/google/callback',
  passport.authenticate('google', { failureRedirect: '/' }),
  (req, res) => res.redirect('/dashboard')
);
```

What each part does:

| Piece | Job |
|---|---|
| `clientID`, `clientSecret` | Identify your app to Google. You get them when you register the app with Google. |
| `callbackURL` | Where Google sends the user back after they log in. |
| Verify function `(accessToken, refreshToken, profile, cb)` | Runs after Google confirms the user. Here it builds a user object from `profile` and saves it in an in-memory `users` Map. |
| `serializeUser` | Decides what goes into the session. Only `user.id` is stored. |
| `deserializeUser` | On each request, turns the stored id back into the full user object. |
| `passport.initialize()` / `passport.session()` | Middleware that switches Passport on and connects it to sessions. |
| `GET /auth/google` | Sends the user to Google's login page, asking for the `profile` **scope**. |
| `GET /auth/google/callback` | Google returns here. On failure the user goes to `/`, on success to `/dashboard`. |

> [!warning] Secrets in code
> `'GOOGLE_CLIENT_ID'` and `'GOOGLE_CLIENT_SECRET'` are placeholders. In a real project, read them from environment variables (`process.env`) and never commit them to [[Git]].

# Storing passwords

The slide's first advice on storing passwords yourself is "DON'T. Just... don't." Use an IDP that can do all of this for you. But if you must, follow these rules:

| Do | Don't |
|---|---|
| Use a slow hashing function such as **[[bcrypt]]** | Store plain text passwords |
| Generate a unique **[[Salt]]** per password | Use reversible encryption |
| Rotate salts if possible | Use a fixed salt that is hard to manage |
| Limit password attempts | Store the hash in URLs or logs |

> [!note] Key words
> - A ***[[Hashing|hash]]*** is a one-way transformation: you can turn a password into a hash, but you can't turn the hash back into the password. That's why reversible encryption is on the "Don't" list.
> - A ***salt*** is random data mixed into the password before hashing. Two users with the same password end up with different hashes.
> - A ***slow*** hash is deliberate. If each guess takes time, an attacker who steals the database can try far fewer passwords per second.

## Password hashing with bcrypt

```js
const bcrypt = require('bcrypt');
const saltRounds = 12;

async function registerUser(email, plainPassword) {
  const salt = await bcrypt.genSalt(saltRounds);
  const hash = await bcrypt.hash(plainPassword, salt);
  const user = { id: nextId++, email, passwordHash: hash };
  users.set(user.id, user);
  return user;
}

async function loginUser(email, plainPassword) {
  const user = [...users.values()].find(u => u.email === email);
  if (!user) throw new Error('User not found');
  const match = await bcrypt.compare(plainPassword, user.passwordHash);
  if (!match) throw new Error('Invalid credentials');
  return user;
}
```

- `saltRounds = 12` controls how slow the hash is. Each extra round doubles the work.
- `registerUser` creates a salt, hashes the password with it, and stores **only** `passwordHash`. The plain password is never saved.
- `loginUser` finds the user by email, then uses `bcrypt.compare` to hash the typed password the same way and compare it with the stored hash.

> [!tip] Why `compare` and not `===`?
> You can't hash the login password yourself and compare strings, because you'd need the same salt. bcrypt stores the salt inside the hash string, and `bcrypt.compare` reads it from there for you.

# After authentication: "Ticket please!"

Once the user has logged in, the server needs a way to recognize them on every later request. HTTP doesn't remember anything between requests, so the client has to bring proof each time.

## Session cookies

The slides compare a **[[Magic Cookie]]** to a **coat check**. You hand your coat to the attendant and they give you a ticket with a random number. The only way they know which coat is yours, and which one you are *authorized* to take, is by you showing the ticket. A session cookie is that ticket: a random ID that points to your session on the server.

## Setting cookies in Express

```js
app.get('/set-cookie', (req, res) => {
  res.cookie('myCookie', 'cookieValue');
  res.cookie('datas', JSON.stringify({
    foo: "bar",
    cats: "dags",
  }));
  res.send('Cookie "myCookie" and "data" set!');
});
```

`res.cookie(name, value)` adds a `Set-Cookie` header to the response. Cookie values are strings, so the object is turned into JSON first with `JSON.stringify`.

## Session cookies vs JWTs

- **Cookies** are stored by the browser and **sent automatically** with every request to that site.
- **[[JWT]]s** (JSON Web Tokens) are stored by the client (for example in `localStorage`) and sent **manually**, usually in the `Authorization` header.

Each option has pros and cons for security and scaling, which the rest of the lecture covers.

| | Session cookie | JWT |
|---|---|---|
| Stored by | Browser | Client code (header / localStorage / memory) |
| Sent | Automatically | Manually, in a header |
| Server keeps session data? | Yes, in a session store | No, the token carries the data (stateless) |
| Main risk | [[CSRF]] | [[XSS]] if stored in localStorage |

## Cookie security flags

| Flag | Purpose | What it does in the browser |
|---|---|---|
| `httpOnly` | Prevents JavaScript access (`document.cookie`) | Cookie is invisible to client-side scripts, protecting against XSS-based theft |
| `secure` | Forces [[HTTPS]] | Cookie is only sent over TLS, safe from network sniffing |
| `SameSite` | Controls cross-site request context | Limits CSRF by restricting how cookies are sent in third-party requests |

### httpOnly

- Adds the `HttpOnly` attribute to the `Set-Cookie` header.
- The browser blocks `document.cookie`, `XMLHttpRequest` and `fetch` (when `credentials: 'include'`) from **reading** the value.
- This stops XSS scripts from stealing session tokens or CSRF tokens.

> [!warning] httpOnly does not stop CSRF
> `httpOnly` only hides the cookie's **value** from JavaScript. The browser still sends the cookie automatically, so a forged request still carries it. You need `SameSite` or CSRF tokens for that.

### secure

- Adds the `Secure` flag to the cookie, so it is sent only over HTTPS connections.
- This prevents cookie theft through network eavesdropping or downgrade attacks.
- It is required for most production deployments (many [[CDN]]s reject unsecured cookies).

### SameSite

| Value | Behavior | Use case |
|---|---|---|
| `Strict` | Cookie sent only when the request comes from the same site (no cross-site requests). | Highest CSRF protection, but can break embedded third-party widgets. |
| `Lax` | Cookie sent on top-level navigations (like clicking a link) but not on sub-resource requests. | Balances security and usability (good for login redirects). |
| `None` | Cookie sent in all contexts. It really needs to be `Secure` too. | Needed for cross-origin APIs or social logins. |

## Setting an HttpOnly cookie in Express

```js
app.post('/login', async (req, res) => {
  const user = await loginUser(req.body.email, req.body.password);
  res.cookie('session', user.id, {
    httpOnly: true,
    secure: process.env.NODE_ENV === 'production',
    sameSite: 'strict'
  });
  res.json({ message: 'Logged in' });
});
```

`secure` is set only in production because local development usually runs on plain `http://localhost`, where a `Secure` cookie wouldn't be sent. The slides repeat this exact snippet later as the **security best practice**: always set `httpOnly`, `secure` and `sameSite` together.

> [!warning] About the cookie value
> This simplified example stores `user.id` as the session value. In the coat check analogy, the ticket should have a *random* number. A real app should store a long random session ID (and map it to the user on the server), because user IDs like `1`, `2`, `3` are easy to guess.

# Using JWT for stateless authentication

```js
const jwt = require('jsonwebtoken');
const secret = 'SUPER_SECRET';

app.post('/login', async (req, res) => {
  const user = await loginUser(req.body.email, req.body.password);
  const token = jwt.sign({ sub: user.id, role: 'user' }, secret, { expiresIn: '1h' });
  res.json({ token });
});

app.get('/profile', (req, res, next) => {
  const auth = req.headers.authorization;
  if (!auth) return res.sendStatus(401);
  const token = auth.split(' ')[1];
  jwt.verify(token, secret, (err, payload) => {
    if (err) return res.sendStatus(401);
    req.user = payload;
    next();
  });
});
```

- `jwt.sign(payload, secret, options)` creates the token. The payload holds **claims**: `sub` (subject, the user ID) and `role`. `expiresIn: '1h'` makes the token expire after one hour.
- The client sends it back as `Authorization: Bearer <token>`. `auth.split(' ')[1]` takes the part after `Bearer`.
- `jwt.verify` checks the signature and expiry. If anything is wrong, the server answers **401 Unauthorized**. Otherwise the decoded payload goes into `req.user`.

> [!important] Why "stateless"?
> The server doesn't store anything about the login. All the information it needs is inside the signed token, so any server that knows `secret` can verify it.

# Frontend: login form and fetch

## lit-html login form

```html
<script type="module">
  import { html, render } from 'https://unpkg.com/lit-html?module';
  const loginForm = html`
    <form id="login">
      <input type="email" name="email" placeholder="Email" required>
      <input type="password" name="password" placeholder="Password" required>
      <button type="submit">Login</button>
    </form>
  `;
  render(loginForm, document.body);
</script>
```

This uses the same `html` and `render` from [[lit-html]] covered in the reactive programming lecture ([[Week 8 - Reactive Programming with Lit HTML and React]]).

## Submitting credentials via fetch

```js
document.getElementById('login').addEventListener('submit', async e => {
  e.preventDefault();
  const form = new FormData(e.target);
  const res = await fetch('/login', {
    method: 'POST',
    body: new URLSearchParams(form),
    headers: { 'Content-Type': 'application/x-www-form-urlencoded' }
  });
  if (res.ok) {
    const data = await res.json();
    if (data.token) {
      localStorage.setItem('token', data.token);
    } else {
      document.cookie = 'session=' + data.sessionId;
    }
    window.location = '/dashboard';
  } else {
    alert('Login failed');
  }
});
```

Step by step:

1. `e.preventDefault()` stops the normal form submission (page reload).
2. `FormData` collects the inputs, and `URLSearchParams` turns them into `email=...&password=...`.
3. `fetch` POSTs that to `/login`.
4. If the server returned a token (JWT style), it's saved in `localStorage`. Otherwise a session cookie is written.
5. The user is redirected to `/dashboard`. On failure, an alert appears.

> [!warning] Compare with the security slides
> This example writes the cookie with `document.cookie`, which means it can't be `httpOnly`. It also stores the JWT in `localStorage`, which the XSS slide warns against. It's fine for showing both options side by side, but the safer setup is for the server to set an `httpOnly` cookie itself, as in the Express `/login` example above.

# Protecting routes

Both versions are [[Middleware]] that run before every route. They don't block the request. They only attach `req.user` when the credential is valid and call `next()` either way. Blocking is left to the authorization middleware in the next section.

## With a cookie session

```js
app.use((req, res, next) => {
  const sessionId = req.cookies.session;
  if (!sessionId) return next();
  const user = users.get(sessionId);
  if (!user) return next();
  req.user = user;
  next();
});
```

The server reads the `session` cookie, looks it up in its store (`users`), and if found, attaches the user to `req.user`. (`req.cookies` comes from the `cookie-parser` middleware.)

## With a JWT header

```js
app.use((req, res, next) => {
  const auth = req.headers.authorization;
  if (!auth) return next();
  const token = auth.split(' ')[1];
  jwt.verify(token, secret, (err, payload) => {
    if (err) return next();
    req.user = { id: payload.sub, role: payload.role };
    next();
  });
});
```

There's no lookup here. The user's id and role come straight from the verified token.

# Authorization in Express

## Role-based authorization middleware

```js
function authorize(requiredRole) {
  return (req, res, next) => {
    if (!req.user) return res.sendStatus(401);
    if (req.user.role !== requiredRole) return res.sendStatus(403);
    next();
  };
}

app.get('/admin', authorize('admin'), (req, res) => {
  res.send('Welcome Admin');
});
```

`authorize` is a function that **returns** a middleware, so you can write `authorize('admin')` or `authorize('editor')` per route. This is a simple form of [[RBAC]].

| Status | Meaning | When it happens here |
|---|---|---|
| **401 Unauthorized** | "I don't know who you are." | No `req.user` (not logged in, or bad token) |
| **403 Forbidden** | "I know who you are, but you can't do this." | Logged in, but wrong role |

> [!tip] Remembering 401 vs 403
> 401 is an authentication failure. 403 is an authorization failure.

## Fine-grained claims: scopes

Roles are coarse ("user", "admin"). **[[Scopes]]** let you grant specific permissions inside the token:

```js
const token = jwt.sign(
  { sub: user.id, role: 'user', scopes: ['read:profile', 'write:orders'] },
  secret,
  { expiresIn: '1h' }
);
```

## Checking scopes in Express

```js
function requireScope(scope) {
  return (req, res, next) => {
    if (!req.user.scopes?.includes(scope)) return res.sendStatus(403);
    next();
  };
}

app.post('/orders', requireScope('write:orders'), (req, res) => {
  // create order
});
```

The `?.` ([[Optional Chaining]]) avoids a crash if the user has no `scopes` array. Without the right scope, the answer is 403.

> [!note]
> For this to work with the JWT middleware above, that middleware would also need to copy `payload.scopes` into `req.user`. The slide's version only copies `id` and `role`.

# Refresh tokens

JWTs are kept **short-lived** for security: a stolen token stops working soon. To avoid making the user log in again every few minutes, the server also issues a **[[Refresh Token]]**. It's used only to get a new access token, without re-entering credentials. Store the refresh token in a secure **HttpOnly cookie** or in a database.

## Refresh token endpoint

```js
app.post('/token', async (req, res) => {
  const refreshToken = req.cookies.refresh;
  if (!refreshToken) return res.sendStatus(401);
  const user = await verifyRefreshToken(refreshToken);
  if (!user) return res.sendStatus(401);
  const newToken = jwt.sign({ sub: user.id, role: 'user' }, secret, { expiresIn: '15m' });
  res.json({ token: newToken });
});
```

The refresh token arrives in a cookie. If it's valid, the server signs a new access token that lasts 15 minutes.

## Frontend: refreshing the token automatically

```js
async function apiGet(url) {
  const token = localStorage.getItem('token');
  let res = await fetch(url, { headers: { Authorization: `Bearer ${token}` } });
  if (res.status === 401) {
    await fetch('/token', { method: 'POST', credentials: 'include' }); // triggers cookie
    const newToken = localStorage.getItem('token'); // updated by refresh endpoint
    res = await fetch(url, { headers: { Authorization: `Bearer ${newToken}` } });
  }
  return res.json();
}
```

1. Call the API with the current token.
2. On **401** (token expired), POST to `/token`. `credentials: 'include'` makes the browser send the refresh cookie.
3. Read the new token and retry the request once.

> [!warning] Missing step in the slide
> The `/token` endpoint returns the new token as JSON, but this function never reads that response, so `localStorage` isn't actually updated. A working version saves it first:
> ```js
> const r = await fetch('/token', { method: 'POST', credentials: 'include' });
> const { token: newToken } = await r.json();
> localStorage.setItem('token', newToken);
> ```

```mermaid
sequenceDiagram
    participant C as Client
    participant A as API
    participant T as /token
    C->>A: GET /data (Bearer old token)
    A-->>C: 401 (expired)
    C->>T: POST /token (refresh cookie)
    T-->>C: { token: new token }
    C->>A: GET /data (Bearer new token)
    A-->>C: 200 data
```

# CSRF

> [!note] Definition
> **[[CSRF]]** (Cross-Site Request Forgery): an attacker tricks a victim's browser into sending an **authenticated** request to your app. It uses the victim's cookies or session tokens without the victim knowing.

> [!example] How it happens
> You're logged in to `bank.com`. You open a malicious page that contains a hidden form posting to `bank.com/transfer`. Your browser sends your `bank.com` cookie along automatically, so the bank thinks you made the request.

## Avoiding CSRF

- **[[CSRF Token|CSRF tokens]]** or **SameSite** flags stop malicious sites from forging requests that include the cookie.
- When using JWTs in the `Authorization` header, CSRF is **not a concern**, because the browser doesn't send that header automatically. A malicious site can't add it.

# Protecting against XSS

[[XSS]] (Cross-Site Scripting) means an attacker manages to run their own JavaScript on your page. The slides give three rules:

- Never store a JWT in `localStorage` if the site is vulnerable to XSS. Any injected script can read it.
- Use **HttpOnly cookies** or keep the token **in memory** (a JavaScript variable) instead.
- With lit-html, always **escape data in bindings** so user input is shown as text, not run as HTML.

> [!important] The trade-off
> Cookies are exposed to CSRF (sent automatically). Tokens in `localStorage` are exposed to XSS (readable by scripts). HttpOnly + SameSite cookies, or headers with in-memory tokens, cover each weakness.

# Password reset flow

The secure design has two steps:

1. The user requests a reset, and the server sends a **short-lived, single-use token** by email.
2. The user clicks the link, the client receives the token, the server verifies it, and the user can set a new password.

```mermaid
flowchart TD
    A([User clicks 'Forgot password']) --> B[Server generates random token<br/>expires in 1 hour]
    B --> C[Email with link containing token]
    C --> D[User opens link, reset form loads]
    D --> E[POST /reset with token + new password]
    E --> F{Token exists and not expired?}
    F -->|No| G([400 Bad Request])
    F -->|Yes| H[Delete token: single use]
    H --> I[Hash new password with bcrypt]
    I --> J([Password updated])
```

## Reset token generation and verification

```js
const crypto = require('crypto');

function generateResetToken(userId) {
  const token = crypto.randomBytes(32).toString('hex');
  const expiry = Date.now() + 3600000; // 1 hour
  resetTokens.set(token, { userId, expiry });
  return token;
}

async function verifyResetToken(token) {
  const record = resetTokens.get(token);
  if (!record || record.expiry < Date.now()) return null;
  resetTokens.delete(token); // single use
  return users.get(record.userId);
}
```

- `crypto.randomBytes(32)` produces 32 random bytes, turned into a 64-character hex string. It's impossible to guess.
- `3600000` ms is 1 hour (60 × 60 × 1000).
- `resetTokens.delete(token)` makes it **single use**: once verified, it can't be used again.

## Password reset endpoint

```js
app.post('/reset', async (req, res) => {
  const user = await verifyResetToken(req.body.token);
  if (!user) return res.sendStatus(400);
  const newHash = await bcrypt.hash(req.body.newPassword, 12);
  user.passwordHash = newHash;
  res.json({ message: 'Password updated' });
});
```

The new password is hashed with bcrypt (cost 12) before saving, just like at registration. `bcrypt.hash` with a number generates the salt itself.

## Frontend reset form with lit-html

```html
<script type="module">
  import { html, render } from 'https://unpkg.com/lit-html?module';
  const form = html`
    <form id="reset">
      <input type="hidden" name="token" value="${new URLSearchParams(window.location.search).get('token')}">
      <input type="password" name="newPassword" placeholder="New password" required>
      <button type="submit">Reset</button>
    </form>
  `;
  render(form, document.body);
</script>
```

The email link looks like `/reset.html?token=abc123...`. The hidden input reads `token` from the URL's query string, so it's sent along with the new password.

# Auditing authentication events

- Log every **login**, **logout**, **failed attempt**, and **token issuance**.
- Store the logs with **timestamps, user IDs, IP addresses and user agents** for compliance.

# Monitoring token revocation

A JWT stays valid until it expires, even if it was stolen. To cancel one early:

- Keep a **blacklist** of revoked JWT identifiers (**`jti`**, the "JWT ID" claim).
- Check the blacklist on every request to reject compromised tokens.

# Scaling stateless sessions

- With JWTs, the server can be **stateless**, which allows **[[Horizontal Scaling]]** (adding more servers). Any server can verify the token.
- Session cookies need a **shared session store** ([[Redis]], a database) or **sticky sessions** (always sending the same user to the same server), because the session lives in one place.

```mermaid
flowchart LR
    U[User] --> LB[Load balancer]
    LB --> S1[Server 1]
    LB --> S2[Server 2]
    S1 --> R[(Shared session store)]
    S2 --> R
```

# Summary

- Authentication proves identity, authorization grants access.
- IDPs handle credentials for you. If you store passwords yourself, use bcrypt.
- Cookies should be HttpOnly and Secure (plus SameSite).
- JWTs enable stateless APIs.
- Both approaches need careful handling of tokens, secrets and user input to keep the system secure.

# Exercises

### Exercise 1 (Direct application): Authentication or authorization?

Classify each situation and give the HTTP status code the server should return when it fails.

1. A request to `/admin` arrives with no cookie and no `Authorization` header.
2. A logged-in user with `role: 'user'` requests `/admin`.
3. A user types the wrong password on the login form.
4. A user's token has `scopes: ['read:profile']` and they POST to `/orders`.

> [!success]- Answer key
> 1. **Authentication.** The server doesn't know who the user is, so `authorize` sees no `req.user` and returns **401**.
> 2. **Authorization.** The user is known but the role doesn't match `'admin'`, so **403**.
> 3. **Authentication.** Identity couldn't be proven, so the login fails (`loginUser` throws `'Invalid credentials'`). The right status for a failed login is **401**.
> 4. **Authorization.** The user is known, but `requireScope('write:orders')` doesn't find the scope, so **403**.
>
> Rule of thumb: 401 means "who are you?", 403 means "I know who you are, and no".

### Exercise 2 (Direct application): Fix the cookie

This login route works, but it ignores every cookie security rule from the lecture. Rewrite the `res.cookie` call and explain each option you add.

```js
app.post('/login', async (req, res) => {
  const user = await loginUser(req.body.email, req.body.password);
  res.cookie('session', user.id);
  res.json({ message: 'Logged in' });
});
```

> [!success]- Answer key
> ```js
> res.cookie('session', user.id, {
>   httpOnly: true,
>   secure: process.env.NODE_ENV === 'production',
>   sameSite: 'strict'
> });
> ```
> - `httpOnly: true`: JavaScript can't read the cookie through `document.cookie`, so an XSS script can't steal it.
> - `secure`: the cookie only travels over HTTPS, so it can't be sniffed on the network. It's tied to production because local development often uses plain HTTP.
> - `sameSite: 'strict'`: the browser won't attach the cookie to requests coming from other sites, which blocks CSRF.
>
> Extra point from the lecture's coat check analogy: the value should be a random session ID, not the guessable `user.id`.

### Exercise 3 (Direct application): Store the password properly

Write a `registerUser(email, plainPassword)` function that stores a user in a `users` Map without ever saving the plain password. Then name two items from the "Don't" column that your code avoids.

> [!success]- Answer key
> ```js
> const bcrypt = require('bcrypt');
>
> async function registerUser(email, plainPassword) {
>   const salt = await bcrypt.genSalt(12);
>   const passwordHash = await bcrypt.hash(plainPassword, salt);
>   const user = { id: nextId++, email, passwordHash };
>   users.set(user.id, user);
>   return user;
> }
> ```
> It avoids storing plain text passwords (only the hash is saved) and avoids reversible encryption (bcrypt is a one-way hash). It also avoids a fixed salt, because `genSalt` creates a new random salt on every call.

### Exercise 4 (Applied variation): Combine authentication and scopes

A JWT is signed like this:

```js
jwt.sign({ sub: user.id, role: 'user', scopes: ['read:profile'] }, secret, { expiresIn: '1h' });
```

The server uses the lecture's "Protecting Routes with JWT Header" middleware and then `requireScope('read:profile')` on `GET /profile`. A user with a valid token gets **403** every time. Find the reason and fix it.

> [!success]- Answer key
> The JWT middleware builds `req.user = { id: payload.sub, role: payload.role }`. It never copies `scopes`, so `req.user.scopes` is `undefined`. `requireScope` uses `req.user.scopes?.includes(scope)`, which gives `undefined`, so `!undefined` is `true` and the route returns 403.
>
> Fix: copy the scopes into `req.user`.
> ```js
> req.user = { id: payload.sub, role: payload.role, scopes: payload.scopes };
> ```

### Exercise 5 (Applied variation): Repair the token refresh

The lecture's `apiGet` calls `/token` but never stores the new token. Rewrite `apiGet` so the retry really uses the fresh token.

> [!success]- Answer key
> ```js
> async function apiGet(url) {
>   const token = localStorage.getItem('token');
>   let res = await fetch(url, { headers: { Authorization: `Bearer ${token}` } });
>   if (res.status === 401) {
>     const refreshRes = await fetch('/token', { method: 'POST', credentials: 'include' });
>     if (!refreshRes.ok) throw new Error('Session expired, please log in again');
>     const { token: newToken } = await refreshRes.json();
>     localStorage.setItem('token', newToken);
>     res = await fetch(url, { headers: { Authorization: `Bearer ${newToken}` } });
>   }
>   return res.json();
> }
> ```
> The `/token` endpoint sends the new token in its JSON body (`res.json({ token: newToken })`), so the client has to read that body and save it. `credentials: 'include'` stays, because it makes the browser send the `refresh` cookie. If the refresh itself fails (401), the refresh token is invalid too, and the user must log in again.

### Exercise 6 (Applied variation): Cookies or headers?

For each case, say whether CSRF or XSS is the bigger risk and which protection from the lecture applies.

1. The app stores a session ID in a normal cookie (no flags).
2. The app stores a JWT in `localStorage` and sends it in the `Authorization` header.

> [!success]- Answer key
> 1. **CSRF.** The browser sends the cookie automatically, even on requests started by another site. Protection: `SameSite` (`Strict` or `Lax`) or CSRF tokens. Add `httpOnly` as well, because without it an XSS script could also read the cookie.
> 2. **XSS.** The header isn't sent automatically, so CSRF isn't a concern. But any injected script can run `localStorage.getItem('token')`. Protection: keep the token in memory or use an HttpOnly cookie, and escape data in lit-html bindings.

### Exercise 7 (Challenge): Multi-role authorization

The `authorize(requiredRole)` middleware accepts one role. Your app now needs `/reports` to be open to both `'admin'` and `'manager'`. Write `authorizeAny(...roles)` and use it on the route.

> [!success]- Answer key
> ```js
> function authorizeAny(...roles) {
>   return (req, res, next) => {
>     if (!req.user) return res.sendStatus(401);
>     if (!roles.includes(req.user.role)) return res.sendStatus(403);
>     next();
>   };
> }
>
> app.get('/reports', authorizeAny('admin', 'manager'), (req, res) => {
>   res.send('Reports');
> });
> ```
> Same structure as the lecture: a function that returns middleware. The rest parameter `...roles` collects the allowed roles into an array, and `includes` replaces the `!==` check. The 401 check stays first, because you can only check a role after you know who the user is.

### Exercise 8 (Challenge): Logout for JWTs

With session cookies, logging out is easy: delete the session from the store. With JWTs, the token stays valid until `expiresIn`. Using ideas from the lecture, design a `POST /logout` that makes the current JWT stop working right away. Include the change to the JWT middleware.

> [!success]- Answer key
> Use the token revocation idea: give every token a `jti` and keep a blacklist.
> ```js
> const crypto = require('crypto');
> const revoked = new Set();
>
> // when signing
> const token = jwt.sign(
>   { sub: user.id, role: 'user', jti: crypto.randomBytes(16).toString('hex') },
>   secret,
>   { expiresIn: '1h' }
> );
>
> // middleware
> app.use((req, res, next) => {
>   const auth = req.headers.authorization;
>   if (!auth) return next();
>   const token = auth.split(' ')[1];
>   jwt.verify(token, secret, (err, payload) => {
>     if (err || revoked.has(payload.jti)) return next();
>     req.user = { id: payload.sub, role: payload.role, jti: payload.jti };
>     next();
>   });
> });
>
> app.post('/logout', (req, res) => {
>   if (!req.user) return res.sendStatus(401);
>   revoked.add(req.user.jti);
>   res.json({ message: 'Logged out' });
> });
> ```
> The middleware checks the blacklist on every request, as the lecture says, so a revoked token no longer creates `req.user`. The cost is that the server keeps some state again (the blacklist). With several servers, that set would have to live in a shared store like Redis, which is the same trade-off as the "Scaling stateless sessions" slide.

### Exercise 9 (Challenge): Audit the login

Change the cookie-based `/login` route so it records every successful **and** failed attempt with the fields the lecture lists for compliance. Failed logins must return 401 instead of crashing the server.

> [!success]- Answer key
> ```js
> const auditLog = [];
>
> function audit(event, req, userId = null) {
>   auditLog.push({
>     event,
>     userId,
>     timestamp: new Date().toISOString(),
>     ip: req.ip,
>     userAgent: req.headers['user-agent']
>   });
> }
>
> app.post('/login', async (req, res) => {
>   try {
>     const user = await loginUser(req.body.email, req.body.password);
>     res.cookie('session', user.id, {
>       httpOnly: true,
>       secure: process.env.NODE_ENV === 'production',
>       sameSite: 'strict'
>     });
>     audit('login', req, user.id);
>     res.json({ message: 'Logged in' });
>   } catch (err) {
>     audit('failed_login', req);
>     res.sendStatus(401);
>   }
> });
> ```
> `loginUser` throws on a bad email or password, so the `try/catch` turns that into a 401. The log entry has the four fields from the slide: timestamp, user ID, IP address and user agent. The password is never logged, which matches the "don't store the hash in URLs or logs" rule.

# External resources

- [MDN: HTTP authentication](https://developer.mozilla.org/en-US/docs/Web/HTTP/Authentication)
- [MDN: Using HTTP cookies](https://developer.mozilla.org/en-US/docs/Web/HTTP/Cookies)
- [MDN: Set-Cookie (HttpOnly, Secure, SameSite)](https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/Set-Cookie)
- [MDN: 401 Unauthorized](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/401) and [403 Forbidden](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/403)
- [MDN: CSRF](https://developer.mozilla.org/en-US/docs/Glossary/CSRF)
- [MDN: Cross-site scripting (XSS)](https://developer.mozilla.org/en-US/docs/Glossary/Cross-site_scripting)
- [jwt.io: Introduction to JSON Web Tokens](https://jwt.io/introduction)
- [Passport.js: Google strategy](https://www.passportjs.org/packages/passport-google-oauth20/)
- [npm: bcrypt](https://www.npmjs.com/package/bcrypt)
- [Express: `res.cookie()`](https://expressjs.com/en/api.html#res.cookie)
- [GeeksforGeeks: Difference between authentication and authorization](https://www.geeksforgeeks.org/difference-between-authentication-and-authorization/)

# Tags

#webdevelopment #backend #security #authentication #authorization #express #nodejs #jwt #cookies #sessions #bcrypt #oauth #csrf #xss #litHtml
