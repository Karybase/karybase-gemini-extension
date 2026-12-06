---
name: inventory-replenishment
description: Check Karybase low-stock items and existing purchase supply when the user asks what may need replenishment or whether an item is already on order.
---

# Inventory replenishment review

Use Karybase's live inventory and purchasing tools to summarize low stock and existing open supply. This workflow is read-only; it does not set quantities or create purchase orders.

## Workflow

1. If the user names a location, call `get_low_stock_items` with `locationName`. If the name is ambiguous, call `list_locations` and ask the user to choose. Otherwise call `get_low_stock_items` without a location filter.
2. For each relevant low-stock item, use its returned stable `id` with `get_open_purchase_supply`.
3. Report the item's current quantity and low-stock threshold when returned. Then summarize outstanding purchase quantity and the associated supplier, order status, or project when available.
4. Keep the answer to stock and supply. For a stock count, call `list_inventory_items` without `includePricing`. Request prices only when the user asks about cost or value.
5. Distinguish stock on hand from stock on order. Do not add them together unless the user asks for projected coverage, and label that as a simple arithmetic estimate.
6. If the user asks whether to reorder, describe the evidence and ask for target quantity or timing when needed. Do not invent a reorder quantity, lead time, or delivery date.

If no low-stock items are returned, say so. If an item has no open supply, say that the lookup found none; do not assume an order is missing from Karybase.
