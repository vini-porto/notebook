# What this lecture is about

This lecture covers three steps of building a back end. First you decide **what your data looks like** ([[Data Modelling]]). Then you decide **how clients reach that data over HTTP** ([[REST API]] design). Last, you make sure that **whatever clients send in is valid** before you store it ([[Schema Validation]]).

The slides cover five things:

- data modelling concepts
- entity relationships
- REST API design principles
- endpoints and status codes
- validation using [[Zod]]

> [!warning] Joi or Zod?
> The lecture title says "Joi Validation", but every validation slide uses **Zod** (`import { z } from 'zod'`), and the "Things to Cover" slide says "Validation using Zod". [[Joi]] is a different validation library with a similar purpose. These notes follow the slides and use Zod throughout.

```mermaid
mindmap
  root((Data, REST and validation))
    Data modelling
      Entities and attributes
      Relationships
      Normalized
      Denormalized
      Backend-for-Frontend
    REST API design
      Resources
      CRUD endpoints
      Statelessness
      Plural nouns
      Status codes
    Express
      JSON parsing
      Create, read, update, delete
      Search and paging
    Zod
      Schemas
      safeParse
      Nested objects
      Unions
      Discriminated unions
```

# Data modelling

> [!note] Definition
> **[[Data Modelling]]** defines how data is **structured**, **stored**, and **related** in your application.

A good data model helps you:

