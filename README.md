# PIXELFLOW

![PIXELFLOW](banner.png)

**beta2.5-2**

Take notes and see how they connect. Pixelflow turns your Markdown notes into
an interactive map. Your files stay on your computer.

**Try it in a minute:** Open Pixelflow and choose **Try Demo**. In **Trip Plan**,
click **Packing List** and watch its square light up. Then click **Edit Source**
to add an item. Changes stay in the **Demo vault**. When you're ready to use
your own notes, click **Create My Vault** or **Open My Vault** above the map.

**Practice with numbers:** Choose **Try Data Demo** on the launcher or above
the basic demo's map. Practice a formula and a rounded **LINK**, then **SEND**
to an existing value and **RECV** into a new value. The two demos keep separate
notes and progress.

## Quick start

PIXELFLOW is plain markdown notes that come alive as a graph. Everything is
local: notes are `.md` files in a vault folder, with no server and no hidden
database.

- **Create a vault**: run `pixelflow` → `NEW VAULT...` → pick a full sample
  (*full sample*: coding, second brain, planning, story, finance) or a short
  skeleton. Every note stays a plain markdown file.
- **Link notes**: write `[[Note Name]]`; add a relation label with
  `- calls:: [[Endpoint]]`. Lines on the canvas only appear for real links.
- **Live data**: inside a note, write a ` ```data ` block containing
  `key = value`. Numbers can be calculated (`total = a + b`,
  `sum_keys("in_")`, `round(x, 1)`).
- **Tasks**: `task_1`, `status_1`, `due_1` in a data block; the TASKS panel in
  the editor summarizes them. **Transactions**: `in_1 = 50000` /
  `out_1 = 20000` plus `date_`, `cat_`, `memo_` — totals in/out are
  calculated automatically.
- **Shortcuts**: press `?` or `F1` inside the app for the full list
  (`Ctrl+K` search commands/notes, `C` chain, `F` focus, `D` data feed,
  `Space` pause, `Ctrl+,` settings).
- **Task reminders**: open tasks whose `due_` is today or past appear in the
  sidebar strip (`! N overdue · TASKS`) and as a toast when the app opens;
  click the strip to open the note.
- **Diagnose**: run `pixelflow doctor` (or `RUN DOCTOR` in
  SETTINGS → BACKUP & HISTORY) to check the vault, settings, socket, MCP,
  backups, and the data-format marker.
- **Backup**: automatic daily backup to `~/PixelflowBackups` (change it in
  SETTINGS → BACKUP & HISTORY). Restore through **Vault menu → Restore Backup**.
  To see previous versions of a note, open **Details → Version History**.
- **Migrating from an old version**: no special steps — open the vault as
  usual; the markdown format does not change and automatic backups start
  right away.

The full reference (in English) follows below.

## Install (Arch Linux, pacman)

PIXELFLOW is distributed as a prebuilt Arch Linux package (no source code).
Download `pixelflow-beta2.5-2-x86_64.pkg.tar.zst` from
[Releases](https://github.com/amel111/pixelflow/releases), then install it:

```sh
sudo pacman -U pixelflow-beta2.5-2-x86_64.pkg.tar.zst
```

The package installs `pixelflow`, `pixelflow-mcp`, the desktop entry and the
app icon in all standard hicolor sizes. After installing, **PIXELFLOW**
appears in the application menu with its icon (3×3 pixel mark on true black)
and can be started from a terminal:

```sh
pixelflow                 # opens the launcher (recents / new vault)
pixelflow ~/SomeFolder    # opens that vault directly
pixelflow ~/SomeFolder/Note.md   # opens the note in Markdown preview
PIXELFLOW_LAUNCHER=0 pixelflow   # skip the launcher
```

### Fedora (DNF, x86_64)

Download `pixelflow-beta2.5-2-x86_64.rpm` from
[Releases](https://github.com/amel111/pixelflow/releases). The RPM is built
for Fedora 43; install it with DNF to resolve desktop dependencies:

```sh
sudo dnf install ./pixelflow-beta2.5-2-x86_64.rpm
```

### Debian 12 (amd64)

If your download is the Debian `.deb`, install it with APT so it can resolve
runtime dependencies:

```sh
sudo apt install ./pixelflow-beta2.5-2-amd64.deb
pixelflow
```

### AppImage (x86_64 Linux)

The same release also ships `pixelflow-beta2.5-2-x86_64.AppImage` — one
portable file for glibc 2.43 or newer, no installation or root needed:

```sh
chmod +x pixelflow-beta2.5-2-x86_64.AppImage
./pixelflow-beta2.5-2-x86_64.AppImage                # launcher (recents / new vault)
./pixelflow-beta2.5-2-x86_64.AppImage ~/SomeFolder   # open a vault directly
```

The AppImage contains `pixelflow`, `pixelflow-mcp`, the desktop entry, icons
and this README. It needs FUSE 2 (`libfuse2` on Debian/Ubuntu, `fuse2` on
Arch); without FUSE, add `--appimage-extract-and-run` or set
`APPIMAGE_EXTRACT_AND_RUN=1`. System libraries it loads via dlopen (X11 or
Wayland, OpenGL/Mesa) come from your desktop as usual. To update, replace the
file. See [Uninstall](#uninstall) for removal instructions.

### Verify the download (SHA-256)

The release notes list the SHA-256 for each download. Check the file you
downloaded before installing:

```sh
sha256sum pixelflow-beta2.5-2-x86_64.pkg.tar.zst
sha256sum pixelflow-beta2.5-2-x86_64.rpm
sha256sum pixelflow-beta2.5-2-amd64.deb
sha256sum pixelflow-beta2.5-2-x86_64.AppImage
```

### Uninstall

Close Pixelflow first, then follow the instructions for the format you used.

**Arch Linux (`.pkg.tar.zst`)**

```sh
sudo pacman -R pixelflow
```

**Fedora (`.rpm`)**

```sh
sudo dnf remove pixelflow
```

**Debian (`.deb`)**

```sh
sudo apt remove pixelflow
```

**AppImage**

Delete `pixelflow-beta2.5-2-x86_64.AppImage` from the folder where you saved
it. No administrator access is needed. If you used an AppImage manager to add
Pixelflow to your application menu, remove that integration through the same
manager.

These steps leave your vaults, settings (`~/.config/pixelflow/`), and backups
(`~/PixelflowBackups/`) on disk.

## Launcher (home screen)

Starting PIXELFLOW without a folder argument shows the launcher: a quiet, true
black home screen with the pixel logo, a filterable list of recent vaults (up
to five, stored in `vaults.json` beside the settings file), quick actions and a
detail card for the selected vault with note/folder counts, last opened and
modified age.

- **Keyboard**: `↑`/`↓` select, `Enter` open, `N` new vault, `O` open vault,
  `S` try the demo, `Delete` remove the selected recent, `/` focus the
  filter, `Ctrl+,` settings, `Ctrl+Q` quit. `Esc` clears the filter.
- **Actions**: **New Vault** asks for a name (default
  `~/PixelflowVaults/<name>`). Use **Select Folder** to choose a different empty
  folder. Start with an empty vault, choose **Starter notes**,
  or pick a template. In an empty vault, click **Create Your First Note**.
  **Open Folder** opens the desktop folder picker. **Open Note or Path** lets
  you browse for Markdown or enter a path manually. **Try Demo** opens
  four linked notes with a packing list and a budget that updates when you
  change a cost. Drop a folder or a `.md` file onto the app to open it.
  On Linux, the picker uses the desktop's file chooser through XDG Desktop
  Portal, with Zenity as a fallback. The sidebar folder menu's **Open in File
  Manager** opens that folder in your default file manager.
- **Recents**: click a row to select, double-click or `Enter` to open, `×` or
  `Delete` removes it from recents (the folder on disk is untouched). Missing
  folders are shown but need removing before opening.
- **First run**: try the demo, create a vault, or open your own folder or note.
- **Updates**: the launcher checks GitHub for recent Pixelflow releases,
  including pre-releases, once per app session. If a newer build is available, **Update available**
  opens its release notes and downloads in your browser. The check sends no
  vault data, works in the background, and does not install anything.
- The launcher is on by default (`SHOW LAUNCHER ON STARTUP` in settings);
  `PIXELFLOW_LAUNCHER=1` / `0` overrides it for one run. A folder argument on
  the command line always opens that vault directly. The **Vault menu** has
  `◂ LAUNCHER / CHANGE VAULT` to return to the home screen or switch vaults;
  the control socket and MCP server stay alive while the launcher is showing
  (`status` reports `"mode":"launcher"`, `open_vault` enters a vault).

## Opening and previewing Markdown

Open a `.md` file from **Open Note or Path → Select Markdown**, drag it onto the app, or pass its path
on the command line. If PIXELFLOW is installed with its desktop entry, it also
appears as an **Open With** option in the file manager. A note in a known vault
opens in that vault; otherwise PIXELFLOW uses the file's containing folder as
the vault. The note opens in place.

Existing notes open in Markdown preview. Click **Edit Source** to edit the
Markdown, or **Preview** to go back. New notes open in the source editor so you
can start typing right away. The note shows **Saving…** while changes are
pending and **Saved** once they're on disk. If a save fails, your edits stay in
the editor: fix the cause and click **Retry Save**. **Details** holds links,
backlinks, history, and any data, tasks, or transactions in the note. The
preview renders headings, emphasis, lists,
blockquotes, inline and fenced code, and links to web pages or notes in the
same vault. It also supports `[[wiki links]]` and leaves the source unchanged.

## What it does

- **Vault**: plain `.md` files in a folder. First run seeds `~/PixelflowVault`
  with linked notes, including demo data notes (`Market Feed`, `Portfolio`,
  `Coffee Ledger`). Nothing is stored anywhere else.
- **Graph**: square nodes sized by link count; hollow squares are missing notes
  (click one to create the file). Links are thin lanes; orange packets ride each
  link from a note to what it references. Long paths stay visible while crossing
  the viewport even when both endpoint nodes are off-screen. Notes are grouped
  into topic groups and arranged with footprint-aware, collision-free layouts
  (see **Grouping & layouts** below).
- **Editor**: opens as a right-hand overlay. Click any note in the sidebar or
  graph to open it. Saves on every keystroke; `[[Wiki Links]]` are re-parsed
  after you pause typing. `·` chips exist, `+` chips are missing notes you can
  click to create. `IN` lists backlinks. `OUT` and `IN` show their counts,
  scroll when they grow past about four rows, and each has a `SEARCH` /
  `CLOSE` field to filter chips by note name (`no match` when empty; `Esc`
  closes the search field first). Link searches reset when you open another
  note.
- **Files (file manager)**: the sidebar is a full folder tree for the vault
  (see below): folders and notes, create/rename/delete/move/duplicate, inline
  prompts, drag-and-drop, search across titles and folders, and metadata for
  the open note.
- **Search** (`Ctrl+F`): filters the sidebar by note title or folder path and
  shows each match's folder. Typing a folder name lists the notes inside it.
- **Live data & transfers**: any note can carry a fenced ` ```data ` block of
  `key = expr` cells (numbers or text). A cell can pull another note's value
  along a path: `btc_usd = [[Market Feed]]/btc_usd`. When a value changes, the
  dependent note recomputes, the data lane flashes and packets flow from the
  source note back to the note that reads it. Values can also actually move:
  `send(...)` / `receive(...)` debit the source balance and credit the target.

