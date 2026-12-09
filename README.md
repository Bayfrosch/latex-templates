<!--
Copyright (C) 2026 Bayfrosch.
This file is part of Bay templates and may be distributed and/or modified
under the LaTeX Project Public License, version 1.3c or (at your option)
any later version. The complete work is listed in LICENSE.md.
See LICENSE for the full license text.
-->

# Bay templates
This repository provides latex classes which can be used as templates. At the moment there is one class for beamers and one for sheets.\
Both classes provide custom colorboxes for definitions, examples and hints. They extend the xlistings package for custom code blocks.\
`baybeamer` additionally provides automatic numeration and links in the footer for sections and the beamer format.\
`baysheet` provides a sheet layout.

## Preview

**Title:** A clean title layout with an accent line, author name, and date.

![Title layout with author and date](images/title.png)

**Definition:** A red box for key terms and definitions.

![Red definition box explaining a pure function](images/definition.png)

**Example:** A blue box for examples, including mathematical notation.

![Blue example box showing how to square a number](images/example.png)

**Hint:** A yellow box for tips and guidance.

![Yellow hint box with advice for working through a calculation](images/hint.png)

**Solution:** A green box for worked answers and calculations.

![Green solution box with a worked sum of squares](images/solution.png)

**Code:** Syntax-highlighted code with line numbers and optional terminal input and output.

![Haskell code boxes with line numbers and terminal input and output](images/codeblock.png)

## Requirements
This repository builds PDFs in a Docker container. Install Docker and the Docker
Compose plugin (`docker compose`). Docker Desktop includes Compose; on Windows,
enable Linux containers.

On Ubuntu, if Docker was installed as the Ubuntu `docker.io` package, install
Compose from Ubuntu's repositories:

```sh
sudo apt update
sudo apt install docker-compose-v2
```

