### Blitz! compiler directives

BPP+ provides full compatibility with the Blitz! compiler through special directives and syntax extensions. These directives control runtime behavior and compiler optimizations.
Blitz! was also released under other names, such as **AustroComp**, but is essentially the same program. The version [used in combination with](https://csdb.dk/release/?id=173267) BPP+ and the **C\*Base Larry Mod v3.1 development package** is written by **Daniel Kahlin**.

For an excellent overview and performance comparison, watch [The 8-Bit Theory - Blitz! BASIC Compiler (YouTube)](https://www.youtube.com/watch?v=5thXpk_hv54)

#### Directive syntax

Two equivalent syntaxes are supported:

**Native Blitz syntax (preserved verbatim):**
```basic
rem ** se              ; Enable STOP key
rem ** sa              ; Disable STOP key (default)
rem ** ie              ; Enable INPUT command
rem ** ia              ; Disable INPUT command (default)
rem ** sp [number]     ; Specify dongle number
rem ** ne              ; No extension listing
```

**BPP+ alternative syntax (converted to native form):**
```basic
!blitz se              ; Converted to: rem ** se
!blitz sa              ; Converted to: rem ** sa
!blitz ie              ; Converted to: rem ** ie
!blitz ia              ; Converted to: rem ** ia
!blitz sp 1234         ; Converted to: rem ** sp 1234
!blitz ne              ; Converted to: rem ** ne
```

#### Directive semantics

### Blitz directives reference

| #   | BASIC directive | BPP+ directive  | Purpose               |
| :-- | :-------------- | :-------------- | :-------------------- |
| 1   | `rem ** se`     | `!blitz se`     | Enable STOP key       |
| 2   | `rem ** sa`     | `!blitz sa`     | Disable STOP key      |
| 3   | `rem ** ie`     | `!blitz ie`     | Enable INPUT command  |
| 4   | `rem ** ia`     | `!blitz ia`     | Disable INPUT command |
| 5   | `rem ** sp [n]` | `!blitz sp [n]` | Check dongle          |
| 6   | `rem ** ne`     | `!blitz ne`     | No extension listing  |

---

### Directive details

**1. Enable STOP key** (`rem ** se` / `!blitz se`)
- Allows program to be interrupted with **RUN/STOP** key
- Useful during development and debugging
- Default state in interpreted BASIC (re-enabled by this directive)

**2. Disable STOP key** (`rem ** sa` / `!blitz sa`)
- Prevents program interruption with **RUN/STOP** key
- Recommended for production releases
- Default state after Blitz! compilation

**3. Enable INPUT command** (`rem ** ie` / `!blitz ie`)
- Allows runtime `INPUT` statements (if supported by Blitz! version)
- May increase compiled program size

**4. Disable INPUT command** (`rem ** ia` / `!blitz ia`)
- Removes `INPUT` command support from compiled program
- Reduces compiled program size
- Default state (INPUT not supported by default)

**5. Check dongle** (`rem ** sp [number]` / `!blitz sp [number]`)
- Verifies presence of copy protection dongle
- *number* = dongle ID  
- Program terminates if dongle not detected

**6. No extension listing** (`rem ** ne` / `!blitz ne`)
- Prevents program source listing (if supported by Blitz! version)  
- Used for copy-protection

#### Extension marker

The double-colon `::` marker forces a statement to be passed to the BASIC interpreter at runtime rather than being compiled:

```basic
:: sys 49152           ; SYS interpreted at runtime
:: poke 53280,0        ; POKE interpreted at runtime
:: for i=1 to x: print i: next i   ; Dynamic loop
```

**Use cases:**
- Self-modifying code that changes at runtime
- Dynamic calculations that cannot be compile-time resolved
- Interfacing with machine code routines
- Debugging statements in compiled code

**Performance note:** Extension marker bypasses Blitz! optimization. Use sparingly as interpreted statements are significantly slower than compiled code.

#### Practical examples

**Development configuration:**
```basic
!blitz se              ; Enable STOP key for debugging

main:
    gosub init
    gosub game_loop
    end

init:
    :: poke 53280,0    ; Debug statement (interpreted)
    poke 53281,0       ; Production statement (compiled)
    return
```

**Production configuration:**
```basic
rem ** sa              ; Disable STOP key
rem ** ne              ; No extension listing

main:
    gosub init
    gosub game_loop
    end

init:
    poke 53280,0       ; All compiled for maximum speed
    poke 53281,0
    return
```

#### Comment preservation

**Critical distinction:**

Standard BPP+ comment removal does **not** affect Blitz! directives:

```basic
; This comment is removed during preprocessing
rem Normal comment is also removed

rem ** se              ; This directive is PRESERVED
!blitz sa              ; Converted and PRESERVED as: rem ** sa
```

This ensures Blitz! compiler receives all necessary control directives while minimizing program size.

#### Blitz-specific constraints

When writing BPP+ code for Blitz! compilation:

**Array dimensioning:**
```basic
; REQUIRED for Blitz!
dim a(10)              ; Single-dimensional array
dim b(10,10)           ; Multi-dimensional array - MUST use DIM
dim c%(100)            ; Integer array

; All multi-dimensional arrays MUST be explicitly dimensioned
; Implicit arrays are not supported by Blitz!
```

**Integer optimization:**
```basic
; Standard FOR loop
for i=1 to 100: next i

; Optimized integer FOR loop (faster with Blitz!)
for i%=1 to 100: next i%

; Integer variables provide substantial speed improvement
; when compiled with Blitz!
```

**Reserved identifier:**
```basic
; AVOID: z*% is reserved by Blitz! internally
dim z*%(100)           ; ERROR: reserved array name

; Use alternative names:
dim z(100)             ; OK
dim zz%(100)           ; OK
```

#### Integration with BPP+ features

Blitz! directives work seamlessly with all BPP+ features:

```basic
game: {
    !blitz se          ; Enable STOP during development
    
    init:
        poke 53280,0
        gosub player.init
        return
    
    player: {
        init:
            dim px%(255)           ; Integer array
            for i%=0 to 255        ; Optimized loop
                px%(i%)=i%*2
            next i%
            return
    }
}
```