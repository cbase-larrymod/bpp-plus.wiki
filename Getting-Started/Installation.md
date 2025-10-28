## Installation

### Prerequisites

**Required:**
- Ruby >= 2.0 (Ruby 2.7+ recommended)
- VICE emulator >= 3.0 (provides `petcat` utility)

**Optional:**
- Make (for automated builds)
- [Blitz!](https://csdb.dk/release/?id=173267) BASIC compiler
- C\*Base Larry Mod v3.1 Build system
- Filesystem watching via [inotify-tools](https://github.com/inotify-tools/inotify-tools)

### Installation procedure

```bash
# Clone repository
git clone https://github.com/cbase-larrymod/bpp-plus.git
cd bpp-plus

# Set executable permissions
chmod +x bpp

# Verify installation
./bpp --version
```

### Verification

```bash
# Test basic functionality
echo 'main: print "test": end' | bpp
# Expected output:
# 1 print"test":end

# Test with petcat
echo 'main: print "test": end' | bpp | petcat -w2 -o test.prg --
# Should create test.prg without errors
```