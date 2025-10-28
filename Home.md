## Technical overview

### Problem domain

BASIC v2 (Commodore BASIC 2.0) is a line-number-based interpreted language with severe limitations for modern development:

- **No symbolic addressing:** All control flow uses numeric line references
- **No scoping:** Single global namespace with no encapsulation
- **No modularity:** No include mechanism or separate compilation
- **Limited readability:** Minimal whitespace, single-statement-per-line constraint
- **Fragile refactoring:** Inserting lines requires manual renumbering of all references

### Solution architecture

BPP+ implements a preprocessing layer that:

1. **Tokenizes** enhanced BASIC syntax with symbolic labels
2. **Parses** hierarchical scope structures and include directives
3. **Resolves** label references to line numbers via static analysis
4. **Validates** symbol tables for duplicates and undefined references
5. **Transpiles** to standard BASIC v2 with automatically generated line numbers
6. **Maintains** source mapping for debugging compiled programs

The output is semantically equivalent standard BASIC v2 that can be tokenized by Petcat and executed on authentic C64 hardware or accurate emulators. For production use, the generated BASIC can be compiled with the Blitz! compiler for significantly faster execution.

### Design principles

- **Zero runtime overhead:** All preprocessing happens at compile time
- **Lossless compilation:** Transpiled code is functionally identical to hand-written line-numbered BASIC
- **Source fidelity:** Line mapping preserves debugging capability
- **Unix philosophy:** Composable tool that works with standard pipes and build systems
- **Deterministic output:** Same input always produces same output (no timestamp injection unless explicitly enabled)
- **Blitz compatibility:** Full support for Blitz! compiler directives and optimizations