- keep data **consistent** (the same fact isn't stored in two places that can disagree)
- **enforce business rules** (for example, "every post belongs to a user")
- make **queries efficient**

A poor data model confuses users and slows things down on both the client and the server.

## Entities and attributes

> [!note] Definitions
> - An **entity** is an object or concept in your system, like a user, a post, or an order.
> - **Attributes** are the properties that describe that entity.

A **User** entity might have `name`, `email`, and `password` attributes. In JavaScript, one user looks like this:

```js
const user = {
  id: 1,
  name: 'Alice',
  email: 'alice@example.com',
  password: 'hashed_password'
};
```

The `id` gives each user a unique identifier, so other data can point to this user. The password is stored **hashed**, never as plain text.

> [!tip]
> Think of an entity as a table (or a collection) and the attributes as its columns. Each object, like Alice above, is one row.

## Relationships between entities

Entities usually connect to each other. These connections are called **[[Entity Relationships]]**, and there are three kinds:

| Relationship | Meaning | Example |
|---|---|---|
| **One-to-one** | one A goes with exactly one B | a user has one profile |
| **One-to-many** | one A has many B, each B has one A | a user has many posts |
| **Many-to-many** | many A relate to many B | students and courses |

The slides show one-to-many in code.

### One-to-many

A user can have many posts, and each post belongs to exactly one user.

```js
const user = {
  id: 1,
  name: 'Alice',
  posts: [101, 102]   // ids of this user's posts
};

const post = {
  id: 101,
  title: 'First Post',
  userId: 1           // id of the user who owns this post
};
```

The link goes both ways here. The user keeps a list of post ids, and each post keeps the id of its owner in `userId`. A field that stores another entity's id, like `userId`, is called a **[[Foreign Key]]**.

```mermaid
erDiagram
    USER ||--o{ POST : writes
    USER {
        int id
        string name
        string email
        string password
    }
    POST {
        int id
        string title
        int userId
    }
```

In the diagram, `||--o{` reads as "one user writes zero or more posts".

## Normalization vs denormalization

> [!note] Definitions
> - **[[Normalization]]** splits data into separate pieces to **reduce redundancy** (repeated data).
> - **[[Denormalization]]** combines related data together to **make reads faster**.

**Normalized**: users and posts live in separate lists, connected by `userId`.

```js
users = [{ id: 1, name: 'Alice' }];
posts = [{ id: 101, title: 'First Post', userId: 1 }];
```

**Denormalized**: the posts are stored *inside* the user.

```js
users = [{
  id: 1,
  name: 'Alice',
  posts: [{ id: 101, title: 'First Post' }]
}];
```

| | Normalized | Denormalized |
|---|---|---|
| Data stored | each fact once | related data copied together |
| Reading a user with posts | look in two places and join | one lookup |
| Updating a post | change it in one place | may need to change it in several places |
| Best for | consistency, frequent writes | fast reads |

> [!important] It's a trade-off
> Neither option is always right. Normalization protects consistency, and denormalization makes reads faster. Choose based on how the data is used most often.

## Extreme denormalization: Backend-for-Frontend

The most extreme form of denormalization is the **[[Backend-for-Frontend]]** (BFF) pattern: one big [[JSON]] document that gives the UI **all the data it needs in a single request**.

| Pros | Cons |
|---|---|
| only **1 round trip** to the server | **not very cacheable** |
| lower latency (but a larger payload) | the document can get **very large** |
| | **hard to update a single resource** inside it |

> [!example]
> A dashboard page might call `GET /dashboard` and get back the user, their posts, their notifications and their settings in one JSON object. The page loads with one request, but if only one notification changes, the whole big document has to be rebuilt and sent again.

# REST API design

> [!note] Definition
> A **[[REST API]]** defines **predictable** and **stateless** endpoints for working with resources using [[HTTP]] methods like `GET`, `POST`, `PUT`, and `DELETE`.

The term **[[REST]]** (Representational State Transfer) was coined by **Roy Fielding** in his PhD dissertation, [*Architectural Styles and the Design of Network-based Software Architectures*](https://ics.uci.edu/~fielding/pubs/dissertation/top.htm).

## Resource representation

Each entity from your data model becomes a REST **resource**:

- `/users` represents **all** users (the collection)
- `/users/:id` represents **one** user (`:id` is a placeholder, e.g. `/users/1`)

## REST endpoints for users

The four HTTP methods map onto the four [[CRUD]] operations (create, read, update, delete):

| Action | Method | Endpoint | Description |
|---|---|---|---|
| Create | `POST` | `/users` | create a new user |
| Read all | `GET` | `/users` | retrieve all users |
| Read one | `GET` | `/users/:id` | retrieve a specific user |
| Update | `PUT` | `/users/:id` | update user data |
| Delete | `DELETE` | `/users/:id` | remove a user |

> [!tip] How to remember it
> The URL says **which thing**. The method says **what to do with it**. That's why there are only two URLs in the table, even though there are five actions.

# Building the endpoints in Express

## Express setup

```js
import express from 'express';
const app = express();
app.use(express.json()); // Enable parsing of JSON payloads

// use app.use(express.text()) for text parsing
// use app.use(express.urlencoded()) for url-encoded payloads (e.g. name=alice&age=41)
```

`express.json()` is **[[Middleware]]**: it runs before your routes, reads the request body, parses the JSON, and puts the result in `req.body`. Without it, `req.body` is `undefined`.

| Middleware | Body it understands | Example body |
|---|---|---|
| `express.json()` | JSON | `{"name":"Alice","age":41}` |
| `express.text()` | plain text | `hello` |
| `express.urlencoded()` | URL-encoded form data | `name=alice&age=41` |

## Create a user (`POST /users`)

```js
app.post('/users', async (req, res) => {
  try {
    const user = new User(req.body);
    users[user.id] = user;
    res.status(201).send(user);
  } catch (err) {
    res.status(400).send(err);
  }
});
```

- `req.body` holds the parsed JSON the client sent.
- On success the route answers **`201 Created`** and sends the new user back.
- If building the user throws an error, it answers **`400 Bad Request`**.

## Read users with search and paging (`GET /users`)

```js
app.get('/users', async (req, res) => {
  const { search, page = 1, pageSize = 10 } = req.query;
  const filteredUsers = users.filter(user => user.name.contains(search));
  const pagedUsers = filteredUsers.slice((page - 1) * pageSize, page * pageSize);
  res.send(pagedUsers);
});
```

- `req.query` holds the **query string**. For `GET /users?search=Al&page=2&pageSize=5`, it's `{ search: 'Al', page: '2', pageSize: '5' }`.
- `page = 1` and `pageSize = 10` are **default values** used when the client doesn't send them.
- **[[Pagination]]** with `slice`: page 1 is items 0 to 9, page 2 is items 10 to 19, and so on.

| `page` | `pageSize` | `slice(start, end)` |
|---|---|---|
| 1 | 10 | `slice(0, 10)` |
| 2 | 10 | `slice(10, 20)` |
| 3 | 5 | `slice(10, 15)` |

> [!warning] Bugs in the slide code
> - JavaScript strings don't have a `.contains()` method. Use **`.includes()`**.
> - If the client doesn't send `search`, the code runs `name.includes(undefined)`, which searches for the text `"undefined"` and matches almost nobody. Give `search` a default of `''`.
> - Query values always arrive as **strings** (`page` is `'2'`, not `2`). The `-` and `*` operators happen to convert them to numbers, but `+` would not (`'2' + 1` is `'21'`). Convert with `Number()` to be safe.
>
> A fixed version is in Exercise 6.

## Update a user (`PUT /users/:id`)

```js
app.put('/users/:id', async (req, res) => {
  try {
    users[req.params.id] = req.body;
    res.json(users[req.params.id]);
  } catch (err) {
    res.status(400).send(err);
  }
});
```

- `req.params.id` holds the `:id` part of the URL. For `PUT /users/7`, it's `'7'`.
- `PUT` **replaces** the whole user with whatever is in the body.
- `res.json(...)` sends the updated user back as JSON (status `200` by default).

## Delete a user (`DELETE /users/:id`)

```js
app.delete('/users/:id', async (req, res) => {
  await User.findByIdAndDelete(req.params.id);
  res.status(204).send();
});
```

- **`204 No Content`** means "it worked, and there is nothing to send back".
- `User.findByIdAndDelete` is a database model method (this is the style of [[Mongoose]] models for [[MongoDB]]).

> [!warning] The slides mix two storage styles
> The create and update routes store users in an in-memory object (`users[id] = ...`), the read route treats `users` as an array (`users.filter`), and the delete route uses a database model (`User.findByIdAndDelete`). Each snippet shows one idea. In a real app you pick **one** storage approach and use it in every route.

# REST principles

## Statelessness

> [!important] Stateless
> **Each request must contain all the information the server needs to process it.** No session data should stay on the server between requests.

The server shouldn't have to remember anything about the client's previous request. If the client is on page 3 of a list, it sends `?page=3` every time. The server never stores "this client is on page 3".

This is why REST APIs are easy to scale. Any server can answer any request, because nothing depends on an earlier request.

## Consistent resource naming

Use **nouns** in the **plural** form for endpoints. The HTTP method already supplies the verb.

| Good | Avoid |
|---|---|
| `GET /users` | `GET /getUsers` |
| `POST /posts` | `POST /createPost` |
| `DELETE /users/7` | `POST /deleteUser?id=7` |

## HTTP status codes

Use standard [[HTTP Status Codes]] so clients know what happened without reading the body.

| Code | Name | When to use it |
|---|---|---|
| `200` | OK | the request worked (typical for `GET` and `PUT`) |
| `201` | Created | a new resource was created (`POST`) |
| `400` | Bad Request | the client sent invalid data |
| `404` | Not Found | the resource doesn't exist (e.g. `/users/999`) |
| `500` | Internal Server Error | something broke on the server |

The lecture's code also uses `204 No Content` after a delete.

> [!tip]
> `2xx` means success, `4xx` means **the client** made a mistake, and `5xx` means **the server** made a mistake.

# Validation with Zod

> [!note] Definition
> **[[Zod]]** is a JavaScript validation library for **defining and validating data schemas**. It checks that API inputs match the required formats and constraints before your code uses them.

A **schema** describes what valid data looks like: which fields exist, their types, and their rules. You write the schema once and then check any incoming data against it.

> [!important] Why validate on the server
> Anyone can send any body to your API (with `curl`, Postman, or a modified front end). Front-end checks help users, but only **server-side validation** protects your data.

## Defining a schema

```js
import { z } from 'zod';

const schema = z.strictObject({
  // Zod fields are required by default
  name: z.string().min(3),   // Must be a string of at least 3 characters
  email: z.email(),          // Must be a valid email address

  // Use the .optional() function to make fields optional
  backupEmail: z.email().optional(),

  // A whole number from 18 through 120.
  age: z.int().min(18).max(120),

  // Exactly one of these values.
  contactMethod: z.enum(['email', 'phone']),

  // Between one and three items, from the allowed list.
  interests: z.array(z.enum(['web', 'games', 'robotics'])).min(1).max(3),

  password: z.string()
    // Each rule has its own message (2nd argument)
    .min(12, 'Use at least 12 characters.')
    // Match on regular expressions
    .regex(/[A-Z]/, 'Include an uppercase letter.')
    .regex(/[a-z]/, 'Include a lowercase letter.')
    .regex(/[0-9]/, 'Include a digit.')
    .regex(/[!@#$%^&*]/, 'Include one of these symbols: ! @ # $ % ^ & *'),
});
```

(The slide's comment says "Zip fields are required by default". That's a typo for "Zod fields".)

| Zod code | What it checks |
|---|---|
| `z.strictObject({...})` | an object with exactly these fields; **unknown extra fields are rejected** |
| `z.string().min(3)` | a string with at least 3 characters |
| `z.email()` | a string that is a valid email address |
| `.optional()` | the field may be missing |
| `z.int().min(18).max(120)` | a whole number from 18 to 120 |
| `z.enum(['email', 'phone'])` | exactly one of the listed values |
| `z.array(...).min(1).max(3)` | an array of 1 to 3 items, each matching the inner schema |
| `.regex(/.../, 'message')` | the string must match the [[Regular Expressions\|regular expression]]; the 2nd argument is the error message |

Rules are **chained**: each `.min()`, `.max()` or `.regex()` adds one more check. All fields are **required** unless you add `.optional()`.

> [!tip] Zod versions
> These slides use **Zod 4** syntax (`z.email()`, `z.int()`, `z.strictObject()`). Older tutorials written for Zod 3 use `z.string().email()`, `z.number().int()` and `z.object({...}).strict()` for the same checks.

## Validating data with `safeParse`

```js
const result = schema.safeParse({
  name: 'Alice',
  email: 'alice@example.com',
  password: 'secret123',
  age: 21,
  contactMethod: 'email',
  interests: ['web']
});

if (!result.success) {
  console.error(result.error.issues);
} else {
  // Use result.data as the validated input.
}
```

`safeParse` **never throws**. It returns an object you check:

| `result.success` | What else is in `result` |
|---|---|
| `true` | `result.data`: the validated data, safe to use |
| `false` | `result.error.issues`: an array listing every rule that failed, each with a `path` and a `message` |

There's also `schema.parse(data)`, which returns the data directly if it's valid and **throws a `ZodError`** if it isn't (you'll see it in the unions section).

> [!warning] This example fails validation
> The password `'secret123'` breaks three of the schema's rules: it has 9 characters (minimum is 12), no uppercase letter, and no symbol. So this exact call takes the `!result.success` branch and logs three issues. Exercise 4 walks through it.

```mermaid
flowchart TD
    A[Incoming data] --> B["schema.safeParse(data)"]
    B --> C{result.success?}
    C -->|true| D["Use result.data"]
    C -->|false| E["Read result.error.issues"]
```

## Nested object validation

Schemas can contain other schemas. Here `address` is an object with its own rules:

```js
const schema = z.strictObject({
  name: z.string().min(1),
  address: z.strictObject({
    city: z.string().min(1),
    zip: z.string().regex(/^[0-9]{5}$/).optional()
  })
});
```

- `address` is required, and inside it `city` is required.
- `zip` is optional, but **if it's present** it must be exactly 5 digits. In the regex `^[0-9]{5}$`, `^` means "start", `[0-9]{5}` means "five digits", and `$` means "end".

> [!example]
> - `{ name: 'Bo', address: { city: 'Sault Ste. Marie' } }` passes (no zip is fine).
> - `{ name: 'Bo', address: { city: 'Sault Ste. Marie', zip: '1234' } }` fails (only 4 digits).
> - `{ name: 'Bo' }` fails (`address` is missing).

## Unions

Use a **union** when a value can match **any one of several schemas**. Zod tries the schemas **in order** and accepts the first one that matches.

```js
const id = z.union([z.string(), z.int()]);

id.parse('A123'); // 'A123'
id.parse(123);    // 123
id.parse(true);   // throws a ZodError
```

`true` is neither a string nor an integer, so no option matches and `parse` throws.

## Discriminated unions

Use a **discriminated union** when a **shared field tells Zod which object schema applies**. That shared field is called the **discriminator**.

```js
const delivery = z.discriminatedUnion('method', [
  z.object({ method: z.literal('ship'), address: z.string() }),
  z.object({ method: z.literal('pickup'), storeId: z.int() })
]);

delivery.parse({ method: 'pickup', storeId: 7 }); // passes
delivery.parse({ method: 'ship' });               // fails: address is required
```

- `method` is the discriminator.
- `z.literal('ship')` matches only the exact value `'ship'`.
- When `method` is `'ship'`, Zod requires `address`. When it's `'pickup'`, Zod requires `storeId`.

```mermaid
flowchart TD
    A[Delivery object] --> B{"method?"}
    B -->|ship| C["Require address: string"]
    B -->|pickup| D["Require storeId: int"]
    B -->|anything else| E[Fail]
```

> [!tip] Union vs discriminated union
> A plain union tries each option until one fits. A discriminated union reads one field and goes straight to the right option, so its error messages are clearer ("address is required" instead of "nothing matched").

## Integrating Zod with Express

```js
app.post('/users', async (req, res) => {
  const result = schema.safeParse(req.body);

  if (!result.success) {
    return res.status(400).send(result.error.issues);
  }

  const user = new User(result.data);
  await user.save();
  res.status(201).send(user);
});
```

1. Validate `req.body` with `safeParse`.
2. If it fails, **stop** (`return`) and answer `400 Bad Request` with the list of issues, so the client knows exactly what to fix.
3. If it passes, build the user from **`result.data`** (not `req.body`), save it, and answer `201 Created`.

> [!warning] Common mistakes
> - Forgetting the `return` before `res.status(400)`. Without it, the code keeps going and tries to save invalid data (and Express complains that you sent two responses).
> - Saving `req.body` instead of `result.data`. `result.data` is the version Zod has checked.

```mermaid
sequenceDiagram
    participant C as Client
    participant E as Express route
    participant Z as Zod schema
    participant DB as Database
    C->>E: POST /users + JSON body
    E->>Z: safeParse(req.body)
    alt invalid
        Z-->>E: success false + issues
        E-->>C: 400 Bad Request + issues
    else valid
        Z-->>E: success true + data
        E->>DB: save(result.data)
        E-->>C: 201 Created + user
    end
```

# The whole picture

| Step | Question it answers | Tools from this lecture |
|---|---|---|
| Data modelling | What does the data look like and how is it connected? | entities, attributes, relationships, normalized or denormalized |
| REST design | How do clients reach the data? | resources, plural nouns, HTTP methods, status codes, statelessness |
| Express | How do we write the endpoints? | `express.json()`, `req.body`, `req.params`, `req.query`, `res.status()` |
| Validation | Is the incoming data acceptable? | Zod schemas, `safeParse`, unions, `400` on failure |

# Exercises

### Exercise 1 (Direct application): Endpoints for posts

Your app has a `Post` entity. Following the REST principles from the lecture, write the method and endpoint for each action: create a post, list all posts, get one post, update a post, delete a post. Also give the status code a successful response should use for each.

> [!success]- Answer key
> | Action | Method | Endpoint | Success code |
> |---|---|---|---|
> | Create | `POST` | `/posts` | `201 Created` |
> | Read all | `GET` | `/posts` | `200 OK` |
> | Read one | `GET` | `/posts/:id` | `200 OK` |
> | Update | `PUT` | `/posts/:id` | `200 OK` |
> | Delete | `DELETE` | `/posts/:id` | `204 No Content` |
>
> The resource name is a plural noun (`posts`), and the method supplies the verb. Actions on the whole collection use `/posts`; actions on a single post add the id. `POST` creates something, so it returns `201`. A delete has nothing to send back, so `204` fits.

### Exercise 2 (Direct application): Pick the status code

Which status code should the API return in each case?

a) `GET /users/42`, and there is no user 42.
b) `POST /users` with `{ "name": "Al" }` when the schema needs `name` to have at least 3 characters.
c) `POST /users` with valid data; the user is saved.
d) The database crashes while handling `GET /users`.
e) `GET /users?page=2` works and returns a list.

