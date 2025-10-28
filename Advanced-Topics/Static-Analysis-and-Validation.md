## Static analysis & validation

### Label validation

#### Naming rules

Enforced constraints:
- Must match pattern: `[a-zA-Z_][a-zA-Z0-9_]*`
- Cannot be BASIC v2 keywords
- Case-insensitive uniqueness within scope

#### Validation messages

```
error: line 5: label cannot start with a number: '1main'
error: line 8: label must start with a letter or underscore: '@label'
error: line 12: hyphens not allowed in labels: 'my-label'
error: line 15: special characters not allowed in labels: 'var$name'
error: line 20: label 'init' already defined in scope
```

### Duplicate detection

Labels must be unique within their scope:

```basic
main:
    print "first"
main:               ; ERROR: line 4: label 'main' already defined in global scope
    print "second"
```

Duplicates across different scopes are permitted:

```basic
task1: {
    init: return    ; OK
}

task2: {
    init: return    ; OK (different scope)
}
```

### Reference validation

All label references must resolve to defined labels:

```basic
main:
    gosub undefined_routine     ; ERROR: could not resolve label 'undefined_routine'
```

### Scope structure validation

Scope delimiters must be balanced:

```basic
main: {
    print "test"
}}                  ; ERROR: unexpected '}' - no scope to close
```

```basic
main: {
    print "test"
; Missing closing brace
                    ; ERROR: unexpected end of file - unclosed scope
```

### Include validation

Include directives validated for:
- File existence
- File readability
- Type validity (`source` or `data` only)

```basic
!include source "missing.bpp"
; ERROR: line 1: include: file not found: 'missing.bpp'

!include invalid "file.bpp"
; ERROR: line 1: include: unknown type: 'invalid'
```