## Five uses, one tool

PIXELFLOW is one connected-notes app used five ways; every feature below is
shared by all of them:

| Use | How it looks in PIXELFLOW |
| --- | --- |
| **Project coding** | one note per service / endpoint / database, linked with labels like `calls:: [[payment-api]]`, `stores:: [[users-db]]`. Focus a service, trace what breaks if it changes, and let an agent read the same chain. |
| **Second brain** | ideas link to their sources and summaries (`source:: [[Book]]`, `summarised in:: [[Summary]]`). Content search finds old notes by a phrase in the body, CHECK lists notes nothing links to. |
| **Project planning** | `task_N = "..."`, `status_N`, `due_N`, `blocker_N` in a `data` block; the editor shows a TASKS panel grouped by status with due dates and blockers, and the graph shows project status at a glance. |
| **Story planning** | character, place and chapter notes linked together (`lives in:: [[Harbour]]`, `appears in:: [[Chapter 01]]`); focus view keeps a large cast readable. |
| **Finances** | wallet notes with `in_N` / `out_N` ledgers, dates and categories; add/edit/delete transactions from a form, see the monthly recap plus a combined recap of every wallet, and keep separate vaults for separate books. |

Start a new vault from a **starter template** for any of these (see
**Templates** below), or keep using plain notes — a template only writes
ordinary markdown files you can edit or delete.

## Link labels

Write a relationship label in front of any wiki link on a line:

```markdown
- calls:: [[payment-api]]
- stores:: [[users-db]]
calls:: [[payment-api]]
```

The label is plain markdown text: plain `[[links]]`, aliases (`[[Note|alias]]`)
and anchors (`[[Note#Heading]]`) keep working, and old notes without labels
are read exactly as before. The label appears on the graph line near the
target and in `OUT` / `IN` chips in the editor. Turn labels off under
`SET → LAYOUT → LINK LABELS` when the map gets busy (they still show for the
hovered or selected note). An agent can set, clear and read labels with the
MCP tools `set_link_label` and `get_backlinks`; `read_note` and `get_graph`
return each link's label.

## Focus view

Clicking a node opens the note and softly dims unrelated nodes. All notes
remain visible and clickable. To show only the neighbourhood, open a note
and choose **Graph Options → Focus on Selected Note**:

- A small panel under the graph header shows the focused note, `HOPS` with
  `1`, `2` and `3` buttons (direct neighbours up to three links away), and two
  filter rows: `LABEL` (only follow links with that label, or `ALL`) and
  `FOLDER` (only notes in that folder, or `ALL`). Each row has `◂` / `▸`
  steppers.
- **Graph Options → Show All Notes**, `CLEAR`, or `Esc` returns to the full
  map. While Focus View is active, clicking another node moves the focus;
  opening a note from outside the focus leaves it so the note is visible.
- Large vaults with hundreds of links stay readable because only the
  neighbourhood is drawn and framed.

## Trace chain

Press `C` (or click `TRACE` in the focus panel) to open the chain panel for
the focused/edited note:

- **WHAT DEPENDS ON THIS** — notes that link to this note directly or through
  other notes (what breaks if this note changes), each with its hop distance.
- **THIS DEPENDS ON** — notes this note links to, directly or through others.
- **PATH TO** — type another note title to see the shortest link path between
  the two notes (links may be followed in either direction); `no path` when
  they are not connected.
- Click a row to jump to that note. `Esc` or the close chip closes the panel.
- From an agent: `trace_chain` (title) returns `dependents` and
  `dependencies` with depths; `shortest_path` (from, to) returns the path and
  hop count. `get_graph` edges carry labels and `get_backlinks` lists inbound
  links.

## Templates

`NEW VAULT...` has a `TEMPLATE` row with one chip per starter template plus
`NONE` (plain starter notes):

| Template | Notes it writes |
| --- | --- |
| `CODING` | `Service`, `Endpoint`, `Database` — a service calls its endpoint and stores to its database, with labelled links and starter data |
| `SECOND BRAIN` | `Idea`, `Source`, `Summary` — an idea comes from a source and is tidied in a summary |
| `PLANNING` | `Task`, `Status`, `Blockers` — tasks with `status_N`, `due_N`, `blocker_N`, plus a status note and a blockers note |
| `STORY` (`cerita`) | `Character`, `Setting`, `Chapter` — character, place and chapter notes linked together |
| `FINANCE` (`finansial`) | `Wallet`, `Budget`, `Cash Book` — wallet, budget split and cash book with `in_`/`out_` totals |

