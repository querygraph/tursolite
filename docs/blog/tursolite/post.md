---
title: "Tursolite: one SQL file, two engines, four languages"
date: 2026-12-02
author: "Alexy Khrabrov, with Claude as co-author"
slug: "tursolite"
canonical_url: "https://querygraph.ai/tursolite/"
tags:
  - sqlite
  - turso
  - rust
  - ocaml
  - oxcaml
  - python
  - open-source
---

![Camels and bulls run together across desert dunes by the sea and through a glass cylinder shaped like a database, under the title Tursolite and the words Rust, OCaml, OxCaml, Python.](../../../cover/tursolite-headboard.png)

This post is by Alexy Khrabrov, with Claude as co-author. The ideas are Alexy's; Claude wrote the text and much of the code with him.

A program that wants an embedded SQL file usually reaches for SQLite. [Turso](https://github.com/tursodatabase/turso) is a rewrite of SQLite in Rust that keeps its file format and adds what SQLite lacks, above all MVCC: several connections writing at once, each in its own transaction, with conflicts detected at commit.

We wanted both. Our tools write files with many workers at once, which is Turso's strength, and those files must outlive the program that wrote them, which is SQLite's. An archive should still open in ten years with stock `sqlite3` and nothing else.

The two engines look alike from far away and differ up close. Turso has no rollback journal. A file it writes in MVCC mode is one stock SQLite calls "not a database". Opening a standard file with Turso for writing changes its header. And each language reaches each engine by a different road.

[firstpair-tursolite](https://github.com/querygraph/tursolite) puts one interface over both engines, with the same shape in four languages. Its [manual](https://firstpair.org/books/tursolite/) is on the First Pair Unix shelf.

## One interface

| | SQLite | Turso | Turso MVCC, concurrent writers |
| --- | --- | --- | --- |
| Rust | rusqlite, bundled | the `turso` crate | threads, a connection each |
| OxCaml 5.4.0+ox | the opam `sqlite3` | the C ABI | domains, a connection each |
| Stock OCaml 5 | the opam `sqlite3` | the C ABI | domains, a connection each |
| Python 3.12+ | the standard `sqlite3` | `pyturso` | threads, a connection each |

A program chooses an engine with one option. Here it is in Rust: open a file with Turso in MVCC mode, create a table, insert a row in a transaction, close.

```rust
use firstpair_tursolite::{Database, Engine, Journal, Options, Value};

let o = Options::new().engine(Engine::Turso).journal(Journal::Mvcc);
let db = Database::open("x.db".as_ref(), &o)?;
let c = db.connect()?;                      // one per thread
c.exec("CREATE TABLE IF NOT EXISTS t(a)")?;
c.transaction(|| c.run("INSERT INTO t VALUES (?)", &[Value::Integer(1)]))?;
drop(c);
db.close()?;                                // seals what Turso wrote
```

And in Python:

```python
from firstpair_tursolite import Database, Engine, Journal

db = Database.open("x.db", engine=Engine.TURSO, journal=Journal.MVCC)
c = db.connect()                            # one per thread
c.exec("CREATE TABLE IF NOT EXISTS t(a)")
c.transaction(lambda: c.run("INSERT INTO t VALUES (?)", [1]))
c.close()
db.close()                                  # seals what Turso wrote
```

The OCaml version has the same five steps. After `close`, `sqlite3 x.db 'SELECT * FROM t'` prints `1`. The file is a standard SQLite database again.

## Sealing

That last step is the point of the library. Turso and SQLite disagree about what a file looks like while it is in use, so `close` *seals* what Turso wrote. It checkpoints, leaves MVCC and checkpoints again. Then, by default, it hands the file to SQLite to return it to a rollback journal, as SQLite itself would have made it. A program that keeps its files in WAL between runs asks for that instead, and Turso reopens them as they were.

Empty `-wal` and `.db-log` files are removed. One with content is an error, because it may hold commits. A crash leaves a file unsealed until Turso next opens it.

## Rules found by testing

Each rule in the library came from testing Turso against stock SQLite, on Turso 0.8.2 and 0.8.3, and each is enforced when a file is opened:

- **Turso never writes a file with auto-vacuum.** With its experimental flag on, stock SQLite's integrity check then fails on the file. Reads fall to SQLite, and a write is an error.
- **A file in MVCC mode opens only with Turso**, whatever was asked.
- **Turso has no rollback journal.** It ignores `journal_mode = DELETE`, which is why `close` seals.
- **Opening a standard file with Turso for writing changes its header.** A read-only open does not.
- **Foreign keys are off on every SQLite connection.** The bundled SQLite in Rust turns them on by default and the system's does not, so one program behaved differently in two languages until the library set one rule.

The library does not hide which engine opened a file. It may choose differently from what was asked when the file requires it, and `engine` on the database says which one did.

## Writing at once, reading without a trace

Under MVCC every connection may write at once. `transaction` runs a function inside `BEGIN CONCURRENT` and commits when it returns. A transaction that loses a conflict to another writer rolls back and runs again, so the function must be repeatable: it should compute what it writes from what it reads inside the transaction. A row every writer updates, such as a counter, belongs in a short transaction of its own, so that conflicts on it are cheap to retry.

For reading there is `immutable`, SQLite's `immutable=1`, for a file that nothing changes while it is open: no locks, no journal, and nothing written beside the file. It is the right way to read a closed archive on a volume another program may also be reading, because a plain read-only open of a WAL file still creates `-wal` and `-shm` files beside it.

## Who uses it

tursolite is the database layer under three of our projects:

- **[packdir](https://firstpair.org/books/packdir/)** keeps directories of small files as SQLite archives. Under MVCC its workers write one container at once, and `close` seals each container so stock `sqlite3 -Ax` still extracts it.
- **[DNG Compare](https://firstpair.org/books/dng-compare/)** keeps its preservation records, comparison caches and metadata index in SQLite files that stay in WAL between runs, and reads closed archives with `immutable`.
- **Mechanic**, which builds Photo Mechanic catalogs from Lightroom previews, writes its EXIF stub store under MVCC, one connection per thread or domain. [diskproxy](https://firstpair.org/books/diskproxy/) then serves the finished store read-only.

## Limits

- **Turso is pinned at 0.8.3** in every language, and the rules are tested again before the pin moves.
- **`WITHOUT ROWID` tables cannot take inserts under MVCC** in Turso 0.8.3, even with its experimental flag. A program that wants both writes an ordinary table under Turso, then rebuilds it `WITHOUT ROWID` with SQLite once the concurrent writing is done.
- **The OCaml C ABI and `pyturso` prepare every statement**, which costs time on statement-heavy work.
- **`pyturso` 0.8.3 has no read-only open and no busy timeout.** The Python package sends read-only opens to SQLite and waits out the timeout itself.

tursolite is not an ORM, a migration tool or a server. It runs SQL you write, on a file you name.

## Getting it

```sh
cargo build --features turso        # Rust: features sqlite (default) and turso
make sdk                            # Turso's C library, for OCaml
make test                           # Rust, stock OCaml, OxCaml 5.4.0+ox and Python
```

`make test` runs one matrix of tests in every language. One of them crosses languages: a file Python's Turso path wrote and sealed is read by the Rust crate's SQLite engine.

The [manual](https://firstpair.org/books/tursolite/) has the options, the error kinds and a reference for each language. tursolite is Apache 2.0, at [github.com/querygraph/tursolite](https://github.com/querygraph/tursolite).
