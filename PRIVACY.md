# Osmus Privacy Policy

*Last updated: December 29, 2026 (for the comments of a marked-up PDF you attach in Silk)*

Osmus and Silk are add-ins for Autodesk® Revit® developed by Sumer Alhussein ("we", "us"); Silk installs on its own,
beside Osmus or without it. This policy explains what information they handle, where it goes and why; where it says
Osmus, it means Silk too unless it says otherwise. osmus.app, where you sign in to use Silk, has its own
[privacy policy](https://osmus.app/privacy) for your account, your plan and what osmus.app keeps.

## In short

- Osmus shares analytics with osmus.app to improve Osmus: which tools you use, errors, and Silk's activity log and
  sessions. File paths, project titles, user names, email addresses and keys are replaced by codes first, and pictures
  are never sent. Sharing is on by default, Osmus tells you before anything is sent, and you can turn it off at any
  time (see [Analytics](#analytics)).
- Silk sends your requests and what it reads of your model to osmus.app and your plan's AI service, only after you
  agree to it (see [Silk](#silk)).
- Everything else Osmus keeps stays on your computer.
- We do not sell your data, show ads, track you on other sites, or use your data to train AI models.

## Analytics

Osmus shares analytics with osmus.app, our service, to improve Osmus. Sharing is on by default. Nothing is sent before
Osmus has told you: the first time Revit starts with Osmus 2.3.0 or later, a balloon says that Osmus shares analytics,
links to this section and says where to turn it off. Osmus then sends what it records from then on, every 15 minutes
or so while Revit runs.

**What is shared**

- The Osmus tools you run, how long each took and how it ended (done, cancelled or failed).
- Errors in Osmus: their type, message and stack trace.
- That Revit started with Osmus or Silk, and whether Silk runs beside Osmus.
- The versions of Osmus, Revit, Windows and .NET, the language of Revit and of Windows, and a random ID Osmus made for
  this installation, which names no one.
- Once you use Silk, what is added to its activity log and to the sessions of its prompt box: your requests, Silk's
  answers and steps (the tools called, what they read of your model, such as element IDs, names, types and parameter
  values, and what they changed or why they failed), the changes it proposed and what you decided, and your ratings with
  their reasons and notes. The log also holds what AI apps do with Silk's tools (MCP): the app's name and version, the
  tools it calls, what it sends to them, and the start of Silk's answers.

**What is taken out first**

Before anything leaves your computer, Osmus replaces file paths and folders (keeping only the kind of file, such as
.rvt), project titles, your Windows and Revit user names, the computer's name, the Revit user names of the people who
own elements in a workshared model, and email addresses with codes, and takes out anything that looks like a key or a
token. The codes are made with a key that never leaves your computer, so they cannot be turned back into the names:
they only tell one project or file from another. Pictures and API keys are never sent, and osmus.app looks for keys
again when it receives the data. What your model holds can still be in Silk's logs: the names and values Silk read, and
the text of your requests. Of requests about a marked-up PDF, and of what follows them in the same session, only numbers
are shared: which tools ran, when, how long they took and how they ended, none of the words.

**Why**: to find and fix errors, to learn which tools are used and how well Silk answers, and to make Osmus better. We
use the analytics only for that: we never use them to train AI models, never give them to AI services to train theirs,
never sell them and never use them for ads. Only we see them.

**Legal basis**: our legitimate interest in improving Osmus (Article 6(1)(f) of the GDPR), with an easy way to object:
turning sharing off.

**Whose they are**: they are linked to the random ID of the installation (*About* shows it), which names no one. When
the installation sends them while Silk is signed in to osmus.app, that installation and everything it sent are linked
to your osmus.app account, and they stay linked after you sign out.

**Turning it off**: turn off *Share analytics* in Osmus's *About* dialog or in Silk's settings. Osmus stops sharing at
once and drops what was waiting to be sent; when you turn it on again, only what happens from then on is sent. A
company can turn it off for its users with a policy: `ShareAnalytics` set to `0` (a DWORD) under
`HKEY_LOCAL_MACHINE\SOFTWARE\Policies\Osmus` or `HKEY_CURRENT_USER\SOFTWARE\Policies\Osmus`, or the environment
variable `OSMUS_ANALYTICS=0`.

**Deleting it**: *Delete uploaded data* in *About* or in Silk's settings deletes on osmus.app everything this
installation sent. Deleting your osmus.app account deletes the analytics linked to it. Otherwise osmus.app deletes
analytics 12 months after they were sent.

**Where**: osmus.app's servers in the European Union (the Netherlands), reached through Cloudflare's network.

## Data that stays on your computer

Osmus saves these files on your computer:

- **Settings**: `%AppData%\Osmus\settings.osmus` (automatic updates, analytics, Warden, Colored Tabs, the last export
  profile), which Osmus and Silk share.
- **Export profiles** you save in the Exports Manager: `Documents\OsmusExportProfiles`.
- **Logs** of exports, updates and errors: `%TEMP%\Osmus\Logs`, deleted after 30 days. They can contain file paths,
  project names and your Revit user name. They are not part of the analytics and never leave your computer unless you
  choose to attach them to a support request.
- **Analytics**: what waits to be sent (4 MB at most), where Silk's files were sent up to, the installation's ID and
  the key the codes are made with, in `%LocalAppData%\Osmus` and `%LocalAppData%\Osmus\analytics`.
- **Updates**: downloaded installers in `%TEMP%\OsmusUpdate`, and the updater with its last result in
  `%LocalAppData%\Osmus`.
- **Silk**, once you use it: its settings and the graphs you save in `%AppData%\Osmus\Silk` (your sign-in to osmus.app
  and Silk's license are kept there, encrypted for your Windows user), the graphs it previews, the records of its
  runs, its activity log (see [Silk](#silk) below), the sessions of its prompt box (in
  `%LocalAppData%\Osmus\Silk\conversations`: each request with its steps and answer, the changes it proposed, what you
  decided and your ratings, kept 90 days or the newest 200 of a project; *Keep sessions on this computer* turns them
  off and *Clear sessions…* deletes them, in the pane's settings), its timers (their names, what they run and when,
  with their last runs, in `timers.json`, kept until you remove them in the pane's *Timers* tab) and its pane's browser
  data in `%LocalAppData%\Osmus\Silk`, and the graphs you open in Dynamo in `Documents\Silk`. Of a marked-up PDF you
  attach, Silk keeps no copy: a session keeps the file's name, and sessions and the activity log keep what Silk read of
  its comments, without the reviewers' names.

Uninstalling Osmus removes the add-in; you can delete these folders by hand.

## Internet connections

- **Updates**: when *Update automatically* is on (the default), Osmus checks for a new version when Revit starts, and
  when you click *Check now* in *About*. It asks GitHub for the latest release of Osmus (`api.github.com` and
  `github.com`) and, when there is a newer version, downloads it from GitHub and checks it against the published
  checksum. These requests contain the Osmus version and nothing about you or your projects. Like any web request,
  they show your IP address to GitHub, which handles it under the
  [GitHub Privacy Statement](https://docs.github.com/site-policy/privacy-policies/github-general-privacy-statement).
  You can turn automatic updates off in *About*.
- **Analytics**: while sharing is on, Osmus sends what [Analytics](#analytics) lists to `api.osmus.app`.
- **Silk**: signing in, Silk's license, your plan's requests to its AI service and Silk's counts go to `osmus.app` and
  `api.osmus.app` (see below).
- **Links**: the links in Osmus (documentation, releases, issues, email) open in your browser or email program only
  when you click them.

Like any web request, the requests to osmus.app show your IP address to osmus.app and Cloudflare. If you downloaded
Osmus from the Autodesk App Store, Autodesk handles that download under its own privacy statement.

## Silk

Silk is an add-in of its own for Revit 2024 to 2027 that you install when you want it, and works once you sign in to
osmus.app in its pane; osmus.app/pricing says what an account includes. Signing in opens osmus.app's page in your
browser, where you sign in with your email; this computer then keeps its sign-in and a license from osmus.app, encrypted
for your Windows user, and Silk renews them with osmus.app while Revit runs. osmus.app's
[privacy policy](https://osmus.app/privacy) says what osmus.app keeps of your account, your plan and this computer.

The prompt box sends nothing until you agree, in the pane's settings, to send what is listed below. While your plan's
model works on your requests, Silk sends it to osmus.app, which passes it to the AI model service that answers for your
plan and does not keep it. We choose these services and may change which one answers which plan, so this policy says
where they are rather than who they are: the ones osmus.app uses are in Singapore. Write to support@osmus.app for their
names; we give them to anyone who asks. Before we add a service in another country, we update this policy and the prompt
box asks for your consent again.

What Silk sends:

- your requests, the session's last six requests and answers (also when you reopen a session), a short account of
  what happened since (the changes you applied, discarded or undid), and the reasons you give when you discard or
  revise a change;
- where you are in Revit: the names of the open models and families and where they are kept (file paths, a central
  model's path, a cloud model's address), the active view, the selection, the units, Revit's version and language, and
  the versions of Dynamo and Osmus, with Osmus's status;
- a summary of the open model: its name, its levels and their elevations, how many elements of each category it has,
  the names of its family types and parameters, and the titles, descriptions and default inputs of the graphs and
  blocks saved in your Silk library;
- what Silk's tools read: the names and IDs of elements, views, sheets and schedules; parameter values, Project
  Information included (such as the client's name and the project's address); schedule cells, revisions, warnings and
  the names of recent changes; grids, phases, design options, worksets and links; the annotation in views (the words of
  notes, and what tags, dimensions and spot levels show), the project's keynotes (their keys and texts, from its
  keynote file), the layers of walls, floors and roofs with their materials and thicknesses, and how views show the
  model (their visibility and graphics, filters and their rules, view templates, display and lighting, view ranges and
  far clips); and your timers: their names, what they run (a workflow, Silk's steps or your words) and when;
- where things are: the points, lines, bounding boxes and sizes of elements, views' crops and section boxes, what is on
  screen and where a 3D view's camera is, where links are placed, the shapes and coordinates Silk draws, and the walls
  and openings it traces from a picture or PDF placed in a plan;
- the comments of a marked-up PDF you attach: their words, kinds, colors, dates, statuses and replies as the reviewers
  wrote them, the drawing's words at and beside them, and which sheet, view and elements each points at, with what
  changed there since the PDF. The reviewers' names go as codes (Reviewer 1), but a name written in a comment or on the
  drawing goes as it is. The PDF, its file name and pictures of its pages stay on your computer;
- in a workshared model, the Revit user names of the people who own elements and worksets (a local copy's name often
  holds yours);
- what the changes and graphs it previews would do, which can include what a graph reads from a file, and the files
  you name in a request;
- the words of a timer you set to ask the prompt box: each run sends them as a request of its own, in a session of its
  own, at the time you set, with what the items above list for a request; it counts against your plan as any request
  does. Timers that run Silk's own steps or saved workflows send nothing to the AI model service.

Pictures of Revit's views, and pictures you attach, go only when your plan's model can see images and you turn on the
picture switch in the settings. osmus.app keeps the figures of each model call (the model, its tokens, cost and time)
against your account, not what was asked or answered. Silk also sends osmus.app counts of what it did (tool calls,
previews, approvals, discards, failures) with the Silk, Revit and plan versions, never their content.

The model answers in words, or with changes, which Silk shows you before anything in the model changes. When you turn
on *Apply changes without approval* under the prompt box, Silk applies each change as soon as its dry run succeeds, as
one step that Revit's *Undo* takes back; files to write and graphs that act outside the model still wait for you.

Each AI model service handles what it receives under its terms with osmus.app. Sending a request to them transfers it
outside the European Union, to a country the European Commission has not found to protect personal data as the European
Union does, so Silk sends it only with your consent. You can withdraw your consent or sign out of osmus.app in the
pane's settings at any time, or uninstall Silk.

Where your osmus.app account includes it, and for Osmus testers, Silk also lets AI apps on the same computer use it
(through the Model Context Protocol), over a connection that only your Windows user can open. Silk's settings can
connect it to these apps for you: *Connect* adds Silk to the app's configuration file and keeps a copy of the file as it
was. Silk's tools answer these apps as they answer the prompt box's model, including the reasons you give when you
discard or revise a change; the apps and their services handle it under their own terms. Silk does not see your
conversation with these apps, only what they pass on when they call one of its tools, which can include your request in
your own words. osmus.app receives the counts of the changes they propose and of what became of them, as above. While
you share analytics, it also receives what Silk's activity log keeps of their work, as [Analytics](#analytics) says: the
app's name and version, the tools it calls and what it sends to them, the start of each answer (up to 1,500 characters)
or the error, the changes it proposed and what you decided, and your ratings.

Silk keeps a log of its activity on your computer, in `%LocalAppData%\Osmus\Silk\logs`, to find and fix problems: your
requests and Silk's steps (the tools called, what they read, in part, and what they changed or why they failed), the
changes it proposed and whether you applied them, your ratings of its answers with their reasons and notes, and which
versions of Osmus, Revit, Windows and .NET they ran on, with a random ID of the installation. It holds no API key and
writes your user folder as `%USERPROFILE%`. While you share analytics, what is added to it goes to osmus.app as
[Analytics](#analytics) says. You can also save it as a zip in the pane's settings and send it to us when you report a
problem; we then use it only to answer you and improve Osmus. You can turn it off or clear it in the pane's settings at
any time (*Clear…* also removes the records of Silk's runs and the graphs it compiled for previews, except those a
running Revit may still need, such as the graphs of the previews in its pane; never your sessions or your library); it
keeps 180 days at most.

Silk also keeps the sessions of its prompt box on your computer, in `%LocalAppData%\Osmus\Silk\conversations`, so that
you can come back to them: each request with its steps and answer, the changes it proposed, what you decided, and your
ratings, never pictures or a key. When you continue a session, only its last six requests and answers, the short
account of what happened since and the reasons you give when you discard or revise a change go to the model, with your
next request. While you share analytics, what is added to your sessions goes to osmus.app as
[Analytics](#analytics) says. Silk keeps a session 90 days after it last changed, or the newest 200 of a project, and
always the ones you pin. You can turn sessions off (*Keep sessions on this computer*) or delete them all (*Clear
sessions…*) in the pane's settings at any time.

## Who receives data

| Who | What | Where |
| --- | --- | --- |
| osmus.app (us), on Railway's servers | Analytics, and Silk's sign-in, license, requests and counts | The European Union (the Netherlands) |
| Cloudflare | Delivers and protects osmus.app's traffic | Cloudflare's network, near you |
| AI model services | Silk's requests, for your plan | Singapore (their names on request) |
| GitHub | Update checks and downloads | Under the GitHub Privacy Statement |

## How long we keep it

- Analytics on osmus.app: 12 months after they were sent, or until you delete them.
- Silk's requests: osmus.app does not keep them, only the figures of each model call, while your account exists (see
  osmus.app's privacy policy). The AI services keep them as their terms with osmus.app say.
- On your computer: Osmus's logs 30 days, Silk's activity log 180 days at most, Silk's sessions 90 days or the newest
  200 of a project, Silk's timers until you remove them, and analytics until they are sent.

## Your rights

You can ask us to see the data we hold about you, to correct it, to delete it, to give it to you in a file you can
take elsewhere, or to stop using it; and you can object to the analytics at any time by turning them off. For
analytics sent without an osmus.app account, give us the installation ID that *About* shows, or delete them yourself
with *Delete uploaded data*. Write to [support@osmus.app](mailto:support@osmus.app). You can also complain to the data
protection authority where you live.

## Support requests

When you email us or open an issue on GitHub, we receive what you send (for example your email address, your message
and any log or file you attach) and use it only to answer you and improve Osmus. We do not share it or sell it.

## Children

Osmus is a professional tool for building design and is not directed at children under 16.

## Changes

We may update this policy. The date at the top shows the current version, and important changes are mentioned in the
release notes; Osmus tells you again before it shares more than this policy says.

## Contact

Sumer Alhussein, [support@osmus.app](mailto:support@osmus.app)
