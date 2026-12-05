# What this lecture is about

In Lab 3 the stock price simulation moved into an [[Express]] back end. The front end now **polls** `GET /prices` every `refreshRate` milliseconds, and the server changes prices at random moments whether anyone asks or not.

The lecture starts from one question: **when `fetch('/prices')` runs, what actually happens?** The answer goes down through several layers of protocols ([[IP Address|IP]], [[TCP]], [[TLS]], [[HTTP]]) and then back up to the question of how a server can tell the browser that something changed ([[Polling]], [[Long Polling]], [[Server-Sent Events]] and [[WebSockets]]).

By the end you should be able to:

- describe the **layers** of a web request (IP, TCP, TLS, HTTP) and map them onto the [[OSI Model]]
- explain **IP addresses**, **ports** and **sockets**, and compare TCP with [[UDP]]
- read and write HTTP **requests** and **responses**: methods, status codes, headers, bodies
- build JSON endpoints in Express and call them with `fetch` and `curl`
- inspect web traffic with [[DevTools]], `curl -v` and `nc`
- explain what [[HTTPS]] adds, and what it doesn't
- compare polling, long polling, SSE and WebSockets, and pick one for a given scenario

```mermaid
mindmap
  root((How web apps communicate))
    Layers
      IP: addresses, routing
      TCP: reliable byte stream
      TLS: encryption
      HTTP: meaning
    HTTP
      Requests and responses
      Methods
      Status codes
      Headers
    Express
      Routes
      Route parameters
      POST bodies
    HTTPS
      What TLS gives
      Certificates
      What it won't fix
    Real-time
      Polling
      Long polling
      SSE
      WebSockets
```

# The journey of a request

Loading one URL uses **several protocols**, and each one solves one problem. A lot has to happen before the server even sees `GET /prices`.

When the browser loads `https://stocks.example.com/prices`:

1. **[[DNS]]** turns the host name (`stocks.example.com`) into an IP address.
2. **TCP** opens a connection to that address and port.
3. **TLS** secures the connection (HTTPS only).
4. The browser sends an **HTTP request**.
5. The server sends an **HTTP response**.
6. The browser uses the response: it renders it, or hands it to your JavaScript.

The slide's sequence diagram shows the same steps on the wire:

```mermaid
sequenceDiagram
    participant B as Browser
    participant D as DNS server
    participant S as Server
    B->>D: IP address of stocks.example.com?
    D-->>B: 203.0.113.10
    Note over B,S: TCP handshake
    B->>S: SYN
    S-->>B: SYN-ACK
    B->>S: ACK
    Note over B,S: TLS handshake (HTTPS only)
    B->>S: hello, supported ciphers
    S-->>B: certificate, key share
    Note over B,S: HTTP, inside the encrypted connection
    B->>S: GET /prices
    S-->>B: 200 OK + JSON
```

## The layers

> [!important] Each layer solves one problem
> | Layer | Its job |
> |---|---|
> | **HTTP** | methods, paths, headers, status codes |
> | **TLS** | encryption, integrity, server identity |
> | **TCP** | a reliable, ordered byte stream |
> | **IP** | addresses and routing |

- Each layer **uses the one below** it and hides it from the one above.
- Your Express code only ever sees **HTTP**. It never deals with packets or handshakes.
- **DNS** is a separate lookup that happens before the connection.
- **HTTP/3** swaps TCP for [[QUIC]] (more on that near the end).

```mermaid
flowchart TD
    A["HTTP: methods, paths, headers, status codes"] --> B["TLS: encryption, integrity, server identity"]
    B --> C["TCP: reliable, ordered byte stream"]
    C --> D["IP: addresses and routing"]
```

## OSI vs TCP/IP

The **[[OSI Model]]** is a 7-layer reference model often used in textbooks. The **TCP/IP model** is the simpler 4-layer model the internet actually follows. This table maps one to the other and shows where each topic from the lecture fits:

| OSI layer | TCP/IP layer | In this lecture |
|---|---|---|
| 7 Application | Application | HTTP, SSE, WebSockets, DNS |
| 6 Presentation | Application | JSON, UTF-8 text, TLS encryption |
| 5 Session | Application | TLS sessions, long-lived connections |
| 4 Transport | Transport | TCP, UDP, ports |
| 3 Network | Internet | IP addresses, routing |
| 2 Data link | Link | Ethernet, Wi-Fi |
| 1 Physical | Link | cables, radio |

- TCP/IP folds OSI layers 5 to 7 into **Application**, and layers 1 and 2 into **Link**.
- **TLS** doesn't fit neatly. It sits between TCP and HTTP, which is roughly OSI 5 to 6.
- The operating system and hardware handle the **Link** layer. As web developers we never touch it.

> [!tip]
> To remember the TCP/IP model from the bottom up: **Link** moves bits over a wire or radio, **Internet** finds the machine, **Transport** finds the program, **Application** decides what the bytes mean.

# IP and TCP: getting bytes from one program to another

Your laptop and the server may be thousands of kilometres apart. Two protocols get the bytes there.

## IP: addresses and packets

> [!note] IP address
> An **[[IP Address|IP address]]** identifies a machine so the network can route data to it, e.g. `142.250.72.110`.

- `127.0.0.1` is the **loopback** address: it always means *this machine*, also called `localhost`. That's why `http://localhost:8080` reaches the server running on your own laptop.
- Data travels in **packets**. Routers forward each packet **hop by hop** toward its destination.
- IP is **best effort**. Packets can be lost, duplicated, or arrive out of order.

> [!important]
> IP makes no promises. Fixing that is TCP's job.

## Ports and sockets

An IP address gets data to the right *machine*. A machine runs many programs at once, so something else has to pick the right *program*.

> [!note] Port and socket
> - A **port** is a number from 0 to 65535 that identifies one program on a machine.
> - A **socket** is one endpoint of a connection: **IP address + port**.

Common ports:

| Port | Used by |
|---|---|
| `80` | HTTP |
| `443` | HTTPS |
| `22` | SSH |
| `8080` | our labs |

The server **listens** on a known port. The operating system gives the client a **random** port for its side. One connection looks like this:

```
browser  192.168.1.20:52114  ⇄  10.0.0.5:8080  Express
```

A connection is identified by **both** endpoints together. Each browser connection has a different client IP and port pair, so one server port (like `8080`) can hold thousands of connections at the same time.

> [!example] Analogy
> The IP address is the street address of an apartment building. The port is the apartment number. A socket is one specific address + apartment number.

