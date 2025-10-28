### Statement chaining

#### Syntax

Use backslash `\` for line continuation:

```basic
<statement>\
<statement>\
<statement>
```

#### Compilation

Chained statements are compiled to single-line BASIC with colon separators:

```basic
; Source
poke 53280,0\
poke 53281,0\
poke 646,1

; Output
poke53280,0:poke53281,0:poke646,1
```

#### Rationale

Statement chaining provides:
- **Source readability:** Break complex sequences into logical lines
- **Output efficiency:** Single-line execution is faster on C64
- **Space optimization:** Reduces line number overhead
- **Debugging:** Each source line maps to single output line

#### Constraints

- Continuation must be last character on line (no trailing spaces)
- Cannot chain across scope boundaries
- Cannot chain label definitions
- Final statement in chain must not have trailing `\`