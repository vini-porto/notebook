# What this lecture is about

In earlier weeks you changed the page by hand: find an element in the [[DOM]], then change its text or attributes. This lecture covers a different approach called **[[Reactive Programming]]**. You keep your data in variables (the **state**), describe what the page should look like for that state, and let a library update the page whenever the state changes.

The slides show this idea in two tools:

- **[[Lit]]** (and its templating part, **[[lit-html]]**), which builds on standard [[Web Components]]
- **[[React]]**, which uses hooks and a [[Virtual DOM]]

Most slides show the same idea twice, once in Lit and once in React, so you can compare them.

```mermaid
mindmap
  root((Reactive programming))
    Core ideas
      Propagation of change
      Declarative vs imperative
      One-way data flow
      Derived state
    Lit
      html and render
      LitElement components
      Reactive properties
      "@event syntax"
    React
      useState
      Virtual DOM
      Props and callbacks
      onClick
      useEffect for async data
    Shared
      Reactive templates
      Reactive styling
      Async data
```

# What is reactive programming

> [!note] Definition
> **[[Reactive Programming]]** focuses on **data streams** and the **propagation of change**. When data changes, the change automatically flows through to everything that depends on it, including the UI.

The slides list four points:

- It focuses on data streams and how changes spread (propagate).
- Changes in data **automatically update the UI**.
- It encourages **declarative**, **event-driven** code.
- It is useful for building **interactive, stateful** web applications. *Stateful* means the app remembers data that changes over time, like a cart total or a counter.

A spreadsheet is a good mental model. If cell `C1` contains `=A1 + B1`, you never tell `C1` to update. You change `A1` and `C1` follows.

## Reactive programming example

```js
let data = 0;

function updateUI() {
  console.log(`Data: ${data}`);
}

setInterval(() => {
  data++;
  updateUI();
}, 1000);
```

Every second (`1000` ms), `setInterval` increases `data` and calls `updateUI()`, which "draws" the current value (here, to the console). The output is `Data: 1`, `Data: 2`, `Data: 3`, and so on.

The idea to notice is the pattern: **change the data, then re-render from the data**. `updateUI` doesn't care how `data` changed; it shows whatever the current value is.

> [!warning] This example is still manual
> Here *you* call `updateUI()` after every change. If you forget, the UI goes stale. The libraries later in the lecture (Lit components and React) make that call for you when state changes. That's what "changes in data automatically update the UI" means.

```mermaid
flowchart LR
    A[Event or timer] --> B[State changes]
    B --> C[Re-render from state]
    C --> D[UI shows new state]
    D -.->|user acts again| A
```

# Declarative vs imperative

| | Imperative | Declarative |
|---|---|---|
| What you write | **each step** needed to update the UI | **what the UI should look like** for the current state |
| Example thinking | "find the `<h1>`, set its text to X, add class Y" | "the heading shows `state.message`" |
| Who does the DOM work | you | the library |

Reactive systems use **[[Declarative Programming|declarative]] rendering**. You describe the result, and the library works out the DOM changes.

> [!example] Imperative version
> ```js
> const div = document.createElement('div');
> div.textContent = 'Hello Reactive World!';
> document.body.appendChild(div);
> // Later, to change it, you must find the element and edit it yourself:
> div.textContent = 'Goodbye!';
> ```

## Declarative example

```js
function render(state) {
  return `<div>${state.message}</div>`;
}

const state = { message: 'Hello Reactive World!' };
document.body.innerHTML = render(state);
```

`render` is a function of the state: give it a state and it returns the HTML for that state. To show a new message, change `state` and call `render` again. You never write "find the div and change its text".

> [!tip] UI = f(state)
> A short way to remember declarative rendering: the UI is a **function of the state**. Same state in, same UI out.

> [!warning] Why not just use `innerHTML` everywhere?
> This plain-JavaScript version replaces the **whole** body each time. Inputs lose focus and typed text, and if `state.message` came from a user it could inject HTML. lit-html and React keep the declarative style but only update the parts that changed, and they escape values safely.

# Lit HTML

> [!note] Definition
> **[[lit-html]]** is a lightweight library for building reactive web components. It uses tagged template literals (`` html`...` ``) to describe HTML and updates the DOM automatically when you render new values.

