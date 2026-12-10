# Packages

Draft 0.1 · December 2026

A package is a git repository of Ant files with an `ant.json` at its root, published by pushing a
version tag. A project lists the packages it uses in its own `ant.json`, each under a short name,
and imports them by that name. There is no registry, no account and no version range, and no code of
a package runs when it is fetched.

```sh
ant add github.com/ant-src/yaml                # under the name yaml
ant add yaml1:github.com/ant-src/yaml@1.2.0    # another major version, under its own name
ant add --dev github.com/someone/golden        # for test files only
```

```json
{
  "dependencies": {
    "yaml": "github.com/ant-src/yaml@2.0.1",
    "yaml1": "github.com/ant-src/yaml@1.2.0"
  },
  "devDependencies": {
    "golden": "github.com/someone/golden@0.3.0"
  }
}
```

```ant
import "yaml" Yaml                // the package's main file
import "yaml/schema.ant" Schema   // another file of it
import "./config.ant" { Config }  // a file of the project
```

What an import path means, which `ant.json` a file reads names through, and what a file of a package
may import are defined by the language (`ant-lang.md` section 10, Packages). This document covers
the rest: `ant.json`, versions and how one is selected, `ant.lock`, a script's pins, how a program
with packages is loaded, the commands that change a project, how a package is fetched, the store
that keeps it, its hash, a project's copy of its packages in `ant.vendor`, how a package's command
is run, and the packages that are built into `ant`.

## 1. Packages and `ant.json`

A **package** is a git repository with an `ant.json` at its root. Its **path** is the host and the
repository: `github.com/ant-src/yaml`, or `git.example.org/yaml` on a plain git server. A
**version** of it is a tag `v1.2.0`, written `1.2.0` everywhere in Ant; a prerelease is
`1.2.0-rc.1`. A repository holds one package, and a repository without an `ant.json` is not a
package: it is refused wherever it is fetched. `{}` is a complete `ant.json`.

| Field             | Value                                                                                |
| ----------------- | ------------------------------------------------------------------------------------ |
| `main`            | The library file that `import "name"` reads, as a path from the package root         |
| `bin`             | Command names mapped to script files, which `ant run path@version` runs (section 11) |
| `dependencies`    | Names mapped to `path@version`                                                       |
| `devDependencies` | The same, for test files                                                             |

The words above, exactly:

- **A path** is a host and one or more segments, joined by `/`, in ASCII. The host holds lower-case
  letters, digits, `-` and `.`, has a `.`, and starts with a letter or a digit. A segment holds
  letters, digits, `-`, `_`, `.` and `~`. Neither starts nor ends with `.`. Neither is a device name
  of Windows, alone or before a `.`, in any letter case: `con`, `prn`, `aux`, `nul`, `com1` to
  `com9`, `lpt1` to `lpt9`. Nor does a segment, or its part before the first `.`, end in `~` and
  digits, as a short name of Windows does. So a path has no `@`, `:`, space or `..`, and is safe in
  an address and as a directory. A port or a user name is not written in a path; git's own settings
  give them (section 7). The last segment does not end in `.git`, in any letter case. That ending
  belongs to the address, and with it one repository would have two paths (section 7). The error
  offers the path without it. A path whose first segment has no `.`, such as `yaml`, is not the path
  of a repository: `ant/` and one word is the path of a built-in package (section 12), and every
  other such path is reserved.
- **A version** is three numbers and an optional prerelease, `1.2.0` or `1.2.0-rc.1`, written and
  ordered as Semantic Versioning 2.0.0 says, with no `v` and no build part: `1.2.0-rc.1` is below
  `1.2.0`, and `1.10.0` is above `1.9.3`. Its tag is `v` and the version. Any other tag is not a
  version, `v1.2` and `v1.2.0+build` among them. A version of one number, as in `ant/image@1`, is
  that of a built-in package (section 12).
- **A name** starts with a letter and holds letters, digits, `_` and `-`, in ASCII. It has no `.`,
  `/` or `@`, so the first segment of a repository path is never a name. A command name in `bin` has
  the same form. `ant` is not the name of a dependency, and a dependency may also be named `ant/`
  and one word, which is the name of a built-in package (section 12).
- **A file,** in `main`, in `bin` and after a name or a pin in an import, is a path from the package
  root: segments joined by `/`, none of them empty, `.` or `..`. It has no `\` and no `:`, which
  Windows reads as parts of a path. No segment ends in a `.` or a space, and none, or its part
  before the first `.`, ends in `~` and digits: Windows reads those as another spelling of a name,
  `internal.` and `INTERN~1` as `internal`, which would let an import reach an internal file. The
  file in `main` is not internal: none of its directories is named `internal`, in any letter case
  (`ant-lang.md` section 10, Packages), since `import "name"` reads it from outside the package.
- **`ant.json`** is one JSON object in UTF-8. `main` is a string, and the other three fields are
  objects whose values are strings. A field or a name written twice is an error.
- **The size** of an `ant.json` is at most 1 MiB, 1,048,576 bytes as the file stores them, a byte
  order mark and carriage returns included. A larger project file is malformed, and the message says
  why: `the project file is malformed: it is larger than 1 MiB`. A package whose `ant.json` is
  larger is refused. A reader stops at the limit and does not trust a size it was told first, and an
  `ant.json` that is not a regular file, as a FIFO or a link to a device, cannot be read. Every tool
  reads the file whole, the language server and shell completion too, and the limit keeps that
  cheap.

And the rules for the file as a whole:

- A name appears once across `dependencies` and `devDependencies`, and so does a path with a line
  (section 2).
- A path is used as it is written, and letter case counts: `github.com/Ant-Src/yaml` and
  `github.com/ant-src/yaml` are two paths, though a forge may serve one repository under both. A
  program may not hold both (section 2).
- An unknown field is an error in the `ant.json` of the project at hand and is ignored in a
  dependency's, so a later field does not break an older `ant`.
- A dependency's `ant.json` is checked whenever it is read, at the fetch and from the store: `main`,
  `bin` and `dependencies` by the rules above. A package that fails is refused, as one with no
  `ant.json` is. The store is shared, and another `ant` may have stored a package that this one
  refuses. Its `devDependencies` are not read. Whether `main` names a file that exists is found at
  the import that needs it.
- The package's own version is not in the file. A tag says it, and a file that also said it could
  disagree.
- A command that changes the file writes it whole, in one form: two spaces of indentation, the
  fields in the order of the table, a field with nothing in it left out, the names of each object in
  byte order, and a newline at the end.

**Dev dependencies.** A name in `devDependencies` may be imported only from a test file
(`ant-lang.md` section 10, Tests). A test file is imported only by a test file of its own package,
so no file that another package can load reaches a dev dependency, and the `devDependencies` of a
dependency are never read or fetched.

## 2. Versions and selection

The **line** of a version is its major number, or `0.` and its minor number below 1.0: `1.2.0` and
`1.9.3` are line `1`, `0.3.1` is line `0.3`, `0.4.0` is line `0.4`. A prerelease is in the line of
its numbers, so `2.0.0-rc.1` is line `2`. Versions of one line are expected to be compatible. A
requirement `path@version` asks for at least that version in its line.

Selection walks the requirements from the project file. Each requirement reached brings in the
requirements of that package at that version. For each path and line, the highest version reached is
selected. This is Go's minimal version selection, applied per line.

1. It starts from the requirements of the project file, `dependencies` and `devDependencies` alike,
   or from the pins of a script (section 4).
2. For each version it reaches it reads that version's `ant.json`, once, and goes on to its
   `dependencies`. The file is read from the store, and the version is fetched first when the store
   lacks it.
3. It follows the requirements of a version that a higher one of its line replaces too. So the
   result does not depend on the order of the walk.
4. For each path and line it selects the highest version reached.

```
project    requires  yaml@1.2.0, httpx@0.4.1
httpx      requires  yaml@1.4.0
yaml has   1.2.0, 1.4.0, 1.9.0, 2.0.1

