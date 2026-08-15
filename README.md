# VibeSharp

VibeSharp is an experimental C#-like language for combining ordinary code with AI-generated and AI-executed code.

```csharp
string Slugify(string text) => ai """
    Return a lowercase URL slug.
    """;

runtime Sentiment AnalyzeSentiment(string text) => ai """
    Classify the sentiment of text.
    """;
```

An `ai` expression is generated during compilation unless its function is marked `runtime`, in which case a model executes it when called.

See [LANGUAGE.md](LANGUAGE.md) for the current language sketch and [PROTOTYPE.md](PROTOTYPE.md) for the proposed compiler and GitHub Copilot SDK integration.

## Status

VibeSharp is in the design phase. The repository does not yet contain a compiler, runtime, project manifest, or test suite. `VibeSharp.slnx` currently groups the repository documents under its `.sln` solution folder.
