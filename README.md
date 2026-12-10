# Xattendo · Death Note edition

A fork of **[Xattendo](https://github.com/mohamednasih/attendo)** by
**[Mohamed Nasih (@mohamednasih)](https://github.com/mohamednasih)**, restyled with a
Death Note look and a 3D layout. It is a local dashboard for 1337 students to check their Attendo
attendance, estimated logged time, and screen-lock history.

> [!IMPORTANT]
> **All of the app itself is the original author's work**: the attendance and lock tracking, the
> Intra and Attendo clients, the clusters map, the server and the installer. This fork only changes
> how it looks and where `make` opens it. If you want the real thing, use the original:
> **<https://github.com/mohamednasih/attendo>** (hosted dashboard:
> [xattendo.mnasih.me](https://xattendo.mnasih.me/)). Please star that repository.

> [!NOTE]
> **Vibe-coded.** I (@bilalbaha04) did not write this app and did not hand-code this fork. The
> restyle was vibe-coded: I described the look I wanted and an AI assistant ([Claude](https://claude.ai))
> wrote the changes, which I then ran and tested. The app itself, with all its logic, is
> [Mohamed Nasih](https://github.com/mohamednasih)'s work.

> [!WARNING]
> For 1337 Rabat cluster workstations. This is an unofficial student project, not affiliated with
> 1337, 42 or Attendo.

## What this fork changes

| File | Change |
| --- | --- |
| `web/style.css` | New palette for both themes (black cover and aged page, blood-red accents), Gothic type, squared edges, and the 3D layout described below |
| `web/index.html` | Same markup and ids. Adds a small inline script that tilts cards toward the pointer |
| `server_control.py` | `open_dashboard()` opens `http://localhost:<port>/`, which serves **this checkout's** `web/`, instead of the hosted site |
| `test_install.py` | Two assertions updated to match that URL |

Nothing else is modified: `app.js`, the Python services and the other tests are the original files.

**The look**

- Dark theme is the black cover, light theme is an aged page. The sun/moon button switches between them.
- Left rail with the Xattendo name on a book cover, and ribbon bookmarks for Overview, Details, Week and Clusters.
- Extruded cards, isometric bars in the charts, a dial-style period gauge, a perspective floor, and
  a page-flip when you change tabs. Cards tilt with the pointer; this is skipped on touch screens and
  when the system asks for reduced motion.
- Screens narrower than 861 px keep the original stacked layout, only recolored.
- Fonts (Cinzel, IM Fell English, UnifrakturCook) load from Google Fonts. Without a connection the
  page falls back to a plain serif.

## Get started

On Linux, with Python 3.10+ and Make installed:

```bash
git clone https://github.com/bilalbaha04/attendo.git
cd attendo
make install
```

The website opens automatically and checks your sessions for
[Attendo](https://attendo.1337.ma/students/login) and [42 Intra](https://profile.intra.42.fr/).
The **Account sign-in** panel shows a status for each service. Follow any **Sign in**
link in Firefox, Chrome, or Brave, then return to Xattendo. It checks automatically,
or you can click **Refresh status**. Once both accounts are signed in, the dashboard
opens.

> [!NOTE]
> **We recommend Firefox.** If you use Chrome, it may take about 30 seconds for
> your sign-in to appear in Xattendo.

You can also start the server with `ATTENDO_TOKEN` set for Attendo.

The app starts automatically when you log in. Keep the project folder where you installed it.

> [!NOTE]
> `make` also runs `git pull --ff-only`, so it updates from whichever remote your clone uses. In this
> fork that is your own repository, not the original one.

## Use the app

Run this from any terminal to open the dashboard:

```bash
logged-time
```

To display your stats in the terminal instead:

```bash
logged-time stats
```

For a previous day, use `logged-time stats --date 2026-11-14`.

- Click the sun or moon beside **Settings** to switch between light and dark. Your choice is saved for this browser.
- **Settings** lets you choose the startup page (Overview, Details, or Clusters) and day (Today or Yesterday) for this browser, or toggle **Open browser at login** for this workstation. The server always starts in the background when you sign in.
- **Overview** shows net attendance and total observed locked time for the selected day. **Today** also shows progress for the current Attendo period. **Yesterday** shows the attendance Attendo recorded for that day. Select an hour in the chart to see how many minutes the screen was locked. On **Today**, select **Edit** under **Net attendance** to set a personal goal in hours and minutes. The goal is saved for that date and account in this browser. To restore today’s recommendation, open **Edit** and select **Use recommended goal**.
- **Details** shows total log time from 42 Intra, total observed locked time, net attendance, and Attendo’s recorded attendance for Today or Yesterday. The lock history graph shows minutes locked each hour. Expand **Lock and unlock times** for individual records.
- **Week** shows total logged time and observed screen-lock time for the current or previous period. Each daily bar shows its duration. When some days are missing, the period total shows how many days contributed. Expand an attendance period and a day to inspect earlier records.
- **Clusters** uses the floor plans published by 42 Intra. Press the number key shown beside a cluster name to switch to it. Hover over a portrait or focus it with the keyboard to see the student’s name, 42 cursus level, and current projects. Click the portrait or its fallback initials to open the student’s Intra profile in a new tab. Outlined seats have no reported session. The map updates when you open the tab.

Refresh using **Refresh data**, your browser's reload button, or `logged-time`.
The page does not refresh on a timer.

Logged time for today and yesterday is an estimate that subtracts observed locks from the 42 Intra
location total. Lock history starts when the app is running; earlier locks may be
missing.

**Missing lock history?** Log in again at each workstation you previously used
and let the app run there to collect any lock records still available on that
station. Records that are no longer available cannot be recovered.

## Lock-history storage

Workstations share the SQLite database at
`~/.local/state/logged-time/history/locks.sqlite3`. Stop older JSON-writing
collectors before deploying the update. The `make` update and desktop-login
updates both import existing JSON history, verify the database, and remove the
original JSON files after the import commits. Updated collectors write directly
to SQLite.

If an import fails verification, the originals stay in place and the app
reports the error. To rerun the migration and cleanup immediately, use
`make migrate-history`. To import without removing files during that command,
run `python3 shared_history.py migrate` instead.
The older archive at `~/.local/state/logged-time/locks.sqlite3` is read separately.

## Update or uninstall

From the project folder, update and reopen the app:

```bash
make
```

To stop the app and remove its command and login startup:

```bash
make uninstall
```

Your saved lock history is kept.

## Credits and notes

- **Original project: [mohamednasih/attendo](https://github.com/mohamednasih/attendo)** by
  [Mohamed Nasih](https://github.com/mohamednasih). Design, code and documentation of the app are his;
  the usage and storage sections of this README are adapted from his README.
- **License:** the original repository does not include a license file, so this fork is shared for
  personal and educational use with full credit, and no license is claimed over the original code.
  If the original author asks for changes or removal, they should be honored.
- **Analytics:** `web/index.html` still contains the original author's Google Analytics tag
  (`G-P9ZM00DW08`), so visits to a page served from it are counted for his property. Remove that
  `<script>` block if you do not want that.
- **Theme:** inspired by the look of *Death Note*. This is a fan-style homage; no artwork or logos from
  the series are used, and the project is not affiliated with its creators or publishers.
- **Fonts:** [Cinzel](https://fonts.google.com/specimen/Cinzel),
  [IM Fell English](https://fonts.google.com/specimen/IM+Fell+English) and
  [UnifrakturCook](https://fonts.google.com/specimen/UnifrakturCook), via Google Fonts (SIL Open Font License).
- **How this fork was made:** vibe-coded with [Claude](https://claude.ai) from my prompts. The styling and the launcher
  change are AI-written and only lightly reviewed, so expect rough edges and report issues here.
