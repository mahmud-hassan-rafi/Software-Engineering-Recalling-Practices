# PostgreSQL vs MongoDB — Command Cheat Sheet

> MongoDB jani, PostgreSQL ekhon shikchi. Ei file e duita side by side ache.
> Convention: `collection` = `table`, `document` = `row`, `field` = `column`.

---

## Stage 0 — Shell & Setup

| Kaj                     | MongoDB (mongosh)                     | PostgreSQL (psql)                       |
| ----------------------- | ------------------------------------- | --------------------------------------- |
| Connect                 | `mongosh "mongodb://localhost:27017"` | `psql -U postgres -h localhost -d mydb` |
| Show databases          | `show dbs`                            | `\l`                                    |
| Use / switch DB         | `use mydb`                            | `\c mydb`                               |
| Show collections/tables | `show collections`                    | `\dt`                                   |
| Describe table          | `db.users.findOne()`                  | `\d users`                              |
| Create database         | `use mydb` (lazy create)              | `CREATE DATABASE mydb;`                 |
| Drop database           | `db.dropDatabase()`                   | `DROP DATABASE mydb;`                   |
| Create collection/table | `db.createCollection("users")`        | `CREATE TABLE users (...);`             |
| Drop collection/table   | `db.users.drop()`                     | `DROP TABLE users;`                     |
| Rename                  | `db.users.renameCollection("people")` | `ALTER TABLE users RENAME TO people;`   |
| Current DB              | `db`                                  | `SELECT current_database();`            |
| Quit                    | `exit`                                | `\q`                                    |

### Useful psql meta-commands

```
\?            -- help for backslash commands
\h CREATE     -- SQL help
\l            -- list databases
\c dbname     -- connect to db
\dt           -- list tables
\dt+          -- list tables with size
\d table      -- describe table
\d+ table     -- describe with details
\di           -- list indexes
\dv           -- list views
\df           -- list functions
\dn           -- list schemas
\du           -- list roles/users
\x            -- toggle expanded output
\timing       -- show query time
\i file.sql   -- run SQL file
\copy         -- client-side copy
\e            -- open editor
\q            -- quit
```

---

## Stage 1 — Basic Queries

### Create (Insert)

```js
// MongoDB
db.users.insertOne({ name: "Rafi", age: 28 });
db.users.insertMany([{ name: "A" }, { name: "B" }]);
```

```sql
-- PostgreSQL
INSERT INTO users (name, age) VALUES ('Rafi', 28);
INSERT INTO users (name, age) VALUES ('A', 20), ('B', 22);
INSERT INTO users (name) VALUES ('X') RETURNING *;      -- inserted row ferot dey
INSERT INTO users (id, name) VALUES (1, 'A')
  ON CONFLICT (id) DO NOTHING;                          -- duplicate skip
INSERT INTO users (id, name) VALUES (1, 'A')
  ON CONFLICT (id) DO UPDATE SET name = EXCLUDED.name;  -- upsert
```

### Read (find / SELECT)

```js
db.users.find();
db.users.find({ age: 28 });
db.users.findOne({ name: "Rafi" });
db.users.find({}, { name: 1, _id: 0 }); // projection
```

```sql
SELECT * FROM users;
SELECT * FROM users WHERE age = 28;
SELECT * FROM users WHERE name = 'Rafi' LIMIT 1;
SELECT name FROM users;
```

### Update

```js
db.users.updateOne({ name: "Rafi" }, { $set: { age: 29 } });
db.users.updateMany({ age: { $lt: 18 } }, { $set: { minor: true } });
db.users.replaceOne({ _id: 1 }, { name: "New" });
db.users.updateOne({ _id: 1 }, { $inc: { age: 1 } });
db.users.updateOne({ _id: 1 }, { $unset: { temp: "" } });
db.users.updateOne({ _id: 1 }, { $rename: { old: "new" } });
db.users.updateOne({ name: "X" }, { $set: { age: 5 } }, { upsert: true });
db.users.findOneAndUpdate(
  { _id: 1 },
  { $set: { a: 1 } },
  { returnDocument: "after" },
);
```

```sql
UPDATE users SET age = 29 WHERE name = 'Rafi';
UPDATE users SET minor = true WHERE age < 18;
UPDATE users SET age = age + 1 WHERE id = 1;
UPDATE users SET temp = NULL WHERE id = 1;
ALTER TABLE users RENAME COLUMN old TO new;
UPDATE users SET age = 29 WHERE id = 1 RETURNING *;
```

### Delete

```js
db.users.deleteOne({ _id: 1 });
db.users.deleteMany({ age: { $lt: 18 } });
db.users.deleteMany({}); // shob delete
db.users.findOneAndDelete({ _id: 1 });
```

