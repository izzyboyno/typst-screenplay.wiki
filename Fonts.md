# Fonts

The package uses a fallback stack:

1. `Courier New`
2. `DejaVu Sans Mono`

This avoids a hard dependency on a single font family. For the classic screenplay appearance, install Courier New or another Courier-compatible font.

To select a font explicitly:

```typ
#set text(font: "Courier New")
```

You can also use another monospace font:

```typ
#set text(font: "Your Monospace Font")
```

If Typst reports an unknown font family, install the font or replace it with a family listed by:

```powershell
typst fonts
```