Applying a template writes ordinary `.md` notes and never overwrites an
existing file. From an agent, `list_templates` lists the templates,
`create_vault` accepts a `template` id, and `apply_template` (template, optional
path) adds a template's notes to any vault. Each template is also an MCP
resource at `pixelflow://templates/{id}`.

## Search & CHECK

The sidebar search box filters notes by title, folder and **note content**:
typing a phrase finds the note and shows the matching lines (with line
numbers) under the title; click a match to open the note. `Esc` clears the
search.

Choose **Check note links** from the **Vault menu** to see:

- **ORPHAN NOTES** — notes that nothing links to (and that link to nothing),
  click one to open it.
- **EMPTY LINKS** — `[[targets]]` with no note yet, grouped with the note
  that writes them; click to create the missing note.

## Command palette (Ctrl+K) & quick note navigation

Press `Ctrl+K` anywhere (sidebar, editor, graph) to open the command palette
at the top centre of the window. It does two things in one box:

- **Commands** — type part of a command name, id or hint (fuzzy subsequence
  works: `bkp` → *Back up vault now*, `dct` → *Run doctor*). Every action is
  reachable: new note, save now, search notes, fit graph, pause flow, toggle
  DATA FEED / topic groups / link labels, clear focus view or chain trace,
  rescan vault, back up now, run doctor, open settings / help / what's new,
  and go to the vault launcher.
- **Notes** — when the query is not empty, matching note titles and folders
  are listed under `NOTES` (title matches rank first). Choose one to jump
  straight to that note from anywhere.

`↑` / `↓` (or hover) selects, `Enter` or click runs, `Esc` or `Ctrl+K` closes.
The `CTRL+K` hint also appears in the graph footer and the help sheet.

## Task reminders

Open tasks (`task_N` + `due_N` in a `data` block, where `status_N` is not
done/cancelled/archived) are watched automatically:

- the sidebar shows a strip as soon as a task is **overdue** or **due today**
  (`! 2 overdue · 1 due today · TASKS`), and a toast announces it when the
  vault opens;
- the strip turns danger colour when anything is overdue; click it to open
  the first due note;
- reminders refresh after every edit/rescan and again at midnight without a
  restart. Tasks with invalid dates are ignored; done tasks never nag.

## Undo

`Ctrl+Z` (when no text field has focus) unwinds the last file-manager action
— create, rename, move, delete to `.trash` — and programmatic note edits such
as adding a data value or applying a transaction form change. Inside a text
field `Ctrl+Z` keeps the normal text undo. Undo restores deleted items from
`.trash` and renames/moves files back; a toast confirms.

## Live data & transfers

Put this in any note:

````markdown
```data
# comments start with #
price = 67420.5
qty = 0.42
label = "BTC"
usd = round(price * qty)
```
````

Each line is `key = expr`. Keys are `[A-Za-z_][A-Za-z0-9_.]*`. Values are
numbers or `"text"`. Cross-note path: `[[Note]]/key` (an alias `|...` or
heading `#...` after the note is ignored). Local keys in the same block can be
referenced by name.

Dot-grouped amounts are read as thousands: `500.000` is `500000`, `1.500.000`
is `1500000`, and `12.500` is `12500` (a single group counts as thousands when
it ends in `0`). Plain decimals stay decimals, so `1.375`, `0.150` and
`67420.500` keep their point; the app never writes a decimal that ends in `0`.
A number below zero is drawn red, and if a `send` / `receive` takes a balance
under zero the DATA readout and DATA FEED show a red `! key is …: more sent
than it holds` warning.

Supported: `+ - * / %` (and unary `-`), parentheses, `_` digit separators,
`scientific` notation, string `+` concatenation when either side is text,
comparisons `==`, `!=`, `<`, `<=`, `>`, `>=` and the logic keywords `and`,
`or`, `not` plus `true` / `false` (a comparison gives a truth value shown as
`true`/`false`), the lazy conditional `if(condition, then [, else])` (only the
taken branch is evaluated, so `if(total > 0, 100 / total, 0)` never divides by
zero), functions `abs(x)`, `floor(x)`, `ceil(x)`, `sqrt(x)`,
`round(x [, digits])`, `min(...)`, `max(...)`, `sum(...)` (1–16 args),
`len(x)`, and `sum_keys("prefix")` (adds every cell in the same note whose key
starts with the prefix, e.g. `total_in = sum_keys("in_")`). Divide-by-zero, bad
syntax, missing notes/keys and cycles show up as `ERR: ...` instead of
crashing.

Example:

```data
income = 4500000
spent = 3250000
saved = income - spent
in_plus = saved > 0
status = if(in_plus, "surplus", "deficit")
bonus = if(in_plus and saved >= 1000000, 10, 0)
```

### Sending and receiving values (money semantics)

A plain `key = [[Note]]/other_key` path is a **passive live read**: it mirrors
the source without changing it. To actually **move** value, use one of the two
movement calls, so the source balance goes down and the destination goes up:

```data
# in the source note (BRIMO): debits saldo, credits Budget/food
send_1 = send(saldo, 120000, [[Budget]]/food)

# in the destination note (Shopping): pulls from BRIMO, debiting its saldo
shopping_1 = receive([[BRIMO]]/saldo, 20000)
```

- `send(source_cell, amount, [[Target]]/target_key)` is written in the note
  that owns the transaction; it subtracts `amount` from `source_cell` and adds
  it to the existing numeric `target_key` (the destination cell accumulates
  multiple sends).
- `receive([[Source]]/source_key, amount)` is written in the destination cell
  itself; that cell evaluates to `amount`, and `source_key` is debited by the
  same amount. Replacing the cell changes the movement; remove it to stop the
  debit.
- Amounts must be positive finite numbers. A malformed movement reports `ERR`
  on its own cell without changing the source balance. Plain `[[Note]]/key`
  reads see the source's settled balance after movements, so summaries stay
  truthful. The finance example: `BRIMO` holds `saldo = 300000`; after
  `Shopping` receives `65000`, `[[BRIMO]]/saldo` reads `235000`.

In the app:

- Open **Details** for the **DATA** readout, with `← Note/key` paths
  for remote cells and orange errors.
- Graph nodes with data always show their name plus up to two `key value`
  tags (four when focused); changed values flash hot with a small border.
- Press `D` to toggle the bottom **DATA FEED** strip (shows on startup when the
  vault has data; `PIXELFLOW_FEED=0` hides it, `PIXELFLOW_FEED=1` forces it).
  Click a row to open its note. Values flash orange when they change.
  `+N MORE` expands the strip (up to ~60% of the canvas) so the full list
  scrolls with the mouse wheel and a scrollbar; `- SHOW LESS` collapses it.
  The wheel over the expanded feed scrolls the feed instead of zooming the
  graph. `SEARCH` / `CLOSE` opens a field in the header that filters rows by
  note name or variable name (`no match` when nothing matches; `Esc` closes
  the field first).
- Editor DATA readout shows the first 8 cells; `+N MORE` expands all cells in
  a scrollable area and `- SHOW LESS` collapses it, in every data style.
- Data lanes are brighter orange and send packets from the referenced note
  *toward* the note that reads them.
- **[→] click-to-transfer**: every cell in the editor DATA readout (and the tag
  on a hovered/focused graph node) has a small `→` chip. Click it, then click a
  destination node (a hollow node creates that note), DATA FEED row, or sidebar
  row. The banner offers `LINK` / `SEND` / `RECV`:
  - `LINK` (default) writes a passive live path `key = [[Source Note]]/source_key`
    (if the key is already used there it becomes `key_2`, `key_3`, …) so the
    destination mirrors the source without debiting it.
  - `SEND` moves value: type an `AMOUNT`, click the destination note, then pick
    the destination variable that receives the value — click one of its numeric
    variable chips in the banner, click a value chip in its editor DATA readout,
    click its DATA FEED row, or type a new/existing variable name and press
    Enter / `SEND →`. A missing variable is created as `0` first, then a
    `send_N = send(source_key, amount, [[Target]]/target_key)` line is added to
    the source. The source is debited and the destination variable is credited.
  - `RECV` writes `receive([[Source]]/source_key, amount)` into a new cell in the
    destination, debiting the source by the typed amount.
  A toast confirms, and `Esc` cancels. Transferring a note onto itself is refused.
