# LabFiles\10-implement-performance-profiling\ContosoOnlineStore.Tests\ContosoOnlineStore.Tests.csproj

[← Back to the assessment index](../../assessment.md)

## Project Info

- **Current Target Framework:** net9.0
- **Proposed Target Framework:** net10.0
- **SDK-style**: True
- **Project Kind:** DotNetCoreApp
- **Dependencies**: 1
- **Dependants**: 0
- **Number of Files**: 4
- **Number of Files with Incidents**: 1
- **Lines of Code**: 195
- **Estimated LOC to modify**: 0+ (at least 0.0% of the project)

## Related Projects

**Depends on (1)** — projects this one references:

- [C:\Users\DELL\source\project\mslearn\mslearn-github-copilot-dev\LabFiles\10-implement-performance-profiling\ContosoOnlineStore\ContosoOnlineStore.csproj](../projects/ContosoOnlineStore.md)

## Dependency Graph

Legend:
📦 SDK-style project
⚙️ Classic project

```mermaid
flowchart TB
    subgraph current["ContosoOnlineStore.Tests.csproj"]
        MAIN["<b>📦&nbsp;ContosoOnlineStore.Tests.csproj</b><br/><small>net9.0</small>"]
        click MAIN "../projects/ContosoOnlineStore.Tests.md"
    end
    subgraph downstream["Dependencies (1)"]
        P24["<b>📦&nbsp;ContosoOnlineStore.csproj</b><br/><small>net9.0</small>"]
        click P24 "../projects/ContosoOnlineStore.md"
    end
    MAIN --> P24

```

## API Compatibility

| Category | Count | Impact |
| :--- | :---: | :--- |
| 🔴 Binary Incompatible | 0 | High - Require code changes |
| 🟡 Source Incompatible | 0 | Medium - Needs re-compilation and potential conflicting API error fixing |
| 🔵 Behavioral change | 0 | Low - Behavioral changes that may require testing at runtime |
| ✅ Compatible | 208 |  |
| ***Total APIs Analyzed*** | ***208*** |  |

## NuGet Package Issues

| Package | Current Version | Suggested Version | Severity | Issue |
| :--- | :---: | :---: | :---: | :--- |
| xunit | 2.4.2 | — | 🔵 Optional | NuGet package is deprecated |

Every project affected by these packages, and the versions the repository settles on: [aggregate NuGet packages](../nuget/aggregate-packages.md).

