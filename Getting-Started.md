
# Getting Started with AISmartTechTemplates

## Prerequisites

- [.NET 9.0 SDK](https://dotnet.microsoft.com/download/dotnet/9.0)
- [Visual Studio or Visual Studio Code](https://visualstudio.microsoft.com/) with C# support

## Installation

1. **Clone the Repository**: 
   ```bash
   git clone <your-repo-url>
   ```

2. **Install the Templates**: Navigate to the cloned directory and run:
   ```bash
   dotnet new --install ./AIBaseTemplate
   ```

## Using the Templates

To create a new project from the base template:
```bash
dotnet new aibasetemplate -n MyAIProject
```

Navigate to your new project and start developing:
```bash
cd MyAIProject
dotnet run
```

## Exploring Further

- **AIAspireTemplate**: For projects with .NET Aspire 9.0 integration, use:
  ```bash
  dotnet new aiaspiretemplate -n MyAIAspireProject
  ```

- **AdvancedAIAspireTemplate**: For advanced AI development with custom build tasks:
  ```bash
  dotnet new advancedaiaspiretemplate -n MyAdvancedProject
  ```

- **CustomizableAIAspireTemplate**: When you want to customize your setup during project creation:
  ```bash
  dotnet new customizableaiaspiretemplate -n MyCustomProject
  ```

Remember, each template builds upon the previous, enhancing your project with more features and capabilities. For detailed instructions on each template, refer to the [Template Overview](/TemplateOverview).

[Learn More About Templates](/TemplateOverview)
