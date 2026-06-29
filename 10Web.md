# CS50 — Week 8: HTML, CSS, JavaScript

> **Course:** CS50 — Harvard's Introduction to Computer Science
> **Week:** 8 of 10
> **Tags:** `[HIRE]` `[CORE]`
> **Previous:** Week 7 — SQL (tables, queries, joins, transactions, security)
> **Next:** Week 9 — Flask (Python backend, routes, sessions, full web app)

---

## Overview

Every application you have built so far runs in a terminal — you type input, it prints output. Week 8 introduces the environment where most software actually lives: the browser. To build for the browser you need three languages working in concert — HTML structures the content, CSS controls its appearance, and JavaScript makes it interactive. Before any of that can work, you need to understand the network infrastructure that delivers a page from a server to your browser in the first place.

---

## How the Internet Works `[CORE]`

### Packets and Routers

When you send data over the internet, it is not sent as one continuous stream. It is broken into discrete chunks called **packets** — typically 1,500 bytes each. Each packet is independently addressed and routed through the network.

**Routers** are specialised devices that forward packets toward their destination. A packet from Chennai to London might pass through 15–20 routers across multiple countries. Each router reads the destination IP address in the packet's header and forwards it to the next router along the best available path. If a router is overloaded or down, packets take a different route — the network is decentralised by design.

This decentralisation was intentional: the internet was designed by DARPA in the 1960s to survive partial destruction in a nuclear attack. No single node is critical. Packets find their way around failures automatically.

### TCP/IP `[HIRE]`

**TCP/IP** is the foundational protocol suite of the internet. It consists of two protocols that work at different layers:

**IP (Internet Protocol)** handles **addressing and routing**:

- Every device on the internet has an **IP address** — a unique numeric identifier
- **IPv4** addresses are 32-bit numbers written as four octets: `192.168.1.1` — supports ~4.3 billion addresses (now exhausted)
- **IPv6** addresses are 128-bit: `2001:0db8:85a3::8a2e:0370:7334` — supports 3.4 × 10³⁸ addresses (effectively unlimited)
- IP delivers packets on a **best-effort** basis — it does not guarantee delivery, ordering, or that packets arrive at all

**TCP (Transmission Control Protocol)** handles **reliable, ordered delivery**:

- Before data is sent, TCP establishes a connection via a **three-way handshake**: SYN → SYN-ACK → ACK
- Every packet is numbered with a **sequence number**; the receiver sends back an **acknowledgement (ACK)** for each packet received
- If no ACK arrives within a timeout window, the sender **retransmits** that packet
- TCP reassembles packets in the correct order regardless of which order they arrived
- When communication is complete, TCP closes the connection via a four-way FIN handshake

Together: IP routes packets to the right device; TCP ensures they all arrive correctly and in order.

**UDP (User Datagram Protocol)** is the alternative to TCP — no handshake, no acknowledgement, no retransmission. Packets may be lost or arrive out of order. Used where speed matters more than reliability: video calls, live streaming, online games. A dropped video frame is acceptable; a dropped packet causing a two-second video freeze while TCP retransmits is not.

### DNS — Domain Name System `[HIRE]`

Computers address each other by IP address. Humans remember names. **DNS** is the system that translates between the two.

When your browser needs to load `google.com`:

```
1. Browser checks its local DNS cache — has it looked up google.com recently?
2. If not, asks the OS resolver (which may check /etc/hosts or a local cache)
3. If not cached, the OS queries the configured DNS server (usually your ISP's or 8.8.8.8)
4. The DNS server queries the root nameservers → .com TLD nameservers → google.com nameservers
5. Returns: google.com → 142.250.80.46
6. Result is cached with a TTL (time-to-live) to reduce future lookups
```

This full lookup chain (recursive resolution) takes milliseconds and is invisible to you. The result is cached at multiple levels so subsequent lookups are instant.

**DNS record types:**

| Record | Maps | Example use |
|--------|------|-------------|
| `A` | domain → IPv4 address | `google.com → 142.250.80.46` |
| `AAAA` | domain → IPv6 address | `google.com → 2607:f8b0:4004::...` |
| `CNAME` | domain → another domain | `www.example.com → example.com` |
| `MX` | domain → mail server | where to deliver email for `@example.com` |
| `TXT` | domain → text string | email authentication (SPF, DKIM), domain verification |

### HTTP `[HIRE]`

**HTTP (HyperText Transfer Protocol)** is the application-layer protocol for transferring web documents. It defines the format of messages browsers send to servers (requests) and servers send back (responses).

**The full lifecycle of `https://cs50.harvard.edu/x`:**

```
1. DNS lookup: cs50.harvard.edu → IP address
2. TCP connection: three-way handshake to server on port 443
3. TLS handshake: establish encrypted channel (the "S" in HTTPS)
4. HTTP request: browser sends a GET request
5. HTTP response: server sends back HTML (status 200)
6. Browser parses HTML, discovers CSS/JS/image links
7. Browser sends additional HTTP requests for each resource
8. Browser renders the page
```

**HTTP request structure:**

```
GET /x HTTP/1.1
Host: cs50.harvard.edu
User-Agent: Mozilla/5.0 ...
Accept: text/html
Accept-Language: en-US
Cookie: session=abc123
```

The first line is the **request line**: method + path + HTTP version. Subsequent lines are **headers**: key-value pairs providing metadata.

**HTTP methods `[HIRE]`:**

| Method | Purpose | Has body? | Idempotent? |
|--------|---------|-----------|-------------|
| `GET` | Retrieve a resource | No | Yes |
| `POST` | Submit data; create a resource | Yes | No |
| `PUT` | Replace a resource entirely | Yes | Yes |
| `PATCH` | Partially update a resource | Yes | No |
| `DELETE` | Remove a resource | No | Yes |

**Idempotent** means: calling it multiple times has the same effect as calling it once. `GET /users/1` ten times returns the same user ten times — nothing changes. `POST /users` ten times creates ten users. This distinction matters for retry logic and API design.

