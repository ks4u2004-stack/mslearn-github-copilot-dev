# LabFiles\04-develop-unit-tests-xunit\AccelerateDevGHCopilot\src\Library.Infrastructure\Library.Infrastructure.csproj

[← Back to the assessment index](../../assessment.md)

## Project Info

- **Current Target Framework:** net9.0
- **Proposed Target Framework:** net10.0
- **SDK-style**: True
- **Project Kind:** ClassLibrary
- **Dependencies**: 1
- **Dependants**: 2
- **Number of Files**: 3
- **Number of Files with Incidents**: 1
- **Lines of Code**: 340
- **Estimated LOC to modify**: 0+ (at least 0.0% of the project)

## Related Projects

**Depends on (1)** — projects this one references:

- [C:\Users\DELL\source\project\mslearn\mslearn-github-copilot-dev\LabFiles\04-develop-unit-tests-xunit\AccelerateDevGHCopilot\src\Library.ApplicationCore\Library.ApplicationCore.csproj](../projects/Library.ApplicationCore-3.md)

**Depended on by (2)** — projects that reference this one:

- [C:\Users\DELL\source\project\mslearn\mslearn-github-copilot-dev\LabFiles\04-develop-unit-tests-xunit\AccelerateDevGHCopilot\src\Library.Console\Library.Console.csproj](../projects/Library.Console-3.md)
- [C:\Users\DELL\source\project\mslearn\mslearn-github-copilot-dev\LabFiles\04-develop-unit-tests-xunit\AccelerateDevGHCopilot\tests\UnitTests\UnitTests.csproj](../projects/UnitTests-3.md)

## Dependency Graph

Legend:
📦 SDK-style project
⚙️ Classic project

```mermaid
flowchart TB
    subgraph upstream["Dependants (2)"]
        P10["<b>📦&nbsp;Library.Console.csproj</b><br/><small>net9.0</small>"]
        P12["<b>📦&nbsp;UnitTests.csproj</b><br/><small>net9.0</small>"]
        click P10 "../projects/Library.Console-3.md"
        click P12 "../projects/UnitTests-3.md"
    end
    subgraph current["Library.Infrastructure.csproj"]
        MAIN["<b>📦&nbsp;Library.Infrastructure.csproj</b><br/><small>net9.0</small>"]
        click MAIN "../projects/Library.Infrastructure-3.md"
    end
    subgraph downstream["Dependencies (1)"]
        P9["<b>📦&nbsp;Library.ApplicationCore.csproj</b><br/><small>net9.0</small>"]
        click P9 "../projects/Library.ApplicationCore-3.md"
    end
    P10 --> MAIN
    P12 --> MAIN
    MAIN --> P9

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