> [!success]- Answer key
> a) **404 Not Found**: the URL is well formed, but the resource doesn't exist.
> b) **400 Bad Request**: the client sent data that breaks the rules. Send back `result.error.issues` so the client knows what to fix.
> c) **201 Created**: a new resource now exists.
> d) **500 Internal Server Error**: the request was fine, the server failed.
> e) **200 OK**: a normal successful read.
>
> Rule of thumb: `4xx` when the client must change something, `5xx` when the server is at fault.

### Exercise 3 (Applied variation): Normalize the orders

This data is denormalized:

```js
orders = [
  { id: 1, item: 'Keyboard', customer: { id: 7, name: 'Bo', email: 'bo@example.com' } },
  { id: 2, item: 'Mouse',    customer: { id: 7, name: 'Bo', email: 'bo@example.com' } }
];
```

a) Rewrite it in normalized form.
b) What is the relationship between customers and orders?
c) Bo changes their email. Why is that harder in the denormalized version?

> [!success]- Answer key
> a)
> ```js
> customers = [{ id: 7, name: 'Bo', email: 'bo@example.com' }];
> orders = [
>   { id: 1, item: 'Keyboard', customerId: 7 },
>   { id: 2, item: 'Mouse',    customerId: 7 }
> ];
> ```
> b) **One-to-many**: one customer can have many orders, and each order belongs to exactly one customer. The `customerId` field links an order to its customer, like `userId` linked posts to users in the lecture.
>
> c) In the denormalized version Bo's email is copied into every order, so you have to find and update every copy. Miss one and the data disagrees with itself. In the normalized version the email exists once, in `customers`, so one update fixes it everywhere. This is the redundancy that normalization removes.