- **Transfer precision**: for numbers the transfer banner has a second row
  `ROUND [RAW] [−] n [+]` to choose how many decimal places the destination
  keeps (0–10; `RAW` keeps the exact value). `+` starts at 2 decimals, `RAW`
  writes a plain path, and `2` writes `round([[Source]]/key, 2)`.

## File manager

The sidebar shows your notes and folders. **Search Notes** searches the vault,
and **New Note** opens a new note in the selected folder, ready to type.

- **Vault menu**: click **Vault menu** to see
  the vault menu: current vault name and path, `NEW VAULT...` (name + folder,
  defaults to `~/PixelflowVaults/<name>`; choose an empty vault, starter notes, or a template),
  **Open Folder**, **Open Note or Path**, `RECENT VAULTS` (up to five, current
  marked `●`, stored in `vaults.json` beside the settings file), `REVEAL FOLDER`
  (opens the vault folder in the file manager) and `RESCAN VAULT`. Outside click
  or `Esc` closes it. Switching vault resets the editor, search, transfer, data
  history and camera, and the last vault reopens on next launch when no folder
  argument is given.
- **Tree**: `VAULT` is the root row, then folders first (nested, with a note
  count for each folder and its subfolders) followed by notes at each level.
  Click a folder to select it; click it again (or its chevron) to collapse /
  expand. Collapsed folders hide their children but keep their counts.
- **New folders**: choose **New folder** from the **Vault menu** to create a
  folder inside the selected folder.
- **Inline prompts** (appear under the search field): new folder, rename note
  or folder, and delete confirmation. `Enter` or the button commits, `Esc` or
  `CANCEL` closes. A failure (empty name, duplicate note title, unsafe folder
  name, missing item) keeps the prompt open with the reason and changes
  nothing.
- **Note menu** (right-click a note): `OPEN`, `RENAME…` (`F2` renames the open
  note), `DUPLICATE` (creates `<title> copy`, then `copy 2`, … in the same
  folder), `MOVE TO…` (root or any folder), `COPY PATH`, `DELETE -> .TRASH…`.
  The menu header shows the note's vault-relative path, word count, bytes and
  last-modified age.
- **Folder menu** (right-click a folder, including `VAULT`): `NEW NOTE HERE`,
  `NEW FOLDER…`, `COLLAPSE`/`EXPAND`, and for non-root folders `RENAME…` and
  `DELETE -> .TRASH…`.
- **Drag & drop**: drag a note row onto any folder row to move the file (the
  target highlights while hovering). Moving into its current folder is a no-op.
- **Delete safely**: deleted notes and folders go to `<vault>/.trash/` with a
  timestamp prefix; nothing is erased permanently. Deleting a folder with the
  open note inside also closes the editor.
- **Renames stay linked**: renaming a note rewrites every inbound
  `[[Old Title]]` link (including `|alias` and `#anchor` suffixes) to the new
  title and keeps the file in its folder. Folder renames move the directory,
  update the open note path, and keep selection/collapse state consistent.
- **Status line** (above the footer): shows the open note as
  `path · words · bytes · age`, or the selected folder summary
  (`folder/ · N notes · M folders`). A toast confirms each change.
- Folder and note names are sanitized: path separators, `..`, hidden segments
  and characters invalid in filenames are rejected, and note titles stay
  globally unique.

## Settings & data styles

Click the `SET` chip in the sidebar (or press `Ctrl+,`) to open the settings
sidebar. It docks to the right edge as a full-height sheet with a vertical
category rail (`MOTION`, `CANVAS`, `LAYOUT`, `BLOCKS`, `DATA`, `VAULT`), a
scrollable content pane and a footer showing where settings are saved. `Esc`,
`× CLOSE`, `DONE` or a click on the dim backdrop closes it, and canvas/editor
shortcuts stay quiet while it is open. Every change applies instantly and is
saved to `~/.config/pixelflow/settings.json` (override the file with
`PIXELFLOW_SETTINGS=/path/to/settings.json`).

- **MOTION** — pause/resume flow, motion speed (`0.25×`, `0.5×`, `1×`, `2×`),
  packets on links, and the **PARTICLES** section for the particles that run
  along path strings toward block nodes: **particle density** (0.25–3.0× how
  many ride each path, default 1×), **particle speed** (0.25–3.0× travel
  multiplier, default 1×), **particle size** (0.5–2.0× square and trail scale,
  default 1×) and **particle trail** (fading tail on/off, default on).
- **CANVAS** — **Appearance** presets for the launcher, workspace, and note
  editor. Dark themes are **Original** (true black and orange, default),
  **Midnight** (navy and blue), and **Moss** (forest and green). Light themes
  are **Light** (warm paper and orange), **Sky** (blue), **Mint** (teal),
  **Lavender** (violet), and **Rose** (pink).
  Also controls grid dots, bottom-right key hints, and editor overlay width
  (32–52% of the window, clamped 380–640 px).
- **LAYOUT** — choose an **Arrangement** by clicking its diagram preview
  (`RING` default, `GROUPS`, `MIND MAP`, `FLOWCHART`). **Groups and Links**
  contains the grouping toggle (`SHOW GROUPS`) with
  `GROUP MODE` chips (`SMART` default / `FOLDERS` / `AUTO`), and **group title
  size** (0.5–1.8×, default **0.78** so group headers are quieter than before;
  it scales the header name and count lettering). At distant zoom levels,
  long group names and the central vault title shorten to fit their plates;
  hover a group header to read its full name and note count.
- **BLOCKS** — how note blocks are drawn on the graph canvas (`PIXEL` default
  = plain square blocks, `CIRCLE` = solid round blocks)
  with a live `NOTE / LINKED / HUB` preview, **block size**
  (0.6–1.8×), **block color** (preset swatches `BONE` default `#e6e2d9`,
  `WHITE`, `LAVA`, `AMBER`, `ROSE`, `MINT`, `OCEAN`, `VIOLET`, `PINK` plus a
  full colour picker and `RESET COLOR`; applies to `PIXEL` and `CIRCLE`), the
  block particle palette (`LAVA`, `ROSE`, `OCEAN`, `AURORA`, `MONO`), and
  **path size** (0.5–2.0×) for links, tethers, packets and arrows.
- **DATA** — auto-open the bottom DATA FEED strip, default rounding for
  numeric `[→]` transfers (`RAW` = exact path, or 0–10 decimals), the
  **data style** with a live preview, and the **data palette** used by
  particle blocks, `CLUSTER` group ticks/dots/lines and data visuals.
- **VAULT & ABOUT** — `RESCAN VAULT`, `FIT GRAPH`, `RESET DEFAULTS`, the
  `SHOW LAUNCHER ON STARTUP` toggle (default on), vault path, settings path,
  version and shortcut list.

Defaults keep the original look, except group header titles now start at 0.78×
(smaller than beta1.6): flow running, speed `1×`, packets/grid/hints on, 42%
editor, auto-feed on, `RAW` transfers, `STACK` style, `PIXEL` blocks in bone
`#e6e2d9` on a `RING` layout, `SMART` grouping, 1× block/path size, launcher on.
Legacy settings files that still contain `ambient_particles` load fine; that
key is ignored, and older files without `title_size` / `block_color` /
`show_launcher` pick up the new defaults.

### Data styles

Pick how live values are drawn in the editor **DATA** readout and the bottom
**DATA FEED** strip (graph node tags stay compact). Every style keeps the
`[→]` transfer chip, remote `← Note/key` paths, errors, expandable
`+N MORE` / `- SHOW LESS`, clickable
feed rows and transfer precision controls.

