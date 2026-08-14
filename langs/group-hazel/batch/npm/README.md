# @arborium/batch

[![Part of Arborium](https://img.shields.io/badge/🌳_Arborium-grammar_collection-228B22)](https://github.com/bearcove/arborium)
[![npm](https://img.shields.io/npm/v/@arborium/batch)](https://www.npmjs.com/package/@arborium/batch)
[![license](https://img.shields.io/npm/l/@arborium/batch)](https://github.com/bearcove/arborium)

Syntax highlighting for [Batch](https://en.wikipedia.org/wiki/Batch_file), powered by WebAssembly and [tree-sitter](https://tree-sitter.github.io/).

> DOS/Windows batch scripting (.bat/.cmd); commands documented in the <a href="https://winworldpc.com/product/ms-dos/5x">MS-DOS 5.x manual</a> and modern <a href="https://learn.microsoft.com/windows-server/administration/windows-commands/windows-commands">Windows Commands reference</a>.


| | |
|---|---|
| **Inventor** | Tim Paterson |
| **Year** | 1981 |

## Installation

```bash
npm install @arborium/batch
```

## Usage

```javascript
import { createHighlighter } from '@arborium/arborium';
import * as grammar from '@arborium/batch';

const highlighter = await createHighlighter();
await highlighter.loadGrammar(grammar);

const html = highlighter.highlight(code, 'batch');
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