## Language specification

Complete syntax reference for BPP+ enhanced BASIC. This documentation is organized into the following sections:

### Core Language Features

**[Lexical Structure](Lexical-Structure)** - Tokens, identifiers, and comments
- Token types
- Identifier syntax and constraints
- Comment syntax

**[Symbol Resolution](Symbol-Resolution)** - Labels and references
- Label definitions
- Label references
- Qualified references with scope paths

**[Scope Hierarchies](Scope-Hierarchies)** - Code organization
- Scope declaration
- Scope properties and visibility
- Scope chain examples
- Global scope reference

**[Control Flow](Control-Flow)** - Branching and transfers
- Unconditional transfer (GOTO, GOSUB, RETURN)
- Conditional transfer (IF...THEN)
- Computed branches (ON...GOTO, ON...GOSUB)

### Advanced Features

**[Statement Chaining](Statement-Chaining)** - Line continuation
- Backslash continuation syntax
- Compilation behavior
- Constraints and rationale

**[Include Directives](Include-Directives)** - Modular code
- Include syntax
- Source includes
- Data includes (binary files)
- Path resolution
- Recursive includes

**[Blitz! BASIC Compiler Directives](Blitz-Compiler-Directives)** - Compiler integration
- Directive syntax (`rem **` and `!blitz`)
- Directive semantics
- Runtime control (STOP key, INPUT)
- Variable declarations
- Extension markers
- Practical examples
- Integration with BPP+ features