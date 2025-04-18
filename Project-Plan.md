# Dopeonomics Complete Project Planning with Iterations

# Work Categories

**Refactor**: Code restructuring for readability, modularity, or performance. No new features.

**Bug**: Issues affecting expected behavior or breaking functionality.

**Feature**: New functionality or capabilities being added to the application.

**Tech Debt**: Maintenance tasks to address shortcuts or non-ideal code patterns.

**Docs & Tests**: Improvements to documentation, manuals, or automated test coverage.
## Iteration 1: Core Architecture & Stability

### Convert productionPlans to use GameStore

**Category:** Refactor  
**Status:** Pending

**Description:**  
Refactor the handling of productionPlans to interact directly with GameStore and no longer rely on lifted state.

**Subtasks:**
- [ ] Replace lifted state with GameStore hook
- [ ] Persist updates directly through GameStore
- [ ] Test for persistence consistency

---

### Refactor SupplyManagementTab to use useGameStore

**Category:** Refactor  
**Status:** Pending

**Description:**  
Update SupplyManagementTab to consume and update supply data via the new GameStore structure.

**Subtasks:**
- [ ] Replace useState with useGameStore
- [ ] Ensure real-time supply syncing
- [ ] Test purchase interactions

---

### Add type validation to StorageService load functions

**Category:** Tech Debt  
**Status:** Pending

**Description:**  
Introduce schema validation or type checks when loading data from StorageService.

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
- [ ] Create seedConstants.js and ingredientConstants.js
- [ ] Refactor imports to use new modules

---

### Document custom useGameStore usage in README

**Category:** Docs & Tests  
**Status:** Pending

**Description:**  
Add a usage example and explanation of the new useGameStore hook in the project README.

**Subtasks:**
- [ ] Write useGameStore setup steps
- [ ] Include code example for common usage
- [ ] Link to GameStore initialization guide

---

### Resetting game state doesn’t always clear all keys

**Category:** Bug  
**Status:** Pending

**Description:**  
Ensure full wipe of all known keys from localStorage on reset.

**Subtasks:**
- [ ] List all relevant localStorage keys
- [ ] Ensure each is cleared on reset
- [ ] Add fallback wipe routine

---

### Plan cards re-expand unexpectedly after update

**Category:** Bug  
**Status:** Pending

**Description:**  
Fix bug where collapsing state of cards resets after plan update.

**Subtasks:**
- [ ] Reproduce scenario
- [ ] Isolate expand/collapse logic
- [ ] Retain expand state after updates

---
## Iteration 2: Grow System & Boosters Foundation

### Add Base Strain Definitions

**Category:** Backlog  
**Status:** Pending

**Description:**  
Add foundational strains (OG Kush, Sour Diesel, Blue Dream, Girl Scout Cookies) to straindata.js. Each strain should include tier, yield, and grow time values without additional ingredients.

**Subtasks:**
- [ ] Add OG Kush, Sour Diesel, Blue Dream, Girl Scout Cookies to straindata.js
- [ ] Ensure each includes tier, yield, and growTime fields
- [ ] Leave ingredients field empty

---

### Integrate PGA Booster Logic

**Category:** Backlog  
**Status:** Pending

**Description:**  
Allow optional use of PGA during grow planning to increase yield by 20%. Deduct from supplies and include in cost-per-bud calculations.

**Subtasks:**
- [ ] Add PGA toggle to ProductionPlanningTab
- [ ] Apply 20% yield boost per plant if PGA is used and available
- [ ] Deduct 1 PGA per plant from inventory
- [ ] Add PGA to supply list and purchase logic (cost: 30)
- [ ] Factor PGA into cost-per-bud calculations
- [ ] Show yield and cost feedback in plan summary

---

### Integrate Fertilizer Logic

**Category:** Backlog  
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

**Category:** Backlog  
**Status:** Pending

**Description:**  
Add Speedgrow as a booster that reduces grow time per plan. Should appear in UI as an optional toggle and cost time-adjusted yield.

