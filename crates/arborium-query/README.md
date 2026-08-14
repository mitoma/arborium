# arborium-query

Tree-sitter query language grammar for arborium.

## Purpose

Provides syntax highlighting for tree-sitter query files (`.scm`).
This grammar highlights the query DSL itself, including:

- Node types and field names
- Capture names (`@keyword`, `@function`, etc.)
- Predicates (`#match?`, `#eq?`, etc.)
- Quantifiers and anchors

## Usage

```rust
use arborium_query::{language, HIGHLIGHTS_QUERY};

// Use with arborium's highlighting engine
```
---

Part of the [arborium](https://github.com/bearcove/arborium) project. See [arborium.bearcove.eu](https://arborium.bearcove.eu) for more information.
