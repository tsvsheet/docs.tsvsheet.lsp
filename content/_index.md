---
title: tsvsheet.lsp
---

**tsvsheet.lsp** is the language server for [tsvsheet](https://github.com/tsvsheet/tsvsheet). The `tsvsheet-lsp` binary speaks the Language Server Protocol over stdio, so any editor with LSP support can use it. The [go-tsvsheet](https://github.com/tsvsheet/go-tsvsheet) engine computes the sheet, as in every other frontend.

- Source: [tsvsheet/tsvsheet.lsp](https://github.com/tsvsheet/tsvsheet.lsp)
- Engine: [tsvsheet/go-tsvsheet](https://github.com/tsvsheet/go-tsvsheet)
- Language: [tsvsheet/tsvsheet](https://github.com/tsvsheet/tsvsheet)

## Features

| Feature | What the editor shows |
|---|---|
| Diagnostics | each formula with a syntax error, each unknown function or name, and each view directive that the engine refuses |
| Hover | the value of a cell, its formula, and the inputs that the formula reads |
| Completion | the function names in a formula, and after `@` the names that the sheet declares |
| Code actions | fill a cell from the cell above, or from the cell to the left |

A hover shows the first 200 characters of a value. In a hover, `↵` stands for a line break and `⇥` for a TAB.

## Start the server

```bash
tsvsheet-lsp
```

The editor starts the server and owns its two streams. The server also accepts the flag `--stdio`, which VS Code adds. The flags `--log-level` and `--log-format` control the log on stderr.

## End of a session

- After `shutdown` and `exit`, the server stops with the exit code 0.
- After `exit` without `shutdown`, the server stops with the exit code 1.
- If the editor closes the input stream, the server stops with the exit code 0.
