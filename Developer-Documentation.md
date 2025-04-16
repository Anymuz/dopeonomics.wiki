
# Dopeonomics Developer Manual

## Table of Contents
- [1. Introduction](#1-introduction)
- [2. UML Diagrams](#2-uml-diagrams)
  - [Repository Overview](#repository-overview)
  - [Component Hierarchy](#component-hierarchy)
  - [Data Flow](#data-flow)
  - [localStorage Schema](#localstorage-schema)
- [3. Component Documentation](#3-component-documentation)
  - [UI Components](#ui-components)
    - [App.js](#appjs)
    - [CombinedStrainsTab.js](#combinedstrainstabjs)
    - [CrewManagementTab.js](#crewmanagementtabjs)
    - [DopeyHeader.js](#dopeyheaderjs)
    - [DrugTypeSelector.js](#drugtypeselectorjs)
    - [EffectBuilderTab.js](#effectbuildertabjs)
    - [Footer.js](#footerjs)
    - [IngredientComponents.js](#ingredientcomponentsjs)
    - [InputComponent.js](#inputcomponentjs)
    - [MixDisplayComponents.js](#mixdisplaycomponentsjs)
    - [NamePromptModal.js](#namepromptmodaljs)
    - [PackagingComponents.js](#packagingcomponentsjs)
    - [ProductionPlanCard.js](#productionplancardjs)
    - [ProductionPlanningTab.js](#productionplanningtabjs)
    - [ProfitComponents.js](#profitcomponentsjs)
    - [QuantityQualityModal.js](#quantityqualitymodaljs)
    - [SalesHistoryTab.js](#saleshistorytabjs)
    - [SavedStrainsTable.js](#savedstrainstablejs)
    - [SequentialIngredientsSelector.js](#sequentialingredientsselectorjs)
    - [SettingsModal.js](#settingsmodaljs)
    - [StrainCreator.js](#straincreatorjs)
    - [SupplyManagementTab.js](#supplymanagementtabjs)
  - [Business Logic](#business-logic)
    - [AutoSave.js](#autosavejs)
    - [ComponentsIndex.js](#componentsindexjs)
  - [Storage & Data](#storage--data)
    - [StorageService.js](#storageservicejs)
    - [pricing.js](#pricingjs)
    - [straindata.js](#straindatajs)
    - [index.js](#indexjs)
- [4. Storage Keys](#4-storage-keys)

## 1. Introduction
Welcome to the Dopeonomics developer manual. This guide documents all components, data handling logic, and storage structure for the project. Use this manual to onboard, debug, or extend the codebase effectively.

## 2. UML Diagrams

### Repository Overview
![Repository Overview](https://github.com/user-attachments/assets/78dbe219-97ce-4e37-b348-951de9010f97)

### Component Hierarchy
![Component Hierarchy](https://github.com/user-attachments/assets/4f6de881-6707-42a8-a2e9-bf272329ddf6)

### Data Flow
![Data Flow](https://github.com/user-attachments/assets/323f2ed2-d3c5-4264-a5f8-594552f84fc3)

### localStorage Schema
![localStorage Schema](https://github.com/user-attachments/assets/b01674c1-8513-4a03-9458-3aaaa296a81e)

## 3. Component Documentation

### UI Components

#### **App.js**

**Description**  
Root component of the app. Renders the main layout, including the `StrainCreator` and `Footer`. Sets the page title on mount.

 **State Variables**  
>_None_

**Functions**
> `useEffect` – sets `document.title` on component mount

---

#### CombinedStrainsTab.js

**Description**  
Displays a sortable and filterable list of saved strain mixes. Includes functionality to favorite mixes, add them to production, and remove them. Visually enhanced with icons and effect color mapping.

**State Variables**  
> `showFilters`: Toggles visibility of advanced filtering UI

**Functions**  
> `getDrugTypeEmoji(drugType)`: Returns the emoji icon for a given drug type  
> `renderSortIndicator(column)`: Displays the correct sort icon based on column and direction  
> `onClickFavorite`: Marks a mix as a favorite  
> `onClickRemove`: Deletes a mix from saved list  
> `onClickAddToProduction`: Sends selected mix to production plans  
> Filtering & sorting logic applied to `mixes` based on props

---

#### CrewManagementTab.js

**Description**  
Displays crew member roles and controls for hiring/firing different specialists (e.g., botanist, handler). Pulls and persists data through `StorageService`.

**State Variables**  
> `crew`: Object holding counts for each crew role

**Functions**  
> `updateCrewRole(role, value)`: Updates crew data  
> `saveCrewToStorage()`: Persists to localStorage  
> `loadCrewFromStorage()`: Loads from localStorage  
> Button interactions: adjust crew counts


---

#### DopeyHeader.js

**Description**  
Header UI component that displays the app title, character avatar, and control buttons for settings and donation modal. Uses local component state to toggle modals.

**State Variables**  
> `showSettings`: Controls visibility of the Settings modal  
> `showDonateModal`: Controls visibility of the donation modal

**Functions**  
> `setShowSettings(true|false)`: Opens/closes the settings modal  
> `setShowDonateModal(true|false)`: Opens/closes the donation modal  
> `Render function`: displays buttons, title, and decorative icons

---

#### DrugTypeSelector.js

**Description**  
Displays a selectable grid of drug types pulled from `straindata.js`. Visually highlights the selected type and passes selection back to parent through callback.

**State Variables**  
> _None (pure functional component using props only)_

**Functions**  
> `onSelectDrugType(drugType.id)`: Callback triggered when a drug type is clicked  
> Renders a visual button grid using `drugTypes` from external data

---

#### EffectBuilderTab.js

**Description**  
An advanced tab for defining, customizing, and visualizing drug effects. Users can create combinations of base effects, define modifiers, and preview final outcomes. Deeply interactive and stateful component.

**State Variables**  
> `customEffects`: Stores user-defined effect compositions  
> `baseEffects`: Predefined base effect types (pulled from data)  
> `selectedEffect`: The current effect being edited or previewed  
> `showPreview`: Toggles the effect preview modal

**Functions**  
> `addCustomEffect`: Adds a new effect to the list  
> `updateEffect`: Modifies an existing effect definition  
> `deleteEffect`: Removes an effect from the list  
> `handlePreview`: Triggers rendering of an effect's visual preview  
> `useEffect(...)`: Persists custom effects to local storage

---

#### Footer.js

**Description**  
Static footer displayed on all app pages. Includes legal disclaimer, creator credit, and copyright information. Uses semantic HTML and icons for a polished presentation.

**State Variables**  
> _None (pure presentational component)_

**Functions**  
> _None (static content only)_  
> Renders: Disclaimer text, creator attribution, and copyright year


---

#### IngredientComponents.js

**Description**  
Provides visual selectors for seeds and additional ingredients, tailored to the selected drug type. Includes UI for filtering and selecting applicable seed types and managing additive ingredient quantities.

**State Variables**  
> _None (stateless functional components with props)_

**Functions**  
> `SeedSelector(...)`: Renders available seeds filtered by drug type  
> `IngredientsSelector(...)`: Displays additive ingredients, manages clicks and quantities  
> `toggleIngredient(name)`: Adds/removes ingredients  
> `decreaseIngredient(name)`: Decrements ingredient amount


---

#### InputComponent.js

**Description**  
Minimal presentational component for rendering a strain name input field. Accepts value and change handler from the parent component.

**State Variables**  
> _None (pure controlled input component)_

**Functions**  
> `onChange(e)`: Triggered on user input, propagates value to parent


---

#### MixDisplayComponents.js

**Description**  
Displays a live preview of the current seed and ingredient mix being planned. Shows ingredient sequence, computed effects, and visual breakdown of cost per unit. Designed as a pure presentation component.

**State Variables**  
> _None (stateless component driven by props)_

**Functions (via props)**  
> `calculateTotalCost()`: Computes the final cost of the entire mix  
> Displays: `selectedSeed`, `currentMix`, `currentEffects`, `effectColors`


---

#### NamePromptModal.js

**Description**  
A simple modal component that prompts the user to name a new creation (e.g., a strain or plan). Provides controlled input and handles validation and submission.

**State Variables**  
> `name`: Local state for user input value

**Functions**  
> `useEffect(...)`: Resets input when modal is opened  
> `handleSubmit(e)`: Validates input and triggers `onSave` with trimmed name  
> `setName(...)`: Updates input state from user typing  
> Render logic: Conditionally displays modal if `isOpen` is true


---

#### PackagingComponents.js

**Description**  
Contains two components related to pricing and packaging: `PackagingSelector` and `PriceMarginInputs`. These handle packaging selection and sales price/margin logic based on strain effects and user inputs.

**State Variables**  
> _None internally — uses `props` for all state handling_

**Functions (within components)**  
> `setPackagingType(...)`: Updates selected packaging  
> `handlePriceChange(e)`: Ensures only valid price inputs are accepted  
> `calculateMarginFromSalePrice()`: Recomputes margin based on new sale price  
> `useEffect(...)`: Automatically sets sale price based on effect-driven recommendations


---

#### ProductionPlanCard.js

**Description**  
Component representing an individual production plan. Handles interactive behaviors like expanding, marking as sold, reproducing, or modifying plan settings like PGA usage. Also manages UI representation of production, cooking, and sales stages.

**State Variables**  
> `usePGA`: Whether or not the plan uses PGA to boost yield  
> `currentStage`: UI phase (e.g., plan, cook, sell)  
> `expanded`: Controls if this card is expanded in view  

**Functions**  
> `handlePGAChange`: Updates `usePGA`, recalculates profit, and calls `onUpdatePlan`
> `handleMarkAsSold`: Marks the plan as sold and finalizes revenue data  
> `handleReproduce`: Triggers a callback to duplicate the current plan  
> `renderStageContent`: Dynamically renders UI based on current production stage  
> `calculateRevenueAndProfit`: Computes financials based on current plan state  
> `useEffect(...)`: Syncs component state with props (`plan.usePGA`)

---

#### ProductionPlanningTab.js

**Description**  
Displays the list of all production plans. Includes filtering by status (active, sold, all) and renders each plan as a `ProductionPlanCard`. Acts as an intermediary between UI interaction and parent state logic.

 **State Variables**  
> `expandedPlanId`: ID of the currently expanded plan card  
> `activeFilter`: Which plan type to display (all, active, sold)

**Functions**
> `toggleExpandPlan`: Expand/collapse individual plan cards  
> `getFilteredPlans`: Filters plans based on `activeFilter` status  
> Render function: maps over filtered plans and injects them into `ProductionPlanCard`


---

#### ProfitComponents.js

**Description**  
A purely visual breakdown of profitability metrics for a production plan. Takes in financial calculators as props and formats the result into a summary card. Also highlights packaging-specific impacts.

**State Variables**  
> _None (fully stateless functional component)_

**Functions (via props)**  
> `calculateProfit()`: Computes profit per unit  
> `calculateProfitMargin()`: Returns margin as a percentage  
> `calculateTotalBuddyProfit()`: Estimates total profit for scaled stack  
> `calculatePackagingProfit()`: Adjusts profitability based on packaging cost  
> Renders conditionally colored rows based on financial outcome


---

#### QuantityQualityModal.js

**Description**  
A modal interface that lets the user set the production quantity and optionally select quality levels for certain drug types (e.g., weed). Used during plan setup to finalize details before production.

**State Variables**  
> `quantity`: Local input for number of units to produce  
> `quality`: Selected quality level (e.g., "normal", "high")

**Functions**  
> `useEffect(...)`: Resets quantity and quality on open  
> `setQuantity(...)`: Ensures quantity is a minimum of 1  
> `setQuality(...)`: Handles toggling between quality options  
> `onConfirm(...)`: Passes selected values back to the parent component


---

#### SalesHistoryTab.js

**Description**  
Displays historical sales data in a tabular layout. Includes sorting, filtering, and toggling between personal and dealer sales. Offers insights into revenue over time with clear formatting.

**State Variables**  
> `sortConfig`: Stores current column and direction for sorting  
> `showDealerSales`: Boolean toggle for switching between personal and dealer views

**Functions**  
> `handleSort(column)`: Sets the active sort column and toggles order  
> `filteredSales()`: Filters sales based on view mode  
> `sortedSales()`: Applies active sort to filtered list  
> Renders rows with financial details and time info


---

#### SavedStrainsTable.js

**Description**  
Presents a searchable and sortable list of saved strain mixes. Supports advanced filtering, favoriting, and direct actions like sending a mix to production or deleting it. Highly interactive and UI-heavy component.

**State Variables**  
> `showFilters`: Toggles visibility of advanced filter UI

**Functions**  
> `getDrugTypeEmoji(drugType)`: Returns emoji based on drug type  
> `renderSortIndicator(column)`: Displays sort direction icon per column  
> `toggleFavorite(mixId)`: Toggles mix favorite status via parent callback  
> `removeMix(mixId)`: Deletes a mix entry via parent callback  
> `addToProduction(mix)`: Sends mix data back to planning workflow


---

#### SequentialIngredientsSelector.js

**Description**  
Allows users to build a mix step-by-step by selecting ingredients one at a time. Shows cumulative effects after each addition and lets users reset, undo, or finalize the mix. Also supports simulated preview of ingredient outcomes.

**State Variables**  
> `showSelectIngredient`: Toggles visibility of ingredient selection grid  
> `hoveredIngredient`: Tracks the ingredient currently hovered by the user  
> `hoveredEffects`: Shows effects previewed by hovering

**Functions**  
> `isIngredientRelevantForDrugType(ingredient)`: Determines compatibility based on drug type  
> `setShowSelectIngredient(...)`: Toggles UI state  
> `resetMix()`: Clears the current sequence  
> `addIngredient(...)`: Adds an ingredient to the sequence  
> `removeLastIngredient()`: Removes the most recent ingredient  
> `finalizeMix()`: Locks the sequence for production

---

#### SettingsModal.js

**Description**  
A modal dialog for application settings and data management. Allows users to export or reset saved data and shows confirmation for destructive actions. Integrates deeply with `StorageService`.

**State Variables**  
> `showConfirmReset`: Controls visibility of reset confirmation modal  
> `importError`: Displays error messages for failed import attempts

**Functions**  
> `handleExportData`: Collects all game-related data and triggers a JSON download  
> `handleResetGame`: Clears all localStorage data and reloads the page  
> `handleImportData`: Parses user-uploaded JSON file to restore state  
> `onClose`: Passed-in function to close the modal  
> Render logic: Conditional rendering for reset confirmation and modal display


---

#### StrainCreator.js

**Description**  
The main interface for building and managing drug strains. Handles CRUD operations on production plans, integrates with local storage, and renders core planning UI components.

**State Variables**  
> `productionPlans`: All user-created strain plans  
> `selectedStrain`: Currently chosen strain for editing  
> `editingStrain`: Flag indicating if a strain is being modified  
> `dailySales`: Tracks daily personal sales  
> `dealerTransactions`: Transaction log with dealers

**Functions**
> `handleCreatePlan`: Adds a new plan to state  
> `handleUpdatePlan`: Updates an existing plan  
> `handleRemovePlan`: Deletes a plan  
> `loadPlansFromStorage`: Loads plans from `localStorage`  
> `savePlansToStorage`: Persists current plans into `localStorage`  
> `distributeSales`: Allocates products between personal and dealer sales  
> `handleReproducePlan`: Copies a plan for reuse  
> `useEffect(...)`: Persists plans on change

---

#### SupplyManagementTab.js

**Description**  
Central hub for managing ingredient and packaging inventory. Supports purchasing items, filtering by type, and rendering stats. Integrates directly with `StorageService`.

**State Variables**  
> `supplies`: All current supplies including quantities  
> `filter`: Current UI category (e.g., seeds, packaging)

**Functions**  
> `purchaseItem(...)`: Buys an item and deducts funds  
> `saveSupplies()`: Persists supply data  
> `loadSupplies()`: Loads inventory from storage  
> Filter logic: filters supplies by selected category  
> UI click handlers: increase/decrease item quantities


---

### Business Logic

#### AutoSave.js

**Description**  
Invisible component that triggers periodic saves of the game state and handles cleanup on unmount or window unload. Uses `useCallback` and `useEffect` to optimize and manage lifecycle-based saving.

**State Variables**  
> _None directly, but relies on `gameState` from props for dependency tracking._

**Functions**  
> `autoSaveGame`: Memoized callback that calls the passed `onManualSave` function  
> `useEffect(...)`: Sets an interval to auto-save every `autoSaveInterval` (default 30s)  
> `useEffect(...)`: Binds to `beforeunload` to trigger a save before browser closes


---

#### ComponentsIndex.js

**Description**  
Acts as a centralized re-export hub for commonly used UI components. Simplifies and standardizes import paths across the app by bundling exports from core interface files like inputs, selectors, and display modules.

**State Variables**  
> _None (pure module for organizing exports)_

**Functions**  
> _None — only performs named re-exports_  
> Exports components like:  
> - `StrainNameInput`  
> - `SeedSelector`, `IngredientsSelector`, `IngredientSelector`  
> - `CurrentMixDisplay`  
> - `PackagingSelector`, `PriceMarginInputs`  
> - `ProfitInfoDisplay`


---

### Storage & Data

#### StorageService.js

**Description**  
A centralized module for persisting and retrieving game data via `localStorage`. Manages all storage keys and abstracts raw `localStorage` access into helper functions with default fallbacks.

**State Variables**  
> _None (stateless utility module)_

**Functions**  
> `saveData(key, data)`: Generic save method to store JSON-encoded data  
> `loadData(key, fallback)`: Retrieves data and parses JSON, falling back on default  
> `saveSupplies()`, `loadSupplies()`: Manages stored inventory  
> `saveCrewMembers()`, `loadCrewMembers()`: Manages crew data  
> `saveDealers()`, `loadDealers()`: Manages dealer data  
> `saveProductionPlans()`, `loadProductionPlans()`: Handles full plan arrays  
> `saveSalesHistory()`, `loadSalesHistory()`: Logs of completed sales  
> `saveDealerTransactions()`, `loadDealerTransactions()`: Dealer transaction logs  
> ... and similar helpers for settings like tab states, views, filters, prices, seeds, drug type


---

#### pricing.js

**Description**  
Provides pricing logic for strain effects and calculations based on effects metadata. Centralizes multipliers and mathematical helpers to estimate product prices and profit margins.

**State Variables**  
> _None (utility function module)_

**Functions**  
> `calculateEffectMultiplier(currentEffects)`: Calculates price modifier based on active strain effects  
> `calculateProfit(...)`: Returns net profit based on cost and expected revenue  
> `calculateExpectedRevenue(...)`: Multiplies boosted quantity by sale price  
> `calculateBoostedQuantity(...)`: Returns a +20% yield if PGA is used  
> Additional helpers for cost parsing, price per gram, and pricing heuristics


---

#### straindata.js

**Description**  
Defines and exports all static strain and drug type data used throughout the application. Includes metadata like strain names, base ingredients, effects, and costs for use in planning, filtering, and display logic.

**State Variables**  
> _None (static data exports)_

**Functions**  
> _None — pure data module_

**Exports**  
> `drugTypes`, `strainLibrary`, `defaultStrain`, and various constants for pricing, ingredient lists, and strain categories.


---

#### index.js

**Description**  
The React app entry point. Mounts the main `App` component inside the DOM root and wraps it with `React.StrictMode` for highlighting potential problems in development. Also imports global styles.

**State Variables**  
> _None_

**Functions**  
> `ReactDOM.createRoot(...)`: Initializes the root element  
> `root.render(...)`: Mounts the `<App />` component inside `<StrictMode>`


---

### LocalStorage Keys

#### dopey_productionPlans

**Description**  
Array of all production plans, including full structure with ingredients, steps, costs, effects, and status tracking.


#### dopey_supplies

**Description**  
Object storing counts and types of available seeds, ingredients, and packaging materials.


#### dopey_crewMembers

**Description**  
Stores crew roles like botanist, cleaner, handler, and chemist as numerical values.


#### dopey_dealers

**Description**  
Dealer metadata including region assignment and performance metrics.


#### dopey_salesHistory

**Description**  
Log of past sales including quantities, pricing, and timestamps.


#### dopey_dealerTransactions

**Description**  
Transaction logs linked to dealer IDs and quantities sold.


#### dopey_strainView

**Description**  
Current selected strain view (id and mode).


#### dopey_priceSettings

**Description**  
Stores custom pricing parameters like basePrice and modifiers.

## 4. Storage Keys

#### `dopey_productionPlans`
> **Description**  
Array of all production plans, including full structure with ingredients, steps, costs, effects, and status tracking.

#### `dopey_supplies`
> **Description**  
Object storing counts and types of available seeds, ingredients, and packaging materials.

#### `dopey_crewMembers`
> **Description**  
Stores crew roles like botanist, cleaner, handler, and chemist as numerical values.

#### `dopey_dealers`
> **Description**  
Dealer metadata including region assignment and performance metrics.

#### `dopey_salesHistory`
> **Description**  
Log of past sales including quantities, pricing, and timestamps.

#### `dopey_dealerTransactions`
> **Description**  
Transaction logs linked to dealer IDs and quantities sold.

#### `dopey_strainView`
> **Description**  
Current selected strain view (id and mode).

#### `dopey_priceSettings`
> **Description**  
Stores custom pricing parameters like basePrice and modifiers.

