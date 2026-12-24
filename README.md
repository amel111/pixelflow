# PIXELFLOW

![PIXELFLOW beta1.7](banner.png)

**beta1.7** · local-first desktop note graph for Linux · Arch Linux package

A local-first note graph that moves like a training run. Obsidian-style
markdown vault, wiki links, a full file manager, live data cells, a money
ledger and a living graph made of crisp square pixels — drawn in true black
with Departure Mono.

> This repository is the **public distribution**: the prebuilt Arch Linux
> package and documentation. The source code is not published here.

## Download & install

**Option A — direct package (from this repository):**

```sh
sudo pacman -U pixelflow-beta1.7-1-x86_64.pkg.tar.zst
```

**Option B — GitHub Releases:** download
`pixelflow-beta1.7-1-x86_64.pkg.tar.zst` from the
[Releases](https://github.com/amel111/pixelflow/releases) page, then:

```sh
sudo pacman -U ~/Downloads/pixelflow-beta1.7-1-x86_64.pkg.tar.zst
```

Requirements: Arch Linux `x86_64` with a Wayland or X11 desktop. Dependencies
(`glibc`, `gcc-libs`, `libx11`, `libxcursor`, `libxi`, `libxrandr`,
`libxkbcommon`, `wayland`, `libglvnd`, `mesa`) are pulled in by pacman.

After install, **PIXELFLOW** appears in your application menu with its icon,
or launch it from a terminal:

```sh
pixelflow                  # opens the launcher (recent vaults / new vault)
pixelflow ~/SomeFolder     # opens that vault directly
```

The launcher lists up to five recent vaults (filter, open, remove), can create
a new vault or a sample vault, and prompts to create `~/PixelflowVault` on
first run. Your notes are plain `.md` files in that folder — nothing is stored
anywhere else, no cloud, no account.

## Usage

- **Open notes**: click a note row in the sidebar or a node on the graph.
  The editor opens as a right-hand overlay and saves on every keystroke.
- **Wiki links**: write `[[Other Note]]` in a note to link it. `·` chips are
  existing notes; `+` chips are missing notes — click one to create the file.
  `IN` lists backlinks.
- **Move around the graph**: drag to pan, scroll or pinch to zoom, hover a
  node for its data tags, click a hollow square to create a missing note.
- **File manager**: the `FILES` sidebar is a full vault tree (see below).
- **Live data**: add a fenced ` ```data ` block to any note and values appear
  in the editor readout, on graph nodes and in the bottom DATA FEED strip.
- **Transfers**: click the `→` chip next to any data cell, then click a
  destination node, feed row or sidebar row. The destination receives a live
  `key = [[Source]]/source_key` path; choose rounding (`RAW` or 0–10 decimals).
- **Settings**: click `SET` or press `Ctrl+,` for the settings sidebar: motion,
  canvas, layout (including group title size), blocks (style, size, colour),
  data style/palette, startup and about.

### Controls

| Input | Action |
| --- | --- |
| drag | pan graph |
| scroll / pinch | zoom around pointer |
| click node / note row | open note (or finish a `[→]` transfer) |
| click folder row | select it; click again to collapse / expand |
| right-click note / folder | file-manager context menu |
| drag note row → folder | move the note into that folder |
| `Enter` / `Esc` in a sidebar prompt | confirm / cancel the prompt |
| click hollow node or `+` chip | create that note |
| click `→` chip | pick up a value to transfer |
| `F` | fit graph to view |
| `D` (not typing) | show / hide DATA FEED strip |
| `Space` (not typing) | pause / resume flow |
| `Ctrl+N` | new note in the selected folder |
| `F2` | rename the open note |
| `Ctrl+,` | open settings sidebar |
| `Ctrl+F` | focus search |
| `Esc` | cancel transfer / close editor / clear search |
| `Ctrl+S` | flush pending link refresh (files already autosave) |

## Features

### Launcher

- Opening PIXELFLOW without a folder shows the home screen: logo, filterable
  recent vaults, `NEW VAULT...`, `OPEN VAULT...`, `CREATE SAMPLE VAULT`, a
  detail card and a live pixel graph. Drag a folder onto the window to open it.
- Keys: `↑`/`↓` select, `Enter` open, `N` new, `O` open, `S` sample, `Delete`
  remove a recent, `/` filter, `Ctrl+,` settings, `Ctrl+Q` quit.
- `FILES` menu gains `◂ LAUNCHER / CHANGE VAULT`; `SHOW LAUNCHER ON STARTUP`
  is on by default and `PIXELFLOW_LAUNCHER=0` skips it. A folder argument on
  the command line always opens that vault directly.

### Vault & graph

- Plain `.md` folder vault; first run seeds `~/PixelflowVault` with linked
  notes and demo data notes (`Market Feed`, `Portfolio`, `Coffee Ledger`).
- Square nodes sized by link count; hollow squares are missing notes.
- Thin link lanes carry orange packets from a note to what it references.
- **Grouping**: notes are clustered into topic groups (`SMART` hybrid: folders
  seed groups, auto Louvain for unfiled root notes; `FOLDERS`; `AUTO`), with a
  collapsible bottom-left colour legend (click a row to hide/show a group),
  hover highlighting and clickable group headers that frame the group.
- Search (`Ctrl+F`) filters by note title **or folder path** and shows each
  match's folder.

### File manager

The `FILES` sidebar is a folder tree for the vault:

- Click the `FILES` header (`▾`) to open the **vault menu**: current vault
  name and path, `NEW VAULT...` (name + folder, default
  `~/PixelflowVaults/<name>`; creates the folder and starter notes),
  `OPEN VAULT...`, `RECENT VAULTS` (last five, current marked `●`; stored in
  `vaults.json` beside the settings file), `REVEAL FOLDER` and `RESCAN VAULT`.
  Outside click or `Esc` closes it. Switching vault resets the editor, search,
  transfer, data history and camera; the last vault reopens on next launch.
- `VAULT` root, nested folders first (with note counts for each folder and its
  subfolders), then notes at each level. Click a folder to select it; click
  again (or its chevron) to collapse / expand.
- `NOTE+` creates `Untitled N.md` in the selected folder and opens it; `DIR+`
  creates a folder through an inline prompt.
- Inline prompts for new folder, rename note, rename folder and delete
  confirmation (`Enter` commits, `Esc` cancels); errors stay visible and change
  nothing.
- Right-click a note: `OPEN`, `RENAME…` (`F2`), `DUPLICATE`, `MOVE TO…`,
  `COPY PATH`, `DELETE -> .TRASH…`, with path / words / bytes / age info.
- Right-click a folder (including `VAULT`): `NEW NOTE HERE`, `NEW FOLDER…`,
  `COLLAPSE` / `EXPAND`, `RENAME…`, `DELETE -> .TRASH…`.
- Drag a note row onto a folder row to move it.
- Deleted notes and folders go to `<vault>/.trash/` with a timestamp prefix —
  nothing is erased permanently.
- Renaming a note rewrites inbound `[[Old Title]]` links (including `|alias`
  and `#anchor`); renaming a folder moves the directory and updates the open
  note path.
- Status line above the footer shows the open note (`path · words · bytes ·
  age`) or the selected folder summary.

### Live data & transfers

Put a data block in any note:

````markdown
```data
# comments start with #
price = 67420.5
qty = 0.42
label = "BTC"
usd = round(price * qty)
```
````

- Each line is `key = expr`. Values are numbers or `"text"`. Keys are
  `[A-Za-z_][A-Za-z0-9_.]*`.
- Pull another note's value with a live path:
  `btc_usd = [[Market Feed]]/btc_usd`. When the source changes, the dependent
  note recomputes and packets flow from the source note back to the reader.
- Supported: `+ - * / %`, unary `-`, parentheses, `_` digit separators,
  scientific notation, string `+` concatenation, `abs`, `floor`, `ceil`,
  `sqrt`, `round(x [, digits])`, `min`, `max`, `sum`, `len`, and
  `sum_keys("prefix")` (sums every cell in the same note whose key starts with
  the prefix). Errors (divide-by-zero, bad syntax, missing notes/keys, cycles)
  show as `ERR: ...` instead of crashing.
- Editor shows a **DATA** readout with `← Note/key` paths for remote cells;
  graph nodes show up to two `key value` tags; the bottom **DATA FEED** strip
  lists every live cell and is clickable.
- **Transfer precision**: the `[→]` banner has `ROUND [RAW] [−] n [+]` to choose
  how many decimal places the destination keeps (0–10), writing
  `round([[Source]]/key, N)` or a plain path.
- **Data styles**: `STACK` (default), `PLANET`, `GAUGE`, `WAVE`, `TICKER`,
  `CARDS`, and `CLUSTER` (sections `IN` / `OUT` / `DERIVED` / `LINKED` /
  `VALUES` with dependency dots and elbow connectors). Data palettes: `LAVA`,
  `OCEAN`, `MONO`, `ROSE`, `AURORA`.

### Money & ledger

The vault ships with **Cash Ledger** (plus **Portfolio** and **Coffee Ledger**)
keeping incoming and outgoing funds as ordinary data cells:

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

- Record income as `in_N`, spending as `out_N`; `total_in`, `total_out` and
  `balance` update live. Optional descriptions live in `memo_in_N` /
  `memo_out_N`.
- Move amounts into other notes with the `[→]` transfer chip and its rounding
  stepper (or `decimals` in the MCP tools).

### Graph layouts & block styles

- **Layouts**: `RING` (default, one tight ring of blocks), `GROUPS` (square
  mapping: group cells with hub in the centre), `MIND MAP` (flower mind map:
  each group is a flower with its hub in the middle, link tree fanned around
  it and a header chip above, all ringed around the central root card), and
  `FLOWCHART` (trunk flow: root card on top, a central trunk drops through
  group columns left and right — up to three per row, more wrap into two
  balanced rows — hub at the top of each column with its tree stacked below
  and orthogonal buses). All are footprint-aware and collision-free, fit
  labels/tags/headers and ease between views over ~450 ms.
- **Block & path size**: sliders in settings scale blocks/footprints
  (0.6–1.8×) and links/tethers/packets/arrows (0.5–2.0×).
- **Block styles**: `PIXEL` (default square blocks), `RING`, `ORB`, `SPIRAL`,
  `CLOUD`, `STAR` — crisp square-particle shapes where every particle is a
  real datum of that note (links, data cells, hubs, core). Block palettes:
  `LAVA`, `ROSE`, `OCEAN`, `AURORA`, `MONO`.

### Settings

`SET` or `Ctrl+,` opens the settings sidebar: a full-height sheet on the right
with a category rail, scrollable pane and footer. Changes apply instantly and
save to `~/.config/pixelflow/settings.json`:

- **MOTION** — pause/resume, motion speed, packets.
- **CANVAS** — grid dots, key hints, editor width (32–52%).
- **DATA** — auto-open feed, default transfer rounding, data style + preview,
  data palette.
- **LAYOUT** — `RING`, `GROUPS`, `MIND MAP`, `FLOWCHART`, `SHOW GROUPS`
  toggle, `GROUP MODE` (`SMART` / `FOLDERS` / `AUTO`), and group title size
  (0.5–1.8×, default 0.78).
- **BLOCKS** — block style + live preview, block size, block colour (presets +
  picker; default bone `#e6e2d9`), path size and particle palette.
- **VAULT & ABOUT** — rescan vault, fit graph, reset defaults, vault path,
  settings path, version and shortcuts.

### MCP server (AI agents)

The package also installs `pixelflow-mcp`, an MCP server that reads and writes
the same vault and can drive the running app. Point any MCP client at
`/usr/bin/pixelflow-mcp` (optionally `PIXELFLOW_VAULT=/path/to/vault`).

Tools: `list_notes`, `read_note`, `search_notes`, `get_backlinks`, `get_graph`,
`get_data`, `set_data`, `transfer_data`, `record_funds`, `move_funds`,
`create_note`, `append_note`, `update_note`, `delete_note` (moves to `.trash/`,
needs `confirm:true`), `list_folders`, `create_folder`, `rename_folder`,
`delete_folder` (needs `confirm:true`), `rename_note`, `move_note`,
`duplicate_note`, `add_value` (make a new value; also a `+ VALUE` chip in the
app's DATA readout), `rename_data`, `delete_data`, `remove_transfer`,
`get_settings`, `update_settings`, `open_settings`, `fit_graph`, `set_zoom`,
`set_data_feed`, `screenshot`, `open_note`, `set_flow_paused`, `set_layout`
(now accepts `groups`), `list_groups`, `focus_group`, `app_status` — 38 tools
in total.

## Package contents

The `.pkg.tar.zst` package installs:

- `/usr/bin/pixelflow` — the desktop app
- `/usr/bin/pixelflow-mcp` — MCP server for AI agents
- `/usr/share/applications/pixelflow.desktop` — application menu entry
- `/usr/share/icons/hicolor/{16..512}x{16..512}/apps/pixelflow.png` and
  `scalable/apps/pixelflow.svg` — app icon (3×3 pixel mark on true black)
- `/usr/share/doc/pixelflow/README.md` — documentation

## Version

**beta1.7** — Arch package version `beta1.7-1` (package filename
`pixelflow-beta1.7-1-x86_64.pkg.tar.zst`). Launcher home screen, settings
sidebar, group title size (smaller default 0.78) and block colour.

---

PIXELFLOW · local-first · true black · Departure Mono · built for Arch Linux