If Docker was installed from Docker's official apt repository, install
`docker-compose-plugin` instead, following the
[Docker Compose installation instructions](https://docs.docker.com/compose/install/linux/).

Verify the installation before building:

```sh
docker compose version
```

## Quick start
This repo provides two latex classes to use:
- baybeamer
- baysheet

Use `\documentclass{}` to select them in the .tex file.
To build them, open a terminal in the root folder of the repository and run:

```sh
docker compose run --rm latex
```

This builds every standalone document in `import/` into `build/docker/`.

## Build PDFs

Ensure Docker is running (Docker Engine on Ubuntu, or Docker Desktop with Linux
containers enabled on Windows). From this folder, run:

```sh
docker compose run --rm latex
```

This builds every standalone document in `import/`. PDFs appear in
`build/docker/beamer/` and `build/docker/sheet/`. Container builds use a separate
folder so they do not reuse cached files from native MiKTeX builds.

The first run downloads the TeX Live image, which is several gigabytes.
Python, latexmk, LuaLaTeX, and the required TeX packages run inside the container.
You do not need a local Python or TeX installation.

To build only the handout, run:

```sh
docker compose run --rm latex --input import --output build/docker --target handout
```

Other targets are `all`, `presentation`, `animated`, and `documents`.
The build target selects the slide mode. For example, `presentation` builds
both variants even if the source declares `[handout]`. When compiling a single
file directly, use `[handout]` for the print version or `[animated]` for overlays.
Input and output folders must be inside this repository. Use paths relative to
this folder in container commands.

If you have Make installed, `make` runs the same container build. On Windows,
use `mingw32-make.exe`. For example:

```sh
mingw32-make.exe handout
```

To build directly on the host, install Python 3.9+, latexmk, and a TeX
distribution with LuaLaTeX and the required packages, then run:

```sh
python3 scripts/build.py --input import --output build --target all
```
## Repository Structure
`import/` is the default folder which is selected to build the pdf files from\
`stylesheets/` is he folder where the templates are defined\
`build/` is an untracked folder where the resulting pdf are saved

## Customize your document
To declare the title, author and date in a document, use:

```latex
\title{Your title}
\author{Your name}
\date{\today}
```

For presentations, provide a shorter author name for the footer:

```latex
\author[Short name]{Your full name}
```

Slides keep explicit frame titles and subtitles. An untitled frame inside a
subsection uses the numbered subsection as its title. For longer decks, use
`\documentclass[compactfootline]{baybeamer}` to show only the current section's
link in the footer. Use `\section[Short label]{Full section title}` for long
section names.

For sheets, set the running header with:

```latex
\sheetheader{Your header}
```

Sheets also accept a short author name for the running header. Separate authors
with `\and` to give each author a line on the title page.

```latex
\author[Alice and Bob]{Alice Example \and Bob Example}
```

Sheets default to `onecolumn` and `linenumbers`. Choose `onecolumn` or
`twocolumn` for the layout, and `linenumbers` or `nolinenumbers` for the
numbers beside body text. For example, this makes a two-column sheet with
prose line numbers hidden.

```latex
\documentclass[twocolumn,nolinenumbers]{baysheet}
```

Tables and their captions are excluded from prose line numbering.

Use `definitionbox`, `examplebox`, `hintbox`, or `solutionbox` to highlight
text with a tinted background and a thin accent along the right edge.

```latex
\begin{examplebox}{}
Your content goes here.
\end{examplebox}
```

Keep the braces even when they are empty. You can use them for a note in the
LaTeX source. On sheets, these boxes can continue across pages and columns.
Use `[unbreakable]` to keep an individual box together.

### Code blocks and LiveCodes

Click a Java, Haskell, or Python code box in the PDF to open its source in
the corresponding LiveCodes editor. Haskell uses the
[LiveCodes development playground](https://dev.livecodes.io/docs/languages/haskell/).
The label in the upper-right corner shows the language of the first source
listing, which is also the listing that opens in LiveCodes.

Use `codebox` with `plainhaskell`, `plainpython`, or `plainjava` for the code.
Add `terminal` inside the box to print commands and output below a divider:

```latex
\begin{codebox}{Haskell}
\begin{plainhaskell}
f x y = x + y
\end{plainhaskell}
\begin{terminal}
f 1 2
3
\end{terminal}
\end{codebox}
```

Choose the `plain...` environment for the language you want to highlight.\
In Beamer, put the box in a `\begin{frame}[fragile]` frame.\
Omit `terminal` for a code-only box.
Code lines are numbered. Each terminal line gets a `>` prefix automatically;
write the terminal text without adding the prefix yourself.

### Animate code on Beamer slides

Install Florian Sihler's code-animation from the repository root:

```sh
git clone --no-checkout https://github.com/EagleoutIce/code-animation.git local/code-animation
git -C local/code-animation checkout --detach 7359cf4a0a2d50972ec57e2d07a4cc89062bc331
```

The Docker and native builds search this ignored directory. On a minimal native
TeX installation, make sure `fontawesome` and `tikzmark` are installed.
Load `code-animation` in the preamble of the slides that use it:

```latex
\documentclass{baybeamer}
\usepackage{code-animation}

\begin{document}
\begin{frame}[fragile]{Adding two numbers}
\begin{AnimateCode}[addition]{%
  onslide={/1: Add the inputs,|2: Show the total},
  handout={2/1}}
\begin{plainpython}
total = 2 + 3
print(total)
\end{plainpython}
\end{AnimateCode}
\end{frame}
\end{document}
```

Use a distinct name such as `addition` for each animation block. The numbers
in `onslide` refer to listing lines. `handout={2/1}` shows the second animation
step on the first handout overlay. Save the example in `import/` and build
with the `presentation` target to get both PDFs.

The pinned revision has no redistribution license. See the
[third-party notices](THIRD_PARTY_NOTICES.md#optional-code-animation-dependency-by-florian-sihler).

## License and credits

The original templates, theme, build scripts, and documentation are licensed
under the LaTeX Project Public License, version 1.3c or any later version.
Copyright (C) 2026 Bayfrosch.

Bundled third-party components retain their own licenses:

- **xlistings and code-link**, by Florian Sihler: LPPL 1.3c or later.
- **Fira Code**, by the Fira Code Project Authors: SIL Open Font License 1.1.

See [LICENSE.md](LICENSE.md) for license details and
[THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md) for sources and versions.
