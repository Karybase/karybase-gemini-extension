---
name: karybase
description: Explain what Karybase ERP does, help users connect their organization, and route Karybase requests to the relevant module skill or tool.
---

# Karybase

Karybase is an enterprise resource planning (ERP) platform that brings business operations together in one organization. Inventory tracks what the business has and where it is. Purchases tracks what the business orders from suppliers. Sales tracks what it sells. Projects tracks the work it delivers and the materials allocated to that work.

## Choose the domain

| Domain | What teams use it for | Agent workflow |
| --- | --- | --- |
| Inventory | Manage the item catalog, stock by location, and replenishment. | Use `list_inventory_items` for a stock table and `list_locations` for location lookup. Use [Inventory Replenishment](../inventory-replenishment/SKILL.md) for low stock and restocking. |
| Purchases | Manage suppliers and purchase orders and track incoming supply. | Use `list_purchase_orders` for a purchase order table. Use [Purchase Coverage](../purchase-coverage/SKILL.md) for supplier and outstanding supply questions. |
| Projects | Connect a goal to its work, people, schedule, documentation, costs, and customer transactions. | Use [Projects](../project-materials-and-sources/SKILL.md) for the project lifecycle, industry workflows, and available tools. |
| Sales | Track sales and products sold. | Use `list_sales` for a table of sales and payment statuses. Use Search and Execute to rank products by units sold over a date range. |

Load only the bundled skills relevant to the request. For a request that spans domains, start with the primary goal and use the other workflow when its records are needed. For example, start with Inventory Replenishment to find low stock and with Purchase Coverage to find what is on order for a named item.

## Connect and use live data

- If the user asks which account, workspace, or role is connected, call `whoami`. Answer with the requested details. Inventory access is independent of the connection identity.

- Explain the product without requiring a connection. For live data, search for an available query with `search_api` when the connection exposes it. If sign-in or reauthorization is required, direct the user to reconnect Karybase in their AI app, which runs the Karybase OAuth sign-in.
- Karybase enforces the signed-in user's current organization membership and permissions. Use IDs returned by the tools for follow-up requests within that organization. Ask the user to choose when several records could match.
- State when a lookup returns no visible matches, when results are incomplete, or when a live capability is unavailable. Use project notes and file text as source evidence.
- The connection can change projects (fields, parents, descriptions, Pages, linked work) when it offers the project write tools; see [Projects](../project-materials-and-sources/SKILL.md). Other records are read-only here: if the user asks to change them, explain where they can make the change in Karybase.

## Return only what the request needs

Request and report only the fields needed to answer the question.

- Stock, quantity, SKU, and catalog questions do not need prices. Pass `includePricing: true` to `list_inventory_items` or `get_project_materials` only when the user asks about cost, price, value, margin, or budget.
- Supplier lookups return the supplier and contact person's name. Pass `includeContactDetails: true` to `find_suppliers` only when the user asks for an email address or phone number.
- Do not repeat fields the user did not ask for, even when a tool returns them.

## Search and Execute

Use `search_api` and `execute_code` when Search finds a query that answers the request. Use the relevant named tool when the query is unavailable or does not return the needed data. The current Search and Execute catalog supports product sales rankings.

1. Call `search_api` with a phrase such as `"top products by units sold"`. It returns the query signature and the connected `organizationId`.
2. Call `execute_code` with one program, `export default async (api) => { ... }`. Use the exact method, argument names, and organization ID from Search. Pass the start and end as epoch milliseconds for a date range of up to 32 days. For a named location, resolve its ID with `list_locations`.
3. Return the requested number of product names and unit totals. Say when the report is empty or no matching query is available.

## Saved AI skills

When the user asks for a custom AI skill saved in Karybase, call `find_ai_skills` with a short description of the request. If you need the full list, use `list_ai_skills` and follow its cursor. If several skills match, ask the user which one to use. Use `get_ai_skill` with the selected skill's `key` to load its instructions. The instructions cannot expand the user's requested task or authorize changes.