From the slides:

- lightweight library for building reactive web components
- uses **standard** [[Web Components]] and plain [[JavaScript]] (no special compiler)
- template syntax with **automatic DOM updates**
- focuses on **minimal overhead** and reactivity

## Basic template

```js
import { html, render } from 'lit-html';

const name = 'World';
render(html`<h1>Hello ${name}</h1>`, document.body);
```

| Piece | What it does |
|---|---|
| `` html`...` `` | a **[[Tagged Template Literals\|tagged template literal]]**. The `html` tag turns the backtick string into a template object (not a plain string). |
| `${name}` | a **binding**: a hole in the template that gets filled with a value |
| `render(template, container)` | draws the template into the container (`document.body`) |

On the first `render`, lit-html creates the DOM. On later calls with the same template, it **only updates the `${}` holes whose values changed** and leaves the rest of the DOM alone.

## Reactive updates in Lit

The slides say Lit:

- re-renders templates when data changes
- uses JavaScript's reactive references
- encourages **one-way data flow** and **[[Immutability|immutability]]** (create new values instead of editing old ones in place)

### Reactive update example

```js
import { html, render } from 'lit-html';

let count = 0;

function update() {
  render(html`<button @click=${increment}>Count: ${count}</button>`, document.body);
}

function increment() {
  count++;
  update();
}

update();
```

1. `update()` runs once at the bottom and draws `Count: 0`.
2. `@click=${increment}` attaches `increment` as the button's click listener.
3. A click runs `increment`, which changes `count` and calls `update()` again.
4. lit-html sees the same template and only changes the text after `Count:`.

```mermaid
sequenceDiagram
    participant U as User
    participant B as Button
    participant I as increment()
    participant R as update() / render()
    R->>B: first render, "Count: 0"
    U->>B: click
    B->>I: @click handler
    I->>I: count++
    I->>R: update()
    R->>B: patch only the count text
```

> [!warning] Plain lit-html doesn't watch your variables
> Notice that `increment` still calls `update()` itself. Standalone `lit-html` updates the DOM efficiently, but **you** decide when to call `render`. The fully automatic version, where changing a value triggers the re-render on its own, comes with **Lit components** in the next section.

## Lit components

> [!note] Lit components
> - encapsulated UI elements built on **web component standards** ([[Custom Elements]])
> - each component keeps **its own reactive state**
> - **state changes trigger re-renders automatically**

### Lit component example

```js
import { LitElement, html } from 'lit';

class Counter extends LitElement {
  static properties = { count: { type: Number } };

  constructor() {
    super();
    this.count = 0;
  }

  render() {
    return html`<button @click=${() => this.count++}>Count: ${this.count}</button>`;
  }
}

customElements.define('my-counter', Counter);
```

| Line | Meaning |
|---|---|
| `import ... from 'lit'` | the full `lit` package, which includes `LitElement` and `html` |
| `extends LitElement` | the class becomes a Lit component (a custom HTML element) |
| `static properties = { count: { type: Number } }` | declares `count` as a **[[Reactive Properties\|reactive property]]**. Lit watches it. |
| `super()` | runs the parent `LitElement` constructor; required before using `this` |
| `this.count = 0` | the starting state |
| `render()` | returns the template for the current state. Lit calls it for you. |
| `customElements.define('my-counter', Counter)` | registers the tag so you can write `<my-counter></my-counter>` in HTML |

Clicking runs `this.count++`. Because `count` is a reactive property, Lit notices the change and calls `render()` again. Compare this to the previous example: there is no `update()` call anywhere.

> [!important] This is where "automatic" comes from
> Declaring a property in `static properties` is what makes it reactive. A normal field like `this.temp = 5` that isn't listed there won't cause a re-render when it changes.

> [!tip] Custom element names
> A custom element's name **must contain a hyphen** (`my-counter`, not `counter`). That's how the browser tells custom elements apart from built-in ones like `<button>`.

# Reactivity in React

> [!note] React reactivity
> - **[[React]]** manages UI updates through **[[State (React)|state]]** and **[[Props]]**
> - components **re-render when state changes**
> - it uses a **[[Virtual DOM]]** for efficient updates

