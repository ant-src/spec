# `ant/sqlite`

Draft 0.1 · December 2026

`ant/sqlite` is a built-in package (`packages.md` section 12) that opens a SQLite database, in a
file or in memory, runs SQL, and reads rows as records. It is SQLite through
`github.com/ncruces/go-sqlite3`, SQLite translated to Go, compiled into `ant`. A connection is the
opaque type `Db`.

```sh
ant add ant/sqlite
```

```ant
import "ant/sqlite" { Db }

type Task = { id: int, title: string, done: bool = false }

let db = try Db.open("tasks.db")
defer { db.close() }

try db.exec("
  create table if not exists tasks (
    id integer primary key,
    title text not null,
    done integer not null default 0
  )
")
try db.exec("insert into tasks (title) values (?)", ["Write the spec"])

for task in try db.query(type(Task), "select * from tasks where done = ?", [false]) {
  println("${task.id} ${task.title}")
}
```

A script with no project file pins the version in the import: `import "ant/sqlite@1" { Db }`.

## 1. The package

The path is `ant/sqlite` and the version is `1`: a release of Ant only adds to the declarations
below, and a change that breaks a program is the next version, `ant/sqlite@2` (`packages.md` section
12). The wasm build does not have the package.

`Db` is an opaque type (`ant-lang.md` section 10, Declaration files): its values come only from
`Db.open`, are compared by identity, render as `Db`, and have no JSON form, as `File.Handle`
(section 4, Kinds). Every function is declared on `Db`, so an import of `{ Db }` brings all seven,
and a value reaches them through `.`: `db.exec(sql)` is `Db.exec(db, sql)`.

```
//! SQLite databases: a file or a database in memory, SQL with parameters, and rows read as records.

// Db is an open connection to one database.
//
// One goroutine uses a connection at a time. A call from another goroutine waits until the call,
// the transaction, or the Db.rows loop that holds the connection ends.
type Db

// Value is what a column holds: SQLite's NULL, INTEGER, REAL, TEXT, and BLOB.
type Value = null | int | float64 | string | Bytes

// Param is a value a parameter takes. A bool is written as 0 or 1, an instant as SQLite writes a
// time, in UTC, and another time value as its string.
type Param = Value | bool | Time.Point | Time.Duration | Time.Zone

// Params gives the parameters of a statement their values.
//
// An array gives them in order, for ? and ?2. A map gives them by name, for :name, @name, and
// $name, and so does a record, by its fields.
//
// An array or a map of another element type is converted where it is passed: ids.map({ x }).
type Params = Array[Param] | Map[string, Param] | {}

// Changes is what a call of Db.exec changed: the rows it inserted, updated, or deleted, and the
// rowid of the last row it inserted, 0 when it inserted none.
type Changes = { rows: int, lastId: int }

// Db.open opens the database in the file at path, or a new database in memory when path is
// ":memory:".
//
// A file that does not exist is created, unless create is false or readOnly is true.
//
// busyTimeout is how long a call waits for a lock that another connection holds.
func Db.open(path: string, readOnly: bool = false, create: bool = true, busyTimeout: Time.Duration = 5s): Result[Db, Error]

// Db.close closes the connection. Closing a closed Db is Ok, and every other call on it is an Err.
func Db.close(db: Db): Result[void, Error]

// Db.exec runs the statements of sql, in order, and discards the rows they return.
//
// With params, sql holds one statement.
func Db.exec(db: Db, sql: string, params: Params = [], ctx: Context | null = null): Result[Changes, Error]

// Db.query runs one statement and returns its rows, each read at t.
//
// A record type reads a row by the names of its columns, a Map[string, V] every column by name,
// and an Array[V] every column in order. Any other type reads a row of one column.
//
// It panics on a type with no SQLite form.
func Db.query[T](db: Db, t: Reflect.Type[T], sql: string, params: Params = [], ctx: Context | null = null): Result[Array[T], Error]

// Db.get is Db.query for the first row only: null when the statement returns no row.
//
// A statement that changes data with returning makes every change before the first row.
func Db.get[T](db: Db, t: Reflect.Type[T], sql: string, params: Params = [], ctx: Context | null = null): Result[T | null, Error]

// Db.rows is Db.query one row at a time: the statement runs as the loop turns, so the rows are
// never all in memory. Each loop over the sequence runs the statement again.
//
// A failure is the last element of the sequence.
func Db.rows[T](db: Db, t: Reflect.Type[T], sql: string, params: Params = [], ctx: Context | null = null): Seq[Result[T, Error]]

// Db.transaction calls f inside a transaction, which is committed when f returns Ok and rolled
// back when f returns Err or panics.
//
// Inside f, a transaction on the same Db is a savepoint: its Err undoes only what it did. A call
// inside f with no ctx takes the transaction's.
func Db.transaction(db: Db, f: func(): Result[void, Error], ctx: Context | null = null): Result[void, Error]
```