```sql
DELETE FROM users WHERE id = 1;
DELETE FROM users WHERE age < 18;
DELETE FROM users;                       -- shob row delete
TRUNCATE TABLE users;                    -- fast, shob row delete
TRUNCATE TABLE users RESTART IDENTITY CASCADE;
DELETE FROM users WHERE id = 1 RETURNING *;
```

### Comparison & Logical Operators

| MongoDB          | PostgreSQL             | Example (PG)                  |
| ---------------- | ---------------------- | ----------------------------- |
| `$eq`            | `=`                    | `age = 20`                    |
| `$ne`            | `!=` / `<>`            | `age <> 20`                   |
| `$gt` / `$gte`   | `>` / `>=`             | `age >= 18`                   |
| `$lt` / `$lte`   | `<` / `<=`             | `age < 60`                    |
| `$in`            | `IN`                   | `city IN ('Dhaka','Cumilla')` |
| `$nin`           | `NOT IN`               | `city NOT IN ('X')`           |
| `$and`           | `AND`                  | `a = 1 AND b = 2`             |
| `$or`            | `OR`                   | `a = 1 OR b = 2`              |
| `$not`           | `NOT`                  | `NOT (a = 1)`                 |
| `$nor`           | `NOT (a OR b)`         | `NOT (a = 1 OR b = 2)`        |
| `$exists: true`  | `IS NOT NULL`          | `email IS NOT NULL`           |
| `$exists: false` | `IS NULL`              | `email IS NULL`               |
| `$regex`         | `LIKE` / `ILIKE` / `~` | `name ILIKE 'raf%'`           |
| `$expr`          | normal expression      | `a > b`                       |
| `$type`          | `pg_typeof()`          | `pg_typeof(col)`              |
| range            | `BETWEEN`              | `age BETWEEN 18 AND 30`       |
| `$mod`           | `%`                    | `age % 2 = 0`                 |

> **Note:** Mongo te missing field and `null` alada. PostgreSQL e shudhu `NULL` ache, ar `NULL = NULL` hoy NULL (true na!). Always `IS NULL` use koro.

### Array & Nested query

```js
db.users.find({ tags: "js" }); // array contains
db.users.find({ tags: { $all: ["js", "ts"] } });
db.users.find({ tags: { $size: 3 } });
db.users.find({ scores: { $elemMatch: { $gt: 80 } } });
db.users.find({ "address.city": "Dhaka" }); // nested
```

```sql
-- Postgres native array column: tags TEXT[]
SELECT * FROM users WHERE 'js' = ANY(tags);
SELECT * FROM users WHERE tags @> ARRAY['js','ts'];     -- contains all
SELECT * FROM users WHERE array_length(tags, 1) = 3;
-- JSONB nested
SELECT * FROM users WHERE address->>'city' = 'Dhaka';
SELECT * FROM users WHERE data @> '{"city":"Dhaka"}';
```

### Count

```js
db.users.countDocuments({ age: 20 });
db.users.estimatedDocumentCount();
```

```sql
SELECT COUNT(*) FROM users WHERE age = 20;
```

---

## Stage 2 — Sorting, Pagination & Distinct

| MongoDB                  | PostgreSQL                                                        |
| ------------------------ | ----------------------------------------------------------------- |
| `.sort({ age: 1 })`      | `ORDER BY age ASC`                                                |
| `.sort({ age: -1 })`     | `ORDER BY age DESC`                                               |
| `.sort({ a: 1, b: -1 })` | `ORDER BY a ASC, b DESC`                                          |
| `.limit(10)`             | `LIMIT 10`                                                        |
| `.skip(20)`              | `OFFSET 20`                                                       |
| `.distinct("city")`      | `SELECT DISTINCT city FROM users;`                                |
| —                        | `SELECT DISTINCT ON (city) * FROM users ORDER BY city, age DESC;` |

```js
db.users.find().sort({ age: -1 }).skip(20).limit(10);
db.users.distinct("city");
```

```sql
SELECT * FROM users ORDER BY age DESC LIMIT 10 OFFSET 20;
SELECT DISTINCT city FROM users;
SELECT * FROM users ORDER BY name NULLS LAST;
```

### Keyset pagination (OFFSET er better alternative)

```sql
SELECT * FROM users WHERE id > 100 ORDER BY id LIMIT 10;
```

---

## Stage 3 — Aggregation Pipeline

