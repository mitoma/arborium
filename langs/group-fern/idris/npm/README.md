# @arborium/idris

[![Part of Arborium](https://img.shields.io/badge/🌳_Arborium-grammar_collection-228B22)](https://github.com/bearcove/arborium)
[![npm](https://img.shields.io/npm/v/@arborium/idris)](https://www.npmjs.com/package/@arborium/idris)
[![license](https://img.shields.io/npm/l/@arborium/idris)](https://github.com/bearcove/arborium)

Syntax highlighting for [Idris](https://en.wikipedia.org/wiki/Idris_(programming_language)), powered by WebAssembly and [tree-sitter](https://tree-sitter.github.io/).

> Dependently typed functional language for verified software; see the <a href="https://www.idris-lang.org/">official site</a>.


| | |
|---|---|
| **Inventor** | Edwin Brady |
| **Year** | 2009 |

## Installation

```bash
npm install @arborium/idris
```

## Usage

```javascript
import { createHighlighter } from '@arborium/arborium';
import * as grammar from '@arborium/idris';

const highlighter = await createHighlighter();
await highlighter.loadGrammar(grammar);

const html = highlighter.highlight(code, 'idris');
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