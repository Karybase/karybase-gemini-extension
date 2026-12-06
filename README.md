# Karybase extension for Gemini CLI

Connects [Gemini CLI](https://github.com/google-gemini/gemini-cli) to your
[Karybase](https://www.karybase.com) ERP organization through Karybase's remote
MCP server. Ask about inventory and stock levels, suppliers, purchase orders,
projects and Pages, and product sales.

It can also keep project documentation in Karybase: update project fields
and parents, create subprojects, write descriptions and Pages, and link related
work. Changes apply at once and each returns an undo ID, so any change can be
reversed.

Access is limited to the one organization and the permissions you approve
when you sign in.

## Install

```
gemini extensions install https://github.com/Karybase/karybase-gemini-extension --auto-update
```

Then start Gemini CLI and sign in:

```
/mcp auth karybase
```

Your browser opens the Karybase sign-in page. Pick the organization to
connect and approve read and write access. Sign-in needs a browser on the same machine
as Gemini CLI (it does not work over a headless SSH session).

Check the connection with `/mcp list`. To sign in again (for example after
switching organizations), run `/mcp auth karybase` again.

## What's included

| File | Purpose |
| --- | --- |
| `gemini-extension.json` | Declares the `karybase` MCP server (`https://api.karybase.com/mcp`, Streamable HTTP, OAuth 2.1 with PKCE and dynamic client registration, scopes `karybase:read karybase:write offline_access`) |
| `CONTEXT.md` | Tells Gemini how to use the Karybase tools |
| `skills/` | Workflow skills: Karybase overview, inventory replenishment, purchase coverage, projects |

## Example prompts

- "Which items are below their reorder point at the main warehouse?"
- "What purchase orders are still open for our top supplier?"
- "List the materials allocated to the Riverside project."

## Support

Questions and issues: <https://www.karybase.com>.

This repository is published from the Karybase plugin sources; changes made
here directly are overwritten by the next release.
