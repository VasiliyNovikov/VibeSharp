# VibeSharp Language Sketch

VibeSharp is an experimental C#-like language for combining ordinary code with AI-generated and AI-executed code.

The initial design adds one expression and one modifier to regular C#:

```csharp
ai """description"""
runtime
```

## Function Modes

### Regular

Regular functions behave like C# functions.

```csharp
int Add(int a, int b)
{
    return a + b;
}
```

### Generated

An `ai` expression in a regular function asks the compiler to generate the implementation.

```csharp
string Slugify(string text) => ai """
    Return a lowercase URL slug.
    Remove punctuation and replace spaces with hyphens.
    """;
```

The generated implementation becomes ordinary compiled code. It does not invoke a model at runtime.

### Runtime

Marking the function `runtime` makes its `ai` expression execute through a model when called.

```csharp
runtime Sentiment AnalyzeSentiment(string text) => ai """
    Classify the sentiment of text.
    """;
```

Function parameters provide the input. The return type defines the expected output.

## Structured Results

Existing types serve as output schemas; no separate schema syntax is needed.

```csharp
record Product(string Name, decimal? Price);

runtime Product ExtractProduct(string page) => ai """
    Extract the product name and price.
    Use null when the price is missing.
    """;
```

## Async Runtime Functions

```csharp
runtime async Task<string> Summarize(string document) => ai """
    Summarize the document in three sentences.
    """;
```

## Mixed Classes

```csharp
class TicketService
{
    bool IsEmpty(Ticket ticket)
    {
        return string.IsNullOrWhiteSpace(ticket.Message);
    }

    string NormalizeSubject(string subject) => ai """
        Remove reply prefixes and normalize whitespace.
        """;

    runtime Priority Classify(Ticket ticket) => ai """
        Assign a support priority.
        """;
}
```

## Core Rule

An `ai` expression is generated during compilation unless its function is marked `runtime`.

## Deferred Features

The initial language does not define dedicated syntax for:

- Examples or contracts
- Model and provider selection
- Budgets, retries, or timeouts
- Tool declarations
- Prompt templates
- Caching

These concerns can initially use ordinary tests and project-level configuration. New syntax should be introduced only when experiments show that existing language constructs or configuration are insufficient.
