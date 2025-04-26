# Dopeonomics Wiki

## Introduction
Welcome to the development wiki for **Dopeonomics**, a strategic planning interface for the game *Schedule 1* Originally conceptualized and created by [Fustashon](https://github.com/fustahson-lab/dopeonomics/commits?author=fustahson), this tool is built to help players plan, track, and manage drug production cycles, inventory, sales, and financial planning.

### Developer Overview

The system is being refactored to use centralized state management (`GameStore`), a robust supply and growth simulation, and modern dealer/customer tracking.

### Iteration Overview

| Iteration | Focus                                                         |
|-----------|---------------------------------------------------------------|
| 1         | Core Infrastructure + Critical Bugs                           |
| 2         | Base Planning Setup                                           |
| 3         | Advanced Planning Features                                    |
| 4         | Inventory and Distribution Overhaul                           |
| 5         | Financial and Sales Enhancements                              |
| 6         | Customer Insights and UX Polish                               |

---

### Contents

- [Developer Documentation](./1-Developer-Documentation)
- [Architecture Overview](./2-Architecture-Overview)
- [Development Roadmap](./3-Development-Roadmap)
- [Component Breakdown](./4-Component-Breakdown)
- [Data Flow and Storage](./5-Data-Flow-and-Storage)
- [Growth System Design](./6-Growth-System-Design)
- [Sales and Distribution Flow](./7-Sales-Distribution)
- [Development Iterations](./8-Development-Iterations)

## Project Overview

**Dopeonomics** is a standalone planning and simulation tool intended for use alongside *Schedule 1*.  
It supports decision-making, inventory tracking, sales planning, and gameplay strategy through interactive, data-driven interfaces.

This wiki documents its architecture, systems, and development roadmap.

## Contribution & Workflow

### Branching Strategy
Maintain a clean Git history using a structured branching approach:

- **Main Branch (`main`)**:  
  - Always production-ready and stable.
  - Only merge into main through Pull Requests (PRs).

- **Iteration Branches (`iteration/{number}-{short-description}-main`)**:  
  - Example: `iteration/1-core-infrastructure-main`
  - Groups related work into stages or development cycles.

- **Feature/Issue Branches (`iteration/{number}-{short-description}/{feature-or-fix-name}`)**:  
  - Example: `iteration/1-core-infrastructure/vite-rebuild`
  - Example: `iteration/1-core-infrastructure/refactor-supply-tab`
  - These are short-lived and tied to specific issues/tasks.

- ** For addressing bugs or urgent fixes**:
  - `bugfix/fix-plan-card-expansion`
  - `hotfix/reset-clears-keys`

### Pull Requests
- **Always create a Pull Request (PR)** when merging into `iteration/{number}-{short-description}-main`.
- Link PRs to the corresponding project issue.
- Small PRs are preferred (they're easier to review).
- PRs require a self-review before merging.
- Only once an iteration is fully complete make a PR to merge `iteration/{number}-{short-description}-main` into main.

### Testing
- Test features manually before pushing branches.
- Any future automated tests will be added here.

### Deployment
- Only code in `main` is considered deployable.
- Iteration branches and feature branches are for active development.

### Documentation
- Significant features/changes must update related docs if necessary.
- Add notes or changes to `CHANGELOG.md` at the end of an iteration.

---

