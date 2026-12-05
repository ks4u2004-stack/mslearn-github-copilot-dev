# .NET Version Upgrade

## Upgrade Goal

Upgrade all .NET sample projects in this repository from .NET 9 to .NET 10 LTS.

## Scope

- Discovery mode: folder
- Path: `C:\Users\DELL\source\project\mslearn\mslearn-github-copilot-dev`
- Projects: all 26 .NET projects found under `LabFiles`
- Target framework: `net10.0`

## Workflow

- Mode: automatic
- Preserve pre-existing working-tree changes; do not stage or overwrite them.

## Source Control

- Working branch: `upgrade-dotnet`
- Commit strategy: do not commit; leave changes in the worktree for review.

## Upgrade Options

### Strategy
- Upgrade Strategy: Top-Down

### Project Structure
- Package Management: Central Package Management (CPM)

### Compatibility
- Unsupported Packages: Resolve Inline (2 incompatible package instances)

## Strategy

**Selected**: Top-Down
**Rationale**: The assessment covers 26 .NET 9 projects, exceeding the strategy's 15-project scale threshold.

### Execution Constraints

- Upgrade application projects before consolidating shared libraries.
- Temporarily multi-target shared libraries only where an application still needs the old target.
- Consolidate shared libraries after all dependent applications have moved to .NET 10.
- Validate project builds and applicable tests as each application group is upgraded.
- Do not create commits; preserve the user's confirmed source-control preference.
