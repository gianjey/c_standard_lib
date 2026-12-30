# The Standard C Library (source code)

**English** | [Italiano](README.it.md)

## About this repository

<img src="images/cover.jpg" alt="Cover of The Standard C Library by P.J. Plauger" width="200" align="right">

This is a fork of [wuzhouhui/c_standard_lib](https://github.com/wuzhouhui/c_standard_lib). It contains the source code of the book *The Standard C Library* by P.J. Plauger (Prentice-Hall, 1992): a complete implementation of the standard C library as the book presents it. The files come from the book's code disk, version 2.0, which, as its notes say, corrects errors reported after publication and so may differ from the printed text in small ways.

The original notes of the code disk are in [`README.TXT`](README.TXT), which is left as it is. That file also contains the rights and limitations notice of the author and of the publisher of the disk (Dinkumware, Ltd.): read it before using or redistributing the code.

The cover is a small reproduction, shown only to identify the book; it belongs to its publisher.

What the repository contains (file and folder names are in upper case, as on the disk): 254 `.c` files, 31 `.h` files and one `.CPP` file.

- Twelve folders named after standard headers, with the `.c` files presented in the text, 200 in all: `ASSERT` (1), `CTYPE` (16), `ERRNO` (1), `FLOAT` (1), `LOCALE` (12), `MATH` (36), `SETJMP` (2), `SIGNAL` (2), `STDIO` (57), `STDLIB` (33), `STRING` (23), `TIME` (16). `README.TXT` speaks of fifteen folders and says that `limits`, `stdarg` and `stddef` are empty; those three are not present here.
- `_HEADERS`: the 25 `.h` files of the book, that is the 15 standard headers and the internal ones (`XALLOC.H`, `XLOCALE.H`, `XMATH.H`, `XSTATE.H`, `XSTDIO.H`, `XSTRXFRM.H`, `XTIME.H`, `XTINFO.H`, `YFUNS.H`, `YVALS.H`).
- `_TEST`: the 18 test programs of the book (`T*.C`), one or more per header.
- `_UNIXVAX` (12 files): the system-dependent files for ULTRIX (UNIX on VAX), including the sample `RAISE.C`.
- `_UNIX68K` (12 files): versions of the same files that use the conventional UNIX names for system calls, with `YVALS.H` modified for GCC on Sun UNIX (680X0) workstations.
- `_TC86` (10 files): the files that must be modified for the Turbo C++ compiler.
- `_DUMMY` (9 files): simple versions of several system-dependent files, typically functions that fail every time.

There are no makefiles or project files. `README.TXT` says that the code is not prepackaged for any operating environment and refers to Appendix A of the book ("Interfaces") for what is needed to use it.

Compile check (29 December 2026, MinGW gcc 15.2 on Windows; compilation only, with `-std=c89 -ffreestanding -fno-builtin -nostdinc` and `_HEADERS` as the include folder: nothing was linked or run, and the code was not changed). 58 files end with the DOS end-of-file character (Ctrl-Z, 0x1A), which gcc rejects; several of them are headers, so as they are only 19 of the 227 `.c` files of the twelve header folders, `_TEST` and `_DUMMY` compile. On a copy with that character removed, 224 of the 227 compile. The three that do not are `SETJMP/SETJMP.C` and `SETJMP/LONGJMP.C`, which use the macros `_JBFP`, `_JBOFF` and `_JBMOV` that no `YVALS.H` in the repository defines, and `_DUMMY/XFSPOS.C`, where `_Fspos` is defined with a third parameter of type `long *` while `STDIO.H` declares it as `long`. On the same copy, the files of `_UNIXVAX`, `_UNIX68K` and `_TC86` pass a syntax check with their own `YVALS.H`.

Run of the book's test programs (30 December 2026, 32-bit MinGW gcc 16.2 on Windows, on a copy with the Ctrl-Z character removed; the repository was not changed). The library was built as Appendix A of the book intends, by supplying the system-dependent part: the 198 `.c` files of the eleven header folders other than `SETJMP`, with the nine system-dependent ones (`REMOVE`, `RENAME`, `SYSTEM`, `TIME`, `TMPNAM`, `XFGPOS`, `XFOPEN`, `XFSPOS`, `XGETMEM`) taken from `_UNIXVAX`, were compiled with `-std=c89 -ffreestanding -fno-builtin -nostdinc -mfpmath=sse -msse2` and the headers of `_HEADERS`. Two files were written for this check and are not in the repository: a `YVALS.H` for 32-bit x86 (floating-point values as in the Turbo C++ one, 32-bit `int` as in the UNIX ones) and about 130 lines of C that implement, on the Windows API, the system calls that the `_UNIXVAX` files expect (`_Read`, `_Write`, `_Open`, `_Close`, `_Lseek`, `_Sbrk`, `_Time` and the others) and the program entry point. Each test program was linked with `-nostdlib` to this library only, so that nothing comes from the compiler's own C library (the executables import only `KERNEL32.dll`). 17 of the 18 programs of `_TEST` were built, all except `TSETJMP.C`, and all 17 end with their `SUCCESS` line and exit status 0. Without `-mfpmath=sse -msse2`, that is with the x87 arithmetic that gcc uses by default on 32-bit x86, three of them stop on an assertion: `TMATH1.C` (`modf`), `TSTDIO1.C` (reading a `long double`) and `TSTDLIB.C` (`atof`).

| | |
|---|---|
| <img src="images/test-programs.png" alt="The 17 test programs run one after the other: each prints SUCCESS testing followed by the name of its header" width="430"><br>The last line printed by each of the 17 test programs | <img src="images/test-output.png" alt="Output of the test programs TCTYPE, TFLOAT and TTIME: the character classes, the properties of the floating-point types and the current date" width="430"><br>The whole output of three of them: `TCTYPE.C`, `TFLOAT.C` and `TTIME.C`. Everything is printed by the book's own `printf` |
