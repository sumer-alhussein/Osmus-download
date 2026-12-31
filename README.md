<p align="center">
  <img src="docs/images/cover.png" alt="Osmus for Revit" />
</p>

<p align="center">
  <a href="https://github.com/sumer-alhussein/Osmus-download/releases/latest"><b>Download the latest release</b></a> ·
  <a href="#installation">Installation</a> ·
  <a href="#updates">Updates</a> ·
  <a href="#tools">Tools</a> ·
  <a href="#changelog">Changelog</a> ·
  <a href="#contributors">Contributors</a> ·
  <a href="https://github.com/sumer-alhussein/Osmus-download/issues">Report an issue</a> ·
  <a href="https://www.linkedin.com/company/osmus-tools/">LinkedIn</a>
</p>

# About Osmus

**Osmus** is a free add-in for **Autodesk Revit 2023, 2024, 2025, 2026 and 2027** that adds an *Osmus* ribbon tab with
productivity tools for BIM managers, architects and engineers:

- **Sheet composition & revisions** — create and rename sheets from Excel, apply revisions in bulk, build sheet sets
  by revision, write sheet scales into a parameter.
- **Selection helpers** — pick only walls or rooms, grab hidden elements or title blocks, drop grouped elements from a selection.
- **Model tools** — batch find/replace in model text, re-center rooms, create stair paths for whole floor plans, create standard worksets.
- **Cleanup** — purge unused view templates and filters, unplaced rooms and imported patterns.
- **Session helpers** — colour view tabs per document, switch the UI theme, and a *Warden* that double-checks risky commands.
- **Exports Manager** — batch export sheets and views to **PDF, DWG and DWF/DWFx** with saved profiles and custom file naming rules,
  and an export monitor to follow every file, cancel, and retry the ones that failed.