selected   yaml 1.4.0, httpx 0.4.1
```

- Nobody asked for `1.9.0`, so it is not taken. A version enters a program only when someone writes
  it in an `ant.json`, which is why a release published an hour ago cannot arrive by itself.
- The result depends only on the `ant.json` files, so two machines select the same and a deleted
  lock is written again the same, unless a tag was moved in between (section 9).
- Two lines of one package are two packages. A value of `Yaml.Node` from line `2` is not a
  `Yaml1.Node`.
- Two paths that differ only in letter case are refused in one program, with an error that names
  both. Otherwise one repository could enter a program twice, as two sets of types.
- To raise a dependency of a dependency, for a fix, add it to the project's own `dependencies`.

## 3. `ant.lock`

```
# ant lock v1
# requires 61a7971b…
github.com/ant-src/yaml 1.2.0 h1:Xq3bK…=
github.com/ant-src/yaml 2.0.1 h1:9fPzT…=
github.com/someone/golden 0.3.0 h1:u1Yc0…=
github.com/someone/textdiff 0.2.1 h1:Zk3qM…=
```

- The first line is `# ant lock v1` and names the format. A command that reads a higher number
  stops, with a message that asks for a newer `ant`.
- The second line is `# requires`, a space, and the digest of the requirements the lock was made
  from: those of the project file, or the pins of a script.
- Then one line per selected package: path, version, and the hash of its file tree (section 9).
  Fields are separated by one space. Lines are sorted by path in byte order, then by version. Every
  line ends with a newline, and the file holds nothing else: no blank line and no other comment. A
  built-in package has the word `builtin` in place of the hash (section 12).
- It holds no dependency edges, since each package's `ant.json` has them, and no dates, tool version
  or dev marker.
- It lies beside the project file and is committed. The `ant.lock` of a dependency is not read.
- Its size is at most 1 MiB, as for `ant.json` (section 1), which holds about 10,000 lines. A larger
  lock is malformed, `the lock is malformed: it is larger than 1 MiB`, and one that is not a regular
  file cannot be read. The limit holds for every lock: a project's, a script's, and a package's own
  when the package is the root.
- A project whose `ant.json` has no dependencies needs no lock, and `ant lock` then removes the
  file.

**The digest** says which requirements a lock answers:

1. Each requirement gives one line: its path, `@`, its version, and a newline. Both sections of the
   project file count. A name does not, and neither does the section. A pin of a script gives its
   path and its version, without the file that may follow.
2. The lines are sorted in byte order, and a line that repeats is written once.
3. The digest is the SHA-256 of the lines together, as 64 hexadecimal digits in lower case.

For the `ant.json` at the top of this document the lines are these, and the digest is
`61a7971b85f92a156f37699716c2ed36d58e7679f24732241babc44c053c4402`:

```
github.com/ant-src/yaml@1.2.0
github.com/ant-src/yaml@2.0.1
github.com/someone/golden@0.3.0
```

A lock is **in date** when both of these hold:

- It has one `requires` line, and that line is the digest of the requirements as they are now.
- No two lines have the same path and line, and no two paths differ only in letter case.

What follows from that:

- Both are checked from the two files alone, before anything is fetched. A requirement that was
  added, removed, raised or lowered by hand puts the lock out of date, and `ant lock` selects again.
  So a lock in date was selected for the requirements as they are, and a version that nothing asks
  for any more does not stay in use.
- A name may change, and an entry may move between the two sections, with no change to the lock.
- A lock that nobody edited has a line for every package a program can reach. When an import still
  finds no line for its path and line, a line below the version asked for, or a line that differs
  from a pin, the lock is out of date as well.
- `ant run`, `ant check`, `ant test` and the editor tools read it and never write it. In a project
  with dependencies and no lock, or a lock out of date, a program that imports a package does not
  load: a load error with status 2 whose message names `ant lock`, with the file for the lock of a
  script (section 5).
- A reader takes the package lines in any order, skips a blank line, and takes a line that ends in a
  carriage return and a newline, as a checkout on Windows may give, or a last line with no newline.
  A line that is neither one of the two `#` lines nor three fields makes the lock malformed. So does
  a format line that is not the first line or is written twice, and one whose number is not plain
  digits: `v01` and `v+1` name no format.
- A merge conflict is settled by keeping the lines of both sides and running `ant lock`. The four
  commands that write a lock (section 6) read only its package lines, for their hashes, and take any
  number of `requires` lines, so a lock with the lines of both sides is good enough for them. Two
  lines with one path and version and two hashes are an error that names both.
- A malformed lock stops the four commands too, with status 1. One with git's conflict markers left
  in is malformed: the markers are taken out by hand before `ant lock` runs.
- When both sides of a merge changed the requirements, both changed the `requires` line, and git
  reports a conflict in the lock even where the package lines merge. That is meant: the merged lines
  may not be what selection gives.

## 4. Scripts

A program with no project file pins its packages in its imports:

```ant
#!/usr/bin/env ant
import "github.com/ant-src/yaml@1.2.0" Yaml
import "github.com/ant-src/yaml@1.2.0/schema.ant" Schema
```

- The pins of the program's files are its requirements, and selection is the same. The program's
  files are the root and what it imports by relative path, at any depth.
