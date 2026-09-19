# Getting Started

## Install Typst

Install Typst from [typst.app](https://typst.app/) or use the Windows package manager:

```powershell
winget install --id Typst.Typst -e
```

## Create a screenplay

Create a file named `screenplay.typ`:

```typ
#import "@preview/its-scripted:0.2.0": *

#show: screenplay.with()

= EXT. PARK - DAY

A cyclist enters the empty park.

#dialog[
  == ALEX

  Is anyone here?
]
```

Compile it:

```powershell
typst compile screenplay.typ
```

This creates `screenplay.pdf` in the same directory. Use `typst watch screenplay.typ` to recompile automatically while editing.

## Use the repository locally

When working from a checkout before publishing a package version, import the local library instead:

```typ
#import "lib.typ": *
```

The repository's `example.typ` is a complete working example.
