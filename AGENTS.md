# AGENTS.md

## Cursor Cloud specific instructions

This repository (`haoel/leetcode`) is a **collection of standalone LeetCode solutions**, not a
buildable application. There is no package manager, lockfile, or build system. Each solution is an
independent file grouped by language under `algorithms/` (`cpp`, `java`, `python`), plus `shell/`
(bash), `database/` (MySQL SQL), and `scripts/` (maintainer tooling for generating the README).

All required toolchains are preinstalled in the Cloud image, so the update script is a no-op:
`g++`, `gcc`, `clang`, `java`/`javac` (JDK 21), `python3` (3.12), `bash`, `sqlite3`, `make`, `cmake`.

### How to run / "test" each language scope

- **C++** (`algorithms/cpp/**`): ~half the files contain a self-testing `int main`. Compile and run
  a single file directly, e.g.
  `g++ -std=c++17 -O2 -o /tmp/out algorithms/cpp/romanToInteger/romanToInteger.cpp && /tmp/out XL`.
  Some files use C++11/14/17 features — prefer `-std=c++17`. Files without `int main` are pure
  `Solution`-class snippets meant to be pasted into LeetCode and are not runnable on their own.
- **Java** (`algorithms/java`): only 3 problems, each with a JUnit test, using the committed
  `algorithms/java/junit-4.7.jar` (bundles hamcrest, so no extra deps). Each file declares a
  `package` matching its folder name. Compile + run, e.g. from `algorithms/java`:
  `javac -cp junit-4.7.jar -d /tmp/jb src/minStack/*.java`
  `java -cp /tmp/jb:junit-4.7.jar org.junit.runner.JUnitCore minStack.TestMinStack`.
- **Python** (`algorithms/python/**`): files are bare method snippets (e.g. `def f(self, A):`) with
  no `__main__` and no `print`. They are NOT directly runnable; to exercise one, `exec` the file and
  call the function with a dummy `self`, or paste it into a `Solution` class driver.
- **Shell** (`shell/*.sh`): LeetCode bash problems that read from a **hardcoded relative filename**
  (e.g. `file.txt`, `words.txt`). Run from a directory that contains that file:
  `cd /tmp && printf 'Line 1\n...\nLine 11\n' > file.txt && bash /workspace/shell/TenthLine.sh`.
  Scripts may print output for more than one alternative solution.
- **SQL** (`database/TripsAndUsers.sql`): written in **MySQL** dialect (backtick identifiers). It
  parses and runs under `sqlite3` for a quick check, but `COUNT(...)/COUNT(*)` does integer division
  in SQLite, so the decimal "Cancellation Rate" will read `0.0` — that is a dialect difference, not a
  bug. Use a real MySQL server for faithful results.

### Lint / build

There is no project-wide lint or build target (no `Makefile` setup target, no CI config). "Build"
means compiling an individual C++/Java file as shown above. `scripts/comments.sh` and
`scripts/readme.sh` are maintainer-only helpers; `comments.sh` needs the external `xidel` tool
(it auto-downloads it) and is not needed for normal development.
