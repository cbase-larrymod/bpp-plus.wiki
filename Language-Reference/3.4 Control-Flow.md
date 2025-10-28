### Control flow

BPP+ labels can be used anywhere BASIC v2 accepts line numbers for control flow. During transpilation, labels are replaced with their corresponding line numbers.

**Performance consideration:** All branching operations (GOTO, GOSUB, IF...THEN with line numbers) require the BASIC interpreter to search through program lines to find the target. Forward jumps search from the current position, but backward jumps search from the beginning of the program, making them progressively slower as program size increases. FOR...NEXT loops are faster than backward GOTO loops because NEXT stores the exact return address on the stack instead of performing a line search.

#### Unconditional transfer

```basic
goto <label>                    ; Absolute jump
gosub <label>                   ; Subroutine call with return
return                          ; Return from subroutine
```

#### Conditional transfer

```basic
if <condition> then goto <label> ; Explicit GOTO - FASTER
if <condition> then <label>      ; Conditional jump (implicit GOTO) - SLOWER
if <condition> then <statement>  ; Conditional execution (standard BASIC)
```

**Important:** In BPP+ source, `if <condition> then <label>` is transpiled to `if <condition> then <line_number>`. In BASIC v2, when the THEN clause contains only a number, it's interpreted as an implicit GOTO to that line number.

**Performance:** The explicit form `IF...THEN GOTO <line>` is **faster** than the implicit `IF...THEN <line>` form. While the explicit GOTO adds an extra token, the BASIC interpreter processes it more efficiently.

**Transpilation example:**
```basic
; Source (.bpp)
if x=1 then done       ; Transpiles to slower implicit form
if x=1 then goto done  ; Transpiles to faster explicit form

done: print "finished"

; Output (.bas)
1 ifx=1then2           ; Implicit GOTO (slower)
2 ifx=1thengoto2       ; Explicit GOTO (faster)
```

**Performance consideration:** For optimal performance in speed-critical code, explicitly write `if <condition> then goto <label>` in BPP+ source to generate the faster explicit GOTO form. However, the implicit form saves one token byte (GOTO keyword), so it's slightly more memory-efficient if speed is not critical.

If you need a conditional subroutine call, use:
```basic
if <condition> then gosub <label>
```

#### Computed transfer

```basic
on <expression> goto <label1>, <label2>, ...
on <expression> gosub <label1>, <label2>, ...
```

**Note:** Expression evaluates to 1-based index. Out-of-range values fall through to next statement.