## Who's listening?

`app.listen(8080)` asks the operating system to send all traffic arriving on port 8080 to your program. Only **one** program can listen on a given port at a time. If another program already has it, Node crashes with:

```
Error: listen EADDRINUSE: address already in use :::8080
```

To find out who has the port:

```bash
# macOS / Linux
lsof -i :8080

# Windows
netstat -ano | findstr :8080
```

> [!warning] Common cause
> Most of the time the program holding the port is **your own server**, still running in another terminal. Stop it (Ctrl+C) before starting it again.

## TCP: reliable delivery

**[[TCP]]** builds a reliable connection on top of unreliable IP.

- **Handshake:** `SYN` → `SYN-ACK` → `ACK`, before any data moves. The client asks to connect (SYN), the server agrees and asks back (SYN-ACK), and the client confirms (ACK).
- **Reliable:** the receiver acknowledges the data it gets; lost data is resent.
- **Ordered:** bytes arrive in the order they were sent.
- **Flow and congestion control:** TCP slows down instead of flooding the network.
- Node and the operating system do all of this for you. You never write a handshake in Express.

> [!important]
> TCP has no idea what a URL is. It only moves bytes. Giving those bytes a meaning is HTTP's job.

## TCP vs UDP

**[[UDP]]** is the other transport protocol. It skips almost everything TCP does.

| | TCP | UDP |
|---|---|---|
| Connection | handshake first | none: just send |
| Reliability | lost data is resent | lost data is gone |
| Ordering | guaranteed | not guaranteed |
| Unit of data | a **stream** of bytes | separate **datagrams** |
| Overhead | higher | lower |
| Used by | HTTP/1.1, HTTP/2, WebSockets, SSH | DNS, video calls, games, QUIC (HTTP/3) |

UDP suits data that is **useless if late**. In a video call, a resent video frame would arrive too late to show, so there's no point waiting for it. It's better to skip it and show the next one.

## Bytes, not messages

TCP delivers a **stream**. It doesn't keep message boundaries. What you send as two separate messages can arrive split in different places:

```
sent:      "GET /prices ..."   "GET /data ..."
received:  "GET /pri"   "ces ...GET /da"   "ta ..."
```

So **every protocol built on TCP must mark where a message ends**. You'll see three ways of doing this in this lecture:

| Protocol | How it marks the end of a message |
|---|---|
| HTTP | the `Content-Length` header |
| SSE | a blank line |
| WebSockets | **frames** with a length |

# HTTP: a text conversation over a TCP connection

TCP only delivers bytes. **[[HTTP]]** is the agreement about what those bytes mean.

## HTTP is just text

You can prove it by skipping the browser completely. `nc` (netcat) opens a raw TCP connection, and you type the request by hand:

```
$ nc -C localhost 8080
GET /prices HTTP/1.1
Host: localhost
                              ← blank line: end of request
```

No browser and no `fetch`: just bytes over TCP that **follow the HTTP format**. The server answers because the text is laid out the way HTTP expects. (The `-C` flag makes `nc` send the `\r\n` line endings HTTP requires.)

## Anatomy of a request

```http
POST /watchlist HTTP/1.1
Host: localhost:8080
Content-Type: application/json
Content-Length: 18

{"symbol":"AAPL"}
```

| Part | What it holds |
|---|---|
| **Request line** | method (`POST`), path with an optional `?query` (`/watchlist`), version (`HTTP/1.1`) |
| **Headers** | `Name: value` metadata, one per line |
| **Blank line** | marks the end of the headers |
| **Body** (optional) | the data; its length is given by `Content-Length` |

## Anatomy of a response

```http
HTTP/1.1 200 OK
Content-Type: application/json; charset=utf-8
Content-Length: 42

{"AAPL":187.42,"MSFT":402.13,"NVDA":118.9}
```

- **Status line:** version, **status code** (`200`), reason phrase (`OK`).
- Then **headers**, then a **blank line**, then the **body**.
- `Content-Type` tells the receiver how to read the body.

> [!warning] HTTP is not HTML
> HTTP is the transport format. The body can be HTML, JSON, an image, a file, or anything else. `Content-Type` says which.

```mermaid
flowchart LR
    A[Start line] --> B[Headers]
    B --> C[Blank line]
    C --> D["Body (optional)"]
```

## HTTP methods

| Method | Typical use | Safe | Idempotent | Stock example |
|---|---|---|---|---|
| `GET` | read | yes | yes | all prices |
| `POST` | create | no | no | add to watchlist |
| `PUT` | replace | no | yes | replace watchlist |
| `PATCH` | update part | no | no | change an alert |
| `DELETE` | remove | no | yes | remove `AAPL` |

> [!warning]
> These are **conventions your code must honour**. Express doesn't enforce them. Nothing stops you from writing a `GET` route that deletes data, so the discipline is on you.

## Safe and idempotent

> [!note] Definitions
> - **Safe:** the request changes nothing on the server. Because of that, browsers may **prefetch** and **cache** it.
> - **Idempotent:** sending the request twice has the **same effect** as sending it once. Because of that, it's safe to **retry** after a network error.

> [!example]
> - `DELETE /watchlist/AAPL` twice: AAPL is still just gone. Same final state.
> - `POST /orders` twice: **two** orders. Each request creates something new.

> [!important]
> Never change data in a `GET` handler. A browser or proxy might prefetch, cache, or repeat it without the user doing anything.

## Status codes

| Class | Meaning | Common codes |
|---|---|---|
| `1xx` | informational | `101 Switching Protocols` (used by WebSockets) |
| `2xx` | success | `200 OK`, `201 Created`, `204 No Content` |
| `3xx` | look elsewhere | `301 Moved`, `304 Not Modified` |
| `4xx` | **client** error | `400 Bad Request`, `401 Unauthorized`, `403 Forbidden`, `404 Not Found` |
| `5xx` | **server** error | `500 Internal Server Error`, `503 Unavailable` |

- The status says **what happened**; the body can explain **why**.
- `401`: "who are you?" (not logged in). `403`: "we know who you are, but no" (logged in, not allowed).

> [!tip]
> 4xx means the *client* sent something wrong, so retrying the same request won't help. 5xx means the *server* failed, so a retry later might work.

## Headers

Headers are **metadata** about the message.

| Header | Meaning |
|---|---|
| `Content-Type` | how to read **this** body (e.g. `application/json`) |
| `Accept` | what formats the client **wants back** |
| `Content-Length` | how many bytes of body follow |
| `Authorization` | credentials or a token |
| `Cache-Control` | whether and how long to cache |
| `Cookie` / `Set-Cookie` | state the browser stores and sends back |