For CS50, `GET` and `POST` are the two you need:
- `GET` — fetching a page, loading data; parameters go in the URL query string (`?key=value`)
- `POST` — submitting a form, logging in, creating data; parameters go in the request body (not visible in the URL)

**HTTP response structure:**

```
HTTP/1.1 200 OK
Content-Type: text/html; charset=utf-8
Content-Length: 13208
Set-Cookie: session=abc123; HttpOnly

<!DOCTYPE html>
<html>...
```

**Status codes `[HIRE]`:**

| Code | Meaning | When |
|------|---------|------|
| `200 OK` | Success | Page loaded, request succeeded |
| `201 Created` | Resource created | After successful POST that creates something |
| `301 Moved Permanently` | Redirect (cached forever) | Domain changed, old URL forwarded |
| `302 Found` | Redirect (temporary) | After form submission, redirect to avoid re-POST |
| `304 Not Modified` | Cached version is current | Browser can use its cache |
| `400 Bad Request` | Client sent invalid data | Malformed JSON, missing required field |
| `401 Unauthorized` | Authentication required | Not logged in |
| `403 Forbidden` | Authenticated but not allowed | Logged in but no permission |
| `404 Not Found` | Resource does not exist | Wrong URL, deleted page |
| `429 Too Many Requests` | Rate limited | Too many API calls |
| `500 Internal Server Error` | Server crashed | Bug in server code |
| `503 Service Unavailable` | Server overloaded or down | Deployment, maintenance |

**URLs `[HIRE]`:**

```
https://api.example.com:8080/users/42?format=json&lang=en#section1
│       │               │    │        │                   │
scheme  host            port path     query string        fragment
```

- **Scheme** — `https` (encrypted) or `http` (plain text; avoid for anything sensitive)
- **Host** — the domain name or IP address
- **Port** — optional; defaults to 80 for HTTP, 443 for HTTPS
- **Path** — identifies the specific resource
- **Query string** — `?key=value&key2=value2` — parameters for GET requests; visible in the URL bar
- **Fragment** — `#section` — processed by the browser only, never sent to the server; jumps to an element on the page

**HTTPS** is HTTP with TLS (Transport Layer Security) encryption. The TLS handshake establishes a shared secret key that encrypts all subsequent traffic. Without HTTPS, anyone on the network between you and the server can read your passwords, session cookies, and all data in transit. Every production website must use HTTPS.

---

## HTML — Structure `[HIRE]` `[CORE]`

**HTML (HyperText Markup Language)** describes the content and structure of a web page. It is not a programming language — there are no variables, conditions, or loops. It is a **markup language**: you annotate text with tags to describe what each piece of content is.

### Document Structure

```html
<!DOCTYPE html>
<html lang="en">
    <head>
        <meta charset="UTF-8">
        <meta name="viewport" content="width=device-width, initial-scale=1.0">
        <title>My Page</title>
        <link rel="stylesheet" href="styles.css">
    </head>
    <body>
        <h1>Hello, World!</h1>
        <p>This is a paragraph.</p>
        <script src="app.js"></script>
    </body>
</html>
```

- `<!DOCTYPE html>` — tells the browser this is HTML5; must be the first line
- `<head>` — metadata about the page (title, charset, CSS links, viewport); not visible to the user
- `<body>` — everything visible on the page
- `<meta charset="UTF-8">` — tells the browser to interpret characters as UTF-8; prevents garbled text for non-ASCII characters (Tamil, Arabic, emoji)
- `<meta name="viewport" ...>` — tells mobile browsers not to zoom out to fit a desktop-width layout; essential for responsive design
- `<link rel="stylesheet">` — loads an external CSS file
- `<script src="app.js">` — loads an external JavaScript file; placed at the end of `<body>` so the HTML renders before JS executes

### Tags and Attributes `[HIRE]`

An **HTML element** consists of an opening tag, content, and a closing tag:

```html
<tagname attribute="value">content</tagname>
```

**Attributes** provide extra information about an element. They always appear in the opening tag as `name="value"` pairs.

Some elements are **void elements** — they have no content and no closing tag:

```html
<img src="photo.jpg" alt="A photo">
<input type="text" name="username">
<br>
<hr>
<meta charset="UTF-8">
```

### Common Tags `[HIRE]`

**Document structure:**

```html
<html>     <!-- root element -->
<head>     <!-- metadata -->
<body>     <!-- visible content -->
<header>   <!-- page header (semantic) -->
<nav>      <!-- navigation links (semantic) -->
<main>     <!-- main content area (semantic) -->
<footer>   <!-- page footer (semantic) -->
<div>      <!-- generic block container — no semantic meaning -->
<span>     <!-- generic inline container — no semantic meaning -->
```

**Text content:**

```html
<h1>Heading 1</h1>   <!-- largest; one per page for SEO -->
<h2>Heading 2</h2>   <!-- subheadings; h1–h6 in order -->
<p>Paragraph</p>     <!-- block of text -->
<strong>Bold</strong>         <!-- important text (bold) -->
<em>Italic</em>               <!-- emphasised text (italic) -->
<code>print("hello")</code>   <!-- inline code -->
<pre><code>block code</code></pre>  <!-- preserves whitespace; for code blocks -->
```

**Links:**

```html
<a href="https://cs50.harvard.edu">CS50</a>           <!-- external link -->
<a href="/about">About</a>                            <!-- internal link (relative) -->
<a href="#section2">Jump to section</a>               <!-- in-page anchor -->
<a href="mailto:m@example.com">Email me</a>           <!-- email link -->
<a href="https://example.com" target="_blank">Open in new tab</a>
```

**Lists:**

```html
<!-- unordered list -->
<ul>
    <li>Python</li>
    <li>SQL</li>
    <li>Flask</li>
</ul>

<!-- ordered list -->
<ol>
    <li>Install Python</li>
    <li>Install Flask</li>
    <li>Write app.py</li>
</ol>
```

**Images:**

```html
<img src="photo.jpg" alt="Mohamed at his desk" width="400">
```

`alt` text is critical: screen readers read it aloud for visually impaired users; it displays when the image fails to load; search engines use it for indexing. An `<img>` without `alt` is an accessibility failure.

