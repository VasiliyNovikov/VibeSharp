# Repository State

- This repository is still in the design phase: it contains no source, project manifest, build/test configuration, or CI workflow.
- `LANGUAGE.md` is the current design source of truth. Its core rule is that `ai` expressions generate code at compile time unless their function has the `runtime` modifier.
- `PROTOTYPE.md` records the provisional compiler and GitHub Copilot SDK direction; it is an experiment plan, not implemented architecture.
- `VibeSharp.slnx` only groups root files under the `.sln` solution folder; it contains no projects. A successful `dotnet build VibeSharp.slnx` with the no-project warning does not verify an implementation.
- Do not derive the implementation architecture from `.gitignore`; it is a stock Visual Studio template.
- When adding the first implementation, add its projects to `VibeSharp.slnx` and document exact setup, build, test, lint, and focused-test commands here. No repository-specific verification command exists yet.
