This page documents each major UI and logic component in the Dopeonomics application, along with their purpose, props/state usage, and data responsibilities.

---

## UI Components

### `ProductionPlanCard.js`
> **Purpose:** Displays and controls one production plan  
**Props:**
- `plan`, `isExpanded`, `onToggleExpand`, `onUpdatePlan`, `onMarkAsSold`, `onRemove`, `onReproduce`
- `drugTypes`, `dealers`, `setDailySales`, `setDealerTransactions`, `effectColors`
**State:**
- `usePGA`: Whether this plan uses PGA
**Logic:**
- Handles yield calculation, packaging allocation, ingredient requirements
- Triggers updates via callbacks to parent component

---

### `StrainCreator.js`
> **Purpose:** Core interface for building, updating, and managing grow plans  
**State:**
- `productionPlans`, `selectedStrain`, `editingStrain`
- `dailySales`, `dealerTransactions`
**Functions:**
- `handleCreatePlan`, `handleUpdatePlan`, `handleRemovePlan`, `loadPlansFromStorage`, `savePlansToStorage`
**Data Handling:**
- Loads/saves from `localStorage` (to be refactored to GameStore)

---

### `SupplyManagementTab.js`
> **Purpose:** Lets players purchase and track supplies (ingredients, soil, boosters)  
**State:**
- `playerSupplies` (from localStorage)
**Functions:**
- `handlePurchase`, `calculateCosts`
**Planned Refactor:**
- Convert to `useGameStore` for inventory updates

---

## Utility & System Components

### `storageService.js`
> **Purpose:** Abstracts reading/writing data to localStorage  
**Key Functions:**
- `loadData(key)`, `saveData(key, value)`, `clearData(keys)`
**Planned Enhancements:**
- Type validation and fallback structures

---

### `straindata.js`
> **Purpose:** Defines base drug/strain options and ingredients  
**Structure:**
- Static list of strain objects
**Refactor Plan:**
- Extract constants into `seeds.js`, `ingredients.js`

---

### `index.js`
> **Purpose:** App entry point and component mounting  
**Behavior:**
- Renders main game layout and routes between tabs

---

## Tabs (Pages)

### `ProductionPlanningTab.js`
> **Purpose:** Hosts planning UI and all plan cards  
**State:**
- Passes down props to `ProductionPlanCard`  
**To be refactored:**
- Use GameStore instead of lifted state

---

### `CrewTab.js` (Planned)
> **Purpose:** Manage dealer distribution and assignments  
**Expected Features:**
- Assign packaging and strain stock
- Log payout and dealer stats

---

### `CustomerTab.js` (Planned)
> **Purpose:** Handle customer tracking and preferences  
**Expected Features:**
- View customer traits, preferences, unlock trees
- Track player sales by customer

---

*This document will evolve as components and systems are added or refactored.*
