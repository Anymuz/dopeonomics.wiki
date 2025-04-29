This page maps where data is stored and how it's passed between components and persistence.

#### Redundant with new Zustand implementation and design

## Inputs

- User creates/edit strains via `StrainCreator.js`
- Purchases via `SupplyManagementTab`

## Central Store

- `GameStore` stores:
  - `productionPlans`
  - `dailySales`
  - `dealerTransactions`
  - `supplies`
  - `settings`

## Persistence

- LocalStorage keys:
  - `dopeonomics_production_plans`
  - `dopeonomics_dealer_transactions`
  - `dopeonomics_daily_sales`
  - `dopeonomics_supplies`