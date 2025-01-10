
# Frequently Asked Questions (FAQ)

Here are some commonly asked questions about AISmartTechTemplates:

## General

**Q: What is AISmartTechTemplates?**

A: AISmartTechTemplates is a suite of .NET templates designed to provide a foundational infrastructure for building AI-smart technology applications. It leverages .NET 9.0 and .NET Aspire 9.0 to integrate AI functionalities efficiently.

**Q: How do I start using these templates?**

A: Start by following the instructions in our [Getting Started](/GettingStarted) guide. You'll need to clone the repository and install the templates using the `dotnet new` command.

## Templates

**Q: What are the different templates available?**

A: We offer four templates:
- **AIBaseTemplate**: Basic structure for AI projects.
- **AIAspireTemplate**: Extends AIBaseTemplate with .NET Aspire for cloud-native applications.
- **AdvancedAIAspireTemplate**: Adds advanced build customization for AI model management.
- **CustomizableAIAspireTemplate**: Allows customization during project creation.

For more details, see the [Template Overview](/TemplateOverview).

**Q: Can I customize these templates?**

A: Yes, especially with the CustomizableAIAspireTemplate, which uses `IWizard` for user input during template instantiation. You can also modify any template post-creation according to your needs.

## AI Integration

**Q: What is Symmetric Kernel in this context?**

A: Symmetric Kernel refers to our approach for managing AI functions within the templates. It provides a framework for orchestrating AI operations, making it easier to integrate and manage AI models. More details are in [AI Integration](/AIIntegration).

**Q: How do I integrate third-party AI models?**

A: While our templates provide a base for AI integration, for third-party models, you'll typically need to:
1. Add the necessary NuGet packages for the model.
2. Implement the model within the `AI` folder structure or extend the `Kernel.cs` class.
3. Use tools like MLflow or TensorBoard for tracking experiments, as mentioned in [ThirdPartyTools](/ThirdPartyTools).

## Development Tools

**Q: What tools do you recommend for development?**

A: We recommend:
- **Visual Studio** or **Visual Studio Code** for development.
- **GitHub Actions** for CI/CD.
- **SonarQube** for code quality.
- **Docker** for containerization.
- **Postman** or **Swagger** for API testing.
- **MLflow** or **TensorBoard** for AI model tracking. More in [ThirdPartyTools](/ThirdPartyTools).

**Q: How do I contribute to AISmartTechTemplates?**

A: Check out our [Contributing](/Contributing) guide for detailed steps on how to fork, clone, make changes, and submit pull requests.

## Support

**Q: Where can I get support if I encounter issues?**

A: For issues, please:
- Check if there's a similar issue in our GitHub issues.
- If not, open a new issue with as much detail as possible about the problem you're facing.

## License

**Q: What license does AISmartTechTemplates use?**

A: AISmartTechTemplates is licensed under [MIT License](link-to-license). By contributing, you agree that your contributions will be under this license as well.

If you have any questions not covered here, feel free to reach out through our GitHub issues or community forums.
