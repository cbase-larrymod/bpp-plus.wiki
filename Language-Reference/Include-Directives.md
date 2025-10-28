### Include directives

#### Syntax

```basic
!include <type> "<filepath>"
```

**Types:**
- `source` - Include another .bpp source file
- `data` - Convert binary file to DATA statements

#### Source includes

```basic
!include source "utilities.bpp"
```

**Behavior:**
- File contents inserted verbatim at directive location
- Included file processed recursively
- Labels inherit current scope context
- Relative paths resolved from including file's directory

**Example:**

```basic
; main.bpp
screen: {
    !include source "screen-lib.bpp"
}

; screen-lib.bpp
clear: print "{clr}";: return
init: poke 53280,0: return

; Result: screen.clear and screen.init available
```

#### Data includes

```basic
!include data "charset.bin"
```

**Behavior:**
- Binary file read as byte array
- Generates BASIC DATA statements
- 16 bytes per DATA line for optimal loading
- Suitable for character sets, sprites, music data

**Generated output:**
```basic
data 0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0
data 24,36,66,66,126,66,66,0,0,0,0,0,0,0,0,0
; ... continues for entire file
```

**Usage pattern:**
```basic
charset: {
    !include data "myfont.bin"
}

load_charset:
    restore charset              ; Position data pointer
    for i = 0 to 2047
        read b
        poke charset_base + i, b
    next i
    return
```

#### Path resolution

**Relative paths:** Resolved relative to including file's directory

```basic
!include source "utils.bpp"              ; ./utils.bpp
!include source "lib/core.bpp"           ; ./lib/core.bpp
!include source "../shared/common.bpp"   ; ../shared/common.bpp
```

**Absolute paths:** Used directly

```basic
!include source "/usr/local/lib/c64/stdlib.bpp"
```

#### Recursive includes

Includes can nest to arbitrary depth:

```bash
main.bpp
  → includes lib/screen.bpp
      → includes lib/colors.bpp
      → includes lib/petscii.bpp
  → includes lib/sound.bpp
      → includes lib/sid-registers.bpp
```

BPP+ tracks include stack to detect circular dependencies (though not explicitly validated in current implementation - will cause stack overflow).