- **A pin is exact.** The script runs the version it writes, so two pins of one path and line must
  agree. When a package of the program requires a higher version of that line, the script does not
  load. The error is at each import that writes the pin and names the version to write:
  `github.com/someone/httpx 0.4.1 requires github.com/ant-src/yaml 1.4.0: write @1.4.0`. A version
  in `ant.json` is a minimum, where the lock shows what was selected. A script may have no lock, so
  its source has to show it.
- A package that the script does not import itself, and gets through another, is selected as in a
  project.
- A package that is pinned reads names through its own `ant.json`, as in a project.
- It runs with no lock. The first run fetches, and later runs read the store. Nothing checks what
  that first fetch brings (section 9); a lock beside the script does.
- `ant lock tool.ant` writes `tool.ant.lock` beside the script, in the format of section 3, with the
  digest of the pins. When that file exists, a command that loads the script requires it to be in
  date and takes every package under the hash it gives. It is found beside the script's real path,
  so a symlink to the script finds it, and no command but `ant lock` writes it.
- In a program with a project file a pinned path is an error. Its message names the `ant.json` that
  was found and `ant add`. Versions then have one place.
- So a script with pins stops loading when an `ant.json` appears in its directory or above it.
  `ant add` in a directory of such scripts makes one project of them, and each then imports by name.

## 5. Loading a program

Every command that loads a program takes these steps before it reads a module of a package:
`ant run`, `ant check`, `ant test`, `ant dap` and the REPL fetch what is missing, and `ant lsp` and
`ant code` take the steps without fetching. None writes `ant.json` or a lock. `ant doc` and
`ant fmt` read one file and load no program.

1. **Read the program's own files:** the root and what it imports by relative path, at any depth.
   When none of them imports a package, the steps end here and the program loads whatever state the
   project is in.
2. **Find the project file** (`ant-lang.md` section 10, Packages). With one, the lock is the
   `ant.lock` beside it, which has to exist when the project file has dependencies. When an
   `ant.vendor` directory lies beside it too, that directory stands in for the store for this
   program (section 10). With none, the pins of the program's files are its requirements, and the
   lock is the file beside the script, when there is one (section 4).
3. **With a lock,** check that it is in date (section 3). Nothing is fetched for that. A package is
   then taken from the store when an import first needs it, under the version and the hash of its
   lock line. One that the store lacks is fetched at that point, and its tree must have that hash
   (section 9). From `ant.vendor` nothing is fetched.
4. **A script with no lock** selects (section 2), reading from the store and fetching what it lacks.
   Selection reads every version the requirements lead to, imported or not. A pin that it would
   raise is not a failure of this step: it is an error at the import, with the code `import`
   (section 4).

An import is then three lookups. A name gives a path and a line, through the `ant.json` of the
importing file's project or package. The path and line give a version, through the lock or the
selection. The version gives a directory of the store.

- **Only what is imported.** With a lock, a program fetches the packages its imports reach and no
  others. A run in production fetches nothing that only test files import, and `ant test` fetches
  those when a test file needs them. Selection is still one for both: the lock is the same file
  wherever the program runs.
- **A failure** of a step is a load error: status 2 from `ant run`, `ant check` and `ant test`. Its
  code is `missing-module`, since a module could not be had. It is reported once, about a file and
  with no position. The imports it leaves unresolved report nothing more. A fetch that fails is
  status 2 here, where a program did not load, and status 1 from the four commands that write a
  lock, where a command did not do its work (section 6).

  | Fault                                                                                       | The file it is about   |
  | ------------------------------------------------------------------------------------------- | ---------------------- |
  | The project's `ant.json` cannot be read or is malformed, or it has dependencies and no lock | That `ant.json`        |
  | The lock is malformed or out of date                                                        | The lock               |
  | A package the lock names cannot be fetched, does not match its line, or is refused          | The lock               |
  | The same of a package, in a script with no lock                                             | The script at the root |
  | The store holds several trees of a version that selection reads, in a script with no lock   | The script at the root |

- **A package is refused** when its repository has no `ant.json` or a malformed one, or its tree
  breaks a rule for file names (section 7).
- **Several trees.** A tag that moved leaves two trees of one version in a store (section 9). A lock
  says which is meant. A script with no lock does not load then, and the message names
  `ant lock file.ant`, which asks the server.
- **Once per run.** A command that loads many programs of one project, as `ant check` and `ant test`
  do, checks its lock once.
- **Programs apart.** `ant check` checks the files it is given together when they have the same
  project file. A script with pins is a program of its own, since two scripts may pin differently.
- **A fetch says so,** in one line on standard error: `ant: fetching github.com/ant-src/yaml 1.2.0`.
- **The language server does not fetch,** and `ant code` reads as it does. A package that the store
  lacks is the same error there, and its message names `ant check`, which fetches. The server shows
  a failure of a step on every import of a package in the open file, since a diagnostic about
  another file would not be seen.
- **The REPL** takes the steps at each input that imports a package, not when it starts, so a
  dependency added from another terminal is seen. A package that is loaded keeps its version for the
  session: an input that would change it is an error whose message names `:reset`. Started in a
  directory of a package in the store, it reads names as a file of that package at the root would.
- **A file of the store as a root,** as when an editor opens a dependency, is read as a file of its
  own package. Its project file is the package's `ant.json`, with unknown fields ignored, and its
  lock is the package's own `ant.lock`, when the tree holds one. Both sections of that `ant.json`
  are then read, as for any project file. The language server reports nothing for such a file. A
  lock there that is out of date is a load error whose message names no command, since none writes a
  lock in the store. A file of a project's `ant.vendor` as a root is read otherwise (section 10).
- **A host that gives a program its sources** as a file system, as an embedding program, the wasm
  build and the online editor do, takes the steps inside that file system and fetches nothing
  (section 10). A project there loads its packages from `ant.vendor`. The playground gives one file
  and has no packages: a name or a pinned path is `missing-module`, with a message that says
  packages cannot be loaded there.
- **A module given as text,** as an editor gives a file that is not saved, is placed by its path, as
  a file there would be. `ant.json`, a lock and `ant.vendor` are read from the disk, or from the
  host's file system.

## 6. Commands

| Command                                    | Does                                                                                |
| ------------------------------------------ | ----------------------------------------------------------------------------------- |
| `ant add [--dev] [name:]path[@version]...` | Adds or changes a dependency in the project file, selects, fetches, writes the lock |
| `ant remove name...`                       | Removes it and writes the lock                                                      |
| `ant update [name...]`                     | Raises the named dependencies, or all, to the highest release of their line         |
| `ant lock [file.ant]`                      | Selects again and writes `ant.lock`, or the lock of a script                        |
| `ant vendor`                               | Copies the trees of the lock into `ant.vendor` (section 10)                         |