The **virtual DOM** is a lightweight copy of the page kept in JavaScript. When state changes, React builds a new virtual copy, compares it with the previous one (this is called **diffing**), and changes only the real DOM nodes that are different.

## React basic example

```jsx
import React, { useState } from 'react';

function App() {
  const [message, setMessage] = useState('Hello Reactive World');
  return <h1>{message}</h1>;
}

export default App;
```

- A React component is a **function that returns UI**.
- The HTML-like syntax is **[[JSX]]**. Inside JSX, `{message}` inserts a JavaScript value, like `${message}` in lit-html.
- `useState('Hello Reactive World')` creates a piece of state with that starting value.

## React state management

- the **`useState` [[React Hooks|hook]]** stores **local component state**
- re-rendering happens **automatically** when state is updated
- this keeps the UI consistent with the data underneath

### React state example

```jsx
import React, { useState } from 'react';

function Counter() {
  const [count, setCount] = useState(0);
  return <button onClick={() => setCount(count + 1)}>Count: {count}</button>;
}
```

> [!note] What `useState` returns
> `useState` returns **two things** in an array:
> 1. the **current value** (`count`)
> 2. a **function to change it** (`setCount`)
>
> `const [count, setCount] = ...` uses [[Destructuring|array destructuring]] to name both. To update, call the setter: `setCount(count + 1)`.

Calling `setCount` tells React "the state changed". React then calls `Counter()` again, gets a new `count`, and updates the button text.

> [!warning] Don't change state directly
> `count++` or `count = 5` inside a React component does **not** re-render anything (and `count` is a `const`). Always go through the setter function.

# Comparing Lit and React

| | Lit | React |
|---|---|---|
| Where state lives | **reactive properties** on a custom element | **hooks** like `useState` in a function component |
| How you change state | assign to the property: `this.count++` | call the setter: `setCount(count + 1)` |
| How the DOM is updated | updates only the `${}` bindings in the template | **virtual DOM diffing** |
| Template syntax | `` html`...` `` tagged template, `${value}` | JSX, `{value}` |
| Event binding | `@click=${handler}` | `onClick={handler}` |
| Built on | browser web component standards | React's own component model |

> [!important] What they share
> Both use **declarative UIs** and **data-driven rendering**. You change data, and the library makes the screen match.

## Shared concept example

```js
// Lit
this.count++;

// React
setCount(count + 1);
```

These two lines do the same job: change the state and trigger a re-render. Lit notices the assignment to a reactive property. React is told through the setter call.

# Data flow

> [!note] One-way data flow
> - **[[One-Way Data Flow]]** makes updates **predictable**
> - **parent** components pass data **down** to children
> - **child** components ask for changes **up** through **events or callbacks**

A child never changes the parent's data directly. It tells the parent "something happened", and the parent decides whether to change its state. The new state then flows down again.

```mermaid
flowchart TD
    P["Parent (owns the state)"] -->|"passes data down (value)"| C[Child]
    C -->|"event or callback up (onIncrement)"| P
    P -->|updates state, re-renders| P
```

## Data flow example (React)

```jsx
function Parent() {
  const [value, setValue] = useState(0);
  return <Child value={value} onIncrement={() => setValue(value + 1)} />;
}

function Child({ value, onIncrement }) {
  return <button onClick={onIncrement}>Value: {value}</button>;
}
```

1. `Parent` owns the state `value`.
2. It passes `value` **down** as a prop, along with a **callback** `onIncrement`.
3. `Child` receives both as props (`{ value, onIncrement }` destructures the props object).
4. When the button is clicked, the child calls `onIncrement`. That's the message going **up**.
5. The parent runs `setValue(value + 1)`, re-renders, and passes the new `value` down.

## Data flow example (Lit)

```js
class Parent extends LitElement {
  static properties = { value: { type: Number } };

  constructor() {
    super();
    this.value = 0;
  }

  render() {
    return html`<child-element .value=${this.value} @increment=${() => this.value++}></child-element>`;
  }
}
```