- **Silk** (Revit 2024 to 2027) — an assistant for Revit, in plain words, that you sign in to with an
  [osmus.app](https://osmus.app) account ([osmus.app/pricing](https://osmus.app/pricing) says what an account includes):
  it reads the model, acts on what you see, and proposes changes that wait for your approval. From 2.8.0 it is an add-in
  of its own, in the same releases, that you install when you want it: its *Silk* panel sits last on the *Osmus* tab
  (see [Silk](#silk)).
- **Automatic updates** — new versions are downloaded in the background and installed when Revit closes (a copy from
  the Autodesk Marketplace is updated there).

Osmus is developed by Sumer Alhussein. Contact: **support@osmus.app** · Follow Osmus on
[LinkedIn](https://www.linkedin.com/company/osmus-tools/) for new releases.

# Installation

## Requirements
- Windows 10/11, 64-bit
- Autodesk Revit 2023, 2024, 2025, 2026 or 2027

## Install
1. Download an installer from the [releases page](https://github.com/sumer-alhussein/Osmus-download/releases/latest):

   | File | Installs for | Location |
   |---|---|---|
   | `Osmus-<version>-SingleUser.msi` | You only — no administrator rights needed | `%AppData%\Autodesk\Revit\Addins\<year>` |
   | `Osmus-<version>-MultiUser.msi` | Every user of the computer — needs administrator rights | `C:\ProgramData\Autodesk\Revit\Addins\<year>`, and `C:\Program Files\Autodesk\Revit\Addins\2027` for Revit 2027 |

2. **Close Revit**, run the installer and tick the Revit versions you use. It takes a few seconds.
3. Start Revit: the **Osmus** tab appears in the ribbon.

Windows and Revit may warn you the first time: see [If Windows or Revit warns you](#if-windows-or-revit-warns-you).
A newer version installs over the previous one — no need to uninstall first, and from 2.0.0 on Osmus installs new
versions itself (see [Updates](#updates)).

**Silk** has installers of its own in each release, from 2.8.0: `Silk-<version>-SingleUser.msi`,
`Silk-<version>-MultiUser.msi` and `Silk.bundle.zip` (extracted into a folder named `Silk.bundle`). They install the
same way and to the same places, for Revit 2024 to 2027, and Silk works with Osmus or without it: its *Silk* panel
sits last on the *Osmus* tab, which Silk makes when Osmus is not installed. Until 2.7.0 Silk came inside Osmus, behind
*Enable beta features*; Osmus 2.8.0 no longer carries it, so install Silk once, and it finds your sessions, library and
settings where they were.

Install Osmus one way for each Revit version: Revit loads every copy it finds, so Osmus says when it is installed twice,
from the Autodesk Marketplace and with an Osmus installer. Installing Osmus for you only replaces a copy installed from
the Autodesk Marketplace.

<details>
<summary>Alternative: Autodesk bundle</summary>

`Osmus.bundle.zip` is the Autodesk application bundle. Extract it into a folder named `Osmus.bundle` (the
`PackageContents.xml` must be directly inside it) in one of these folders:

- `%AppData%\Autodesk\ApplicationPlugins` — for you only, every Revit version;
- for every user: `C:\ProgramData\Autodesk\ApplicationPlugins` (Revit 2023–2026) and
  `C:\Program Files\Autodesk\ApplicationPlugins` (Revit 2027, which no longer reads `C:\ProgramData`).

Revit loads the version matching each release automatically.
</details>

<details>
<summary>Silent install (IT deployment)</summary>

```bat
msiexec /i Osmus-2.0.0-MultiUser.msi /qn
```
Installs every Revit version silently (log with `/l*v osmus-install.log`). Users who are not administrators are
told about new versions in *About* but never get the Windows prompt: deploy updates the same way.
</details>

### If Windows or Revit warns you

Osmus is not digitally signed yet, so Windows and Revit cannot show who published it, and warn you the first time:

- **Windows** shows *"Windows protected your PC"* when you open the installer: click **More info → Run anyway**. The
  all-users installer also asks an administrator to confirm, with the publisher shown as *Unknown*.
- **Revit** shows *Security - Unsigned Add-In* when it starts: choose **Always Load**, and Revit remembers your choice.

To make sure a file is the one published here, compare its checksum. GitHub shows each file's checksum next to it on
the [releases page](https://github.com/sumer-alhussein/Osmus-download/releases/latest) (`sha256:…`). In PowerShell,
in the folder of your download, this prints your file's checksum in the same form (use your file's name):

```powershell
'sha256:' + (Get-FileHash .\Osmus-2.10.1-MultiUser.msi).Hash.ToLower()
```

The two must be the same. Automatic updates check this for you, and refuse a download that does not match.

## Updates

From version 2.0.0, Osmus keeps itself up to date:

- When Revit starts, Osmus looks for a new version on this page in the background and downloads it — Revit never waits for it.
- An **Update ready** button then appears on the *Osmus* tab: click it to restart Revit and install the update now.
  Otherwise it installs when you close Revit (with the installer's progress bar; an all-users installation asks an
  administrator to confirm).
- The next time Revit starts, a message confirms the update — or, if it could not be installed, links to its download.
- **About** shows the update status, a **Check now** button and the **Update automatically** switch (on by default).

The update uses the same kind of installation as yours (single-user MSI, all-users MSI or bundle), and every download
is checked against the checksum published with the release. Versions before 2.0.0 cannot update themselves: install
2.0.0 once from the [releases page](https://github.com/sumer-alhussein/Osmus-download/releases/latest).

A copy installed from the [Autodesk Marketplace](https://marketplace.autodesk.com/apps/b52e8d6f-72d9-4775-92b1-2a4e92f02e30)
does not update itself. Autodesk requires every copy of a Marketplace app to come from the Marketplace, so its new
versions are published there, and *About* links to its page. Marketplace copies that updated themselves from this page
before 2.9.1 stop doing so once they have 2.9.1.

Silk updates itself the same way, with its own files of each release and the *Update* button of its *Silk* panel. When
Osmus and Silk update together, Revit starts again once, after both are installed. Silk installed from the Autodesk
Marketplace, once its listing is out, does not update itself either: the last line of its pane links to its page there.

## Analytics

From version 2.3.0, Osmus shares analytics with osmus.app to improve Osmus: the tools you use and how they end,
errors, and what Silk adds to its activity log and sessions. File paths, project titles, user names, email addresses
and keys are replaced by codes before anything leaves your computer, and pictures never do. Sharing is on by default,
and a balloon tells you once, before anything is sent. Turn it off with **Share analytics** in *About* or in Silk's
settings; *Delete uploaded data* deletes what your computer sent. A company can turn it off for its users with a
policy. From 2.8.0 Silk, installed on its own, shares its activity log and sessions itself, after telling you once,
and the one switch covers both. The [privacy policy](PRIVACY.md#analytics) says what is shared, and why.

## Uninstall
Windows **Settings → Apps → Installed apps → Osmus** (or **Silk**) **→ Uninstall**, with Revit closed. The add-in files are removed
from the Revit add-ins folder; your export profiles (`Documents\OsmusExportProfiles`) and settings
(`%AppData%\Osmus`) are kept and can be deleted by hand.

# Tools

The tools are grouped the way they appear in the ribbon.

## Osmus
| | Tool | What it does | How to use |
|---|---|---|---|
| <img src="docs/images/Osmus.png" width="56" /> | **About** | Shows the installed version, the Revit version and links to this page, the releases, documentation, license and contact — and the [updates](#updates): status, *Check now* and the *Update automatically* switch (a copy from the Autodesk Marketplace links to its Marketplace page instead). | Click *About*. |
| <img src="docs/images/tools/General_Update.png" width="56" /> | **Update ready** | Appears when a new version of Osmus has been downloaded. | Click to restart Revit and install it now; otherwise it installs when you close Revit. |
| <img src="docs/images/tools/Silk_SilkPane.png" width="56" /> | **Silk** (faded) | Shown only where Osmus is installed without [Silk](#silk), in Revit 2024 to 2027, in a *Silk AI* panel at the end of the tab: it offers Silk AI Assistant's free 14-day trial. It goes once Silk is installed. | Click it to open Silk's download (a copy from the Autodesk Marketplace opens Silk's Marketplace page). |

## Sheet Composition
| | Tool | What it does | How to use |
|---|---|---|---|
| <img src="docs/images/tools/Import_SheetsExcel.png" width="56" /> | **Sheets to Excel** | Saves the Excel template used to create or rename sheets (`Number`, `Name` columns). | Click, choose a folder → `Import sheets.xlsx` is created. **Shift + click** fills it with the sheets already in the model, so you can rename them. |
| <img src="docs/images/tools/Import_CreateSheets.png" width="56" /> | **Create/Update Sheets** | Creates the sheets listed in the template; sheet numbers that already exist get the name from the template instead. Of sheets that share a number, in different sheet collections (Revit 2025 and later), the open one is renamed, or the only one whose name the template does not list; otherwise the row is skipped and the sheets are named. Rows whose number or name has a character Revit does not allow are skipped and listed. | Fill the template, click, pick the file, then pick the title block type for the new sheets. |
| <img src="docs/images/tools/Revision_BulkRev.png" width="56" /> | **Bulk Revision** | Adds one revision to many sheets at once (sheets that already carry it are skipped). | Click, choose the revision, tick the sheets, *Select*. **Shift + click** removes the revision from the ticked sheets instead. |
| <img src="docs/images/tools/Revision_RevSet.png" width="56" /> | **Sheet Set by Revision** | Creates a sheet set (for printing/exporting) holding every sheet that carries the chosen revision. | Click, choose the revision. An existing set with that name is deleted and re-created. |
| <img src="docs/images/tools/Sheets_SheetScaleParameter.png" width="56" /> | **Sheet Scale Parameter** | Copies each sheet's *Scale* into a parameter, so it can be scheduled or shown in title blocks: a Text parameter receives it as Revit shows it (e.g. `1 : 100`), a Number or Integer parameter its number (`100`). | Create a Text (or Number) parameter bound to *Sheets* (project or shared) first. Click: every sheet is selected — refine with `Ctrl + click`, `Shift + click` or the search box — choose the parameter on the left (each shows whether it is shared or a project parameter, and its type), *Copy Scale*. |

## Selection
| | Tool | What it does | How to use |
|---|---|---|---|
| <img src="docs/images/tools/Select_PickWalls.png" width="56" /> | **Pick Walls** | A selection mode that only accepts walls. | Click, then click or window-select in the view; only walls are picked. Click *Finish* on the Options Bar when done. |
| <img src="docs/images/tools/Select_PickRooms.png" width="56" /> | **Pick Rooms** | A selection mode that only accepts rooms. | Same as *Pick Walls*, for rooms. |
| <img src="docs/images/tools/Select_GetHidden.png" width="56" /> | **Get Hidden Elements** | Turns on *Reveal Hidden Elements* and selects everything hidden in the active view. | Open the view, click. Review the selection, then unhide or leave as is. |
| <img src="docs/images/tools/Select_GetTtbs.png" width="56" /> | **Get Sheet Title Blocks** | Selects the title blocks of the selected sheets (for editing their parameters in one go). | Select sheets in the Project Browser, click. |
| <img src="docs/images/tools/Select_RemoveGrouped.png" width="56" /> | **Remove Grouped Elements** | Removes grouped elements and groups from the current selection, leaving the loose elements. | Make a selection, click. |

## Model
| | Tool | What it does | How to use |
|---|---|---|---|
| <img src="docs/images/tools/Edit_EditModelText.png" width="56" /> | **Edit Text** | Find and replace text in model text elements, optionally adding a prefix and a suffix. | Select model text (or click first and pick it). Enter the text to find and its replacement (empty deletes it), or a prefix and a suffix; *Match case* is optional. Check the preview and click *Update Text*. |

## Rooms
| | Tool | What it does | How to use |
|---|---|---|---|
| <img src="docs/images/tools/Select_CenterRooms.png" width="56" /> | **Re-center Rooms** | Moves room locations (and their tags in the active view) to the center of the room's bounding box. | Click, pick the rooms in the view, then click *Finish* on the Options Bar. |

## Annotate
| | Tool | What it does | How to use |
|---|---|---|---|
| <img src="docs/images/tools/Tools_StairPathPro.png" width="56" /> | **Stair Path Pro** | Creates stair path annotations for every stair in the selected floor plans — including stairs from linked models if you want. | Click: every floor plan is selected — refine with `Ctrl + click`, `Shift + click` or the search box — choose the stair path type (and whether to include linked models) on the left, *Create Paths*. |

## Collaboration
| | Tool | What it does | How to use |
|---|---|---|---|
| <img src="docs/images/tools/Workset_Create.png" width="56" /> | **Create Worksets** | Creates the office-standard worksets (AR Interior, AR Facade, AR Structure, AR FFE, AR Site, Z_Link …) that are missing from the model. | In a workshared model, click, tick the worksets to create. The tool offers to rename *Shared Levels and Grids* to *AR Grids and Levels*. |

## Cleanup
| | Tool | What it does | How to use |
|---|---|---|---|
| <img src="docs/images/tools/Audit_PurgeTemplates.png" width="56" /> | **Purge View Templates** | Lists the view templates not used by any view or view type. | Click, tick what to delete, *Select*. |
| <img src="docs/images/tools/Audit_PurgeFilters.png" width="56" /> | **Purge View Filters** | Lists the view filters not used by any view or view template. | Click, tick what to delete, *Select*. |
| <img src="docs/images/tools/Audit_PurgeRooms.png" width="56" /> | **Purge Unplaced Rooms** | Lists the rooms that are not placed in the model. | Click, tick what to delete, *Select*. |
| <img src="docs/images/tools/Audit_DeletePatterns.png" width="56" /> | **Delete Imported Patterns** | Deletes every fill and line pattern whose name starts with *Import* (left behind by CAD imports). | Click — there is no list; deletion is immediate (use *Undo* if needed). |

## Monitoring
| | Tool | What it does | How to use |
|---|---|---|---|
| <img src="docs/images/tools/Settings_Warden.png" width="56" /> | **Warden** | Asks *"are you sure?"* before commands that often hurt model health: *Model In-Place*, *Import CAD* and *Paint*. | Click to turn it on or off (it is off at first); the state is remembered the next time Revit starts. While Warden is on, its button shows a blue exclamation. |

## Windows
| | Tool | What it does | How to use |
|---|---|---|---|
| <img src="docs/images/tools/Settings_ColourTabs.png" width="56" /> | **Colored Tabs** | Colors the view tabs by document, so views of different models (and links) are easy to tell apart. Revit 2023 to 2027. | Click to turn it on or off; remembered between sessions. Turning it off gives the tabs Revit's colors back. |
| <img src="docs/images/tools/Settings_UiToggle.png" width="56" /> | **Light / Dark mode** | Switches the Revit user interface between light and dark theme (Revit 2024 and later). | Click to switch. **Shift + click** also sets the drawing canvas to dark. |

## Export
| | Tool | What it does | How to use |
|---|---|---|---|
| <img src="docs/images/tools/Export_Schedule.png" width="56" /> | **Schedule to Excel** | Exports the schedule shown in the active view to an Excel file. While Revit still calculates the flows it shows, it waits. | Open a schedule view, click, choose a folder → `Export schedule.xlsx`. |
| <img src="docs/images/tools/Dev_ExportsManager.png" width="56" /> | **Exports Manager** | Exports sheets and views to **PDF**, **DWG**, **DWF/DWFx** and **images** in one go, with saved profiles, per-format options and custom file names. The sheet list's *Size* column gives each sheet's paper (A1, ARCH D, …) with a small portrait or landscape mark. | See below. |
| <img src="docs/images/tools/Export_QuickImage.png" width="56" /> | **Quick Image** | Exports the active view (a plan, a section, a 3D view, a sheet…) as an image in one click, with the defaults of Revit's *Export Image* until you change them. It never replaces an earlier image: a second one of a view is named "name (2)". It waits for the colors of a colored plan, as the Exports Manager does. | Click to save the image in your Downloads folder. Its slide-out, **Quick Image Settings**, sets the folder, the export range (the current window or its visible portion) and the image options. |

### Using the Exports Manager

1. **Profile** — pick a profile or *More → Save As* to create one; the first time, the window's settings are saved as
   a *Default* profile. Everything in the window (formats, options, naming rules, save location, the list shown) is
   stored in the profile. With *Auto-save profile on Export* ticked (the default), the profile is saved every time you
   export.
2. **Save Location** — the folder that receives the files; each format goes into its own `PDF`, `DWG`, `DWF` or `Images` sub-folder.
   Leave it empty to export to `Documents\Osmus\<project name>`.
3. **Select Model** — the host model or one of its loaded links.
4. **Sheets List / Sheets / Views** — show the sheets of a sheet list schedule, all sheets, or the exportable views
   (floor plans, ceiling plans, 3D). Everything is selected by default; use `Ctrl + A`, `Ctrl + click` and
   `Shift + click` to refine, or the search box to filter.
5. **Custom file name** — click the pencil next to the *file name* box to build the naming rule from sheet/view
   parameters, project information and date/user values, each with a prefix, suffix and separator. Sheets and views
   have separate rules; the defaults are `<Sheet Number> - <Sheet Name>` and `<View Name>`. Sheets or views whose
   names come out the same get a file each, as in `Level 1.pdf` and `Level 1 (2).pdf`, and the export's log says which
   is which.
6. **Export PDF / DWF / DWG / Image** — switch each format on or off and open its options (paper, zoom, colours,
   raster quality, *Combine into a single file*, DWG export setup, xrefs…). *Combine into a single file* gives one
   PDF and one DWF or DWFx for all the selected sheets and views, named after the project, its pages in the order of
   the list. The DWF options' *Optimize* makes DWF and DWFx files with pictures much smaller: each picture keeps 300
   dots per inch at its size on the sheet, photos and scans become high-quality JPEGs, and lines and text stay the
   same. The image options are those of Revit's *Export Image*: zoom to a percentage of the actual size or fit to a
   number of pixels, the formats of shaded and other views, and the raster quality.
7. **Export** — opens the **export monitor**, which exports the files one by one and shows each of them with its
   format and status, a progress ring with the percentage, the start time, the elapsed time and an estimate of the
   time left. A file that could not be written (for example a PDF that is still open in a viewer) is marked as
   failed with the reason: close the file and click **Retry** on that row, or **Retry failed** for all of them.
   While Revit still works out the colors of a plan in the background, or the flows it shows, the export waits, so a
   colored plan keeps its colors. It starts as soon as Revit is done, and a balloon says so when that takes longer
   than a moment.
   **Cancel** stops after the current file; **Resume** picks up the remaining ones. **Open export folder** opens
   the destination and **Open log** the log of the run (`%TEMP%\Osmus\Logs`), handy when reporting a problem.

<p align="center">
  <img src="docs/images/export-monitor.png" width="620" alt="The export monitor while exporting" />
</p>

## Silk
| | Tool | What it does | How to use |
|---|---|---|---|
| <img src="docs/images/tools/Silk_SilkPane.png" width="56" /> | **Silk** | An assistant for Revit, in plain words: it reads the model, acts on what you see (selects, opens a view, zooms), and proposes changes, as direct edits or a Dynamo graph, that change nothing until you approve. Revit 2024 to 2027, an add-in of its own from 2.8.0. | Install Silk (see [Install](#install)), then click *Silk* in the *Silk* panel, the last on the *Osmus* tab, to open its pane and sign in to osmus.app. See below. |
| <img src="docs/images/tools/General_Update.png" width="56" /> | **Update** | Silk's own updates: opens the release page, or, once a new version of Silk has been downloaded, restarts Revit and installs it. | Click it; otherwise a downloaded update installs when you close Revit. |
| <img src="docs/images/Osmus.png" width="56" /> | **Osmus** (faded) | Shown only where Silk is installed without Osmus, in an *Osmus Tools* panel before Silk's: Silk works better with Osmus's tools, which are free. It goes once Osmus is installed. | Click it to open Osmus's download (a copy from the Autodesk Marketplace opens Osmus's Marketplace page). |

### Using Silk

1. **Sign in** — click *Sign in* at the top of the pane and type your email on osmus.app's page: Silk connects by
   itself. An account's first sign-in starts a free 14-day trial, with no card needed, and
   [osmus.app/pricing](https://osmus.app/pricing) says what an account includes. The prompt box then uses the model that
   osmus.app provides, with no key of your own. Agree, in the pane's settings, to send your requests to it (see the
   [privacy policy](PRIVACY.md) for what is sent, and where).
2. **Ask** — type what you want in English or Arabic, in a model you can try things in (a copy, at first). The prompt
   box keeps your requests in sessions, for each project: pick a conversation up again in *Sessions*, pin it, or start
   a *New session*. A request carries the last exchanges of its session, so you can ask a follow-up question.
3. **Check, then approve** — before anything changes, Silk runs the change, undoes it and shows what it would change.
   *Approve* applies it as one undo step; *Discard* drops it, and *Revise…* asks for another; with either you can say
   why, and Silk's next request takes your reasons into account. A request that only reads the model is done after
   that run. A graph that acts outside the model (it writes a file, or isolates elements in a view) is not run before
   you approve it. When a request does not say what to change, Silk asks. *Apply changes without approval*, under the
   prompt box, applies each change as soon as its run succeeds, as one undo step; files still wait for you.
4. **Drawing** — Silk draws filled and masking regions and detail lines from rectangles, circles, rings, ellipses,
   polygons and paths, in plans, sections, elevations and drafting views, or in a new drafting view. It reuses a region
   type or line style that looks as asked, or makes one named after its look. The pane shows the shapes before you
   approve them. On sheets Silk draws lines only, as Revit does: draw regions in a drafting view and place it on the
   sheet.
5. **Annotating** — ask in a few words ("add dimensions to this plan", "dimension this section", "حط قياسات على
   البلان") and Silk annotates the whole drawing as such a view needs, in one change; asked again, it adds only what
   is missing. A plan with curved or angled walls is dimensioned along its walls, and grids whichever way they run,
   each string with its total. Silk dimensions, tags, notes, keynotes and details plans, sections, elevations and
   details as your project does: it reads how your views are annotated (text and tag types, dimension rows, where
   labels stand), places one item at a time, looks at it and fixes it, then proposes the whole drawing as one change.
   It checks a view's annotation (labels that overlap, strings that cross, notes whose words differ from what they
   point at) and fixes what it finds, makes presentation drawings in a copy of a view, and lays out and dresses sheets.
6. **Views and cameras** — ask for a side of the building in a 3D view ("the left elevation", "from the southwest")
   and Silk frames it there in one step. It copies a view's state to other views, all of it or some parts (the camera,
   crop, view range, Visibility/Graphics, filters, display, template), makes and changes view templates, and changes
   how a view looks from a prompt: categories hidden, colored or halftone, filters, shadows and the sun, profile lines,
   a sky, sketchy lines, colors by a parameter. It checks the result against rules of taste and suggests fixes. It
   makes cameras and axonometric views from words ("the lobby from its door", "a bird's-eye view from the northwest,
   30° down"), at eye height with your project's lens and template, and says why something does not show in a view.
7. **Numbering, patterns and schedules** — Silk renumbers anything in one request (doors clockwise from the entrance,
   rooms per level, sheets, grids), in your format (D-101, 101A, 201-05), and refuses a number another element holds.
   It renames types and families together, to metric names or your office's style, once you have seen the old and new
   names.
   It places copies in a line, a grid, a circle or along a path (chairs around a table, a tree every 8 m), lines up and
   spaces elements, and randomizes values, types, colors and offsets in exact shares, with a seed that gives the same
   mix again. It makes and changes schedules of any kind, with their fields, filters, sorting, grouping and totals, and
   places them on sheets.
8. **Building** — Silk reads the building as an architect does (walls by role and type, the rooms on each side,
   openings, curtain walls, floors and roofs) and checks the walls with a fix for each finding. It builds walls, doors
   and windows, curtain walls, floors, ceilings and roofs from a prompt, with your project's usual types, and traces a
   plan picture or PDF you place in a floor plan into walls and openings ready to build. A door or window that gets
   another size keeps its family, its fire rating and its materials.
9. **Marked-up PDFs** — attach a PDF of your sheets that a reviewer has commented on, with the paper clip in the prompt
   box, and ask for a comment ("do number 4", "the next one"). Silk finds the sheet, the view and the element that the
   comment points at, and proposes the change with the reviewer's words beside it. Each comment is a change of its own
   that you approve, with an Undo of its own. Where a comment leaves something open, Silk asks, and it says when the
   drawing changed since the PDF was made. At the end, ask for the revision clouds and for the list of what became of
   each comment. This is a first version: a request carries out one comment, what was done is known until you close
   Revit, and it has not been tested on PDFs marked up in Bluebeam, Acrobat or Foxit yet. The PDF stays on your
   computer; the words of its comments go to the AI model (see the [privacy policy](PRIVACY.md)).
10. **Timers** — ask Silk to run a saved workflow, its own steps (an export to PDF, a check) or a request later or on a
   schedule (every day, weekday, week or few hours). A timer is approved like any change and runs while Revit has the
   project open; a change it makes to the model still waits for your approval. The pane's *Timers* tab lists, pauses,
   runs and removes them.
11. **Viewer** — each step of a request opens what it read, as a table or a chart. Drag the bar above the viewer to give
   it or the activity more room. The tries of one graph are versions in one tab, and *Run again* runs a graph again.
   Paths and commands in an answer have a *Copy* button. An answer with values for several items (counts, areas) shows
   them as a table whose *Copy* button pastes into Excel or Word, and Silk offers to create a schedule of them in
   Revit, which you approve like any change.
12. **Library** — save the graphs you want to run again, and import your own Dynamo graphs (`.dyn`) with their Player
   inputs. Every workflow and block has *Run*, which asks for its inputs as Dynamo Player does (text, numbers, sliders,
   files and folders, dropdowns of the model's levels, categories, types or views, and Revit's selection), and *Use in
   a request*, which starts a request that names it. *Inputs…* turns a saved item's fixed values into inputs. Silk runs
   a graph it cannot read node by node as it is, after you approve. Remove, retire and restore workflows and blocks in
   the pane, with *Undo*; saving a workflow pins the versions of the blocks it uses.
13. **Activity log** — Silk keeps a log of what it does on your computer, to find and fix problems; while you share
   [analytics](#analytics), what is added to it goes to osmus.app without paths or names. To report a problem, click
   *Save as zip…* in the pane's settings and attach the zip to your email or issue. *Clear…* deletes the log, and a
   setting turns it off (see the [privacy policy](PRIVACY.md)).

Requests to try:

| Reads | Changes |
|---|---|
| `How many doors are in the model?` | `Number the doors D-1, D-2, ... in their Mark parameter.` |
| `List every level with its elevation.` | `Copy each door's Mark into its Comments.` |
| `Which doors have an empty Mark?` | `Rename every sheet to upper case.` |
| `What is the total length of all walls?` | `Write "Checked" in the Comments of every wall.` |
| `List the rooms whose area is above 20 square meters.` | `Draw three model lines 1000 apart along X, each 3000 long.` |
| `Find the walls taller than 3 meters and list their IDs.` | `Give all doors the same Mark "X".` |
| `What is the area of each room on Level 1?` | `Create a schedule of the doors, counted by type.` |
| `Which filled region types does the model have?` | `Draw a light gray filled region, a 3 by 2 meter rectangle, in a new drafting view.` |
| `Check the annotation of this view.` | `Prepare this plan for construction at 1:50.` |
| `Show me the building from the southwest.` | `Make the furniture halftone in the Level 3 plans.` |
| `Why do the doors not show in this view?` | `Make a camera of the lobby from its door.` |
| `Check the walls on Level 1.` | `Renumber the doors on Level 1 clockwise from the main entrance, D-101, D-102, ...` |
| `Describe the exterior walls of Level 1 and their layers.` | `Put 8 chairs around the table, facing it.` |
| `Which comments does the attached PDF have?` | `Do comment number 4 of the attached PDF.` |
| `Which timers does this project have?` | `Make a door schedule with Mark, Type, Width and Height, with a count per type, and put it on A601.` |
| | `Every weekday at 17:00, export A601 to PDF.` |

In Arabic: `كم عدد الأبواب في النموذج؟` (how many doors are in the model) or `رقّم الأبواب بالشكل D-1 و D-2 ... في باراميتر Mark.`
(number the doors D-1, D-2, … in their Mark).

Silk does not get every request right yet: read what it would change before you apply it.

Once Silk is signed in to osmus.app, connect AI apps (Claude, Codex, Cursor, VS Code) to it from its settings
([osmus.app/pricing](https://osmus.app/pricing) says what an account includes): see
[Silk and AI apps (MCP)](docs/silk-mcp.md).

# Changelog

## 2.10.1

- **Revit stays open when [Silk](#using-silk) makes large changes one after another.** While a plan is open that is
  colored by its rooms, Revit works the colors out again in the background after a change. When Silk's next change came
  in that moment and was a large one, such as deleting hundreds of elements, Revit 2024 could close, and Revit 2025 to
  2027 could stop responding for good, and work that was not saved was lost. Now Silk waits until Revit is done, which
  seldom takes longer than a moment; when it does, the pane says so.

## 2.10.0

- **Colored plans are exported with their colors.** When rooms change on a plan that is colored by them, Revit works the
  colors out again in the background. Exported in that moment, the plan was refused, and its sheet could come out with a
  hatch over the changed rooms and "Calculating..." in the legend, without a word. Now the
  [Exports Manager](#using-the-exports-manager), **Quick Image** and Silk's exports wait until Revit is done, which
  seldom takes longer than a moment; when it does, they say so. They wait for the flows of ducts and pipes too, as does
  **Schedule to Excel**.
- **[Silk](#using-silk) carries out the comments of a marked-up PDF.** Attach a PDF of your sheets with the paper clip
  and ask for a comment: "do number 4", or "the next one". Silk finds the sheet, the view and the element that the
  comment points at, and proposes the change with the reviewer's words beside it. Each comment is a change of its own
  that you approve, with an Undo of its own. Where a comment leaves something open, Silk asks. Then it draws the revision
  clouds, and lists what became of each comment. PDFs from Revit work, also saved again by another program, printed, or
  scanned with their words. When the drawing changed since the PDF was made, Silk says so.
- This is a first version of it. A request carries out one comment. What was done is known until you close Revit, so
  have the clouds drawn and the list made before that. The next day, attach the PDF again and go on with the number you
  stopped at. It has not been tested on PDFs marked up in Bluebeam, Acrobat or Foxit yet: please tell us how it does on
  yours.
- AI apps can work through the comments too (`silk_redlines`, see [Silk and AI apps](docs/silk-mcp.md)), once you have
  attached the PDF in Silk's pane.
- **When Silk moves things, it says what stayed.** Revit leaves some elements where they are without a word: a wall
  between two others, moved along its own line; a door, moved out of its wall; a table, moved up from its level. Others
  go only part of the way: a door moved aslant goes along its wall. Silk said that it had moved them. Now it says which
  ones did not move, or not all the way, and why, and proposes nothing when none of them moved. So it does when it lines
  things up or spaces them evenly.
- **Silk moves text, tags, dimensions, images, scope boxes and linked models.** Asked to move, turn or line up nothing
  else, it said that nothing would change, and proposed nothing. Now the preview says where each stood and where it will
  stand.
- Asked for copies of a door or window in places across its wall, Silk no longer puts them all on top of the first one:
  it says that no copy can go there.
- **Silk asks you once more to agree to what it sends**, as the comments of a PDF you attach go to the AI model. The
  reviewers' names go as codes, but a name written in a comment or on the drawing goes as it is. The PDF itself and its
  file name stay on your computer. The [privacy policy](PRIVACY.md) says so too, and that Silk's AI models now run in
  Singapore only.

## 2.9.11

- **The [Exports Manager](#using-the-exports-manager) writes a file for every sheet and view.** Two of them with the
  same file name went into one file, the last over the others, and the monitor counted them all as exported. That is so
  for a floor plan and a ceiling plan that are both named Level 1, and for sheets of different collections with the same
  number and name. Now each gets its own file, as in *Level 1.pdf* and *Level 1 (2).pdf*. The same ones get the same
  names when you export again, and the export's log says which file is which. Files of earlier exports are still replaced.
- **A profile picked in the [Exports Manager](#using-the-exports-manager) brings its own list.** While the list showed
  views, a profile saved with *Sheets* or *Sheets List* left it on views. With *Auto-save profile on Export*, the next
  export then saved the wrong list into the profile. Now the list changes to the one the profile was saved with.
- **[Silk](#using-silk) can rename types and families.** Ask for metric names, or for names in your office's style: Silk
  renames door, window, wall and floor types, title blocks and other families together, in one change. You see the old
  and new names before you approve them, and one Undo brings the old names back. When a name is blank, taken already, or
  has a character Revit does not allow, nothing is renamed, and Silk says which type or family it is about.
- **The [analytics](#analytics) no longer miss a colleague's name inside a text.** In a workshared model, Osmus and Silk
  share a code in place of the Revit user names of the people who own elements. That worked only for a name that stood on
  its own: one inside a text could be shared as it was, in an error such as "owned by jane.smith", in an answer of Silk's
  tools, or in a session of the prompt box. Now it is replaced there too.
- **Silk asks you to sign in, and names no plan.** Its sign-in card, the library's buttons and the answer an AI app gets
  say what Silk needs, this computer signed in to osmus.app, and that [osmus.app/pricing](https://osmus.app/pricing) says
  what an account includes.

## 2.9.10

- **Sheets that share a number are no longer mixed up.** In Revit 2025 and later, sheets in different sheet collections
  can have the same number. [Silk](#using-silk) took the first one it found, so a view could land on the wrong A101, and
  **Create/Update Sheets** renamed the last one. Now the sheet you have open is the one meant. Where that does not
  settle it, nothing is changed, and you see each of them with its collection and its ID. Silk's list of sheets says
  which collection each is in.
- **PDF exports in Revit 2027 wait until Revit is ready.** Revit 2027 refuses every PDF while it still works out the
  colors of a plan in the background, so an export right after such a plan was opened failed, and *Retry failed* failed
  again. Now the [Exports Manager](#using-the-exports-manager) and Silk, its timers included, write the PDFs as soon as
  Revit is done.
- **Silk works faster.** Until now, much of its code was released without the compiler's optimizations. The dimensions of
  a small plan with curved and angled walls took 7 seconds in Revit 2024 and 12 in later versions; now they take 4 and 3.
  A large plan of straight walls takes 13 to 36% less time, and the walls in a picture or PDF of a plan are found in a
  third of the time in Revit 2024 and in a fifth in later versions. On large plans, more room names can make way for the
  dimensions.
- **A door or window that gets another size stays the door it is.** Asked to make doors 42" wide, Silk gave them the
  first type of that size it found, also from another family: a 90-minute door could come out unrated. Now each keeps
  its family, its fire rating, its materials and everything else of its type, also where the family works out its size
  with formulas, as Autodesk's German doors and windows do. A new door or window asked for by its size comes in the
  family your project uses most, where it has that size.
- Asked to move viewports that a saved position holds (Revit 2026 and later), Silk moves the others and says which ones
  stayed, which position holds them and how to free them. It can also clear a setting that names another element, such
  as a view's scope box or a viewport's saved position.
- An edit that names its own units is done in them, flipping a door shows in the preview what flips, Revit's *Redo*
  brings a change back in Silk's activity, and Silk no longer says it proposed a change when it did not.

## 2.9.9

- **[Silk](#using-silk) dimensions plans with curved and angled walls along their walls.** "Add dimensions to this plan"
  used to take every building for a rectangle. Now each wall gets one string beside it, at its own angle, through all
  the doors, openings, walls and columns that stand on it, and in the row beyond it its length from end to end, so
  nobody has to add it up. Curved walls get their arc lengths and their radius, columns on a circle the angles between
  them. Then come the clear distances between the parts of the building, one angle for each part that is turned, and the
  width and depth over all. No distance is given twice, what would not read at the plan's scale is left out, and asked
  again Silk adds only what is missing. The walls of a plan of mostly straight ones are dimensioned as before.
- **Grids are dimensioned whichever way they run**: side by side at any angle, out from a center, or in arcs around it,
  each row with its total. "Add dimensions" brings them with a plan's walls, and "dimension the grids" brings them
  alone.
- **Round columns are no longer dimensioned as curved walls** inside rooms, and a curved wall in a room gives its radius
  under its length.
- **Silk's dimensions leave the plan's own lines alone.** Where a string has no wall face to measure from, it measures a
  short hidden line. Such lines could move a detail line of the drawing that ended right there, and they printed as gray
  dashes. Now they stand clear of the drawing's lines, as specks under the dimension's own ticks. Plans that Silk
  dimensioned before keep their dashes until those dimensions are made again.
- Small dimensions side by side, as a wall's 10 beside a 47, no longer read as one number, and the checks of a view's
  annotation see dimensions at an angle and along arcs as they are drawn.

## 2.9.8

- **Optimize now makes DWF and DWFx files with pictures many times smaller.** Revit writes a picture on a sheet with
  all of its pixels, however small it stands there: a logo 16 cm wide can carry 17,000 pixels across. *Optimize* in the
  [Exports Manager](#using-the-exports-manager)'s DWF options kept every one, and never reached the pictures inside DWF
  files. Now each picture keeps what its size on the sheet can show, 300 dots per inch; photos and scans become
  high-quality JPEGs, while logos and line work stay lossless; and fonts that Revit writes twice are kept once. Lines
  and text stay as Revit wrote them. Eight sheets with photos, scans and logos went from 38 MB to 7.8 MB.
- **Combined files follow the list.** The pages of a combined DWF, DWFx or PDF now stand in the order the Exports
  Manager lists them, whichever column it is sorted by. Before, a DWF's pages stood in the order the sheets were made in
  the model, and a PDF's in the order their rows were clicked. Separate files are exported in the list's order too.

## 2.9.7

- **Each add-in shows where the other is missing.** Osmus, in Revit 2024 to 2027, ends the *Osmus* tab with a *Silk
  AI* panel and a faded **Silk** button where Silk is not installed: its tooltip offers Silk AI Assistant's free 14-day
  trial, and a click opens Silk's download. Silk, installed without Osmus, adds an *Osmus Tools* panel with a faded
  **Osmus** button: Silk works better with Osmus Productivity Tools, which are free, and a click opens their download.
  With both installed, neither shows. Copies from the Autodesk Marketplace open the other add-in's Marketplace page.

## 2.9.6

- **DWF and DWFx files are combined.** In the [Exports Manager](#using-the-exports-manager), *Combine into a single
  file* now puts the selected sheets and views into one DWF or DWFx named after the project, a page each, as it does
  for the PDF. Before, every sheet came out as a file of its own. The DWF options' *Merge Views* box, which did
  nothing, is gone.
- **Optimize, for smaller DWF and DWFx files.** A new switch in the DWF options: once Revit has written a file, Osmus
  stores its images again without loss in the fewest colors they need and compresses the file again. It keeps the new
  file only when it is smaller and every image shows exactly the same pixels. DWFx files of shaded, rendered or raster
  views gain the most (two sheets of 3D views: 7.7% smaller in Revit 2025 to 2027, 4.4% in Revit 2024); drawings of
  lines only, and DWF files, stay as Revit wrote them.

## 2.9.5

- **Ask Silk for dimensions in a few words, and the whole drawing gets them.** "Add dimensions to this plan" (or "حط
  قياسات على البلان") draws, in one change you approve, all the plan needs: its sides in rows, every room's width and
  depth, curved walls by their arc length, the doors and windows along their walls, and tags on the rooms, doors,
  windows and walls. A section or an elevation gets its levels, heights, grids and what it cuts; a stair its steps,
  counted and measured; a detail its layers, named in your project's words. Silk looks its work over before it shows
  it, leaves out what is hidden or would not read at the view's scale, and asked again it adds only what is missing.
  Dimensions get short witness lines, and spot levels a clear place of their own.
- **Silk's prompt box recovers from errors that used to end a request**, and understands more everyday Arabic.
- **Silk's pane describes osmus.app's new sign-in**: *Sign in* opens osmus.app's page, where you type your email, and
  Silk connects by itself, with no code to approve. Once you are signed in, Revit comes forward, or its button on the
  taskbar flashes.
- **The candy is alive**: bubbles move inside the candy in *About*, in three looks that take turns, and the candy
  stands beside Silk's waiting line while a request runs, with a shake every few seconds. Where Windows' animation
  effects are off, it stands still.
- The [privacy policy](PRIVACY.md) says that you sign in to osmus.app with your email.

## 2.9.4

- **Silk's MCP server and add-in manifest name it *Silk AI Assistant***, the name Silk takes on the Autodesk
  Marketplace. AI apps show the server as *Silk AI Assistant (Osmus)* (it was *Silk for Revit (Osmus)*), and their
  settings still call it `silk`, so nothing needs connecting again.

## 2.9.3

- **Osmus and Silk name osmus.app as their publisher's contact**: Autodesk's package description, the add-ins'
  manifests, the installers' entry in Windows' installed apps and About's *Contact* link give https://osmus.app and
  support@osmus.app.

## 2.9.2

- **Silk installed from the Autodesk Marketplace updates through the Marketplace only**, as Osmus has since 2.9.1: it
  never checks this page for a new version or installs one from here. The last line of Silk's pane says where the copy
  came from and links to Silk's Marketplace page (Silk's page on osmus.app until its listing is out). Osmus and Silk
  also recognize a Marketplace copy by its missing updater, and such a copy no longer reports an update another copy
  left behind.
- **Silk installed from the Autodesk Marketplace runs its prompt box on osmus.app only**, as its listing declares: its
  settings never offer a service and key of your own.
- **Silk's tools for AI apps (MCP)** describe what each tool does and nothing more, as the Autodesk Marketplace asks of
  MCP tools. What they told the AI model is in Silk's guides, which the AI app reads before it first uses a tool.
- **Silk knows Quick Image**: asked for an image file of a view, it points to *Quick Image* on the ribbon, since its own
  exports write PDF, DWG and DWF files.
- **Silk's pane says when a trial ends**, in its settings and in the tooltip of its account button. An osmus.app
  account's first sign-in from Silk now starts a free 14-day trial of Silk Max, with every tool and MCP.
- **Silk's [license agreement](SILK-LICENSE.txt)** no longer calls Silk early access, and says how each copy is
  updated: a copy from the Autodesk Marketplace through the Marketplace only, the others as before.

## 2.9.1

- **Copies installed from the Autodesk Marketplace update through the Marketplace only.** Autodesk requires every
  copy of a Marketplace app to come from the Marketplace, so these copies no longer check this page for a new version
  or install one from here. *[About](#osmus)* says so and links to the Marketplace page. Copies that updated
  themselves from here before are recognized as well, by the folder the Marketplace installed them into.
- **Silk installed for all users** now updates with Silk's installer. Since 2.8.0, an administrator's copy fetched
  Osmus's installer instead.

## 2.9.0

- **Images in the [Exports Manager](#using-the-exports-manager)**: a new *Export Image* card exports the selected
  sheets and views as images, with the size and format options of Revit's *Export Image* dialog (zoom to a percentage
  of the actual size or fit to a number of pixels; the formats of shaded and other views; the raster quality).
  Profiles keep them, and the images go to an *Images* folder in the save location. As with that dialog's default
  options, the images leave out reference and work planes, scope boxes, crop boundaries and the tags of views on no
  sheet: Revit exports images for add-ins with these options only.
- **[Quick Image](#export)** (Export panel) exports the active view as an image in one click, with Revit's *Export
  Image* defaults until you change them in **Quick Image Settings**, the panel's slide-out: the folder (by default your
  Downloads folder), the export range (the current window or its visible portion) and the image options. It never
  replaces an earlier image: a second one of a view is named "name (2)".
- The Exports Manager's *Size* column gives each sheet's paper, read from its title block (A0 to A6, B0 to B5, ANSI
  and ARCH sizes, or its size in millimeters or inches), with a small mark that shows portrait or landscape. It used
  to show N/A.
- **[Colored Tabs](#windows) is back in Revit 2025, 2026 and 2027**: the button returns to their ribbon, and the view
  tabs are colored by document as in Revit 2023 and 2024. Silk's `colored_tabs` edit turns it on or off in every
  version too.
- The [third-party notices](THIRD-PARTY-NOTICES.txt) that ship with both add-ins name their two agreements,
  [Osmus's](LICENSE.txt) and [Silk's](SILK-LICENSE.txt).

## 2.8.0

- **[Silk](#silk) becomes an add-in of its own** (Revit 2024 to 2027): install it beside Osmus or without it, with
  `Silk-2.8.0-SingleUser.msi`, `Silk-2.8.0-MultiUser.msi` or `Silk.bundle.zip`, in the same release as Osmus and with
  the same version (see [Install](#install)). Its *Silk* panel, with the Silk button and an *Update* button, stays last
  on the *Osmus* tab (with Silk alone, Silk makes that tab), and Silk keeps itself up to date as Osmus does, with its
  own release files. When both update together, Revit starts again once, after both are installed.
- Osmus no longer carries Silk, and *About* no longer has *Enable beta features*. If you had beta features on, Osmus
  says once where Silk went, with a link to this release, unless Silk already runs.
- Everything Silk keeps stays where it was: sessions, the library, the activity log, its settings and its osmus.app
  sign-in. Its MCP server moved to Silk's own folder (`…\Silk.Revit\Silk.Bridge.exe`): an AI app set up with the old
  path shows in the pane's settings as set up for another copy, and *Connect* sets it up again
  ([Silk and AI apps](docs/silk-mcp.md)).
- Silk's Warden and Colored Tabs edits need Osmus in the same Revit; without it they say so. Its other tools, the Osmus
  tools among them, work without Osmus.
- One *Share analytics* switch still covers both add-ins (*About*, or the Silk pane's settings). Osmus's notice no
  longer mentions Silk; Silk tells its own users once. The [privacy policy](PRIVACY.md) now covers both add-ins.
- Each add-in has its own license agreement: Osmus the [Osmus agreement](LICENSE.txt), now without the Silk sections,
  and Silk the [Silk agreement](SILK-LICENSE.txt), which takes them over.

## 2.7.0

- **[Silk](#using-silk)** (beta) now runs in Revit 2025, 2026 and 2027 as well as 2024, with all of its tools, the
  pane and [AI apps (MCP)](docs/silk-mcp.md). Turn it on as before, in *About* > *Enable beta features*. It was tested
  on Revit 2025.5, 2026.5 and 2027.4. On the earlier updates of these years Silk works, but does not run Dynamo graphs
  (saved workflows and blocks among them), and says which Revit update runs them.
- In Revit 2027, a graph whose Python nodes use CPython3 does not run, as its Dynamo has PythonNet3 only: Silk says so
  before it runs anything.
- Workflows saved in one Revit version run in the others.

## 2.6.0

- **[Silk](#using-silk)** (beta, Revit 2024) renumbers anything in one request, in any order and format: doors
  clockwise from the entrance, rooms per level, sheets, details on a sheet, grids, window marks with their gaps closed.
  Numbers swap safely within the set, and a number held by another element is refused with ways to fix it.
- Arrange elements in patterns (a line, a grid, a circle or arc, along a path, filling a room) or move existing ones
  into place, line them up and space them evenly; doors and windows slide along their walls only.
- Randomize parameters, types, colors, offsets and turns, in exact shares or from a range, with neighbors kept apart if
  you like; the same seed gives the same result.
- Make and change schedules of any kind (key schedules, material takeoffs, sheet and view lists) with their fields,
  filters, sorting, grouping and totals, fill values through them, and place them on sheets, whole or split.
- Timers: run a saved workflow, Silk's own steps or a request later or on a schedule while Revit has the project open.
  Files are written on their own; a change to the model waits for your approval, with a balloon in Revit. The pane's
  new *Timers* tab lists them with their next and last runs.
- A graph's inputs work as in Dynamo Player: text, numbers, sliders, files and folders with *Browse…*, dropdowns of the
  model's levels, categories, types or views, and Revit's selection. Imported `.dyn` files keep their Player inputs,
  *Inputs…* turns a saved item's fixed values into inputs, and a graph that fails is no longer kept.
- Silk reads the building as an architect does and checks its walls (walls that stop short, overlap, face the wrong
  way, miss the slab, or crowd their doors and windows), each finding with its fix.
- Build walls, doors and windows, curtain walls, floors, ceilings and roofs (flat, shed, gable and hip) from a prompt,
  with your project's usual types, or trace them from a plan picture or PDF placed in a floor plan.
- The prompt box asks for your consent again, once: Silk now also sends your timers, the words of a timer that asks the
  prompt box, and the walls and openings it traces from a picture or PDF, as the
  [privacy policy](PRIVACY.md#silk) says.

## 2.5.0

- **[Silk](#using-silk)** (beta, Revit 2024) works with views. Ask for a side of the building ("the left elevation",
  "from the southwest", "from above") and it frames the building there in one step; elements far from the model, such
  as an import placed kilometers away, no longer spoil the framing, and Silk names them.
- Silk copies a view's state to other views, all of it or some parts (a 3D view's camera and section box, the crop, a
  plan's view range, Visibility/Graphics, filters, the display, the template). It makes and changes view templates, and
  where a template controls what you change, it changes a copy, so the template's other views stay as they are.
- Change Visibility/Graphics and how a view looks from a prompt: hide, color or halftone categories, add filters
  ("exterior walls"), set shadows, the sun, profile lines, a sky, sketchy lines or depth cueing, and color elements by a
  parameter's values in soft palettes. Silk checks the result (tints for areas, lines darker than their fills, the sun
  over a shoulder) and offers fixes.
- Make cameras from words, inside or out ("the lobby from its door", "a bird's-eye view from the northwest, 30°
  down", "an axonometric from the southeast"), at eye height with your project's lens, shape and template, and adjust
  them. Each comes with what could be better, such as a section box that hides the foundations.
- Ask Silk why something does not show in a view: it names the cause (hidden, a filter, the phase, the view range, the
  crop…) and offers the change that shows it.
- In the prompt box, a change Silk proposes now ends with its checks and suggestions, so you can ask for them once you
  approve.
- The prompt box asks for your consent again, once: Silk's tools now also send how views show the model (their
  visibility and graphics, filters, view templates and display), as the [privacy policy](PRIVACY.md#silk)
  says.

## 2.4.0

- **[Silk](#using-silk)** (beta, Revit 2024) annotates views as your project does. It reads how your project annotates
  (text sizes, dimension rows, tag and note types, where labels stand), then dimensions, tags, notes, keynotes and
  details plans, sections, elevations and details one item at a time: it places each, looks at it and fixes it, and
  proposes the whole drawing as one change you approve. Ask for a whole drawing too: `Prepare this plan for
  construction at 1:50.`
- Silk checks a view's annotation (labels that overlap, strings that cross, tags of nothing, text too small to print,
  notes whose words differ from what they point at) and fixes what it finds in one change. When you ask, it flags the
  walls a plan draws inside out, with a box and a note.
- Silk makes presentation drawings in a copy of the view, so the views you work in stay as they were: rooms named large
  and colored by a parameter with a legend, shadows, and trees, people and cars at their real size. It lays out a
  sheet's views and dresses the sheet with view titles, a scale bar and a north arrow.
- Drag the bar between Silk's activity and its viewer to give either one more room; the pane remembers where you leave
  it.
- The prompt box asks for your consent again, once: Silk's tools now also send the annotation in views, your project's
  keynotes and the layers of walls, floors and roofs, as the [privacy policy](PRIVACY.md#silk) says.

## 2.3.1

- **[Silk](#using-silk)** (beta, Revit 2024): the prompt box asks for your consent again, once. Your requests now go to
  AI model services in China and Singapore; the consent and the [privacy policy](PRIVACY.md#silk) give
  their countries, and osmus.app gives their names to anyone who asks.
- Silk's settings show how much of the month's usage your plan has used as a percentage.

## 2.3.0

- **[Analytics](#analytics)**: Osmus shares analytics with osmus.app to improve Osmus: the tools you use, errors, and
  what Silk adds to its activity log and sessions, with paths, project titles, names and keys replaced by codes. It is
  on by default, a balloon tells you once, and *About* and Silk's settings turn it off.
- **[Silk](#using-silk)** (beta, Revit 2024) runs on osmus.app: sign in in the pane with a Silk plan, and the prompt
  box uses your plan's model, with no key of your own. On the Max plan, Silk's settings connect it to Claude, Claude
  Code, Codex, Cursor or VS Code ([MCP](docs/silk-mcp.md)).
- *Apply changes without approval* applies Silk's changes as they come, each one undo step. The activity reads as a
  chat, the newest message at the bottom, and *Approve* stays in view in a narrow pane.
- Silk draws more (drafts, patterns, offsets, snaps, sketches turned into regions), moves, rotates, mirrors and copies
  what it drew, checks the model for geometry issues and hidden, unused or imported elements, and runs Osmus's tools as
  changes you approve, exports and sheet lists included.
- Tools: Re-center Rooms works on the selected rooms; Purge View Filters and Purge View Templates fixes; Create
  Worksets is one undo step; Create/Update Sheets reads a list Excel holds open; tools say what they skipped, and why.
- A new [privacy policy](PRIVACY.md), [license agreement](LICENSE.txt) and [third-party notices](THIRD-PARTY-NOTICES.txt).
  The prompt box asks for your consent again, once: it now names the AI services your plan uses.

## 2.2.0

- **[Installation](#install)**: Osmus says when it is installed twice for a Revit version, from the Autodesk
  Marketplace and with an Osmus installer: Revit loads both, so keep one. Installing Osmus for you only replaces a copy
  installed from the Autodesk Marketplace.
- **[Silk](#using-silk)** (beta, Revit 2024) draws in views: filled and masking regions and detail lines from
  rectangles, circles, rings, ellipses, polygons and paths, in plans, sections, elevations and drafting views, or in a
  new drafting view. The pane shows the shapes until you approve them, as one undo step.
- Silk's prompt box keeps your requests in sessions, for each project, so you can pick a conversation up again and ask
  follow-up questions. When you discard a change, or ask for another with *Revise…*, you can say why. The library can
  remove, retire and restore workflows and blocks. Requests cost about 15% fewer tokens, *Stop* also cancels the steps
  still waiting in Revit, and the sections Silk makes look to the left of their line, as the tool says.
- Silk's pane offers *Approve* again: in 2.1.1 and 2.1.2 it offered none, so the changes Silk prepared could not be
  applied.
- The prompt box asks for your consent again, once: it now lists everything a request can send, as the
  [privacy policy](PRIVACY.md) does.

## 2.1.2

- **[Colored Tabs](#windows)** colors the tabs again, the tabs of a model not saved yet (*Project1*) too, and gives a
  tab its color back whenever Revit creates it again.
- **[Warden](#monitoring)** is off by default. This update turns it off once for everyone: if you use it, turn it on
  again with its button, and Osmus keeps your choice.
- **[Silk](#silk)** (beta, Revit 2024): an answer with values for several items shows them as a table with a *Copy*
  button, for Excel or Word, and Silk offers to create a Revit schedule of them, which you approve like any change.
  Silk can orbit a 3D view to look at a model from all sides, and knows where each open model is kept. It keeps an
  activity log on your computer, which you can save as a zip to send with a problem report (see the
  [privacy policy](PRIVACY.md)).

## 2.1.1

- **[Sheet Scale Parameter](#sheet-composition)** copies each sheet's own *Scale* into the parameter you choose: a Text
  parameter receives it as Revit shows it, a Number or Integer parameter its number. The list shows whether each
  parameter is shared or a project parameter, with its type, and the message says which sheets were skipped and why.
- **[Colored Tabs](#windows)** keeps its colors when Revit creates its view tabs again (a document closes, tabs
  overflow, a view moves to another pane), and turning it off gives the tabs Revit's colors back.
- **[Exports Manager](#using-the-exports-manager)**: the first time, the window's settings are saved as a *Default*
  profile; *Auto-save profile on Export* is on by default; *Combine into a single file* no longer shows a warning.
- **[Warden](#monitoring)**: its button shows a blue exclamation while Warden is on.
- **[Silk](#silk)** (beta, Revit 2024) is an assistant for Revit: it reads the model, acts on what you see (selects,
  opens a view, zooms, isolates) and proposes changes (parameters, moving, copying, types, deleting; new levels, grids,
  sheets, views, tags, text, walls, floors, doors, windows and dimensions), which it dry-runs and shows before you
  approve them as one undo step. Its viewer shows what each step read as tables and charts, keeps the versions of a
  graph in one tab, and answers show paths and commands with a *Copy* button. In the library, *Run* and *Use in a
  request* work for workflows and blocks.

## 2.1.0

- **Beta features**: *About* has an *Enable beta features* switch, off by default. Beta features are tools that are
  still being tested; they start with Revit, so the switch takes effect the next time Revit starts.
- **[Silk](#silk)** (beta, Revit 2024): ask in plain words, in English or Arabic; Silk builds a Dynamo graph, shows
  what it would change, and changes nothing until you approve. It uses a language model service you choose, with your
  own API key, and asks for your consent before it sends anything (see the [privacy policy](PRIVACY.md)). Its library
  keeps the graphs you save and imports your Dynamo graphs.

## 2.0.3

- Every Osmus window shows the Osmus logo in its title bar. Like Revit's own dialogs, Osmus dialogs no longer appear in
  the Windows taskbar, where they showed Revit's logo.
- Excel files (*Sheets to Excel*, *Create/Update Sheets*, *Schedule to Excel*) are read and written with Microsoft's
  Open XML SDK, and Osmus ships only current Microsoft components: smaller, with fewer third-party files.
- *Sheets to Excel* and *Schedule to Excel* write a new file; *Create/Update Sheets* only offers .xlsx/.xlsm workbooks
  (older .xls files could never be read) and says so when a file cannot be read.

## 2.0.2

- When a tool meets an unexpected error, Osmus now says which tool could not finish and why, undoes what it had
  changed, and offers the log and a link to report the problem, instead of Revit's *External Tool Failure*.
- *Edit Text* has a new dialog with a preview. Leaving *Find* empty with a replacement no longer stops the tool: *Find*
  only narrows the texts to edit, an empty replacement deletes the text found, and *Update Text* stays disabled while
  nothing would change.
- *Create/Update Sheets* skips (and lists) the rows whose number or name contains a character Revit does not allow,
  instead of stopping the import; an empty name keeps the sheet's name.
- Buttons are only available where their tool works, as their tooltips say. The Exports Manager needs an open
  project or family, and *Colored Tabs* is only on the ribbon of Revit 2023 and 2024.
- Exports Manager: a *Save Location* without its drive is refused with an explanation.
- Esc while picking no longer shows an error; clearer tooltips and messages; *Create/Update Sheets* without the stray space.
- New [privacy policy](PRIVACY.md) in plain words.

## 2.0.1

- *Sheet Scale Parameter* and *Stair Path Pro* dialogs work like the Exports Manager: everything is selected when they
  open, the selection shortcuts and the number of selected items are shown under the list, the options sit on the
  left, and the action button says what it does (*Copy Scale*, *Create Paths*).
- Stair Path Pro shows the level, scale and discipline of each floor plan.

## 2.0.0

**New**
- Revit 2027 support. The all-users installer puts the Revit 2027 add-in in `C:\Program Files\Autodesk\Revit\Addins\2027`,
  where Revit 2027 now loads add-ins for all users.
- [Automatic updates](#updates): Osmus checks for a new version when Revit starts, downloads it in the background and
  installs it when Revit closes — or right away with the *Update ready* button. *About* has the update status,
  *Check now* and an *Update automatically* switch (on by default). A message at the next start confirms the update.

**Changes**
- F1 on a ribbon button opens the tool's section of this page.
- Warden, Colored Tabs and Light / Dark mode say what they turned on or off.

## 1.5.0

**Exports Manager**
- Export monitor: the *Export Complete* dialog is replaced by a window that follows the export file by file, with a
  progress ring and percentage, the start time, the elapsed and the estimated remaining time. You can cancel the run,
  see why a file failed and retry it (or all failed files), and open the export folder or the log from there.
- A file that is open in another program (for example the previous PDF in a viewer) was reported as exported although
  nothing was written; it is now reported as failed with the reason, and can be retried after closing it.
- Sheet or view names with characters Windows does not allow in file names no longer fail the PDF and DWG exports.
- Every export is logged to `%TEMP%\Osmus\Logs` (add-in and Revit versions, project, settings, one line per file with
  its duration or error).

## 1.4.0

**New**
- Osmus logo in the installer and the About dialog.
- About dialog with the add-in version, the Revit version and links to this page, releases, documentation, license, issues and contact.
- *Sheet Scale Parameter* (Sheet Composition): copies each selected sheet's Scale into a text parameter bound to sheets.
- Exports Manager: separate file name rules for sheets and views (defaults `<Sheet Number> - <Sheet Name>` and
  `<View Name>`), everything selected by default with keyboard/mouse hints, parameters added by double-click in the
  *Custom File Name* dialog.
- Colored Tabs is a one-click toggle; Colored Tabs, Warden and the last export profile are remembered between sessions.

**Fixes**
- Exports Manager: the *Export PDF* switch was not saved in the profile and came back on after a restart. Profiles now
  also remember the list shown (Sheets List / Sheets / Views) and the selected sheet list.
- Exports Manager: saving naming rules in Revit 2024 failed with *"Enum underlying type and the object must be same type"* and left the template empty.
- Faster rule editing (file names are no longer regenerated on every keystroke); separators are saved; DWF options fixed.

**Installer**
- New MSI installers (single-user and all-users) that follow the Autodesk add-in folder conventions, with one
  feature per Revit version (2023–2026), plus the `Osmus.bundle.zip` Autodesk bundle. Existing *Osmus Kit for
  Revit 2024* installations are upgraded in place.

## 25.05.01
- Support for Revit 2023, 2025 and 2026 alongside 2024.

## 25.04.01
- First public release of Osmus.

# Contributors

| Release | Contributors |
|---|---|
| 2.10.1 | Sumer Alhussein |
| 2.10.0 | Sumer Alhussein |
| 2.9.11 | Sumer Alhussein |
| 2.9.10 | Sumer Alhussein |
| 2.9.9 | Sumer Alhussein |
| 2.9.8 | Sumer Alhussein |
| 2.9.7 | Sumer Alhussein |
| 2.9.6 | Sumer Alhussein |
| 2.9.5 | Sumer Alhussein, Ghanem Ghanem |
| 2.9.4 | Sumer Alhussein |
| 2.9.3 | Sumer Alhussein |
| 2.9.2 | Sumer Alhussein |
| 2.9.1 | Sumer Alhussein |
| 2.9.0 | Sumer Alhussein |
| 2.8.0 | Sumer Alhussein |
| 2.7.0 | Sumer Alhussein |
| 2.6.0 | Sumer Alhussein |
| 2.5.0 | Sumer Alhussein |
| 2.4.0 | Sumer Alhussein |
| 2.3.1 | Sumer Alhussein |
| 2.3.0 | Sumer Alhussein |
| 2.2.0 | Sumer Alhussein |
| 2.1.2 | Sumer Alhussein |
| 2.1.1 | Sumer Alhussein |
| 2.1.0 | Sumer Alhussein |
| 2.0.3 | Sumer Alhussein |
| 2.0.2 | Sumer Alhussein |
| 2.0.1 | Sumer Alhussein |
| 2.0.0 | Sumer Alhussein |
| 1.5.0 | Sumer Alhussein |
| 1.4.0 | Sumer Alhussein |
| 25.05.01 | Sumer Alhussein |
| 25.04.01 | Sumer Alhussein, Ghanem Ghanem, Mahmoud Al-Bzour |

Osmus started from the [geeWiz](https://github.com/aussieBIMguru/geeWiz) add-in template by Gavin Crump (MIT).

# License and support

Osmus is provided under its [end user license agreement](LICENSE.txt), and Silk under
[its own](SILK-LICENSE.txt); the [third-party notices](THIRD-PARTY-NOTICES.txt) list the open-source components they
include. Osmus shares [analytics](#analytics) with osmus.app to improve Osmus, which you can turn off; Silk sends your
requests through osmus.app to your plan's AI service, once you agree: see the [privacy policy](PRIVACY.md). Silk's plans are sold under the [osmus.app terms](https://osmus.app/terms). Osmus and
Silk are independent add-ins and are not affiliated with or endorsed by Autodesk, Inc.

Questions, bugs and ideas: [open an issue](https://github.com/sumer-alhussein/Osmus-download/issues) or write to
**support@osmus.app**.
