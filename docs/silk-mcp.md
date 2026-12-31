# Silk and AI apps (MCP)

[Silk](../README.md#silk), an add-in for Revit 2024 to 2027 beside Osmus, can also take its requests from an AI app that
supports the Model Context Protocol (MCP): the app reads the model and prepares changes with Silk's tools, and you
check them and approve them in the Silk pane, as with the prompt box. This works once Silk is signed in to osmus.app
with an account that includes MCP ([osmus.app/pricing](https://osmus.app/pricing) says what an account includes), and
for Osmus testers. Silk's prompt box does the same work without an AI app ([Using Silk](../README.md#using-silk)).

## Before you start

- Silk 2.8.0 or later, installed with its own installer (`Silk-<version>-SingleUser.msi`, `-MultiUser.msi` or
  `Silk.bundle.zip`, see [Install](../README.md#install)), in Revit 2024, 2025, 2026 or 2027. Until 2.7.0 Silk came
  inside Osmus, behind *Enable beta features*, and its server was in Osmus's folder: an AI app set up then shows in the
  pane's settings as set up for another copy, and *Connect* sets it up again.
- Silk is signed in to osmus.app (*Sign in*, at the top of the Silk pane). Osmus testers can instead have Revit signed
  in with their Osmus test account (an Autodesk account ending in `@smdudin.net`) **before it finishes starting**: Silk
  checks the account when Revit starts.
- A project is open.

## Add Silk to your AI app

In the Silk pane's settings, **AI apps (MCP)** lists Claude Desktop, Claude Code, Codex, Cursor and VS Code, and says
which have Silk already. *Connect* adds Silk to that app's MCP settings (Claude Code through its own `claude mcp add`
command; for the others Silk first keeps a copy of the settings file as it was, `<file>.osmus-backup`), and *Remove*
takes it out again. Then restart the app (for Claude Code, start a new session). *Copy configuration* copies the entry
for any other app.

### By hand

Silk installs its MCP server, `Silk.Bridge.exe`, next to the add-in, for each Revit version. Add it to your AI app
as an MCP server the app starts itself (a *stdio* or *command* server), with no arguments. These are Revit 2024's
paths; for another version, put its year in the path:

| Silk installed with | Path of `Silk.Bridge.exe` |
|---|---|
| The single-user installer | `%AppData%\Autodesk\Revit\Addins\2024\Silk.Revit\Silk.Bridge.exe` |
| The all-users installer | `C:\ProgramData\Autodesk\Revit\Addins\2024\Silk.Revit\Silk.Bridge.exe` (Revit 2027: `C:\Program Files\Autodesk\Revit\Addins\2027\Silk.Revit\Silk.Bridge.exe`) |
| The bundle, for you only | `%AppData%\Autodesk\ApplicationPlugins\Silk.bundle\Contents\2024\Silk.Revit\Silk.Bridge.exe` |
| The bundle, for all users | `C:\ProgramData\Autodesk\ApplicationPlugins\Silk.bundle\Contents\2024\Silk.Revit\Silk.Bridge.exe` |

Most AI apps take an entry like this in their MCP settings file. Write the full path, with your own user folder
(settings files do not expand `%AppData%`), and restart the app:

```json
{
  "mcpServers": {
    "silk": {
      "command": "C:\\Users\\<you>\\AppData\\Roaming\\Autodesk\\Revit\\Addins\\2024\\Silk.Revit\\Silk.Bridge.exe"
    }
  }
}
```

VS Code (agent mode) takes the same server in its `mcp.json`, under `"servers"`:

```json
{
  "servers": {
    "silk": {
      "type": "stdio",
      "command": "C:\\Users\\<you>\\AppData\\Roaming\\Autodesk\\Revit\\Addins\\2024\\Silk.Revit\\Silk.Bridge.exe"
    }
  }
}
```

The app can start before or after Revit: Silk's server connects to Revit at the first request, and again if Revit
restarts.

## Check that it works

Ask your AI app to describe the open Revit model with Silk: it calls `silk_model` and answers with the model's levels,
categories, family types and parameters. Then ask it for something, as you would in the prompt box. Silk's tools let
it:

| Tool | What it does |
|---|---|
| `silk_model` | Describes the model open in Revit |
| `silk_session`, `silk_find`, `silk_element` and the other context tools | Read where you are in Revit and what the model holds |
| `silk_select`, `silk_open_view`, `silk_navigate`, `silk_isolate` | Act at once on what you see: select, open a view, zoom, isolate |
| `silk_change` | Prepare direct edits of the model, new names for types and families and revision clouds among them, which wait for you in the Silk pane |
| `silk_redlines` | From Silk 2.10.0: read the comments of a marked-up PDF that you attached in the Silk pane, find the sheet, the view and the element each points at, and keep the list of what became of them |
| `silk_draw` | Prepare filled and masking regions and detail lines in a view, which wait for you in the Silk pane |
| `silk_annotate`, `silk_note`, `silk_present` | Prepare dimensions, tags, notes and keynotes, presentation drawings and sheets, which wait for you in the Silk pane |
| `silk_style`, `silk_camera` | Prepare view styles and templates, and cameras, which wait for you in the Silk pane |
| `silk_pattern`, `silk_table` | Prepare renumbering, elements arranged in patterns or randomized, and schedules of any kind, which wait for you in the Silk pane |
| `silk_building` | Read the building as an architect does (walls by role and type, openings, curtain walls, floors and roofs) and check its walls |
| `silk_build` | Prepare walls, doors and windows, curtain walls, floors, ceilings and roofs, also traced from a placed plan picture or PDF, which wait for you in the Silk pane |
| `silk_timer` | Prepare timers that run a saved workflow, Silk's steps or a request later or on a schedule, which wait for you in the Silk pane |
| `silk_catalog`, `silk_node` | Find the nodes Silk builds graphs with |
| `silk_workflows` | List the graphs saved in your Silk library |
| `silk_check` | Compile a graph and report what is wrong with it |
| `silk_preview` | Dry-run a graph and show it in the Silk pane |
| `silk_status` | Say what became of a change or a preview: still waiting for you, applied, discarded, done or failed |

Your AI app cannot change the model on its own: every change waits for you in the Silk pane, where you *Approve* it
(one undo step) or *Discard* it. If you turn on *Apply changes without approval* under the prompt box, Silk applies
each change, the AI app's too, as soon as its dry run succeeds, as one undo step. A graph that acts outside the model
(writing a file, isolating elements in a view) runs only when you approve it.

What Silk tells your AI app (the model summary, the comments of a PDF you attached, and the results of the graphs it
previews, such as element names, parameter values and IDs) goes to that app and to the service behind it, under their
own terms.

## More than one Revit open

Silk's server talks to the Revit that started last. To choose another one, add its process ID (shown in the
*Details* tab of Task Manager) to the server's entry: `"env": { "SILK_REVIT_PID": "12345" }`.

## If something goes wrong

| Your AI app reports | What to do |
|---|---|
| *No Revit with Silk is running* | Start Revit (2024 to 2027) with Silk installed and open a project. |
| *Silk's MCP tools need this computer signed in to osmus.app*, or, up to Silk 2.9.10, *Silk's MCP tools come with osmus.app's Max plan* | Sign in to osmus.app in the Silk pane (*Sign in*, at its top). If Silk is signed in already, go by [osmus.app/pricing](https://osmus.app/pricing) for what an account includes, not by the plan the older message names. Osmus testers: sign Revit in with your test account, then restart Revit. |
| *Revit did not answer within 5 minutes* | Revit is busy, or waiting in a dialog: answer the dialog, then ask again. |
| *Revit is still calculating in the background*, from Silk 2.10.1 | Nothing was changed. Revit still works out the colors of a plan, or the flows it shows: ask again in a moment. |

## Updates

Silk installs a downloaded update when Revit closes. Close your AI app first: while it runs `Silk.Bridge.exe`, the
installer cannot replace that file.