**Tables:**

```html
<table>
    <thead>
        <tr>
            <th>Name</th>
            <th>Score</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>Mohamed</td>
            <td>95</td>
        </tr>
        <tr>
            <td>Aisha</td>
            <td>88</td>
        </tr>
    </tbody>
</table>
```

`<th>` is a header cell (bold, centred by default); `<td>` is a data cell. Tables are for tabular data, not for layout — using tables for layout is a decades-old anti-pattern; use CSS Flexbox or Grid instead.

**Forms `[HIRE]`:**

```html
<form action="/login" method="POST">
    <label for="username">Username</label>
    <input type="text" id="username" name="username" placeholder="Enter username" required>

    <label for="password">Password</label>
    <input type="password" id="password" name="password" required>

    <button type="submit">Log In</button>
</form>
```

- `action` — the URL the form data is sent to
- `method` — `GET` (data in URL) or `POST` (data in body; use for sensitive data)
- `name` — the key used when the server reads the submitted value
- `id` + `<label for="">` — links the label to the input for accessibility; clicking the label focuses the input
- `required` — browser-side validation; prevents submission if empty
- `type="password"` — input displays as dots instead of characters

**Input types:**

```html
<input type="text">       <!-- plain text -->
<input type="email">      <!-- validates email format -->
<input type="number">     <!-- numeric only; shows spinners -->
<input type="checkbox">   <!-- tick box -->
<input type="radio">      <!-- one of several options -->
<input type="file">       <!-- file upload -->
<input type="hidden">     <!-- invisible; for CSRF tokens, IDs -->
<textarea name="bio" rows="4"></textarea>   <!-- multi-line text -->
<select name="city">
    <option value="chennai">Chennai</option>
    <option value="mumbai">Mumbai</option>
</select>
```

---

## CSS — Style `[HIRE]` `[CORE]`

**CSS (Cascading Style Sheets)** controls the visual presentation of HTML. Without CSS, every webpage looks like a 1995 plain-text document. With CSS, the same HTML can look like any website in the world.

### How CSS Is Applied

Three ways to add CSS, in order of preference:

```html
<!-- 1. External stylesheet — preferred; shared across pages; cacheable -->
<link rel="stylesheet" href="styles.css">

<!-- 2. Internal <style> block — useful for single-page styles or overrides -->
<style>
    body { font-family: sans-serif; }
</style>

<!-- 3. Inline style — avoid; mixes content with presentation; hard to maintain -->
<p style="color: red; font-size: 18px;">This is red.</p>
```

### Selectors `[HIRE]`

A **selector** targets which HTML elements a rule applies to:

```css
/* Tag selector — targets all <p> elements */
p {
    color: #333;
    line-height: 1.6;
}

/* Class selector — targets elements with class="card" */
.card {
    border: 1px solid #ddd;
    border-radius: 8px;
    padding: 16px;
}

/* ID selector — targets the element with id="header" */
#header {
    background: #1a1a2e;
    color: white;
}

/* Descendant selector — targets <a> inside .nav */
.nav a {
    text-decoration: none;
    color: inherit;
}

/* Pseudo-class — styles an element in a specific state */
a:hover {
    color: blue;
    text-decoration: underline;
}

button:disabled {
    opacity: 0.5;
    cursor: not-allowed;
}

/* Pseudo-element — styles a specific part of an element */
p::first-line {
    font-weight: bold;
}
```

### The Cascade and Specificity

**Cascade** means styles from multiple sources combine. When two rules target the same element, **specificity** determines which wins:

1. Inline styles (`style="..."`) — highest specificity
2. ID selectors (`#header`) — high specificity
3. Class selectors (`.card`) — medium specificity
4. Tag selectors (`p`) — lowest specificity

More specific selectors override less specific ones, regardless of order. Equal specificity: the later rule wins (the "cascade").

### Box Model `[HIRE]`

Every HTML element is a rectangular box with four layers:

```
┌──────────────────────────────┐
│           margin             │  ← space outside the border
│   ┌──────────────────────┐   │
│   │        border        │   │  ← visible border line
│   │  ┌────────────────┐  │   │
│   │  │    padding     │  │   │  ← space between border and content
│   │  │  ┌──────────┐  │  │   │
│   │  │  │ content  │  │  │   │  ← the actual text or image
│   │  │  └──────────┘  │  │   │
│   │  └────────────────┘  │   │
│   └──────────────────────┘   │
└──────────────────────────────┘
```

```css
.box {
    width: 300px;          /* content width */
    padding: 16px;         /* space inside the border, on all four sides */
    border: 2px solid #333;
    margin: 24px auto;     /* auto left/right margin = centre horizontally */

    /* without this, total width = 300 + 2*16 + 2*2 = 336px */
    /* with this, total width stays 300px — padding is included */
    box-sizing: border-box;
}
```

`box-sizing: border-box` is almost universally applied with `* { box-sizing: border-box; }` so that `width: 300px` means the element is 300px total including padding and border, not 300px of content plus extra.

### Common Properties `[HIRE]`

**Typography:**

```css
font-family: "Inter", sans-serif;  /* font stack; fallback to sans-serif */
font-size: 16px;                   /* base size; use rem for scalability */
font-size: 1rem;                   /* 1rem = root font size (usually 16px) */
font-weight: 400;                  /* 400=normal, 700=bold */
line-height: 1.6;                  /* unitless = 1.6× font-size */
color: #1a1a2e;                    /* text colour */
text-align: center;                /* left, right, center, justify */
text-decoration: none;             /* removes underline from links */
```

**Layout — Flexbox `[HIRE]`:**

```css
.container {
    display: flex;
    flex-direction: row;         /* row (default) or column */
    justify-content: center;     /* main axis: start, end, center, space-between */
    align-items: center;         /* cross axis: start, end, center, stretch */
    gap: 16px;                   /* space between flex children */
    flex-wrap: wrap;             /* wrap to next line if overflow */
}

.child {
    flex: 1;    /* grow to fill available space equally */
}
```

