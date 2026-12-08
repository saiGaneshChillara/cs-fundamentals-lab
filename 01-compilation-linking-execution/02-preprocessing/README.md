# 02. Preprocessing

An investigation into the source-level transformations that occur before the compiler proper performs syntactic and semantic analysis.

## Motivation

C and C++ provide preprocessing facilities that allow source inclusion, macro substitution, conditional compilation, and build-time configuration.

Understanding preprocessing is necessary for diagnosing build failures, reasoning about header dependencies, and distinguishing source transformations from runtime behaviour.

## Core Questions

- What responsibilities belong to the preprocessor?
- How does preprocessing differ from compilation proper?
- How are header files incorporated into source code?
- How are macros defined and expanded?
- How does conditional compilation affect the compiler's input?
- What constitutes a translation unit?
- How do header guards prevent repeated inclusion?

## Concepts

| ID | Concept | Studied | Documented | Validated |
|---|---|---|---|---|
| 2.1 | Preprocessor directives | Yes | Pending | Pending |
| 2.2 | Header inclusion | Pending | Pending | Pending |
| 2.3 | Macro expansion | Pending | Pending | Pending |
| 2.4 | Conditional compilation | Pending | Pending | Pending |
| 2.5 | Translation units and header guards | Pending | Pending | Pending |

## Planned Experiments

### 2.1 Preprocessor Directives

- Investigate macro substitution without C++ semantic analysis.
- Demonstrate macro visibility independently of C++ lexical scope.
- Compare conditional preprocessing with ordinary C++ conditions.
- Demonstrate the independence of existing executables from source modifications and regenerated intermediate files.

Experiments for subsequent concepts will be added as their theoretical study is completed.

## Primary Tools

| Tool | Purpose |
|---|---|
| g++ -E | Execute preprocessing only |
| g++ -E -P | Inspect preprocessed output without line markers |
| g++ -S | Generate assembly code |
| g++ -c | Generate object files |
| objdump | Inspect generated machine instructions |

## Completion Criteria

- All five concepts are documented.
- Preprocessor behaviour is demonstrated through reproducible experiments.
- Preprocessing failures are distinguished from compilation failures.
- Expected and observed results are recorded separately.

---

[Return to module overview](../README.md)