## 2. Semantics

### Opening and closing

- **A path is a file's path,** relative to the working directory as `File`'s paths are. `":memory:"`
  is SQLite's own name for a new database in memory, which belongs to its connection and is gone
  when that closes. An empty path is `Err`, as in `File`. A path is never read as a URI:
  `file:app.db?mode=ro` names a file of that name.
- **`open` fails as `File.open` does.** With `create: false` or `readOnly: true`, a file that is not
  there is `Err` with `open missing.db: no such file or directory` and the kind `Error.NotExist`.
  Where the system refuses the file it is `open locked.db: permission denied` with the kind
  `Error.Permission`, and a directory is `open data: is a directory`. A file that is not a database
  opens, and the first statement fails with SQLite's `file is not a database`, since SQLite reads
  the file only then.
- **`close` ends the connection** and returns the error of SQLite's close, if any. Closing again is
  `Ok`. Any other call on a closed `Db` is `Err` with `database is closed`. `close` inside a
  transaction or a `rows` loop of the same `Db` is `Err`.
- **A `Db` that is never closed** stays open until no goroutine can reach it or the program ends.
  The file is safe then, as it is after a crash. In WAL mode the `-wal` and `-shm` files stay beside
  the database until a later connection closes.
- **What a connection starts with:** foreign keys are enforced, a double-quoted string is an
  identifier and never a string literal, and `trusted_schema` is off. The journal mode is the file's
  own, `delete` for a new file. A program that wants WAL runs `pragma journal_mode = wal` once, and
  the file keeps it.

### Statements

- **`exec` runs every statement of `sql`,** in order, and stops at the first that fails. What ran
  before the failure stays unless a transaction rolls it back: several statements are not a
  transaction. SQL with no statement in it is `Ok` with no changes.
- **`Changes.rows`** counts the rows each statement inserted, updated or deleted, as SQLite's
  `sqlite3_changes` counts them: without what triggers and foreign key actions changed.
  **`Changes.lastId`** is the rowid of the last row the call inserted, and 0 when it inserted none
  or the table has no rowid.
- **`query`, `get` and `rows` take one statement.** More is `Err`:
  `Db.query takes one statement, and the SQL has more`. Any statement that returns rows works, so
  `insert ... returning id` gives the new id through `get`.
- **`get` reads the first row** and runs the statement no further. A statement that changes data and
  returns rows, as `update ... returning`, has made all its changes by its first row: SQLite runs it
  whole at the first step. `get` cannot tell no row from a NULL read at a type that has `null`, as
  `Map.get` cannot.
- **`rows` runs the statement as the loop turns.** Nothing runs before the loop starts, each turn
  reads one row, and a second loop over the same sequence runs the statement again, writes included.
  A failure of the SQL, of a parameter or of a row is an `Err` element, and the sequence ends after
  it. A loop that ends early, by `break`, `return` or a panic, ends the statement. The loop holds
  the connection until it ends (Goroutines). Whether it sees a row that its own body changes is
  SQLite's to decide.
