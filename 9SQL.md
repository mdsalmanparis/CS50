# CS50 — Week 7: SQL

> **Course:** CS50 — Harvard's Introduction to Computer Science
> **Week:** 7 of 10
> **Tags:** `[HIRE]` `[CORE]`
> **Previous:** Week 6 — Python (dynamic typing, built-in data structures, modules)
> **Next:** Week 8 — HTML, CSS, JavaScript (the web, HTTP, the browser)

---

## Overview

Every application that persists data beyond a single run uses a database. The score you saved in a game, the tweet you posted, the order you placed, the account you created — all of it lives in a database. SQL (Structured Query Language) is the language used to create, read, update, and delete that data, and it has been the dominant database language for over 40 years.

Week 7 teaches you to think relationally — how to model real-world data as tables with well-defined relationships, how to query across multiple tables simultaneously, and how to protect that data against corruption and attack. Every backend you build in Weeks 8–9 will talk to a database using exactly what is covered here.

---

## Tables and Types `[CORE]`

### Relational Databases

A **relational database** stores data in **tables** — two-dimensional structures of rows and columns. Each table represents one type of entity. Each **row** is one instance of that entity. Each **column** is one attribute.

```
users table:
┌────┬──────────┬─────┬────────────────────┐
│ id │ name     │ age │ email              │
├────┼──────────┼─────┼────────────────────┤
│  1 │ Mohamed  │  22 │ m@example.com      │
│  2 │ Aisha    │  25 │ a@example.com      │
│  3 │ Ravi     │  19 │ r@example.com      │
└────┴──────────┴─────┴────────────────────┘
```

The "relational" in relational database refers to **relations between tables** — a users table relates to an orders table through a shared column (typically a primary key and a foreign key). This structure eliminates redundancy: you store a user's name once in `users`, not on every row in `orders`.

The underlying theory (relational algebra) was formalised by Edgar Codd at IBM in 1970. Every major database today — PostgreSQL, MySQL, SQLite, SQL Server, Oracle — implements relational algebra and speaks SQL (with minor dialect differences).

### SQLite

**SQLite** is the database CS50 uses. Unlike PostgreSQL or MySQL, SQLite:

- Stores the entire database in a **single `.db` file** — no server process, no network connection, no configuration
- Runs in the same process as your application (linked as a library)
- Is the most widely deployed database engine in the world — it is embedded in every Android device, every iOS device, every Firefox installation, and every Chrome installation

The tradeoff: SQLite does not support multiple simultaneous writers, making it unsuitable for high-traffic production web applications. For those, you use PostgreSQL (which CS50W uses) or MySQL.

```bash
# open or create a database file
sqlite3 school.db

# in the sqlite3 REPL:
.tables              -- list all tables
.schema users        -- show CREATE TABLE statement for users
.mode column         -- display results as aligned columns
.headers on          -- show column names in output
.quit                -- exit
```

### Column Types in SQLite `[HIRE]`

SQLite uses **type affinity** — it suggests a storage class but is flexible about what it actually stores. The five affinities:

| Type | Stored as | Use for |
|------|-----------|---------|
| `TEXT` | String | Names, emails, descriptions, any text |
| `INTEGER` | Signed integer (1–8 bytes) | IDs, counts, ages, boolean (0/1) |
| `REAL` | 8-byte IEEE 754 float | Prices, measurements, coordinates |
| `BLOB` | Raw bytes, no conversion | Images, files, binary data |
| `NUMERIC` | Integer or real, depending on value | Currency (though see below) |

