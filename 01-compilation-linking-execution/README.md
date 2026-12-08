# Compilation, Linking and Execution

An investigation into how human-readable source code is transformed into executable programs and how those programs interact with operating systems and processors.

## Motivation

High-level programming languages abstract away many of the mechanisms involved in program execution. Understanding these mechanisms is essential for debugging, performance analysis, systems programming, and software engineering.

This module explores the complete lifecycle of a program, from source code to process termination.

## Learning Objectives

- Understand the relationship between source code, machine code, and instruction set architectures.
- Distinguish between compilation and interpretation.
- Understand the responsibilities of each stage in the build pipeline.
- Investigate object files, executable formats, symbols, and relocation.
- Understand static and dynamic linking.
- Explore how operating systems load executable programs.
- Understand runtime initialization, instruction execution, and process termination.
- Investigate alternative language execution models.

## Program Lifecycle

```mermaid
flowchart TD
    A[Source Code] --> B[Preprocessing]
    B --> C[Preprocessed Source Code]
    C --> D[Compilation]
    D --> E[Assembly Code]
    E --> F[Assembly]
    F --> G[Object Files]
    G --> H[Linking]
    H --> I[Executable]
    I --> J[Loading]
    J --> K[Execution]
    K --> L[Termination]
```

The diagram represents a conventional native C/C++ build and execution pipeline. Other language implementations may use different intermediate representations and execution strategies.

## Chapters

| Chapter | Learning Status |
|---|---|
| [01. Foundations](./01-foundations/) | Completed |
| [02. Preprocessing](./02-preprocessing/) | In progress |
| 03. Compilation | Pending |
| 04. Assembly and Object Files | Pending |
| 05. Linking | Pending |
| 06. Loading | Pending |
| 07. Execution | Pending |
| 08. Alternative Execution Models | Pending |
| 09. Practical Mastery and Assessment | Pending |

## Development Environment

- Operating system: Linux
- Primary languages: C and C++
- Primary target architecture: x86-64
- Compiler toolchain: GCC
- Binary analysis tools: GNU Binutils
- Debugging tools: GDB and strace
- Shell: Bash

Architecture-specific experiments explicitly identify their target architecture and toolchain requirements.

## Validation Methodology

Each concept is investigated through technical explanations, predictions, reproducible experiments, and analysis of observed behaviour.

Completion of theoretical study does not imply that all associated experiments have been executed or validated.

## References

- [GCC Documentation](https://gcc.gnu.org/onlinedocs/)
- [GNU Binutils Documentation](https://sourceware.org/binutils/docs/)
- [Linux Manual Pages](https://man7.org/linux/man-pages/)
- [System V ABI](https://refspecs.linuxfoundation.org/elf/gabi4+/contents.html)
- [Intel Software Developer Manuals](https://www.intel.com/content/www/us/en/developer/articles/technical/intel-sdm.html)

---

[Return to repository overview](../README.md)