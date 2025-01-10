
# AI Integration with Symmetric Kernel

Our templates utilize the concept of Symmetric Kernel for managing AI functions, providing a framework for orchestration.

## Initializing the Kernel

In your `Program.cs`, initialize the AI environment:
```csharp
var kernel = new Kernel();
await kernel.InitializeAsync();
```

## Using AI Functions

Here’s how you can process text:
```csharp
var result = await kernel.ProcessTextAsync("Hello, AI!");
Console.WriteLine(result);
```

This section would delve into how to integrate different AI models, manage AI functions, and possibly discuss the extensibility of the kernel for additional AI capabilities.

### Integration with AI Models

- **TextModel.cs**: For natural language processing or text generation tasks.
- **ImageModel.cs**: For image recognition or generation tasks.

### Custom AI Functions

You can define your own AI functions in `AIFunctions.cs` to extend the capabilities of your application. Here's an example:
```csharp
public async Task<string> RetrieveLocalFile(string fileName)
{
    // Implementation to retrieve file content
    return await File.ReadAllTextAsync(fileName);
}
```

For more advanced AI integration, consider looking into third-party tools or services for additional functionality.

[Enhance with Third-Party Tools →](/ThirdPartyTools)
