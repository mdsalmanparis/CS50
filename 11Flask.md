# CS50 — Week 9: Flask

> **Course:** CS50 — Harvard's Introduction to Computer Science
> **Week:** 9 of 10
> **Tags:** `[HIRE]` `[CORE]`
> **Previous:** Week 8 — HTML, CSS, JavaScript (the browser, HTTP, the DOM)
> **Next:** Week 10 / Final Project (build anything using what you have learned)

---

## Overview

Week 9 puts you on the **server side**. Every week until now has been about either the terminal (Weeks 1–7) or the browser (Week 8). Flask is Python running on a server — it receives HTTP requests, executes Python logic, queries databases, and sends back HTTP responses.

Flask is the glue layer that connects everything:

```
Browser (Week 8)  ←──HTTP──→  Flask / Python (Week 9)  ←──SQL──→  SQLite (Week 7)
HTML / CSS / JS                 Routes / Sessions                   Users / Data
```

Flask is deliberately minimal. It gives you routing, request handling, templating, and sessions — and nothing more. There is no hidden magic. Every line of a Flask app is visible and understandable. This is why it is the right first framework: you learn the concepts, not a framework's conventions.

Django and FastAPI build on the same concepts but add structure and features on top. After Flask, both feel familiar.

---

## Flask Basics `[HIRE]` `[CORE]`

### Installation and First App

```bash
pip install flask
```

```python
# app.py
from flask import Flask

app = Flask(__name__)   # __name__ tells Flask this module's location

@app.route("/")
def index():
    return "<h1>Hello, World!</h1>"

if __name__ == "__main__":
    app.run(debug=True)
```

```bash
flask run          # starts on http://127.0.0.1:5000
python app.py      # alternative
```

`debug=True` enables:

- **Reloader** — automatically restarts the server when you save a file; no manual restart needed during development
- **Debugger** — shows an interactive traceback in the browser when an exception occurs; you can inspect variables at any frame in the call stack

Never use `debug=True` in production. The interactive debugger allows arbitrary Python code execution in the browser — anyone who can trigger an exception can run commands on your server.

### Routes `[HIRE]`

A **route** maps a URL pattern to a Python function. When a request arrives at that URL, Flask calls the corresponding function and uses its return value as the HTTP response body.

```python
from flask import Flask

app = Flask(__name__)

@app.route("/")
def index():
    return "<h1>Home</h1>"

@app.route("/about")
def about():
    return "<p>About this app.</p>"

# variable segment — extracts part of the URL as a parameter
@app.route("/user/<name>")
def user(name):
    return f"Hello, {name}!"

# typed variable segment — only matches if the segment converts to int
@app.route("/post/<int:post_id>")
def post(post_id):
    return f"Post number {post_id}"

# route that accepts both GET and POST
@app.route("/login", methods=["GET", "POST"])
def login():
    if request.method == "POST":
        return "Processing login..."
    return "Show login form"
```

**`<name>`** — a **variable segment**. Flask extracts this portion of the URL and passes it as a parameter to the view function. `/user/Mohamed` calls `user("Mohamed")`; `/user/Aisha` calls `user("Aisha")`. One route definition handles every possible value.

**`<int:post_id>`** — a **typed** variable segment. Flask only matches this route if the segment can be converted to `int`. `/post/42` matches and calls `post(42)`. `/post/abc` returns 404 automatically — the type conversion fails.

**`methods=["GET", "POST"]`** — by default, routes only accept `GET`. To accept `POST` (form submissions), you must declare it explicitly. A `POST` request to a route that only accepts `GET` returns a `405 Method Not Allowed` response.

### Decorators `[HIRE]`

`@app.route("/")` is a **decorator** — a Python function that wraps another function. It is syntactic sugar for:

```python
def index():
    return "<h1>Hello</h1>"

index = app.route("/")(index)
```

`app.route("/")` returns a decorator function. That decorator function takes `index` as its argument, registers it with Flask's internal routing table, and returns it unchanged. The result: `index` is both a regular Python function you can call directly **and** a registered route handler Flask will call when `GET /` arrives.

