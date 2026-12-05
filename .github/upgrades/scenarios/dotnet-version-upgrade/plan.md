# .NET Version Upgrade Plan

## Overview

**Target**: Upgrade all 26 SDK-style projects under `LabFiles` from `net9.0` to `net10.0`.
**Scope**: 26 projects across 11 executable applications, 10 supporting libraries, and 5 test projects; 147 package entries, including 2 incompatible package instances and 7 recommended package upgrades.

### Selected Strategy

**Top-Down (Application-First)** — Upgrade entry-point applications first, temporarily multi-targeting supporting libraries where needed.
**Rationale**: The assessment covers 26 projects, exceeding the strategy's 15-project scale threshold.

**Application priority and dependencies**: Begin with the standalone applications (ECommerceOrderAndReturn, ECommercePricingEngine, LoanApprovalWorkflow, ServerLogAnalysisUtility, and DataAnalyzerReporter), then ContosoOnlineStore with its test project, ECommerce.Console with ECommerce.ApplicationCore and ECommerce.Infrastructure, and the four Library.Console applications in LabFiles 02, 03, 04, and 05. Each Library.Console application depends on its matching Library.ApplicationCore and Library.Infrastructure projects; its UnitTests project is upgraded with that application. ContosoOnlineStore.Tests depends on ContosoOnlineStore. The ECommerce.Console application depends on ECommerce.ApplicationCore and ECommerce.Infrastructure.

**Phase 2 trigger**: Consolidate supporting libraries only after all 11 applications and their applicable tests target .NET 10 and no consumer needs `net9.0`.

## Upgrade Options

| Option | Selected | Why |
|--------|----------|-----|
| Upgrade Strategy | Top-Down | The assessment covers 26 projects, exceeding the strategy's 15-project scale threshold. |
| Package Management | Central Package Management (CPM) | With 26 SDK-style projects, central version management provides consistent package versions across the assessed scope. |
| Unsupported Packages | Resolve Inline | The assessment flags 2 incompatible package instances, a bounded scope to research and resolve within the owning project tasks. |

## Tasks

### 01-sdk-and-global-json: Verify .NET 10 toolchain

Confirm that the .NET 10 SDK is available for the upgrade and that any repository SDK pin permits the `net10.0` target. Keep the work on the confirmed `upgrade-dotnet` branch and retain the manual, no-commit workflow.

**Done when**: The .NET 10 SDK and repository SDK configuration support the planned target, with no commits created.

---

### 02-central-package-management: Centralize package versions

Introduce Central Package Management for the 26 in-scope projects, preserving the currently resolved package versions during the structural change. The assessment identifies 147 package entries, 7 recommended upgrades, and 2 incompatible package instances; track each finding to its owning application task so package compatibility work and any required source changes happen with that app's upgrade. Use targeted project-file edits to preserve unrelated pre-existing modifications in the 03/04/05 projects; do not stage or overwrite user work.

**Done when**: Package versions are centrally managed for the in-scope projects without unintended version changes, and the assessment's package findings are assigned to their project tasks.

---

### 03-ecommerce-order-return: Upgrade order and return application

Retarget the standalone `LabFiles/07-consolidate-duplicate-code/ECommerceOrderAndReturn` application to `net10.0` and address any package or build issues encountered during the framework change. This project has no project dependencies and is a straightforward early application upgrade.

**Done when**: The application targets `net10.0`, restores and builds successfully, and any applicable package findings—including incompatible references—are resolved inline in this task.

---

### 04-ecommerce-pricing-engine: Upgrade pricing engine

Retarget the standalone `LabFiles/09-simplify-complex-conditionals/ECommercePricingEngine` application to `net10.0`. Resolve any package or compilation issues associated with the TFM change without introducing unrelated behavior changes.

**Done when**: The application targets `net10.0`, restores and builds successfully, and any applicable package findings—including incompatible references—are resolved inline in this task.

---

### 05-loan-approval-workflow: Upgrade loan approval application

Retarget the standalone `LabFiles/09-simplify-complex-conditionals/LoanApprovalWorkflow` application to `net10.0`, addressing any framework-related build or package issues identified during implementation.

**Done when**: The application targets `net10.0`, restores and builds successfully, and any applicable package findings—including incompatible references—are resolved inline in this task.

---

### 06-server-log-analysis: Upgrade server log utility

Retarget `LabFiles/08-refactor-large-functions/ServerLogAnalysisUtility` to `net10.0`. The project has no project dependencies; retain its existing functionality while resolving any target-framework build issues.

**Done when**: The utility targets `net10.0`, restores and builds successfully, and any applicable package findings—including incompatible references—are resolved inline in this task.

---

### 07-data-analyzer-reporter: Upgrade data analyzer reporter