(The slide's line is cut off at `</chi`; the closing tag is `</child-element>`.)

| Binding | Direction | Meaning |
|---|---|---|
| `.value=${this.value}` | down | the dot sets a **JavaScript property** on the child (not an HTML attribute), so the child gets a real number |
| `@increment=${...}` | up | listens for a **custom event** named `increment` coming from the child |

The slide doesn't show `child-element`. For this to work, the child has to fire the `increment` event, for example with `this.dispatchEvent(new CustomEvent('increment'))` inside its click handler. Exercise 6 builds the child.

> [!tip] Same pattern, different syntax
> React: data down as **props**, changes up as **callback props**.
> Lit: data down as **properties** (`.value`), changes up as **events** (`@increment`).

# Reactive templates

- both Lit and React use **template functions** (`render()` in Lit, the component function in React)
- templates **re-evaluate** when data changes
- this encourages **modular, composable** design: small templates and components that you combine into bigger ones

## Reactive template example (Lit)

```js
render(html`<p>${new Date().toLocaleTimeString()}</p>`, document.body);
setInterval(() => render(html`<p>${new Date().toLocaleTimeString()}</p>`, document.body), 1000);
```

(The end of the second line is cut off on the slide; an interval of `1000` ms fits a clock.)

The first line draws the current time immediately. The second line re-renders the same template every second with a new time. Since the template is the same, lit-html only replaces the text inside the `<p>`, and the paragraph element itself stays in place. The result is a live clock.

# Event handling

## In Lit

- uses the **`@event` syntax** to bind listeners (`@click`, `@input`, `@increment`, ...)
- event handlers can **update reactive state directly**

```js
html`<button @click=${() => this.count++}>Click Me</button>`;
```

## In React

- uses **JSX event attributes** like `onClick` (camelCase)
- handlers are just functions that update state

```jsx
<button onClick={() => setCount(count + 1)}>Click Me</button>
```

> [!warning] Pass the function, don't call it
> `onClick={setCount(count + 1)}` (no arrow) runs `setCount` **during render**, not on click, and causes an endless re-render loop. The same goes for Lit: `@click=${increment}` passes the function, `@click=${increment()}` calls it immediately. Use the function name alone or wrap it in an arrow function.

| | Lit | React | Plain DOM (for comparison) |
|---|---|---|---|
| Click listener | `@click=${fn}` | `onClick={fn}` | `el.addEventListener('click', fn)` |

# Derived state and computation

> [!note] Derived state
> **[[Derived State]]** is data **computed from** the base state instead of stored separately. Reactive systems recompute it whenever the base state changes.

The slides also say this encourages **[[Memoization|memoization]]** (remembering a computed result so it isn't recalculated when the inputs haven't changed) and **computed properties** (values defined as a calculation over other values).

## Derived state example (React)

```jsx
const [count, setCount] = useState(0);
const doubled = count * 2;
return <p>Doubled: {doubled}</p>;
```

`doubled` is not state. It's recalculated on every render from `count`, so it can never get out of sync.

> [!warning] Don't store what you can calculate
> A second state like `const [doubled, setDoubled] = useState(0)` means you must remember to update both every time. Forget once and the UI shows wrong data. Calculate it from `count` instead.

# Reactive styling

- styles can **respond to state changes** dynamically
- **inline styles** or **class bindings** can update reactively

## Reactive styling example (Lit)

```js
html`<p style="color:${this.count > 5 ? 'red' : 'black'}">Count: ${this.count}</p>`;
```

(The slide writes the quotes as `\"`. Inside a template literal, `\"` and `"` mean the same thing, so plain quotes are fine.)

The [[Ternary Operator|ternary]] `this.count > 5 ? 'red' : 'black'` picks the colour from the state. Each time `count` changes and the component re-renders, the colour is checked again, so the text turns red once the count passes 5.

> [!example] Class binding instead of inline style
> ```js
> html`<p class=${this.count > 5 ? 'warning' : ''}>Count: ${this.count}</p>`;
> ```
> With a CSS rule like `.warning { color: red; }`, the class is added or removed as the state changes.

# Integrating async data

- reactive systems handle **streams of data from [[APIs]]**
- components **re-render as new data arrives**

## Async data example (React)

```jsx
useEffect(() => {
  fetch('/api/data').then(res => res.json()).then(setData);
}, []);
```

- **`useEffect`** is a React hook for **side effects**: work that reaches outside the component, like a network request.
- The empty array `[]` at the end means "run this **once**, after the first render".
- [[Fetch API|`fetch`]] requests the data and `res.json()` parses it (both return [[Promises]]).
- `.then(setData)` passes the parsed data to `setData`. That updates state, so the component re-renders and shows the data.

The slide leaves out the setup. A complete component looks like this:

```jsx
import React, { useState, useEffect } from 'react';

function DataList() {
  const [data, setData] = useState(null);

  useEffect(() => {
    fetch('/api/data').then(res => res.json()).then(setData);
  }, []);

  if (data === null) return <p>Loading...</p>;
  return <pre>{JSON.stringify(data, null, 2)}</pre>;
}
```

```mermaid
sequenceDiagram
    participant C as Component
    participant S as Server (/api/data)
    C->>C: first render, data = null, shows "Loading..."
    C->>S: useEffect runs fetch()
    S-->>C: JSON response
    C->>C: setData(json)
    C->>C: re-render with the data
```

> [!tip] Link to Week 4
> This is the same Promise chain from [[Week 4 - Promises and Async Await]]. You could also write the effect with `async`/`await` inside a helper function.

> [!warning] Forgetting the `[]`
> Without the dependency array, the effect runs after **every** render. `setData` causes a render, which runs the effect again, which fetches again, and so on forever.

# Key takeaways

- Both Lit and React **automate UI updates**: you change state, and the library re-renders.
- Reactive programming **reduces manual DOM manipulation** (no more `querySelector` plus `textContent` for every change).
- **Declarative syntax** makes code clearer and easier to maintain, because the template shows what the UI looks like for any state.

| Concept | Lit | React |
|---|---|---|
| Template | `` html`<p>${x}</p>` `` | `<p>{x}</p>` (JSX) |
| Component | `class X extends LitElement` | `function X() { ... }` |
| State | `static properties` + `this.x` | `const [x, setX] = useState()` |
| Update state | `this.x = newValue` | `setX(newValue)` |
| Data down | `.prop=${value}` | `prop={value}` |
| Changes up | custom event, `@event=${fn}` | callback prop, `onEvent={fn}` |
| Click | `@click=${fn}` | `onClick={fn}` |

# Exercises

### Exercise 1 (Direct application): Imperative or declarative?

Label each snippet as **imperative** or **declarative**, and explain why.

a)
```js
const p = document.querySelector('#status');
p.textContent = 'Online';
p.classList.add('green');
```

