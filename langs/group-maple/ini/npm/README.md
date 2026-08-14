# @arborium/ini

[![Part of Arborium](https://img.shields.io/badge/🌳_Arborium-grammar_collection-228B22)](https://github.com/bearcove/arborium)
[![npm](https://img.shields.io/npm/v/@arborium/ini)](https://www.npmjs.com/package/@arborium/ini)
[![license](https://img.shields.io/npm/l/@arborium/ini)](https://github.com/bearcove/arborium)

Syntax highlighting for [INI](https://en.wikipedia.org/wiki/INI_file), powered by WebAssembly and [tree-sitter](https://tree-sitter.github.io/).

> Simple key-value configuration format; Microsoft documented the <code>.ini</code> structure in early Windows SDKs (e.g., <a href="https://win16.org/">Win16 documentation</a>).


| | |
|---|---|
| **Inventor** | Unknown (popularized by Microsoft Windows) |
| **Year** | 1985 |

## Installation

```bash
npm install @arborium/ini
```

## Usage

```javascript
import { createHighlighter } from '@arborium/arborium';
import * as grammar from '@arborium/ini';

const highlighter = await createHighlighter();
await highlighter.loadGrammar(grammar);

const html = highlighter.highlight(code, 'ini');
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