> [!warning]
> The client controls every header it sends. Anyone can write a request with `curl` or `nc` and put whatever they like in it, so **don't trust headers blindly**.

> [!tip] `Content-Type` vs `Accept`
> `Content-Type` describes the body *in this message*. `Accept` describes what the client would like in the *response*.

## Stateless HTTP

- HTTP is **stateless**: each request stands alone. The protocol doesn't remember the previous request.
- Apps still remember users with **[[Cookies|cookies]]**, **tokens** and a **database**.
- For example, the browser sends a session cookie with each request, and the server uses it to look the session up.

> [!important]
> A stateless *protocol* is different from a stateless *application*. The memory lives in your app (cookies, tokens, database), outside HTTP itself.

## See it yourself: DevTools

1. Open the stock ticker, then **DevTools → Network**.
2. Watch the `/prices` requests pile up. That's your polling loop.
3. Click one request:
   - **Headers:** method, status, request and response headers
   - **Preview / Response:** the JSON body
   - **Timing:** DNS, connecting, TLS, waiting for the server, downloading (the journey of a request, measured)
4. Filter by **Fetch/XHR** to hide the static files (HTML, CSS, images).

## See it yourself: `curl -v`

```
$ curl -v http://localhost:8080/prices
*   Trying 127.0.0.1:8080...
* Connected to localhost (127.0.0.1) port 8080
> GET /prices HTTP/1.1
> Host: localhost:8080
> Accept: */*
>
< HTTP/1.1 200 OK
< Content-Type: application/json; charset=utf-8
< Content-Length: 1187
<
{"AAPL":187.42,"MSFT":402.13,...}
```

| Prefix | Meaning |
|---|---|
| `*` | connection info (TCP) |
| `>` | what we sent |
| `<` | what came back |

The lone `>` and `<` lines are the blank lines that end the headers.

# HTTP in Express

[[Express]] turns HTTP requests into function calls. A route handler gets to see the method, path, parameters, headers and body of the request.

## Express routes

```javascript
import express from 'express';
import { stocks } from './data/data.js';
import { getPriceSnapshot } from './data/prices.js';

const app = express();
app.use(express.static('static'));      // the front end

app.get('/data', (req, res) => res.json(stocks));
app.get('/prices', (req, res) => res.json(getPriceSnapshot()));

app.listen(8080);
```

- **Method + path** picks the handler: `app.get('/prices', ...)` only runs for `GET /prices`.
- `req` is the incoming request; `res` is used to build the response.
- `res.json()` serializes the data to JSON text and sets the `Content-Type` header for you.
- `express.static('static')` serves the front-end files (HTML, CSS, JS) from the `static` folder.

## Route parameters

```javascript
app.get('/prices/:symbol', (req, res) => {
    const symbol = req.params.symbol.toUpperCase();
    const prices = getPriceSnapshot();

    if (!(symbol in prices)) {
        return res.status(404)
                  .json({ error: `Unknown symbol: ${symbol}` });
    }
    res.json({ stock: symbol, value: prices[symbol] });
});
```

- `:symbol` matches one path segment: `/prices/aapl` gives `req.params.symbol === 'aapl'`.
- An unknown symbol is a **missing resource**, so the status is `404`, and the body says why.
- The `return` stops the handler. Without it, the code would go on to call `res.json()` a second time, and sending a second response throws an error.

## Accepting data: POST

```javascript
app.use(express.json());                // parse JSON bodies
const watchlist = new Set();

app.post('/watchlist', (req, res) => {
    const symbol = req.body?.symbol;
    const known = symbol in getPriceSnapshot();
    if (typeof symbol !== 'string' || !known) {
        return res.status(400).json({ error: 'unknown symbol' });
    }
    watchlist.add(symbol);
    res.status(201).json([...watchlist]);
});
```

- `express.json()` is middleware that reads the body and puts the parsed object on `req.body`. It only does this when the request's `Content-Type` is JSON.
- `req.body?.symbol` uses optional chaining, so a missing body gives `undefined` instead of crashing.
- **Validate everything**: `400` for bad input, `201 Created` when something new was made.
- `[...watchlist]` turns the `Set` into an array, because `JSON.stringify` can't serialize a `Set` directly.

## Testing with `curl`

```bash
curl http://localhost:8080/prices/AAPL

curl -X POST http://localhost:8080/watchlist \
     -H "Content-Type: application/json" \
     -d '{"symbol":"AAPL"}'
```

| Flag | Does |
|---|---|
| `-X` | sets the method |
| `-H` | adds a header |
| `-d` | sends a body |
| `-i` | shows the status line and headers in the output |

The slide asks two questions about this; they're answered in Exercise 3 below.

## Calling it with `fetch`

```javascript
const response = await fetch('/watchlist', {
    method: 'POST',
    headers: { 'Content-Type': 'application/json' },
    body: JSON.stringify({ symbol: 'AAPL' }),
});

if (!response.ok) {
    const { error } = await response.json();
    throw new Error(`HTTP ${response.status}: ${error}`);
}
const watchlist = await response.json();
```

This is the browser version of the `curl` command above: same method, same header, same body. (See [[Week 4 - Promises and Async Await]] for `await`.)

> [!warning] `fetch` and error statuses
> - `fetch` **rejects** only when there's no response at all (network down, server stopped).
> - A `404` or `500` is still a response, so the Promise **resolves**. You must check `response.ok` or `response.status` yourself.

```mermaid
flowchart TD
    A["await fetch(...)"] --> B{Got any response?}
    B -->|No: network down| C[Promise rejects]
    B -->|Yes| D{response.ok?}
    D -->|"Yes (200-299)"| E[Use the data]
    D -->|"No (e.g. 404, 500)"| F[Handle the error yourself]
```

## Exercise from the slides: trace it

A user clicks **Add to watchlist** for AAPL. The slide lists the steps out of order and asks where each one happens. The full order and answer are in Exercise 1 below.

## Recap so far

- **TCP** moves a reliable, ordered stream of bytes between ports.
- **HTTP** gives those bytes meaning: requests and responses.
- **Express** maps HTTP requests to JavaScript handlers.

Everything sent so far was **plain text**, which raises the next question: who else can read it?

# HTTPS

Plain HTTP can be **read and changed** by anyone on the path between you and the server. On café Wi-Fi, other people on the same network (or whoever runs the router) could read your `POST /login`, password included.

