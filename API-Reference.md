# API Reference

## `screenplay`

`#show: screenplay.with(...)` configures page and text styling.

Options:

- `capitalize-headings: bool` — capitalize headings; defaults to `true`
- `dir: direction | auto` — text direction and margin orientation; defaults to the current text direction

The legacy spelling `capitalized-headings` is also accepted for compatibility.

## `maketitle`

Creates a title page and starts the screenplay on the following page.

Common options:

- `title`
- `authors`
- `date`
- `draft`
- `info`
- `date-format`

## `dialog`

Accepts one or more content arguments. One argument creates a standard dialogue block; multiple arguments lay dialogue out side by side.

## `parenthetical`

Adds a parenthetical to dialogue:

```typ
#parenthetical(parens: true)[quietly]
```

Set `parens: false` to omit the surrounding parentheses.

## `close`

Centers a closing statement:

```typ
#close[THE END]
#close[TO BE CONTINUED]
```

## `fountain`

Converts a Fountain string into screenplay content. See [[Fountain Import]] for supported syntax.