| MongoDB Stage         | PostgreSQL                                        | Notes                               |
| --------------------- | ------------------------------------------------- | ----------------------------------- |
| `$match`              | `WHERE` / `HAVING`                                | group er age = WHERE, pore = HAVING |
| `$project`            | `SELECT`                                          |                                     |
| `$set` / `$addFields` | `SELECT *, expr AS x`                             |                                     |
| `$unset`              | omit columns in SELECT                            |                                     |
| `$sort`               | `ORDER BY`                                        |                                     |
| `$skip`               | `OFFSET`                                          |                                     |
| `$limit`              | `LIMIT`                                           |                                     |
| `$group`              | `GROUP BY`                                        |                                     |
| `$unwind`             | `UNNEST()` / `jsonb_array_elements()` / `LATERAL` |                                     |
| `$lookup`             | `JOIN`                                            |                                     |
| `$count`              | `COUNT(*)`                                        |                                     |
| `$facet`              | multiple subqueries / CTEs                        |                                     |
| `$bucket`             | `CASE WHEN` / `WIDTH_BUCKET()`                    |                                     |
| `$bucketAuto`         | `NTILE()`                                         |                                     |
| `$replaceRoot`        | `SELECT (expr).*` / `jsonb_build_object()`        |                                     |
| `$out` / `$merge`     | `CREATE TABLE AS` / `INSERT ... SELECT` / `MERGE` |                                     |
| `$sample`             | `ORDER BY random() LIMIT n` / `TABLESAMPLE`       |                                     |
| `$sortByCount`        | `GROUP BY ... ORDER BY COUNT(*) DESC`             |                                     |
| `$graphLookup`        | `WITH RECURSIVE`                                  |                                     |
| `$unionWith`          | `UNION ALL`                                       |                                     |
| `$redact`             | `WHERE` + row-level security                      |                                     |

### Full example

```js
db.orders.aggregate([
  { $match: { status: "paid" } },
  { $group: { _id: "$userId", total: { $sum: "$amount" }, cnt: { $sum: 1 } } },
  { $match: { total: { $gt: 1000 } } },
  { $sort: { total: -1 } },
  { $limit: 5 },
]);
```

```sql
SELECT user_id, SUM(amount) AS total, COUNT(*) AS cnt
FROM orders
WHERE status = 'paid'
GROUP BY user_id
HAVING SUM(amount) > 1000
ORDER BY total DESC
LIMIT 5;
```

### $unwind

```js
{
  $unwind: "$tags";
}
```

```sql
SELECT u.id, t.tag
FROM users u, UNNEST(u.tags) AS t(tag);

-- JSONB array
SELECT u.id, elem
FROM users u, jsonb_array_elements(u.data->'items') AS elem;
```

### $bucket

```js
{ $bucket: { groupBy: "$age", boundaries: [0,18,40,100], default: "other" } }
```

```sql
SELECT CASE WHEN age < 18 THEN '0-17'
            WHEN age < 40 THEN '18-39'
            ELSE '40+' END AS bucket,
       COUNT(*)
FROM users GROUP BY bucket;
```

---

## Stage 4 — Accumulators & Aggregate Functions

| MongoDB         | PostgreSQL                                           |
| --------------- | ---------------------------------------------------- |
| `$sum`          | `SUM()`                                              |
| `$avg`          | `AVG()`                                              |
| `$min`          | `MIN()`                                              |
| `$max`          | `MAX()`                                              |
| `$first`        | `(ARRAY_AGG(x ORDER BY y))[1]` / `FIRST_VALUE()`     |
| `$last`         | `(ARRAY_AGG(x ORDER BY y DESC))[1]` / `LAST_VALUE()` |
| `$push`         | `ARRAY_AGG()`                                        |
| `$addToSet`     | `ARRAY_AGG(DISTINCT x)`                              |
| `$count`        | `COUNT()`                                            |
| `$stdDevPop`    | `STDDEV_POP()`                                       |
| `$stdDevSamp`   | `STDDEV_SAMP()`                                      |
| `$mergeObjects` | `jsonb_object_agg()` / `\|\|`                        |
| `$accumulator`  | custom aggregate (`CREATE AGGREGATE`)                |

### Extra PG aggregates

```sql
STRING_AGG(name, ', ')              -- join strings
BOOL_AND(col) / BOOL_OR(col)
JSON_AGG(row) / JSONB_AGG(row)
JSONB_OBJECT_AGG(k, v)
PERCENTILE_CONT(0.5) WITHIN GROUP (ORDER BY x)   -- median
MODE() WITHIN GROUP (ORDER BY x)
VARIANCE(), CORR(a,b)
COUNT(*) FILTER (WHERE status = 'paid')          -- conditional aggregate
```

### Common functions

