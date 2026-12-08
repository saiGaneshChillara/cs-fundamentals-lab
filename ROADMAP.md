# Learning Roadmap

## Progress Legend

- [x] Concept studied and understanding assessed
- [ ] Concept pending

Documentation and experimental validation are tracked separately within individual modules.

## 01. Compilation, Linking and Execution

### 1. Foundations

- [x] Source code, machine code and instruction sets
- [x] Why translation is necessary
- [x] Compiled vs interpreted execution
- [x] Overview of the build and execution pipeline

### 2. Preprocessing

- [x] Preprocessor directives
- [ ] Header inclusion
- [ ] Macro expansion
- [ ] Conditional compilation
- [ ] Translation units and header guards

### 3. Compilation

- [ ] Lexical analysis and tokens
- [ ] Syntax analysis and abstract syntax trees
- [ ] Semantic analysis and type checking
- [ ] Intermediate representation
- [ ] Compiler optimizations
- [ ] Assembly code generation

### 4. Assembly and Object Files

- [ ] Assembly instructions and machine instructions
- [ ] Role of the assembler
- [ ] ELF object file structure
- [ ] Text, data, BSS and read-only data sections
- [ ] Symbol tables
- [ ] Relocation entries

### 5. Linking

- [ ] Declarations and definitions
- [ ] Internal and external linkage
- [ ] Symbol resolution
- [ ] Relocation
- [ ] Static linking and static libraries
- [ ] Dynamic linking and shared libraries
- [ ] Position-independent code
- [ ] GOT and PLT fundamentals
- [ ] Undefined references and multiple-definition errors
- [ ] C++ name mangling and extern C

### 6. Loading

- [ ] Executable ELF structure
- [ ] Sections vs segments
- [ ] Program loader and execve
- [ ] Virtual address space
- [ ] Mapping executable segments into memory
- [ ] Dynamic loader and shared library loading
- [ ] Runtime symbol resolution
- [ ] ASLR fundamentals

### 7. Execution

- [ ] Program entry point and _start
- [ ] C/C++ runtime initialization
- [ ] How main() is invoked
- [ ] CPU instruction execution cycle
- [ ] Registers and program counter
- [ ] Stack frames and function calls
- [ ] System calls
- [ ] Program termination and exit status

### 8. Alternative Execution Models

- [ ] Interpreters
- [ ] Bytecode and virtual machines
- [ ] Just-in-time compilation
- [ ] Ahead-of-time compilation
- [ ] Java, JavaScript and Python execution models

### 9. Practical Mastery and Assessment

- [ ] Manually performing every build stage
- [ ] Building static and shared libraries
- [ ] Inspecting ELF binaries and symbols
- [ ] Diagnosing compilation and linking errors
- [ ] Tracing program execution
- [ ] Capstone experiment and interview assessment