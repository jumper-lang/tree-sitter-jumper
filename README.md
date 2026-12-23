# tree-sitter-jumper

A [Tree-sitter](https://tree-sitter.github.io/tree-sitter/) grammar for [Jumper](https://github.com/jumper-lang/jumper)
scripts (`.jmp`), configs (`.jmc`) and access policies (`.jma`). It groups tokens, blocks, arrays
and parentheses for highlighting. The Java language server handles syntax diagnostics and types.

## Build

Use Tree-sitter CLI 0.26 and a C compiler. Run these commands from the repository root.

```sh
tree-sitter generate --abi 14
tree-sitter test
```

Commit the generated files under `src/` with grammar changes. [Jumper for Zed](https://github.com/jumper-lang/jumper-zed)
builds the parser directly from `src/parser.c` at a pinned Git revision.
[queries/highlights.scm](queries/highlights.scm) provides highlight captures for other editors.
