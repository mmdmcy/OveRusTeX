# OveRusTeX

Small LaTeX editor that runs in the browser: a file explorer, an editor and a PDF preview, in one Go program with the standard library only.

It serves its page on `127.0.0.1`, and it needs a TeX installation to build PDFs.


## Layout

- `*.go`: The program: the local server (`server.go`), the build (`build.go`), the workspace (`workspace.go`), the file picker (`picker.go`), and the platform files (`os_windows.go`, `os_other.go`).
- `ui.html`: The editor page, served by the program.
- `*_test.go`: Tests. They put stand-in `latexmk`, `perl` and `pdflatex` scripts on `PATH`, so no TeX is needed.
- `docs/`: [Usage](docs/usage.md): features, keys, security, cache and options.


## Status

| Check                           | Linux | macOS | Windows |
|---------------------------------|-------|-------|---------|
| `go vet ./...`                  | Y     | N     | N       |
| `go test ./...`                 | Y     | N     | N       |
| `go build` (cross-compiled)     | Y     | Y     | Y       |
| Run in a browser, with stand-in TeX | N | N | N |
| Run with a real TeX installation | N    | N     | N       |

N: not run there. The Windows and macOS builds are cross-compiled from Linux and have not been run. The tests skip the stand-in scripts on Windows.


## Use

```sh
go run .
```

Options: `--no-browser`, `--port N`, `--idle DURATION`. Details in [docs/usage.md](docs/usage.md).


## Build

```sh
go build -o overustex .
```

On Windows, `go build -ldflags -H=windowsgui -o overustex.exe .` builds a program with no console window. Cross-compiling needs no C toolchain: `CGO_ENABLED=0 GOOS=windows GOARCH=amd64 go build -o overustex.exe .`.

Before a change: `go vet ./...` and `go test ./...`. CI is off.


## License

See [LICENSE](LICENSE).