### Exercise 4 (Applied variation): Why does `safeParse` fail?

Using the lecture's schema (the one with `name`, `email`, `backupEmail`, `age`, `contactMethod`, `interests` and `password`), predict whether each object passes. If it fails, list every issue.

a) The lecture's own example: `{ name: 'Alice', email: 'alice@example.com', password: 'secret123', age: 21, contactMethod: 'email', interests: ['web'] }`
b) Same as (a) but with `password: 'Secret#Pass2024'`
c) Same as (b) but with `age: 17.5` and `interests: []`
d) Same as (b) plus an extra field `role: 'admin'`

> [!success]- Answer key
> a) **Fails.** All fields are fine except `password`. `'secret123'` has 9 characters (needs 12), no uppercase letter, and no symbol, which makes three issues with the messages "Use at least 12 characters.", "Include an uppercase letter." and "Include one of these symbols: ...". It does have a lowercase letter and a digit, so those two rules pass.
>
> b) **Passes.** `'Secret#Pass2024'` has 15 characters, uppercase `S` and `P`, lowercase letters, digits, and the symbol `#`. `backupEmail` is missing, but it's optional.
>
> c) **Fails** with at least two issues. `z.int()` rejects `17.5` because it isn't a whole number (and it's also below 18). `interests` needs at least one item (`.min(1)`), so an empty array fails.
>
> d) **Fails.** The schema is a `z.strictObject`, which rejects keys it doesn't know. This is useful: a client can't sneak in a field like `role: 'admin'`.

