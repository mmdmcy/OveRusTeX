# Usage

OveRusTeX runs in a browser on the local machine. It needs a TeX installation to build a PDF.

## Features

- A workspace explorer on the left, the editor in the middle, the PDF preview on the right, and the build output at the bottom.
- `Run` builds an unsaved working copy. It does not save the `.tex` file.
- Opening a `.tex` file from a nested folder keeps the workspace root in place.
- `Export PDF` writes a PDF next to the current `.tex` file, or to `main.pdf` in the workspace when the file is untitled. `Save PDF As` picks the target.
- `Save` writes the current file. `Save As` picks another `.tex` file.
- At start, OveRusTeX opens `OveRusTeX/main.tex` in the Documents folder when that file exists.
- Drag file paths from the explorer into the editor.

Keys: `Ctrl+S` saves; `Ctrl+Enter` or `F5` runs a build.

## Build with TeX

OveRusTeX runs `latexmk` when Perl is available. Otherwise it runs `pdflatex` twice.

## How it runs

OveRusTeX serves its editor page on `127.0.0.1` at a free port and opens it in the default browser. It prints the address too. Open and save dialogs are a file picker inside the page, the same on every system.

It stops when **Quit** is pressed, or when no OveRusTeX tab has been open for a minute. `--idle 5m` changes that time. An open tab keeps a live connection to the program; closing the tab ends it.

## Security

The page and every request need a random token. The address OveRusTeX opens carries the token, and it becomes an HttpOnly, SameSite=Strict cookie. Requests with a foreign `Host` or `Origin` are refused, so other web pages in the same browser cannot reach the files.

The explorer opens files inside the workspace only: no `..` and no symlink escapes. The picker reaches wherever the user browses, as a native dialog does.

## Cache

OveRusTeX keeps its working copies and short-term snapshot backups in its own cache folder, and prunes old entries on its own. The cache is `OveRusTeX/documents` under the user cache folder: `$XDG_CACHE_HOME` or `~/.cache` on Linux, `~/Library/Caches` on macOS, `%LocalAppData%` on Windows.

## Options

| Option | Does |
|--------|------|
| `--no-browser` | Prints the address and does not open a browser. |
| `--port N` | Listens on `127.0.0.1:N`. The default, `0`, picks a free port. |
| `--idle DURATION` | Quits when no tab has been open this long. The default is `1m`. |