Flexbox is a one-dimensional layout system — a row or a column. It replaced float-based hacks and table-layout for most UI patterns. A flex container distributes space among its children according to the `justify-content` and `align-items` rules.

**Layout — Grid:**

```css
.grid {
    display: grid;
    grid-template-columns: repeat(3, 1fr);  /* 3 equal columns */
    grid-template-columns: 200px 1fr 200px; /* fixed sidebar, flexible middle */
    gap: 24px;
}
```

CSS Grid is a two-dimensional layout system — rows and columns simultaneously. Use Flexbox for components; use Grid for page layout.

**Colour:**

```css
color: #1a1a2e;          /* hex — most common */
color: rgb(26, 26, 46);  /* RGB */
color: hsl(240, 28%, 14%); /* hue, saturation, lightness */
color: rgba(0, 0, 0, 0.5); /* semi-transparent black */
```

**Spacing:**

```css
/* shorthand: top right bottom left */
margin: 0 auto;          /* 0 top/bottom, auto left/right */
margin: 8px 16px;        /* 8px top/bottom, 16px left/right */
padding: 16px;           /* 16px all sides */
```

### Responsive Design `[HIRE]`

**Media queries** apply styles only when conditions are met — typically the viewport width:

```css
/* mobile-first: base styles are for small screens */
.grid {
    display: flex;
    flex-direction: column;
}

/* for screens 768px wide and wider, switch to two columns */
@media (min-width: 768px) {
    .grid {
        flex-direction: row;
    }
}
```

**Bootstrap** is a CSS framework that provides a grid system, pre-styled components (buttons, cards, navbars, forms, modals), and responsive utilities. Using Bootstrap lets you build polished interfaces quickly without writing much CSS. CS50 problem sets accept Bootstrap.

```html
<link rel="stylesheet" href="https://cdn.jsdelivr.net/npm/bootstrap@5.3.0/dist/css/bootstrap.min.css">

<!-- Bootstrap grid: 12-column system -->
<div class="container">
    <div class="row">
        <div class="col-md-8">Main content (8/12 columns on medium+)</div>
        <div class="col-md-4">Sidebar (4/12 columns on medium+)</div>
    </div>
</div>

<!-- Bootstrap components -->
<button class="btn btn-primary">Submit</button>
<div class="alert alert-danger">Error message</div>
<input class="form-control" type="text" placeholder="Enter username">
```

### Regular Expressions in HTML

HTML `<input>` elements accept a `pattern` attribute with a regular expression for client-side validation:

```html
<!-- only allow lowercase letters and digits, 3–16 characters -->
<input type="text" name="username" pattern="[a-z0-9]{3,16}" required>

<!-- Indian phone number -->
<input type="tel" name="phone" pattern="[6-9][0-9]{9}">
```

The pattern is validated by the browser before the form is submitted. If the input does not match, the browser blocks submission and shows a validation message. This is **client-side validation** — a convenience, not security. Server-side validation (in Flask/Python) is always required because client-side validation can be bypassed by anyone with browser dev tools.

---

## JavaScript — Behavior `[HIRE]` `[CORE]`

**JavaScript** is the only programming language that runs natively in browsers. HTML provides structure; CSS provides style; JavaScript provides behaviour — responding to user actions, modifying the page, communicating with servers, and running logic.

JavaScript was created in 10 days in 1995 by Brendan Eich at Netscape. Despite its rushed origins and many quirks, it is now one of the most widely used languages in the world — the only language that runs in every browser, on every platform, without installation.

### Variables `[HIRE]`

```javascript
let x = 5;         // block-scoped; can be reassigned; preferred for most variables
const PI = 3.14;   // block-scoped; cannot be reassigned; preferred for constants
var y = 10;        // function-scoped; hoisted; legacy — avoid in modern JS
```

**Block scope** means the variable only exists within the `{ }` block it was declared in:

```javascript
{
    let x = 5;
    console.log(x);   // 5
}
console.log(x);       // ReferenceError: x is not defined

{
    var y = 10;
}
console.log(y);       // 10 — var leaks out of blocks
```

`var` was JavaScript's original variable declaration. Its function-scoped (not block-scoped) behaviour produces subtle bugs. All modern JavaScript uses `let` and `const`.

### Data Types

```javascript
// primitives
let name = "Mohamed";     // string
let age  = 22;            // number (JS has one numeric type for int and float)
let pi   = 3.14;          // also number
let isOn = true;          // boolean
let nothing = null;       // intentional absence of value
let notDefined;           // undefined — declared but not assigned

// objects (reference types)
let arr = [1, 2, 3];      // array
let obj = { name: "Mohamed", age: 22 };  // object (like Python dict)
```

JavaScript is **dynamically typed** like Python. `typeof x` returns the type as a string.

### Conditionals and Loops

JavaScript's conditionals and loops use the same C-style syntax from Week 1 — identical to what you already know:

```javascript
if (score >= 90) {
    console.log("A");
} else if (score >= 80) {
    console.log("B");
} else {
    console.log("F");
}

// for loop
for (let i = 0; i < 10; i++) {
    console.log(i);
}

// while loop
let n = 1;
while (n < 100) {
    n *= 2;
}

// for...of — iterate over an array (like Python's for item in list)
const fruits = ["apple", "banana", "cherry"];
for (const fruit of fruits) {
    console.log(fruit);
}

// for...in — iterate over object keys
const person = { name: "Mohamed", age: 22 };
for (const key in person) {
    console.log(key, person[key]);
}
```

### Functions `[HIRE]`

```javascript
// function declaration — hoisted; can be called before it appears in the file
function greet(name) {
    return `Hello, ${name}!`;
}

// function expression — not hoisted
const square = function(n) {
    return n * n;
};

// arrow function — concise syntax; lexically binds 'this'
const square = (n) => n * n;           // single-expression body; implicit return
const add = (a, b) => a + b;

const greet = (name) => {              // multi-line arrow function; explicit return
    const message = `Hello, ${name}!`;
    return message;
};
```

**Template literals** — the JS equivalent of Python's f-strings:

```javascript
const name = "Mohamed";
const age  = 22;
console.log(`Hello, ${name}! You are ${age} years old.`);
// Hello, Mohamed! You are 22 years old.
```

The backtick syntax also supports multi-line strings without `\n`.

### The DOM `[HIRE]`

The **DOM (Document Object Model)** is the browser's in-memory tree representation of your HTML page. When the browser parses HTML, it builds a tree of **nodes** — each HTML tag becomes a node; each text content becomes a text node.

```
Document
└── html
    ├── head
    │   └── title
    │       └── "My Page"
    └── body
        ├── h1
        │   └── "Hello"
        └── p
            └── "A paragraph."
```

JavaScript can read and modify this tree — adding, removing, or changing elements and their content. When the DOM changes, the browser redraws the affected parts of the page automatically.

**Selecting elements:**

```javascript
// modern methods — return Element or null
document.querySelector("#header")        // first element matching CSS selector
document.querySelector(".card")          // first element with class "card"
document.querySelector("form input[name='email']")  // nested selector

// returns a NodeList (array-like) of all matching elements
document.querySelectorAll(".card")

// older methods
document.getElementById("header")        // by id — fastest
document.getElementsByClassName("card")  // by class — returns HTMLCollection
```

**Reading and modifying content:**

```javascript
const heading = document.querySelector("h1");

heading.textContent;                      // read the text (no HTML)
heading.textContent = "New Heading";      // set the text

heading.innerHTML;                        // read inner HTML
heading.innerHTML = "<em>New</em>";       // set inner HTML — CAREFUL with user input

heading.getAttribute("class");            // read attribute
heading.setAttribute("class", "large");  // set attribute
heading.classList.add("active");         // add CSS class
heading.classList.remove("active");      // remove CSS class
heading.classList.toggle("active");      // toggle CSS class
```

**Creating and inserting elements:**

```javascript
const item = document.createElement("li");
item.textContent = "New item";
document.querySelector("ul").appendChild(item);   // add to end of list
```

**Modifying styles:**

```javascript
const box = document.querySelector(".box");
box.style.color = "red";
box.style.display = "none";     // hide element
box.style.display = "block";    // show element
```

### DOM Events `[HIRE]`

An **event** is something that happens in the browser — a click, a key press, a form submission, a page load, a mouse movement. JavaScript responds to events by attaching **event listeners** — functions that run when a specific event occurs on a specific element.

```javascript
// basic click listener
document.querySelector("button").addEventListener("click", function() {
    alert("Button clicked!");
});

// with arrow function (modern style)
document.querySelector("button").addEventListener("click", () => {
    alert("Button clicked!");
});

// the event object carries information about what happened
document.querySelector("button").addEventListener("click", (event) => {
    console.log(event.target);          // the element that was clicked
    console.log(event.clientX, event.clientY);  // mouse coordinates
    event.preventDefault();            // stop the default browser behaviour
});
```

**Common events:**

| Event | Fires when |
|-------|-----------|
| `click` | element is clicked |
| `submit` | form is submitted |
| `input` | input value changes (every keystroke) |
| `change` | input loses focus after value change |
| `keydown` / `keyup` | key is pressed / released |
| `mouseover` / `mouseout` | mouse enters / leaves element |
| `DOMContentLoaded` | HTML is fully parsed (before images load) |
| `load` | entire page including images is loaded |

**Form submission — prevent default and validate:**

```javascript
document.querySelector("form").addEventListener("submit", (event) => {
    event.preventDefault();    // stop the form from submitting (and reloading the page)

    const username = document.querySelector("#username").value.trim();

    if (username.length < 3) {
        document.querySelector("#error").textContent = "Username must be at least 3 characters";
        return;
    }

    // validation passed — submit programmatically or process data
    console.log("Submitting:", username);
    event.target.submit();
});
```

`event.preventDefault()` on a form's `submit` event stops the browser's default behaviour (navigating to `action` URL) so JavaScript can handle the validation first.

### `fetch` — Communicating with a Server `[HIRE]`

**`fetch`** is the browser API for making HTTP requests from JavaScript — loading data without a full page reload. This is the foundation of modern web apps where the page updates without navigation.

```javascript
// GET request — fetch JSON from an API
fetch("/api/users")
    .then(response => response.json())         // parse response as JSON
    .then(data => {
        console.log(data);                     // array of user objects
        data.forEach(user => {
            const li = document.createElement("li");
            li.textContent = user.name;
            document.querySelector("#user-list").appendChild(li);
        });
    })
    .catch(error => console.error("Error:", error));

// POST request — send JSON to the server
fetch("/api/users", {
    method: "POST",
    headers: { "Content-Type": "application/json" },
    body: JSON.stringify({ name: "Mohamed", age: 22 })
})
    .then(response => response.json())
    .then(data => console.log("Created:", data));
```

**`async`/`await`** — cleaner syntax for the same thing:

```javascript
async function loadUsers() {
    try {
        const response = await fetch("/api/users");
        const data = await response.json();
        console.log(data);
    } catch (error) {
        console.error("Error:", error);
    }
}

loadUsers();
```

`await` pauses execution inside the `async` function until the promise resolves — making asynchronous code read like synchronous code. CS50 Week 8 uses `fetch` for the Finance problem set (loading real-time stock data).

---

## Key Takeaways