| Category           | MongoDB                 | PostgreSQL                           |
| ------------------ | ----------------------- | ------------------------------------ |
| String concat      | `$concat`               | `\|\|` / `CONCAT()`                  |
| Upper/Lower        | `$toUpper`, `$toLower`  | `UPPER()`, `LOWER()`                 |
| Substring          | `$substr`               | `SUBSTRING()`                        |
| Length             | `$strLen`               | `LENGTH()`                           |
| Trim               | `$trim`                 | `TRIM()`                             |
| Replace            | `$replaceAll`           | `REPLACE()`                          |
| Split              | `$split`                | `STRING_TO_ARRAY()` / `SPLIT_PART()` |
| Round              | `$round`                | `ROUND()`                            |
| Abs / Ceil / Floor | `$abs` `$ceil` `$floor` | `ABS()` `CEIL()` `FLOOR()`           |
| Conditional        | `$cond` / `$switch`     | `CASE WHEN`                          |
| Null default       | `$ifNull`               | `COALESCE()`                         |
| Date parts         | `$year`, `$month`       | `EXTRACT(YEAR FROM d)`               |
| Date format        | `$dateToString`         | `TO_CHAR(d, 'YYYY-MM-DD')`           |
| Date add           | `$dateAdd`              | `d + INTERVAL '1 day'`               |
| Now                | `$$NOW`                 | `NOW()` / `CURRENT_TIMESTAMP`        |
| Type cast          | `$toInt`, `$toString`   | `CAST(x AS INT)` / `x::int`          |
| Array size         | `$size`                 | `ARRAY_LENGTH(arr, 1)`               |

---

## Stage 5 — Joins & Relationships

```js
// MongoDB $lookup (LEFT OUTER JOIN)
db.orders.aggregate([
  {
    $lookup: {
      from: "users",
      localField: "userId",
      foreignField: "_id",
      as: "user",
    },
  },
  { $unwind: "$user" },
]);
```

```sql
-- INNER JOIN: dui table e match thakle
SELECT o.id, u.name FROM orders o INNER JOIN users u ON u.id = o.user_id;

-- LEFT JOIN: left er shob + right er match
SELECT u.name, o.id FROM users u LEFT JOIN orders o ON o.user_id = u.id;

-- RIGHT JOIN
SELECT u.name, o.id FROM users u RIGHT JOIN orders o ON o.user_id = u.id;

-- FULL OUTER JOIN
SELECT * FROM a FULL OUTER JOIN b ON a.id = b.a_id;

-- CROSS JOIN: cartesian product
SELECT * FROM a CROSS JOIN b;

-- SELF JOIN (employee -> manager)
SELECT e.name, m.name AS manager
FROM employees e LEFT JOIN employees m ON e.manager_id = m.id;

-- USING / NATURAL
SELECT * FROM a JOIN b USING (id);

-- Anti join (match nai emon row)
SELECT u.* FROM users u LEFT JOIN orders o ON o.user_id = u.id WHERE o.id IS NULL;
```

### Relationships

| Type         | MongoDB               | PostgreSQL            |
| ------------ | --------------------- | --------------------- |
| One-to-One   | embed / same \_id ref | FK + `UNIQUE`         |
| One-to-Many  | embed array / ref     | FK on "many" side     |
| Many-to-Many | array of refs         | junction (join) table |

```sql
CREATE TABLE users (id SERIAL PRIMARY KEY, name TEXT NOT NULL);
CREATE TABLE courses (id SERIAL PRIMARY KEY, title TEXT NOT NULL);

-- Many-to-many junction table
CREATE TABLE enrollments (
  user_id   INT REFERENCES users(id)   ON DELETE CASCADE,
  course_id INT REFERENCES courses(id) ON DELETE CASCADE,
  enrolled_at TIMESTAMPTZ DEFAULT NOW(),
  PRIMARY KEY (user_id, course_id)
);
```

### Foreign key actions

```
ON DELETE CASCADE | SET NULL | SET DEFAULT | RESTRICT | NO ACTION
ON UPDATE CASCADE | ...
```

---

## Stage 6 — Advanced SQL

### Subqueries

```sql
SELECT * FROM users WHERE id IN (SELECT user_id FROM orders);          -- WHERE subquery
SELECT name, (SELECT COUNT(*) FROM orders o WHERE o.user_id = u.id) FROM users u;  -- scalar
SELECT * FROM (SELECT user_id, SUM(amount) s FROM orders GROUP BY user_id) t WHERE s > 100; -- FROM subquery
SELECT * FROM users WHERE age > ALL (SELECT age FROM admins);
SELECT * FROM users WHERE age > ANY (SELECT age FROM admins);
```

### EXISTS

```sql
SELECT * FROM users u WHERE EXISTS (SELECT 1 FROM orders o WHERE o.user_id = u.id);
SELECT * FROM users u WHERE NOT EXISTS (SELECT 1 FROM orders o WHERE o.user_id = u.id);
```