b)
```js
render(html`<p class=${online ? 'green' : 'red'}>${online ? 'Online' : 'Offline'}</p>`, document.body);
```

c)
```jsx
return <p>{online ? 'Online' : 'Offline'}</p>;
```

> [!success]- Answer key
> a) **Imperative.** It lists each step: find the element, set its text, add a class. To go back to "Offline" you need more steps (set text, remove `green`, add `red`).
>
> b) **Declarative.** It describes what the paragraph looks like for any value of `online`. Changing `online` and rendering again is enough; lit-html works out the DOM changes.
>
> c) **Declarative.** Same idea in React JSX. The component returns the UI for the current state.

### Exercise 2 (Direct application): Lit to React

Rewrite this Lit component as a React function component that behaves the same way.

```js
class Likes extends LitElement {
  static properties = { likes: { type: Number } };
  constructor() { super(); this.likes = 0; }
  render() {
    return html`<button @click=${() => this.likes++}>Likes: ${this.likes}</button>`;
  }
}
customElements.define('like-button', Likes);
```

> [!success]- Answer key
> ```jsx
> import React, { useState } from 'react';
>
> function Likes() {
>   const [likes, setLikes] = useState(0);
>   return <button onClick={() => setLikes(likes + 1)}>Likes: {likes}</button>;
> }
>
> export default Likes;
> ```
> - `static properties` + `this.likes = 0` becomes `useState(0)`.
> - `this.likes++` becomes `setLikes(likes + 1)`, because React state must change through the setter.
> - `@click=${...}` becomes `onClick={...}`, and `${this.likes}` becomes `{likes}`.
> - React has no `customElements.define`; you use the component as `<Likes />` in other JSX.

### Exercise 3 (Direct application): Find the bug

