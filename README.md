# tree-sitter-astry

[Tree-sitter](https://tree-sitter.github.io) grammar for [Astry](https://github.com/Censera/astry), for syntax highlighting in editors. It covers the language of Astry `v0.1.3`.

| Path | Content |
| --- | --- |
| `grammar.js` | The grammar |
| `src/scanner.c` | Reads block comments, which can be nested |
| `src/parser.c` | The parser, generated from `grammar.js` |
| `queries/highlights.scm` | Highlighting for the parts of the grammar |
| `test/` | Tests for the grammar and the highlighting |

The grammar is for highlighting. It accepts some programs that the Astry compiler rejects.

## Changing the grammar

This needs the [Tree-sitter CLI](https://tree-sitter.github.io/tree-sitter/creating-parsers/1-getting-started.html) and a C compiler.

```sh
tree-sitter generate --abi 14
tree-sitter test
```

Commit the generated files in `src/` together with `grammar.js`, because editors build the parser from them.