### CTE (WITH)

```sql
WITH paid AS (
  SELECT user_id, SUM(amount) total FROM orders WHERE status='paid' GROUP BY user_id
)
SELECT u.name, p.total FROM users u JOIN paid p ON p.user_id = u.id;
```

### Recursive CTE (tree / hierarchy, MongoDB `$graphLookup`)

```sql
WITH RECURSIVE tree AS (
  SELECT id, name, manager_id, 1 AS level FROM employees WHERE manager_id IS NULL
  UNION ALL
  SELECT e.id, e.name, e.manager_id, t.level + 1
  FROM employees e JOIN tree t ON e.manager_id = t.id
)
SELECT * FROM tree;
```

### Window Functions

```sql
SELECT name, dept, salary,
  ROW_NUMBER() OVER (PARTITION BY dept ORDER BY salary DESC) AS rn,
  RANK()       OVER (PARTITION BY dept ORDER BY salary DESC) AS rnk,
  DENSE_RANK() OVER (PARTITION BY dept ORDER BY salary DESC) AS drnk,
  NTILE(4)     OVER (ORDER BY salary) AS quartile,
  LAG(salary)  OVER (PARTITION BY dept ORDER BY id) AS prev_salary,
  LEAD(salary) OVER (PARTITION BY dept ORDER BY id) AS next_salary,
  FIRST_VALUE(salary) OVER (PARTITION BY dept ORDER BY salary DESC) AS top,
  SUM(salary)  OVER (PARTITION BY dept) AS dept_total,
  SUM(salary)  OVER (ORDER BY id ROWS BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW) AS running_total,
  AVG(salary)  OVER (ORDER BY id ROWS BETWEEN 2 PRECEDING AND CURRENT ROW) AS moving_avg,
  PERCENT_RANK() OVER (ORDER BY salary), CUME_DIST() OVER (ORDER BY salary)
FROM employees;

-- Named window
SELECT SUM(x) OVER w FROM t WINDOW w AS (PARTITION BY dept);
```

### CASE WHEN

```sql
SELECT name,
  CASE WHEN age < 18 THEN 'minor'
       WHEN age < 60 THEN 'adult'
       ELSE 'senior' END AS group_name
FROM users;
```

### Set operations

```sql
SELECT id FROM a UNION     SELECT id FROM b;   -- duplicate remove
SELECT id FROM a UNION ALL SELECT id FROM b;   -- duplicate rakhe
SELECT id FROM a INTERSECT SELECT id FROM b;
SELECT id FROM a EXCEPT    SELECT id FROM b;
```

### LATERAL JOIN (har row er jonno subquery, "for each")

```sql
SELECT u.name, o.*
FROM users u
CROSS JOIN LATERAL (
  SELECT * FROM orders WHERE user_id = u.id ORDER BY created_at DESC LIMIT 3
) o;
```

### Views

```sql
CREATE VIEW active_users AS SELECT * FROM users WHERE active;
CREATE OR REPLACE VIEW ...;
CREATE MATERIALIZED VIEW sales_summary AS SELECT ...;
REFRESH MATERIALIZED VIEW [CONCURRENTLY] sales_summary;
DROP VIEW active_users;
```

### Functions, Procedures, Triggers

```sql
CREATE FUNCTION add(a INT, b INT) RETURNS INT AS $$
  SELECT a + b;
$$ LANGUAGE SQL;

CREATE FUNCTION set_updated_at() RETURNS TRIGGER AS $$
BEGIN
  NEW.updated_at = NOW();
  RETURN NEW;
END; $$ LANGUAGE plpgsql;

CREATE TRIGGER trg_users_updated
BEFORE UPDATE ON users
FOR EACH ROW EXECUTE FUNCTION set_updated_at();

CREATE PROCEDURE do_something() LANGUAGE plpgsql AS $$ BEGIN ... END; $$;
CALL do_something();
```

---

## Stage 7 — Database Engineering

### Data Types

```
Numeric : SMALLINT, INTEGER, BIGINT, NUMERIC(p,s), REAL, DOUBLE PRECISION
Serial  : SERIAL, BIGSERIAL, GENERATED ALWAYS AS IDENTITY
Text    : TEXT, VARCHAR(n), CHAR(n)
Boolean : BOOLEAN
Date    : DATE, TIME, TIMESTAMP, TIMESTAMPTZ, INTERVAL
UUID    : UUID  (gen_random_uuid())
JSON    : JSON, JSONB
Array   : INT[], TEXT[]
Other   : BYTEA, ENUM, INET, CIDR, MONEY, TSVECTOR, POINT, RANGE types
```

### Constraints

