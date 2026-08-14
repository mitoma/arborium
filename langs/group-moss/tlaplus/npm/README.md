# @arborium/tlaplus

[![Part of Arborium](https://img.shields.io/badge/🌳_Arborium-grammar_collection-228B22)](https://github.com/bearcove/arborium)
[![npm](https://img.shields.io/npm/v/@arborium/tlaplus)](https://www.npmjs.com/package/@arborium/tlaplus)
[![license](https://img.shields.io/npm/l/@arborium/tlaplus)](https://github.com/bearcove/arborium)

Syntax highlighting for [TLA+](https://en.wikipedia.org/wiki/TLA+), powered by WebAssembly and [tree-sitter](https://tree-sitter.github.io/).

> Temporal Logic of Actions (TLA+) for formal specs; the canonical reference is <a href="https://lamport.azurewebsites.net/tla/book.html">Lamport's book</a>.


| | |
|---|---|
| **Inventor** | Leslie Lamport |
| **Year** | 1999 |

## Installation

```bash
npm install @arborium/tlaplus
```

## Usage

```javascript
import { createHighlighter } from '@arborium/arborium';
import * as grammar from '@arborium/tlaplus';

const highlighter = await createHighlighter();
await highlighter.loadGrammar(grammar);

const html = highlighter.highlight(code, 'tlaplus');
```

## What's included

This package contains:

- `grammar.js` - ES module that loads the WebAssembly grammar
- `grammar.d.ts` - TypeScript type definitions
- `grammar_bg.wasm` - The tree-sitter grammar compiled to WebAssembly

## About Arborium

This package is part of [**Arborium**](https://github.com/bearcove/arborium), a collection of tree-sitter grammars for syntax highlighting, maintained by [Amos Wenger](https://fasterthanli.me).

Arborium provides:
- **98+ language grammars** compiled to WebAssembly
- **Browser and Node.js support** via ES modules
- **TypeScript definitions** for all packages
- **Consistent API** across all grammars

## Related packages

- [`@arborium/arborium`](https://www.npmjs.com/package/@arborium/arborium) - Core highlighter library
- [All @arborium packages](https://www.npmjs.com/org/arborium)

## License

MIT OR Apache-2.0

## Links

- [GitHub](https://github.com/bearcove/arborium)
- [Issues](https://github.com/bearcove/arborium/issues)