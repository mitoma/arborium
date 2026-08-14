# @arborium/scss

[![Part of Arborium](https://img.shields.io/badge/🌳_Arborium-grammar_collection-228B22)](https://github.com/bearcove/arborium)
[![npm](https://img.shields.io/npm/v/@arborium/scss)](https://www.npmjs.com/package/@arborium/scss)
[![license](https://img.shields.io/npm/l/@arborium/scss)](https://github.com/bearcove/arborium)

Syntax highlighting for [SCSS](https://en.wikipedia.org/wiki/Sass_(style_sheet_language)), powered by WebAssembly and [tree-sitter](https://tree-sitter.github.io/).

> Sass/SCSS is a CSS superset adding variables, nesting, and mixins; see the official <a href="https://sass-lang.com/documentation/">documentation</a>.


| | |
|---|---|
| **Inventor** | Hampton Catlin, Natalie Weizenbaum, Chris Eppstein |
| **Year** | 2006 |

## Installation

```bash
npm install @arborium/scss
```

## Usage

```javascript
import { createHighlighter } from '@arborium/arborium';
import * as grammar from '@arborium/scss';

const highlighter = await createHighlighter();
await highlighter.loadGrammar(grammar);

const html = highlighter.highlight(code, 'scss');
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