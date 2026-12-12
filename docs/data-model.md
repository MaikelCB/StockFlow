# Data model

This document describes the StockFlow data model and the reasoning behind each design decision.

## Overview

```mermaid
erDiagram
    UnitOfMeasure ||--o{ Product : "measured in"
    ProductFamily |o--o{ Product : "groups"
    Product ||--o{ Batch : "has"
    Warehouse ||--o{ Location : "contains"
    StockDocument ||--|{ StockDocumentLine : "has"
    Location |o--o{ StockDocument : "from / to"
    Product ||--o{ StockDocumentLine : "moves"
    Batch |o--o{ StockDocumentLine : "moves"
    Product ||--o{ StockBalance : ""
    Location ||--o{ StockBalance : ""
    Batch |o--o{ StockBalance : ""
```

## Entities

### Master data

| Entity | Columns | Notes |
|---|---|---|
| `UnitOfMeasure` | `Id`, `Code`*, `Name`, `Category`, `FactorToBase`, `IsSystem` | Seeded with standard units (kg, g, t, L, mL, m³, m, cm, unit, box…). `IsSystem` units cannot be deleted. |
| `ProductFamily` | `Id`, `Code`*, `Name` | Post-MVP. |
| `Product` | `Id`, `Sku`*, `Name`, `UnitOfMeasureId`, `FamilyId`?, `MinStock`, `TracksBatches`, `StandardCost`?, `SalePrice`?, `IsActive` | |
| `Warehouse` | `Id`, `Code`*, `Name`, `IsActive` | |
| `Location` | `Id`, `WarehouseId`, `Code`, `IsActive` | `Code` is unique within its warehouse. |
| `Batch` | `Id`, `ProductId`, `BatchNumber`, `ExpiryDate`? | `BatchNumber` is unique per product. |

### Stock documents

| Entity | Columns |
|---|---|
| `StockDocument` | `Id`, `Number`*, `Type`, `Status`, `DocumentDate`, `FromLocationId`?, `ToLocationId`?, `PartnerName`?, `ExternalReference`?, `Notes`?, `CreatedAt`, `PostedAt`? |
| `StockDocumentLine` | `Id`, `DocumentId`, `LineNumber`, `ProductId`, `BatchId`?, `Quantity`, `CountedQuantity`?, `UnitPrice`? |

### Stock

| Entity | Columns | Notes |
|---|---|---|
| `StockBalance` | `ProductId`, `LocationId`, `BatchId`?, `Quantity` | One row per product + location + batch. |

`*` unique · `?` nullable

### Document types

| Type | Meaning | From | To |
|---|---|---|---|
| `Receipt` | Goods received (purchase delivery note) | — | required |
| `Dispatch` | Goods shipped (sales delivery note) | required | — |
| `Transfer` | Internal move between locations | required | required |
| `Adjustment` | Inventory count / stock regularisation | required (counted location) | — |

## Design decisions

### 1. Documents with header and lines
Stock never changes on its own: every change comes from a business document, as in a real ERP. Origin and destination live in the **header**, so a document is one coherent operation (e.g. "move these items from A-01 to C-03"). A move to a different location is a different document. One line per product and batch; the same product with two batches is two lines.

### 2. Draft → Posted, and posted documents are immutable
A document starts as `Draft` and does not affect stock. **Posting** applies it to `StockBalance` in a single database transaction and sets `Status = Posted`. Posted documents are never edited or deleted: mistakes are corrected with a new document that reverses them. This gives full traceability: the posted lines are the stock ledger, and stock at any past date can be rebuilt from them.

### 3. Ledger plus balance
Posted document lines are the **source of truth**. `StockBalance` is a stored running total so that "how much do we have?" is a single-row read instead of summing the whole history. Both are written in the same transaction, so they cannot drift apart.

### 4. Stock is tracked per location
The warehouse is derived from the location. Warehouses that do not use locations get a default `GENERAL` location.

### 5. Batches are optional
`Product.TracksBatches` decides whether lines must carry a `BatchId`. Products without batch tracking use `BatchId = NULL`.

### 6. Decimal quantities and units of measure
Quantities are `decimal(18,3)` (kilograms, litres, metres…). Each unit belongs to a category (mass, volume, length, count) and has a factor to the base unit of that category, so conversions within a category (L ↔ m³, g ↔ kg) need no formulas. Conversions across categories depend on the product (1 box = 12 units, 1 L of oil = 0.92 kg) and will live in a `ProductUnitConversion` table after the MVP. User-defined formulas were rejected: factors cover the real cases, and evaluating user-written expressions adds complexity and security risk.

### 7. Prices are optional
`StandardCost`, `SalePrice` and `UnitPrice` are nullable. There is no separate price-history table: posted receipts and dispatches that carry a `UnitPrice` are the price history. In the valued-stock report, products with no cost are shown as **not valued**, never as zero.

### 8. No negative stock
Posting a `Dispatch` or `Transfer` that would leave a balance below zero is rejected. Human error is made visible through `Adjustment` documents instead: each line stores the `CountedQuantity`, and posting records the difference against the expected quantity. A per-warehouse `AllowNegativeStock` option may be added later if needed.

### 9. Soft delete for master data
Products, warehouses and locations with history are never deleted; they are deactivated with `IsActive = false`.

### 10. Business rules live in the API
Families, units and validation rules are stored and enforced by the API, not by the clients. That way filtering (`GET /products?familyId=3`), reports and every front end (desktop or web) share the same data and rules.

## Post-MVP
- `ProductFamily`
- `ProductUnitConversion` (per-product conversions across unit categories)
- `Partner` table (suppliers and customers) replacing `PartnerName`
- Optional negative stock per warehouse
