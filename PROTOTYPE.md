# Compiler Prototype

The first prototype should optimize for learning rather than compiler completeness.

## Pipeline

```text
VibeSharp source
    -> GitHub Copilot generates ordinary C#
    -> generated files are written under obj/VibeSharp/
    -> dotnet build compiles the generated project
```

For the first iteration, Copilot may transform a complete source file rather than generate one method body at a time. The generated output must not overwrite VibeSharp source and should remain available for inspection.

Compile-time `ai` expressions become ordinary C# implementations. `runtime` methods are lowered to calls into a small VibeSharp runtime:

```csharp
runtime Sentiment Analyze(string text) => ai """
    Classify the sentiment.
    """;
```

Conceptually becomes:

```csharp
Sentiment Analyze(string text) =>
    VibeRuntime.Invoke<Sentiment>(
        "Classify the sentiment.",
        new { text });
```

## Model Integration

Use the official [.NET GitHub Copilot SDK](https://github.com/github/copilot-sdk) for the initial compile-time and runtime model integration:

```shell
dotnet add package GitHub.Copilot.SDK
```

The SDK uses the Copilot CLI runtime and can authenticate as the signed-in GitHub Copilot user. Do not depend on undocumented Copilot HTTP endpoints.

Keep Copilot behind a minimal project-owned boundary so another provider can be added without changing language semantics:

```csharp
public interface IVibeModel
{
    Task<string> GenerateAsync(
        string instructions,
        string input,
        CancellationToken cancellationToken);
}
```

The initial implementation can use one isolated Copilot session for each generation request. It should expose no filesystem or shell tools because the compiler, not the model, owns file writes and build execution.

## Compile-Time Requests

Provide Copilot with:

- The source file and target method
- The method signature and AI description
- Relevant type declarations
- The target C# and .NET versions
- A requirement to return only the requested C# output

After generation, run `dotnet build`. A failed build may trigger one repair request containing the generated code and compiler diagnostics. Cache successful output using the source, prompt, model, and compiler-version inputs so unchanged builds do not invoke Copilot again.

## Runtime Requests

`VibeSharp.Runtime` should:

1. Serialize method arguments.
2. Ask Copilot to return a value matching the declared return type.
3. Deserialize and validate the response.
4. Report model, transport, and invalid-output failures clearly.

Applications using runtime methods require Copilot authentication on the machine where they execute. This is acceptable for the experiment but is not a general deployment model.

## Known Limitations

- Copilot generation is nondeterministic; generated source and cache metadata must remain inspectable.
- A successful `dotnet build` proves type correctness, not that generated behavior satisfies the description.
- Whole-file transformation risks unintended edits to ordinary code. Restricting generation to method bodies is the likely next step if the experiment succeeds.
- Copilot subscriptions can still have model-specific usage accounting, rate limits, and policy restrictions. Do not assume every SDK request is unmetered.
- The Copilot SDK is agent-oriented and heavier than a direct inference API, but it is suitable for testing the concept without separate provider credentials.
