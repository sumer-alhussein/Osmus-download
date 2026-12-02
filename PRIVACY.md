# Osmus Privacy Policy

*Last updated: December 2, 2026*

Osmus is an add-in for Autodesk® Revit® developed by Sumer Alhussein ("we", "us"). This policy explains what
information Osmus handles and where it goes.

## What we collect

Nothing. Osmus does not collect, store or send any personal information, project data or usage statistics to us.
There are no accounts, no analytics, no tracking and no advertising. Osmus sends nothing about you or your projects
to anyone else either, unless you ask it to: Silk, a beta feature that is off until you turn it on, sends your
requests to the language model service you choose (see [Silk](#silk-beta-feature) below).

## Data that stays on your computer

Osmus saves these files on your computer only:

- **Settings**: `%AppData%\Osmus\settings.osmus` (automatic updates, beta features, Warden, Colored Tabs, the last
  export profile).
- **Export profiles** you save in the Exports Manager: `Documents\OsmusExportProfiles`.
- **Logs** of exports, updates and errors: `%TEMP%\Osmus\Logs`, deleted after 30 days. They can contain file paths,
  project names and your Revit user name. They never leave your computer unless you choose to attach them to a
  support request.
- **Updates**: downloaded installers in `%TEMP%\OsmusUpdate`, and the updater with its last result in
  `%LocalAppData%\Osmus`.
- **Silk**, once you use it: its settings and the graphs you save in `%AppData%\Osmus\Silk` (the API key you enter is
  kept there, encrypted for your Windows user), the graphs it previews, the records of its runs, its activity log (see
  [Silk](#silk-beta-feature) below), the sessions of its prompt box (in `%LocalAppData%\Osmus\Silk\conversations`: each
  request with its steps and answer, the changes it proposed, what you decided and your ratings, kept 90 days or the
  newest 200 of a project; *Keep sessions on this computer* turns them off and *Clear sessions…* deletes them, in the
  pane's settings) and its pane's browser data in `%LocalAppData%\Osmus\Silk`, and the graphs you open in Dynamo in
  `Documents\Silk`.

Uninstalling Osmus removes the add-in; you can delete these folders by hand.

## Internet connections

When **Update automatically** is on (the default), Osmus checks for a new version when Revit starts, and when you
click **Check now** in *About*. It asks GitHub for the latest release of Osmus (`api.github.com` and `github.com`)
and, when there is a newer version, downloads it from GitHub and checks it against the published checksum. These
requests contain the Osmus version and nothing about you or your projects. Like any web request, they show your IP
address to GitHub, which handles it under the
[GitHub Privacy Statement](https://docs.github.com/site-policy/privacy-policies/github-general-privacy-statement).
You can turn automatic updates off in *About*.

Silk's prompt box connects to the service you set in its settings, only when you send it a request (see below).

The links in Osmus (documentation, releases, issues, email) open in your browser or email program only when you
click them.

If you downloaded Osmus from the Autodesk App Store, Autodesk handles that download under its own privacy statement.

## Silk (beta feature)

Silk is off until you turn on *Enable beta features* in *About* (Revit 2024). Its prompt box sends nothing until you
enter a language model service, with your own API key, in the pane's settings, and agree to send it what is listed
below.

While the service works on your requests, Silk sends it:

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
  the names of recent changes; grids, phases, design options, worksets and links;
- where things are: the points, lines, bounding boxes and sizes of elements, views' crops and section boxes, what is on
  screen and where a 3D view's camera is, where links are placed, and the shapes and coordinates Silk draws;
- in a workshared model, the Revit user names of the people who own elements and worksets (a local copy's name often
  holds yours);
- what the changes and graphs it previews would do, which can include what a graph reads from a file, and the files
  you name in a request.

Pictures of Revit's views, and pictures you attach, go to the service only if you say in the settings that its model
can see images and agree to send them. Your ratings and Silk's activity log stay on your computer, and so do your
sessions: only what the first item above lists goes to the service, with your next request. The service answers in
words, or with changes, which Silk shows you before anything in the model changes.

The service is the one you chose, under your own account with it: it handles what you send under its own terms and
privacy policy, and we receive none of it. You can withdraw your consent or forget the key in the pane's settings at
any time, or turn beta features off.

For Osmus testers only, Silk also lets AI apps on the same computer use it (through the Model Context Protocol), over
a connection that only your Windows user can open; it is not available to other accounts. Silk's tools answer these
apps as they answer the prompt box's service, including the reasons you give when you discard or revise a change; the
apps and their services handle it under their own terms.

Silk keeps a log of its activity on your computer, in `%LocalAppData%\Osmus\Silk\logs`, to find and fix problems: your
requests and Silk's steps (the tools called, what they read, in part, and what they changed or why they failed), the
changes it proposed and whether you applied them, your ratings of its answers with their reasons and notes, and which
versions of Osmus, Revit, Windows and .NET they ran on, with a random ID of the installation. It holds no API key and
writes your user folder as `%USERPROFILE%`. It never leaves your computer by itself: you can save it as a zip in the
pane's settings and send it to us when you report a problem, and we then use it only to answer you and improve Osmus.
You can turn it off or clear it in the pane's settings at any time (*Clear…* also removes the records of Silk's runs
and the graphs it compiled for previews, except those a running Revit may still need, such as the graphs of the
previews in its pane; never your sessions or your library); it keeps 180 days at most.

Silk also keeps the sessions of its prompt box on your computer, in `%LocalAppData%\Osmus\Silk\conversations`, so that
you can come back to them: each request with its steps and answer, the changes it proposed, what you decided, and your
ratings, never pictures or your API key. The session files stay on your computer. When you continue a session, only
its last six requests and answers, the short account of what happened since and the reasons you give when you discard
or revise a change go to the service, with your next request. Silk keeps a session 90 days after it last changed, or
the newest 200 of a project, and always the ones you pin. You can turn sessions off (*Keep sessions on this
computer*) or delete them all (*Clear sessions…*) in the pane's settings at any time.

## Support requests

When you email us or open an issue on GitHub, we receive what you send (for example your email address, your message
and any log or file you attach) and use it only to answer you. We do not share it or sell it.

## Children

Osmus is a professional tool for building design and is not directed at children.

## Changes

We may update this policy. The date at the top shows the current version, and important changes are mentioned in the
release notes.

## Contact

Sumer Alhussein, sumer.alhussein@gmail.com