Retarget `LabFiles/10-implement-performance-profiling/DataAnalyzerReporter` to `net10.0`. Keep the change scoped to the framework upgrade and resolve any package or compilation issues found during the task.

**Done when**: The reporter targets `net10.0`, restores and builds successfully, and any applicable package findings—including incompatible references—are resolved inline in this task.

---

### 08-contoso-online-store: Upgrade Contoso store and tests

Upgrade `ContosoOnlineStore` and its dependent `ContosoOnlineStore.Tests` project together. The assessment reports five recommended package upgrades for the application and no binary or source-incompatible APIs; review the package recommendations, resolve any incompatible reference assigned to this group inline, and preserve the existing performance-profiling behavior as the projects move to `net10.0`.

**Done when**: Both projects target `net10.0`, applicable package findings—including any incompatible references—are resolved inline, the application and test project build, and the existing tests pass.

---

### 09-ecommerce-order-processing: Upgrade order processing application

Upgrade `ECommerce.Console` and its supporting `ECommerce.ApplicationCore` and `ECommerce.Infrastructure` projects. Keep the application-first transition buildable by temporarily multi-targeting the supporting libraries only where an unconverted consumer still requires `net9.0`; resolve any incompatible package instances assigned to these projects inline.

**Done when**: `ECommerce.Console` targets `net10.0`, its supporting libraries expose the required target frameworks, and the application dependency set restores and builds successfully with applicable package findings—including incompatible references—resolved inline.

---

### 10-library-analyze-document-code: Upgrade document analysis application

Upgrade the `Library.Console`, `Library.ApplicationCore`, `Library.Infrastructure`, and `UnitTests` projects in `LabFiles/02-analyze-document-code/AccelerateDevGHCopilot`. Move the console application and its applicable tests to `net10.0`, temporarily multi-targeting supporting libraries only while another consumer remains on `net9.0`; resolve any incompatible package references assigned to this group inline.

**Done when**: The application and its test project target `net10.0`, supporting libraries provide the targets required by remaining consumers, and the project group builds with applicable tests passing and any incompatible package references resolved inline.

---

### 11-library-develop-features: Upgrade code features application

Upgrade the matching `Library.Console`, `Library.ApplicationCore`, `Library.Infrastructure`, and `UnitTests` projects in `LabFiles/03-develop-code-features/AccelerateDevGHCopilot`. The assessment notes package recommendations for this group. Resolve any incompatible package references assigned to this group inline. Preserve pre-existing user modifications by making only necessary targeted changes; do not overwrite or stage user work, and leave the untracked Infrastructure test folder untouched.

**Done when**: The application and its test project target `net10.0`, required package findings are resolved, the project group builds with applicable tests passing, and pre-existing modifications and the untracked Infrastructure test folder remain intact and unstaged.

---

### 12-library-xunit-tests: Upgrade xUnit learning application

Upgrade the matching `Library.Console`, `Library.ApplicationCore`, `Library.Infrastructure`, and `UnitTests` projects in `LabFiles/04-develop-unit-tests-xunit/AccelerateDevGHCopilot`. Temporarily multi-target supporting libraries only when required by consumers not yet upgraded, and address package findings—including inline resolution of any incompatible references—as part of this application task. Preserve existing user modifications and do not stage or overwrite them; leave the untracked Infrastructure test folder untouched.

**Done when**: The application and its test project target `net10.0`, the project group builds with applicable tests passing, and pre-existing modifications and the untracked Infrastructure test folder remain intact and unstaged.

---

### 13-library-refactor-code: Upgrade refactoring application

Upgrade the matching `Library.Console`, `Library.ApplicationCore`, `Library.Infrastructure`, and `UnitTests` projects in `LabFiles/05-refactor-improve-existing-code/AccelerateDevGHCopilot`. Resolve any incompatible package references assigned to this group inline. Preserve pre-existing modifications through targeted edits only, do not stage or overwrite user work, and leave the untracked Infrastructure test folder untouched.

**Done when**: The application and its test project target `net10.0`, the project group builds with applicable tests passing, and pre-existing modifications and the untracked Infrastructure test folder remain intact and unstaged.

---

### 14-library-consolidation: Consolidate supporting libraries

After all applications have moved to .NET 10, remove temporary `net9.0` targets from the four Library.ApplicationCore projects, four Library.Infrastructure projects, and the ECommerce supporting libraries. Retain any non-TFM conditional behavior and avoid disturbing the preserved user work in the 03/04/05 projects or the untracked Infrastructure test folder.

**Done when**: All 26 in-scope projects target `net10.0`; temporary library multi-targeting is removed after confirming there are no remaining `net9.0` consumers; the entire in-scope project set builds; all applicable existing test suites pass; and the preserved user changes and untracked folder remain intact, unstaged, and uncommitted.
