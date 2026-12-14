---
status: accepted
date: 2026-12-14
decision-makers: maintainer
---

# Brotli copies are decompressed by the brotli program and reviewed

Supersedes [ADR-0028](0028-compressed-copies-and-module-scripts-are-scanned.md) in how a `.br` copy is handled; its
handling of `.gz` copies and of `.mjs`/`.cjs` scripts is restated here unchanged.

## Context and Problem Statement

Home Assistant's web server sends `x.js.br` or `x.js.gz` instead of `x.js` to a browser that accepts the encoding
(aiohttp's `FileResponse`), so the browser runs what the copy holds. ADR-0028 decompressed `.gz` copies and compared
them with their scripts, but rated every `.js.br`, `.mjs.br` and `.cjs.br` as `high` (`precompressed-unreviewable`):
the standard library has no Brotli decoder, and the Marketplace never writes such a copy, so one seemed to be planted.

That premise no longer holds. Integrations serve their own frontends from a static path, and a build tool commonly
writes a `.br` and a `.gz` next to each built file, because Home Assistant compresses nothing it serves from a static
path. A release of a widely used integration ships 240 scripts with both copies. Under ADR-0028 each `.br` is a `high`
finding, so Marketplace Guard refuses that release before it can load, although each copy holds exactly the script
next to it.

## Decision Drivers

* Scan what the browser receives, not only what the folder shows (as in ADR-0028).
* A copy that holds the script next to it is not a finding, whoever wrote it.
* A copy that cannot be reviewed stays `high`: the browser would run content no one has seen.
* Hostile input: decompressing must not run anything from the scanned folder, and a small copy that unpacks to
  gigabytes must not fill the memory.
* The image is built for amd64, aarch64 and armv7, and armv7 has no compiler
  ([ADR-0034](0034-hash-locked-scanners-and-no-execution-from-scanned-folders.md)).

## Considered Options

* Keep rating every `.br` as `high`, and let the operator allowlist such repositories.
* Install the `Brotli` package from PyPI, hash-locked in `requirements.txt`, and decompress in Python.
* Install Debian's `brotli` program in the image and run it on each copy, like bandit and pip-audit.
* Write a Brotli decoder in Python, in the repository.

## Decision Outcome

Chosen option: Debian's `brotli` program.

* `Dockerfile` installs the Debian package `brotli` (from the base image's Debian release, like `python3`), on every
  platform.
* `brotli_decompress()` in `scanner.py` writes the copy's bytes (read as a regular file, up to `MAX_SCAN_BYTES`) to a
  temporary file and gives it to `brotli --decompress --stdout` on standard input; the program never gets a path in
  the scanned folder. Its output is read up to `MAX_SCAN_BYTES` + 1 bytes and the program is stopped there; it is
  stopped as well after `BROTLI_TIMEOUT` (60 s). It reports a status: `ok`, `unreadable` (non-zero exit),
  `no-decoder`, `not-started` or `timeout`.
* A decompressed `.br` is treated like a `.gz`: the same bytes as the script next to it are quiet; otherwise it is a
  `high` finding `precompressed-differs` and its content is scanned as JavaScript; without a script next to it, the
  content is only scanned. More than `MAX_SCAN_BYTES` is the `too-large` finding, as for scripts.
* A `.br` that cannot be decompressed stays `high` (`precompressed-unreviewable`), and the finding says why: no
  program, not started, timeout, larger than `MAX_SCAN_BYTES`, or rejected by the program. A rejected stream is not
  `info` as a broken `.gz` is: a browser stops at the end of a Brotli stream and ignores what follows, while the
  program fails on it, and its exit code does not tell trailing bytes from a broken stream.
* Unchanged from ADR-0028: each `.js.gz`, `.mjs.gz` and `.cjs.gz` is decompressed up to `MAX_SCAN_BYTES`; a copy that
  differs from its script is `high` (`precompressed-differs`) and its content is scanned; one that does not decompress
  is `info` (`precompressed-unreadable`). `.mjs` and `.cjs` are scanned as JavaScript; the hash covers them, `.gz`,
  `.br` and HTML files.

The PyPI package would be hash-locked, but it has no armv7 wheel, and armv7 cannot build it. A decoder of our own
would be a large piece of parsing code for hostile input with no one else reviewing it. Allowlisting would switch off
the quarantine of every later update of such a repository, to accept copies that can be checked.

### Consequences

* Good, because a repository that ships Brotli copies of its own scripts is no longer refused for them, and a copy
  with other content is still found and scanned.
* Good, because the decoder is the reference implementation, the same that browsers use, from Debian's signed
  archive, and it runs outside the scanner's process: a decoder fault cannot reach the scanner's memory.
* Good, because the AppArmor profile already allows `/usr/bin` and still denies execution from the scanned folders.
* Bad, because the program is not hash-locked like the Python scanners; it comes with the base image's Debian
  release and its security updates.
* Bad, because each `.br` starts a process: 240 copies took a quarter of a second on an x86-64 machine, and take
  longer on a small board.
* Bad, because without the program (a development machine, a changed image) every `.br` is `high` again; the finding
  says that the program is missing.

### Confirmation

`TestPrecompressed` and `TestBrotliDecompress` in `marketplace_guard/tests/test_marketplace_guard.py`: a Brotli copy of
its script is quiet and is decompressed from its bytes; a different copy is `high` and scanned; a copy without a
script is scanned; each status that leaves a copy unreviewed is `high` with its reason; a copy above the limit is not
decompressed; the output is read only up to the limit, a program that does not finish is stopped, and a program that
cannot start is reported. With the program installed, a real copy is quiet, a changed script makes it `high`, a stream
that unpacks to 1 MiB is read only up to the limit, and broken, cut-off and trailing-byte streams are `unreadable`.

Accepted by the maintainer on 2026-12-14; implemented in pull request #56.