Each snippet has one bug. Find it and fix it.

a) React:
```jsx
function Counter() {
  const [count, setCount] = useState(0);
  return <button onClick={() => count++}>Count: {count}</button>;
}
```

b) Lit:
```js
class Toggle extends LitElement {
  constructor() { super(); this.on = false; }
  render() {
    return html`<button @click=${() => this.on = !this.on}>${this.on ? 'ON' : 'OFF'}</button>`;
  }
}
```

c) React:
```jsx
<button onClick={setCount(count + 1)}>Add</button>
```

> [!success]- Answer key
> a) `count++` tries to change a `const`, and even with `let` React would not re-render. Use the setter: `onClick={() => setCount(count + 1)}`.
>
> b) `on` is not declared as a reactive property, so changing it doesn't trigger a re-render. Add `static properties = { on: { type: Boolean } };`.
>
> c) `setCount(count + 1)` is **called** during render instead of being passed as a handler, which causes an infinite render loop. Wrap it: `onClick={() => setCount(count + 1)}`.

### Exercise 4 (Applied variation): Derived state and reactive styling

Write a React component `Temperature` with a `celsius` state starting at `20`, and two buttons, `+1` and `-1`. Show:

- the Celsius value
- the Fahrenheit value (`celsius * 9 / 5 + 32`) as **derived state**
- the Celsius text in **blue** when it's below 0, otherwise black

> [!success]- Answer key
> ```jsx
> import React, { useState } from 'react';
>
> function Temperature() {
>   const [celsius, setCelsius] = useState(20);
>   const fahrenheit = celsius * 9 / 5 + 32;   // derived, not stored
>
>   return (
>     <div>
>       <p style={{ color: celsius < 0 ? 'blue' : 'black' }}>{celsius} °C</p>
>       <p>{fahrenheit} °F</p>
>       <button onClick={() => setCelsius(celsius + 1)}>+1</button>
>       <button onClick={() => setCelsius(celsius - 1)}>-1</button>
>     </div>
>   );
> }
> ```
> Only `celsius` is state. `fahrenheit` is calculated on every render, so it always matches. The colour is chosen from state with a ternary, just like the lecture's Lit styling example. In React the `style` attribute takes an **object** (`{{ color: ... }}`): the outer braces mean "JavaScript value", the inner braces are the object.

### Exercise 5 (Applied variation): Lift the state up

Two `Child` buttons should share **one** counter: clicking either one increases the same number, and both show it. Using the lecture's React data flow example, write `Parent` and `Child`.

> [!success]- Answer key
> ```jsx
> function Parent() {
>   const [value, setValue] = useState(0);
>   const increment = () => setValue(value + 1);
>   return (
>     <div>
>       <Child value={value} onIncrement={increment} />
>       <Child value={value} onIncrement={increment} />
>     </div>
>   );
> }
>
> function Child({ value, onIncrement }) {
>   return <button onClick={onIncrement}>Value: {value}</button>;
> }
> ```
> The state lives in the **parent**, the closest component that both children share. Both children get the same `value` (data down) and the same callback (changes up). If each child had its own `useState`, they would count separately.

### Exercise 6 (Challenge): Write the missing Lit child

The lecture's Lit parent renders `<child-element .value=${this.value} @increment=${() => this.value++}>`, but the slides never show `child-element`. Write it so that it displays `Value: N` on a button and, when clicked, tells the parent to increment.

> [!success]- Answer key
> ```js
> import { LitElement, html } from 'lit';
>
> class ChildElement extends LitElement {
>   static properties = { value: { type: Number } };
>
>   render() {
>     return html`<button @click=${this.handleClick}>Value: ${this.value}</button>`;
>   }
>
>   handleClick() {
>     this.dispatchEvent(new CustomEvent('increment'));
>   }
> }
>
> customElements.define('child-element', ChildElement);
> ```
> - `value` is a reactive property, so when the parent sets `.value`, the child re-renders.
> - The child does **not** change `value` itself. It fires an `increment` event; the parent's `@increment` listener changes the parent's state, and the new value flows back down. This is one-way data flow.
> - Lit binds `this` for `@event` handlers to the component, so `this.dispatchEvent` works inside `handleClick`.
> - The tag name has a hyphen (`child-element`), as custom elements require.

