## Compilation pipeline

### Standard workflow

```bash
# Stage 1: Preprocess .bpp to .bas
bpp source.bpp > output.bas

# Stage 2: Tokenize .bas to .prg
petcat -w2 -o program.prg -- output.bas

# Stage 3: Execute on target platform
x64 program.prg
```

### Blitz! compiler workflow

For production builds requiring optimal performance, BPP+ output can be compiled with Blitz!:

```bash
# Stage 1: Preprocess with Blitz directives
bpp source.bpp > output.bas

# Stage 2: Compile with Blitz! compiler
blitz -c <type> -o blitz_program.png program.prg
```

**Performance considerations:**

Blitz! compilation provides substantial speed improvements:
- **Typical speedup:** 4x faster than interpreted BASIC
- **Loop optimization:** Integer loops (FOR I%=...) are significantly faster
- **Direct execution:** Compiled to 6502 machine code
- **Memory efficiency:** Compiled code often smaller than tokenized BASIC

**Blitz-specific constraints:**

When writing BPP+ code intended for Blitz compilation:
- All multi-dimensional arrays **must** be explicitly dimensioned with DIM
- Integer variables (%) can be used in FOR-NEXT loops for additional speed
- Avoid using array name `z*%` (reserved by Blitz! internally)
- Runtime control directives (STOP key, INPUT control) preserved by BPP+

### Pipeline with character set conversion

Some systems require character encoding adjustments for PETSCII compatibility:

```bash
# bpp source.bpp | sed 's/OLD/NEW/g' > output.bas

bpp source.bpp | sed 's/£/\\/g;s/←/_/g' > output.bas
petcat -w2 -o program.prg -- output.bas
```

### Integrated build script

```bash
#!/bin/bash
set -euo pipefail

SRC="src/main.bpp"
BAS="build/main.bas"
PRG="build/main.prg"

# Create build directory
mkdir -p build

# Stage 1: Preprocess
bpp "${SRC}" > "${BAS}" || {
    echo "ERROR: BPP+ preprocessing failed" >&2
    exit 1
}

# Stage 2: Tokenize
petcat -w2 -o "${PRG}" -- "${BAS}" || {
    echo "ERROR: Petcat tokenization failed" >&2
    exit 1
}

# Stage 3: Verify output
if [[ ! -f "${PRG}" ]]; then
    echo "ERROR: Build failed to produce ${PRG}" >&2
    exit 1
fi

echo "Build successful: ${PRG}"
ls -lh "${PRG}"
```