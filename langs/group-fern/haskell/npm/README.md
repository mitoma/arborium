# @arborium/haskell

[![Part of Arborium](https://img.shields.io/badge/🌳_Arborium-grammar_collection-228B22)](https://github.com/bearcove/arborium)
[![npm](https://img.shields.io/npm/v/@arborium/haskell)](https://www.npmjs.com/package/@arborium/haskell)
[![license](https://img.shields.io/npm/l/@arborium/haskell)](https://github.com/bearcove/arborium)

Syntax highlighting for [Haskell](https://en.wikipedia.org/wiki/Haskell), powered by WebAssembly and [tree-sitter](https://tree-sitter.github.io/).

> Purely functional language with lazy evaluation and strong typing; see the <a href="https://www.haskell.org/onlinereport/haskell2010/">Haskell 2010 Report</a> for the language definition.


| | |
|---|---|
| **Inventor** | Simon Peyton Jones, Paul Hudak, Philip Wadler, et al. |
| **Year** | 1990 |

## Installation

```bash
npm install @arborium/haskell
```

## Usage

```javascript
import { createHighlighter } from '@arborium/arborium';
import * as grammar from '@arborium/haskell';

const highlighter = await createHighlighter();
await highlighter.loadGrammar(grammar);

const html = highlighter.highlight(code, 'haskell');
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