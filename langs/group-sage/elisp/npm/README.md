# @arborium/elisp

[![Part of Arborium](https://img.shields.io/badge/🌳_Arborium-grammar_collection-228B22)](https://github.com/bearcove/arborium)
[![npm](https://img.shields.io/npm/v/@arborium/elisp)](https://www.npmjs.com/package/@arborium/elisp)
[![license](https://img.shields.io/npm/l/@arborium/elisp)](https://github.com/bearcove/arborium)

Syntax highlighting for [Emacs Lisp](https://en.wikipedia.org/wiki/Emacs_Lisp), powered by WebAssembly and [tree-sitter](https://tree-sitter.github.io/).

> A Lisp dialect used to extend and customize the GNU Emacs text editor.


| | |
|---|---|
| **Inventor** | Richard Stallman |
| **Year** | 1985 |

## Installation

```bash
npm install @arborium/elisp
```

## Usage

```javascript
import { createHighlighter } from '@arborium/arborium';
import * as grammar from '@arborium/elisp';

const highlighter = await createHighlighter();
await highlighter.loadGrammar(grammar);

const html = highlighter.highlight(code, 'elisp');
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