| Style | Look |
| --- | --- |
| `STACK` | the original quiet rows (default) |
| `PLANET` | animated square orb with a rotating tilted ring, an orbiting moon when the value is linked from another note, a ripple/flare on change, and a broken red ring on error |
| `GAUGE` | bar scaled to the largest absolute value in the same note; text cells get a quiet outlined `TEXT` tag |
| `WAVE` | rolling sparkline from the last 24 distinct numeric values of that cell |
| `TICKER` | LED strip with a sweeping scan line, digits sliding in on change, and a moving `←` marker for linked values in the feed |
| `CARDS` | two-column tile grid with big value, corner brackets and border glow on change |
| `CLUSTER` | neat labeled sections (`IN`, `OUT`, `DERIVED`, `LINKED`, `VALUES`) with glowing group dots and thin elbow connectors tracing same-note dependencies; hub cells that join several inputs/dependents get a larger dot and brighter key |

`CLUSTER` reads the data block as a small dependency graph: cells starting
with `in_`/`income` or `out_`/`expense` form the `IN`/`OUT` sections, any
cell that reads another same-note cell (directly or through
`sum_keys("...")`) is `DERIVED`, cells pulling from another note
(`[[Note]]/key`) are `LINKED`, and plain constants are `VALUES`. Only the
first 8 cells are shown in section order, followed by a clickable `+N MORE`
button that expands the readout into a scrollable list (`- SHOW LESS` collapses
it). The DATA FEED strip uses the same dots and hubs without the connectors.

**Data palette** (`LAVA` default, `OCEAN`, `MONO`, `ROSE`, `AURORA`) only
recolors the `CLUSTER` group ticks, dots and dependency lines; the rest of the
app keeps its orange/bone theme.

### Graph layout & block styles

Use **Fit** to frame the graph, **Pause** to pause the flow, or **Data Feed**
to show live values. **Graph Options** opens layout settings and lets you
toggle link labels and topic groups.

`LAYOUT` picks how note blocks are arranged on the canvas, and the camera fits
the arrangement into the canvas area above the DATA FEED strip:

| Layout | Look |
| --- | --- |
| `RING` (default) | **Concentric orbits.** The most connected note stays at the centre, and the others move slowly along orbital tracks. Hover a note to hold it still or use **Pause** to stop motion. |
| `GROUPS` | **Spaced topic clusters.** Each cluster has a coloured header and a grid of notes. Links stay thin in busy views. With **Link labels** enabled, hover or open a note to see its relationship labels in the overview. Cross-group links also highlight the other note's title and group. |
| `MIND MAP` | **Left and right branches.** A central note anchors the map; when there are several topic groups, the vault name anchors their branches. Main relationships use curved lines, while cross-links stay visible at lower contrast. Use this view to explore related ideas. |
| `FLOWCHART` | **Top-to-bottom stages.** Directed links guide the rows. Long sequences continue in neighbouring columns, and links that skip stages or loop back use the open space beside the columns. Use this view for sequences and data dependencies. |

`BLOCKS` picks how each note block is drawn. `PIXEL` is the default square
block. `CIRCLE` draws a solid, flat circle using the selected block colour.
Both work with any graph layout, including `RING`, which moves the nodes along orbital tracks.

Older saved particle styles, including `ring`, still render as before.
**Every particle in those styles is a real datum of that note**:

- one particle per link, grouped around the connected note (data lanes in the
  bright core colour, plain links in the body colour);
- one particle per DATA cell (error cells blink in the signal colour, freshly
  changed cells flare hot);
- one hub particle when the note or one of its data keys joins several
  inputs/dependents;
- one core particle for the note itself, and an eight-slot empty ring when the
  note has no DATA block yet.

Arriving packets only flare (heat) the same particles; they never add or
remove any. The shape rotates deterministically per node.

`BLOCK SIZE` and `PATH SIZE` in settings scale every note block (and its
layout footprint) and every link lane, tether, packet, arrow and dashed frame
independently, from 0.6–1.8× and 0.5–2.0×.

### Grouping & layouts

Notes are clustered into topic groups before layout:

- **`SMART`** (default) — top-level folders seed groups; root notes whose links
  mostly (> 50%) point into one folder join that folder group; the remaining
  root notes are clustered with deterministic Louvain community detection
  (small clusters merge into their strongest neighbour, leftovers become one
  `Unfiled` group). A vault with no folders (like the default one) gets useful
  automatic topic groups immediately. If a vault has a single top-level folder
  holding ≥ 80% of notes and it has subfolders, its children are used as the
  groups instead of one giant parent group.
- **`FOLDERS`** — grouping strictly follows folders; all root notes go into
  `Unfiled`.
- **`AUTO`** — ignore folders and run Louvain over the whole vault.

Group name = folder name or hub note title; hub = highest-degree member;
colours are stable per group key and used as accents only (header chip/label,
corner tags, edge tint), keeping the true black canvas. Small auto clusters
below `max(4, ceil(n × 2.5%))` merge into the neighbouring group they share the
most links with; two sizeable clusters stay separate unless merged.

On the canvas:

- **Legend** (bottom-left, collapsible): colour chip, group name, note count
  and source (`FOLDER`/`AUTO`). Click a row to hide/show that group; hidden
  groups keep their layout slots (no reflow). `+N MORE` expands the rest.
- **Hover** a block in any layout to highlight its direct links and show the
  linked notes' names, including notes in the same group. Cross-group names
  include the destination group. When the map is too crowded, a numbered list
  shows the remaining names; use **Page Up / Page Down** to browse it while
  keeping the pointer on the note. Moving away returns focus to the open note.
  Click a group header to frame that group.
- **Layouts** are footprint-aware: block square + title label + data tags +
  clearance, with a deterministic overlap resolver and fit bounds that include
  labels, tags, headers, the root label and the DATA FEED safe band. Switching
  layouts eases node positions over ~450 ms (smoothstep, scaled by motion
  speed) and refits the camera; large vaults fit down to 0.04× zoom.
- When a vault has only one group, grouped layouts fall back to a balanced
  ungrouped arrangement.

## Money & ledger

The vault ships with **Cash Ledger** (plus **Portfolio** and **Coffee
Ledger**), keeping incoming and outgoing funds as ordinary data cells:

````markdown
```data
in_1 = 15000000
in_2 = 4500000
out_1 = 3250000
out_2 = 800000
total_in = sum_keys("in_")
total_out = sum_keys("out_")
balance = round(total_in - total_out, 2)
```
````

- Record income as a new `in_N` cell and spending as `out_N`; totals and
  balance update live because `sum_keys` picks up every matching cell. Keep
  totals named `total_in` / `total_out` so they are not summed themselves.
- Optional descriptions live in `memo_in_N` / `memo_out_N` text cells.
- Dated, categorised entries: add `date_in_N = "2026-12-01"` and
  `cat_in_N = "salary"` next to an entry (same for `out_N`); the editor then
  shows a **RECAP** panel with money in and out per month, newest first, and a
  per-category breakdown under each month (biggest spending first, undated
  entries under `no date`, uncategorised ones under `other`).
- **Transaction form**: the editor shows a **TRANSACTIONS** panel with a
  `+ TRANSACTION` button. Pick `IN` or `OUT`, type an amount, date (default
  today), category and optional memo, then save — the app writes the next
  `in_N` / `out_N` line with its `date_` / `cat_` / `memo_` tags and the
  totals update. Each listed transaction has `EDIT` (change any field in
  place) and `DELETE` (removes that entry and its tags); both are undoable.
- **Combined recap**: an **ALL WALLETS** block under RECAP sums every wallet
  in the vault (any note with a ledger: `total_in` / `total_out` /
  `balance` or `in_`/`out_` entries), showing each wallet's balance and a
  combined total `Σ`, then the combined per-month and per-category breakdown.
  Keep separate vaults for separate books, or one vault with several wallet
  notes — both work.
