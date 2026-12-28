# zunk-ext-go

Go for [zunk](https://github.com/briar-systems/zunk), through `gopls`.

With it, zunk's `lsp` tools work in `.go`: the model can look up the errors of a file without a build, and find definitions, uses and symbols without reading whole files.

## Installation

Install it with `go install golang.org/x/tools/gopls@latest`. Then:

```sh
zunk install https://github.com/briar-systems/zunk-ext-go
```

zunk shows the permissions and asks. The extension may run `gopls`, and nothing else.

## What the server runs

zunk asks before the server starts in a project for the first time, since a language server can run code of the project. This one:

> Runs the go command to load the project, which downloads modules that are missing. No code of the project runs.

## Projects

The server works on the folder that has one of `go.work`, `go.mod`, or on the whole workspace when there is none.

zunk offers `go vet ./...` as a value for `check.command`. It never runs unless you choose it.

## Settings

| Setting | Default | Description |
|---|---|---|
| `go.server` | `"gopls"` | The language server's program |

`[setting.lsp.servers.go]` in zunk.toml changes the rest, such as `timeout`.

## Test

With `example/language-check` from the zunk repository installed, this tries the extension with the real server:

```sh
zunk -C test/project language-check
```

## License

MIT
