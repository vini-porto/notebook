Every week so far has been about [[Relational Database|relational databases]]: tables, keys, relationships and, in [[Week 9 - Normalization]], how to remove redundancy. This week looks at the other side. When does the relational model stop being the right tool, what kinds of [[NoSQL]] databases exist, can you mix the two, and how do you design a NoSQL database (mostly a [[Document Store]]) when the rules you learned for tables no longer apply?

The lesson objectives from the slides:

- When *not* to use relational databases
- The different types of NoSQL databases and when to use them
- Whether we can use a mixture of relational and non-relational databases
- A NoSQL database design example

```mermaid
mindmap
  root((NoSQL Database Design))
    Limits of RDBMS
      Big Data
      Horizontal scaling
      Expensive joins
    ACID vs BASE
    Kinds of NoSQL
      Key-value
      Wide column
      Document
      Graph
      Search
    Hybrid systems
      RDBMS + search
      RDBMS + cache
      JSON columns
    Document design
      Embedding
      Referencing
      Usage patterns
```

## When relational databases are not enough

Relational databases work well for *most typical applications*. The slides list examples:

- Desktop applications
- Point-of-sale systems for stores
- eCommerce stores for small businesses
- Applications with thousands (even millions) of users
- Applications that store gigabytes (even terabytes) of data

So "a lot of users" or "a lot of data" alone is not a reason to leave the relational model. The problem shows up only at **very large scales of operation**, where enforcing [[Data Integrity|data integrity]] becomes too much of a *performance bottleneck*.

> [!important] The core trade-off of this lecture
> A relational database spends work on every operation to keep the data correct (constraints, keys, transactions). At normal sizes that cost is small. At huge sizes it becomes the thing slowing everything down.

### Why an RDBMS can't handle Big Data

The slides give two reasons.

**1. Horizontal scaling is difficult.**

There are two ways to make a database server handle more load:

| | Vertical scaling | Horizontal scaling |
|---|---|---|
| Idea | *Better* hardware | *More* hardware |
| How | Faster CPU, more RAM, bigger disk on one server | Add more servers and spread the data across them |
| Limit | Becomes prohibitively expensive at some point | Hard to keep data consistent across many servers |

At some point buying a better machine costs too much, so you have to add machines. A relational database struggles here, because distributing data across multiple servers while keeping it consistent is difficult.

```mermaid
flowchart LR
    A[Load grows] --> B[Vertical scaling: better server]
    B --> C{Still affordable?}
    C -->|Yes| B
    C -->|No| D[Horizontal scaling: more servers]
    D --> E[Data spread across servers]
    E --> F[Keeping it consistent is hard for an RDBMS]
```

**2. Normalization with Big Data makes queries too slow.**

