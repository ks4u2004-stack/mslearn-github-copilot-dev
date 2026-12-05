# LabFiles\08-refactor-large-functions\ECommerceOrderProcessing\src\ECommerce.Console\ECommerce.Console.csproj

[← Back to the assessment index](../../assessment.md)

## Project Info

- **Current Target Framework:** net9.0
- **Proposed Target Framework:** net10.0
- **SDK-style**: True
- **Project Kind:** DotNetCoreApp
- **Dependencies**: 2
- **Dependants**: 0
- **Number of Files**: 1
- **Number of Files with Incidents**: 1
- **Lines of Code**: 109
- **Estimated LOC to modify**: 0+ (at least 0.0% of the project)

## Related Projects

**Depends on (2)** — projects this one references:

- [C:\Users\DELL\source\project\mslearn\mslearn-github-copilot-dev\LabFiles\08-refactor-large-functions\ECommerceOrderProcessing\src\ECommerce.ApplicationCore\ECommerce.ApplicationCore.csproj](../projects/ECommerce.ApplicationCore.md)
- [C:\Users\DELL\source\project\mslearn\mslearn-github-copilot-dev\LabFiles\08-refactor-large-functions\ECommerceOrderProcessing\src\ECommerce.Infrastructure\ECommerce.Infrastructure.csproj](../projects/ECommerce.Infrastructure.md)

## Dependency Graph

Legend:
📦 SDK-style project
⚙️ Classic project

```mermaid
flowchart TB
    subgraph current["ECommerce.Console.csproj"]
        MAIN["<b>📦&nbsp;ECommerce.Console.csproj</b><br/><small>net9.0</small>"]
        click MAIN "../projects/ECommerce.Console.md"
    end
    subgraph downstream["Dependencies (2)"]
        P18["<b>📦&nbsp;ECommerce.ApplicationCore.csproj</b><br/><small>net9.0</small>"]
        P20["<b>📦&nbsp;ECommerce.Infrastructure.csproj</b><br/><small>net9.0</small>"]
        click P18 "../projects/ECommerce.ApplicationCore.md"
        click P20 "../projects/ECommerce.Infrastructure.md"
    end
    MAIN --> P18
    MAIN --> P20

```

## API Compatibility

| Category | Count | Impact |
| :--- | :---: | :--- |
| 🔴 Binary Incompatible | 0 | High - Require code changes |
| 🟡 Source Incompatible | 0 | Medium - Needs re-compilation and potential conflicting API error fixing |
| 🔵 Behavioral change | 0 | Low - Behavioral changes that may require testing at runtime |
| ✅ Compatible | 5 |  |
| ***Total APIs Analyzed*** | ***5*** |  |

