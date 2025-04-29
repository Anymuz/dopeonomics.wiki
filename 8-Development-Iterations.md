## Iteration 1: Core Infrastructure + Critical Bugs
(todo: Add additional items)
- [x] Migrate from Create React App to Vite
- [x] Convert productionPlans to use GameStore
- [x] Refactor SupplyManagementTab to use useGameStore
- [ ] Document custom useGameStore usage in README
- [ ] Add type validation to StorageService
- [ ] Extract seed and ingredient constants from straindata.js
- [ ] Resetting game state doesn’t always clear all keys

## Iteration 2: Base Planning Setup
- [ ] Add Base Strain Definitions
- [ ] Integrate PGR Booster Logic
- [ ] Integrate Fertilizer Logic
- [ ] Integrate Speedgrow Logic
- [ ] Plan cards re-expand unexpectedly after update

## Iteration 3: Advanced Planning Features
- [ ] Enable Ingredient Requirement Checks Before Planning
- [ ] Support Mixed Packaging (Baggies + Jars) in Plans
- [ ] Create Plant Management Tab
- [ ] Split Harvesting Into Separate Plan Steps
- [ ] Remove Packaging Selection from Create Strain
- [ ] Ensure Weed-Specific Growth Logic Is Encapsulated

## Iteration 4: Inventory and Distribution Overhaul
- [ ] Move Stock Assignment to Dealers Under Crew Tab
- [ ] Allow Optional Packaging Station (future)
- [ ] Track Dealer & Personal Sales Logs Separately
- [ ] Track Dealer Product Stats Over Time
- [ ] Allow Inventory Loss Logging (e.g. Arrests)
- [ ] Fix Cost Field in Personal Sales

## Iteration 5: Financial and Sales Enhancements
- [ ] Add General Expenses Log
- [ ] Implement Deal Planning Interface

## Iteration 6: Customer Insights and UX Polish
- [ ] Add Customer Management Tab
- [ ] Track most common personal purchase per customer
- [ ] Integrate customer when player logs sales
- [ ] Store favourite effecets, home, and connections