```sql
CREATE TABLE users (
  id        BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
  email     TEXT NOT NULL UNIQUE,
  age       INT CHECK (age >= 0),
  role      TEXT DEFAULT 'user',
  team_id   INT REFERENCES teams(id) ON DELETE SET NULL,
  created_at TIMESTAMPTZ DEFAULT NOW(),
  CONSTRAINT age_limit CHECK (age < 150)
);
```

`PRIMARY KEY`, `FOREIGN KEY`, `UNIQUE`, `NOT NULL`, `CHECK`, `DEFAULT`, `EXCLUDE`

### ALTER TABLE

```sql
ALTER TABLE users ADD COLUMN phone TEXT;
ALTER TABLE users DROP COLUMN phone;
ALTER TABLE users ALTER COLUMN age TYPE BIGINT;
ALTER TABLE users ALTER COLUMN age SET NOT NULL;
ALTER TABLE users ALTER COLUMN age DROP NOT NULL;
ALTER TABLE users ALTER COLUMN age SET DEFAULT 18;
ALTER TABLE users ADD CONSTRAINT uq_email UNIQUE (email);
ALTER TABLE users DROP CONSTRAINT uq_email;
ALTER TABLE users RENAME COLUMN a TO b;
```

### Normalization

`1NF` — atomic value, no repeating group · `2NF` — partial dependency nai · `3NF` — transitive dependency nai · `BCNF` — shob determinant = candidate key

> MongoDB te embed (denormalize) common; PostgreSQL e normalize kore JOIN kora common.

### Transactions & ACID

```sql
BEGIN;
  UPDATE accounts SET balance = balance - 100 WHERE id = 1;
  UPDATE accounts SET balance = balance + 100 WHERE id = 2;
COMMIT;      -- or ROLLBACK;

SAVEPOINT sp1;
ROLLBACK TO SAVEPOINT sp1;
RELEASE SAVEPOINT sp1;
```

```js
// MongoDB
const session = client.startSession();
session.withTransaction(async () => {
  /* ops with { session } */
});
```

**ACID:** Atomicity · Consistency · Isolation · Durability

### Isolation Levels

```sql
BEGIN ISOLATION LEVEL READ COMMITTED;     -- default
BEGIN ISOLATION LEVEL REPEATABLE READ;
BEGIN ISOLATION LEVEL SERIALIZABLE;
SET TRANSACTION ISOLATION LEVEL SERIALIZABLE;
```

| Level                                           | Dirty read | Non-repeatable | Phantom    |
| ----------------------------------------------- | ---------- | -------------- | ---------- |
| Read Uncommitted (PG te Read Committed er moto) | No         | Possible       | Possible   |
| Read Committed                                  | No         | Possible       | Possible   |
| Repeatable Read                                 | No         | No             | No (in PG) |
| Serializable                                    | No         | No             | No         |

### Indexes

| MongoDB                 | PostgreSQL                         |
| ----------------------- | ---------------------------------- |
| `createIndex({ a: 1 })` | `CREATE INDEX idx ON t (a);`       |
| unique                  | `CREATE UNIQUE INDEX ...`          |
| compound                | `CREATE INDEX ON t (a, b);`        |
| text                    | `GIN` + `tsvector`                 |
| TTL                     | cron / pg_cron / partition drop    |
| partial                 | `CREATE INDEX ... WHERE cond;`     |
| 2dsphere                | `GiST` + PostGIS                   |
| hashed                  | `USING HASH`                       |
| `getIndexes()`          | `\di` / `SELECT * FROM pg_indexes` |
| `dropIndex()`           | `DROP INDEX idx;`                  |

```sql
CREATE INDEX idx_email        ON users USING BTREE (email);     -- default, =,<,>,ORDER BY
CREATE INDEX idx_hash         ON users USING HASH  (email);     -- only =
CREATE INDEX idx_tags_gin     ON posts USING GIN   (tags);      -- array, JSONB, full-text
CREATE INDEX idx_geo_gist     ON places USING GIST (location);  -- geometry, range, nearest
CREATE INDEX idx_created_brin ON logs  USING BRIN  (created_at);-- huge sorted tables
CREATE INDEX idx_partial      ON users (email) WHERE active;
CREATE INDEX idx_expr         ON users (LOWER(email));
CREATE INDEX idx_cover        ON users (email) INCLUDE (name);  -- covering
CREATE INDEX CONCURRENTLY idx ON users (age);                   -- lock charai
REINDEX INDEX idx_email;
```

### EXPLAIN / Query Optimization

```sql
EXPLAIN SELECT * FROM users WHERE id = 1;
EXPLAIN ANALYZE SELECT ...;               -- actually run kore real time dey
EXPLAIN (ANALYZE, BUFFERS, VERBOSE) SELECT ...;
VACUUM;  VACUUM ANALYZE users;  VACUUM FULL users;
ANALYZE users;                            -- stats update
```

