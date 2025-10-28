## Error handling

### Error categories

#### Syntax errors
```
error: line 5: unexpected token: '}'
error: line 12: unterminated scope (missing '}')
error: line 18: invalid label syntax: '123invalid'
```

#### Semantic errors
```
error: line 23: label 'main' already defined in global scope
error: line 34: could not resolve label 'undefined_label'
error: line 45: circular include detected: a.bpp → b.bpp → a.bpp
```

#### File system errors
```
error: line 0: file not found: 'source.bpp'
error: line 0: not a file: '/dev/null'
error: line 7: include: file not found: 'missing.bpp'
error: line 12: include: permission denied: '/root/protected.bpp'
```

### Error output format

```
error: line <number>: <message>
  in file: <filename>
  context: <code_snippet>
```

### Exit codes

Standard Unix exit codes:

| Code | Meaning | Use Case                               |
| :--- | :------ | :------------------------------------- |
| 0    | Success | Compilation completed without errors   |
| 1    | Error   | Syntax, semantic, or file system error |
| 2    | Usage   | Invalid command line arguments         |
| 130  | SIGINT  | Interrupted by user (Ctrl+C)           |

### Error recovery

BPP+ implements fail-fast error handling:
- First error encountered halts compilation
- No attempt at error recovery or continuation
- Rationale: BASIC v2 programs are typically small; fix-and-retry is efficient

### Validation strategies

**Static validation at compile time:**
- All labels must be defined before use
- All scopes must be properly closed
- All includes must be resolvable
- No undefined references permitted

**No runtime validation:**
- Generated BASIC v2 assumed correct
- Invalid BASIC syntax may not be caught (passed through to Petcat)