---
title: "libpgdump 3.0 reads Postgres dump archives in about 2.4 MB of memory"
description: "A Rust library for Postgres dump archives now processes one entry at a time instead of loading everything. The author's benchmark is small, and the release has breaking changes."
pubDate: 'Dec 14 2026 09:00'
imageHeadline: '2.4 MB peak memory vs 21-27 MB'
imageTag: 'Postgres'
imageExpression: 'squint'
heroImage: '../../assets/post-images/libpgdump-3-streams-archives-in-2-4-mb.png'
imageTheme: 'blue'
---

[Gavin M. Roy announced updates to six PostgreSQL tools](https://www.postgresql.org/about/news/postgres-19-support-added-to-pglifecycle-pgfmt-libpgfmt-libpgdump-postgres-lsp-and-tree-sitter-postgres-3469/) on Dec 14, all adding PostgreSQL 19 support. The one with a mechanism worth reading about is libpgdump 3.0, a Rust library for reading and writing PostgreSQL custom, directory, and tar dump archives.

## What changed

Before 3.0, working with an archive meant loading it. Version 3.0 adds `ArchiveReader` and `ArchiveWriter`, which process archive data one entry at a time, without holding the entire archive's data in memory. Custom and tar archives can also be read from stdin or a pipe and written to stdout. The release credits Nick Crews with proposing streaming support.

## The number

In a benchmark streaming 14.6 MB of data, peak memory use was approximately 2.4 MB, compared with 21 to 27 MB when loading the archive into memory.

That is the author's own benchmark, and the post gives no more detail on the method. The test archive is also small. The in-memory figure is larger than the data itself, so loading costs more than the file size, but the post does not say how either number scales to a multi-gigabyte dump. What the design suggests is that streaming memory depends on entry size rather than archive size. That is my reading, not something the post measures.

## Other fixes in the same release

- PostgreSQL 19 support.
- Custom archives produced through a pipe are now read correctly.
- Validation of damaged archives is better.

## Breaking changes

If you use the library, 3.0 is not a drop-in upgrade:

- Matches on `ObjectType` outside the crate now require a wildcard arm.
- The compression API now separates `flush()` from `finish()`.
- Format-specific archive read and write functions have been replaced by `Dump::load`, `Dump::save`, `ArchiveReader`, and `ArchiveWriter`.

## The rest of the announcement

The same post covers pglifecycle 2.1.0, which manages PostgreSQL schemas as version-controlled YAML files. It says pulling a real 1.x archive and comparing the resulting project against that archive now produces an empty deployment plan. It covers pgfmt 2.3.6 and libpgfmt 1.5.5, with fixes for cases where formatting could drop SQL content or change its meaning. One example: `CAST($$it's$$ || name AS text)` now preserves the grouping so the cast applies to the complete expression. It also covers postgres-lsp 1.3.3 and tree-sitter-postgres 19.0.0, which the post says parses all 2,216 statements in its PostgreSQL documentation corpus.

## What the post doesn't say

- The memory numbers come from one benchmark on 14.6 MB of data, run by the library's author.
- It doesn't compare against `pg_dump` or `pg_restore`, or say how throughput changes when streaming.
- It doesn't say how much of the benefit applies to directory-format archives.

*This summarizes the linked announcement. I haven't run any of these tools.*