- **Tasks**: any note with `task_N = "text"` cells (optionally `status_N`,
  `due_N`, `blocker_N`; legacy aliases `tenggat_N` / `penghambat_N` are still accepted)
  shows a **TASKS** panel grouped by status (`todo` when `status_N` is
  missing, `in progress`, `blocked`, `review`, `done`, then any other
  status), earliest due date first, overdue dates marked red and blockers
  shown next to the task. From an agent, `list_tasks` returns the tasks
  grouped by status with `overdue` / `due_today` flags and filters by
  `status` or `title`.
- From an agent, the MCP tool `record_funds` adds the next `in_N` / `out_N`
  cell (amount rounded to `decimals`, default 2), optionally with `memo`,
  `date` (default: today) and `category`, and returns the new `total_in`,
  `total_out` and `balance`. With no existing note it creates a clean ledger
  (zero balance) titled `title` (default `Cash Ledger`). `move_funds` tags both
  sides with `date` (default: today) and category `transfer` unless one is
  given.
- To move money values into other notes with rounding intact, use the `[→]`
  transfer banner's `ROUND` stepper (or `record_funds` / `decimals` in MCP).
- To **debit and credit** between ordinary data cells, pick `SEND` / `RECV` in
  the `[→]` transfer banner, write `send(...)` / `receive(...)`, or call
  `transfer_data` with `mode: "send"` / `"receive"` (below).

### Moving money — step by step

1. **Record income or spending.** Open `Cash Ledger` and edit its ` ```data `
   block: add `in_3 = 250000` for money coming in, or `out_3 = 45000` for money
   going out. `total_in`, `total_out` and `balance` recalculate automatically.
   From an agent, call `record_funds` with `direction` (`in`/`out`), `amount`,
   and optional `title`, `decimals` (default 2), `memo`, `date` (default:
   today) and `category`.
2. **Move money between wallets / ledgers.** From an agent, call `move_funds`
   with `from_title` (default `Cash Ledger`), `to_title` (created from the
   ledger template if missing), `amount`, and optional `decimals` (default 2),
   `memo`, `date` (default: today) and `category` (default `transfer`). It
   records one `out_N` in the source and one `in_N` of the same amount in the
   destination in one step, tags both entries, and returns both updated
   balances.
   Without an agent, do the same by hand: add `out_N = amount` to the source
   note and `in_N = amount` to the destination note.
3. **Link another note to an amount (live path).** In the editor DATA readout
   (or the tag on a graph node) click the `→` chip next to the number, then
   click the destination node, DATA FEED row, or sidebar note. The banner shows
   the picked value with `ROUND [RAW] [−] n [+]`; choose how many decimals the
   destination keeps (0–10, `RAW` = exact), then click the destination. In
   `LINK` mode the destination gets `key = [[Source]]/source_key` (or
   `round([[Source]]/source_key, N)`), so it stays live. Pick `SEND` or `RECV`
   on a numeric cell, type an `AMOUNT`, then click the destination to actually
   debit the source and credit the destination. In `SEND` the banner then asks
   which destination variable receives the value: pick one of its numeric
   variables, click a value in its DATA readout / DATA FEED row, or type a
   variable name (a new name is created with `0`). `Esc` cancels; a hollow node
   creates that note.
4. **Same from an agent.** Call `transfer_data` with `from_title`, `from_key`,
   `to_title`, and optional `decimals` for a passive live link.
5. **Move value (debit source, credit destination).** From an agent call
   `transfer_data` with `mode: "receive"` (or `"send"`), `amount`, and optional
   `to_key`, `overwrite`, `decimals`. `receive` sets the destination cell to
   `receive([[Source]]/key, amount)`; `send` adds a `send_N = send(key, amount,
   [[Target]]/to_key)` transaction line to the source and credits the target
   (creating the target cell with `0` when missing). In the finance vault,
   `Shopping` uses `receive` from `BRIMO` so `BRIMO/saldo` drops from `300000`
   to `235000` after `65000` of spending.

## Backup & restore

The **Vault menu** has two backup actions:

- **BACKUP VAULT (.zip)** — writes a portable `.zip` of the open vault to
  `~/PixelflowBackups/<vault>-<timestamp>.zip` (override the folder with
  `PIXELFLOW_BACKUPS_DIR`). Every note, folder and data file is included;
  `.trash` and symlinks are skipped. The toast reports the path, note count and
  size. From an agent: `backup_vault` (optional `vault` name/path and `path`
  destination).
- **RESTORE BACKUP...** — asks for the `.zip` and a destination folder
  (default `~/PixelflowVaults/<backup-name>-restored`), extracts the backup
  into that new or empty folder, and opens it as the active vault. It refuses
  a non-empty folder, never overwrites existing notes, and rejects crafted
  zip paths that would escape the target folder. From an agent:
  `restore_vault` (`backup`, optional `path`, `open` default true).

A backup made with one version restores into the same or newer version; the
files inside are plain markdown and can also be copied by hand.

### Automatic backups (new in beta2.0-7)

With `AUTO BACKUP DAILY` on (default), opening a vault also writes a verified
backup once per day (age ≥ ~22 h) into the backup folder — you never have to
remember. Settings offer:

- a custom backup folder (`BACKUP FOLDER`, default `~/PixelflowBackups`),
- retention: keep N **daily** and N **weekly** backups (oldest pruned),
- the latest backup's path and age, plus a `BACKUP NOW` button.

Every backup is **verified** after writing (file count + CRC of the stored
zip), and restoring always verifies before touching the folder.

### Note history & trash (new in beta2.0-7)

- Every save keeps the previous version under `<vault>/.history/<Note>/<unix>.md`
  (throttled to one snapshot per 5 minutes while typing). Open a note and choose
  **Details → Version History** to list, preview and restore versions.
- Deleted notes move to `<vault>/.trash/` and are pruned after
  `TRASH DAYS` (default 30). Both folders are skipped by backups, search and
  the graph.
- All writes (notes, settings, history, vault book) are **atomic**: a
  temporary file + rename, so a crash or power cut cannot half-write a note.

## Doctor (`pixelflow doctor`)

One diagnostic report, available three ways:

- **Terminal**: `pixelflow doctor [--json] [VAULT_DIR]`. With no folder it
  checks `$PIXELFLOW_VAULT`, then the current vault from `vaults.json`, then
  the default vault. Exit code `0` when there are no failures (warnings are
  fine), `1` when something is broken — handy in scripts and CI.
- **In app**: SETTINGS → BACKUP & HISTORY → `RUN DOCTOR`, or start with
  `PIXELFLOW_DOCTOR=1` to open the sheet on launch.
- **Agent**: the MCP tool `doctor` returns the same report.

It checks: vault readable, `vaults.json` valid, `settings.json` valid, app
socket healthy, MCP server (`pixelflow-mcp` on PATH and an in-process
initialize → tools/list handshake), backup folder writable, latest backup zip
valid (CRC + file count), and the **data-format marker**: note/link/data
counts, parse errors and the app version + release tag
(`format: md-v1`). Every line is OK / WARN / FAIL with a concrete fix hint:

```
PIXELFLOW doctor  ·  beta2.5 (beta2.5-2)  ·  format md-v1
vault    /home/you/PixelflowVault
7 checks · 1 warning
  OK   vault readable        12 notes, 20 links, 3 data values, 0 parse errors
  OK   vaults.json valid     ...
  WARN app socket            app is not running (CLI/MCP still work)
  ...