- Packets travel through **routers** across the internet; **TCP** ensures reliable ordered delivery; **IP** handles addressing
- **DNS** translates domain names to IP addresses through a hierarchy of nameservers; results are cached with TTLs
- **HTTP** is the request/response protocol of the web; `GET` fetches data; `POST` sends data; `HTTPS` encrypts all traffic with TLS
- Status codes: `2xx` = success, `3xx` = redirect, `4xx` = client error, `5xx` = server error; know `200`, `301`, `302`, `400`, `401`, `403`, `404`, `500`
- **HTML** describes structure with tags; semantic tags (`<header>`, `<nav>`, `<main>`, `<footer>`) convey meaning; `<form>` with `method="POST"` sends data to the server
- **CSS** targets elements with selectors (tag, `.class`, `#id`); the cascade and specificity determine which rule wins; `box-sizing: border-box` makes sizing intuitive
- **Flexbox** (`display: flex`) arranges items in a row or column; **Grid** arranges in rows and columns simultaneously; both replaced float hacks
- HTML `pattern` validation is client-side convenience — server-side validation is always required
- **`let`** and **`const`** are block-scoped; **`var`** is function-scoped — use `let`/`const` exclusively in modern JS
- The **DOM** is the browser's tree of all HTML elements; `querySelector` + `addEventListener` + DOM mutation is how every interactive webpage works
- `event.preventDefault()` stops the browser's default action (form submit = page reload); use it to validate before submitting
- **`fetch`** makes HTTP requests from JS without a page reload; `async`/`await` makes asynchronous code readable

---

---

# CS50 — Week 9: Flask