```js
db.users.find({ age: 20 }).explain("executionStats");
```

Scan types: `Seq Scan`, `Index Scan`, `Index Only Scan`, `Bitmap Heap Scan`
Join types: `Nested Loop`, `Hash Join`, `Merge Join`

### Locks & Deadlocks

```sql
SELECT * FROM users WHERE id = 1 FOR UPDATE;
SELECT * FROM users WHERE id = 1 FOR SHARE;
SELECT * FROM jobs  WHERE done = false FOR UPDATE SKIP LOCKED LIMIT 1;  -- job queue
LOCK TABLE users IN ACCESS EXCLUSIVE MODE;
SELECT pg_advisory_lock(123);
SELECT * FROM pg_locks;
SELECT * FROM pg_stat_activity;
SELECT pg_cancel_backend(pid);  SELECT pg_terminate_backend(pid);
```

Deadlock: T1 holds A waits B, T2 holds B waits A. PG auto detect kore ekta ke abort kore. Fix: shobsomoy same order e lock nao.

### Partitioning

```sql
CREATE TABLE logs (id BIGINT, created_at TIMESTAMPTZ, msg TEXT)
PARTITION BY RANGE (created_at);

CREATE TABLE logs_2026_12 PARTITION OF logs
  FOR VALUES FROM ('2026-12-01') TO ('2027-01-01');
-- also: PARTITION BY LIST (...), PARTITION BY HASH (...)
```

(MongoDB equivalent: **Sharding**)

### Replication & Backup

```
Streaming (physical) replication — primary -> standby (read replica)
Logical replication — CREATE PUBLICATION / CREATE SUBSCRIPTION
(MongoDB equivalent: Replica Set)
```

```bash
pg_dump  -U postgres mydb > mydb.sql          # logical backup
pg_dump  -Fc mydb > mydb.dump                 # custom format
pg_dumpall > all.sql
psql -U postgres mydb < mydb.sql              # restore
pg_restore -d mydb mydb.dump
pg_basebackup -D /backup -Fp -Xs -P           # physical backup

# MongoDB
mongodump --db mydb --out ./dump
mongorestore --db mydb ./dump/mydb
mongoexport / mongoimport
```

### Connection Pooling

- App-level: `pg.Pool` (node-postgres), Prisma, Drizzle
- External: **PgBouncer**, **pgpool-II**, Supabase Pooler

```js
import { Pool } from "pg";
const pool = new Pool({ connectionString: process.env.DATABASE_URL, max: 10 });
const { rows } = await pool.query("SELECT * FROM users WHERE id = $1", [1]);
```

### PostgreSQL JSONB

```sql
CREATE TABLE products (id SERIAL PRIMARY KEY, data JSONB);

INSERT INTO products (data) VALUES ('{"name":"Phone","tags":["a","b"],"spec":{"ram":8}}');

SELECT data->'spec'            FROM products;   -- jsonb
SELECT data->>'name'           FROM products;   -- text
SELECT data->'spec'->>'ram'    FROM products;
SELECT data#>>'{spec,ram}'     FROM products;   -- path
SELECT * FROM products WHERE data @> '{"name":"Phone"}';   -- contains
SELECT * FROM products WHERE data ? 'name';                -- key exists
SELECT * FROM products WHERE data ?| ARRAY['a','b'];       -- any key
SELECT * FROM products WHERE data ?& ARRAY['a','b'];       -- all keys

-- Update
UPDATE products SET data = jsonb_set(data, '{spec,ram}', '16') WHERE id = 1;
UPDATE products SET data = data || '{"color":"red"}';      -- merge
UPDATE products SET data = data - 'color';                 -- remove key
UPDATE products SET data = data #- '{spec,ram}';           -- remove path

-- Functions
jsonb_each(data), jsonb_object_keys(data), jsonb_array_elements(data->'tags'),
jsonb_build_object('a',1), jsonb_agg(x), jsonb_typeof(x), jsonb_path_query(...)

-- Index
CREATE INDEX idx_data ON products USING GIN (data);
CREATE INDEX idx_data_name ON products ((data->>'name'));
```

### Full-Text Search

```sql
SELECT * FROM posts WHERE to_tsvector('english', body) @@ to_tsquery('english', 'mongo & postgres');
CREATE INDEX idx_fts ON posts USING GIN (to_tsvector('english', body));
```

(MongoDB: `$text` / Atlas Search)

---

## Stage 8 — Security, Admin & Extras

### Users / Roles / Privileges

