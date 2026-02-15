---
name: gsd
description: Get Shit Done (GSD) - A light-weight and powerful meta-prompting, context engineering and spec-driven development system. Use this for structured project planning, execution, and milestone management.
---

# Get Shit Done (GSD)

GSD creates hierarchical project plans optimized for solo agentic development. It solves "context rot" by breaking work into atomic tasks executed in fresh contexts.

## Core Workflow

The GSD workflow consists of several phases:

1. **Project Initialization** (`/gsd:new-project`): Deep questioning, optional research, requirements definition, and roadmap creation.
2. **Phase Planning** (`/gsd:plan-phase`): Breaking a phase into concrete, actionable tasks.
3. **Execution** (`/gsd:execute-phase`): Executing the planned tasks.
4. **Verification** (`/gsd:verify-work`): Manual and automated verification of the work.

## Using GSD Workflows

When the user requests a GSD command or workflow, you MUST read and follow the corresponding workflow file from the `repo/get-shit-done/workflows/` directory.

### Key Workflow Files

- **Help**: [help.md](repo/get-shit-done/workflows/help.md)
- **New Project**: [new-project.md](repo/get-shit-done/workflows/new-project.md)
- **Plan Phase**: [plan-phase.md](repo/get-shit-done/workflows/plan-phase.md)
- **Execute Phase**: [execute-phase.md](repo/get-shit-done/workflows/execute-phase.md)
- **Progress**: [progress.md](repo/get-shit-done/workflows/progress.md)
- **Quick Mode**: [quick.md](repo/get-shit-done/workflows/quick.md)
- **Debug**: [diagnose-issues.md](repo/get-shit-done/workflows/diagnose-issues.md)

### Guidelines

- **Workspace**: All GSD artifacts should be stored in a `.planning/` directory within the project root.
- **State**: Maintain project state in `.planning/STATE.md`.
- **Atomic Commits**: Each completed task should be committed to git with a clear message.
- **Subagents**: For complex research or execution, use the `spawn` tool if available to maintain context hygiene.

For more details on any specific command, refer to the documentation in the `repo/` directory.