### Exercise 5 (Applied variation): Write a schema

Write a Zod schema for creating a **post**:

- `title`: a string, 3 to 100 characters
- `body`: a string, at least 1 character
- `tags`: optional array of 1 to 5 items, each one of `'news'`, `'tutorial'`, `'opinion'`
- `userId`: a whole number, at least 1
- no extra fields allowed

Then write the `POST /posts` route that uses it.

> [!success]- Answer key
> ```js
> import { z } from 'zod';
>
> const postSchema = z.strictObject({
>   title: z.string().min(3).max(100),
>   body: z.string().min(1),
>   tags: z.array(z.enum(['news', 'tutorial', 'opinion'])).min(1).max(5).optional(),
>   userId: z.int().min(1),
> });
>
> app.post('/posts', async (req, res) => {
>   const result = postSchema.safeParse(req.body);
>   if (!result.success) {
>     return res.status(400).send(result.error.issues);
>   }
>   const post = new Post(result.data);
>   await post.save();
>   res.status(201).send(post);
> });
> ```
> `z.strictObject` blocks extra fields. `.optional()` goes at the end of the `tags` chain so the whole array can be missing, but if it's present it must have 1 to 5 valid tags. The route follows the lecture's pattern: validate, `return` a `400` with the issues on failure, otherwise save `result.data` and answer `201`.

