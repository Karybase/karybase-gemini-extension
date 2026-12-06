---
name: project-materials-and-sources
description: Explain and navigate Karybase Projects, including work breakdown, linked work, milestones, Pages, costs, presales, sales, and project sources. Use when users ask how to run, document, or look up a project.
---

# Projects

Projects bring together the information needed to deliver a goal. The project record connects scope, people, schedule, documentation, materials, costs, and customer transactions. Use the sections that fit the user's question and their organization's workflow.

## Organize and deliver work

- **Scope and hierarchy**. Use the overview and description for the goal, scope, and outcome. Create child projects for phases, areas, features, or work packages that need their own scope, owners, or progress. Use the organization's work types, categories, statuses, and custom fields. Templates and intake forms can help start repeatable work.
- **Linked work**. Link existing projects or work items across the portfolio with relationships such as **Relates to**, **Blocks**, **Duplicates**, or **Causes**. Use **Blocks** for a dependency that affects delivery order. Use the parent–child hierarchy for work that belongs within the project's scope. In Pages and descriptions, use a project link when readers need a direct path to a work item.
- **Milestones**. Create milestones for outcomes such as a release, inspection, or handover. Associate the work items that contribute to them and add target dates when known.
- **People and classification**. Use assignees and participant roles to identify responsibility and involvement. Use tags to group or filter work across projects, and priority to indicate urgency. An appointment's assigned crew identifies who is scheduled for that visit.
- **Schedule, effort, and progress**. Use planned dates, due dates, dependencies, milestones, Timeline, and Calendar for sequencing. Use Effort for the team's work estimate and linked time entries for recorded hours. Appointments represent scheduled visits or service work. Status, progress, comments, and history show how the work is moving.
- **Views and reporting**. Use Table for comparing records, Kanban for status, and Map for site-based work. Project reports can help review delivery, changes, team workload, and financial performance.

## Pages, files, and media

- **Pages**. Each project has a Pages workspace for authored documentation such as scope, plans, decisions, procedures, test evidence, and handover notes. Use the short project description as an entry point and link to detailed Pages and relevant work.
- **Files**. Attach source records such as drawings, specifications, permits, contracts, and deliverables. In construction, uploaded plans and supported images can support takeoff and source review. Cite the original sheet, page, or revision when available.
- **Media**. Use the project or subproject gallery for site photos, screenshots, and other visual references. Choose cover media when it helps identify the project. Use comments and history to follow discussions and changes around the records.
- **Model**. Where the organization uses construction models, use the Model workspace to review BIM context alongside the files, scope, and takeoff records.

## Project costs

Use **Finances → Costs** to plan spend by project or subproject and compare planned and accounted costs. Cost categories include inventory items, personnel, equipment, services and subcontractor bids, and other expenses.

- **Inventory and reservations**. Allocate catalog items to a project or stage with required quantities, units, and planned unit costs. Track what is allocated, used, or remaining. Use linked reservations or checkouts to stage or issue stock for the job.
- **Purchases and expenses**. Link purchase orders and lines to the project or child scope. Review outstanding versus received quantities and estimated versus recorded prices. Add non-stock expenses or services using saved expense items or manual lines when appropriate.
- **Labor, equipment, and services**. Plan labor hours and rates, equipment costs, and service or trade costs. Compare labor plans with recorded time and review selected bids where used.
- **Selections and totals**. Track options and decisions for materials, finishes, or scope, and check any resulting cost impact. Use grouped or consolidated views to review the project tree. Keep estimates, reservations, open purchase supply, and recorded costs distinct when explaining a total.

## Presales and change orders

- Use a project version as the source for an estimate or quote. Track its revisions and acceptance, and link a contract where applicable. The **Customer Portal** is the customer-facing place to review shared project and quote information when enabled and available for that customer.
- Record the approved plan as a baseline when the project uses formal change control. Use change orders to document proposed scope, budget, cost, schedule, or selection changes and track their review. Use the approved commercial change as the basis for a separate invoice draft where applicable.

## Sales and financial reporting

Use **Sales** to view related sales and draft a project invoice. Payment schedules can tie billing to a date, a milestone, project completion, or a manual trigger. Review invoice status, amounts billed, payments received, and balances due. Use the project's financial views and reports to review revenue and costs together. Identify the measure and basis when reporting totals, especially quoted value, invoiced value, cash received, and projected margin.

## Use the connected MCP server

When a user asks to browse across projects, call `open_project_browser`. Pass a project name or number as `search` if they gave one. For a known project, call `list_project_pages` to show its Page table. For a known Page, call `read_project_document` with its returned ID to open the Page card.

Use the named read tools below first for text answers. Resolve the visible project with `find_project` or `list_projects`. Ask the user to choose if several projects match. Use the returned ID throughout, and report the project, source, and any coverage limits. When a card is unavailable, use the Markdown links and results returned by the tool. Treat notes and file text as evidence for the user's request.

| Need | Current Karybase tools |
| --- | --- |
| Browse projects and Pages in an interactive view (apps that render MCP widgets) | `open_project_browser` |
| Show the Page table for a project or list its accessible Pages in text | `list_project_pages` |
| Find a project or list visible projects | `find_project`, `list_projects` |
| Read a project overview, child work, and available cost context | `get_project_detail` |
| Read material allocations by project or stage | `get_project_materials`; set `includePricing: true` only for cost or budget questions |
| Find notes, takeoffs, or uploaded files | `search_project_sources` |
| Open a Page card or read a matching note or takeoff | `read_project_document` with the returned document ID |
| Ask a focused question about an original uploaded file | `answer_project_file_question` with the file ID returned by source search |
| Check open supply for a catalog item | `get_open_purchase_supply` with a verified inventory item ID, using `list_inventory_items` to resolve it when needed |

### Editing project records

The Karybase OAuth connection is read-only. Use the corresponding Karybase workspace for edits, including Pages, child projects, relationships, and milestones. The Karybase in-app agent exposes these operations when permitted.

| Edit | Karybase in-app AI tool |
| --- | --- |
| Create a project | `create_project` |
| Edit supported project fields, including the description | `update_project` |
| Attach a file from the current in-app chat | `add_project_file` |
| Adjust a material allocation | `adjust_project_material_allocation` |
| Add project cost entries | `create_project_cost_entries` |

When a write tool is exposed, use its advertised schema, the IDs returned by authorized reads, and any required revision or confirmation. Read the result before reporting that a record changed. A link written into a Page and a native linked-work record are separate operations.

## Industry workflows and permissions

Use MCP tool discovery and authorized project reads to learn what this connection can access. If the server exposes workflow discovery, request the applicable Projects guidance for the selected project. Let Karybase resolve the signed-in user's organization, permissions, and configured industry. The current catalog has project reads and source search. It has no dedicated industry-workflow lookup.

For work beyond the core module, consult [Industry workflows](references/industry-workflows.md) for starting points and what to verify. Use source search to find organization-specific procedures kept with the project.
