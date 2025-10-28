### Symbol resolution

#### Label definition

Labels are defined by appending `:` to an identifier:

```basic
label_name: <statement>
```

Labels bind to the subsequent BASIC statement or scope block. Each label is assigned a unique line number during code generation.

#### Label reference

Labels can be referenced in GOTO, GOSUB, and THEN clauses:

```basic
goto <label>
gosub <label>
if <condition> then <label>
on <expression> goto <label>, <label>, ...
on <expression> gosub <label>, <label>, ...
```

#### Qualified references

References can be qualified with scope paths using dot notation:

```basic
<scope>.<label>
<scope>.<subscope>.<label>
global.<label>
```

**Examples:**
```basic
goto main.loop
gosub graphics.clear
on x goto menu.opt1, menu.opt2, menu.opt3
if flag then utils.exit
```