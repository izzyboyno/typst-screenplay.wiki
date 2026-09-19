# It's Scripted / typst-screenplay

A Typst package for writing film, television, and theater screenplays.

This project is a fork of [danielFHcode/typst-screenplay](https://github.com/danielFHcode/typst-screenplay), originally created by Daniel F.H. The fork maintains that attribution and adds the improvements documented in the [0.2.0 release](https://github.com/izzyboyno/typst-screenplay/releases/tag/v0.2.0).

## Start here

- [[Getting Started]]
- [[Screenplay Basics]]
- [[Fountain Import]]
- [[Fonts]]
- [[API Reference]]
- [[Release History]]

## Sample screenplay

Download the compiled [example screenplay](./example.pdf) to see the package output as a PDF. The source is available in the repository as [`example.typ`](https://github.com/izzyboyno/typst-screenplay/blob/master/example.typ).

## Quick example

```typ
#import "@preview/its-scripted:0.2.0": *

#show: screenplay.with()

#maketitle(
  title: "The Example",
  authors: "Jane Doe",
  date: datetime.today(),
)

= INT. OFFICE - DAY

The office is quiet.

#dialog[
  == JANE

  #parenthetical[quietly]

  We should begin.
]
```

Compile the file with:

```powershell
typst compile screenplay.typ
```

## Project links

- [Source repository](https://github.com/izzyboyno/typst-screenplay)
- [Original upstream repository](https://github.com/danielFHcode/typst-screenplay)
- [Package documentation](https://github.com/izzyboyno/typst-screenplay/blob/master/docs.md)
- [Changelog](https://github.com/izzyboyno/typst-screenplay/blob/master/CHANGELOG.md)