- The first four are the only commands that write `ant.json` or a lock, and they are meant below by
  "the four commands". They do not write `ant.vendor`, which only `ant vendor` writes. The commands
  that load a program fetch what the program imports when the store lacks it, and change nothing
  (section 5).
- Each works on the project file of the current directory: the `ant.json` there or the nearest
  above. `ant add` creates `ant.json` in the current directory when there is none. It refuses to in
  the system's directory for temporary files, where the file would not be a project file
  (`ant-lang.md` section 10, Packages). `ant lock` with a file works on that script.
- In the store they change nothing, and nor in a tree of a project's `ant.vendor` (section 10). A
  command that is run in a directory of either, or `ant lock` with a file of either, is an error: a
  tree there holds what its package was published with (section 8).
- Each changes all or nothing. `ant.json` and the lock are written only after everything was
  selected and fetched, and when the second of the two cannot be written, the first gets back what
  it held. A file that is a link is changed where the link points, and a file that is there keeps
  its mode.
- Each prints what changed in the lock to standard output: `+ path version` for a line added and
  `- path version` for a line removed. A version that changed is one of each. The lines are in the
  order of the lock, by path and then version. A line never changes its hash alone, since a version
  that the lock names keeps it.
- Status is 0 on success and 2 for wrong usage: an unknown flag, a missing argument, or an argument
  that is not a name, a path or a version in form, as `ant add yaml` and `ant add host/x@v1.2` are.
- Status is 1 for any other failure: no project file where one is needed, a package that cannot be
  fetched or is refused, a name that is not a dependency, a version that has no tag.

**`ant add`** takes one or more of `[name:]path[@version]`.

- **Which entry.** With a name, the entry of that name is replaced, or a new one is added. With no
  name the command looks for the path in the project file:
  - With a version, it changes the entry that has this path and the version's line. When there is
    none and one entry has the path, it changes that one, which so moves to another line.
  - With no version, it changes the one entry that has the path.
  - When no entry has the path, it adds one, named by the last segment of the path.
  - When that name is taken or is not a name, or several entries could be meant, the command stops
    and asks for `name:`.
- **Which version.** A version that is written has to be a tag. With none:
  - An entry that has this path already gets the highest release of its own line, as `ant update`
    would give it. So adding a package a second time never changes its line, and
    `ant add path@2.0.0` is how an entry moves to line `2`.
  - Any other entry gets the highest release among the repository's tags.
  - Where there is no release, the highest prerelease stands in for it.
- A change that would give one path and line two names is refused, with a message that names the
  entry that has it. To rename an entry, remove it and add it again.
- The entry goes to `devDependencies` with `--dev` and to `dependencies` without, and leaves the
  other section.

**`ant remove`** takes names of the project file and removes their entries.

**`ant update`** takes names of the project file, or none for every entry.

- For each it reads the tags and writes the highest release of the entry's line, or the highest
  prerelease when the line has no release.
- It never lowers a version and never changes line. `ant add path@2.0.0` does.
- Only the project's own entries are raised. A dependency of a dependency stays at the minimum that
  is asked for.

**`ant lock`** selects again and writes `ant.lock` beside the project file, or `file.ant.lock`
beside the real path of a script. When nothing is required it writes no file and removes one that
exists. A file that has a project file above it is not a script of its own: `ant lock file.ant` is
then an error whose message names `ant lock`. For a script, an error of its pins stops the command
with status 1 and no lock is written: two pins of one line that disagree, or a pin that selection
would raise (section 4).

**The hash of a lock line** is found the same way by all four:

1. A version that the lock already names keeps its hash. The store has to hold that tree, or the
   project's `ant.vendor`, or the fetch has to bring it. A tree that only `ant.vendor` holds is read
   from there, so a checkout whose `ant.vendor` is whole can change its lock while the server of a
   package is down.
2. Otherwise, when the store holds one tree of the version, its hash is written.
3. When the store holds none, the version is fetched and the hash of what came is written.
4. When the store holds several, the tag has moved. The version is fetched again, the hash of what
   the server serves now is written, and a warning on standard error names the hashes.

A version that selection reads and does not select gets no line, so no hash binds it. The four
commands read its `ant.json` from the tree that the rules give. When that is rule 1 and the fetch
brings another tree, the command reads the `ant.json` that came and goes on, and the tree does not
enter the store. It is a failure only when the version is selected after all.

When the project has an `ant.vendor` and the lock that a command wrote names a tree that the
directory lacks, the command says so on standard error, one line for each:
`ant: ant.vendor lacks github.com/ant-src/yaml 1.4.0: run ant vendor`.

## 7. Fetching

A package is fetched from its repository with the `git` command. It is the same from every git
server: a forge, a company's own, or a plain one with no web pages. Ant lists the tags, fetches the
one tag, and reads the committed files itself:

```sh
# The tags. Every fetch starts here.
git ls-remote -q --tags --refs --end-of-options $url

# One version, into an empty repository of its own.
git init -q --bare --object-format=$format $dir
git -C $dir fetch -q -f --depth=1 --no-tags --end-of-options $url refs/tags/v$version:refs/tags/v$version

# Its files as they are committed: the list, then the bytes of each.
git -C $dir ls-tree -r -z --full-tree --end-of-options refs/tags/v$version
git -C $dir cat-file --batch
```

- **The address** `$url` is `https://` and the path: `git.example.org/yaml` is fetched from
  `https://git.example.org/yaml`. The first command settles it. `git ls-remote` runs at that address
  and, when it fails there, once more with `.git` at the end. When neither answers, the fetch fails
  with the first failure, so a path that names no repository, or a login that is refused, costs two
  short runs of `git`.
- **Tags.** A tag `v1.2.0` is the version `1.2.0`, and a tag that is not a version is ignored. Every
  fetch reads the list. So a version that has no tag is an error that says so, before anything is
  fetched. Only `ant add` with no version and `ant update` choose a version from the list.
- **Once per package.** The address and the list are kept for a package until the command ends, so
  several versions of one package cost one listing. The REPL keeps them for one input.
- **The repository** `$dir` is a new directory under `tmp` in the store. `$format` is `sha1` when
  the ids that came with the tags have 40 digits and `sha256` when they have 64. It is written out,
  since a default in the user's git settings would otherwise decide, and a fetch into a repository
  of the other format fails.
- **One commit, or all.** `--depth=1` fetches the one commit of the tag. A plain server that only
  serves files cannot do that, so when that fetch fails, Ant runs it again in the same repository
  without `--depth=1`. The tree is the same. When both fail, the second failure is reported.