This is the same decorator pattern from your Python curriculum (Phase 1 — Decorators). Week 9 is the first time you use it in a real-world context rather than as an academic exercise. Every Flask route, every `@login_required` guard, and every Flask extension (Flask-Login, Flask-SQLAlchemy) works through this mechanism.

### Project Structure

A Flask project larger than a single file follows this layout:

```
project/
    app.py                ← Flask application factory and routes
    helpers.py            ← Utility functions and custom decorators
    finance.db            ← SQLite database file
    requirements.txt      ← pip dependencies (flask, werkzeug, etc.)
    static/
        styles.css        ← Custom CSS
        app.js            ← Custom JavaScript
        favicon.ico
    templates/
        layout.html       ← Base template (nav, flash messages, footer)
        index.html        ← Homepage
        login.html        ← Login form
        register.html     ← Registration form
        buy.html          ← Buy shares
        history.html      ← Transaction history table
```

Flask finds templates in `templates/` and static files in `static/` automatically — you do not configure these paths.

### Templates — Jinja2 `[HIRE]`

Returning raw HTML strings from Python functions is unworkable for real pages. Flask uses **Jinja2** — a template engine — to render `.html` files with Python data injected into them.

**`templates/layout.html`** — base template; shared structure all pages inherit:

```html
<!DOCTYPE html>
<html lang="en">
    <head>
        <meta charset="UTF-8">
        <meta name="viewport" content="width=device-width, initial-scale=1.0">
        <title>{% block title %}Finance{% endblock %}</title>
        <link rel="stylesheet" href="/static/styles.css">
    </head>
    <body>
        <nav>
            {% if session.user_id %}
                <a href="/portfolio">Portfolio</a>
                <a href="/logout">Log Out</a>
            {% else %}
                <a href="/login">Log In</a>
                <a href="/register">Register</a>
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

**`templates/index.html`** — child template:

```html
{% extends "layout.html" %}

{% block title %}Portfolio{% endblock %}