## HTTP vs HTTPS

- **HTTP** defines requests and responses.
- **[[HTTPS]]** is HTTP sent **inside a [[TLS]] connection**.
- The methods, paths, headers and status codes stay the same. Only the transport changes.
- Default ports: `80` for HTTP, `443` for HTTPS.
- Use HTTPS for every real deployment, even a "simple" form or API.

## What TLS gives us

> [!important] Three guarantees
> 1. **Confidentiality:** people on the network can't read the traffic.
> 2. **Integrity:** if someone tampers with the traffic, it is detected.
> 3. **Authentication:** the browser can check that the server holds a **certificate** for this host name, signed by an authority it trusts.

## What TLS does NOT prove

> [!warning]
> - That the site is honest, or that its code is safe. A scam site can have a valid certificate.
> - Who the **user** is. That's your app's login system.

## The TLS handshake

1. The browser opens a TCP connection to port `443`.
2. They agree on a TLS version and cipher (encryption method).
3. The server sends its **certificate**.
4. The browser checks the certificate and the host name.
5. Both sides derive shared **session keys**.
6. HTTP travels inside the encrypted connection.

**Public-key** cryptography is used to authenticate the server and agree on keys. Then fast **symmetric** encryption (both sides use the same session key) carries the actual data.

```mermaid
sequenceDiagram
    participant B as Browser
    participant S as Server
    B->>S: TCP connect to port 443
    B->>S: hello: TLS versions and ciphers I support
    S-->>B: chosen cipher + certificate + key share
    Note over B: check certificate and host name
    Note over B,S: both derive the same session keys
    B->>S: GET /prices (encrypted)
    S-->>B: 200 OK (encrypted)
```

## Certificates

A **[[Certificates|certificate]]** binds a **public key** to a **domain name**. The browser checks:

- Is it within its **validity period**?
- Does it cover **this host name**?
- Does it **chain** to a certificate authority (CA) the browser trusts?
- Has it been **revoked**?

If any check fails, the user sees a full-page warning instead of a padlock.

Certificates are free and automatic today, through **Let's Encrypt** or your hosting platform.

## See it yourself: HTTPS with curl

```
$ curl -v https://example.com
* Connected to example.com (93.184.215.14) port 443
* SSL connection using TLSv1.3 / TLS_AES_256_GCM_SHA384
* Server certificate:
*  subject: CN=www.example.org
*  expire date: Mar  1 23:59:59 2027 GMT
*  subjectAltName: host "example.com" matched cert's "example.com"
*  issuer: C=US; O=DigiCert Inc; CN=DigiCert Global G2 TLS RSA SHA256 2020 CA1
*  SSL certificate verify ok.
> GET / HTTP/2
...
```

Same TCP connect, then TLS, **then** the HTTP request. You can see each certificate check from the list above: `expire date` (validity period), `subjectAltName ... matched` (host name), `issuer` (the CA in the chain) and `verify ok`.

## What HTTPS won't fix

HTTPS protects data **in transit**. It doesn't prevent:

- SQL injection or cross-site scripting (XSS)
- weak passwords or stolen credentials
- broken access control
- malicious code served by the site itself
- secrets written to the server's logs

> [!important]
> Security = HTTPS **plus** secure application design.

## HTTPS in production

```mermaid
flowchart LR
    A[Browser] -->|"HTTPS (TLS)"| B["Reverse proxy or hosting platform"]
    B -->|"plain HTTP, private network"| C["Node.js + Express"]
```

- In development, plain `http://localhost:8080` is fine.
- In production, a **[[Reverse Proxy|reverse proxy]]** usually **terminates TLS** (decrypts it) and forwards plain HTTP to your app over a private network.
- That means Express sees the proxy as the client, not the browser. `app.set('trust proxy', 'loopback')` tells Express to read the real client address from the `X-Forwarded-For` header.
- Trust forwarded headers **only from your own proxy**. Any client can send a fake `X-Forwarded-For`.

# Real-time updates

HTTP is request/response, so **the server can't speak first**. When a price changes on the server, how does the browser find out?

## The stale page problem

- The server changes a price at a **random** moment.
- The browser only learns about it when it **asks**.
- Four ways to close that gap:
  1. **[[Polling]]:** ask again and again
  2. **[[Long Polling|Long polling]]:** ask, and the server waits to answer
  3. **[[Server-Sent Events]] (SSE):** one response that never ends
  4. **[[WebSockets]]:** a two-way channel

## Polling

This is what Lab 3 does:

```javascript
while (true) {
    const response = await fetch('/prices');
    if (response.ok) {
        const latest = await response.json();
        // compare with `prices`, dispatch 'stock-update' events...
    }
    await delay(refreshRate);
}
```

A normal HTTP request, repeated on a timer.

```mermaid
sequenceDiagram
    participant B as Browser
    participant S as Server
    B->>S: GET /prices
    S-->>B: 200 (no change)
    B->>S: GET /prices
    S-->>B: 200 (no change)
    Note over S: AAPL changes
    B->>S: GET /prices
    S-->>B: 200 (AAPL changed)
```

- Most responses say **nothing changed**.
- A change can wait up to `refreshRate` before the browser sees it.
- Faster polling means fresher data **and more load**.
- Load grows with **clients × rate**. 1,000 clients polling every second is 1,000 requests per second, even when nothing changes.

| Advantages | Costs |
|---|---|
| simple: plain `fetch` | updates are **delayed** |
| works through any proxy | many **wasted** requests |
| server stays **stateless** | headers sent every time |

> [!tip]
> For a small app with occasional updates, polling may be enough.

## Long polling

```mermaid
sequenceDiagram
    participant B as Browser
    participant S as Server
    B->>S: GET /prices/next
    Note over S: waits... AAPL changes
    S-->>B: 200 (AAPL changed)
    B->>S: GET /prices/next
    Note over S: waits... MSFT changes
    S-->>B: 200 (MSFT changed)
```

- The server **holds** the request open until something changes (or a timeout passes).
- The client sends the next request **immediately** after getting an answer.
- Updates arrive almost at once, with no wasted "no change" replies.
- It's still **one full request per update**.

That leads to the next idea: what if the server just never ended the response?

## Server-Sent Events (SSE)

SSE keeps **one response open** and keeps writing to it.

```mermaid
sequenceDiagram
    participant B as Browser
    participant S as Server
    B->>S: GET /events
    S-->>B: 200, text/event-stream
    Note over S: AAPL changes
    S-->>B: event: price
    Note over S: MSFT changes
    S-->>B: event: price
    Note over B,S: the response never ends
```