**Subtasks:**
- [ ] Add Speedgrow to supplies tab with cost (TBD)
- [ ] Add toggle to enable Speedgrow on a plan
- [ ] Reduce grow time value on affected strains
- [ ] Deduct Speedgrow from inventory per plant used

---

### Ensure Weed-Specific Growth Logic Is Encapsulated

**Category:** Backlog  
**Status:** Pending

**Description:**  
Make sure logic for plant-based growth and soil tiers is only applied to drugType === 'weed'.

**Subtasks:**
- [ ] Wrap grow/soil logic in weed-only conditionals
- [ ] Ensure compatibility for future drug types

---
## Iteration 3: Supply-Driven Planning

### Enable Ingredient Requirement Checks Before Planning

**Category:** Backlog  
**Status:** Pending

**Description:**  
Prevent users from marking steps complete unless they have the required supplies (soil, ingredients, packaging). Sync with supply tab data.

**Subtasks:**
- [ ] Show missing item checklist in plan card
- [ ] Disable marking item as ready if not in inventory

---

### Support Mixed Packaging (Baggies + Jars) in Plans

**Category:** Backlog  
**Status:** Pending

**Description:**  
Allow plans to use both packaging types. Ensure jars only accept full units (e.g. 5 buds).

**Subtasks:**
- [ ] Allow packaging split input
- [ ] Validate jar integrity rules
- [ ] Update packaging cost calculations

---

### Remove Packaging Selection from Create Strain

**Category:** Backlog  
**Status:** Pending

**Description:**  
Refactor to eliminate packaging type from strain creation menu. Packaging is defined during production plan only.

**Subtasks:**
- [ ] Remove packaging type from strain UI
- [ ] Add packaging to plan builder interface

---

### Split Harvesting Into Separate Plan Steps

**Category:** Backlog  
**Status:** Pending

**Description:**  
Each plan should require explicit harvest steps to be marked complete. Yield should not be added to inventory until harvested.

**Subtasks:**
- [ ] Add harvest button to ready plans
- [ ] Separate raw drug allocation from grow completion
- [ ] Log harvest yields with treatment modifiers

---
## Iteration 4: Grow Management & Tracking

### Create Plant Management Tab

**Category:** Backlog  
**Status:** Pending

**Description:**  
Add a UI tab to manage plants, their growing conditions, and remaining soil value. Each grow affects soil, light, and water usage.

**Subtasks:**
- [ ] Add table of plant setups
- [ ] Track soil usage per slot
- [ ] Allow clearing/cleaning of used soil

---

### Allow Inventory Loss Logging (e.g. Arrests)

**Category:** Backlog  
**Status:** Pending

**Description:**  
Enable players to log manual inventory losses. Specify amount, reason, and date. Reflect deduction in total inventory.

**Subtasks:**
- [ ] Add loss entry form
- [ ] Mark inventory type and value lost
- [ ] Log reason and attach timestamp

---
## Iteration 5: Inventory Logistics & Dealer Flow

### Move Stock Assignment to Dealers Under Crew Tab

**Category:** Backlog  
**Status:** Pending

**Description:**  
Transfer all distribution and dealer assignments to the Crew tab. Track drug form, packaging method, and quantity.

**Subtasks:**
- [ ] Remove dealer distribution from planning tab
- [ ] Add assignment UI under Crew tab
- [ ] Log payout and amount sold by dealer

---

### Track Dealer & Personal Sales Logs Separately

**Category:** Backlog  
**Status:** Pending

**Description:**  
Record sale logs for each dealer and the player separately. Log time, price, profit, strain, packaging used.

**Subtasks:**
- [ ] Log individual dealer sales
- [ ] Support samples and zero-price entries
- [ ] Display daily/total summaries

---

### Track Dealer Product Stats Over Time

**Category:** Backlog  
**Status:** Pending

