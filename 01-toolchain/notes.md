# HW01: Cross-compiled C application and shared library

## Toolchain
- Host: Ubuntu 22.04, x86_64, GNU Make 4.3
- Cross-toolchain: Ubuntu packages `gcc-aarch64-linux-gnu` and `binutils-aarch64-linux-gnu`
- Prefix: `CROSS_COMPILE=aarch64-linux-gnu-`

## Build command
    export CROSS_COMPILE=aarch64-linux-gnu-
    make clean
    make

The Makefile sets `CROSS_COMPILE ?= aarch64-linux-` (Bootlin prefix), so the
default can be overridden from the environment or command line without
editing the file.

## Verification results
- `file`: `hello` is an ELF 64-bit ARM aarch64 PIE executable; `libmessage.so`
  is an ELF 64-bit ARM aarch64 shared object.
- `readelf -d hello`: `NEEDED [libmessage.so]` records the dependency on the
  library (name taken from its `-soname`); `NEEDED [libc.so.6]` is the C library.
- `readelf --dyn-syms`: `print_message` is `UND` (undefined) in `hello` and
  defined in section 11 (`.text`) of `libmessage.so`, which proves the function
  is used through the shared library rather than compiled into the executable.
- `libmessage.so` imports `puts@GLIBC_2.17` (GCC replaced `printf` of a fixed
  string ending in `\n` with `puts`), supplied by `libc.so.6` (glibc).
  The target needs glibc 2.17 or newer.

## Runtime loader choice: `$ORIGIN` RUNPATH
`hello` is linked with `-Wl,-rpath,'$$ORIGIN'` (in the Makefile, `$$` escapes
make's `$`). `readelf -d hello` shows `RUNPATH [$ORIGIN]`. The dynamic loader
expands `$ORIGIN` at runtime to the directory containing `hello`, so the program
finds `libmessage.so` when both files are copied to the same directory on any
machine. No absolute host path is baked in, and the user does not need to set
`LD_LIBRARY_PATH`. Being RUNPATH (not RPATH), it can still be overridden with
`LD_LIBRARY_PATH` if needed.

## Questions
**Which option produces position-independent code, and why for shared libraries?**
`-fPIC`. A shared library is loaded at a different address in each process, so
its code must not depend on fixed absolute addresses. PIC uses PC-relative
addressing and a Global Offset Table, so the same code works at any load address
and can be shared between processes.

**Why does compiling on the PC not mean the program runs on the PC?**
The cross-compiler is an x86_64 program that generates AArch64 machine code.
The host CPU cannot execute AArch64 instructions, so running `./hello` on the
host gives `Exec format error`. The binary also expects the target's loader
(`/lib/ld-linux-aarch64.so.1`) and an AArch64 glibc.

## Problems solved
- Cross-compiler not installed: installed `gcc-aarch64-linux-gnu`.
- The Makefile's default prefix (`aarch64-linux-`) did not match the installed
  toolchain: overridden with `export CROSS_COMPILE=aarch64-linux-gnu-`.
- Created the Makefile under the wrong name (`make`); `make` only looks for
  `GNUmakefile`, `makefile` or `Makefile`, so it was renamed.
- `main()` originally returned 1, which signals failure on Unix; changed to 0.

## Optional target run
Not done (no ARM64 hardware available).