- **`"..."` interpolates.** A value written into the SQL with `${}` becomes SQL. Values go in
  through parameters. Names of tables and pragma values cannot be parameters, and go in with `${}`.
- **A transaction is begun with `transaction` only.** A call outside it that leaves a transaction
  open, as `exec("begin")` or `exec("savepoint s")`, rolls it back and is `Err` with
  `a transaction begun by hand is rolled back: begin one with Db.transaction`. The connection is
  held for one call at a time, so another goroutine's statement would run inside such a transaction
  and be rolled back with it.

### Parameters

- **An array gives values by number,** in the order SQLite numbers the parameters: each `?` and each
  new name in order of appearance, and `?3` the third. The array has exactly as many values as the
  statement has parameters, or the call is `Err`:
  `the statement has 1 parameter, and the array has 0`. That holds for the default `[]` too, so a
  statement with parameters and none given never runs.
- **A map or a record gives values by name:** `:name`, `@name` and `$name` take the key or the field
  `name`. Every parameter of the statement needs a name and a value, or the call is `Err`:
  `no value for the parameter :name`. Entries the statement does not name are ignored, so a record
  with more fields than the statement uses is fine.
- **Parameters go with one statement.** `exec` with parameters and more than one statement is `Err`:
  `Db.exec with parameters takes one statement, and the SQL has more`.
- **Static and dynamic.** The elements of an array and the values of a map have the type `Param`: a
  `Value`, a `bool`, or a time value. A record is any record, and each field the statement names is
  written by the value it holds, so a field may also be another integer type or a named primitive.
  In an array such a value is converted first, `int(id)`. Every value is written by the table of
  section 2, Forms.
- **Arrays and maps are invariant** (`ant-lang.md` section 4), so an `Array[int]` held in a variable
  is not an `Array[Param]`, and neither is an `Array[Value]`. Only a literal takes the type, so a
  list built by the program is converted where it is passed: `ids.map({ x })` or `[...ids]`. A list
  for `in` is one parameter through JSON: `where id in (select value from json_each(?))` with
  `[Json.stringify(ids)]`.

### Rows at a type

A type has a SQLite form or it has none, as it has a JSON form or none (`stdlib.md`, Json). The form
of a row:

| The type `T`        | A row is read as                                    |
| ------------------- | --------------------------------------------------- |
| a named record type | a record, each field from the column of its name    |
| `Map[string, V]`    | a map of every column by its name, each read at `V` |
| `Array[V]`          | an array of every column in order, each read at `V` |
| any other type      | its one column, read at `T`                         |

- **A record's fields are matched to the columns before the statement runs,** and again when SQLite
  prepares the statement anew after a change of the schema, since `select *` then has other columns.
  A field reads the column of its name. With no such column it reads the one column whose name is
  the field's in snake_case: `createdAt` reads `created_at`, and `userId` reads `user_id`. The rule
  goes one way, from a column's underscore before a lower-case letter to that letter in upper case,
  and two columns that it gives one field are `Err`:
  `two columns are read by the field userId of User: user_id and user_id`. A column that no field
  reads is skipped.
- **Every field needs its column,** a field with a default too:
  `no column for the field name of User`. A select list is fixed for each statement, so a missing
  column is a mistake in the SQL or a misspelled `as`, never data that is absent, as a key of a JSON
  object may be. A NULL does not take a default either: `name: string = ""` reads NULL as `Err`.
- **Two columns of one name** are `Err` when a field reads them or the row is a map:
  `two columns are named name`. A join with `select *` gives such columns, and `as` renames them.
- **One column** means exactly one: `want one column for int, got 2`.

### Forms

The form of a column, and of a value written as a parameter:

| Type                              | Reads                                          | Is written as                               |
| --------------------------------- | ---------------------------------------------- | ------------------------------------------- |
| `null`                            | NULL                                           | NULL                                        |
| `bool`                            | INTEGER 0 and 1                                | INTEGER 0 or 1                              |
| `int` and the other integer types | an INTEGER in the type's range                 | INTEGER. A `uint64` above 2^63 − 1 is `Err` |
| `float64`, `float32`              | REAL, and INTEGER                              | REAL. NaN is NULL, as SQLite stores it      |
| `string`                          | TEXT                                           | TEXT                                        |
| `Bytes`                           | BLOB                                           | BLOB                                        |
| a named primitive type            | what its base reads                            | as its base                                 |
| `Time.Instant`                    | TEXT in its own form or SQLite's               | TEXT in SQLite's form, UTC                  |
| another time type                 | TEXT in the type's string form                 | TEXT, that string                           |
| a union                           | by the storage class, the member that reads it | as the value it holds                       |

- **Nothing is converted between classes.** TEXT `"42"` read at `int` is `Err`, and so is a REAL at
  an integer type, 2 at `bool`, 300 at `int8`, and `1e300` at `float32`. The message names the
  place: `row 3, column age: want int, got NULL`. A float type reads an INTEGER because SQLite
  stores `1.0` as 1 in an integer column and `count` and `sum` return integers.
- **A column that may be NULL needs `null` in its type:** `email: string | null`.
- **A union** reads a column by its storage class. `Value` has one member for each class, so it
  reads anything. `float64 | int` reads an INTEGER as `int` and a REAL as `float64`. Two members
  that read one class, as in `int | bool`, give the type no SQLite form, and so does a record
  member, since a record reads a whole row: `query(type(User | null), ...)` panics, and `get`
  already returns `User | null`.
- **TEXT that is not UTF-8** is read with U+FFFD in place of each bad sequence, as all text from
  outside is (`ant-lang.md` section 11, String).
- **An instant is written as SQLite writes a time:** UTC with no offset, and with a second's
  fraction up to its last digit that is not 0, `2026-12-09 10:00:00.5`. A whole second has no
  fraction, `2026-12-09 10:00:00`, as `current_timestamp` and `datetime(at)` write it. So text order
  is time order, and a comparison with `datetime('now', '-1 hour')` or a `current_timestamp` column
  is right, equality too. `strftime('%f')` writes three digits, `10:00:00.500`, which is not equal
  as text to the same instant. An instant reads that form and its own, `2026-12-09T10:00:00.5Z`, and
  SQLite's without a fraction, which `current_timestamp` and `datetime(at)` write: SQLite's date
  functions take a time with no offset as UTC. A year outside 0 to 9999 is written in the instant's
  own form.
- **Other time values are their strings,** as in JSON: `2026-12-09` for a `Time.PlainDate`. SQLite's
  date functions read these, and what they write reads back at the plain types: `date(at)` at
  `Time.PlainDate`, `datetime(at)` at `Time.PlainDateTime`.
- **An instant's string is not its stored form,** so `"${since}"` as a parameter compares wrongly: a
  space sorts before `T`. An instant goes in as itself, `[since]`, which writes it as stored.
- **A type with no SQLite form panics,** as a type with no JSON form does:
  `Db.query: User.tags: Array[string] has no SQLite form`. So does a record parameter whose named
  field holds such a value. Records, arrays, maps and functions inside a row have none.
- **A row that does not fit** ends the call with `Err`. What the statement changed before that
  stays, unless a transaction rolls it back.

### Transactions

- **`transaction(f)`** begins a transaction, calls `f`, and commits when `f` returns `Ok`. When `f`
  returns `Err` it rolls back and returns that `Err`. When `f` panics it rolls back and the panic
  goes on. When the commit fails it rolls back and returns the failure.
- **It begins with `BEGIN IMMEDIATE`** on a connection that can write, which takes the write lock at
  once, waiting up to `busyTimeout`, so a transaction that reads and then writes cannot fail at the
  write with `database is locked`. A connection opened with `readOnly: true` begins with a plain
  `BEGIN`.