{% block content %}
    <h1>Welcome, {{ username }}!</h1>

    <table>
        <thead>
            <tr><th>Symbol</th><th>Shares</th><th>Price</th></tr>
        </thead>
        <tbody>
            {% for row in holdings %}
                <tr>
                    <td>{{ row.symbol }}</td>
                    <td>{{ row.shares }}</td>
                    <td>${{ "%.2f" | format(row.price) }}</td>
                </tr>
            {% else %}
                <tr><td colspan="3">No holdings.</td></tr>
            {% endfor %}
        </tbody>
    </table>
{% endblock %}
```

**Jinja2 syntax reference `[HIRE]`:**

| Syntax | Purpose |
|--------|---------|
| `{{ variable }}` | Output a value — auto-escaped to prevent XSS |
| `{{ value \| filter }}` | Apply a filter: `upper`, `lower`, `length`, `default`, `format` |
| `{% if condition %}` ... `{% endif %}` | Conditional block |
| `{% elif condition %}` | Additional condition branch |
| `{% else %}` | Fallback branch |
| `{% for item in list %}` ... `{% endfor %}` | Loop |
| `{% else %}` inside `{% for %}` | Runs if the list is empty |
| `{% extends "layout.html" %}` | Inherit from a parent template |
| `{% block name %}` ... `{% endblock %}` | Replaceable section |
| `{% include "partial.html" %}` | Embed another template inline |
| `{# comment #}` | Template comment — not rendered in output |
| `{{ content \| safe }}` | Render raw HTML — only for trusted content |

**Auto-escaping** is Jinja2's default behaviour. `{{ variable }}` converts `<`, `>`, `&`, `"` to their HTML entities (`&lt;`, `&gt;`, `&amp;`, `&quot;`). If `variable` contains `<script>alert('xss')</script>`, it renders as visible text — not executable code. This prevents **XSS (Cross-Site Scripting)** attacks automatically without any extra code from you.

Use `{{ content | safe }}` only when the HTML comes from a source you fully control — never from user input.

**Rendering templates from Python:**

```python
from flask import Flask, render_template

app = Flask(__name__)

@app.route("/")
def index():
    holdings = [
        {"symbol": "AAPL", "shares": 5, "price": 189.50},
        {"symbol": "NVDA", "shares": 2, "price": 875.30},
    ]
    return render_template("index.html", username="Mohamed", holdings=holdings)
```

`render_template` takes the template filename and keyword arguments. Each keyword argument becomes a variable in the template's scope. The function reads the file from `templates/`, substitutes all Jinja2 expressions, and returns the resulting HTML string as the response body.

---

## Requests and Responses `[HIRE]` `[CORE]`

### Reading Request Data

The `request` object, imported from `flask`, represents the current HTTP request. It is populated automatically before your route function runs.

```python
from flask import Flask, request

app = Flask(__name__)

# Reading GET query parameters: /search?q=python&page=2
@app.route("/search")
def search():
    query = request.args.get("q")           # "python" — returns None if missing
    page  = request.args.get("page", 1)     # "2" — second arg is the default
    page  = int(page)                       # args values are always strings
    return f"Results for '{query}', page {page}"

# Reading POST form data
@app.route("/login", methods=["GET", "POST"])
def login():
    if request.method == "POST":
        username = request.form.get("username")   # from <input name="username">
        password = request.form.get("password")   # from <input name="password">
        # validate, then respond
        return f"Logging in as: {username}"
    return render_template("login.html")

# Reading JSON body (for API endpoints)
@app.route("/api/users", methods=["POST"])
def create_user():
    data = request.get_json()       # parses the JSON request body
    name = data.get("name")
    age  = data.get("age")
    return {"id": 1, "name": name, "age": age}, 201
```

**`request.args`** — a dict-like object of query string parameters. Available on any request method. Values are always strings.

**`request.form`** — a dict-like object of form data submitted via `method="POST"`. Only populated for `POST` requests with `Content-Type: application/x-www-form-urlencoded` or `multipart/form-data`.

**`request.get_json()`** — parses a JSON request body. Used for API endpoints where the client sends `Content-Type: application/json`. Returns `None` if the body is not valid JSON or the Content-Type header is missing.

**Other useful `request` attributes:**

```python
request.method        # "GET", "POST", "PUT", "DELETE"
request.path          # "/login" — the URL path without query string
request.host          # "localhost:5000"
request.files         # uploaded files from <input type="file">
request.cookies       # dict of cookies sent by the browser
request.headers       # HTTP request headers
request.remote_addr   # client's IP address
```

### Building Responses `[HIRE]`

```python
from flask import Flask, render_template, redirect, url_for, jsonify, abort, make_response

# return a string — Flask wraps it in a 200 OK response
return "Hello, World!"

# return a string with a custom status code
return "Not authorised", 401
return render_template("error.html", message="Forbidden"), 403

# redirect to another URL
return redirect("/")
return redirect("https://cs50.harvard.edu")

# redirect using url_for — generates URL from function name
return redirect(url_for("index"))
return redirect(url_for("user", name="Mohamed"))   # passes URL parameters

# return JSON (for API endpoints)
return jsonify({"name": "Mohamed", "age": 22})
return jsonify(holdings), 200

# abort with a standard HTTP error — triggers Flask's error handler
abort(404)    # Not Found
abort(403)    # Forbidden
abort(400)    # Bad Request

# custom response object — for setting headers or cookies
response = make_response(render_template("index.html"))
response.headers["Cache-Control"] = "no-store"
response.set_cookie("theme", "dark", httponly=True)
return response
```

**`url_for("function_name")` `[HIRE]`** generates URLs from Python function names instead of hardcoding path strings. If you change `@app.route("/login")` to `@app.route("/signin")`, every `url_for("login")` in your templates and Python code updates automatically. Hardcoded paths require a find-and-replace across the entire codebase. Always use `url_for` for internal links.

```python
url_for("index")               # "/"
url_for("user", name="Mohamed") # "/user/Mohamed"
url_for("static", filename="styles.css")  # "/static/styles.css"
```

### Error Handlers

Flask lets you define custom pages for HTTP error codes:

```python
@app.errorhandler(404)
def not_found(e):
    return render_template("404.html"), 404

@app.errorhandler(500)
def server_error(e):
    return render_template("500.html"), 500
```

Without custom handlers, Flask returns its default plain-text error pages. Custom handlers return branded, helpful error pages that fit your app's design.

---

## State Management `[HIRE]` `[CORE]`

### HTTP Is Stateless

HTTP is **stateless** — every request is completely independent. When a browser sends `GET /dashboard`, the server receives that request with no memory of who made the previous request. There is no automatic link between the login request one second ago and the dashboard request now.

This is not a bug. Statelessness makes the web scalable — any server can handle any request, because no server holds per-user memory. But it means state ("who is this user? are they logged in?") must be explicitly preserved and communicated with every request.

The two mechanisms for this are **cookies** and **sessions**.

### Cookies `[HIRE]`

A **cookie** is a small piece of text the server sends in an HTTP `Set-Cookie` response header. The browser stores it and sends it back with every subsequent request to that domain in a `Cookie` request header.

```
Server → Browser:
Set-Cookie: theme=dark; Path=/; HttpOnly; Secure; SameSite=Lax; Max-Age=86400

Browser → Server (on every subsequent request):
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
        max_age=86400,       # expire after 24 hours (in seconds)
        httponly=True,       # cannot be read by JavaScript — prevents XSS theft
        secure=True,         # only sent over HTTPS — prevents interception
        samesite="Lax"       # not sent with cross-origin requests — prevents CSRF
    )
    return response

@app.route("/")
def index():
    theme = request.cookies.get("theme", "light")   # default to "light"
    return f"Current theme: {theme}"
```

**Cookie security attributes — all three should be set for sensitive cookies `[HIRE]`:**

- **`HttpOnly`** — the cookie is inaccessible to JavaScript (`document.cookie` cannot read it). An XSS attack that injects JavaScript into your page cannot steal the session cookie.
- **`Secure`** — the browser only sends this cookie over HTTPS connections. Prevents session hijacking over unencrypted HTTP (coffee shop Wi-Fi).
- **`SameSite=Lax`** — the cookie is not sent with requests that originate from another domain. Prevents CSRF (Cross-Site Request Forgery), where a malicious page tricks your browser into making a state-changing request to your site using your cookies.

### Sessions `[HIRE]`

A **session** is Flask's abstraction for per-user server-side state. Flask's default session implementation is a **signed cookie** — the session data is serialised to JSON and signed with the server's `SECRET_KEY`, then stored in a cookie.

This means:

- Session data is stored **in the browser** (in the cookie), not in server memory
- The signature proves the data has not been tampered with — if a user modifies the cookie, the signature fails and Flask discards the session
- `SECRET_KEY` is the cryptographic secret that makes the signature trustworthy — it must be secret

```python
from flask import Flask, session, redirect, url_for, request, render_template
from werkzeug.security import generate_password_hash, check_password_hash

app = Flask(__name__)
app.secret_key = "dev-only-change-in-production"
# production: app.secret_key = os.environ["SECRET_KEY"]

@app.route("/login", methods=["GET", "POST"])
def login():
    session.clear()    # clear any existing session before logging in

    if request.method == "POST":
        username = request.form.get("username")
        password = request.form.get("password")

        # look up user in database
        db = get_db()
        user = db.execute(
            "SELECT * FROM users WHERE username = ?", (username,)
        ).fetchone()

        # check credentials
        if user is None or not check_password_hash(user["hash"], password):
            return render_template("login.html", error="Invalid credentials"), 401

        # credentials valid — store user identity in session
        session["user_id"] = user["id"]
        return redirect(url_for("index"))

    return render_template("login.html")

@app.route("/")
def index():
    # check session — if no user_id, redirect to login
    if "user_id" not in session:
        return redirect(url_for("login"))

    user_id = session["user_id"]              # retrieve from session
    user_id = session.get("user_id")          # safe version — returns None if missing
    return render_template("index.html", user_id=user_id)

@app.route("/logout")
def logout():
    session.clear()    # remove all session data
    return redirect(url_for("login"))
```

`session` behaves exactly like a Python `dict`. You read and write keys with the standard dict syntax. Flask serialises the entire dict to JSON, signs it, and sends it as a cookie named `session` with every response. On the next request, Flask reads the cookie, verifies the signature, and deserialises it back into `session`.

### `SECRET_KEY` `[HIRE]`

`SECRET_KEY` is the HMAC signing key for sessions. Its security properties:

- **Must be secret** — if an attacker knows it, they can forge any session (including setting `session["user_id"]` to any user's id, bypassing authentication entirely)
- **Must be random** — not a word, not a phrase, not `"supersecret"`
- **Must be long** — at least 24 bytes (48 hex characters)
- **Must be unique per environment** — development and production must use different keys
- **Must not be in source control** — use environment variables

```python
# generate a cryptographically secure secret key
import secrets
print(secrets.token_hex(32))   # 64 hex characters = 32 bytes of entropy
# example: a3f8e2b1d9c47f8e16a2c3b5d7e9f1a3b5c7d9e1f3a5b7c9d1e3f5a7b9c1d3e5
```

```python
# app.py — load from environment, never hardcode in production
import os

app.secret_key = os.environ.get("SECRET_KEY")
if not app.secret_key:
    raise RuntimeError("SECRET_KEY environment variable not set")
```

### Flash Messages `[HIRE]`

**Flash messages** are one-time notifications stored in the session and displayed once on the next page load. They are the standard way to show "success" or "error" feedback after a redirect.

```python
from flask import flash, redirect, url_for

@app.route("/buy", methods=["POST"])
def buy():
    symbol = request.form.get("symbol").upper()
    shares = int(request.form.get("shares"))

    # ... execute the purchase ...

    flash(f"Bought {shares} shares of {symbol}.")
    return redirect(url_for("index"))   # redirect; flash message shown on index

@app.route("/register", methods=["POST"])
def register():
    # ... on duplicate username:
    flash("That username is already taken.", "error")   # optional category
    return redirect(url_for("register"))
```

In `layout.html` (shown once, then cleared automatically):

```html
{% with messages = get_flashed_messages(with_categories=true) %}
    {% if messages %}
        {% for category, message in messages %}
            <div class="alert alert-{{ category }}">{{ message }}</div>
        {% endfor %}
    {% endif %}
{% endwith %}
```

Flash messages solve the **Post/Redirect/Get (PRG) pattern**:

1. User submits a form → `POST /buy`
2. Server processes the purchase → stores flash message → `302 redirect` to `GET /`
3. Browser follows redirect → `GET /` → flash message displayed, then cleared

Without this pattern, if the user refreshes after the POST, the browser re-submits the form — buying the shares a second time. Redirecting after POST ensures a refresh only re-fetches the GET page.

### `login_required` Decorator `[HIRE]`

Rather than writing the session check (`if "user_id" not in session: redirect(...)`) in every protected route, encapsulate it as a reusable decorator:

```python
# helpers.py
from functools import wraps
from flask import session, redirect, url_for

def login_required(f):
    """Redirect to /login if the user is not logged in."""
    @wraps(f)
    def decorated(*args, **kwargs):
        if session.get("user_id") is None:
            return redirect(url_for("login"))
        return f(*args, **kwargs)
    return decorated
```

```python
# app.py
from helpers import login_required

@app.route("/")
@login_required
def index():
    # only reaches here if user_id is in session
    return render_template("index.html")

@app.route("/buy", methods=["GET", "POST"])
@login_required
def buy():
    return render_template("buy.html")
```

`@login_required` wraps the route function. When a request arrives, the decorator runs first — checks the session, redirects to login if needed, or calls the original route function if the session is valid. One decorator replaces the same three lines in every protected route.

`@wraps(f)` preserves the original function's `__name__` and `__doc__` — without it, Flask sees all decorated routes as a function named `decorated`, which breaks `url_for`.

---

## Password Security `[HIRE]`

Passwords must never be stored in plain text. If the database is breached, plain-text passwords expose every user's credentials immediately — and because people reuse passwords, this compromises their accounts on other sites too.

**Always store password hashes.** A cryptographic hash is a one-way function — easy to compute from the password, computationally infeasible to reverse.

```python
from werkzeug.security import generate_password_hash, check_password_hash

# registration — hash before storing
password = request.form.get("password")
hash_ = generate_password_hash(password)
db.execute("INSERT INTO users (username, hash) VALUES (?, ?)", (username, hash_))

# login — hash the attempt and compare
stored_hash = user["hash"]                          # from the database
if check_password_hash(stored_hash, attempt):
    # correct password
else:
    # wrong password
```

`generate_password_hash` uses **pbkdf2:sha256** by default — a slow key derivation function with a random salt baked in. The salt ensures two users with the same password have different hashes, defeating precomputed rainbow table attacks. The slowness (thousands of iterations of SHA-256) means brute-forcing all possible passwords takes years, not seconds.

`check_password_hash` extracts the salt and iteration count from the stored hash, re-derives the hash from the provided password, and compares — all without ever "decrypting" the stored hash.

**Never:**

```python
# never store plain text
db.execute("INSERT INTO users (username, password) VALUES (?, ?)", (username, password))

# never compare plain text
if user["password"] == attempt: ...

# never use a simple hash without salt (MD5, SHA1, plain SHA256)
import hashlib
h = hashlib.sha256(password.encode()).hexdigest()   # WRONG — no salt, too fast
```

---

## A Complete Flask Application `[HIRE]`

Putting all of Week 9 together — a condensed but complete Flask application with registration, login, a protected route, and database access:

```python
# app.py
import os
import sqlite3
from functools import wraps

from flask import (
    Flask, render_template, request, session,
    redirect, url_for, flash, jsonify
)
from werkzeug.security import generate_password_hash, check_password_hash

app = Flask(__name__)
app.secret_key = os.environ.get("SECRET_KEY", "dev-only-do-not-use-in-production")


# ── Database helper ────────────────────────────────────────────────────────────

def get_db():
    conn = sqlite3.connect("app.db")
    conn.row_factory = sqlite3.Row   # allows column access by name: row["username"]
    return conn


# ── Decorator ─────────────────────────────────────────────────────────────────

def login_required(f):
    @wraps(f)
    def decorated(*args, **kwargs):
        if session.get("user_id") is None:
            return redirect(url_for("login"))
        return f(*args, **kwargs)
    return decorated


# ── Public routes ──────────────────────────────────────────────────────────────

@app.route("/register", methods=["GET", "POST"])
def register():
    if request.method == "POST":
        username = request.form.get("username", "").strip()
        password = request.form.get("password", "")
        confirm  = request.form.get("confirm", "")

        if not username or not password:
            flash("All fields are required.", "error")
            return redirect(url_for("register"))

        if password != confirm:
            flash("Passwords do not match.", "error")
            return redirect(url_for("register"))

        db = get_db()
        try:
            db.execute(
                "INSERT INTO users (username, hash) VALUES (?, ?)",
                (username, generate_password_hash(password))
            )
            db.commit()
        except sqlite3.IntegrityError:
            flash("Username already taken.", "error")
            return redirect(url_for("register"))

        flash("Registered successfully. Please log in.")
        return redirect(url_for("login"))

    return render_template("register.html")


@app.route("/login", methods=["GET", "POST"])
def login():
    session.clear()

    if request.method == "POST":
        username = request.form.get("username", "").strip()
        password = request.form.get("password", "")

        db = get_db()
        user = db.execute(
            "SELECT * FROM users WHERE username = ?", (username,)
        ).fetchone()

        if user is None or not check_password_hash(user["hash"], password):
            flash("Invalid username or password.", "error")
            return redirect(url_for("login"))

        session["user_id"]  = user["id"]
        session["username"] = user["username"]
        return redirect(url_for("index"))

    return render_template("login.html")


@app.route("/logout")
def logout():
    session.clear()
    return redirect(url_for("login"))


# ── Protected routes ───────────────────────────────────────────────────────────

@app.route("/")
@login_required
def index():
    db = get_db()
    items = db.execute(
        "SELECT * FROM items WHERE user_id = ? ORDER BY created_at DESC",
        (session["user_id"],)
    ).fetchall()
    return render_template("index.html", username=session["username"], items=items)


@app.route("/add", methods=["POST"])
@login_required
def add():
    title = request.form.get("title", "").strip()
    if not title:
        flash("Title cannot be empty.", "error")
        return redirect(url_for("index"))

    db = get_db()
    db.execute(
        "INSERT INTO items (user_id, title) VALUES (?, ?)",
        (session["user_id"], title)
    )
    db.commit()
    flash(f"'{title}' added.")
    return redirect(url_for("index"))


@app.route("/delete/<int:item_id>", methods=["POST"])
@login_required
def delete(item_id):
    db = get_db()
    # confirm the item belongs to the current user before deleting
    item = db.execute(
        "SELECT * FROM items WHERE id = ? AND user_id = ?",
        (item_id, session["user_id"])
    ).fetchone()

    if item is None:
        abort(403)   # this item does not belong to the logged-in user

    db.execute("DELETE FROM items WHERE id = ?", (item_id,))
    db.commit()
    flash("Item deleted.")
    return redirect(url_for("index"))


# ── Error handlers ─────────────────────────────────────────────────────────────

@app.errorhandler(403)
def forbidden(e):
    return render_template("error.html", code=403, message="Forbidden"), 403

@app.errorhandler(404)
def not_found(e):
    return render_template("error.html", code=404, message="Page not found"), 404

@app.errorhandler(500)
def server_error(e):
    return render_template("error.html", code=500, message="Server error"), 500


if __name__ == "__main__":
    app.run(debug=True)
```

The `delete` route shows one critical security pattern: before deleting any row, verify it belongs to the current user. Without `AND user_id = ?`, a logged-in user could delete any other user's items by guessing item IDs — an **Insecure Direct Object Reference (IDOR)** vulnerability.

---

## Key Takeaways

- **Flask** maps URL patterns to Python functions via `@app.route`; the function's return value is the HTTP response body
- **Variable segments** (`<name>`, `<int:id>`) extract URL parts and pass them as function parameters; typed segments (`<int:id>`) reject non-matching URLs with 404
- **`methods=["GET", "POST"]`** must be declared explicitly; routes only accept `GET` by default
- `@app.route(...)` is a **decorator** — the same mechanism you learned in the Python curriculum, now applied to real web routing
- **Jinja2** templates live in `templates/`; `{{ variable }}` auto-escapes HTML to prevent XSS; `{% block %}` / `{% extends %}` enables template inheritance from a shared `layout.html`
- `request.args.get("key")` reads GET query parameters; `request.form.get("key")` reads POST form data; `request.get_json()` reads JSON API bodies
- **`url_for("function_name")`** generates URLs from route function names — change the path in `@app.route` once, all references update automatically
- **HTTP is stateless** — sessions and cookies are the mechanisms for persisting identity across requests
- Flask **sessions** are signed cookies — serialised to JSON, signed with `SECRET_KEY`, stored in the browser; the signature makes tampering detectable
- **`SECRET_KEY`** must be long, random, and secret — generate with `secrets.token_hex(32)`; store in an environment variable, never in source code
- Flask sessions behave like a Python `dict` — `session["user_id"] = 1` to set, `session.get("user_id")` to read safely, `session.clear()` on logout
- **Flash messages** + **Post/Redirect/Get** prevent duplicate form submissions on page refresh; always redirect after a successful POST
- **`@login_required`** as a custom decorator centralises the session check in one place — one function, applied to every protected route
- Always use `werkzeug`'s `generate_password_hash` / `check_password_hash` — never store plain-text passwords or use raw SHA hashes without salt
- Before modifying or deleting a database row, verify `WHERE id = ? AND user_id = ?` — missing the user check is an IDOR vulnerability