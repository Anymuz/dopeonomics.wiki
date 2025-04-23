# Dopeonomics Wiki

## Introduction
Welcome to the development wiki for **Dopeonomics**, a strategic planning interface for the game *Schedule 1* Ooriginally conceptualised and created by [Fustashon](https://github.com/fustahson-lab/dopeonomics/commits?author=fustahson), this tool is built to help players plan, track, and manage drug production cycles, inventory, sales, and financial planning.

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

##  Branch Naming Convention

To maintain a clean, understandable Git workflow, the following naming conventions are used:

### Iteration Branches
These branches group features and tasks according to the iteration or dev cycle:
- `iteration-1-core-infrastructure`
- `iteration-2-base-planning`
- `iteration-3-advanced-features`

Use these branches to integrate all related work for a specific iteration.

### Feature Branches (within an iteration)
Each task or feature gets its own branch under a shared iteration label:
- `feature/iteration-1-refactor-supply-tab`
- `feature/iteration-1-game-store-integration`
- `feature/iteration-2-add-pgr-booster`
- `feature/iteration-3-create-plant-tab`

These branches are short-lived and should be merged back into their parent iteration branch upon completion.

### Bugfixes & Hotfixes
For addressing bugs or urgent fixes:
- `bugfix/fix-plan-card-expansion`
- `hotfix/reset-clears-keys`

Bugfixes are generally merged into the iteration branch they relate to. Hotfixes may be merged directly into `main` if they affect deployed code.

---

### Pull Requests

#### Target Branch
- Feature branches can be merge into their respective iteration branches.
- Iteration branches merge into `main` when completed.

#### Review Process
- All PRs will likely require at least one approval before merging.
- Include clear descriptions and reference any related issues.

---

### Testing

- Test all branches locally before pushing or opening a PR to keep the repository in working order.

---

### Documentation
- Summarize major iteration progress in `CHANGELOG.md`.
- If the change affects system structure, dependencies, or external integrations, it’s worth adding a short note in CHANGELOG.md.
- Notes are used only when necessary (e.g., complex logic or major changes to the architecture).