- One ordinary `GET`; the response stays open.
- **One-way:** server to browser only.
- `Content-Type: text/event-stream`.
- Built into browsers as `EventSource`, with **automatic reconnection**.
- The browser still sends its own changes (like buy orders) with ordinary `fetch` requests.

### The event stream format

```
event: price
data: {"stock":"AAPL","value":187.42}

event: price
id: 42
data: {"stock":"MSFT","value":402.13}

: a comment, often used as a heartbeat
```

| Field | Meaning |
|---|---|
| `event:` | names the event |
| `data:` | carries the payload, as **text** |
| `id:` | lets a reconnecting client say where it left off |
| `:` (line starting with a colon) | a comment, often used as a heartbeat to keep the connection alive |

- A **blank line** ends each event. This is the "mark where a message ends" rule again, because TCP delivers bytes, not messages.
- SSE is a **format over HTTP**. It isn't a new transport.

### An SSE endpoint

```javascript
const clients = new Set();
app.get('/events', (req, res) => {
    res.set({
        'Content-Type': 'text/event-stream',
        'Cache-Control': 'no-cache',
        'Connection': 'keep-alive',
    });
    res.flushHeaders();          // send headers now; events later
    clients.add(res);
    req.on('close', () => clients.delete(res));
});
```

- The handler **never calls `res.end()`**, so the response stays open.
- `res.flushHeaders()` sends the status and headers right away so the browser knows the stream has started.
- Each open response is stored in `clients` so we can write to it later.
- When the browser goes away, `close` fires and we forget that client.

### Sending events

```javascript
function broadcast(event, data) {
    const json = JSON.stringify(data);
    const message = `event: ${event}\ndata: ${json}\n\n`;
    for (const res of clients) {
        res.write(message);
    }
}
// demo only: a fake price every second
setInterval(() => {
    const value = +(Math.random() * 100).toFixed(2);
    broadcast('price', { stock: 'DEMO', value });
}, 1000);
```

- `res.write()` adds text to the open response without ending it. `\n\n` (the blank line) ends the event.
- `JSON.stringify` turns the object into one line of text for `data:`.

### Using `EventSource`

```javascript
const events = new EventSource('/events');

events.addEventListener('price', (event) => {
    const update = JSON.parse(event.data);
    console.log(update.stock, update.value);
});

events.addEventListener('error', () => {
    console.log('Lost; EventSource will retry');
});
```

- `event: price` on the server triggers `addEventListener('price')` in the browser. An event with no name triggers `message`.
- `event.data` is always a **string**: parse it yourself with `JSON.parse`.

### SSE: practical cautions

- **Remove** clients that disconnect, or you'll keep writing to dead responses.
- `EventSource` reconnects for you. Send `id:` if clients must **resume** without missing events.
- HTTP/1.1 browsers allow about **6 connections per host**. Six tabs of one SSE page can use all of them and block every other request to that site.
- `EventSource` can't set custom headers (no `Authorization`), so authenticate with **cookies**.
- Some proxies **buffer** responses, so events arrive late or in bursts.
- Text only: binary data must be encoded first.

> [!important]
> SSE is ideal when updates flow from server to browser.

## WebSockets

**[[WebSockets]]** give you one connection that works in **both directions**, at any time. They fit cases where the browser needs to send as often as the server does.

```mermaid
sequenceDiagram
    participant B as Browser
    participant S as Server
    B->>S: GET /ws (Upgrade: websocket)
    S-->>B: 101 Switching Protocols
    B->>S: subscribe AAPL
    S-->>B: price AAPL
    S-->>B: price AAPL
    B->>S: unsubscribe AAPL
    Note over B,S: either side can send at any time
```

- It starts as an HTTP request, then **upgrades**.
- After that there are **messages** in both directions, with no request/response pattern.
- It stays open until either side closes it.
- `ws://` is plain; `wss://` runs over TLS.
- Good for chat, games, collaborative editing, and presence ("who's online").

### The upgrade handshake

Request:

```http
GET /ws HTTP/1.1
Host: localhost:8080
Upgrade: websocket
Connection: Upgrade
Sec-WebSocket-Key: dGhlIHNhbXBsZSBub25jZQ==
Sec-WebSocket-Version: 13
```

Response:

```http
HTTP/1.1 101 Switching Protocols
Upgrade: websocket
Connection: Upgrade
Sec-WebSocket-Accept: s3pPLMBiTxaQ9kYGzzhZRbK+xOo=
```

- It's an ordinary HTTP `GET`, on the **same port** as the rest of the app.
- `101` means: from now on, this TCP connection speaks **WebSocket** instead of HTTP.
- The key/accept pair proves the server really understands WebSockets (the accept value is computed from the key).

### Not a raw TCP socket

A WebSocket adds a protocol **on top of** TCP:

- **Frames** with a length, so message boundaries are kept (unlike raw TCP)
- text or binary messages
- **ping/pong** to check the other side is still there
- a **close** handshake with a reason code
- browser security rules: origin checks, and `wss://` required on HTTPS pages

> [!note]
> Browsers can't open raw TCP sockets at all. WebSockets are the closest thing they get.

### A server with `ws`

```javascript
import express from 'express';
import { WebSocketServer } from 'ws';   // npm install ws

const app = express();
const server = app.listen(8080);        // an http.Server
const wss = new WebSocketServer({ server, path: '/ws' });

wss.on('connection', (socket) => {
    socket.send(JSON.stringify({ type: 'welcome' }));
    socket.on('message', (data) => {
        console.log('Received:', data.toString());
    });
});
```

- `app.listen()` returns the underlying `http.Server`, and the `ws` server attaches to it.
- One port: `ws` takes the upgrade requests to `/ws`; Express handles everything else.

### Design the messages

A WebSocket is a **channel, not a protocol**. It only carries messages; you decide what they mean.

```javascript
// browser → server
{ "type": "subscribe", "symbols": ["AAPL", "MSFT"] }
{ "type": "unsubscribe", "symbols": ["MSFT"] }

// server → browser
{ "type": "price", "stock": "AAPL", "value": 187.42 }
{ "type": "error", "message": "Unknown symbol: XYZ" }
```

- A `type` field on every message makes it easy to decide what to do with each one.
- This list of messages is the **contract** between front end and back end. With HTTP you get methods, paths and status codes for free; with WebSockets you have to invent the equivalent.

