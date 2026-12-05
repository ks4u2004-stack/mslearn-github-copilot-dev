# LabFiles\08-refactor-large-functions\ECommerceOrderProcessing\src\ECommerce.Infrastructure\ECommerce.Infrastructure.csproj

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
- **Lines of Code**: 498
- **Estimated LOC to modify**: 0+ (at least 0.0% of the project)

## Related Projects

**Depends on (1)** — projects this one references:

- [C:\Users\DELL\source\project\mslearn\mslearn-github-copilot-dev\LabFiles\08-refactor-large-functions\ECommerceOrderProcessing\src\ECommerce.ApplicationCore\ECommerce.ApplicationCore.csproj](../projects/ECommerce.ApplicationCore.md)

**Depended on by (1)** — projects that reference this one:

- [C:\Users\DELL\source\project\mslearn\mslearn-github-copilot-dev\LabFiles\08-refactor-large-functions\ECommerceOrderProcessing\src\ECommerce.Console\ECommerce.Console.csproj](../projects/ECommerce.Console.md)

## Dependency Graph

Legend:
📦 SDK-style project
⚙️ Classic project

```mermaid
flowchart TB
    subgraph upstream["Dependants (1)"]
        P19["<b>📦&nbsp;ECommerce.Console.csproj</b><br/><small>net9.0</small>"]
        click P19 "../projects/ECommerce.Console.md"
    end
    subgraph current["ECommerce.Infrastructure.csproj"]
        MAIN["<b>📦&nbsp;ECommerce.Infrastructure.csproj</b><br/><small>net9.0</small>"]
        click MAIN "../projects/ECommerce.Infrastructure.md"
    end
    subgraph downstream["Dependencies (1)"]
        P18["<b>📦&nbsp;ECommerce.ApplicationCore.csproj</b><br/><small>net9.0</small>"]
        click P18 "../projects/ECommerce.ApplicationCore.md"
    end
    P19 --> MAIN
    MAIN --> P18

```

## API Compatibility

| Category | Count | Impact |
| :--- | :---: | :--- |
| 🔴 Binary Incompatible | 0 | High - Require code changes |
| 🟡 Source Incompatible | 0 | Medium - Needs re-compilation and potential conflicting API error fixing |
| 🔵 Behavioral change | 0 | Low - Behavioral changes that may require testing at runtime |
| ✅ Compatible | 108 |  |
| ***Total APIs Analyzed*** | ***108*** |  |

