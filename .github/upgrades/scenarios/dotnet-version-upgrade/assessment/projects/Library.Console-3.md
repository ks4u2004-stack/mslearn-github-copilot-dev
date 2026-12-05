# LabFiles\04-develop-unit-tests-xunit\AccelerateDevGHCopilot\src\Library.Console\Library.Console.csproj

[← Back to the assessment index](../../assessment.md)

## Project Info

- **Current Target Framework:** net9.0
- **Proposed Target Framework:** net10.0
- **SDK-style**: True
- **Project Kind:** DotNetCoreApp
- **Dependencies**: 2
- **Dependants**: 0
- **Number of Files**: 9
- **Number of Files with Incidents**: 1
- **Lines of Code**: 376
- **Estimated LOC to modify**: 0+ (at least 0.0% of the project)

## Related Projects

**Depends on (2)** — projects this one references:

- [C:\Users\DELL\source\project\mslearn\mslearn-github-copilot-dev\LabFiles\04-develop-unit-tests-xunit\AccelerateDevGHCopilot\src\Library.ApplicationCore\Library.ApplicationCore.csproj](../projects/Library.ApplicationCore-3.md)
- [C:\Users\DELL\source\project\mslearn\mslearn-github-copilot-dev\LabFiles\04-develop-unit-tests-xunit\AccelerateDevGHCopilot\src\Library.Infrastructure\Library.Infrastructure.csproj](../projects/Library.Infrastructure-3.md)

## Dependency Graph

Legend:
📦 SDK-style project
⚙️ Classic project

```mermaid
flowchart TB
    subgraph current["Library.Console.csproj"]
        MAIN["<b>📦&nbsp;Library.Console.csproj</b><br/><small>net9.0</small>"]
        click MAIN "../projects/Library.Console-3.md"
    end
    subgraph downstream["Dependencies (2)"]
        P9["<b>📦&nbsp;Library.ApplicationCore.csproj</b><br/><small>net9.0</small>"]
        P11["<b>📦&nbsp;Library.Infrastructure.csproj</b><br/><small>net9.0</small>"]
        click P9 "../projects/Library.ApplicationCore-3.md"
        click P11 "../projects/Library.Infrastructure-3.md"
    end
    MAIN --> P9
    MAIN --> P11

```

## API Compatibility

| Category | Count | Impact |
| :--- | :---: | :--- |
| 🔴 Binary Incompatible | 0 | High - Require code changes |
| 🟡 Source Incompatible | 0 | Medium - Needs re-compilation and potential conflicting API error fixing |
| 🔵 Behavioral change | 0 | Low - Behavioral changes that may require testing at runtime |
| ✅ Compatible | 16 |  |
| ***Total APIs Analyzed*** | ***16*** |  |

## NuGet Package Issues

| Package | Current Version | Suggested Version | Severity | Issue |
| :--- | :---: | :---: | :---: | :--- |
| Microsoft.Extensions.Configuration | 8.0.0 | 10.0.15 | 🟡 Potential | NuGet package upgrade is recommended |
| Microsoft.Extensions.Configuration.Json | 8.0.0 | 10.0.15 | 🟡 Potential | NuGet package upgrade is recommended |
| Microsoft.Extensions.DependencyInjection | 8.0.0 | 10.0.15 | 🟡 Potential | NuGet package upgrade is recommended |
| Microsoft.Extensions.DependencyInjection.Abstractions | 8.0.1 | 10.0.15 | 🟡 Potential | NuGet package upgrade is recommended |

Every project affected by these packages, and the versions the repository settles on: [aggregate NuGet packages](../nuget/aggregate-packages.md).

