---
name: purchase-coverage
description: Find Karybase purchase orders, supplier details, or outstanding supply for a specific inventory item.
---

# Purchase coverage lookup

Use live Karybase purchase data. Keep purchase order status and remaining supply separate from inventory on hand.

## Workflow

- For a purchase-order question, call `list_purchase_orders` with the status, supplier, or time filters the user gave. Ask for a date range or supplier if the request is too broad to answer usefully.
- For a supplier lookup, call `find_suppliers` with the user's name or search phrase. Set `includeContactDetails: true` only when the user asks for a supplier's email address or phone number.
- For an item's outstanding supply, first call `list_inventory_items` using the item name, SKU, or barcode. If several items match, ask which one they mean. Then call `get_open_purchase_supply` with the selected item's returned ID.
- Summarize order number, supplier, status, project link, and outstanding quantity only when those fields are returned. State when a requested field is unavailable.
- Do not infer that Draft or Requested means approved, shipped, or arriving by a particular date. Do not create or edit purchase orders.
