# Eleks SDK Documentation

Comprehensive documentation for Eleks SDK - a powerful development toolkit that provides reliable solutions for Java and .NET applications.

[**Live Documentation →**](https://eleks-sdk.vercel.app)

[![Eleks SDK Documentation](.github/screenshot.png)](https://eleks-sdk.vercel.app)

## About Eleks SDK

Eleks SDK is a **universal**, **reliable**, and **flexible** development toolkit that combines best practices and technologies for building modern applications. It provides:

- 🚀 **Quick Start** - minimal configuration to get started
- 🔧 **Modular Architecture** - use only the components you need
- 📚 **Complete Documentation** - detailed instructions and examples
- 🛡️ **Reliability** - proven solutions from the ELEKS team
- 🌍 **Cross-platform** - support for Java and .NET environments

## Platform Support

### Java
- **Minimum**: Java 8+
- **Recommended**: Java 11 or higher
- **Frameworks**: Spring Boot, Quarkus, Micronaut
- **Build Tools**: Maven, Gradle

### .NET
- **Minimum**: .NET 6.0+
- **Recommended**: .NET 8.0 or higher
- **Frameworks**: ASP.NET Core, Blazor, MAUI
- **Package Manager**: NuGet

## Quick Start

### Installation

**Java (Maven)**
```xml
<dependency>
    <groupId>com.eleks</groupId>
    <artifactId>eleks-sdk</artifactId>
    <version>1.0.0</version>
</dependency>
```

**.NET (Package Manager)**
```bash
Install-Package Eleks.SDK
```

### Basic Usage

**Java**
```java
EleksClient client = new EleksClient("your-api-key");
Response response = client.getData("user-123");
```

**.NET**
```csharp
var client = new EleksClient("your-api-key");
var response = await client.GetDataAsync("user-123");
```

## Documentation Development

This documentation is built with [Nextra](https://nextra.site) and deployed on Vercel.

### Local Development

1. Install dependencies:
   ```bash
   pnpm install
   ```

2. Start the development server:
   ```bash
   pnpm dev
   ```

3. Visit [localhost:3000](http://localhost:3000) to view the documentation

### Deployment

Click the button to clone this repository and deploy on Vercel:

[![Deploy with Vercel](https://vercel.com/button)](https://vercel.com/new/clone?s=https%3A%2F%2Fgithub.com%2Feleks%2Feleks-sdk-docs&showOptionalTeamCreation=false)

## Features

- **Multi-platform Support** - Java and .NET examples side-by-side
- **Interactive Examples** - Copy-paste ready code samples
- **Advanced Features** - OAuth, batch operations, streaming, error handling
- **Performance Optimized** - Built-in caching, connection pooling, retry logic
- **Enterprise Ready** - Security best practices and monitoring support

## Repository Structure

```
├── pages/
│   ├── index.mdx           # Introduction
│   ├── gettingStarted.mdx  # Installation & Quick Start
│   ├── advanced.mdx        # Advanced Features
│   ├── about.mdx          # About & Platform Details
│   └── _meta.tsx          # Navigation Configuration
├── theme.config.tsx       # Nextra Theme Configuration
├── next.config.js         # Next.js Configuration
└── README.md             # This file
```

## Contributing

We welcome contributions to improve the documentation! Please:

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Submit a pull request

## Support

- **Documentation**: [Eleks SDK Docs](https://eleks-sdk.vercel.app)
- **Issues**: [GitHub Issues](https://github.com/eleks/eleks-sdk/issues)
- **Enterprise Support**: [Contact ELEKS](https://eleks.com/contact)

## License

This project is licensed under the MIT License.

---

*Built by the [ELEKS](https://eleks.com) team with ❤️*