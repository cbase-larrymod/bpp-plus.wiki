### Lexical structure

#### Tokens

BPP+ recognizes the following token types:

- **Label definitions:** `<identifier>:`
- **Label references:** `<identifier>` or `<scope-path>.<identifier>`
- **Scope delimiters:** `{` `}`
- **Statement separator:** `:`
- **Line continuation:** `\`
- **Comments:** `rem <text>` or `; <text>`
- **Directives:** `!include <type> "<path>"` or `!blitz <directive>`
- **Extension marker:** `::` (Blitz! runtime interpretation)
- **BASIC keywords:** All standard BASIC v2 keywords (preserved as-is)

#### Identifier syntax

```
identifier := [a-zA-Z_][a-zA-Z0-9_]*
```

**Constraints:**
- Must start with alphabetic character or underscore
- May contain alphanumeric characters and underscores
- Case-insensitive (normalized to lowercase internally)
- Cannot be BASIC v2 reserved keywords
- No hyphens or special characters permitted

**Valid identifiers:**
```
main
loop_1
_private
playerX
INIT_SCREEN
```

**Invalid identifiers:**
```
1main           ; starts with digit
player-x        ; contains hyphen
init$           ; contains special character
for             ; BASIC keyword
@label          ; starts with special character
```

#### Comments

Two comment syntaxes supported:

```basic
rem This is a BASIC comment (stripped from output)
; This is a BPP+ comment (stripped during preprocessing)
```

**Exception:** Special `rem **` directives for Blitz! compiler are preserved in output (see [Blitz compiler directives](#blitz-compiler-directives)).

Both standard comment types are removed during compilation to minimize output size.