```

## Performance

Large vaults stay fluid: the sidebar list is virtualized and cached, the DATA
FEED strip only draws visible cells, graph edges are culled as whole polylines
once per frame, and group layouts resolve overlaps with a spatial hash. On a
1,000-note / 1,001-cell chain vault (`ThousandData`) the frame runs at 60 fps
(~1.7 ms CPU per frame, ~1.35 ms graph drawing, ~0.17 ms sidebar).

**10,000 notes**: tested with a synthetic vault of 10,000 notes in 5 folders,
20,000 links and 10,000 data cells; average frame ≈ 13–15 ms (graph ≈ 12.5 ms,
of which nodes 3.5 ms and edge mesh 3.2 ms, sidebar 0.25 ms, vault scan
0.00 ms because signatures are watched on a background thread). Dense graphs
(>900 visible edges) draw every link as one triangle mesh and skip per-edge
labels/arrowheads/packets to stay under the 16 ms target.

Opt-in frame profiler: `PIXELFLOW_PROFILE=1` prints per-phase timings
(`frame`, `graph_ui`, `sidebar`, `tick_data`, ...) to stderr periodically;
`PIXELFLOW_PROFILE_EVERY=30` sets the reporting interval in frames. Off by
default.

## Controls

| Input | Action |
| --- | --- |
| drag | pan graph |
| scroll / pinch | zoom around pointer (over the expanded DATA FEED, scroll the feed) |
| click node / note row | open note (or finish a `[→]` transfer) |
| hover node | highlight direct links, linked note titles, and the active note's data tags in every layout |
| click group header | frame that group's camera |
| click legend row | hide / show that group (slots kept) |
| click folder row | select it; click again to collapse / expand |
| right-click note / folder | open the file-manager context menu |
| drag note row → folder | move the note into that folder |
| `Enter` / `Esc` in a sidebar prompt | confirm / cancel the prompt |
| click hollow node or `+` chip | create that note (or transfer target) |
| click `→` chip (DATA readout / node tag) | pick up that value to transfer |
| `F` | fit graph to view |
| `D` (not typing) | show / hide DATA FEED strip |
| `Space` (not typing) | pause / resume flow |
| `Ctrl+N` | new note in the selected folder |
| `F2` | rename the open note |
| `Ctrl+,` | open the settings sidebar |
| `Ctrl+K` | command palette: run any command or jump to a note |
| `Ctrl+F` | focus search |
| `Esc` | cancel transfer / close editor / clear search / leave focus view or chain panel (closes DATA FEED or link search first) |
| `C` (not typing) | open / close the chain trace panel for the focused or open note |
| `Ctrl+Z` (not typing) | undo the last file-manager action or programmatic note edit |
| `Ctrl+S` | flush pending link refresh (files already autosave) |
| `?` / `F1` | open the in-app help sheet (shortcuts + feature tour) |

## MCP server

`pixelflow-mcp` lets any MCP client (OpenCode, Claude Code, Cursor…) read and
write the same vault and drive the running app.

```sh
pixelflow-mcp                     # uses PIXELFLOW_VAULT or ~/PixelflowVault
pixelflow-mcp --vault ~/SomeDir
```

Tools: `list_vaults`, `backup_vault`, `restore_vault`, `create_vault` (optional
`template`, optional `mode`: `skeleton` default or `full`), `list_templates`,
`apply_template` (optional `mode`), `switch_vault`, `doctor` (same report as
`pixelflow doctor`),
`list_notes`, `read_note`, `search_notes`, `get_backlinks`,
`set_link_label`, `trace_chain`, `shortest_path`, `get_graph`,
`list_tasks`, `edit_transaction`, `delete_transaction`,
`get_data` (all evaluated cells, sources, transfers, errors, overspend
`warnings` and per-month `recap`; optional `title`), `set_data` (set `title` +
`key` to a number or string, updating or adding the line in the data block),
`transfer_data` (`from_title`, `from_key`,
`to_title`, optional `mode`: `link` default, `send`, or `receive`; `amount`,
`to_key`, `overwrite`, `decimals`: `link` adds a live
`key = [[from_title]]/from_key` path; `send`/`receive` debit the source cell and
credit the destination cell; creating the note if missing),
`record_funds` (`direction`: `in`/`out`, `amount`, optional `title`,
`decimals`, `memo`, `date` (default: today), `category`: records a ledger entry
and returns live totals),
`move_funds` (`from_title`, `to_title`, `amount`, optional `decimals`, `memo`,
`date`, `category` (default `transfer`): moves money between two ledgers in one
step, creating the destination if missing, and returns both balances),
`create_note`, `append_note`,
`update_note`, `delete_note` (moves to `<vault>/.trash/`, needs
`confirm:true`), `list_folders`, `create_folder` (`name`, optional `parent`),
`rename_folder` (`folder`, `new_name`), `delete_folder` (`folder`, needs
`confirm:true`, moves the folder and its notes to `.trash/`), `rename_note`
(`title`, `new_title`; rewrites inbound `[[links]]`), `move_note` (`title`,
`folder`), `duplicate_note` (`title`; creates `<title> copy`), `add_value`
(`title`, `key`, `value` or `expr`; makes a brand-new cell and refuses an
existing key), `rename_data` (`title`, `key`, `new_key`; refused while other
cells still read the old key), `delete_data` (`title`, `key`; same dependency
guard), `remove_transfer` (`title`, `key`; only live `[[Note]]/key` cells),
`get_settings`, `update_settings` (`settings` patch; rejects unknown keys,
wrong types and out-of-range values with no partial write; supports `theme`
(`original`, `midnight`, `moss`, `light`, `sky`, `mint`, `lavender`, `rose`),
`block_size`, `path_size`, `title_size`, `block_color` (hex like
`"#ff8a38"`), `show_packets`, `particle_density`, `particle_speed`,
`particle_size`, `particle_trail`, `show_groups`, `group_mode`), `open_settings`
(`open`: bool), `fit_graph`, `set_zoom` (`zoom`: 0.22–3.2 or `action`:
`in`/`out`/`reset`), `set_data_feed` (`open`: bool, or omit to toggle),
`screenshot` (`path`: `.png`, optional `frames`: 0–120), `open_note`,
`set_flow_paused`, `set_layout` (`layout`: `ring`, `groups`, `mindmap` or
`flowchart`; switches the running app's graph layout, refits the camera and
saves the choice), `list_groups` (current groups with id, key, name, source,
folder, colour index, hub title, note count, note titles and hidden flag),
`focus_group` (`group`: group key, name or id; fits the camera to that group
in the running app), `app_status`. Folder tools (`create_folder`,
`rename_folder`, `move_note`, `delete_folder`) update group membership and
names on the next sync.
Resources: `pixelflow://graph`, `pixelflow://notes/{title}` (URI-encoded),
`pixelflow://templates/{id}` (one per starter template). `search_notes`
searches note bodies and returns matching lines with line numbers.
The tool schemas and `get_settings` / `update_settings` document every
supported setting id and range; the DATA readout in the app also has a
`+ VALUE` chip that adds a new cell inline.

The app rescans the vault every ~0.6 s, so notes written by an agent appear
on the graph without restarting. App control goes through a local Unix socket
at `$XDG_RUNTIME_DIR/pixelflow.sock` (override with `PIXELFLOW_SOCKET`).

Example MCP client config (OpenCode):

```json
"pixelflow": {
  "type": "local",
  "command": ["pixelflow-mcp"],
  "environment": { "PIXELFLOW_VAULT": "/home/you/PixelflowVault" },
  "disabled": false
}
```

## CHANGELOG

### beta2.5-2

- **Launcher updates** — the update announcement now includes GitHub pre-releases.

### beta2.5-1

- **Launcher updates** — a small announcement links to the latest GitHub release when a newer Pixelflow build is available.

### beta2.4-2

- **Graph hover** — direct linked note titles appear in every layout, with cross-group names, collision-aware placement and a numbered overflow list. Hover takes precedence over the open note.

### beta2.4-1

- **Appearance** — eight live-switching presets in Settings → Canvas,
  including Light, Sky, Mint, Lavender, and Rose. Original stays the default.
- **Graph labels** — group titles and the Mind Map vault title fit their
  cards at distant zoom levels. Ring zoom is steadier.
- **Launcher and notes** — animated vault previews, clearer note tabs, and
  separate Version History and Transaction History panels. Successful SEND
  receipts are kept in Edit Source and Transaction History.
- **Wayland** — the native file and folder picker opens as a child of Pixelflow.

### beta2.3-1

- **Open Folder** — choose a vault with the desktop folder picker. New Vault
  and Restore Backup also let you select a destination folder.
- **Open Note or Path** — select a Markdown file in the desktop picker or
  continue entering paths manually.
