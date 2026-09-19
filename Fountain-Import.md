# Fountain Import

The `fountain` helper converts basic Fountain text into the package's screenplay layout.

```typ
#import "@preview/its-scripted:0.2.0": *

#show: screenplay.with()

#fountain("Title: Example
Author: Jane Doe

INT. OFFICE - DAY

JANE
Hello there.

> CUT TO:
")
```

## Supported input

- Metadata: `Title`, `Author` / `Authors`, `Credit`, `Source`, `Date`, and `Draft Date`
- Scene headings beginning with `INT.`, `EXT.`, `INT/`, `EST.`, or `I/E`
- Uppercase character cues followed by dialogue
- Transitions beginning with `>`
- Centered notes beginning with `@`
- Regular action lines

The helper accepts a Typst string. For a separate Fountain file:

```typ
#fountain(read("script.fountain"))
```

Fountain support is intentionally basic in version 0.2.0. Complex Fountain syntax may need to be written directly in Typst.
