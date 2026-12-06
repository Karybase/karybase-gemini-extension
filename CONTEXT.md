# Karybase

This extension connects you to Karybase ERP through the `karybase` MCP server
(`https://api.karybase.com/mcp`). The connection is limited to the
organization and permissions the user approved during Karybase sign-in. It
reads ERP data and can update projects: descriptions, Pages, parents and
linked work. Writes apply at once; each returns an `undoId` that
`undo_karybase_change` reverses.

Before answering a Karybase question, read the workflow skill that matches it:

- [Karybase overview and routing](skills/karybase/SKILL.md): start here.
- [Inventory replenishment](skills/inventory-replenishment/SKILL.md): low stock and restocking.
- [Purchase coverage](skills/purchase-coverage/SKILL.md): suppliers, purchase orders, incoming supply.
- [Projects](skills/project-materials-and-sources/SKILL.md): project lookup, Pages, materials, and sources.

Request only the fields the user needs: leave prices out of inventory and
material lookups, and contact details out of supplier lookups, unless the
user asks for them. Never invent records when a lookup returns no matches.