> **Course:** CS50 — Harvard's Introduction to Computer Science
> **Week:** 9 of 10
> **Tags:** `[HIRE]` `[CORE]`
> **Previous:** Week 8 — HTML, CSS, JavaScript (the browser, HTTP, the DOM)
> **Next:** Final Project (build anything using what you've learned)

---

## Overview

Week 9 puts you on the server side. Until now, the browser has been the environment. Flask is a Python web framework — it runs on a server, receives HTTP requests, runs Python code, queries databases, and sends back HTTP responses. A Flask application is the glue between your SQL database (Week 7), your Python logic (Week 6), and your HTML/CSS/JavaScript frontend (Week 8).

Flask is deliberately minimal — it gives you routing, request handling, templating, and sessions, and nothing more. This makes it the right starting point: you understand every line of a Flask app because there is no hidden magic. Real-world frameworks like Django and FastAPI build on the same concepts but add structure on top.

---

## Flask Basics `[HIRE]` `[CORE]`

### Installation and First App

```bash
pip install flask
```

```python
# app.py
from flask import Flask

app = Flask(__name__)   # __name__ tells Flask the location of this module

@app.route("/")
def index():
    return "<h1>Hello, World!</h1>"

if __name__ == "__main__":
    app.run(debug=True)
```

```bash
flask run   # starts the development server on http://127.0.0.1:5000
# or
python app.py
```

`debug=True` enables two things: the **reloader** (restarts the server when you save a file) and the **debugger** (shows an interactive traceback in the browser when an exception occurs). Never use `debug=True` in production — it exposes your source code and allows arbitrary code execution.

### Routes `[HIRE]`

A **route** maps a URL pattern to a Python function. When a request arrives at that URL, Flask calls the function and returns whatever the function returns as the HTTP response.

```python
from flask import Flask

app = Flask(__name__)

@app.route("/")
def index():
    return "Home page"

@app.route("/about")
def about():
    return "About page"

# variable segments — captures part of the URL
@app.route("/user/<username>")
def profile(username):
    return f"Profile of {username}"

# typed variable segments
@app.route("/post/<int:post_id>")
def post(post_id):
    return f"Post number {post_id}"

# multiple methods
@app.route("/login", methods=["GET", "POST"])
def login():
    if request.method == "POST":
        return "Processing login..."
    return "Show login form"
```

**`<username>`** — a **variable segment** in the URL. Flask extracts this part of the URL and passes it as a parameter to the view function. `/user/Mohamed` calls `profile("Mohamed")`; `/user/Aisha` calls `profile("Aisha")`.

**`<int:post_id>`** — a **typed** variable segment. Flask only matches this route if the segment can be converted to an `int`. `/post/42` matches; `/post/abc` returns 404.

### Decorators `[HIRE]`

`@app.route("/")` is a **decorator** — the same concept from CS50P/Python Phase 1. It is syntactic sugar for:

```python
def index():
    return "Home page"

index = app.route("/")(index)
```

The decorator wraps `index` so Flask registers it as the handler for `GET /`. You write `@app.route(...)` above a function to register it. The function itself is unchanged — Flask just adds it to its internal routing table.

### Templates — Jinja2 `[HIRE]`

Returning HTML strings directly from Python functions (`return "<h1>Hello</h1>"`) is unworkable for real pages. Flask uses **Jinja2** — a template engine — to render HTML files with Python data injected into them.

Flask looks for templates in a `templates/` subdirectory:

```
project/
    app.py
    templates/
        layout.html
        index.html
        login.html
    static/
        styles.css
        app.js
```

**`templates/layout.html`** — base template; shared structure:

```html
<!DOCTYPE html>
<html lang="en">
    <head>
        <meta charset="UTF-8">
        <title>{% block title %}CS50 Finance{% endblock %}</title>
        <link rel="stylesheet" href="/static/styles.css">
    </head>
    <body>
        <nav>
            <a href="/">Home</a>
            {% if session.user_id %}
                <a href="/logout">Log Out</a>
            {% else %}
                <a href="/login">Log In</a>
            {% endif %}
        </nav>

        <main>
            {% with messages = get_flashed_messages() %}
                {% if messages %}
                    {% for message in messages %}
                        <div class="alert">{{ message }}</div>
                    {% endfor %}
                {% endif %}
            {% endwith %}

            {% block content %}{% endblock %}
        </main>
    </body>
</html>
```

**`templates/index.html`** — child template that extends the layout:

```html
{% extends "layout.html" %}

{% block title %}Home{% endblock %}

{% block content %}
    <h1>Welcome, {{ name }}!</h1>

    <ul>
        {% for item in items %}
            <li>{{ item.title }} — {{ item.price }}</li>
        {% empty %}
            <li>No items found.</li>
        {% endfor %}
    </ul>
{% endblock %}
```

**Jinja2 syntax `[HIRE]`:**

| Syntax | Purpose |
|--------|---------|
| `{{ variable }}` | Output a variable's value (auto-escaped) |
| `{% if condition %}` ... `{% endif %}` | Conditional block |
| `{% for item in list %}` ... `{% endfor %}` | Loop |
| `{% extends "layout.html" %}` | Inherit from a parent template |
| `{% block name %}` ... `{% endblock %}` | Define a replaceable section |
| `{% include "partial.html" %}` | Include another template |
| `{{ variable \| upper }}` | Apply a filter (`upper`, `lower`, `length`, `default`) |

`{{ variable }}` **auto-escapes** HTML characters — `<`, `>`, `&`, `"` become `&lt;`, `&gt;`, `&amp;`, `&quot;`. This prevents XSS (Cross-Site Scripting) attacks where user-supplied content contains HTML tags. To render raw HTML, use `{{ content | safe }}` — only when the content is from a trusted source you control.

**Rendering templates from Python:**

```python
from flask import Flask, render_template

app = Flask(__name__)

@app.route("/")
def index():
    students = [
        {"name": "Mohamed", "grade": 10},
        {"name": "Aisha", "grade": 11},
    ]
    return render_template("index.html", name="Mohamed", items=students)
```

`render_template` takes the template filename and any keyword arguments — those arguments become variables available inside the template.

---

## Requests and Responses `[HIRE]`

### Reading Request Data

```python
from flask import Flask, request

app = Flask(__name__)

@app.route("/search")
def search():
    # GET /search?q=python&page=2
    query = request.args.get("q")          # "python"
    page  = request.args.get("page", 1)    # "2" (or 1 if missing)
    return f"Searching for: {query}, page {page}"

@app.route("/login", methods=["GET", "POST"])
def login():
    if request.method == "POST":
        username = request.form.get("username")    # from <input name="username">
        password = request.form.get("password")    # from <input name="password">
        return f"Logging in as {username}"
    return render_template("login.html")

@app.route("/api/users", methods=["POST"])
def create_user():
    data = request.get_json()              # parse JSON request body
    name = data["name"]
    return {"id": 1, "name": name}
```

- `request.args` — query string parameters from GET requests (`?key=value`)
- `request.form` — form data from POST requests
- `request.get_json()` — JSON body from API requests
- `request.method` — `"GET"`, `"POST"`, `"PUT"`, etc.
- `request.files` — uploaded files from `<input type="file">`

### Building Responses

```python
from flask import Flask, redirect, url_for, make_response, jsonify, abort

# return a simple string (Flask wraps it in a 200 response)
return "Hello"

# return with a custom status code
return "Not found", 404

# redirect to another route
return redirect("/")
return redirect(url_for("index"))     # url_for generates the URL from function name

# return JSON (for APIs)
return jsonify({"name": "Mohamed", "age": 22})

# abort with an error status — triggers Flask's error handler
abort(403)     # Forbidden
abort(404)     # Not Found

# custom response object — set headers, cookies
response = make_response(render_template("index.html"))
response.headers["X-Custom-Header"] = "value"
response.set_cookie("theme", "dark")
return response
```

**`url_for("function_name")`** generates the URL for a route by its Python function name. If you later change `/login` to `/signin` in `@app.route`, every `url_for("login")` automatically updates — no find-and-replace needed. Always use `url_for` instead of hardcoding paths.

---

## State Management `[HIRE]` `[CORE]`

### HTTP Is Stateless

HTTP is **stateless** — every request is completely independent. The server has no memory of previous requests. When you log in on `/login`, the `/dashboard` request one second later arrives with no information indicating you are the same person who just logged in.

State — "who is this user? are they logged in? what is in their cart?" — must be explicitly persisted and communicated between requests. The two mechanisms are cookies and sessions.

### Cookies `[HIRE]`

A **cookie** is a small piece of text the server sends in an HTTP response header, which the browser stores and sends back with every subsequent request to that domain.

```
Server response:
Set-Cookie: theme=dark; Path=/; HttpOnly; Max-Age=86400

Browser sends with every future request:
Cookie: theme=dark
```

```python
from flask import make_response, request

@app.route("/set-theme")
def set_theme():
    response = make_response(redirect("/"))
    response.set_cookie(
        "theme",
        "dark",
        max_age=86400,    # expires in 24 hours (seconds)
        httponly=True,    # not accessible from JavaScript — prevents XSS theft
        secure=True,      # only sent over HTTPS
        samesite="Lax"    # prevents CSRF — not sent with cross-site requests
    )
    return response

@app.route("/")
def index():
    theme = request.cookies.get("theme", "light")   # default to "light"
    return f"Current theme: {theme}"
```

**Cookie security attributes:**

- `HttpOnly` — the cookie cannot be read by JavaScript (`document.cookie`). Prevents an XSS attack from stealing the cookie.
- `Secure` — the cookie is only sent over HTTPS. Prevents interception over plain HTTP.
- `SameSite=Lax` — the cookie is not sent with requests initiated by other websites. Prevents CSRF (Cross-Site Request Forgery) attacks where a malicious page triggers a state-changing request on your behalf.

### Sessions `[HIRE]`

A **session** is server-side storage for per-user state. Flask's session is implemented as a **signed cookie** — the session data is serialised, encrypted, and stored in a cookie, but signed with the server's `SECRET_KEY` so clients cannot tamper with it.

```python
from flask import Flask, session, redirect, url_for, request

app = Flask(__name__)
app.secret_key = "your-secret-key-here"   # required for signed cookies
# in production: app.secret_key = os.environ["SECRET_KEY"]

@app.route("/login", methods=["POST"])
def login():
    username = request.form.get("username")
    password = request.form.get("password")

    # check credentials against database
    user = db.execute("SELECT * FROM users WHERE username = ?", (username,)).fetchone()

    if user and check_password_hash(user["password_hash"], password):
        session["user_id"] = user["id"]      # store user identity in session
        return redirect(url_for("dashboard"))
    else:
        return render_template("login.html", error="Invalid credentials"), 401

@app.route("/dashboard")
def dashboard():
    if "user_id" not in session:
        return redirect(url_for("login"))    # not logged in — redirect

    user_id = session["user_id"]
    # fetch user data from database using session["user_id"]
    return render_template("dashboard.html")

@app.route("/logout")
def logout():
    session.clear()                          # remove all session data
    return redirect(url_for("index"))
```

`session` behaves like a Python dict — you can get, set, and delete keys. Flask serialises it to JSON, signs it with `SECRET_KEY`, and stores it in a cookie called `session`. On every subsequent request, Flask reads the cookie, verifies the signature, and deserialises the data back into `session`. If the signature does not match (tampered cookie), Flask discards the session.

**`SECRET_KEY`** must be:

- Long (at least 24 random bytes)
- Random (not a word or phrase)
- Secret (never committed to source control)
- Different for each deployment environment

```python
# generate a good secret key
import secrets
print(secrets.token_hex(32))   # 64 hex characters = 32 bytes of randomness
```

### Flash Messages

**Flash messages** are one-time messages stored in the session and displayed once on the next request — typically after a redirect.

```python
from flask import flash, redirect, url_for

@app.route("/delete/<int:item_id>", methods=["POST"])
def delete_item(item_id):
    db.execute("DELETE FROM items WHERE id = ?", (item_id,))
    flash("Item deleted successfully.")
    return redirect(url_for("index"))
```

In the template (already shown in the layout above):

```html
{% with messages = get_flashed_messages() %}
    {% if messages %}
        {% for message in messages %}
            <div class="alert alert-success">{{ message }}</div>
        {% endfor %}
    {% endif %}
{% endwith %}
```

Flash messages solve the **Post/Redirect/Get** pattern: after a POST (form submission), redirect to a GET (page display), and use a flash message to show the result. Without this, refreshing the page after a POST re-submits the form — creating duplicate entries.

---

## A Complete Flask Application

The CS50 Finance problem set (and any real Flask app) combines all of the above. Here is the full structure:

```
finance/
    app.py               ← Flask routes, database queries, session management
    finance.db           ← SQLite database
    helpers.py           ← Utility functions (login_required decorator, etc.)
    requirements.txt     ← pip dependencies
    static/
        styles.css       ← Custom CSS
        favicon.ico
    templates/
        layout.html      ← Base template with nav, flash messages
        index.html       ← Portfolio page
        login.html       ← Login form
        register.html    ← Registration form
        buy.html         ← Buy shares form
        history.html     ← Transaction history
```

```python
# app.py — condensed structure
import sqlite3
from flask import Flask, render_template, request, session, redirect, url_for, flash
from werkzeug.security import generate_password_hash, check_password_hash
from functools import wraps

app = Flask(__name__)
app.secret_key = "dev-secret-change-in-production"

def get_db():
    conn = sqlite3.connect("finance.db")
    conn.row_factory = sqlite3.Row
    return conn

def login_required(f):
    """Decorator that redirects to /login if the user is not logged in."""
    @wraps(f)
    def decorated(*args, **kwargs):
        if "user_id" not in session:
            return redirect(url_for("login"))
        return f(*args, **kwargs)
    return decorated

@app.route("/")
@login_required
def index():
    db = get_db()
    holdings = db.execute(
        "SELECT symbol, SUM(shares) as shares FROM transactions "
        "WHERE user_id = ? GROUP BY symbol HAVING shares > 0",
        (session["user_id"],)
    ).fetchall()
    return render_template("index.html", holdings=holdings)

@app.route("/register", methods=["GET", "POST"])
def register():
    if request.method == "POST":
        username = request.form.get("username")
        password = request.form.get("password")

        if not username or not password:
            return render_template("register.html", error="All fields required"), 400

        db = get_db()
        hash_ = generate_password_hash(password)
        try:
            db.execute(
                "INSERT INTO users (username, hash) VALUES (?, ?)",
                (username, hash_)
            )
            db.commit()
        except sqlite3.IntegrityError:
            return render_template("register.html", error="Username taken"), 400

        flash("Registered successfully. Please log in.")
        return redirect(url_for("login"))

    return render_template("register.html")

@app.route("/login", methods=["GET", "POST"])
def login():
    session.clear()
    if request.method == "POST":
        username = request.form.get("username")
        password = request.form.get("password")

        db = get_db()
        user = db.execute(
            "SELECT * FROM users WHERE username = ?", (username,)
        ).fetchone()

        if user is None or not check_password_hash(user["hash"], password):
            return render_template("login.html", error="Invalid credentials"), 401

        session["user_id"] = user["id"]
        return redirect(url_for("index"))

    return render_template("login.html")

@app.route("/logout")
def logout():
    session.clear()
    return redirect(url_for("login"))
```

Every concept from Weeks 6–9 appears here: Python functions, SQLite queries with parameterised placeholders, Jinja2 templates, HTTP methods, sessions, cookies, password hashing, flash messages, and the decorator pattern for access control.

---

## Key Takeaways

- **Flask** maps URL patterns to Python functions via `@app.route`; the function's return value becomes the HTTP response body
- Variable segments (`<username>`, `<int:id>`) extract parts of the URL and pass them as function parameters
- `@app.route(...)` is a **decorator** — syntactic sugar for registering a function in Flask's routing table
- **Jinja2** templates live in `templates/`; `{{ variable }}` outputs values (auto-escaped); `{% block %}` enables template inheritance from a `layout.html`
- **Auto-escaping** in Jinja2 prevents XSS — `<script>` in user input becomes `&lt;script&gt;` harmlessly; use `| safe` only for trusted content
- `request.args` reads GET query parameters; `request.form` reads POST form data; `request.get_json()` reads JSON API bodies
- `url_for("function_name")` generates URLs from route function names — change the URL path once, all references update automatically
- **HTTP is stateless** — sessions and cookies are the mechanisms for persisting state across requests
- **Sessions** in Flask are signed cookies: data is stored client-side but cryptographically signed with `SECRET_KEY` so clients cannot tamper with it
- `SECRET_KEY` must be long, random, and secret — generate with `secrets.token_hex(32)`; never commit to source control
- Always store passwords as hashes (`generate_password_hash`) and verify with `check_password_hash` — never store or compare plaintext passwords
- The **Post/Redirect/Get** pattern (`flash` → `redirect` → display) prevents duplicate form submissions on page refresh
- `login_required` as a decorator (`@login_required` above a route) is the clean way to protect routes — reusable, readable, and consistent