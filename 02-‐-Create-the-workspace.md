In this step, we'll create a `go.work` file to specify a workspace with the module.

## Initilize the workspace

```bash
cd workspace
go work init ./hello
```

The `go work init` command tells Go to create a `go.work` file for a workspace containing the modules in the `./hello` directory.

The `go.work` file has similar syntax to `go.mod`:

```go
go 1.21.5
use ./hello
```

- `go 1.21.5` means, this file should be interpreted with Go version 1.21.5
- `use ./hello` means, the module in `hello` directory, `example.com/hello`, is the main module when doing build. So, in any subdirectory of `workspace/`, the module will be active.