- **Credentials are git's.** Ant asks for none and keeps none. A private repository is fetched with
  what `git` on the machine already uses: a credential helper, a `.netrc`, or SSH in place of HTTPS
  through `url.<base>.insteadOf`.
- **Settings are the user's and the system's.** Git does not read the settings of a repository
  around the current directory. They would apply to the listing of the tags and not to the fetch,
  and a directory that was unpacked from somewhere may hold a repository that is not the user's. Ant
  sets `GIT_DIR` for every run: to `$dir`, or before there is one to a path that is no repository.
  The variables that say where a repository's parts are, as a git hook sets them for its own, are
  not passed on.
- **Prompts.** Git's own are off, so a login that is refused is an error and not a question: Ant
  sets `GIT_TERMINAL_PROMPT=0` and `GCM_INTERACTIVE=never`, each where the user has not set it.
  Where the user's settings fetch through `ssh`, it may still ask for a passphrase or about a host
  it has not seen. Ant leaves `ssh` to the user's settings: a setting of Ant's would replace the
  user's own `core.sshCommand`.
- **Nothing is checked out.** The tag is fetched into an empty repository with no working tree, its
  files are read from there, and the repository is deleted. Submodules are not fetched.
- **`git` has to be installed** where a package is fetched, and is not needed to run from the store.
  Without it, a fetch is an error whose message names `git`. When `git` fails, the message holds the
  package, the version and what `git` wrote to standard error.
- **The tree.** The package is the files that the tag's commit holds, each with the bytes git stores
  for it. `git ls-tree` lists them and `git cat-file` gives the bytes, and neither reads a setting
  or an attribute. So nothing on a machine and nothing in the repository changes what a version
  holds: no `export-ignore` or `export-subst`, no rule for line endings, no filter. A file kept with
  Git LFS is the small pointer file that is committed.
- **Regular files only.** They are the entries of mode `100644` and `100755`. A symlink (`120000`)
  and a submodule (`160000`) are left out. The mode is not kept: a file of the store is not
  executable.
- **File names.** A tree is refused whole when a machine could not hold it. A file's path has to be
  one that every system can write, by Go's rule for a file of a module (`module.CheckFilePath` of
  `golang.org/x/mod`). Each segment holds letters of any script, digits, spaces and
  `!#$%&()+,-.=@[]^_{}~`, does not end in `.`, and is not a device name of Windows. Nor does a
  segment end in a space, which Windows drops. And no two paths, of a file or of a directory, may be
  the same to a disk that does not tell case apart, which could not hold both: equal by Unicode's
  canonical caseless matching, as `Lib.ant` and `lib.ant` are, and `straße.ant` and `strasse.ant`. A
  package that one machine can store, every machine can.
- **No `.git`.** A tree is refused as well when a segment of a path in it is `.git`, in any letter
  case. Git commits no such path, and a repository can still be made to hold one. Git run in a
  directory of the store would take it for a repository and run what its settings name.

What fetching directly means:

- Nobody stands between a project and its packages. No service but the repository's own server sees
  which paths a machine asks for, and a fetch makes no public record.
- The owner of a repository can move a tag, delete it, or delete the repository. The lock catches a
  moved tag (section 9). A deleted one cannot be fetched by a machine whose store lacks it.
- A server that is down stops a first fetch.
- Every machine that fetches needs `git`, also a container image that otherwise holds only `ant`.
- A browser cannot fetch a package.

## 8. The store

`ANT_STORE`, or `ant/store` in the directory `Os.cacheDir()` gives. It holds one directory per
package version, named by path, version and tree hash, with the files of the package:

```
github.com/ant-src/yaml@1.2.0-5ead7b3c…/
  ant.json
  yaml.ant
  schema.ant
```

- **The name** of a directory is the path, `@`, the version, `-`, and the hash as 64 hexadecimal
  digits in lower case: the SHA-256 that the `h1:` form holds in base64 (section 9). The segments of
  the path are directories above it.
- **Entry.** The files are written, as `git` gives them, into a new directory under `tmp` in the
  store. Each file is created new and never over one that is there, so a tree that the disk cannot
  hold as it is fails here. The tree is hashed from the same bytes, not read back from the disk, and
  the hash is compared with the lock when a lock names the version (section 9). A tree that does not
  match is dropped and never enters the store, and so is a package that is refused (section 5). Then
  the files are made read-only and the directory is renamed into place. When another process got
  there first, the rename fails and the new directory is dropped.
- **Trusted.** A directory that is there is whole and holds what its name says. It is not hashed
  again.
- **Read in place.** The loader reads a package from the store. A project has no links into it, and
  a copy only when it asks for one with `ant vendor` (section 10).
- **By hash.** The same version with other content would be another directory, so one cannot stand
  in for the other. The trees of a version that the store holds are the directories whose names
  differ only in the hash.
- **Letter case.** In a directory name an upper-case letter of a path or of a version is written as
  `!` and the lower-case letter: `github.com/!ant-!src/yaml@…`. Two spellings of a path stay apart
  on a disk that does not tell case apart.
- **Read-only files.** An editor that opens a dependency cannot change it for every project.
  Directories stay writable, so the store is deleted with `rm -rf`, and deleting it is always safe.
- **`tmp`.** A fetch that is killed leaves its directory under `tmp`. Before a fetch makes its own,
  it removes the entries of `tmp` whose time of last change is more than a day ago. A failure to
  remove one is ignored and never fails the fetch, and an entry that another process removed first
  is no failure. The files there may be read-only, so a directory is made writable before what it
  holds is removed. Only a fetch does this: a command that never fetches leaves `tmp` as it is. A
  fetch that waits more than a day, as on a prompt of `ssh`, may lose its directory to another fetch
  and then fail; running it again is the repair.
- Nothing else is removed from the store by itself.

## 9. Integrity

The hash of a package is SHA-256 over the sorted list of each file's SHA-256 and its path from the
package root. It is the algorithm of Go's `h1:` hash and is written the same way. It is a hash of
the tree, not of an archive, whose bytes a forge may change. So it does not depend on how the tree
was fetched. And the tree is the committed files (section 7), so it does not depend on the machine
either.

Exactly:

1. Each file of the tree gives one line: the SHA-256 of its bytes as 64 hexadecimal digits in lower
   case, two spaces, its path from the package root with `/` between segments, and a newline.
2. The lines are sorted by path, in byte order.
3. The hash is `h1:` and the SHA-256 of the lines together, in standard base64 with its padding.

File modes and empty directories do not count. This is `dirhash.Hash1` of `golang.org/x/mod`, given
each path as it is, with no module name before it. A tree to test with:

| Path        | Bytes                                  |
| ----------- | -------------------------------------- |
| `ant.json`  | `{}` and a newline                     |
| `lib.ant`   | `export let answer = 42` and a newline |
| `lib/a.ant` | `export let name = "a"` and a newline  |

```
ca3d163bab055381827226140568f3bef7eaac187cebd76878e0b63e9e442356  ant.json
f22fbe54de1f9cabcf2760f9686b1cf50bd165d7cda4c99a70cb2245014622e0  lib.ant
3f446a071614278c2fb9344b2de454869abb9c4cbdce0ddee5677b70976f4237  lib/a.ant
```

Its hash is `h1:AO1yx/v9C3zBo5RDHQ26HmitS7tF3n56nJOYdBN/nEU=`, and as version `1.0.0` of
`example.test/lib` its directory in the store is
`example.test/lib@1.0.0-00ed72c7fbfd0b7cc1a394431d0dba1e68ad4bbb45de7e7a9c939874137f9c45`.

A tree that changed under an existing version is caught in two places:

1. **The project.** The lock line does not match, and the package is refused.
2. **The machine.** The store directory is named by the hash.

Nothing catches it the first time a version is fetched. `ant add`, `ant update` and a script with no
lock record what the server serves at that moment, so two people who add the same version on
different days get the same tree only if the tag did not move in between. A machine that meets both
trees has two directories for the version in its store. There a script with no lock is refused until
`ant lock` writes one, and the commands that write a lock ask the server again and warn (section 6).

One more gap is left open. The lock holds a hash for each selected version and for nothing else, but
selection also reads the `ant.json` of versions that a higher one replaces (section 2). When the tag
of such a version moves, `ant lock` on a machine whose store lacks it may select otherwise: a
package raised or lowered within its line, a line added or dropped. Each shows in the diff of the
lock, and a run with a lock in date is not touched, since it reads only what the lock names.

## 10. `ant.vendor`

```sh
ant vendor
```

```
ant.json
ant.lock
ant.vendor/
  .gitattributes
  github.com/ant-src/yaml@1.2.0-5ead7b3c…/
    ant.json
    yaml.ant
```

`ant vendor` copies the tree of every line of the lock into `ant.vendor`, beside the project file.
The directory is committed with the project, or built into an image or a binary. A project that has
it loads its packages from there, with no store, no `git` and no server.

**The command.**

- **The layout is the store's** (section 8): one directory for each lock line, named by the path,
  `@`, the version, `-` and the hash as 64 hexadecimal digits, with the segments of the path as
  directories above it and an upper-case letter written as `!` and the lower-case one.
- **What it needs.** The project file of the current directory, found as the four commands find it
  (section 6), and a lock in date. A lock that is missing or out of date is an error with status 1
  whose message names `ant lock`. A project whose `ant.json` has no dependencies has no lock
  (section 3) and needs none here: it has no tree, so the command removes every tree and
  `ant.vendor/.gitattributes`, which leaves no `ant.vendor` unless other files are in it. A script
  with pins has no `ant.vendor`.
- **Where it runs.** As the four commands, it changes nothing in the store or in a tree of an
  `ant.vendor`, and says so with status 1.
- **Which trees.** Every line of the lock, those that only test files reach too, since the lock does
  not tell them apart. A line of a built-in package has no tree, and nothing is copied for it
  (section 12).
- **Where a tree comes from.** A directory that is there is kept when it is whole: it holds only
  regular files and directories, its files have the hash of its name (section 9), and it holds no
  other file, such as a `.DS_Store`. Otherwise it is removed, and the tree is taken from the
  machine's store, fetched into it first under the hash of the line when the store lacks it. So on a
  checkout whose `ant.vendor` is whole, the command reads no store and no server.
- **Entry.** A tree is written under `ant.vendor/tmp` and renamed into place, as a tree enters the
  store. Its files are not made read-only: git does not keep that, and a later run has to remove
  them. `ant.vendor/tmp` is removed whole when the command starts and when it ends, so what a killed
  run left is gone after the next. Two runs at once in one project are not supported.
- **What it removes.** A directory at a tree's place that has the form of a tree's name and that no
  lock line names, and a directory that is then left empty. The search does not go below a tree's
  directory, so a tree that holds an `ant.vendor` of its own keeps it. It removes no other file.
- **`ant.vendor/.gitattributes`** is written at every run with the one line
  `* -text -filter -ident -working-tree-encoding`, and a file that was there is replaced. Without it
  git may rewrite line endings or run a filter that the project's own `.gitattributes` names, and
  the text of a string that spans lines would differ between machines.
- **Warnings,** one line on standard error for each tree it writes that holds a file that git or Go
  would read: a `.gitattributes`, which wins over the one above in git, so a checkout may change the
  tree's line endings; a `.gitignore`, which keeps files of the tree out of the project's commit;
  and a `go.mod`, which makes the tree a Go module of its own that `go:embed` does not enter. The
  tree is not changed, since its hash covers the file. A tree that is kept is not looked at again.
- **Output.** `+ path version` for a tree that was written and `- path version` for one that was
  removed, in the order of the lock. A run that changes nothing prints nothing, and replacing
  `.gitattributes` with the same bytes is no change. So the check that `ant.vendor` holds what the
  lock names, and that nobody edited it, is to run `ant vendor` and see that it prints nothing.
- Status is 0 on success, 2 for wrong usage, as an argument is, and 1 for any other failure.

**Loading.** When an `ant.vendor` directory lies beside the project file (section 5, step 2), it
stands in for the store for that program:

- A package is taken from `ant.vendor` under the version and the hash of its lock line. The
  machine's store is not read and nothing is fetched. `ANT_STORE` does not count. `ant.vendor` may
  be a link, as the store's directory may.
- A tree that `ant.vendor` lacks is a fault about the lock, with the code `missing-module` and a
  message that names `ant vendor`. A tree that is there and cannot be read names it too: a missing
  or malformed `ant.json` is a fault about the lock, and a file that an import names and the tree
  lacks is an error at the import, as from the store.
- A tree that is there is trusted and not hashed again, as a tree of the store is. A file that was
  edited, added or turned into a link is not noticed at a load; `ant vendor` notices it, and writes
  the tree again.
- A module of it is a module of its package as one from the store is: the same identity, the same
  name in a trace, the same containment, the same rule for test files, and no warnings. A loaded
  package is the same package when its path, version and hash are, wherever its directory is, so the
  REPL keeps it after `ant vendor` moves it.
