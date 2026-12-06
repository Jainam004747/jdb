# jdb

![CI](https://github.com/Jainam004747/jdb/actions/workflows/ci.yml/badge.svg)

jdb is a relational database engine I wrote from scratch in C. It is around 3,400 lines with no dependencies. Tables are stored as B+trees inside one file of 4 KB pages, pages are cached in a buffer pool, and a write-ahead log makes transactions safe if the process crashes. SQL goes through my own parser and a query executor that works one row at a time.

I checked it against SQLite. Every SQL test script has to give exactly the same output from both, byte for byte.

```
$ ./jdb shop.db
jdb> CREATE TABLE menu (id INTEGER PRIMARY KEY, name TEXT NOT NULL, price INTEGER, category TEXT);
jdb> INSERT INTO menu (name, price, category) VALUES ('coffee', 199, 'drink'), ('tea', 159, 'drink'),
...>   ('donut', 129, 'food'), ('bagel', 249, 'food');
(4 rows changed)
jdb> SELECT category, COUNT(*) AS items, SUM(price) AS total FROM menu GROUP BY category ORDER BY total DESC;
┌──────────┬───────┬───────┐
│ category │ items │ total │
├──────────┼───────┼───────┤
│ food     │     2 │   378 │
│ drink    │     2 │   358 │
└──────────┴───────┴───────┘
(2 rows)
jdb> EXPLAIN SELECT name FROM menu WHERE id BETWEEN 2 AND 3 ORDER BY name;
SEARCH menu USING INTEGER PRIMARY KEY (rowid 2..3)
FILTER
SORT for ORDER BY
```

## Features

- Storage is a single database file of 4 KB pages. Leaf pages use slots so rows can be different lengths.
- Each table is a B+tree keyed by rowid. Leaves are linked to each other for range scans, and nodes split when they get full.
- When ids are inserted in order, it uses a special split for appending, which made the file half the size. There is also a self-check command (`.check`) for the tree.
- The buffer pool uses LRU eviction and pin counts, and `.stats` shows the cache hits and misses.
- Transactions work with `BEGIN`, `COMMIT` and `ROLLBACK`, and single statements run in autocommit.
- The write-ahead log uses frames with a CRC32 checksum. Recovery runs at startup and catches a half-written (torn) frame.
- Each statement is atomic, because constraints are checked before anything is written.
- SQL has `CREATE TABLE`, `DROP TABLE`, `INSERT` (many rows), `UPDATE` and `DELETE`, with `INTEGER` and `TEXT` columns, `INTEGER PRIMARY KEY` and `NOT NULL`.
- `SELECT` supports `WHERE`, `GROUP BY`, `ORDER BY` with several keys, and `LIMIT`/`OFFSET`. It has `COUNT`, `SUM`, `MIN` and `MAX`, plus small functions like `LENGTH` and `UPPER`.
- `NULL` follows SQL's three-valued logic, and `BETWEEN`, `IS NULL` and `||` work. `EXPLAIN` shows the plan.
- A simple planner looks for conditions on the primary key (`id = 5`, `id > 100`, `id BETWEEN a AND b`) and seeks straight to that range in the B+tree instead of scanning the whole table.
- The shell shows boxed tables when you use it by hand and SQLite-style `a|b|c` output for scripts. It has `.tables`, `.schema`, `.stats` and `.check`.

## Quick start

```bash
make                      # builds ./jdb
./jdb shop.db             # interactive shell (try .help)
./jdb shop.db < script.sql
./jdb shop.db -c "SELECT COUNT(*) FROM menu;"
make test                 # unit + SQLite differential + crash-recovery tests
./tests/bench.sh 100000   # timing comparison with SQLite
```

## Output

```text
$ ./jdb -table shop.db -c "SELECT category, COUNT(*) AS items, SUM(price) AS total FROM menu GROUP BY category ORDER BY total DESC;"
┌──────────┬───────┬───────┐
│ category │ items │ total │
├──────────┼───────┼───────┤
│ food     │     2 │   378 │
│ drink    │     2 │   358 │
└──────────┴───────┴───────┘
(2 rows)

$ ./jdb -table shop.db -c "SELECT * FROM menu WHERE price < 200 ORDER BY price;"
┌────┬────────┬───────┬──────────┐
│ id │ name   │ price │ category │
├────┼────────┼───────┼──────────┤
│  3 │ donut  │   129 │ food     │
│  2 │ tea    │   159 │ drink    │
│  1 │ coffee │   199 │ drink    │
└────┴────────┴───────┴──────────┘
(3 rows)

$ ./jdb shop.db -c "EXPLAIN SELECT name FROM menu WHERE id BETWEEN 2 AND 3;"
SEARCH menu USING INTEGER PRIMARY KEY (rowid 2..3)
FILTER
```

Test run, including the crash tests:

```text
$ make test
test_btree: all checks passed
SQL tests: 12 passed, 0 failed
  ok: process died before commit
  ok: WAL left behind
  ok: partial transaction rolled back
  ok: B+tree intact
  ok: process died after commit point
  ok: committed transaction recovered from the WAL
  ok: B+tree intact
  ok: torn transaction ignored
crash tests: all passed
```


### More scenarios

Moving 200 from hana to liam inside a transaction, then changing my mind. After `ROLLBACK` the balances are back:

```text
$ ./jdb -table shop.db < tx.sql
  BEGIN;
  UPDATE accounts SET balance = balance - 200 WHERE owner = 'hana';
  UPDATE accounts SET balance = balance + 200 WHERE owner = 'liam';
  SELECT owner, balance FROM accounts;
  ROLLBACK;
  SELECT owner, balance FROM accounts;
(1 row changed)
(1 row changed)
┌───────┬─────────┐
│ owner │ balance │
├───────┼─────────┤
│ hana  │     300 │
│ liam  │     500 │
│ omar  │ NULL    │
└───────┴─────────┘
(3 rows)
┌───────┬─────────┐
│ owner │ balance │
├───────┼─────────┤
│ hana  │     500 │
│ liam  │     300 │
│ omar  │ NULL    │
└───────┴─────────┘
(3 rows)
```

One `INSERT` with two rows, where the second row breaks the primary key. The first row is not saved either, because each statement is atomic:

```text
$ ./jdb -table shop.db -c "INSERT INTO accounts (id, owner, balance) VALUES (10, 'priya', 50), (1, 'dup', 0);"
Error: UNIQUE constraint failed: accounts.id

$ ./jdb -table shop.db -c "SELECT COUNT(*) AS rows FROM accounts;"
┌──────┐
│ rows │
├──────┤
│    3 │
└──────┘
(1 row)

$ ./jdb -table shop.db -c "INSERT INTO accounts (owner, balance) VALUES (NULL, 5);"
Error: NOT NULL constraint failed: accounts.owner
```

NULL handling, same as SQLite:

```text
$ ./jdb -table shop.db -c "SELECT owner, balance, balance > 100 AS rich, balance IS NULL AS unknown FROM accounts ORDER BY id;"
┌───────┬─────────┬──────┬─────────┐
│ owner │ balance │ rich │ unknown │
├───────┼─────────┼──────┼─────────┤
│ hana  │     500 │    1 │       0 │
│ liam  │     300 │    1 │       0 │
│ omar  │ NULL    │ NULL │       1 │
└───────┴─────────┴──────┴─────────┘
(3 rows)

$ ./jdb -table shop.db -c "SELECT COUNT(*) AS all_rows, COUNT(balance) AS with_balance, SUM(balance) AS total FROM accounts;"
┌──────────┬──────────────┬───────┐
│ all_rows │ with_balance │ total │
├──────────┼──────────────┼───────┤
│        3 │            2 │   800 │
└──────────┴──────────────┴───────┘
(1 row)
```

After adding 5,000 rows, a condition on the primary key seeks straight to the range, but a condition on another column has to scan the whole table:

```text
$ ./jdb -table shop.db -c "EXPLAIN SELECT owner FROM accounts WHERE id BETWEEN 100 AND 110;"
SEARCH accounts USING INTEGER PRIMARY KEY (rowid 100..110)
FILTER

$ ./jdb -table shop.db -c "EXPLAIN SELECT owner FROM accounts WHERE balance BETWEEN 100 AND 110;"
SCAN accounts (full table)
FILTER
```

The B+tree self-check, then one range query and the cache stats:

```text
$ printf '.check\n' | ./jdb shop.db
accounts: ok (5003 rows)

$ printf 'SELECT COUNT(*) FROM accounts WHERE id BETWEEN 100 AND 110;\n.stats\n' | ./jdb shop.db
11
pages in file:      40 (160 KB)
buffer pool:        3 frames cached (capacity 256)
page requests:      36 hits, 3 misses (92.3% hit rate)
disk:               3 page reads, 0 page writes, 0 evictions
transactions:       0 committed, 0 WAL frames written
table accounts     B+tree depth 2, root page 1
```

## Architecture

```
 SQL text ─▶ sql.c (tokenizer + recursive-descent parser) ─▶ Stmt tree
                                                               │
 exec.c   planner ─▶ Limit ◀─ Sort ◀─ Project/Aggregate ◀─ Filter ◀─ Scan (cursor)
                                                                       │
 btree.c  B+tree per table:  [internal: 40 | 80]                        │
                            /        |        \                         ▼
                       [leaf] ─▶ [leaf] ─▶ [leaf]     rows encoded by record.c
                                                                       │
 pager.c  buffer pool (LRU, pins) ─── COMMIT ──▶ WAL (fsync) ──▶ database file
```

More detail is in [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md), the design decisions are in [docs/DECISIONS.md](docs/DECISIONS.md), performance is in [docs/BENCHMARKS.md](docs/BENCHMARKS.md), and the build steps are in [docs/DEV-LOG.md](docs/DEV-LOG.md).

## Testing

| Suite | What it checks |
|---|---|
| `tests/test_btree.c` | 60,000 random inserts and 30,000 deletes with only a 16-page buffer pool, so pages are evicted all the time. After each phase every key is found, the cursor order is right, the B+tree rules hold, and the data survives close and reopen. Rollback brings back the exact old state. |
| `tests/run_sql_tests.sh` | 12 SQL scripts (basics, NULL logic, ordering, aggregates, updates, transactions, constraints, 5,000-row workloads, Unicode) give the same output as SQLite and the same number of errors. |
| `tests/crash_test.sh` | Simulated power failures inside `COMMIT`. If it dies in the middle of the WAL the transaction is gone, after the WAL fsync it is recovered, and a torn last frame is ignored. The B+tree is fine in every case. |
| `make asan` | All of the above again under AddressSanitizer and UBSan. |

## Known limitations

- Only `INTEGER` and `TEXT` types, so no floating point and no `AVG`. The only index is the `INTEGER PRIMARY KEY`, so there are no secondary indexes and no joins.
- Only one process can use the file at a time. A file lock enforces that.
- Space from deleted rows inside a page gets reused, but half-empty pages are not merged and pages of dropped tables are zeroed instead of going on a free list.
- All pages changed by one transaction have to fit in memory (no-steal). The buffer pool grows for a while if it needs to.

## What I learned

- I understand now why databases use B+trees. Each node has about 340 children, so 100,000 rows are only 3 levels deep, and linked leaves make range scans read pages in order.
- Atomicity and durability come from the order of writes: first the WAL, then fsync, then the database file. I wrote crash tests at each point to prove it.
- The split strategy matters a lot. A normal 50/50 split with ids in order left every page half empty. I found it by measuring the file size, and the append split made the file half the size.
- I think the iterator model is a nice design, because memory stays flat. Only `ORDER BY` and `GROUP BY` need to hold rows in memory.
