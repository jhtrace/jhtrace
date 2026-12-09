# jhtrace

Security engineer. I work close to the system — endpoint defense on one side, vulnerability research on the other — and I try to leave each project with a patch rather than a report.

## Tools

**[pdbtop](https://github.com/jhtrace/pdbtop)** · Rust, MIT

A live `top` for the functions in your Windows programs. One exe: pick a process and the table fills in — CPU, heap allocations and thread waits, by call stack, with the source file and line from your PDBs. Time spent inside `ntdll`, `KernelBase` or the CRT is charged to the function of yours that called it, so every row is code you can change. Nothing to record before you look, and `pdbtop mcp` lets an MCP client such as Claude Code do the same and go fix the hot line.

**[buildwhy](https://github.com/jhtrace/buildwhy)** · Rust, MIT

Why a clean CMake build of your project is slow, and what to fix first. It builds a copy, times every step, then replays your real build log with each change applied and estimates how much sooner the build would end: the `#include`s that cost most, template code the linker throws away, the critical path. Nothing in your project is modified.
## Vulnerability research

Memory-safety bugs in format parsers — length fields, RLE chunk bounds, recursion depth — reported with a fix, and fixed upstream in [Boost.GIL](https://github.com/boostorg/gil), [Boost.Serialization](https://github.com/boostorg/serialization), [canmatrix](https://github.com/ebroecker/canmatrix), [libmodplug](https://github.com/Konstanty/libmodplug), [MikMod](https://github.com/sezero/mikmod), [python-registry](https://github.com/williballenthin/python-registry) and [LibreDWG](https://github.com/LibreDWG/libredwg), among others. Where a project has no maintainer left, it goes to MITRE.

I also keep [uni-algo](https://github.com/jhtrace/uni-algo) current — a fork of the Unicode algorithms library for C/C++, updated with Unicode releases and packaged for vcpkg and Conan.

## Writing

Notes and write-ups: [jhtrace.github.io](https://jhtrace.github.io/)