### Handling messages

```javascript
socket.on('message', (data) => {
    let msg;
    try {
        msg = JSON.parse(data);
    } catch {
        return sendError(socket, 'Invalid JSON');
    }
    switch (msg.type) {
        case 'subscribe':   /* validate, remember */ break;
        default:
            sendError(socket, `Unknown type: ${msg.type}`);
    }
});
```

> [!warning]
> **Never trust a message.** It may be malformed or hostile. Parse inside `try/catch`, and reject unknown types.

### Using `WebSocket` in the browser

```javascript
const scheme = location.protocol === 'https:' ? 'wss' : 'ws';
const socket = new WebSocket(`${scheme}://${location.host}/ws`);

socket.addEventListener('open', () => {
    const msg = { type: 'subscribe', symbols: ['AAPL'] };
    socket.send(JSON.stringify(msg));
});

socket.addEventListener('message', (event) => {
    const msg = JSON.parse(event.data);
    if (msg.type === 'price') console.log(msg.stock, msg.value);
});
```

- Build the URL from `location`, so the same code works on localhost and in production.
- An HTTPS page **must** use `wss://`.
- Wait for `open` before calling `send()`.

### What you must build

The browser gives you a channel. Your app has to handle:

- **Who** may connect, and who may send each message
- **Validating** every incoming message
- **Reconnecting**: unlike `EventSource`, `WebSocket` does **not** retry on its own
- **Heartbeats** to spot dead connections
- **Limits** on message size and on how fast clients can send
- **Scaling**: with several servers, a broadcast must reach clients connected to *other* servers too

Libraries such as **[[Socket.IO]]** add reconnection and rooms for you.

# Choosing a technique

No option is universally best. Ask two questions: **what does the user need to send**, and **how fast does the update matter**?

| | Polling | Long poll | SSE | WebSockets |
|---|---|---|---|---|
| Direction | client asks | client asks | server to client | both ways |
| Connection | many requests | one per update | one response | one channel |
| Delay | poll interval | instant | instant | instant |
| API | `fetch` | `fetch` | `EventSource` | `WebSocket` |
| Reconnect | n/a | your code | automatic | your code |
| Good fit | occasional updates | old fallback | feeds, progress | chat, games |

```mermaid
flowchart TD
    A{Does the server need to push updates?} -->|No| B["Plain fetch request"]
    A -->|Yes| C{Is an update every few minutes fine?}
    C -->|Yes| D[Polling]
    C -->|No| E{Does the browser also send often?}
    E -->|"No: server to browser"| F["SSE (+ fetch for occasional sends)"]
    E -->|"Yes: both ways, frequently"| G[WebSockets]
```

> [!important]
> Choose by **direction**, **latency** and **complexity**, not by what's newest.

The slide's "Which one?" exercise is Exercise 4 below.

# HTTP/2 and HTTP/3

| Version | Carried over | What changed |
|---|---|---|
| HTTP/1.1 | TCP (+ TLS) | text, one request at a time per connection |
| HTTP/2 | TCP + TLS | binary frames, **many requests share one connection** |
| HTTP/3 | **QUIC over UDP** | TLS 1.3 built in, no head-of-line blocking |

*Head-of-line blocking* means one slow or lost piece holds up everything queued behind it on the same connection.

- The **concepts** don't change: methods, status codes, headers and SSE all still work.
- HTTP/2 removes SSE's six-connection limit, since all requests share one connection.
- This lecture's text examples use HTTP/1.1. In DevTools you may see `h2` or `h3` in the Protocol column.

# Beyond this lecture

- **Socket.IO:** WebSockets plus reconnection, rooms and fallbacks
- **[[WebRTC]]:** browser-to-browser audio, video and data, often over UDP
- **WebTransport:** a newer two-way API over HTTP/3
- **Pub/sub brokers** (e.g. Redis): share broadcasts across many servers

# The whole picture

```
HTTP   your Express routes: methods, paths, headers, bodies
 ↓
TLS    encryption, integrity, server identity
 ↓
TCP    reliable, ordered byte stream (QUIC over UDP for HTTP/3)
 ↓
IP     addresses and routing
```

- **Polling:** the client asks again and again.
- **SSE:** the server pushes events down one long response.
- **WebSockets:** both sides send messages over one upgraded connection.

> [!important] Key takeaways
> - Web communication is **layered**: IP routes, TCP delivers, TLS protects, HTTP gives meaning.
> - HTTP is **text with a structure**: method, path, headers, blank line, body.
> - **Status codes**, **methods** and **headers** are a contract: honour safe and idempotent.
> - **HTTPS** protects data in transit. It won't protect a vulnerable app.
> - **Polling** is simple; **SSE** pushes server to browser; **WebSockets** go both ways.
> - Choose by **direction**, **latency** and **complexity**.
> - Next: **Lab 4** replaces polling in the stock ticker with SSE and WebSockets.

# Exercises

### Exercise 1 (Direct application): Trace it
A user clicks **Add to watchlist** for AAPL. Put these steps in order, and say for each one whether it happens in the **browser**, on the **server**, or in **neither**:

- Express validates `symbol`
- The browser sends `POST /watchlist`
- `express.json()` parses the body
- The server responds `201 Created` with JSON
- The browser serializes `{ symbol: 'AAPL' }` as JSON
- The TCP connection to port 8080 is opened (or reused)
- `fetch` resolves and the page updates

> [!success]- Answer key
> | # | Step | Where |
> |---|---|---|
> | 1 | The browser serializes `{ symbol: 'AAPL' }` as JSON (`JSON.stringify`) | browser |
> | 2 | The TCP connection to port 8080 is opened (or reused) | neither: the operating systems and the network do it |
> | 3 | The browser sends `POST /watchlist` | browser |
> | 4 | `express.json()` parses the body | server |
> | 5 | Express validates `symbol` | server |
> | 6 | The server responds `201 Created` with JSON | server |
> | 7 | `fetch` resolves and the page updates | browser |
>
> The body has to exist as text before it can be sent, so serializing comes first. A connection must exist before any HTTP bytes can travel. The TCP handshake isn't your browser code or your Express code: the OS and Node handle it ("you never write a handshake in Express"). On the server, middleware runs before the route handler, so `express.json()` parses before validation can read `req.body.symbol`.

### Exercise 2 (Direct application): Read the request
Look at this raw request:

```http
PUT /watchlist HTTP/1.1
Host: localhost:8080
Content-Type: application/json
Content-Length: 16

["AAPL","NVDA"]
```