- **A file of `ant.vendor` as a root,** as when an editor or the REPL opens it. A file is in
  `ant.vendor` when its path is `<dir>/ant.vendor/<path>@<version>-<hash>/…` and `<dir>` holds a
  project file. That is decided from the path, before the project file is looked for, so the tree's
  own `ant.json` is not taken for one. The file is then read as it is when the project's program
  imports it: names through its package's `ant.json`, `dependencies` only, and versions through the
  project's lock. The language server reports nothing for such a file.
- **A package's own `ant.vendor`** is read when the package is the root, as its lock is (section
  11). So `ant run path@version` of a package that was published with one fetches one tree, and one
  hash covers everything it runs. A file belongs to the innermost tree that holds it. The
  `ant.vendor` of a dependency is not read, as its lock is not.
- **Commands that walk a directory,** as `ant check .`, `ant test .` and `ant fmt .`, and the
  language server's view of a workspace, skip an `ant.vendor` that lies beside a project file. Named
  itself, it is walked.

**A host with a file system.** A Go program that embeds Ant gives a program its sources with
`ant.WithFS`, an `fs.FS`. The steps of loading (section 5) then run inside that file system:

- The project file is the `ant.json` in the directory of the root module or the nearest above. The
  search starts at the directory of the root's path as the `fs.FS` names it, and stops after `.`,
  the root of the file system. The rule for a temporary directory does not apply. The lock and
  `ant.vendor` lie beside the project file, and all three are read from the `fs.FS`, under the
  limits of 1 MiB.
- With `ant.vendor`, the program loads as from the disk, and its own files follow the rules of a
  project, as the one for internal files (`ant-lang.md` section 10, Packages). With a project file
  and no `ant.vendor`, an import of a package is `missing-module` with a message that names
  `ant vendor`. With no project file, it is `missing-module` with a message that says packages
  cannot be loaded there.
- Nothing is fetched, and `ant.WithStore` does nothing beside `ant.WithFS`. A program that gives
  only `ant.WithFS` links nothing that fetches. A script with pins cannot be loaded this way.
- A Go program embeds the directory with `//go:embed all:app`. Without `all:` Go leaves out a file
  whose name begins with `.` or `_`, and a package may hold one. Every name in a tree passes Go's
  rule for a file of a module (section 7), which admits none of the characters `go:embed` refuses.
- The wasm build passes `ant.json`, `ant.lock` and the files of `ant.vendor` of a folder to the
  loader, to the language server and to the debugger. The online editor gives them from the folder.
  It cannot write `ant.vendor`, since it has no `git`.

What it costs:

- Every file of every package of the lock is in the project's repository, tests and docs too, under
  directory names with 64 hexadecimal digits. A raised version shows as a tree removed and a tree
  added.
- A change takes two steps, `ant add` and then `ant vendor`. Until the second, a program that
  imports the new package does not load.
- A tree that is edited is not noticed by a load. `ant vendor` notices it, and writes the tree
  again.

## 11. Running a package

```json
{ "main": "serve.ant", "bin": { "serve": "cli.ant" } }
```

```sh
ant run github.com/ant-src/serve@1.2.0 --port 8080    # its one command
ant run github.com/ant-src/serve@1.2.0/cli.ant        # any script of it, by path
ant run github.com/ant-src/serve@latest               # the highest release
```

`ant run path@version` runs a script of a package with no project around it. `main` is a library and
`bin` names scripts, since a script cannot be imported and one file cannot be both.

- **The argument.** An argument of `ant run` whose text before its first `@` is a package path
  (section 1) names a package: the path, `@`, a version or the word `latest`, and either nothing or
  `/` and a file of the package. A version that is not in the form, as `v1.2.0` or `1.2`, is status
  2 with a message that states the form. Anything else is a file. A file on the disk whose path has
  the form of a package is run by writing it as `./github.com/…`. An argument that is a package path
  with no `@`, where the disk has no such file, is status 2, and the message offers `@latest`.
- **`latest`** is read only here, with a file or without. It lists the tags and takes the highest
  release, or the highest prerelease when there is no release, as `ant add` with no version does. So
  it asks the server on every run, and a version that is written does not.
- **Which file.** With a file, that file of the package. With none, the package's one `bin` entry. A
  package with no `bin` has no command: the error says so, and names `main` as a library when there
  is one. With several entries the error lists each name with its file, and one is run by its file.
- **Which tree.** By rules 2 to 4 for the hash of a lock line (section 6). When the store holds one
  tree of the version, it is run. When it holds none, the version is fetched. When it holds several,
  the tag has moved: the version is fetched again, what the server serves now is run, and a warning
  names the hashes. Nothing outside the package records its hash, so the first fetch is trusted as
  that of a script with no lock is (section 9).
- **The program.** The file is the root, and it is a file of the store as a root (section 5): it
  reads names through the package's `ant.json`, both sections. Its lock is the package's own
  `ant.lock`, when the tree holds one, and its store is the package's own `ant.vendor`, when the
  tree holds one (section 10). Both are inside the package, so its hash covers them. With no lock it
  selects, as a script with no lock does, and a version of a dependency with several trees in the
  store is treated as the package's own is under Which tree: fetched again, with a warning.
- **`Os.program()`** is the argument as it was given: `github.com/ant-src/serve@1.2.0`, or
  `github.com/ant-src/serve@1.2.0/cli.ant`.
- **The current directory** is the user's, as for any script. Its project file, its lock and its
  `ant.vendor` are not read.
- **Arguments** after the package go to the program, as after a file.
- **Failures** before the program runs are status 2, as for a file that cannot be loaded: a package
  that cannot be fetched or is refused, a version that has no tag, a file that the package does not
  hold, a package with no command or with several.
- Only `ant run` takes a package. `ant check`, `ant test` and the `#!` line take files. An argument
  in the form of a package after `ant` with no command, as
  `ant github.com/ant-src/serve@1.2.0/cli.ant`, is status 2 with a message that names `ant run`.
- A built-in package has no command: `ant run ant/image@1` is status 2 with a message that says so
  (section 12).

What it costs: `latest` asks the server on every run and runs a release that nobody read. And a
package that is run has more trust than a dependency: its own lock and its own `ant.vendor` are
read, where those of a dependency are not.

## 12. Built-in packages

```sh
ant add ant/image
```

```json
{ "dependencies": { "ant/image": "ant/image@1" } }
```

```ant
import "ant/image" { Image }
```

A **built-in package** is a package written in Go and compiled into the `ant` command, as the
standard library is. Unlike the standard library it is not in the prelude: a program imports it,
under a name, at a version. Nothing is fetched for it. It is not in the store and has no hash, so a
program whose packages are all built in needs no network and no `git`, also on its first run. The
built-in packages of `ant` each have a document of their own: `ant/image` has `image.md`, and
`ant/sqlite` has `sqlite.md`.

