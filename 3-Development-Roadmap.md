## Work Categories

**Refactor**: Code restructuring for readability, modularity, or performance. No new features.

**Bug**: Issues affecting expected behavior or breaking functionality.

**Feature**: New functionality or capabilities being added to the application.

**Tech Debt**: Maintenance tasks to address shortcuts or non-ideal code patterns.

**Docs & Tests**: Improvements to documentation, manuals, or automated test coverage.

## Table of Contents

- [Work Categories](#work-categories)
- [Iteration 1: Core Infrastructure + Critical Bugs](#iteration-1-core-infrastructure--critical-bugs)
- [Iteration 2: Base Planning Setup](#iteration-2-base-planning-setup)
- [Iteration 3: Advanced Planning Features](#iteration-3-advanced-planning-features)
- [Iteration 4: Inventory and Distribution Overhaul](#iteration-4-inventory-and-distribution-overhaul)
- [Iteration 5: Financial and Sales Enhancements](#iteration-5-financial-and-sales-enhancements)
- [Iteration 6: Customer Insights and UX Polish](#iteration-6-customer-insights-and-ux-polish)

## Iteration 1: Core Infrastructure + Critical Bugs
(todo: Add latest issues both done and ongoing)

### Migrate from CRA to Vite
**Category:** Tech Debt  
**Status:** Completed

**Description:**  
Create React App (CRA) is now deprecated and no longer receiving updates. To modernize the development stack and ensure future compatibility, the project should be migrated to [Vite](https://vitejs.dev/). This will drastically improve build times, developer experience, and compatibility with newer libraries like Zustand.

**Subtasks:**
- [x] Remove `react-scripts` and CRA configs
- [x] Install Vite and related dependencies
- [x] Configure `vite.config.js` for React
- [x] Migrate `index.html` from CRA's `public` to Vite root
- [x]  Migrate useful components from original CRA solution
- [x] Update scripts in `package.json`
- [x] Test app boot and build compatibility
- [x] Commit under `iteration/1-core-infrastructure/vite-migration`

---

### Convert productionPlans to use GameStore

**Category:** Refactor  
**Status:** In Progress

**Description:**  
Refactor the handling of `productionPlans` to interact directly with `GameStore` and no longer rely on lifted state.

**Subtasks:**
- [x] Replace lifted state with GameStore hook
- [x] Persist updates directly through GameStore
- [x] Test for persistence consistency

---

### Refactor SupplyManagementTab to use useGameStore

**Category:** Refactor  
**Status:** In Progress

**Description:**  
Update `SupplyManagementTab` to consume and update supply data via the new `GameStore` structure.

**Subtasks:**
- [x] Replace `useState` with `useGameStore`
- [x] Ensure real-time supply syncing
- [x] Test purchase interactions

---

### Document custom useGameStore usage in README

**Category:** Docs & Tests  
**Status:** Pending

**Description:**  
Add a usage example and explanation of the new `useGameStore` hook in the project README.

**Subtasks:**
- [ ] Write `useGameStore` setup steps
- [ ] Include code example for common usage
- [ ] Link to `GameStore` initialization guide

---

### Add type validation to StorageService load functions

**Category:** Tech Debt  
**Status:** Pending

**Description:**  
Introduce schema validation or type checks when loading data from `StorageService`.

**Subtasks:**
- [ ] Define expected structure for each storage key
- [ ] Validate JSON structure upon load
- [ ] Log or fallback gracefully on errors

---

### Extract seed and ingredient constants from straindata.js

**Category:** Tech Debt  
**Status:** Pending

**Description:**  
Move constants into separate dedicated files/modules to improve maintainability and separation of concerns.

**Subtasks:**
- [ ] Identify constant groups
- [ ] Create `seedConstants.js` and `ingredientConstants.js`
- [ ] Refactor imports to use new modules

---

### Resetting game state doesn’t always clear all keys

**Category:** Bug  
**Status:** Pending

**Description:**  
Ensure full wipe of all known keys from `localStorage` on reset.

**Subtasks:**
- [ ] List all relevant `localStorage` keys
- [ ] Ensure each is cleared on reset
- [ ] Add fallback wipe routine

---

## Iteration 2: Base Planning Setup

### Add Base Strain Definitions

**Category:** Feature  
**Status:** Pending

**Description:**  
Add foundational strains (OG Kush, Sour Diesel, Blue Dream, Girl Scout Cookies) to `straindata.js`. Each strain should include tier, yield, and grow time values without additional ingredients.

**Subtasks:**
- [ ] Add OG Kush, Sour Diesel, Blue Dream, Girl Scout Cookies to `straindata.js`
- [ ] Ensure each includes `tier`, `yield`, and `growTime` fields
- [ ] Leave `ingredients` field empty

---

### Integrate PGR Booster Logic

**Category:** Feature  
**Status:** Pending

**Description:**  
Allow optional use of PGR during grow planning to increase yield by 20%. Deduct from supplies and include in cost-per-bud calculations.

**Subtasks:**
- [ ] Add PGR toggle to `ProductionPlanningTab`
- [ ] Apply 20% yield boost per plant if PGR is used and available
- [ ] Deduct 1 PGR per plant from inventory
- [ ] Add PGR to supply list and purchase logic (cost: 30)
- [ ] Factor PGR into cost-per-bud calculations
- [ ] Show yield and cost feedback in plan summary

---

### Integrate Fertilizer Logic

**Category:** Feature  
**Status:** Pending

**Description:**  
Add Fertilizer as a grow booster that improves plant quality (future feature) and slightly increases yield. Costs and logic to be defined in inventory and grow process.

**Subtasks:**
- [ ] Add Fertilizer to supplies tab with cost (TBD)
- [ ] Add Fertilizer toggle to plan creation UI
- [ ] Deduct Fertilizer from inventory per plant if used
- [ ] Apply slight yield increase (e.g. +10%) if used
- [ ] Tag future data point for quality impact

---

### Integrate Speedgrow Logic

**Category:** Feature  
**Status:** Pending

**Description:**  
Add Speedgrow as a booster that reduces grow time per plan. Should appear in UI as an optional toggle and cost time-adjusted yield.

**Subtasks:**
- [ ] Add Speedgrow to supplies tab with cost (TBD)
- [ ] Add toggle to enable Speedgrow on a plan
- [ ] Reduce grow time value on affected strains
- [ ] Deduct Speedgrow from inventory per plant used

---

### Plan cards re-expand unexpectedly after update

**Category:** Bug  
**Status:** Pending

**Description:**  
Fix bug where collapsing state of cards resets after a plan is updated.

**Subtasks:**
- [ ] Reproduce scenario
- [ ] Isolate expand/collapse logic
- [ ] Retain expand state after updates

---

## Iteration 3: Advanced Planning Features

### Enable Ingredient Requirement Checks Before Planning

**Category:** Feature  
**Status:** Pending

**Description:**  
Prevent users from marking steps complete unless they have the required supplies (soil, ingredients, packaging). Sync with supply tab data.

**Subtasks:**
- [ ] Show missing item checklist in plan card
- [ ] Disable marking item as ready if not in inventory

---

### Support Mixed Packaging (Baggies + Jars) in Plans

**Category:** Feature  
**Status:** Pending

**Description:**  
Allow plans to use both packaging types. Ensure jars only accept full units (e.g. 5 buds). Validate against jar constraints and log packaging breakdown.

**Subtasks:**
- [ ] Allow packaging split input in plan builder
- [ ] Validate jar rules (5 buds per jar minimum)
- [ ] Update packaging cost and supply calculations
- [ ] Log packaging allocation for each plan

---

### Create Plant Management Tab

**Category:** Feature  
**Status:** Pending

**Description:**  
Add a UI tab to manage individual plants, including location, soil tier, lamp type, and remaining soil usage. Display setup costs and enforce availability when planning grows.

**Subtasks:**
- [ ] Add table listing all plant setups
- [ ] Track soil tier and remaining uses
- [ ] Record lamp and container configuration
- [ ] Add button to clear used soil manually
- [ ] Integrate selection of plants into planning process

---

### Split Harvesting Into Separate Plan Steps

**Category:** Feature  
**Status:** Pending

**Description:**  
Separate the harvest process into its own confirmation step. Prevent drugs from being added to inventory until harvesting is explicitly marked complete.

**Subtasks:**
- [ ] Add "Harvest Plan" step for completed grow
- [ ] Disallow inventory update until harvest is confirmed
- [ ] Include yield summary and treatment impact in harvest screen
- [ ] Record timestamp of each harvest

---

### Remove Packaging Selection from Create Strain

**Category:** Refactor  
**Status:** Pending

**Description:**  
Packaging type should not be selected during strain creation. Instead, it will be specified during the planning phase for flexibility and modularity.

**Subtasks:**
- [ ] Remove packaging option from strain creation modal
- [ ] Ensure packaging selection occurs only in planning UI
- [ ] Migrate any existing data structures affected

---

### Ensure Weed-Specific Growth Logic Is Encapsulated

**Category:** Bug  
**Status:** Pending

**Description:**  
Restrict soil tiers, plant boosts, and grow logic to only apply to `drugType === 'weed'`. Prevent logic leaks into other drug types as more are added in future.

**Subtasks:**
- [ ] Add type checks to each growth-modifying function
- [ ] Add tests or logging to verify weed-specific behavior
- [ ] Confirm other drug types bypass weed logic safely

---
## Iteration 4: Inventory and Distribution Overhaul

### Move Stock Assignment to Dealers Under Crew Tab

**Category:** Feature  
**Status:** Pending

**Description:**  
Transfer all distribution and dealer assignments to the Crew tab. Track which dealer receives which product and how much. Ensure drugs are deducted from inventory at time of assignment.

**Subtasks:**
- [ ] Remove dealer assignment from ProductionPlanningTab
- [ ] Add dealer assignment UI to Crew tab
- [ ] Enable assigning drugs and packaging from inventory
- [ ] Deduct assigned items from inventory immediately
- [ ] Allow manual logging of sales and money collection

---

### Allow Optional Packaging Station (future)

**Category:** Feature  
**Status:** Pending

**Description:**  
Lay the foundation for a future UI that allows packaging raw drugs manually before assigning them to dealers or selling personally.

**Subtasks:**
- [ ] Create a stubbed packaging UI section
- [ ] Allow moving raw drug inventory into packaged form
- [ ] Record packaging method and units created
- [ ] Store packaging costs and validate inventory match

---

### Track Dealer & Personal Sales Logs Separately

**Category:** Feature  
**Status:** Pending

**Description:**  
Create separate logs for dealer vs player sales. Track packaging, profit, price, and strain per entry. Support samples and sales at zero price.

**Subtasks:**
- [ ] Store personal sales with detailed log
- [ ] Track dealer sales separately
- [ ] Add fields for quantity, packaging, income, cost, and profit
- [ ] Tag entries as "sample", "sale", or "loss"
- [ ] Allow manual correction or deletion

---

### Track Dealer Product Stats Over Time

**Category:** Feature  
**Status:** Pending

**Description:**  
Track product performance by dealer over time. Show most frequently sold items, average sale price, and average daily volumes to support player strategy.

**Subtasks:**
- [ ] Log each sale with timestamp and dealer reference
- [ ] Calculate and display average daily sales per strain
- [ ] Display preferred packaging types per dealer
- [ ] Generate reports by dealer or strain

---

### Allow Inventory Loss Logging (e.g. Arrests)

**Category:** Feature  
**Status:** Pending

**Description:**  
Allow players to log losses (e.g. confiscation, spoilage). This includes amount lost, type of item, and cause.

**Subtasks:**
- [ ] Add form to log lost inventory
- [ ] Include fields for quantity, item type, and reason
- [ ] Deduct lost quantity from inventory immediately
- [ ] Store logs for review and export

---

### Fix Cost Field in Personal Sales

**Category:** Bug  
**Status:** Pending

**Description:**  
Fix issue where sale price and cost do not update correctly in the personal sales form. Ensure free samples and loss tracking are also supported.

**Subtasks:**
- [ ] Fix cost input binding in form
- [ ] Add support for sample entry (zero-price)
- [ ] Validate UI and backend values
- [ ] Confirm profit/loss calculations are accurate

---

## Iteration 5: Financial and Sales Enhancements

### Add General Expenses Log

**Category:** Feature  
**Status:** Pending

**Description:**  
Create a UI for logging business-related expenses that aren’t tied to ingredient or packaging purchases. This supports better profit tracking and planning.

**Subtasks:**
- [ ] Add form for manual expense entry
- [ ] Include fields for date, category, and amount
- [ ] Separate from other inventory purchases
- [ ] Display expense logs in a scrollable history view
- [ ] Calculate cumulative expense totals

---

### Implement Deal Planning Interface

**Category:** Feature  
**Status:** Pending

**Description:**  
Enable players to log future customer deals. This allows for inventory allocation and production planning based on demand forecasts.

**Subtasks:**
- [ ] Create deal entry form (customer, product, quantity, price, date)
- [ ] Add "deal planner" view for upcoming sales
- [ ] Display current, committed, and projected stock
- [ ] Show warning if planned deals exceed inventory
- [ ] Allow one-click navigation to production for understock

---

## Iteration 6: Customer Insights and UX Polish

### Add Customer Management Tab

**Category:** Feature  
**Status:** Pending

**Description:**  
Introduce a customer management interface showing customer profiles, purchase behavior, unlock conditions, and assigned dealers.

**Subtasks:**
- [ ] Create tab to view all customers
- [ ] Show favorite effects, price range, and average quantity purchased
- [ ] Display unlock conditions and current status
- [ ] Allow toggling customer unlocks manually

---

### Track Most Common Personal Purchase Per Customer

**Category:** Feature  
**Status:** Pending

**Description:**  
Track and display the most frequently purchased strain or product by each customer from player sales.

**Subtasks:**
- [ ] Log product sold per customer
- [ ] Analyze frequency and determine favorite
- [ ] Show favorite strain/effect in customer profile

---

### Integrate Customer When Player Logs Sales

**Category:** Feature  
**Status:** Pending

**Description:**  
When logging a personal sale, allow the player to assign a customer. This will feed into customer stats and unlock mechanics.

**Subtasks:**
- [ ] Add customer dropdown to personal sale logging
- [ ] Associate sale with customer in database
- [ ] Update customer stats and logs accordingly

---

### Store Favourite Effects, Home, and Connections

**Category:** Feature  
**Status:** Pending

**Description:**  
Enhance each customer profile with detailed metadata including favorite effects, home location, and unlockable dealer/supplier connections.

**Subtasks:**
- [ ] Add fields for favorite effects and home zone
- [ ] Track connections that can be unlocked via the customer
- [ ] Reflect unlock progress in UI