a) Name the method, the path and the HTTP version.
b) What tells the server that the headers are finished? What tells it the body is finished?
c) Is this request safe? Is it idempotent? Explain in one sentence each.

> [!success]- Answer key
> a) Method `PUT`, path `/watchlist`, version `HTTP/1.1`. They all come from the request line.
>
> b) The **blank line** ends the headers. The body ends after `Content-Length` bytes (16 here). TCP is a byte stream with no message boundaries, so HTTP needs `Content-Length` to know where the body stops.
>
> c) **Not safe**, because it changes data on the server (it replaces the watchlist). **Idempotent**, because replacing the watchlist with `["AAPL","NVDA"]` twice leaves the same result as doing it once.

### Exercise 3 (Applied variation): What comes back?
Using the `POST /watchlist` handler from the notes, predict the status code and body for each command. Assume `XYZ` is not a known symbol.

```bash
# a)
curl -i -X POST http://localhost:8080/watchlist \
     -H "Content-Type: application/json" \
     -d '{"symbol":"XYZ"}'

# b) no -H header at all
curl -i -X POST http://localhost:8080/watchlist \
     -d '{"symbol":"AAPL"}'
```

> [!success]- Answer key
> a) `400 Bad Request` with `{"error":"unknown symbol"}`. The body parses fine, but `'XYZ' in getPriceSnapshot()` is `false`, so the validation fails.
>
> b) Also `400` with `{"error":"unknown symbol"}`, even though AAPL is valid. Without `-H`, `curl -d` sends `Content-Type: application/x-www-form-urlencoded`. `express.json()` only reads bodies whose `Content-Type` is JSON, so it skips this one. `req.body` ends up empty or `undefined`, `req.body?.symbol` is `undefined`, and `typeof symbol !== 'string'` triggers the 400. The `?.` matters here: without it, reading `.symbol` of `undefined` would throw and give a 500 instead.
>
> The lesson: the server only understands the body when the client sends the right `Content-Type`. That's why the `fetch` example sets the header too.

### Exercise 4 (Applied variation): Which one?
For each scenario, choose polling, long polling, SSE or WebSockets (or plain requests), and name **one trade-off**.

- A. A settings form saves the user's profile.
- B. A long-running file import shows its progress.
- C. A multiplayer game sends player moves 30 times a second.
- D. A class dashboard should refresh every few minutes.
- E. Our stock ticker: prices stream in, and users can place **buy** orders.

> [!success]- Answer key
> - **A. A plain `fetch` POST.** Nothing needs to be pushed in real time: the user saves, and the server replies once. Trade-off: none worth paying for; any real-time technique would add complexity for no benefit.
> - **B. SSE.** Progress only flows server to browser. Trade-off: each open SSE stream uses one of about 6 HTTP/1.1 connections per host, and some proxies buffer events so progress may arrive in bursts.
> - **C. WebSockets.** The browser sends constantly *and* receives constantly, so you need both directions on one channel with no per-message headers. Trade-off: you must build reconnection, heartbeats, message validation, rate limits and scaling yourself.
> - **D. Polling.** Updates every few minutes are occasional, and polling is the simplest option and keeps the server stateless. Trade-off: data can be up to one interval old, and most requests return "no change."
> - **E. SSE for prices + `fetch` POST for buy orders.** Prices flow server to browser all the time; orders are occasional user actions that fit normal HTTP (status codes, validation, `201 Created`). Trade-off: two mechanisms to maintain, plus SSE's limits (text only, cookie-based auth). WebSockets would also work if orders and subscriptions became frequent, but then you'd have to design your own message contract and reconnection.

### Exercise 5 (Applied variation): Status codes in context
Pick the status code for each situation and explain why.

a) `GET /prices/TSLA`, but TSLA isn't in the price list.
b) `POST /watchlist` with a valid symbol; the symbol is added.
c) A user who is not logged in calls `GET /orders`.
d) A logged-in student calls `DELETE /users/42`, but only admins may delete users.
e) The route handler throws because the database is down.

> [!success]- Answer key
> a) **`404 Not Found`.** The resource (that symbol's price) doesn't exist. That's a missing resource, the same case as the route parameter example.
> b) **`201 Created`.** Something new was created. `200` would work, but `201` says more.
> c) **`401 Unauthorized`.** "Who are you?" The server doesn't know the user.
> d) **`403 Forbidden`.** "We know you, but no." The user is identified but not allowed.
> e) **`500 Internal Server Error`** (or `503 Unavailable` if you detect the outage on purpose). It's a 5xx because the client did nothing wrong.

### Exercise 6 (Challenge): `DELETE /watchlist/:symbol`
Add a route that removes a symbol from the watchlist. It must return `204` if the symbol was removed and `404` if it wasn't there. Then answer: is your route idempotent, even though the second call returns a different status?

> [!success]- Answer key
> ```javascript
> app.delete('/watchlist/:symbol', (req, res) => {
>     const symbol = req.params.symbol.toUpperCase();
>
>     if (!watchlist.delete(symbol)) {
>         return res.status(404)
>                   .json({ error: `Not in watchlist: ${symbol}` });
>     }
>     res.status(204).end();
> });
> ```
> - `:symbol` is a route parameter, read from `req.params.symbol`. `toUpperCase()` makes `/watchlist/aapl` work too.
> - `Set.prototype.delete` returns `true` if the item was there and removed, and `false` otherwise. That one call does both the check and the removal.
> - `204 No Content` means success with **no body**, so use `res.status(204).end()` (or `res.sendStatus(204)`), not `res.json(...)`.
> - The `return` before the 404 stops the handler so it doesn't also try to send the 204.
>
> **Idempotency:** yes. Idempotent is about the *effect on the server*, not the response. After one call or ten, AAPL is out of the watchlist. The first call gets `204` and later calls get `404`, but the server state is the same.
>
> Test it:
> ```bash
> curl -i -X DELETE http://localhost:8080/watchlist/AAPL
> ```

### Exercise 7 (Challenge): Per-client SSE filtering
Change the SSE endpoint so a client can open `/events?symbols=AAPL,MSFT` and only receive price events for those symbols. Write the endpoint and a `sendPrice(stock, value)` function that writes to the right clients.