[[Normalization]] splits data into many tables. That makes the data *arbitrarily queryable*: with [[Joins|joins]] you can combine tables to answer almost any question. But with large volumes of data, **joins are expensive**. To speed up queries you need [[Denormalization|denormalization]] (storing some data redundantly so you don't have to join).

> [!tip] Link back to earlier weeks
> In [[Week 8 - Physical Database Design]] and [[Week 9 - Normalization]], denormalization appeared as an occasional performance trick. With Big Data it stops being occasional and becomes the normal way to design.

### Big Data is really, really big

Companies such as Amazon, Facebook, Google, Microsoft and Netflix run systems that process truly [[Big Data]]. They had to build systems that got around the inefficiencies of relational databases, and that led to the rise of **NoSQL** databases.

> [!note] What "NoSQL" means
> **NoSQL** stands for *"not-only SQL"*. It is a family of databases that **do not rely on the [[Relational Model|relational model]]**.
> - Because of that, they are **not** useful for arbitrary analysis using [[SQL]].
> - But they are **very useful** for handling Big Data.

> [!warning] Common misconception
> "NoSQL" does not mean "no SQL ever" or "SQL is obsolete". The name is *not-only* SQL, and the lecture's summary says relational databases are still usually the best general-purpose option.

## ACID vs BASE

### ACID (relational databases)

Relational databases feature [[ACID]] operations:

| Letter | Property | Meaning from the slides |
|---|---|---|
| A | **Atomicity** | Each operation completes or fails as a unit |
| C | **Consistency** | At the end of an operation, all database constraints are met |
| I | **Isolation** | Concurrent operations leave the database in the same state as if they had been done one after another |
| D | **Durability** | Completed operations stay in place even after a catastrophic failure (usually by writing data to disk) |

> [!example] ACID in a bank transfer
> Moving $100 from account A to account B is two updates: subtract from A, add to B.
> - *Atomicity*: either both updates happen or neither does. You never lose the $100 halfway.
> - *Consistency*: if a rule says balances can't go negative, the transfer is rejected rather than breaking the rule.
> - *Isolation*: two transfers running at the same time give the same result as running them one after the other.
> - *Durability*: once the bank says "done", a power cut won't undo it.

Keeping a database "ACIDic" guarantees that data is never corrupted by system failure and always follows the schema constraints. The price is speed: **maintaining ACIDity slows operations down**. NoSQL databases give up the benefits of ACID to get greater *scalability* (speed and volume).

### BASE (NoSQL databases)

NoSQL databases are described with a different acronym, [[BASE]]:

- **Basic Availability**
  - Reads and writes are always available, even if that introduces inconsistency.
  - Writes may be discarded during conflict resolution (when two servers received conflicting writes, one of them can lose).
  - Reads may not see the latest writes.
- **Soft state**
  - Data may change without user input, because of eventual consistency (servers are still catching up with each other in the background).
- **Eventual consistency**
  - After some amount of time, reads become consistent with all writes.

> [!example] Eventual consistency in everyday life
> You change your profile picture on a big social network. For a few seconds a friend in another country still sees the old picture, because the server near them hasn't received the update yet. A moment later it shows the new one. The system stayed available the whole time, and it *eventually* became consistent.

| | ACID | BASE |
|---|---|---|
| Used by | Relational databases | NoSQL databases |
| Priority | Correctness of every operation | Availability and scale |
| After a write | Every read sees it immediately | Reads may be stale for a while |
| Constraints | Always enforced | May be temporarily broken |
| Speed at huge scale | Slower | Faster |

### Can we have it all?

Partly. [[PostgreSQL]] is a highly extensible *object-relational* database that offers flexible [[JSON]] support alongside strict ACID transactions. You get some of the flexibility of a document store inside a relational database. This idea comes back in the hybrid systems section below.

## Kinds of NoSQL databases

The slides cover five kinds:

```mermaid
flowchart TD
    N[NoSQL databases] --> KV[Key-value store]
    N --> WC[Wide column store]
    N --> DS[Document store]
    N --> G[Graph database]
    N --> S[Search database]
    KV --> KVe["Redis, Memcached, DynamoDB"]
    WC --> WCe["Cassandra, HBase"]
    DS --> DSe["CouchDB, MongoDB, DynamoDB, Firebase"]
    G --> Ge["Neo4j, DGraph"]
    S --> Se["Solr, Elasticsearch"]
```

### Key-value store

A [[Key-Value Store]] has a very simple schema (basically none): it maps a **key** to a **single value**, like a dictionary.

It is useful for **caching**. Instead of running an expensive query again and again for a commonly requested result, you store the result under a key and do a fast key-value lookup.

Examples: **Redis**, **Memcached**, **Amazon DynamoDB**.

The slide's example:

| Key | Value |
|---|---|
| user1:name | Ali Array |
| user1:address | 123 Street, Someville, ON |
| user2:name | Billie Byte |
| user2:address | 321 Ave. Anytown, ON |

> [!note] How to read the keys
> There are no tables or columns. The "structure" lives inside the key name itself (`user1:name`). The database only knows "give me the value for this key". It can't answer "find all users in Ontario" without you reading every value yourself.

### Wide column store

A [[Wide Column Store]] is a key-value store where each value can hold **multiple "columns"**.

- Different rows may have different sets of columns (*schema-less*).
- Columns can be grouped into **column families**, which the database stores together on disk.
- There are no joins, but it does support an SQL-like query language called **CQL**.

Useful for:
- *Time-series data* (for example IoT device readings, YouTube watch history)
- *High-write, low-read* workloads (lots of data coming in, read less often)

Examples: **Cassandra**, **HBase**.

The slide's diagram shows two column families, `User` and `Address`, each with row keys 1, 2 and 3:

| Row key | User family | Address family |
|---|---|---|
| 1 | Title: Mr, Name: Ali Array | Street: 123 St., City: Someville, Prov: ON, PostalCode: S2D3F4 |
| 2 | Title: Mme., Name: Billie Byte | Street: 321 Ave., City: Anytown, Prov: ON |
| 3 | Name: Charlie Char | City: Noborough, Prov: QC |

The same row key links a row across families. Row 3 has no `Title`, and its address has no `Street` or `PostalCode`. That is allowed: each row carries only the columns it actually has, so nothing is stored as an empty field.

### Document store

A [[Document Store]] is a key-value store with *semi-structured* values.

- Values are usually [[JSON]] data.
- Data is stored in **collections** (similar to tables) of **documents** (similar to rows).
- It is still schema-less: not every document has the same structure.
- All information for a given object is stored inside that object's document.
  - In a relational database, information about one object may be spread across many tables.
  - Normalization doesn't exist in document stores, and neither does its protection, so you get the [[Modification Anomalies|modification problems]] that normalization was designed to prevent.

Useful for applications where reporting (joins) is not important, such as blogs, product catalogs and mobile apps.

Examples: **CouchDB**, **MongoDB**, **Amazon DynamoDB**, **Google's Firebase**.

The slide shows two collections:

```json
// User Collection
{
    "id": "1387536",
    "fullname": "Ali Array",
    "username": "alialiali",
    "address": {
        "street": "123 St.",
        "city": "Someville",
        "prov": "ON"
    }
},
{
    "id": "234842",
    "fullname": "Billie Byte",
    "username": "bbyte",
    "address": {
        "street": "123 St.",
        "city": "Someville"
    },
    "phone": "123.123.1234"
}
```

```json
// Classified Ad Collection
{
    "id": "85893",
    "user": { "username": "alialiali" },
    "title": "Bicycle",
    "description": "Mint condition"
},
{
    "id": "85893",
    "user": { "username": "bbyte" },
    "title": "End table",
    "description": "A few chips in the paint"
}
```

> [!example] What to notice in this example
> - The address is *nested* inside the user document instead of living in a separate `Address` table.
> - Billie's document has a `phone` field and no `prov`; Ali's has no `phone`. Same collection, different shapes. That is what "schema-less" means.
> - Each ad points to its user by `username`, but nothing in the database checks that the user exists.
> - Both ads on the slide share `"id": "85893"`. That is most likely a typo on the slide, but it also shows that nothing forces ids to be unique unless the database or the application enforces it.

### Relational database vs document store

| Table (relational) | Collection (document store) |
|---|---|
| Must be created first | Created by inserting new data |
| Has a schema (each column has a data type and constraints) | No schema |
| One row per [[Primary Key|primary key]] | One value (document) per key |
| Each row has a fixed set of columns | Each document may have any set of attributes |
| Cannot add new columns by inserting data | Can add new attributes by inserting new data |
| Enforced [[Referential Integrity|referential integrity]] between tables | No referential integrity between collections |
| Joins can query data from related tables | No (or very limited) joins in the database |

### Graph database

In a [[Graph Database]], **relationships (edges) are stored as data** instead of as [[Foreign Key|foreign keys]]. It fits situations where the data naturally looks like *nodes connected by edges*:

- Social networks
- Knowledge graphs
- Recommendation engines
- Fraud detection

Examples: **Neo4j**, **DGraph**.

The slide's diagram has three nodes and six edges. Each edge has its own id, a label and sometimes a property (`Since`):

```mermaid
flowchart LR
    A(("1: Alice, age 18"))
    B(("2: Bob, age 22"))
    C(("3: Group Chess"))
    A -->|"100 knows, since 2001/10/03"| B
    B -->|"101 knows, since 2001/10/04"| A
    A -->|"102 is_member, since 2005/7/01"| C
    C -->|"103 Members"| A
    B -->|"105 is_member, since 2011/02/14"| C
    C -->|"104 Members"| B
```

> [!note] Why "edges as data" matters
> In a relational database, "Alice knows Bob since 2001" would be a row in a junction table with two foreign keys, and following a chain like "friends of friends of friends" means one join per step. In a graph database the edge itself is stored with its label and properties, so walking from node to node is the basic operation.

### Search database

A [[Search Database]] is specialized for **fast full-text search**. It automatically generates a [[Full-Text Index|full-text index]] of the data.

Useful for search engines and search suggestions (the "did you mean..." or autocomplete box).

Examples: **Solr**, **Elasticsearch**.

### Summary of the five kinds

| Kind | Data looks like | Good for | Examples |
|---|---|---|---|
| Key-value | key → single value | Caching | Redis, Memcached, DynamoDB |
| Wide column | row key → many columns, grouped in families | Time-series, high-write low-read | Cassandra, HBase |
| Document | key → JSON document, in collections | Blogs, catalogs, mobile apps (no reporting) | CouchDB, MongoDB, DynamoDB, Firebase |
| Graph | nodes + edges stored as data | Social networks, recommendations, fraud detection | Neo4j, DGraph |
| Search | text with automatic full-text index | Search engines, suggestions | Solr, Elasticsearch |

> [!warning] DynamoDB appears twice
> Amazon DynamoDB is listed both as a key-value store and as a document store. That isn't a mistake: some products support more than one model, so a question asking "which type is DynamoDB?" may accept either.

## Hybrid systems

Sometimes it helps to use a **mix of databases** in one application. The slides give two examples:

- A relational database **plus a search database** for better full-text search
- A relational database **plus a key-value store** to cache common requests and responses

```mermaid
flowchart LR
    App[Application] -->|"orders, users, payments"| R[(Relational DB)]
    App -->|"product search box"| S[(Search DB)]
    App -->|"popular pages, repeated queries"| K[(Key-value cache)]
```

### E-commerce example: product attributes

Different kinds of products have their own attributes. A T-shirt has a size, a book has an author and publisher, a phone has a screen size. Shoppers often want to search and filter by these attributes. Building a relational design that handles every possible attribute is painful. There are two classic relational options, and both have problems.

**Option 1: product attributes in individual fields.**

One big `Product` table with a column for every attribute any product could ever have:

```
Product
  ProductId (PK)
  Name
  Description
  Category
  Price
  Size
  Author
  Publisher
  Edition
  Make
  Model
  ScreenSize
  Capacity
  Processor
  Memory
  Storage
  etc....
```

A lot of fields are left **empty** in each row, because most of them belong to other product types. A book row has nothing in `ScreenSize`, `Processor` or `Size`.

**Option 2: product attributes in subset tables.**

A hierarchy of [[Subset Tables|subset tables]], one per kind of product, each sharing `ProductId` as both primary and foreign key:

```mermaid
classDiagram
    Product <|-- ElectronicProduct
    Product <|-- ClothingProduct
    Product <|-- BookProduct
    ElectronicProduct <|-- ComputerProduct
    ElectronicProduct <|-- PhoneProduct
    class Product {
        ProductId PK
        Name
        Description
        Category
        Price
    }
    class ElectronicProduct {
        ProductId PK FK
        Make
        Model
    }
    class ClothingProduct {
        ProductId PK FK
        Brand
        Size
    }
    class BookProduct {
        ProductId PK FK
        Author
        Publisher
        Edition
    }
    class ComputerProduct {
        ProductId PK FK
        Processor
        Memory
        Storage
    }
    class PhoneProduct {
        ProductId PK FK
        ScreenSize
    }
```

No empty fields this time, but it can be **a lot of work to modify** when information requirements change. A new product type means a new table, new keys and new queries.

**Option 3: product attributes in a document store.**

This is less painful. Schema changes are trivial when requirements change, because each product's attributes are just a JSON document. It can also be done *inside* a relational database: many RDBMSs now offer **JSON fields**, which give a flexible schema that can still be queried.

| ProductId | Name | Description | Category | Price | Attributes |
|---|---|---|---|---|---|
| 321 | T-Shirt | ... | 2 | 15.00 | `{ "size": "XL" }` |
| 353 | iPhone | ... | 5 | 650.00 | `{ "make": "Apple", "model": "iPhone 14 Pro Max", "storage": "512GB" }` |

The common columns (`Name`, `Price`, ...) stay normal relational columns. Only the attributes that vary go into the JSON column.

> [!example] What this could look like in PostgreSQL
> The slides don't show code for this, but here is a sketch of the table above using PostgreSQL's `JSONB` type:
> ```sql
> CREATE TABLE product (
>     product_id  INT PRIMARY KEY,
>     name        VARCHAR(100) NOT NULL,
>     description TEXT,
>     category    INT,
>     price       NUMERIC(10,2),
>     attributes  JSONB
> );
>
> INSERT INTO product VALUES
>   (321, 'T-Shirt', '...', 2, 15.00, '{"size": "XL"}'),
>   (353, 'iPhone',  '...', 5, 650.00,
>    '{"make": "Apple", "model": "iPhone 14 Pro Max", "storage": "512GB"}');
>
> -- Filter by an attribute inside the JSON
> SELECT name, price
> FROM product
> WHERE attributes->>'size' = 'XL';
> ```
> The table still has ACID transactions and a primary key, and the attributes column can hold anything. More in the [PostgreSQL JSON types documentation](https://www.postgresql.org/docs/current/datatype-json.html).

## Document store database design

### What stays the same and what changes

Many parts of relational database design are still relevant. Identifying *subjects*, *characteristics* and *relationships* (the same steps from the early weeks of this course) still helps you work out the structure of the data. What changes is the focus:

- **Less** concern about data integrity
- **More** concern about the efficiency of the most common operations

| Relational database | Document store |
|---|---|
| Data is king | Efficiency is king |
| Structure of the data determines the design | Application needs (most common queries) determine the design |
| Rigid schema, hard to change | Flexible schema, trivial to change |
| Data integrity ensured by the RDBMS | Data integrity must be implemented in the application |
| No data redundancy | May have data redundancy (which the application must keep consistent) |
| Completely flexible (but possibly slow) querying | Limited fast querying (the schema design decides which queries are efficient) |
| Joins required to consolidate data | Schema designed so no joins are required |
| Each subject in its own table | Collections may nest subjects depending on application needs |

> [!important] The one sentence to remember
> In relational design you ask *"what is the structure of the data?"*. In document design you ask *"what will the application read most often, and how can one document answer that read?"*.

### Design guidelines

- **Keep the number of collections to a minimum.** For simple apps, sometimes one collection is enough.
- **Embed (nest) data that is typically accessed together.**
- **Be aware of database limits.**
  - Documents may have a size limit.
  - There may be a limit to nesting depth in a document.

### Embedding vs referencing

**[[Embedding]]** means nesting multiple subjects inside one collection. In document stores, embedding is usually preferred unless there is a reason not to.

```json
{
    "_id": "5a9b1b9e3c4d1d0014a5c8d8",
    "first_name": "John",
    "last_name": "Doe",
    "phone_numbers": [
        { "number": "1234567890", "type": "mobile" },
        { "number": "0987654321", "type": "home" }
    ],
    "appointments": [
        { "date": "2018-03-01", "time": "10:00", "location": "123 Main St" },
        { "date": "2018-03-02", "time": "11:00", "location": "456 Main St" }
    ]
}
```

One read gives you the person, all their phone numbers and all their appointments. In a relational design this would be three tables and two joins.

**[[Referencing]]** means putting subjects in separate collections, when the application's usage patterns call for it. Documents in one collection can *reference* documents in another, but **any referential integrity must be implemented by the application**.

```json
// Person collection
{
    "_id": "5a9b1b9e3c4d1d0014a5c8d8",
    "first_name": "John",
    "last_name": "Doe"
}

// Appointment collection
{
    "user_id": "5a9b1b9e3c4d1d0014a5c8d8",
    "date": "2018-03-01",
    "time": "10:00",
    "location": "123 Main St"
},
{
    "user_id": "5a9b1b9e3c4d1d0014a5c8d8",
    "date": "2018-03-02",
    "time": "11:00",
    "location": "456 Main St"
}
```

> [!warning] A reference is not a foreign key
> `user_id` looks like a foreign key, but the database doesn't check it. If you delete John from the Person collection, his appointments stay there pointing at an id that no longer exists. Preventing that is the application's job.

### Relationships in document stores

In a document store, relationships between subjects:

- may be modeled using embedding **or** referencing
- may or may not involve redundant data

The design depends on **application usage patterns**.

```mermaid
flowchart TD
    A[Two related subjects] --> B{Usually accessed together?}
    B -->|Yes| C{Size or nesting limits a problem?}
    C -->|No| D[Embed]
    C -->|Yes| E[Reference]
    B -->|No, each is shown on its own| E
    E --> F[Application must enforce integrity]
    D --> G{Same data embedded in many documents?}
    G -->|Yes| H[Redundant copies: application keeps them consistent]
```

### Example: dog owners

**Primary view: owners with lists of dogs.** The owner becomes the primary subject, and dogs are embedded:

```json
// Owner collection
{
    "name": "John Doe",
    "email": "john@doe.com",
    "dogs": [
        { "name": "Fido", "breed": "Labrador" },
        { "name": "Spot", "breed": "Poodle" }
    ]
}
```

**Both subjects are primary.** An app can also have views where owners and dogs are each shown on their own. Then you make separate collections with document references going both ways:

```json
// Owner collection
{
    "_id": "5a9b1b9e3c4d1d0014a5c8d8",
    "name": "John Doe",
    "dogs": [
        { "_id": "5a9b1b9e3c4d1d0014a5c8d9" },
        { "_id": "5a9b1b9e3c4d1d0014a5c8da" }
    ]
}

// Dog collection
{
    "_id": "5a9b1b9e3c4d1d0014a5c8d9",
    "dog_name": "Fido",
    "dog_breed": "Labrador",
    "owner": { "_id": "5a9b1b9e3c4d1d0014a5c8d8" }
},
{
    "_id": "5a9b1b9e3c4d1d0014a5c8da",
    "dog_name": "Spot",
    "dog_breed": "Poodle",
    "owner": { "_id": "5a9b1b9e3c4d1d0014a5c8d8" }
}
```

**Primary view: dogs with owner info.** The dog becomes the primary subject, and the owner is embedded in each dog:

```json
// Dog collection
{
    "dog_name": "Fido",
    "dog_breed": "Labrador",
    "owner": { "name": "John Doe", "email": "john@doe.com" }
},
{
    "dog_name": "Spot",
    "dog_breed": "Poodle",
    "owner": { "name": "John Doe", "email": "john@doe.com" }
}
```

Notice the **redundant owner data**: John's name and email are stored twice. If John changes his email, the application has to update every one of his dogs. This is exactly the kind of [[Update Anomaly|update problem]] normalization was designed to avoid, accepted here in exchange for fast reads.

| Design | Primary subject | Redundancy | Integrity enforced by |
|---|---|---|---|
| Dogs embedded in owner | Owner | None | Not needed (one document) |
| Separate collections with references | Both | None, but ids are stored on both sides | Application |
| Owner embedded in dog | Dog | Owner info repeated per dog | Application |

### Example: e-commerce

Consider an e-commerce platform with **users**, **products** and **orders**. There are many possible designs depending on how the app is used. The slides show four.

**1. Separate collections, no embedding** (apart from the order items inside each order):

```json
// User collection
{ "id": 1, "name": "John Doe" },
{ "id": 2, "name": "Jane Doe" }

// Product collection
{ "id": 1, "name": "Product 1" },
{ "id": 2, "name": "Product 2" },
{ "id": 3, "name": "Product 3" }

// Order collection
{
    "id": 1,
    "user_id": 1,
    "order_date": "2019-01-01",
    "order_items": [
        { "id": 1, "product_id": 1, "quantity": 1 },
        { "id": 2, "product_id": 2, "quantity": 2 }
    ]
}
```

This is closest to a relational design. Each order points to its user with `user_id` and each item points to its product with `product_id`.

**2. Separate collections, bi-directional referencing.** Same as above, but the user also lists the ids of their orders:

```json
// User collection
{
    "id": 1,
    "name": "John Doe",
    "orders": [ { "id": 1 }, { "id": 21 }, { "id": 43 } ]
},
{ "id": 2, "name": "Jane Doe" }
```

The order still has `user_id`, so you can go from order to user *and* from user to orders without searching the whole Order collection. The application now has to keep both sides in sync.

**3. Separate collections, nested products.** Each order item also copies the product name:

```json
// Order collection
{
    "id": 1,
    "user_id": 1,
    "order_date": "2019-01-01",
    "order_items": [
        { "id": 1, "product_id": 1, "name": "Product 1", "quantity": 1 },
        { "id": 2, "product_id": 2, "name": "Product 2", "quantity": 2 }
    ]
}
```

Showing an order no longer needs a lookup in the Product collection, at the cost of storing the product name twice.

**4. Orders nested in the user collection.** No Order collection at all:

```json
// User collection
{
    "id": 1,
    "name": "John Doe",
    "orders": [
        {
            "id": 1,
            "order_date": "2019-01-01",
            "order_items": [
                { "id": 1, "product_id": 1, "quantity": 1 },
                { "id": 2, "product_id": 2, "quantity": 2 }
            ]
        }
    ]
}

// Product collection
{ "id": 1, "name": "Product 1" },
{ "id": 2, "name": "Product 2" },
{ "id": 3, "name": "Product 3" }
```

One read gets a user and their whole order history. The downside: a user with thousands of orders makes a very large document, which runs into the size limits mentioned in the guidelines.

| Design | Collections | Best when the app mostly... |
|---|---|---|
| 1. Separate, no embedding | User, Product, Order | Works with orders on their own |
| 2. Bi-directional references | User, Product, Order | Goes from user to orders and from order to user |
| 3. Nested product names | User, Product, Order | Displays orders with product names, without extra lookups |
| 4. Orders inside users | User, Product | Shows "my account / my orders" pages |

> [!tip] There is no single right answer
> Every one of these designs is valid. The exam-style question is usually "given *this* usage pattern, which design fits best and why?". Always justify with what the application reads most often.

## Summary

- Relational databases are usually the best general-purpose database option.
- Different kinds of NoSQL databases have specific scenarios where they excel, in exchange for certain data integrity trade-offs.
- Applications may combine relational and non-relational databases to get their work done.
- The design of a document store database is largely determined by application usage patterns.

Further reading:
- [GeeksforGeeks: Introduction to NoSQL](https://www.geeksforgeeks.org/introduction-to-nosql/)
- [GeeksforGeeks: ACID properties in DBMS](https://www.geeksforgeeks.org/acid-properties-in-dbms/)
- [MongoDB: Embedded vs referenced data models](https://www.mongodb.com/docs/manual/data-modeling/)
- [PostgreSQL: JSON types](https://www.postgresql.org/docs/current/datatype-json.html)

## Exercises

### Exercise 1 (Direct application)
A small bakery wants a point-of-sale system for its two stores, with about 5,000 customers and a few gigabytes of sales history. A developer suggests Cassandra "because NoSQL is faster". Based on the lecture, which kind of database should they use, and why?

> [!success]- Answer key
> A **relational database**. The slides list point-of-sale systems and small eCommerce stores as typical scenarios where relational databases work well, even with millions of users or terabytes of data. NoSQL pays off only at very large scales, where enforcing data integrity becomes a performance bottleneck. The bakery is nowhere near that scale, and it needs ACID guarantees for sales and payments. Choosing Cassandra would give up integrity and flexible SQL reporting with nothing gained.

### Exercise 2 (Direct application)
Match each scenario to the kind of NoSQL database that fits best: (a) storing temperature readings sent every second by 50,000 sensors, rarely read; (b) "people you may know" suggestions in a social app; (c) an autocomplete search box on a news website; (d) storing the result of a slow, popular query so it can be returned instantly; (e) a blog where each post has a different set of fields.

> [!success]- Answer key
> - (a) **Wide column store** (e.g. Cassandra). Time-series data with high writes and low reads is exactly the use case on the slide.
> - (b) **Graph database** (e.g. Neo4j). People are nodes, friendships are edges, and recommendations come from walking the edges. Social networks and recommendation engines are both on the slide.
> - (c) **Search database** (e.g. Elasticsearch). It builds a full-text index automatically and is meant for search suggestions.
> - (d) **Key-value store** (e.g. Redis). Caching is the main use: the query result is stored under a key and read with a fast lookup.
> - (e) **Document store** (e.g. MongoDB). Schema-less JSON documents, and blogs are a listed example.

### Exercise 3 (Direct application)
For each statement, say whether it describes ACID or BASE: (a) "a read may return data that is a few seconds old"; (b) "if the server crashes right after a commit, the change is still there"; (c) "data may change without anyone sending a new write"; (d) "a transfer either fully happens or doesn't happen at all".

> [!success]- Answer key
> - (a) **BASE**, basic availability: reads may not see the latest writes.
> - (b) **ACID**, durability: completed operations survive catastrophic failure.
> - (c) **BASE**, soft state: data changes as eventual consistency catches up in the background.
> - (d) **ACID**, atomicity: each operation completes or fails as a unit.

### Exercise 4 (Applied variation)
An online store sells books, shoes and laptops, and plans to add furniture and groceries next year. Compare the three ways from the lecture of storing product-specific attributes, and recommend one.

> [!success]- Answer key
> - **Individual fields** in one `Product` table: every new product type adds more columns, and most fields in each row stay empty (a shoe has no `Author` or `Processor`). Adding furniture means altering the table again.
> - **Subset tables** (`BookProduct`, `ClothingProduct`, `ComputerProduct`, ...): no empty fields, but each new product type needs a new table, keys and query changes. The slides call this a lot of work to modify as requirements change.
> - **Document style / JSON attributes**: common fields (name, price, category) stay as normal columns, and the varying attributes go in a JSON column or document. Adding furniture just means inserting products with new attribute names.
>
> Recommendation: the **JSON attributes** approach, since the store expects new product types and the slides say schema changes are trivial this way. It can even live inside the relational database (e.g. PostgreSQL JSON fields), so orders and payments keep ACID transactions.

### Exercise 5 (Applied variation)
A recipe app has two subjects: `Recipe` and `Ingredient line` (e.g. "2 cups flour"). The app's only screen shows one recipe with all its ingredient lines. Ingredient lines are never shown on their own. Design the document structure and justify it with the lecture's guidelines.

> [!success]- Answer key
> Use **one collection** (`Recipe`) and **embed** the ingredient lines as an array:
> ```json
> {
>     "_id": "r1",
>     "title": "Pancakes",
>     "ingredients": [
>         { "quantity": "2 cups", "item": "flour" },
>         { "quantity": "1", "item": "egg" }
>     ]
> }
> ```
> Justification: keep the number of collections to a minimum (one is enough for a simple app); embed data that is typically accessed together (the screen always shows a recipe with its ingredients); embedding is preferred unless there is a reason not to. Ingredient lists are short, so size and nesting limits aren't an issue. One read answers the only screen in the app, with no joins.

### Exercise 6 (Applied variation)
Look again at the "owner embedded in dog" design from the lecture. John Doe owns Fido and Spot and changes his email to `jd@newmail.com`. What has to happen, who is responsible for it, and what goes wrong if it only half happens?

> [!success]- Answer key
> John's email is stored **inside every dog document** he owns, so both the Fido and Spot documents must be updated. There is no RDBMS enforcing consistency, so the **application** is responsible: it has to find every dog whose owner is John and update each one. If it updates Fido but not Spot (a bug, or a crash in the middle), the database now shows two different emails for the same person. That's an update anomaly, the same problem normalization prevents in relational design. The lecture's table says this directly: a document store "may have data redundancy (which must be kept consistent by the application)".

### Exercise 7 (Challenge)
A music streaming service has users and playlists. Most of the time the app shows "my playlists" for the logged-in user. But there's also a popular "public playlists" page where playlists are browsed and searched on their own, without the owner. Using the e-commerce designs from the lecture as a model, propose a design and explain the trade-off.

> [!success]- Answer key
> Both subjects are primary, so this resembles the **bi-directional referencing** design (and the "both subjects primary" dog-owner example):
> - `User` collection: user info plus an array of playlist ids (`"playlists": [{ "id": 7 }, { "id": 12 }]`) for the fast "my playlists" view.
> - `Playlist` collection: each playlist as its own document with `user_id`, title and tracks, so the public page can list and filter playlists directly.
>
> Optionally, copy the owner's display name into each playlist (like the nested product names design) so the public page doesn't need a second lookup. That copy is redundant and the application must update it when a user renames themselves.
>
> Trade-off: embedding playlists inside users (like "orders nested in user") would make "my playlists" a single read, but browsing public playlists would mean digging through every user document. Separate collections serve both views, at the cost of the application keeping both sides of the references in sync. For the search on the public page, a hybrid setup with a **search database** would also fit the lecture's examples.

### Exercise 8 (Challenge)
A bank is building a mobile app. Account balances and transfers must always be correct. The app also has a "recent activity" screen that is read millions of times a day, and a help-centre article search. Design a hybrid system using the lecture's ideas and explain which database handles what.

> [!success]- Answer key
> - **Relational database** for accounts, balances and transfers. Money needs ACID: atomicity (a transfer can't half happen), consistency (no breaking balance rules), isolation and durability. BASE's "reads may not see the latest writes" and "writes may be discarded" are unacceptable for balances.
> - **Key-value store** (e.g. Redis) as a cache for the "recent activity" screen. It matches the slide example "relational database plus key-value store to cache common requests/responses". Showing activity that is a few seconds old is acceptable for a summary screen, and it takes millions of reads off the relational database. Balance-changing operations still go to the relational database.
> - **Search database** (e.g. Elasticsearch) for help-centre articles, matching "relational database plus search database for better full-text search".
>
> This follows the summary: relational is the general-purpose core, and NoSQL databases are added where they excel and their integrity trade-off is acceptable.

## Feynman practice

Write the answers in your own words. Don't look at the note while writing step 1.

### Feynman: Why relational databases hit a wall with Big Data

- [ ] **1. Explain it as if to a 12-year-old.** A school library has one librarian who checks every book in and out perfectly. Then the town grows to a million readers. Why can't you just hire a faster librarian forever? What goes wrong when you hire ten librarians in ten buildings who all need the same list of who has which book? Connect this to vertical vs horizontal scaling.
- [ ] **2. Find the gaps.** Reread what you wrote. Mark with `[?]` any word a 12-year-old wouldn't understand (for example "horizontal scaling", "join", "denormalization", "performance bottleneck").
- [ ] **3. Go back to the source and simplify.** For each `[?]`, write an analogy or example. Why does normalization, which made data easy to query in Week 9, become a problem here?
- [ ] **4. Organize and test.** Rewrite the explanation in 3 to 5 sentences. Could you explain to a classmate in 2 minutes why Amazon and Netflix built NoSQL systems?

### Feynman: ACID vs BASE

- [ ] **1. Explain it as if to a 12-year-old.** Compare a bank teller who won't let you leave until your deposit is fully recorded with a group chat where your message shows up for some friends a few seconds before others. Which one is ACID and which is BASE? What does each one give up?
- [ ] **2. Find the gaps.** Mark with `[?]` terms like "atomicity", "isolation", "durability", "soft state", "eventual consistency".
- [ ] **3. Go back to the source and simplify.** For each `[?]`, give a concrete example. Why do the slides say maintaining ACIDity slows operations down?
- [ ] **4. Organize and test.** Rewrite in 3 to 5 sentences. Can you say which one PostgreSQL with JSON fields gives you, and why the slide calls that "having it all"?

### Feynman: The five kinds of NoSQL databases

- [ ] **1. Explain it as if to a 12-year-old.** Pick an everyday object for each kind: a coat-check ticket (key-value), a filing cabinet where each folder can hold different papers (document), a friendship map drawn with strings between photos (graph), a book's index at the back (search). What would you pick for a wide column store, and why?
- [ ] **2. Find the gaps.** Mark with `[?]` terms like "column family", "schema-less", "edge", "full-text index", "caching".
- [ ] **3. Go back to the source and simplify.** For each `[?]`, use the slide examples (the `user1:name` table, the User/Address column families, the Alice/Bob/Chess graph). Why does the key-value example put the structure inside the key name?
- [ ] **4. Organize and test.** Rewrite in 3 to 5 sentences, giving one "useful for" scenario per kind. Can you name two example products for each without looking?

### Feynman: Designing a document store

- [ ] **1. Explain it as if to a 12-year-old.** You're packing a school bag. Do you pack by "all books in one bag, all pencils in another" (organized by type) or by "everything I need for Monday in one bag" (organized by how you'll use it)? Which one is relational design, and which is document design?
- [ ] **2. Find the gaps.** Mark with `[?]` terms like "usage pattern", "primary subject", "redundancy", "referential integrity".
- [ ] **3. Go back to the source and simplify.** For each `[?]`, use the comparison table ("data is king" vs "efficiency is king"). Why does the application, not the database, become responsible for integrity?
- [ ] **4. Organize and test.** Rewrite in 3 to 5 sentences. Can you list the three design guidelines from memory?

### Feynman: Embedding vs referencing

- [ ] **1. Explain it as if to a 12-year-old.** Writing your best friend's phone number directly on every party invitation, versus writing "see the class contact list, entry 14". Which is embedding and which is referencing? What happens to each when your friend gets a new number?
- [ ] **2. Find the gaps.** Mark with `[?]` terms like "nest", "reference", "bi-directional", "primary view".
- [ ] **3. Go back to the source and simplify.** For each `[?]`, use the dog owner example. Why does making the dog the primary subject create redundant owner data, while making the owner primary does not?
- [ ] **4. Organize and test.** Rewrite in 3 to 5 sentences. Given a new app (say, teachers and courses), could you decide in 2 minutes whether to embed or reference, and justify it?

## Flashcards

Copy the block below into a `.txt` file and import it into Anki (File > Import), mapping column 1 to Front, column 2 to Back, and column 3 to Tags.

```
#separator:tab
#html:false
#tags column:3
What does NoSQL stand for?	Not-only SQL: databases that do not rely on the relational model.	csd216 week-10
At what point do relational databases stop being enough?	At very large scales of operation, where enforcing data integrity becomes a performance bottleneck.	csd216 week-10
What is vertical scaling?	Handling more load with better hardware (a faster, bigger single server).	csd216 week-10
What is horizontal scaling?	Handling more load with more hardware (adding servers and spreading data across them).	csd216 week-10
Why is horizontal scaling hard for an RDBMS?	Distributing data across multiple servers while keeping it consistent is difficult.	csd216 week-10
Why does normalization make Big Data queries slow?	Normalized data must be recombined with joins, and joins are expensive on large volumes of data.	csd216 week-10
What are NoSQL databases not useful for, and what are they very useful for?	Not useful for arbitrary analysis with SQL; very useful for handling Big Data.	csd216 week-10
What does Atomicity mean in ACID?	Each operation completes or fails as a unit.	csd216 week-10
What does Isolation mean in ACID?	Concurrent operations leave the database in the same state as if they had run one after another.	csd216 week-10
What does Durability mean in ACID?	Completed operations remain even after catastrophic failure, usually by writing data to disk.	csd216 week-10
What do NoSQL databases sacrifice ACID in exchange for?	Greater scalability (speed and volume).	csd216 week-10
What does BASE stand for?	Basic Availability, Soft state, Eventual consistency.	csd216 week-10
What is eventual consistency?	After some amount of time, reads become consistent with all writes.	csd216 week-10
What is soft state in BASE?	Data may change without user input, because of eventual consistency.	csd216 week-10
Which database offers flexible JSON support alongside strict ACID transactions?	PostgreSQL (a highly extensible object-relational database).	csd216 week-10
What is a key-value store mainly useful for?	Caching: a fast key lookup replaces an expensive, commonly run query. Examples: Redis, Memcached, DynamoDB.	csd216 week-10
What is a column family in a wide column store?	A group of columns that the database stores together on disk.	csd216 week-10
What query language does a wide column store like Cassandra support?	CQL, an SQL-like language (but with no joins).	csd216 week-10
What workloads suit a wide column store?	Time-series data (IoT readings, watch history) and high-write, low-read workloads. Examples: Cassandra, HBase.	csd216 week-10
In a document store, what are the equivalents of tables and rows?	Collections (like tables) of documents (like rows), usually JSON.	csd216 week-10
How does a graph database store relationships?	As data (edges with labels and properties) instead of as foreign keys.	csd216 week-10
Name two use cases for a graph database.	Social networks, knowledge graphs, recommendation engines, fraud detection (any two). Examples: Neo4j, DGraph.	csd216 week-10
What does a search database generate automatically?	A full-text index, for fast full-text search. Examples: Solr, Elasticsearch.	csd216 week-10
Give two hybrid system examples from the lecture.	Relational DB + search DB for full-text search; relational DB + key-value store to cache common requests/responses.	csd216 week-10
What is the problem with storing all product attributes as individual fields in one Product table?	Most fields are left empty in each row because they belong to other product types.	csd216 week-10
What is the problem with storing product attributes in subset tables?	It is a lot of work to modify as information requirements change.	csd216 week-10
In document store design, what determines the design?	Application needs: the most common queries and usage patterns.	csd216 week-10
Who enforces data integrity in a document store?	The application, not the database.	csd216 week-10
What is embedding in a document store?	Nesting multiple subjects within one collection (one document).	csd216 week-10
When is embedding preferred over referencing?	By default, unless there is a reason not to (e.g. both subjects need their own views, or size/nesting limits).	csd216 week-10
What must the application do when documents reference each other?	Implement any referential integrity itself.	csd216 week-10
Name the three document store design guidelines.	Keep collections to a minimum; embed data accessed together; be aware of size and nesting depth limits.	csd216 week-10
Why does the "dog as primary subject" design have redundant data?	The owner's info is embedded in every dog document, so it repeats for each dog the owner has.	csd216 week-10
```

## Tags

#databases #nosql #bigdata #acid #base #eventual_consistency #key_value_store #wide_column_store #document_store #graph_database #search_database #hybrid_systems #json #postgresql #embedding #referencing #database_design #datamodeling #CSD216
