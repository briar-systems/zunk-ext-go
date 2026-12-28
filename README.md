# slab-ext-go

Go for [slab](https://github.com/briar-systems/slab), through `gopls`.

With it, slab's `lsp` tools work in `.go`: the model can look up the errors of a file without a build, and find definitions, uses and symbols without reading whole files.

## Installation

Install it with `go install golang.org/x/tools/gopls@latest`. Then:

```sh
slab install https://github.com/briar-systems/slab-ext-go
```

slab shows the permissions and asks. The extension may run `gopls`, and nothing else.

## What the server runs

slab asks before the server starts in a project for the first time, since a language server can run code of the project. This one:

> Runs the go command to load the project, which downloads modules that are missing. No code of the project runs.

## Projects

The server works on the folder that has one of `go.work`, `go.mod`, or on the whole workspace when there is none.

slab offers `go vet ./...` as a value for `check.command`. It never runs unless you choose it.

## Settings

| Setting | Default | Description |
|---|---|---|
| `go.server` | `"gopls"` | The language server's program |

`[setting.lsp.servers.go]` in slab.toml changes the rest, such as `timeout`.

## Test

With `example/language-check` from the slab repository installed, this tries the extension with the real server:

```sh
slab -C test/project language-check
```

## License

MIT
