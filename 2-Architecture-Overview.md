Dopeonomics is a modular React-based game designed to simulate underground economic planning. It uses local state and localStorage for persistence, moving toward a centralized global store architecture (`GameStore`).

#### Redundant with newest changes - needs replacement

---

## Project Structure

```
src/
├── components/             # UI Components
├── tabs/                   # Primary game views
├── utils/                  # Utility functions (e.g., storageService.js)
├── straindata.js           # Base drug/strain definitions
├── index.js                # App root entry
```

---

## State Management

**Current:**  
- Props and lifted state
- `useState` in top-level tabs
- `storageService.js` handles persistence to localStorage

**In Progress:**  
- Transitioning to `GameStore` (global state container via Zustand or React Context)

---

## Data Storage

**LocalStorage Keys (examples):**
- `productionPlans`
- `playerSupplies`
- `dailySales`
- `dealerTransactions`

These are loaded and saved manually via `storageService.js`. Future refactor will move this logic behind `GameStore` and validate structure before save.

---

## Core Features by Module

- **StrainCreator** → Plans and updates drug grows
- **ProductionPlanCard** → Renders and updates per-plan UI
- **SupplyManagementTab** → Buy/manage ingredients
- **CrewTab** (future) → Dealer distribution and stock control
- **Customer Management** (planned) → Player-side sales tracking

---

## Roadmap

- Refactor to `GameStore` for core systems
- Visual stats for sales, revenue, dealer output
- Modular supply and packaging logic
- Introduce customer tracking, deal planner

---

## Contribution / Workflow

This project originated from a fork of an existing repo and is evolving with respect to the original creators in mind.

- Issues are grouped by **iterations**
- Each feature or fix is developed in a dedicated `feat/*` branch
- Pull requests close the issue and update status on the board

---

*Keep this document updated as major system changes roll out (like data structure refactors or UI module shifts).*