### Exercise 6 (Challenge): Fix the search and paging route

The slide's route has bugs:

```js
app.get('/users', async (req, res) => {
  const { search, page = 1, pageSize = 10 } = req.query;
  const filteredUsers = users.filter(user => user.name.contains(search));
  const pagedUsers = filteredUsers.slice((page - 1) * pageSize, page * pageSize);
  res.send(pagedUsers);
});
```

Rewrite it so that (1) it runs, (2) a missing `search` returns all users, (3) the search ignores upper/lower case, and (4) `page` and `pageSize` are real numbers.

> [!success]- Answer key
> ```js
> app.get('/users', (req, res) => {
>   const { search = '', page = '1', pageSize = '10' } = req.query;
>   const p = Number(page);
>   const size = Number(pageSize);
>
>   const term = search.toLowerCase();
>   const filteredUsers = users.filter(user =>
>     user.name.toLowerCase().includes(term)
>   );
>
>   const pagedUsers = filteredUsers.slice((p - 1) * size, p * size);
>   res.send(pagedUsers);
> });
> ```
> - `.contains()` doesn't exist on strings, so it becomes `.includes()`.
> - Defaulting `search` to `''` makes a missing search match everyone, because every string includes the empty string.
> - Lowercasing both sides makes `?search=al` find `Alice`.
> - Query values are strings, so `Number()` turns them into numbers before the math.
>
> Going further: you could validate `req.query` with a Zod schema too and return `400` if `page` isn't a positive whole number.