- **Nested, it is a savepoint.** `transaction` inside the function of another on the same `Db`
  undoes only its own changes when it fails, and the outer one decides the rest.
- **Its context covers the calls inside it.** A call inside `f` on the same `Db` with no `ctx` takes
  the transaction's, and one with its own `ctx` ends when either ends. So does the commit. A nested
  transaction takes the outer one's.
- **The function uses the same `db`.** There is no second handle for the transaction. A function
  that ends the transaction itself, with `commit` or `rollback` through `exec`, gets `Err`:
  `the transaction ended inside its function`.
- **A value leaves the function through a variable,** since the function returns
  `Result[void, Error]` (section 3).

### Goroutines

- **One at a time.** A `Db` is held by the goroutine that is inside a call, a transaction or a
  `rows` loop on it. Another goroutine's call waits. The goroutine that holds it is not kept out, so
  a statement inside its own transaction or `rows` loop runs at once.
- **So a transaction is whole:** no statement of another goroutine runs between its statements.
- **Waiting can deadlock.** A goroutine that holds a `Db` and waits for another goroutine that needs
  the same `Db` waits until a context ends one of them. Nothing detects it, as with a `Mutex`. The
  usual way in is `Parallel.map` on the same `Db` inside a `rows` loop or a transaction, which
  hangs.
- **One shared `Db`** suits short statements from many goroutines, which wait less for its lock than
  for the file's. Readers side by side, each with a connection of its own on a database in WAL mode,
  suit long reads.
- **Two connections to one file** in one program lock each other as two processes do.

### Waiting and limits

- **`ctx` ends a call.** A call waits for the connection, then for locks of other connections, then
  runs. A context that is done ends any of the three, and the call returns `Err` with the context's
  reason, `timeout` or `cancelled`. With no `ctx` the run's context holds, so an interrupt ends a
  long query. The context of `transaction` covers the wait to begin and every call inside it
  (Transactions).
- **`busyTimeout`** is how long a call waits for a lock that another connection holds, in this
  process or another, before it is `Err` with `database is locked`. A negative one is 0, and one
  with years, months or weeks panics, as they have no fixed length.
- **Errors of SQLite** are `Err` with SQLite's message, such as
  `constraint failed: UNIQUE constraint failed: users.id` and
  `SQL logic error: no such table: user`. The messages are SQLite's and change with it. A duplicate
  key, which SQLite reports as a broken `UNIQUE` or `PRIMARY KEY` constraint, has the kind
  `Error.Exist`, as a file that is there already has (`stdlib.md`). Every other error of SQLite has
  the kind `null`.
- **A connection has 256 MiB of memory.** A database in memory lives in it. A database in a file is
  not bounded by it, since its pages are read as needed.
- **A connection whose state is not known,** after it ran out of memory or SQLite failed inside it,
  is closed, and the call returns `Err` with `the connection failed and is closed` and the reason.
- **An expression is at most 250 levels deep.** Deeper SQL is
  `SQL logic error: Expression tree is too large (maximum depth 250)`, and the connection stays.

## 3. Examples

Parameters three ways, and what `exec` returns:

```ant
import "ant/sqlite" { Db, Value }

type User = { id: int, name: string, email: string | null = null }

func seed(db: Db): Result[void, Error] {
  try db.exec("create table users (id integer primary key, name text not null, email text)")

  // ? takes its values from an array, in order
  let added = try db.exec("insert into users (name, email) values (?, ?)", ["Ada", "ada@example.com"])
  println(added)                                   // Changes{ rows: 1, lastId: 1 }

  // :name takes its value from a map, by key
  try db.exec("insert into users (name) values (:name)", Map{ name: "Linus" })

  // or from a record, by field
  let grace = User{ id: 7, name: "Grace" }
  try db.exec("insert into users (id, name, email) values (:id, :name, :email)", grace)
  Result.ok(void)
}
```

Rows at a type:

```ant
let users = try db.query(type(User), "select * from users order by id")
// [User{ id: 1, name: "Ada", email: "ada@example.com" }, User{ id: 2, name: "Linus", email: null },
//  User{ id: 7, name: "Grace", email: null }]

let names = try db.query(type(string), "select name from users order by name")
// ["Ada", "Grace", "Linus"]

let count = try db.get(type(int), "select count(*) from users")                  // 3
let ada = try db.get(type(User), "select * from users where name = ?", ["Ada"])  // a User, or null

let table = try db.query(type(Map[string, Value]), "select id, name from users where id < 7")
// [Map{ "id": 1, "name": "Ada" }, Map{ "id": 2, "name": "Linus" }]

let pairs = try db.query(type(Array[Value]), "select id, name from users")
// [[1, "Ada"], [2, "Linus"], [7, "Grace"]]

let id = try db.get(type(int), "insert into users (name) values (?) returning id", ["Alan"])   // 8
```

A table too large for memory, one row at a time:

```ant
var total = 0
for row in db.rows(type(User), "select * from users") {
  let user = try row
  total += len(user.name)
}
```

A transaction. Either both updates happen or neither:

```ant
type Account = { id: int, owner: string, balance: int }

func transfer(db: Db, from: int, to: int, amount: int): Result[void, Error] {
  db.transaction({
    let source = try db.get(type(Account), "select * from accounts where id = ?", [from])
    if source == null || source.balance < amount {
      return Result.err(Error{ message: "insufficient funds" })
    }
    try db.exec("update accounts set balance = balance - ? where id = ?", [amount, from])
    try db.exec("update accounts set balance = balance + ? where id = ?", [amount, to])
    Result.ok(void)
  })
}
```

A value leaves a transaction through a variable:

```ant
func add(db: Db, owner: string): Result[int, Error] {
  var id = 0
  try db.transaction({
    let done = try db.exec("insert into accounts (owner, balance) values (?, 100)", [owner])
    id = done.lastId
    Result.ok(void)
  })
  Result.ok(id)
}
```

Time values:

```ant
type Event = { at: Time.Instant, note: string }
type Total = { day: Time.PlainDate, hits: int }

try db.exec("create table events (at text not null, note text not null)")
try db.exec("insert into events values (:at, :note)", Event{ at: Time.now(), note: "deployed" })
try db.exec("insert into events values (?, ?)", ["2026-12-08 09:30:00", "tagged"])

let since = try Time.parseInstant("2026-12-09T00:00:00Z")
let recent = try db.query(type(Event), "select * from events where at >= ?", [since])
// the first of the two, when run on 2026-12-09

let days = try db.query(type(Total), "
  select date(at) as day, count(*) as hits
  from events group by day order by day
")
// [Total{ day: 2026-12-08, hits: 1 }, Total{ day: 2026-12-09, hits: 1 }]
```

A query that may take too long, and readers side by side, each with its own connection:

```ant
let slow = db.get(type(int), slowQuery, ctx: Context.new(timeout: 100ms))
// Err{ error: Error{ message: "timeout", kind: null } }

try db.exec("pragma journal_mode = wal")
let counts = Parallel.map(paths, func(path: string, ctx: Context): Result[int | null, Error] {
  let own = try Db.open("app.db", readOnly: true)
  defer { own.close() }
  own.get(type(int), "select n from hits where path = ?", [path], ctx: ctx)
}, limit: 3)
```

What mistakes look like:

```ant
db.query(type(User), "select id from users")
// Err: no column for the field name of User
db.get(type(int), "select name from users")
// Err: row 1, column name: want int, got TEXT "Ada"
db.exec("insert into users (name) values (:name)", Map{ nmae: "x" })
// Err: no value for the parameter :name
db.exec("insert into users (id, name) values (1, 'again')")
// Err: constraint failed: UNIQUE constraint failed: users.id, with the kind Error.Exist
Db.open("missing.db", create: false)
// Err: open missing.db: no such file or directory, with the kind Error.NotExist
```
