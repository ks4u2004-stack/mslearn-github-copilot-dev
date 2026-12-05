# LabFiles\02-analyze-document-code\AccelerateDevGHCopilot\src\Library.ApplicationCore\Library.ApplicationCore.csproj

[← Back to the assessment index](../../assessment.md)

## Project Info

- **Current Target Framework:** net9.0
- **Proposed Target Framework:** net10.0
- **SDK-style**: True
- **Project Kind:** ClassLibrary
- **Dependencies**: 0
- **Dependants**: 3
- **Number of Files**: 15
- **Number of Files with Incidents**: 1
- **Lines of Code**: 280
- **Estimated LOC to modify**: 0+ (at least 0.0% of the project)

## Related Projects

**Depended on by (3)** — projects that reference this one:

- [C:\Users\DELL\source\project\mslearn\mslearn-github-copilot-dev\LabFiles\02-analyze-document-code\AccelerateDevGHCopilot\src\Library.Console\Library.Console.csproj](../projects/Library.Console.md)
- [C:\Users\DELL\source\project\mslearn\mslearn-github-copilot-dev\LabFiles\02-analyze-document-code\AccelerateDevGHCopilot\src\Library.Infrastructure\Library.Infrastructure.csproj](../projects/Library.Infrastructure.md)
- [C:\Users\DELL\source\project\mslearn\mslearn-github-copilot-dev\LabFiles\02-analyze-document-code\AccelerateDevGHCopilot\tests\UnitTests\UnitTests.csproj](../projects/UnitTests.md)

## Dependency Graph

Legend:
📦 SDK-style project
⚙️ Classic project

```mermaid
flowchart TB
    subgraph upstream["Dependants (3)"]
        P2["<b>📦&nbsp;Library.Console.csproj</b><br/><small>net9.0</small>"]
        P3["<b>📦&nbsp;Library.Infrastructure.csproj</b><br/><small>net9.0</small>"]
        P4["<b>📦&nbsp;UnitTests.csproj</b><br/><small>net9.0</small>"]
        click P2 "../projects/Library.Console.md"
        click P3 "../projects/Library.Infrastructure.md"
        click P4 "../projects/UnitTests.md"
    end
    subgraph current["Library.ApplicationCore.csproj"]
        MAIN["<b>📦&nbsp;Library.ApplicationCore.csproj</b><br/><small>net9.0</small>"]
        click MAIN "../projects/Library.ApplicationCore.md"
    end
    P2 --> MAIN
    P3 --> MAIN
    P4 --> MAIN

```

## API Compatibility

| Category | Count | Impact |
| :--- | :---: | :--- |
| 🔴 Binary Incompatible | 0 | High - Require code changes |
| 🟡 Source Incompatible | 0 | Medium - Needs re-compilation and potential conflicting API error fixing |
| 🔵 Behavioral change | 0 | Low - Behavioral changes that may require testing at runtime |
| ✅ Compatible | 0 |  |
| ***Total APIs Analyzed*** | ***0*** |  |