### Exercise 7 (Challenge): A safer `PUT /users/:id`

The slide's update route replaces the user with whatever is in `req.body`, without checking anything. Rewrite it using the in-memory `users` object so that it:

- returns `404` if the user doesn't exist
- validates the body with the lecture's user `schema` and returns `400` with the issues if it's invalid
- keeps the user's `id` from the URL
- returns `200` with the updated user

> [!success]- Answer key
> ```js
> app.put('/users/:id', (req, res) => {
>   const { id } = req.params;
>
>   if (!users[id]) {
>     return res.status(404).send({ message: 'User not found' });
>   }
>
>   const result = schema.safeParse(req.body);
>   if (!result.success) {
>     return res.status(400).send(result.error.issues);
>   }
>
>   users[id] = { id: Number(id), ...result.data };
>   res.status(200).json(users[id]);
> });
> ```
> The order of checks matters. First make sure the resource exists (`404`), then make sure the new data is valid (`400`), then replace it. Because `PUT` replaces the whole user, the full schema applies: every required field must be sent again. The `id` comes from the URL, not the body, so a client can't change a user's id by sending a different one. `schema` is a strict object without an `id` field, so sending `id` in the body would fail validation anyway.

### Exercise 8 (Challenge): Payment methods with a discriminated union

A checkout API accepts two kinds of payment:

- `type: 'card'` needs `cardNumber` (exactly 16 digits, as a string) and `cvv` (exactly 3 digits, as a string)
- `type: 'paypal'` needs `email` (a valid email)

Write the schema, then say whether each of these passes:
a) `{ type: 'paypal', email: 'bo@example.com' }`
b) `{ type: 'card', cardNumber: '1234567812345678' }`
c) `{ type: 'crypto', wallet: 'abc' }`

> [!success]- Answer key
> ```js
> const payment = z.discriminatedUnion('type', [
>   z.object({
>     type: z.literal('card'),
>     cardNumber: z.string().regex(/^[0-9]{16}$/),
>     cvv: z.string().regex(/^[0-9]{3}$/),
>   }),
>   z.object({
>     type: z.literal('paypal'),
>     email: z.email(),
>   }),
> ]);
> ```
> a) **Passes**: `type` is `'paypal'`, so Zod uses the second option, and the email is valid.
> b) **Fails**: `type` is `'card'`, so Zod uses the first option, which requires `cvv`.
> c) **Fails**: no option has `type: 'crypto'`, so the discriminator matches nothing.
>
> `type` is the discriminator. It's the field every option shares, and its literal value tells Zod which object schema to check. The regexes use `^...$` like the lecture's zip example, so the whole string must be digits of the exact length.

# External resources

- [Roy Fielding's dissertation (REST, chapter 5)](https://ics.uci.edu/~fielding/pubs/dissertation/rest_arch_style.htm)
- [MDN: HTTP request methods](https://developer.mozilla.org/en-US/docs/Web/HTTP/Methods)
- [MDN: HTTP response status codes](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status)
- [MDN: REST (glossary)](https://developer.mozilla.org/en-US/docs/Glossary/REST)
- [MDN: Regular expressions](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide/Regular_expressions)
- [MDN: String.prototype.includes()](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String/includes)
- [Express: Routing guide](https://expressjs.com/en/guide/routing.html)
- [Express: `express.json()` and other built-in middleware](https://expressjs.com/en/api.html#express.json)
- [Zod documentation](https://zod.dev)
- [Zod: Basic usage (`parse` and `safeParse`)](https://zod.dev/basics)
- [GeeksforGeeks: Normalization in DBMS](https://www.geeksforgeeks.org/normal-forms-in-dbms/)
- [GeeksforGeeks: REST API introduction](https://www.geeksforgeeks.org/rest-api-introduction/)

# Tags

#webdevelopment #backend #javascript #express #nodejs #rest #api #datamodelling #validation #zod #http
