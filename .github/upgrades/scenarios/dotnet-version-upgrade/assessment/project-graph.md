# Projects Relationship Graph

[← Back to the assessment index](../assessment.md)

Legend:
📦 SDK-style project
⚙️ Classic project

```mermaid
flowchart LR
    P1["<b>📦&nbsp;Library.ApplicationCore.csproj</b><br/><small>net9.0</small>"]
    P2["<b>📦&nbsp;Library.Console.csproj</b><br/><small>net9.0</small>"]
    P3["<b>📦&nbsp;Library.Infrastructure.csproj</b><br/><small>net9.0</small>"]
    P4["<b>📦&nbsp;UnitTests.csproj</b><br/><small>net9.0</small>"]
    P5["<b>📦&nbsp;Library.ApplicationCore.csproj</b><br/><small>net9.0</small>"]
    P6["<b>📦&nbsp;Library.Console.csproj</b><br/><small>net9.0</small>"]
    P7["<b>📦&nbsp;Library.Infrastructure.csproj</b><br/><small>net9.0</small>"]
    P8["<b>📦&nbsp;UnitTests.csproj</b><br/><small>net9.0</small>"]
    P9["<b>📦&nbsp;Library.ApplicationCore.csproj</b><br/><small>net9.0</small>"]
    P10["<b>📦&nbsp;Library.Console.csproj</b><br/><small>net9.0</small>"]
    P11["<b>📦&nbsp;Library.Infrastructure.csproj</b><br/><small>net9.0</small>"]
    P12["<b>📦&nbsp;UnitTests.csproj</b><br/><small>net9.0</small>"]
    P13["<b>📦&nbsp;Library.ApplicationCore.csproj</b><br/><small>net9.0</small>"]
    P14["<b>📦&nbsp;Library.Console.csproj</b><br/><small>net9.0</small>"]
    P15["<b>📦&nbsp;Library.Infrastructure.csproj</b><br/><small>net9.0</small>"]
    P16["<b>📦&nbsp;UnitTests.csproj</b><br/><small>net9.0</small>"]
    P17["<b>📦&nbsp;ECommerceOrderAndReturn.csproj</b><br/><small>net9.0</small>"]
    P18["<b>📦&nbsp;ECommerce.ApplicationCore.csproj</b><br/><small>net9.0</small>"]
    P19["<b>📦&nbsp;ECommerce.Console.csproj</b><br/><small>net9.0</small>"]
    P20["<b>📦&nbsp;ECommerce.Infrastructure.csproj</b><br/><small>net9.0</small>"]
    P21["<b>📦&nbsp;ServerLogAnalysisUtility.csproj</b><br/><small>net9.0</small>"]
    P22["<b>📦&nbsp;ECommercePricingEngine.csproj</b><br/><small>net9.0</small>"]
    P23["<b>📦&nbsp;LoanApprovalWorkflow.csproj</b><br/><small>net9.0</small>"]
    P24["<b>📦&nbsp;ContosoOnlineStore.csproj</b><br/><small>net9.0</small>"]
    P25["<b>📦&nbsp;ContosoOnlineStore.Tests.csproj</b><br/><small>net9.0</small>"]
    P26["<b>📦&nbsp;DataAnalyzerReporter.csproj</b><br/><small>net9.0</small>"]
    P2 --> P1
    P2 --> P3
    P3 --> P1
    P4 --> P1
    P6 --> P5
    P6 --> P7
    P7 --> P5
    P8 --> P5
    P10 --> P9
    P10 --> P11
    P11 --> P9
    P12 --> P9
    P12 --> P11
    P14 --> P13
    P14 --> P15
    P15 --> P13
    P16 --> P13
    P16 --> P15
    P19 --> P18
    P19 --> P20
    P20 --> P18
    P25 --> P24
    click P1 "projects/Library.ApplicationCore.md"
    click P2 "projects/Library.Console.md"
    click P3 "projects/Library.Infrastructure.md"
    click P4 "projects/UnitTests.md"
    click P5 "projects/Library.ApplicationCore-2.md"
    click P6 "projects/Library.Console-2.md"
    click P7 "projects/Library.Infrastructure-2.md"
    click P8 "projects/UnitTests-2.md"
    click P9 "projects/Library.ApplicationCore-3.md"
    click P10 "projects/Library.Console-3.md"
    click P11 "projects/Library.Infrastructure-3.md"
    click P12 "projects/UnitTests-3.md"
    click P13 "projects/Library.ApplicationCore-4.md"
    click P14 "projects/Library.Console-4.md"
    click P15 "projects/Library.Infrastructure-4.md"
    click P16 "projects/UnitTests-4.md"
    click P17 "projects/ECommerceOrderAndReturn.md"
    click P18 "projects/ECommerce.ApplicationCore.md"
    click P19 "projects/ECommerce.Console.md"
    click P20 "projects/ECommerce.Infrastructure.md"
    click P21 "projects/ServerLogAnalysisUtility.md"
    click P22 "projects/ECommercePricingEngine.md"
    click P23 "projects/LoanApprovalWorkflow.md"
    click P24 "projects/ContosoOnlineStore.md"
    click P25 "projects/ContosoOnlineStore.Tests.md"
    click P26 "projects/DataAnalyzerReporter.md"

```

