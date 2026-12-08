# 01. Foundations

This chapter establishes the fundamental mental models required to understand compilation, linking, loading, and execution.

## Core Questions

- What does a processor actually execute?
- Why is machine code architecture-dependent?
- Why is translation between programming languages and machine instructions necessary?
- What fundamentally distinguishes compilation from interpretation?
- What responsibilities belong to each stage of the build and execution pipeline?

## Learning Objectives

By completing this chapter, the reader should be able to:

- Distinguish between source code, assembly code, machine code, and bytecode.
- Explain the role of an instruction set architecture.
- Reason about architecture-dependent executables.
- Understand translation as preservation of required program behaviour rather than simple textual substitution.
- Explain how an interpreter executes a guest program without necessarily generating new native machine code.
- Identify the responsibilities of preprocessing, compilation, assembly, linking, loading, and execution.
- Identify the build stage responsible for a particular failure.

## Concepts

| ID | Concept | Studied | Documented | Validated |
|---|---|---|---|---|
| 1.1 | Source code, machine code and ISA | Yes | Pending | Pending |
| 1.2 | Why translation is necessary | Yes | Pending | Pending |
| 1.3 | Compiled vs interpreted execution | Yes | Pending | Pending |
| 1.4 | Build and execution pipeline | Yes | Pending | Pending |

## Planned Experiments

### 1.1 Source Code, Machine Code and ISA

- Inspect machine instructions using disassembly.
- Compare instruction generation for x86-64 and ARM64.

### 1.2 Why Translation Is Necessary

- Manually encode a simple function using machine instructions.
- Compare optimized and unoptimized compiler output.

### 1.3 Compiled vs Interpreted Execution

- Implement a minimal interpreter for a custom instruction language.
- Investigate unsupported guest instructions and existing native instruction handlers.

### 1.4 Build and Execution Pipeline

- Execute each build stage independently.
- Reproduce an unresolved-symbol linking failure.
- Demonstrate incremental compilation and relinking.

## Completion Criteria

- All concepts are documented.
- Experiments contain reproducible instructions.
- Actual observations are recorded and distinguished from expected results.
- Technical conclusions are supported by reasoning and experimental evidence.

---

[Return to module overview](../README.md)