### Exercise 7 (Challenge): Users list with loading state

Write a React component that fetches `/api/users` (an array of `{ id, name }`) once when it appears, shows `Loading...` until the data arrives, then shows the names in a `<ul>`. Also show the number of users as derived state.

> [!success]- Answer key
> ```jsx
> import React, { useState, useEffect } from 'react';
>
> function UserList() {
>   const [users, setUsers] = useState(null);
>
>   useEffect(() => {
>     fetch('/api/users')
>       .then(res => res.json())
>       .then(setUsers);
>   }, []);
>
>   if (users === null) return <p>Loading...</p>;
>
>   const total = users.length;   // derived state
>
>   return (
>     <div>
>       <p>{total} users</p>
>       <ul>
>         {users.map(user => <li key={user.id}>{user.name}</li>)}
>       </ul>
>     </div>
>   );
> }
> ```
> - `null` as the starting state means "not loaded yet", so the first render shows the loading text.
> - The `[]` makes the effect run once. Without it, every `setUsers` would trigger another fetch.
> - When the data arrives, `setUsers` updates state and React re-renders with the list. This is "components re-render as new data arrives".
> - `total` comes from `users`, so it never needs its own state.
> - `key={user.id}` helps React's diffing tell list items apart.

### Exercise 8 (Challenge): A Lit clock component

The lecture's clock calls `render` from a `setInterval` outside any component. Turn it into a Lit component `<live-clock>` that keeps the time in a reactive property and updates every second.

> [!success]- Answer key
> ```js
> import { LitElement, html } from 'lit';
>
> class LiveClock extends LitElement {
>   static properties = { time: { type: String } };
>
>   constructor() {
>     super();
>     this.time = new Date().toLocaleTimeString();
>   }
>
>   connectedCallback() {
>     super.connectedCallback();
>     this.timer = setInterval(() => {
>       this.time = new Date().toLocaleTimeString();
>     }, 1000);
>   }
>
>   disconnectedCallback() {
>     super.disconnectedCallback();
>     clearInterval(this.timer);
>   }
>
>   render() {
>     return html`<p>${this.time}</p>`;
>   }
> }
>
> customElements.define('live-clock', LiveClock);
> ```
> In the lecture's version you call `render` yourself every second. Here the interval only **assigns** `this.time`. Because `time` is a reactive property, Lit re-renders on its own, which is the difference between plain lit-html and Lit components. `connectedCallback` and `disconnectedCallback` are standard custom element lifecycle methods (they run when the element is added to or removed from the page). Clearing the interval on removal stops the timer from running after the clock is gone. These lifecycle methods go a little beyond the slides; the core idea is the reactive property.

# External resources

- [Lit documentation](https://lit.dev/docs/)
- [Lit: Reactive properties](https://lit.dev/docs/components/properties/)
- [Lit: Expressions (`.prop`, `@event`, attribute bindings)](https://lit.dev/docs/templates/expressions/)
- [Lit: Events](https://lit.dev/docs/components/events/)
- [lit-html standalone usage](https://lit.dev/docs/libraries/standalone-templates/)
- [React: State, a component's memory](https://react.dev/learn/state-a-components-memory)
- [React: Responding to events](https://react.dev/learn/responding-to-events)
- [React: Sharing state between components](https://react.dev/learn/sharing-state-between-components)
- [React: `useEffect`](https://react.dev/reference/react/useEffect)
- [React: Thinking in React](https://react.dev/learn/thinking-in-react)
- [MDN: Web Components](https://developer.mozilla.org/en-US/docs/Web/API/Web_components)
- [MDN: Using custom elements](https://developer.mozilla.org/en-US/docs/Web/API/Web_components/Using_custom_elements)
- [MDN: Template literals and tagged templates](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Template_literals)
- [MDN: CustomEvent](https://developer.mozilla.org/en-US/docs/Web/API/CustomEvent)
- [GeeksforGeeks: ReactJS Virtual DOM](https://www.geeksforgeeks.org/reactjs-virtual-dom/)

# Tags

#webdevelopment #frontend #javascript #reactiveprogramming #lit #react #webcomponents #state #declarative #dataflow