- **Open in File Manager** — right-click a folder in the sidebar to open it
  with the system default file manager.

### beta2.2-2

- **Groups** — thinner links in busy overviews, readable headers, and
  relationship labels shown on hover or selection instead of all at once.
- **Vault switching** — the sidebar no longer shows stale folders from the
  previous vault after creating or opening another one.

### beta2.2-1

- **Launcher** — separate, editable Basic and Data demos.
- **Groups** — more room between clusters and clearer cross-group links.
  Hover a linked note to reveal the other note's title and group.
- **Ring** — notes orbit a central hub; Pause stops the motion.
- **Flowchart** — directed stages with continuation columns for long sequences.
- **Blocks** — solid Circle joins Pixel in Settings. Existing particle styles
  stay available.
- **Distribution** — Fedora 43 x86_64 RPM, alongside the Arch package and
  portable AppImage.

### beta2.1-1

- **Open `.md` files directly** — from `OPEN VAULT...`, by dragging a `.md`
  file onto the app, from the command line (`pixelflow ~/Vault/Note.md`), or
  through the file manager's **Open With** menu (the desktop entry now handles
  Markdown files). A note in a known vault opens in that vault; otherwise the
  file's folder becomes the vault. `.md` / `.MD` extensions both work.
- **Markdown preview** — render headings, emphasis, lists, numbered lists,
  blockquotes, inline styles, fenced code and links. Web links open in the
  browser; `[[wiki links]]` jump to notes in the same vault, and Markdown
  links to local `.md` files open them too. The preview is offline, never
  loads remote images or runs HTML, and never changes the source file.
- **Preview by default** — existing notes now open in Markdown preview; click
  `EDIT SOURCE` to edit and `PREVIEW` to return. New notes still open in the
  source editor so you can type right away.
- **English-only interface** — onboarding, help sheet, WHAT'S NEW, command
  palette, toasts/errors, starter templates, full sample vaults and the README
  are English. Template ids (`coding`, `second-brain`, `planning`, `cerita`,
  `finansial`), legacy aliases and data conventions (`saldo`, `in_N`, `out_N`,
  `task_N`, `status_N`, `due_N`, `blocker_N`) stay compatible.
- **Release guard** — 106 library tests + 45 binary tests + 1 smoke
  integration test pass (152 total).
- **Distribution** — Arch package (`pkgrel=1`) and portable AppImage
  (`pixelflow-beta2.1-1-x86_64.AppImage`) contain the same beta2.1-1 build.

### beta2.0-7 (Stage A + B: durability & onboarding)

- **Atomic writes everywhere** — notes, settings, vault book, history and
  trash entries are written to a temp file and renamed, so a crash or power
  cut can never leave a half-written note.
- **Automatic daily backup** — opening a vault writes a verified backup once
  per day (retention: 14 daily + 8 weekly by default, configurable). Backups
  live in `~/PixelflowBackups` or a custom folder; `.trash`/`.history` are
  excluded.
- **Backup & restore upgrades** — backups now also carry `_config/`
  (settings.json + vaults.json) and restoring can optionally bring them back;
  RESTORE gained an in-app file picker, RECENT backup chips and a VERIFY
  button; damaged zips are rejected before anything is touched.
- **Note history** — every save snapshots the previous content under
  `.history/<Note>/` (throttled); restore any version from the editor's
  HISTORY panel.
- **Trash with a timer** — deleted notes go to `.trash/` and are pruned after
  N days (default 30, configurable).
- **In-app help** — press `?` or `F1` (or the `?` chip in the sidebar) for a
  sheet with every shortcut and short explanations of link labels, focus,
  chain, tasks, transactions, backups and where the user guide lives.
- **What's new** — after an update, a one-time "WHAT'S NEW" sheet summarises
  the changes and the migration (none needed); it only shows once per release.
- **Full sample vaults** — `NEW VAULT` templates now offer a *skeleton*
  (3-note framework) or a *full sample*: a full, believable vault per use
  (coding / second brain / planning / story / finance) with linked notes,
  worked data cells, tasks and ledgers. MCP `create_vault` / `apply_template`
  gained a `mode` argument (`skeleton` / `full`).
- **`pixelflow doctor`** — CLI (`pixelflow doctor [--json] [vault]`, exit 0/1),
  SETTINGS → BACKUP & HISTORY → `RUN DOCTOR` sheet, and MCP `doctor` tool all
  share one report: vault/settings/vaults.json readability, app socket, MCP
  handshake, backup folder + last zip validity, and a data-format marker
  (`format: md-v1`, note/link/data counts, parse errors, version). The app
  sheet's `RUN DOCTOR` and `PIXELFLOW_DOCTOR=1` open it.
- **10,000-note scale** — background signature watcher (`~0.5 s`) removes the
  blocking vault scan from the frame loop; dense graphs draw links as one
  mesh; synthetic 10k vault stays ≈ 13–15 ms/frame.
- **Task reminders** — overdue / due-today open tasks show as a sidebar strip
  (click to jump to the note) and a startup toast; refreshed after edits and
  at midnight.
- **Command palette (`Ctrl+K`)** — fuzzy search every command and every note
  (title/folder, subsequence friendly); `↑↓` select, `Enter` run/jump, `Esc`
  close.
- **Release guard** — 1,000-note `tests/smoke.rs` (open/rescan, data, tasks,
  doctor, backup/verify/restore, atomic save + history), `scripts/smoke.sh`,
  and GitHub Actions CI (Ubuntu, egui libs, `cargo test --locked` + release
  build) run before every release.
- **Distribution** — SHA-256 alongside every release asset, PKGBUILD in the
  source repo (`pkgrel=7`), a portable **AppImage** (`pixelflow-beta2.0-7-x86_64.AppImage`),
  uninstall and verification instructions in this README.
- 106 library tests + 44 binary tests + 1 smoke integration test pass.

### beta2.0-6

- Phase 7 release engineering: launcher polish, transfer semantics, MCP backup
  tools, packaging and the public release pipeline (see release notes).

## Upgrading

- **Arch package, Fedora RPM, or AppImage**: pick the format for your system.
  Vaults and settings (`~/.config/pixelflow/`) are shared.
- **beta2.5-1 → beta2.5-2**: install the updated package or replace the AppImage to receive beta update announcements. No vault migration is required.
- **beta2.4-2 → beta2.5-1**: install the updated package or replace the AppImage. No vault migration is required.
- **beta2.4-1 → beta2.4-2**: install the updated package or replace the AppImage. No vault migration is required.
- **beta2.3-1 → beta2.4-1**: install the updated package or replace the AppImage.
  No vault migration is required.
- **beta2.2-2 → beta2.3-1**: install the updated package or replace the AppImage.
  No vault migration is required.
- **beta2.2-1 → beta2.2-2**: install the updated package or replace the AppImage.
  No vault migration is required.
- **beta2.1-1 → beta2.2-1**: no manual migration. Open your vault as usual.
- **beta2.0-7 → beta2.1-1**: no manual steps. Existing notes open in Markdown
  preview by default; click `EDIT SOURCE` to edit. New notes open in the
  source editor. You can open a `.md` file directly from `OPEN VAULT...`, the
  file manager's **Open With** menu, drag-and-drop, or the command line. The
  data format is unchanged (`md-v1`).
- **beta2.0-5 → beta2.0-6**: no manual steps. Install the new package, start
  `pixelflow` and open your vault as usual — notes stay plain markdown.
- **beta2.0-6 → beta2.0-7**: no manual steps either. On first start the app
  shows the one-time WHAT'S NEW sheet, enables automatic daily backups (turn
  it off in SETTINGS → BACKUP & HISTORY if you prefer manual), and starts
  keeping note history in `.history/` plus 30-day trash. Old vaults, old
  settings files and old backups keep working; the data format is unchanged.
  Run `pixelflow doctor` after upgrading for a health check (format marker:
  `md-v1`).
- Downgrading is safe: files on disk stay plain markdown and folders like
  `.history/` and `.trash/` are simply ignored by older versions.