```sql
CREATE ROLE rafi WITH LOGIN PASSWORD 'secret';
CREATE USER app_user WITH PASSWORD 'secret';
ALTER ROLE rafi WITH SUPERUSER;
GRANT SELECT, INSERT ON users TO app_user;
GRANT ALL PRIVILEGES ON DATABASE mydb TO app_user;
REVOKE INSERT ON users FROM app_user;
DROP ROLE rafi;

-- Row Level Security
ALTER TABLE users ENABLE ROW LEVEL SECURITY;
CREATE POLICY own_rows ON users USING (id = current_setting('app.user_id')::int);
```

```js
// MongoDB
db.createUser({ user: "rafi", pwd: "secret", roles: [{ role: "readWrite", db: "mydb" }] })
db.dropUser("rafi")
db.grantRolesToUser("rafi", [...])
```

### Schemas

```sql
CREATE SCHEMA sales;
CREATE TABLE sales.orders (...);
SET search_path TO sales, public;
DROP SCHEMA sales CASCADE;
```

### Sequences

```sql
CREATE SEQUENCE seq START 1;
SELECT nextval('seq'), currval('seq');
SELECT setval('users_id_seq', 100);
```

### Bulk load / export

```sql
COPY users FROM '/path/users.csv' CSV HEADER;
COPY users TO '/path/users.csv' CSV HEADER;
\copy users FROM 'users.csv' CSV HEADER
```

### Extensions

```sql
CREATE EXTENSION IF NOT EXISTS "pgcrypto";   -- gen_random_uuid(), crypt()
CREATE EXTENSION IF NOT EXISTS "uuid-ossp";
CREATE EXTENSION IF NOT EXISTS pg_trgm;      -- fuzzy search, LIKE index
CREATE EXTENSION IF NOT EXISTS postgis;      -- geo
CREATE EXTENSION IF NOT EXISTS pgvector;     -- AI vector search
CREATE EXTENSION IF NOT EXISTS pg_stat_statements;
```

### Monitoring

```sql
SELECT version();
SELECT pg_size_pretty(pg_database_size('mydb'));
SELECT pg_size_pretty(pg_total_relation_size('users'));
SELECT * FROM pg_stat_activity;
SELECT * FROM pg_stat_user_tables;
SELECT * FROM pg_stat_statements ORDER BY total_exec_time DESC LIMIT 10;
```

---

## MongoDB-only Extras (reference)

```js
// Indexes
db.users.createIndex({ email: 1 }, { unique: true })
db.users.createIndex({ name: "text" })
db.logs.createIndex({ createdAt: 1 }, { expireAfterSeconds: 3600 })   // TTL
db.users.getIndexes();  db.users.dropIndex("email_1")

// Bulk
db.users.bulkWrite([
  { insertOne: { document: { a: 1 } } },
  { updateOne: { filter: { a: 1 }, update: { $set: { b: 2 } } } },
  { deleteOne: { filter: { a: 2 } } }
])

// Update operators
$set $unset $inc $mul $min $max $rename $currentDate
$push $pull $pop $addToSet $pullAll   // array
$each $position $slice $sort          // push modifiers
// positional: "items.$.qty", "items.$[]", "items.$[elem]" with arrayFilters

// Change streams
db.users.watch()

// Validation
db.createCollection("users", { validator: { $jsonSchema: { required: ["name"] } } })

// Sharding / replica
sh.shardCollection("mydb.users", { _id: "hashed" })
rs.status();  rs.initiate()
```

---

## Quick Mapping Summary

| Concept        | MongoDB               | PostgreSQL                     |
| -------------- | --------------------- | ------------------------------ |
| Database       | database              | database                       |
| Table          | collection            | table                          |
| Row            | document              | row                            |
| Column         | field                 | column                         |
| Primary key    | `_id`                 | `PRIMARY KEY`                  |
| Schema         | flexible              | strict (+ JSONB)               |
| Join           | `$lookup`             | `JOIN`                         |
| Index          | `createIndex`         | `CREATE INDEX`                 |
| Scale-out      | sharding              | partitioning / Citus           |
| Replication    | replica set           | streaming / logical            |
| Query language | MQL / aggregation     | SQL                            |
| Transaction    | multi-doc transaction | native ACID                    |
| Auto ID        | ObjectId              | `SERIAL` / `IDENTITY` / `UUID` |

---

## SQL Execution Order (khub important!)

```
FROM / JOIN  ->  WHERE  ->  GROUP BY  ->  HAVING  ->  SELECT  ->  DISTINCT  ->  ORDER BY  ->  LIMIT/OFFSET
```

Tai `WHERE` e `SELECT` er alias use kora jay na, kintu `ORDER BY` e jay.

---

_Happy learning!_
