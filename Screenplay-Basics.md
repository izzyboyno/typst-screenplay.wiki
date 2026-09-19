# Screenplay Basics

## Page setup

Start a document with the screenplay show rule:

```typ
#show: screenplay.with(
  capitalize-headings: true,
  dir: ltr,
)
```

The package configures screenplay-style margins, 12pt monospace text, page numbering, and heading formatting.

## Scene headings

Use any Typst heading level. All headings receive the same screenplay styling:

```typ
= INT. COFFEE SHOP - DAY
```

Headings are capitalized by default. Set `capitalize-headings: false` to preserve their original case.

## Dialogue

Put a character name in a level-two heading inside `dialog`:

```typ
#dialog[
  == JANE

  I have something to tell you.
]
```

Add a parenthetical with `parenthetical`:

```typ
#parenthetical[hesitant]
```

Multiple dialogue blocks can be displayed side by side by passing multiple content arguments to `dialog`.

## Title pages and endings

Use `maketitle` for a title page:

```typ
#maketitle(
  title: "A Short Film",
  authors: "Jane Doe",
  date: datetime.today(),
  draft: 1,
)
```

Use `close` for an ending or act marker:

```typ
#close[THE END]
```