The words, exactly:

- **A path** of a built-in package of `ant` is `ant/` and one word: a lower-case letter, then
  lower-case letters and digits, as `ant/image`. `ant` has no `.`, so the path is never that of a
  repository. Every other path whose first segment has no `.` is reserved, and is refused wherever a
  path is read.
- **A version** of a built-in package is one number, in digits, with no sign and no zero before
  another digit: `ant/image@1`, `ant/image@12`. A requirement is for a built-in package when its
  version is one number, and for a repository when it is three (section 1). A path under `ant/`
  takes only one number: `ant/image@1.0.0` is an error.
- **The line** of such a version is the version. So two versions of a built-in package are two
  packages, as two lines of any package are (section 2).
- **A name** in `ant.json` may be `ant/` and one word. Such a name stands only for the built-in
  package of that path: `"ant/image": "ant/sqlite@1"` and `"ant/image": "example.com/image@1.0.0"`
  are errors. `ant` alone names no dependency, so `import "ant/image"` never reads as the file
  `image` of a dependency named `ant`. A built-in package may take a plain name too, as
  `"image1": "ant/image@1"`, so that two versions can stand side by side.

What a built-in package is to a program:

- **One module.** The package is a declaration file (`ant-lang.md` section 10, Declaration files)
  inside the host, and a Go function for each `func` in it. The declarations of the file are the
  exports of the module. `ant check`, `ant doc` and an editor read the file from the host, as they
  read `prelude.d.ant`. It has no other file: a file after its name or after its pin is an error. It
  has no `ant.json`, so it requires nothing, and no `bin`, no test file and no internal file.
- **In `ant.json`.** A built-in package is required as any package is, in `dependencies` or in
  `devDependencies`, by a project or by a package. A file of a package imports it by the name its
  own `ant.json` gives.
- **Selection.** Its requirement is walked as any other and brings in no further one (section 2).
  The line is the version, so the version that is asked for is the one that is selected. A program
  may not hold one path both as a built-in package and as a repository, which only a path with a
  host could be: the error names both versions.
- **In the lock.** It has a line as any package, so the lock lists everything the program requires.
  The line has the word `builtin` in place of the hash:

  ```
  ant/image 1 builtin
  github.com/someone/thumbs 0.2.0 h1:Zk3qM…=
  ```

  A line has `builtin` when its version is one number and a hash when it is three, and a line with
  the one and not the other makes the lock malformed. The digest counts the requirement as any
  other, by the line `ant/image@1`, and a lock is in date by the same two rules (section 3).

- **Loading.** A line of a built-in package is never fetched, and is not looked for in the store or
  in `ant.vendor`. An import that reaches it binds the module from the host that runs the program.
  When the host has no such package at that version, the import is an error with the code
  `missing-module`, whose message names the versions of the package that the host has:
  `cannot import "ant/image": the host that runs the program has no built-in package ant/image@2; it has ant/image@1`.
  Only the imports that reach the package report it, so a lock with such a line does not stop a
  program that never imports it.
- **Identity.** The module is identified by the package's path and version. Two names for it are one
  module and one set of types, and two versions are two.
- **Scripts.** A program with no project file pins it as any package:
  `import "ant/image@1" { Image }`. Nothing is fetched, and the version says which API the script
  was written for. A bare `import "ant/image"` in such a program is an error whose message offers
  the pin with the highest version the host has. In a program with a project file the pin is an
  error, as for any package (section 4).
- **What a version holds** grows with releases of Ant, as the prelude does. A function added to
  `ant/image@1` changes no number, and nothing records which release of Ant a program needs. A
  program that uses a function added later fails on an older `ant` as any use of an unknown member
  does: in `ant check`, and under `ant run` when the line runs.
- **Compatibility.** A built-in package of `ant` starts at version 1. From version 1 on, a version
  never breaks: a release of Ant only adds to it. A changed API is the next version, and the binary
  carries both, so a project moves when it chooses and can hold both until then, each under its own
  name. A version from 1 on leaves the binary only with a major release of Ant. Version 0, which a
  host may give a package of its own, makes no promise: its API may change with any release of the
  host.

The commands:

- **`ant add ant/image`** names the entry by the path, `ant/image`, where a repository's entry is
  named by its last segment, and writes the highest version that this `ant` has. With a version, as
  `ant add ant/image@1`, this `ant` has to have that one. A name before the path gives a plain name,
  as `ant add image1:ant/image@1`. A package that this `ant` does not have is a failure with status
  1 whose message names the versions it has, when it has any.
- An entry that has the path already keeps its version when none is written, as an entry of a
  repository keeps its line. `ant add ant/image@2` moves it.
- **`ant remove`** takes the name, `ant remove ant/image`.
- **`ant update`** changes nothing for a built-in package, named or not, and asks no server about
  it: its version is its line.
- **`ant lock`** writes the line and does not ask whether this `ant` has the package. So a lock is
  the same whichever `ant` writes it, and a load says what is missing.
- The lines that a command prints for what changed are the same: `+ ant/image 0`.
- **`ant vendor`** copies nothing for the line, and does not count it as a tree: a project whose
  lock has no other line has no tree, as one with no dependencies (section 10). A command that
  writes a lock prints no `ant.vendor lacks` line for it (section 6).
- **`ant run ant/image@1`** is status 2:
  `ant/image@1 is a built-in package, which has no command: a program imports it`. So is
  `ant run ant/image` where the disk has no such file, and either argument after `ant` with no
  command.
- **`ant doc ant/image`** prints the package's doc and its declarations, and with a name after it
  one declaration (`doc.md`).

**Other hosts.** A built-in package belongs to the host that runs the program.

- A Go program that embeds Ant has no built-in package until it adds one with `ant.WithPackage`,
  those of the `ant` command too: embedding Ant links no package that the host did not ask for.
- A host can build in packages of its own, under a path with a host name that it owns, in the form
  of section 1, and a version of one number: `example.com/db@1`. `ant` does not have such a package.
  A program that imports one loads only in its host, `ant add` refuses it, and `ant lock` writes its
  line, so the project file of such a program is written by hand.
- A host that gives a program no store of packages and no file system of sources still binds a
  pinned import of a built-in package that it has. A name needs a project file, which such a host
  does not read (section 5).
- A host that gives the sources as a file system reads a project there (section 10), and binds the
  built-in lines of its lock from what the host has. A program there with no project file may pin
  built-in packages, and nothing else.
- The wasm build, the online editor and the playground have no built-in package.
