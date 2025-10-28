### Scope hierarchies

#### Scope declaration

Scopes create lexical namespaces using brace delimiters:

```basic
; Anonymous scope
{
    <statements>
}

; Named scope
<identifier>: {
    <statements>
}
```

#### Scope properties

- **Encapsulation:** Labels defined in scope are local to that scope
- **Nesting:** Scopes can contain nested scopes to arbitrary depth
- **Visibility:** Inner scopes can reference outer scope labels
- **Shadowing:** Local labels shadow identically-named labels in outer scopes

#### Scope chain example

```basic
global_label: print "global"

outer: {
    outer_label: print "outer"
    
    inner: {
        inner_label: print "inner"
        
        test:
            gosub inner_label       ; Resolves to inner.inner_label
            gosub outer_label       ; Resolves to outer.outer_label
            gosub global_label      ; Resolves to global scope
            return
    }
}
```

#### Global scope reference

The implicit global scope can be explicitly referenced:

```basic
done: return                    ; Global label

game: {
    done: return                ; Local label (shadows global)
    
    exit:
        gosub done              ; Calls local game.done
        gosub global.done       ; Explicitly calls global done
}
```