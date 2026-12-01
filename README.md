<p align="center">
  <a href="https://query.farm">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://query.farm/media-kit/logo/wordmark-dark.svg">
      <img src="https://query.farm/media-kit/logo/wordmark-light.svg" alt="Query.Farm" width="300">
    </picture>
  </a>
</p>

<h1 align="center">Symbolicate Native Stack Frames from DWARF and PDB Debug Info in DuckDB</h1>

<p align="center">
  <a href="https://github.com/Query-farm/vgi-symbols/actions/workflows/ci.yml"><img src="https://github.com/Query-farm/vgi-symbols/actions/workflows/ci.yml/badge.svg?branch=main" alt="CI"></a>
  <a href="https://github.com/Query-farm/vgi-symbols/releases/latest"><img src="https://img.shields.io/github/v/release/Query-farm/vgi-symbols?sort=semver&color=45632F" alt="Latest release"></a>
  <a href="https://query.farm/products/orchard/connectors/symbols/"><img src="https://img.shields.io/badge/docs-Orchard-D9A441" alt="Documentation on Orchard"></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-blue" alt="License: MIT"></a>
  <a href="https://query.farm/vgi/"><img src="https://query.farm/media-kit/shields/vgi-worker.svg" alt="vgi worker: query.farm" height="20"></a>
</p>

<p align="center"><b>vgi-symbols</b> · a <a href="https://query.farm/vgi/">VGI</a> worker by <a href="https://query.farm">Query.Farm</a></p>

**Native symbolication as a SQL JOIN** — resolve a column of `(build_id, address)`
stack frames into `function` + `file` + `line` plus the **inlined call chain**,
by parsing native debug info (DWARF for ELF / Mach-O / dSYM, Windows PDB) exactly
as `addr2line` / `llvm-symbolizer` do, backed by a **persistent, build-id-keyed
debug-info cache** so a fleet of millions of frames symbolicates in-engine with
each debug module parsed **exactly once** — no external symbolication service, no
per-row reparse, no shipping crash data to a SaaS.

<p align="center">
  <a href="https://query.farm/products/orchard/connectors/symbols/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://query.farm/media-kit/products/orchard/orchard-banner-dark.png">
      <img src="https://query.farm/media-kit/products/orchard/orchard-banner-light.png" alt="Documentation and hosting on Orchard: every function and table with runnable examples; run it yourself or let Query.Farm host it" width="640">
    </picture>
  </a>
</p>

## Quick start

```sql
SET allow_extension_repositories = 'allowed';

CREATE EXTENSION REPOSITORY IF NOT EXISTS query_farm
    WITH PREFIX 'https://duckdb-extensions.query.farm';

INSTALL vgi FROM query_farm;
LOAD vgi FROM query_farm;

ATTACH 'symbols' AS symbols (
  TYPE vgi,
  LOCATION 'github-auto://Query-farm/vgi-symbols'
);

-- Register a local, zero-egress directory of debug files and capture its
-- source_id.
SELECT source_id FROM symbols.main.add_source('dir', path => '/srv/debug');

-- Symbolicate one module-relative frame to its function name and resolution
-- status.
SELECT (symbols.main.symbolicate('e4c1f2b9', 303600)).function AS function,
  (symbols.main.symbolicate('e4c1f2b9', 303600)).status AS status;

-- Bulk-symbolicate a frame column: resolve each (build_id, address) to its
-- innermost function name for a flamegraph or GROUP BY key.
SELECT f.build_id, f.address,
  symbols.main.function_name(f.build_id, f.address) AS function
FROM stack_frames f;
```

## Documentation

- **[Orchard: Symbolicate Native Stack Frames from DWARF and PDB Debug Info](https://query.farm/products/orchard/connectors/symbols/)**: every function and table, with examples you can run, and setup for each way to run the worker (release binary, signed Docker image, or your own server).
- [Catalog reference](https://query.farm/products/orchard/connectors/symbols/#catalog): the full list of functions and tables with their arguments and columns.
- [Executed notebooks](notebooks/README.md): worked analyses using the published worker.
- [What is VGI?](https://query.farm/vgi/): the protocol that connects workers like this one to DuckDB.

<p align="center">
  <a href="https://query.farm/vgi/"><img src="https://query.farm/media-kit/products/vgi/vgi-logo.png" alt="VGI: Vector Gateway Interface" width="160"></a>
</p>

## Development

```sh
make check      # everything CI runs
make test       # unit tests + SQL E2E
make test-unit  # cargo tests only
make test-sql   # haybarn-unittest over test/sql/*
make lint
```

## License

MIT, see [LICENSE](LICENSE). Written by [Query.Farm](https://query.farm).

Copyright 2026 Query Farm LLC - https://query.farm