**Currency and `NUMERIC`:** never store money as `REAL` — floating-point imprecision (Week 1's gotcha) means `0.1 + 0.2 ≠ 0.3`. Store prices as `INTEGER` cents (or paise, fils, etc.) and divide by 100 for display, or use `TEXT` with a fixed decimal format. This is the same advice for every database, not just SQLite.

**Booleans:** SQLite has no `BOOLEAN` type. Store `0` for false and `1` for true in an `INTEGER` column. SQLite will accept `TRUE` and `FALSE` keywords but stores them as `1` and `0` internally.

### Creating a Table

```sql
CREATE TABLE users (
    id    INTEGER PRIMARY KEY AUTOINCREMENT,
    name  TEXT    NOT NULL,
    age   INTEGER NOT NULL CHECK(age >= 0),
    email TEXT    NOT NULL UNIQUE
);
```

- `PRIMARY KEY AUTOINCREMENT` — SQLite automatically assigns an incrementing integer id to every new row
- `NOT NULL` — the column must have a value; INSERT without it fails
- `CHECK(age >= 0)` — enforces a business rule at the database level
- `UNIQUE` — no two rows can share the same email

`CREATE TABLE IF NOT EXISTS users (...)` — the `IF NOT EXISTS` guard prevents an error if the table already exists, making the statement safe to run on every application start.

---

## SQL Statements `[HIRE]` `[CORE]`

SQL has four core data manipulation statements, often abbreviated **CRUD**: Create (INSERT), Read (SELECT), Update (UPDATE), Delete (DELETE).

### SELECT — Reading Data

`SELECT` is the most used SQL statement. Every query that retrieves data is a SELECT.

```sql
-- select specific columns from a table
SELECT name, age FROM users;

-- select all columns
SELECT * FROM users;

-- filter with WHERE
SELECT name, age FROM users WHERE age > 18;

-- sort results
SELECT name, age FROM users WHERE age > 18 ORDER BY name ASC;
SELECT name, age FROM users ORDER BY age DESC;

-- limit results
SELECT name FROM users ORDER BY age DESC LIMIT 5;

-- combined
SELECT name, age
FROM users
WHERE age BETWEEN 18 AND 30
ORDER BY name ASC
LIMIT 10;
```

**`WHERE` clause operators:**

| Operator | Meaning | Example |
|----------|---------|---------|
| `=` | equal | `WHERE age = 22` |
| `!=` or `<>` | not equal | `WHERE status != 'banned'` |
| `<`, `>`, `<=`, `>=` | comparison | `WHERE age >= 18` |
| `BETWEEN a AND b` | inclusive range | `WHERE age BETWEEN 18 AND 65` |
| `LIKE 'pattern'` | pattern match | `WHERE name LIKE 'Mo%'` |
| `IN (val1, val2)` | set membership | `WHERE city IN ('Chennai', 'Mumbai')` |
| `IS NULL` | null check | `WHERE email IS NULL` |
| `IS NOT NULL` | non-null check | `WHERE email IS NOT NULL` |
| `AND`, `OR`, `NOT` | combine conditions | `WHERE age > 18 AND email IS NOT NULL` |

**`LIKE` patterns:** `%` matches zero or more of any character; `_` matches exactly one character.

```sql
WHERE name LIKE 'Mo%'      -- starts with "Mo": Mohamed, Morgan, Monica...
WHERE email LIKE '%@gmail%' -- contains "@gmail": any Gmail address
WHERE name LIKE 'M_h%'    -- M, any one char, h, then anything: Mohamed, Mahan...
```

**Aggregate functions — computing across rows:**

```sql
SELECT COUNT(*) FROM users;                        -- total number of rows
SELECT COUNT(*) FROM users WHERE age > 18;         -- rows matching condition
SELECT AVG(age) FROM users;                        -- average age
SELECT MIN(age), MAX(age) FROM users;              -- youngest and oldest
SELECT SUM(amount) FROM orders WHERE user_id = 1; -- total spend for user 1
```

**`GROUP BY` — aggregate per group:**

```sql
-- count users per city
SELECT city, COUNT(*) AS user_count
FROM users
GROUP BY city
ORDER BY user_count DESC;

-- average order amount per user
SELECT user_id, AVG(amount) AS avg_order
FROM orders
GROUP BY user_id
HAVING AVG(amount) > 100;   -- HAVING filters on aggregates; WHERE cannot
```

`HAVING` is `WHERE` for aggregated results. `WHERE age > 18` filters individual rows before grouping; `HAVING COUNT(*) > 5` filters groups after aggregation.

### INSERT — Adding Data

```sql
-- insert a single row
INSERT INTO users (name, age, email)
VALUES ('Mohamed', 22, 'm@example.com');

-- insert multiple rows at once
INSERT INTO users (name, age, email) VALUES
    ('Aisha', 25, 'a@example.com'),
    ('Ravi',  19, 'r@example.com'),
    ('Sara',  28, 's@example.com');
```

Columns with `AUTOINCREMENT` (like `id`) are omitted — the database fills them in. Columns with `NOT NULL` and no `DEFAULT` must be included — omitting them causes an error.

### UPDATE — Modifying Data `[HIRE]`

```sql
-- update one column for rows matching a condition
UPDATE users SET age = 23 WHERE name = 'Mohamed';

-- update multiple columns
UPDATE users SET age = 23, email = 'new@example.com' WHERE id = 1;

-- update all rows (intentional — no WHERE clause)
UPDATE products SET in_stock = 0;
```

**Always include a `WHERE` clause in UPDATE unless you intentionally mean to update every row.** An `UPDATE users SET age = 0` with no `WHERE` sets every user's age to zero — there is no undo in a running database without a transaction.

### DELETE — Removing Data `[HIRE]`

```sql
-- delete rows matching a condition
DELETE FROM users WHERE age < 18;

-- delete one specific row
DELETE FROM users WHERE id = 3;

-- delete all rows (table structure remains)
DELETE FROM users;

-- delete table entirely
DROP TABLE users;
```

`DELETE FROM users` removes all rows but keeps the table. `DROP TABLE users` removes the table itself. Like UPDATE without WHERE, `DELETE FROM users` with no condition is permanent and immediate — hence the importance of transactions.

---

## Constraints and Indexes `[HIRE]` `[CORE]`

### Constraints

**Constraints** are rules enforced by the database on every INSERT and UPDATE. They catch data integrity violations at the database level — not in application code — which means they hold even if someone inserts directly via the SQLite CLI, a migration script, or a different application.

**`NOT NULL`** — the column must always have a value. An INSERT that omits this column or sets it to `NULL` fails with an error.

```sql
name TEXT NOT NULL
```

**`UNIQUE`** — no two rows can have the same value in this column. A second INSERT with the same email fails.

```sql
email TEXT UNIQUE
```

**`PRIMARY KEY`** — uniquely identifies every row. Implies `NOT NULL` and `UNIQUE`. A table should have exactly one primary key. By convention it is an auto-incrementing integer `id`.

```sql
id INTEGER PRIMARY KEY AUTOINCREMENT
```

**`FOREIGN KEY`** — links a column in one table to the primary key of another, enforcing **referential integrity**: you cannot insert a row that references a non-existent parent row, and you cannot delete a parent row that child rows depend on.

```sql
CREATE TABLE orders (
    id      INTEGER PRIMARY KEY AUTOINCREMENT,
    user_id INTEGER NOT NULL,
    amount  REAL    NOT NULL,
    FOREIGN KEY (user_id) REFERENCES users(id)
);
```

With this constraint, `INSERT INTO orders (user_id, amount) VALUES (999, 50.00)` fails if there is no user with `id = 999`. SQLite requires `PRAGMA foreign_keys = ON;` to enforce foreign keys — they are off by default for backward compatibility.

**`CHECK`** — enforces an arbitrary Boolean condition:

```sql
age     INTEGER CHECK(age >= 0 AND age < 150),
status  TEXT    CHECK(status IN ('active', 'inactive', 'banned'))
```

**`DEFAULT`** — provides a value when none is given:

```sql
created_at TEXT DEFAULT CURRENT_TIMESTAMP,
is_active  INTEGER DEFAULT 1
```

### Indexes `[HIRE]`

An **index** is a separate data structure (typically a **B-tree**) that the database maintains alongside a table to speed up queries on specific columns.

Without an index, `SELECT * FROM users WHERE email = 'x@example.com'` scans every row — O(n). With an index on `email`, the database walks the B-tree to find the matching rows — O(log n). For a table with 10 million rows, that is the difference between 10 million comparisons and 23.

```sql
-- create an index on a single column
CREATE INDEX idx_users_email ON users(email);

-- create a unique index (also enforces uniqueness like a UNIQUE constraint)
CREATE UNIQUE INDEX idx_users_email ON users(email);

-- composite index — useful when queries filter on both columns together
CREATE INDEX idx_orders_user_date ON orders(user_id, created_at);

-- remove an index
DROP INDEX idx_users_email;
```

**The tradeoff — indexes are not free:**

- Every `INSERT`, `UPDATE`, and `DELETE` that touches an indexed column must also update the index — adding write overhead
- Each index uses additional disk space (roughly proportional to the column's data size times the number of rows)
- Too many indexes slow down write-heavy tables; too few slow down read-heavy queries

**When to add an index:**

- Columns that appear in `WHERE` clauses frequently (`email`, `username`, `status`)
- Columns used in `JOIN` conditions (foreign keys should almost always be indexed)
- Columns used in `ORDER BY` when the table is large
- Never index columns that are rarely queried, have very few distinct values (e.g. a boolean), or are on small tables where a full scan is fast enough

**`EXPLAIN QUERY PLAN`** — shows whether SQLite is using an index or doing a full table scan:

```sql
EXPLAIN QUERY PLAN
SELECT * FROM users WHERE email = 'x@example.com';

-- without index: "SCAN TABLE users" — O(n)
-- with index:    "SEARCH TABLE users USING INDEX idx_users_email" — O(log n)
```

---

## JOINs `[HIRE]` `[CORE]`

A **JOIN** combines rows from two or more tables based on a related column. JOINs are the feature that makes relational databases relational — they let you store data in normalised tables and query it back together.

### Schema for Examples

```sql
CREATE TABLE directors (
    id   INTEGER PRIMARY KEY AUTOINCREMENT,
    name TEXT    NOT NULL
);

CREATE TABLE movies (
    id          INTEGER PRIMARY KEY AUTOINCREMENT,
    title       TEXT    NOT NULL,
    year        INTEGER NOT NULL,
    director_id INTEGER NOT NULL,
    FOREIGN KEY (director_id) REFERENCES directors(id)
);

CREATE TABLE stars (
    movie_id INTEGER REFERENCES movies(id),
    person   TEXT    NOT NULL
);
```

```
directors:              movies:
┌──┬─────────────┐     ┌──┬───────────────┬──────┬─────────────┐
│id│ name        │     │id│ title         │ year │ director_id │
├──┼─────────────┤     ├──┼───────────────┼──────┼─────────────┤
│ 1│ Nolan       │     │ 1│ Inception     │ 2010 │      1      │
│ 2│ Villeneuve  │     │ 2│ Dune          │ 2021 │      2      │
│ 3│ Scorsese    │     │ 3│ Interstellar  │ 2014 │      1      │
└──┴─────────────┘     │ 4│ Blade Runner 2│ 2017 │      2      │
                       └──┴───────────────┴──────┴─────────────┘
```

### INNER JOIN

`INNER JOIN` returns only rows where a match exists in **both** tables. Non-matching rows are excluded entirely.

```sql
SELECT movies.title, directors.name AS director
FROM movies
INNER JOIN directors ON movies.director_id = directors.id;
```

Result:

```
title            | director
─────────────────┼────────────
Inception        | Nolan
Dune             | Villeneuve
Interstellar     | Nolan
Blade Runner 2   | Villeneuve
```

Every movie has a director (enforced by `NOT NULL` and `FOREIGN KEY`), so all 4 movies appear. If a movie had `director_id = 99` with no matching director row, `INNER JOIN` would exclude that movie entirely.

`JOIN` without a qualifier means `INNER JOIN` — the two are identical.

### LEFT JOIN

`LEFT JOIN` returns **all rows from the left table** and the matching rows from the right table. When there is no match in the right table, the right table's columns appear as `NULL`.

```sql
SELECT directors.name, movies.title
FROM directors
LEFT JOIN movies ON directors.id = movies.director_id;
```

If Scorsese has no movies in the table:

```
name        | title
────────────┼───────────────
Nolan       | Inception
Nolan       | Interstellar
Villeneuve  | Dune
Villeneuve  | Blade Runner 2
Scorsese    | NULL            ← Scorsese appears, but title is NULL
```

Use `LEFT JOIN` when you want all rows from the left table even if no match exists on the right — e.g. "show all users, and their order count (zero if they have no orders)."

### Multiple JOINs

You can chain multiple JOINs:

```sql
SELECT movies.title, directors.name AS director, stars.person AS star
FROM movies
JOIN directors ON movies.director_id = directors.id
JOIN stars ON stars.movie_id = movies.id
WHERE movies.year > 2010
ORDER BY movies.year DESC;
```

### Subqueries

A **subquery** is a SELECT inside another SELECT. The inner query runs first; its result is used by the outer query:

```sql
-- find all movies directed by Nolan (without knowing his id)
SELECT title FROM movies
WHERE director_id = (
    SELECT id FROM directors WHERE name = 'Nolan'
);

-- find directors who have made more than one movie
SELECT name FROM directors
WHERE id IN (
    SELECT director_id FROM movies
    GROUP BY director_id
    HAVING COUNT(*) > 1
);
```

---

## Transactions `[HIRE]` `[CORE]`

A **transaction** is a group of SQL statements that are treated as a single atomic unit — either **all** succeed or **none** do. If any statement in the transaction fails, the entire transaction is rolled back as if it never happened.

### The Bank Transfer Problem

Without transactions, a bank transfer requires two operations:

```sql
UPDATE accounts SET balance = balance - 500 WHERE id = 1;   -- debit Alice
UPDATE accounts SET balance = balance + 500 WHERE id = 2;   -- credit Bob
```

If the server crashes, power cuts out, or a disk error occurs between these two statements:

- Alice is debited — her balance decreased
- Bob is never credited — the money vanished

This is data corruption. Transactions prevent it:

```sql
BEGIN TRANSACTION;

UPDATE accounts SET balance = balance - 500 WHERE id = 1;
UPDATE accounts SET balance = balance + 500 WHERE id = 2;

COMMIT;   -- only if both succeeded; both changes become permanent together
```

If anything goes wrong between `BEGIN` and `COMMIT`:

```sql
BEGIN TRANSACTION;

UPDATE accounts SET balance = balance - 500 WHERE id = 1;
-- error occurs here

ROLLBACK;   -- undoes the debit; database returns to its pre-transaction state
```

### ACID Properties `[HIRE]`

Transactions guarantee four properties, known by the acronym **ACID**:

- **Atomicity** — all statements in the transaction succeed, or none do; no partial results
- **Consistency** — the transaction takes the database from one valid state to another; all constraints remain satisfied
- **Isolation** — concurrent transactions do not interfere with each other; each sees a consistent snapshot
- **Durability** — once a transaction is committed, it persists even through power failure, crashes, or restarts (written to disk before the COMMIT returns)

ACID guarantees are what distinguish a database from a flat file. They are why you trust your bank balance to a database rather than a spreadsheet.

### SQLite Transaction Syntax

```python
import sqlite3

conn = sqlite3.connect("bank.db")

try:
    conn.execute("BEGIN TRANSACTION")
    conn.execute("UPDATE accounts SET balance = balance - 500 WHERE id = 1")
    conn.execute("UPDATE accounts SET balance = balance + 500 WHERE id = 2")
    conn.execute("COMMIT")
except Exception as e:
    conn.execute("ROLLBACK")
    print(f"Transaction failed: {e}")
finally:
    conn.close()
```

Python's `sqlite3` module also supports the context manager pattern which handles `BEGIN`/`COMMIT`/`ROLLBACK` automatically:

```python
with sqlite3.connect("bank.db") as conn:
    conn.execute("UPDATE accounts SET balance = balance - 500 WHERE id = 1")
    conn.execute("UPDATE accounts SET balance = balance + 500 WHERE id = 2")
# COMMIT happens automatically on successful exit
# ROLLBACK happens automatically if an exception is raised
```

---

## Security `[HIRE]`

### Race Conditions

A **race condition** occurs when two concurrent transactions read and write the same data in an interleaved order that produces an incorrect result — even if each transaction is individually correct.

Classic example — two users simultaneously booking the last seat on a flight:

```
Transaction A:               Transaction B:
SELECT available_seats       SELECT available_seats
→ 1 seat available           → 1 seat available
                             INSERT INTO bookings ...   ← books the seat
                             UPDATE seats SET available = 0
INSERT INTO bookings ...     ← also books the "same" seat
UPDATE seats SET available = -1   ← now -1 seats
```

Both transactions read "1 seat available" before either wrote its booking. Result: the seat is double-booked and the count goes negative.

Transactions with proper **isolation levels** prevent this. The `SERIALIZABLE` isolation level (the strongest) ensures transactions execute as if they ran sequentially, never interleaved. The seat problem is solved by locking the row for update:

```sql
BEGIN TRANSACTION;

SELECT available_seats FROM flights WHERE id = 1;
-- if > 0:
INSERT INTO bookings (flight_id, user_id) VALUES (1, 42);
UPDATE flights SET available_seats = available_seats - 1 WHERE id = 1;

COMMIT;
```

With serialisable isolation, if Transaction B commits first, Transaction A's `SELECT` after `BEGIN` will see the updated (now-zero) seat count and should not book.

### SQL Injection `[HIRE]`

**SQL injection** is the most common and most dangerous web application vulnerability. It occurs when user-supplied input is concatenated directly into a SQL query — making the input **executable SQL code** rather than inert data.

**The attack:**

```python
# DANGEROUS: string concatenation
username = request.form.get("username")   # user types: ' OR '1'='1
query = "SELECT * FROM users WHERE username = '" + username + "'"

# the assembled query:
# SELECT * FROM users WHERE username = '' OR '1'='1'
# '1'='1' is always true → returns ALL users
```

A cleverly constructed input can:

- Bypass authentication (`' OR '1'='1`)
- Extract the entire database (`'; SELECT * FROM users; --`)
- Destroy data (`'; DROP TABLE users; --`)
- Read files from the server's filesystem (in some database engines)

The canonical example — "Bobby Tables":

```
Student name: Robert'); DROP TABLE Students; --

Query becomes:
INSERT INTO Students (name) VALUES ('Robert'); DROP TABLE Students; --')

The Students table is deleted.
```

(This is the [xkcd 327](https://xkcd.com/327/) comic, which is famous enough that interviewers reference it by name.)

**The fix — parameterised queries (prepared statements):**

```python
import sqlite3

conn = sqlite3.connect("users.db")

# DANGEROUS: concatenation
username = input("Username: ")
conn.execute(f"SELECT * FROM users WHERE username = '{username}'")

# SAFE: parameterised query
username = input("Username: ")
conn.execute("SELECT * FROM users WHERE username = ?", (username,))
```

The `?` placeholder is not string substitution — the database receives the query template and the parameter value **separately**. The database engine parses the SQL structure first (with `?` as a literal placeholder), then substitutes the value safely, guaranteed to be treated as data and never as SQL syntax.

**Named placeholders** (clearer for queries with many parameters):

```python
conn.execute(
    "INSERT INTO users (name, age, email) VALUES (:name, :age, :email)",
    {"name": "Mohamed", "age": 22, "email": "m@example.com"}
)
```

**The rule:** never concatenate user input into a SQL query. Always use parameterised queries. No exceptions. Not even for "safe" inputs like integers — the habit of always parameterising is the defence.

### Using SQLite with Python

```python
import sqlite3

conn = sqlite3.connect("school.db")   # open (or create) the database file
db   = conn.cursor()                  # cursor executes queries

# CREATE
db.execute("""
    CREATE TABLE IF NOT EXISTS students (
        id    INTEGER PRIMARY KEY AUTOINCREMENT,
        name  TEXT    NOT NULL,
        grade INTEGER NOT NULL
    )
""")

# INSERT with parameterised query
db.execute("INSERT INTO students (name, grade) VALUES (?, ?)", ("Mohamed", 10))
conn.commit()   # write changes to disk; required after INSERT, UPDATE, DELETE

# SELECT — fetchall returns list of tuples
rows = db.execute("SELECT * FROM students WHERE grade >= ?", (9,)).fetchall()
for row in rows:
    print(row)   # (1, 'Mohamed', 10)

# SELECT — fetchone returns one tuple or None
row = db.execute("SELECT * FROM students WHERE id = ?", (1,)).fetchone()

# Row factory — access columns by name instead of index
conn.row_factory = sqlite3.Row
db = conn.cursor()
row = db.execute("SELECT * FROM students WHERE id = ?", (1,)).fetchone()
print(row["name"])    # "Mohamed" — column name access
print(row["grade"])   # 10

conn.close()
```

`conn.commit()` is required after any write operation (`INSERT`, `UPDATE`, `DELETE`). Without it, changes are in memory but not written to the `.db` file — they will be lost when the connection closes. `SELECT` queries do not need `commit`.

---

## Data Modelling `[HIRE]`

Good SQL is not just knowing the syntax — it is designing tables that accurately represent the domain and avoid redundancy.

### Normalisation — Avoiding Redundancy

**Redundancy** means storing the same fact in multiple places. If you store a director's name on every movie row, updating the director's name requires updating potentially thousands of rows — and missing one produces inconsistency.

```sql
-- BAD: director name duplicated on every movie row
CREATE TABLE movies (
    id            INTEGER PRIMARY KEY,
    title         TEXT,
    director_name TEXT       -- "Nolan" stored on every Nolan movie
);

-- GOOD: director stored once; movies reference it by id
CREATE TABLE directors (
    id   INTEGER PRIMARY KEY,
    name TEXT NOT NULL
);

CREATE TABLE movies (
    id          INTEGER PRIMARY KEY,
    title       TEXT NOT NULL,
    director_id INTEGER REFERENCES directors(id)
);
```

The normalised design stores each fact once. Updating a director's name requires one `UPDATE directors SET name = ... WHERE id = 1` — one row, one place.

### Many-to-Many Relationships

One director → many movies is a **one-to-many** relationship — handled with a foreign key on the "many" side.

Many movies → many stars is a **many-to-many** relationship — one movie has multiple stars; one actor stars in multiple movies. This requires a **junction table** (also called a join table or associative table):

```sql
CREATE TABLE movies  (id INTEGER PRIMARY KEY, title TEXT);
CREATE TABLE people  (id INTEGER PRIMARY KEY, name  TEXT);

CREATE TABLE stars (
    movie_id  INTEGER REFERENCES movies(id),
    person_id INTEGER REFERENCES people(id),
    PRIMARY KEY (movie_id, person_id)   -- composite primary key
);
```

To find all movies starring a given actor:

```sql
SELECT movies.title
FROM movies
JOIN stars  ON stars.movie_id  = movies.id
JOIN people ON stars.person_id = people.id
WHERE people.name = 'Timothée Chalamet';
```

The junction table's composite primary key (`movie_id, person_id`) prevents the same actor from being listed twice for the same movie.

---

## Key Takeaways

- A **relational database** stores data in tables; **relationships** between tables are represented by matching values (primary key → foreign key)
- **SQLite** is a single-file database with no server; `PRAGMA foreign_keys = ON` is required to enforce foreign key constraints
- Store money as `INTEGER` cents, never as `REAL` — floating-point imprecision corrupts financial data
- The four CRUD operations: `SELECT` (read), `INSERT` (create), `UPDATE` (modify), `DELETE` (remove); always include `WHERE` on UPDATE and DELETE unless you mean to affect every row
- `GROUP BY` with aggregate functions (`COUNT`, `SUM`, `AVG`) summarises data per group; `HAVING` filters groups the way `WHERE` filters rows
- **Constraints** (`NOT NULL`, `UNIQUE`, `PRIMARY KEY`, `FOREIGN KEY`, `CHECK`) enforce data integrity at the database level — they hold regardless of what application code does
- An **index** is a B-tree on a column; turns `WHERE` column lookups from O(n) to O(log n); adds write overhead and storage cost — index columns you query frequently, not everything
- `INNER JOIN` returns rows with matches in both tables; `LEFT JOIN` returns all rows from the left table plus matches (or `NULL`) from the right
- A **transaction** is atomic: either all statements commit together or none do; `BEGIN` → statements → `COMMIT` (or `ROLLBACK`); ACID guarantees correctness under concurrent access and failure
- **SQL injection** is prevented exclusively by **parameterised queries** — never concatenate user input into SQL strings; use `?` placeholders and let the database handle the separation of code and data
- **Normalise** data: store each fact once in its own table; use foreign keys to relate tables; many-to-many relationships require a junction table