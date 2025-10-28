## Symbol resolution algorithm

### Resolution strategy

BPP+ implements a hierarchical symbol resolution algorithm with lexical scoping:

```
resolve(label_reference, current_scope):
    1. Search current scope for label
    2. If not found, search subscopes of current scope
    3. If not found, recursively search parent scope
    4. If not found at global scope, throw undefined reference error
```

### Detailed algorithm

```
function resolve_label(reference, scope):
    // Split qualified reference
    path_components = reference.split('.')
    
    if path_components.length > 1:
        // Qualified reference: navigate scope chain
        target_scope = resolve_scope(path_components[0..-2], scope)
        label_name = path_components[-1]
        return lookup_in_scope(label_name, target_scope)
    else:
        // Unqualified reference: hierarchical search
        label_name = reference
        
        // Check current scope
        if label_exists_in(label_name, scope):
            return get_label(label_name, scope)
        
        // Check subscopes
        for each subscope in scope.subscopes:
            if label_exists_in(label_name, subscope):
                return get_label(label_name, subscope)
        
        // Recursively check parent scopes
        if scope.parent != null:
            return resolve_label(reference, scope.parent)
        
        // Not found
        throw UndefinedReferenceError(reference)
```

### Resolution examples

```basic
init: return                ; Line 1 (global)

utils: {
    init: return            ; Line 2 (utils.init)
    
    helper:
        gosub init          ; Resolves to Line 2 (local precedence)
        gosub global.init   ; Resolves to Line 1 (explicit)
        return
}

main:
    gosub init              ; Resolves to Line 1 (global scope search)
    gosub utils.init        ; Resolves to Line 2 (qualified)
```

### Scope shadowing

Local labels shadow outer labels with same name:

```basic
done: return                ; Global done

task1: {
    done: return            ; Shadows global
    work: goto done         ; Jumps to task1.done
}

task2: {
    work: goto done         ; Jumps to global.done (no local shadow)
}
```

### Resolution failures

```basic
main:
    gosub undefined_label   ; ERROR: could not resolve label 'undefined_label'

scope1: {
    local: return
}

scope2: {
    test: gosub local       ; ERROR: 'local' not in scope2 or parents
}
```