**Description:**  
Track which products are selling best through each dealer. Log average daily volume, earnings, and preferred packaging.

**Subtasks:**
- [ ] Track product performance per dealer
- [ ] Display top products and trends
- [ ] Log packaging types

---

### Allow Optional Packaging Station (future)

**Category:** Backlog  
**Status:** Pending

**Description:**  
Prepare structure for a future packaging station where raw drugs can be packaged manually before assigning to dealers or player inventory.

**Subtasks:**
- [ ] Design packaging interface structure
- [ ] Integrate with inventory flow

---
## Iteration 6: Finance, Deals, and Customers

### Add General Expenses Log

**Category:** Backlog  
**Status:** Pending

**Description:**  
Create an interface for logging untracked general expenses like storage purchases or gear.

**Subtasks:**
- [ ] Add manual expense entry form
- [ ] Differentiate from ingredient/package purchases
- [ ] Log history by date

---

### Fix Cost Field in Personal Sales

**Category:** Backlog  
**Status:** Pending

**Description:**  
Bug where personal sale cost field does not update properly. Also, allow better entry of free samples and sales at loss.

**Subtasks:**
- [ ] Fix sale price UI updates
- [ ] Allow sample entry logic
- [ ] Verify profit calculation accuracy

---

### Implement Deal Planning Interface

**Category:** Backlog  
**Status:** Pending

**Description:**  
Create a planner tab to log upcoming customer deals. Input date, quantity, price, and product.

**Subtasks:**
- [ ] Warn if deal exceeds inventory
- [ ] Display current and post-deal stock estimates
- [ ] Enable quick jump to production

---
## Other Backlog Items

### Add Type Validation to StorageService

**Category:** Tech Debt  
**Status:** Pending

**Description:**  
Introduce schema validation or type checks when loading data from localStorage via StorageService to ensure safe and expected data structure.

**Subtasks:**
- [ ] Define schema for each key
- [ ] Add validation on loadData
- [ ] Handle fallback for invalid or missing data

---

### Extract Constants from straindata.js

**Category:** Tech Debt  
**Status:** Pending

**Description:**  
Improve separation of concerns by extracting seeds and ingredients from straindata.js into dedicated constants modules.

**Subtasks:**
- [ ] Create seedConstants.js
- [ ] Create ingredientConstants.js
- [ ] Refactor all imports across repo

---

### Document useGameStore Usage

**Category:** Docs & Tests  
**Status:** Pending

**Description:**  
Add proper documentation for the new GameStore and useGameStore API to README or /docs folder.

**Subtasks:**
- [ ] Describe GameStore architecture
- [ ] Write usage guide for useGameStore hook
- [ ] Add sample component usage

---

### Convert productionPlans to use GameStore

**Category:** Backlog  
**Status:** Pending

**Description:**  
Refactor the handling of productionPlans to interact directly with GameStore and no longer rely on lifted state.

**Subtasks:**
- [ ] Replace lifted state with GameStore hook
- [ ] Persist updates directly through GameStore
- [ ] Test for persistence consistency

---

### Refactor SupplyManagementTab to use useGameStore

**Category:** Backlog  
**Status:** Pending

**Description:**  
Update SupplyManagementTab to consume and update supply data via the new GameStore structure.

**Subtasks:**
- [ ] Replace useState with useGameStore
- [ ] Ensure real-time supply syncing
- [ ] Test purchase interactions

---

### Plan cards re-expand unexpectedly after update

**Category:** Backlog  
**Status:** Pending

**Description:**  
Fix bug where collapsing state of cards resets after plan update.

**Subtasks:**
- [ ] Reproduce scenario
- [ ] Isolate expand/collapse logic
- [ ] Retain expand state after updates

---

### Resetting game state doesn’t always clear all keys

**Category:** Backlog  
**Status:** Pending

**Description:**  
Ensure full wipe of all known keys from localStorage on reset.

**Subtasks:**
- [ ] List all relevant localStorage keys
- [ ] Ensure each is cleared on reset
- [ ] Add fallback wipe routine

