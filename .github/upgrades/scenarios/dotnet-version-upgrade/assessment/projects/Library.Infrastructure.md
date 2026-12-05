# LabFiles\02-analyze-document-code\AccelerateDevGHCopilot\src\Library.Infrastructure\Library.Infrastructure.csproj

[← Back to the assessment index](../../assessment.md)

## Project Info

- **Current Target Framework:** net9.0
- **Proposed Target Framework:** net10.0
- **SDK-style**: True
- **Project Kind:** ClassLibrary
- **Dependencies**: 1
- **Dependants**: 1
- **Number of Files**: 3
- **Number of Files with Incidents**: 1
- **Lines of Code**: 340
- **Estimated LOC to modify**: 0+ (at least 0.0% of the project)

## Related Projects

**Depends on (1)** — projects this one references:

- [C:\Users\DELL\source\project\mslearn\mslearn-github-copilot-dev\LabFiles\02-analyze-document-code\AccelerateDevGHCopilot\src\Library.ApplicationCore\Library.ApplicationCore.csproj](../projects/Library.ApplicationCore.md)

**Depended on by (1)** — projects that reference this one:

- [C:\Users\DELL\source\project\mslearn\mslearn-github-copilot-dev\LabFiles\02-analyze-document-code\AccelerateDevGHCopilot\src\Library.Console\Library.Console.csproj](../projects/Library.Console.md)

## Dependency Graph

Legend:
📦 SDK-style project
⚙️ Classic project

```mermaid
flowchart TB
    subgraph upstream["Dependants (1)"]
        P2["<b>📦&nbsp;Library.Console.csproj</b><br/><small>net9.0</small>"]
        click P2 "../projects/Library.Console.md"
    end
    subgraph current["Library.Infrastructure.csproj"]
        MAIN["<b>📦&nbsp;Library.Infrastructure.csproj</b><br/><small>net9.0</small>"]
        click MAIN "../projects/Library.Infrastructure.md"
    end
    subgraph downstream["Dependencies (1)"]
        P1["<b>📦&nbsp;Library.ApplicationCore.csproj</b><br/><small>net9.0</small>"]
        click P1 "../projects/Library.ApplicationCore.md"
    end
    P2 --> MAIN
    MAIN --> P1

```

## API Compatibility

| Category | Count | Impact |
| :--- | :---: | :--- |
| 🔴 Binary Incompatible | 0 | High - Require code changes |
| 🟡 Source Incompatible | 0 | Medium - Needs re-compilation and potential conflicting API error fixing |
| 🔵 Behavioral change | 0 | Low - Behavioral changes that may require testing at runtime |
| ✅ Compatible | 72 |  |
| ***Total APIs Analyzed*** | ***72*** |  |

## NuGet Package Issues

| Package | Current Version | Suggested Version | Severity | Issue |
| :--- | :---: | :---: | :---: | :--- |
| Microsoft.Extensions.Configuration | 8.0.0 | 10.0.15 | 🟡 Potential | NuGet package upgrade is recommended |

Every project affected by these packages, and the versions the repository settles on: [aggregate NuGet packages](../nuget/aggregate-packages.md).

