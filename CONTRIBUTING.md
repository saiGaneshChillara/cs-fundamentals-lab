# Repository Conventions

## Directory Organization

Modules, chapters, concepts, and experiments use sequential numeric prefixes and descriptive kebab-case names.

Each concept should contain a README.md explaining its technical foundations and, where applicable, an experiments directory.

## Documentation Standards

Technical documentation should address:

- Learning objectives
- Motivation and first principles
- Technical explanation
- Practical examples
- Common misconceptions
- Key takeaways
- References

## Experiment Standards

Each experiment should document:

- Research question
- Hypothesis
- Environment and dependencies
- Reproduction instructions
- Expected behaviour
- Actual observations
- Technical analysis
- Conclusion

Expected behaviour must be distinguished from experimentally observed results.

## Build Artifacts

Generated files should be placed inside a local build directory.

Generated binaries and intermediate build artifacts should not be committed unless explicitly retained for technical analysis.

## Branch Conventions

| Prefix | Purpose |
|---|---|
| chore/ | Repository maintenance and configuration |
| docs/ | Documentation |
| feat/ | New concepts and experiments |
| fix/ | Technical corrections |
| ci/ | Continuous integration |

## Commit Conventions

Use descriptive Conventional Commits-style messages.

Examples:

- chore: initialize repository structure
- docs: explain instruction set architecture
- feat: add machine code inspection experiment
- fix: correct macro expansion explanation
- ci: validate compilation experiments

## Validation

Experiments should be reproducible in the documented environment.

Intentionally failing examples must explicitly describe the expected failure and the build stage responsible for it.

Technical claims should be supported by reasoning, experimental evidence, or authoritative references.