> [!success]- Answer key
> ```javascript
> const clients = new Map();   // res -> Set of symbols
>
> app.get('/events', (req, res) => {
>     const wanted = new Set(
>         (req.query.symbols ?? '')
>             .split(',')
>             .map(s => s.trim().toUpperCase())
>             .filter(Boolean)
>     );
>
>     res.set({
>         'Content-Type': 'text/event-stream',
>         'Cache-Control': 'no-cache',
>         'Connection': 'keep-alive',
>     });
>     res.flushHeaders();
>     clients.set(res, wanted);
>     req.on('close', () => clients.delete(res));
> });
>
> function sendPrice(stock, value) {
>     const message =
>         `event: price\ndata: ${JSON.stringify({ stock, value })}\n\n`;
>     for (const [res, wanted] of clients) {
>         if (wanted.size === 0 || wanted.has(stock)) {
>             res.write(message);
>         }
>     }
> }
> ```
> - The `?query` part of the request line is available in Express as `req.query`. `req.query.symbols` is the string `"AAPL,MSFT"`.
> - A `Map` replaces the `Set` so each open response remembers its own filter. An empty filter means "send everything."
> - The rest is the same as the lecture's endpoint: same headers, `flushHeaders()`, never `res.end()`, and remove the client on `close` so you don't write to dead responses.
> - Each message still ends with `\n\n`, because the blank line is how SSE marks the end of an event.
>
> In the browser: `new EventSource('/events?symbols=AAPL,MSFT')`. `EventSource` can't send custom headers, but the query string is part of the URL, so this works.

### Exercise 8 (Challenge): Reconnecting WebSocket
`WebSocket` doesn't reconnect on its own. Write a `connect()` function for the stock ticker that opens the socket, subscribes to `['AAPL']` on open, logs price messages, and reconnects 2 seconds after the connection closes.

> [!success]- Answer key
> ```javascript
> function connect() {
>     const scheme = location.protocol === 'https:' ? 'wss' : 'ws';
>     const socket = new WebSocket(`${scheme}://${location.host}/ws`);
>
>     socket.addEventListener('open', () => {
>         socket.send(JSON.stringify({ type: 'subscribe', symbols: ['AAPL'] }));
>     });
>
>     socket.addEventListener('message', (event) => {
>         let msg;
>         try {
>             msg = JSON.parse(event.data);
>         } catch {
>             return;                    // ignore malformed messages
>         }
>         if (msg.type === 'price') console.log(msg.stock, msg.value);
>     });
>
>     socket.addEventListener('close', () => {
>         console.log('Disconnected; retrying in 2s');
>         setTimeout(connect, 2000);
>     });
> }
>
> connect();
> ```
> - The URL is built from `location`, so HTTPS pages use `wss://` as required.
> - The subscribe message is sent on **every** `open`. A new connection is a new channel, and the server has forgotten the old subscription, so the client has to subscribe again.
> - `close` fires after any disconnect (including after an `error`), so it's the right place to schedule the retry. `setTimeout(connect, 2000)` waits a little so a server that's down isn't hammered.
> - Parsing in `try/catch` follows the "never trust a message" rule on the browser side too.
>
> This is the work SSE's `EventSource` does for you automatically, and one reason the comparison table lists WebSocket reconnect as "your code."

### Exit ticket questions (from the slides)
Answer these in your own words, then check.

1. What does TCP provide that IP doesn't? That HTTP doesn't?
2. What does HTTPS add to HTTP, and what doesn't it fix?
3. Why is `PUT` idempotent but `POST` isn't?
4. Why does `fetch` resolve on a `404`?
5. When would you choose SSE over WebSockets?
6. Why must a WebSocket app define its own message format?

> [!success]- Answer key
> 1. Over IP, TCP adds a connection (handshake), reliability (lost data is resent), ordering, and flow/congestion control. Compared with HTTP, TCP is the layer that actually delivers the bytes; HTTP sits on top and only gives them meaning (methods, paths, headers, status codes). TCP has no idea what a URL is.
> 2. HTTPS adds confidentiality, integrity, and server authentication through a certificate. It doesn't fix SQL injection, XSS, weak or stolen passwords, broken access control, malicious code from the site itself, or secrets in logs, and it doesn't prove who the user is.
> 3. `PUT` *replaces* a resource with the given content, so doing it twice ends in the same state. `POST` *creates* something new each time, so doing it twice creates two things (two orders).
> 4. `fetch` only rejects when there's no response at all. A `404` is a real HTTP response from the server, so the Promise resolves, and you check `response.ok` / `response.status`.
> 5. When updates flow only server to browser (feeds, progress, prices) and the browser sends occasionally with `fetch`. SSE is simpler: plain HTTP, automatic reconnection, `id:` for resuming.
> 6. A WebSocket is a channel, not a protocol. It carries messages but gives them no meaning (no methods, paths or status codes), so the app has to define message types as the contract between front end and back end.

# External resources

- [MDN: An overview of HTTP](https://developer.mozilla.org/en-US/docs/Web/HTTP/Overview)
- [MDN: HTTP request methods](https://developer.mozilla.org/en-US/docs/Web/HTTP/Methods)
- [MDN: HTTP response status codes](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status)
- [MDN: HTTP headers](https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers)
- [MDN: Idempotent (glossary)](https://developer.mozilla.org/en-US/docs/Glossary/Idempotent)
- [MDN: Using the Fetch API](https://developer.mozilla.org/en-US/docs/Web/API/Fetch_API/Using_Fetch)
- [MDN: Using server-sent events](https://developer.mozilla.org/en-US/docs/Web/API/Server-sent_events/Using_server-sent_events)
- [MDN: The WebSocket API](https://developer.mozilla.org/en-US/docs/Web/API/WebSockets_API)
- [MDN: Transport Layer Security](https://developer.mozilla.org/en-US/docs/Web/Security/Transport_Layer_Security)
- [MDN: OSI model (glossary)](https://developer.mozilla.org/en-US/docs/Glossary/OSI_Model)
- [Express: Routing guide](https://expressjs.com/en/guide/routing.html)
- [Express: Behind proxies (trust proxy)](https://expressjs.com/en/guide/behind-proxies.html)
- [ws library on npm](https://www.npmjs.com/package/ws)
- [curl man page](https://curl.se/docs/manpage.html)
- [Let's Encrypt: How it works](https://letsencrypt.org/how-it-works/)
- [GeeksforGeeks: Differences between TCP and UDP](https://www.geeksforgeeks.org/differences-between-tcp-and-udp/)
- [Chrome DevTools: Inspect network activity](https://developer.chrome.com/docs/devtools/network)

# Tags

#webdevelopment #http #https #tcp #networking #express #nodejs #fetch #sse #websockets #backend #javascript