---


## Vision Feature Requests

### Refactor Bud Production Logic to Use Plants

**Category:** Feature  
**Status:** Pending

**Description:**  
Update the planning system to use number of plants rather than buds. Integrate soil tier, growth treatments (PGA, Speedgrow, Fertilizer), and auto-calculate yield.

**Subtasks:**
- [ ] Replace bud count input with plant count
- [ ] Add soil tier and growth treatment options
- [ ] Factor cost and yield changes based on selections

---

### Split Sales and Distribution

**Category:** Feature  
**Status:** Pending

**Description:**  
Separate dealer distribution and personal sales into different flows. Enable raw drug output to inventory. Sales deducted from inventory.

**Subtasks:**
- [ ] Remove dealer distribution from planning tab
- [ ] Add assignment UI under Crew tab
- [ ] Log payout and amount sold by dealer
- [ ] Track raw drugs in inventory for packaging

---

### Implement Plant Station Management

**Category:** Feature  
**Status:** Pending

**Description:**  
Create a plant management tab showing station setups, soil tier, and usage tracking. Track which plants are used in which plans.

**Subtasks:**
- [ ] Add UI to manage buckets, lamps, soil per station
- [ ] Track how many grows remain based on soil tier
- [ ] Prevent reuse of busy stations

---

### Support Harvest Step as Independent Phase

**Category:** Feature  
**Status:** Pending

**Description:**  
Introduce a harvest step per plan. Prevent inventory update until harvest is completed. Support phased harvests.

**Subtasks:**
- [ ] Add harvest button to ready plans
- [ ] Separate raw drug allocation from grow completion
- [ ] Log harvest yields with treatment modifiers

---

### Mixed Packaging Logic

**Category:** Feature  
**Status:** Pending

**Description:**  
Allow mixed packaging per plan. Validate packaging rules: jars must be full (5), no leftover unfilled jars. Log required packaging in plan.

**Subtasks:**
- [ ] Split packaging allocation fields
- [ ] Enforce jar filling constraints
- [ ] Integrate packaging checks with supply inventory

---

### Add Customer Management Tab

**Category:** Feature  
**Status:** Pending

**Description:**  
Track individual customer stats: favorite effects, average price paid, quantity, unlock links. Manual unlock system for new customers/dealers.

**Subtasks:**
- [ ] Show customer purchase stats
- [ ] List locked/unlocked customers with conditions
- [ ] Enable manual unlocking from UI

---

### Build General Expenses Tracker

**Category:** Feature  
**Status:** Pending

**Description:**  
Create an interface for logging untracked general expenses like storage purchases or gear. Show impact on profits over time.

**Subtasks:**
- [ ] Add manual expense entry form
- [ ] Differentiate from ingredient/package purchases
- [ ] Log history by date

---

### Create Deal Planner

**Category:** Feature  
**Status:** Pending

**Description:**  
Create a planner for pre-arranged customer deals. Input date, quantity, price, and product. Validate against available inventory.

**Subtasks:**
- [ ] Warn if deal exceeds inventory
- [ ] Display 'current', 'allocated', 'remaining' stock numbers
- [ ] Let user jump to production if shortfall

---

### Track Inventory Losses (e.g. Arrests)

**Category:** Feature  
**Status:** Pending

**Description:**  
Enable players to log manual inventory losses. Specify amount, reason, and date. Reflect deduction in total inventory.

**Subtasks:**
- [ ] Add loss entry form
- [ ] Mark inventory type and value lost
- [ ] Log reason and attach timestamp

---

### Encapsulate Weed Growth Logic Only for Weed

**Category:** Bug  
**Status:** Pending

**Description:**  
Ensure that growth logic using soil tiers, plant yields, and boosters only applies to drugType 'weed'.

**Subtasks:**
- [ ] Add conditional logic on drugType in planners
- [ ] Ensure future drug types skip grow logic

---
