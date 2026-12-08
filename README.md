<div align="center">

# 🪞 herdr-clone-layout

**Every new workspace opens looking like the one you just left.**

No config file, no templates to maintain — the layout you're already
working in *is* the template.

[Install](#install) · [How it works](#how-it-works) ·
[Manual duplicate](#manual-duplicate) ·
[Why geometry, and apps only if you ask](#why-geometry-and-apps-only-if-you-ask) ·
[Reference](#reference)

</div>

herdr-clone-layout is a [herdr](https://herdr.dev) plugin. Create a workspace or
a worktree — from the CLI *or* the herdr TUI — and it opens with the **same tabs**
(labels and order) and the **same pane splits** (directions and ratios) as the
workspace you were just in. A worktree gets the **same pane directories** too,
read off its own checkout.

- **Zero configuration.** Nothing to declare. Rearrange your panes today and
  tomorrow's worktrees follow along automatically.
- **Workspaces and worktrees both get a choice.** Whichever you create, if you're
  looking at it you get a popup first: clone the layout, clone it into another
  directory, or open it empty. One built in the background follows your last
  answer silently, since nobody's there to ask.
- **A worktree's panes keep their directories.** A worktree is the same tree
  under a different root, so a pane in `repo/product/dashboard` opens in
  `worktree/product/dashboard` — not at the top of the checkout. Panes that were
  outside the repo stay where they were.
- **The apps come with it.** Each pane reopens whatever it was running — your
  editor, your dev server, your agent. Untick the box to get bare shells
  instead.
- **"Open empty" sticks.** Pick it in the popup and nothing is cloned into that
  workspace or any background one after it, and the next popup opens on it,
  until you pick a clone again.
- **CLI and TUI both covered.** The two creation paths emit different events;
  the plugin subscribes to all of them and dedupes, so a layout is built exactly
  once.
- **New workspaces only.** It builds into a brand-new workspace and never
  touches one you've already arranged — including one you've since closed the
  tabs in. Emptying a workspace out doesn't make it a clone target again.
- **Never steals focus.** A workspace created in the background is built in the
  background.
- **Just the herdr CLI underneath.** The result is ordinary tabs and panes —
  nothing proprietary to unwind.

  <img width="1194" height="702" alt="07-31-2026-12:32:58" src="https://github.com/user-attachments/assets/4aca4a1f-6e62-4107-b3f4-523e094294ae" />

## Install

Requires **herdr ≥ 0.7.0** and **[jq](https://jqlang.github.io/jq/)** on your `PATH`.

```sh
herdr plugin install danilolucasmd/herdr-clone-layout
```

<details>
<summary>Local development / pinning / non-interactive</summary>

```sh
# live edits from a clone
git clone https://github.com/danilolucasmd/herdr-clone-layout.git
herdr plugin link ./herdr-clone-layout

# pin a release with --ref, or install non-interactively with --yes
herdr plugin install danilolucasmd/herdr-clone-layout --ref <tag> --yes
```

`herdr plugin link` talks to a **running** herdr server, so launch herdr first.

</details>

That's the whole setup. Arrange a workspace the way you like it, then create a
worktree — the new one comes up already arranged.

## The dialog

Create a workspace (`prefix+shift+n`) or a worktree (`prefix+shift+g`) and, once
you're looking at it, it opens with a popup:

```
  new workspace

  > clone current layout
      the same tabs and splits as ~/Code/herdr-clone-layout

    panes open in
    ~/Code/herdr-clone-layout

    open empty
      one tab and one shell, nothing cloned

    options
    [x] reopen the apps each pane was running
        [x] including agents

  ^ v switch    enter confirm    esc cancel
```

Three answers and two switches. The **answer rows** are what **Enter** confirms;
the **checkboxes** decide *what a clone copies*, and stay ticked the way you
leave them.

- **Enter**: clone the layout, exactly as the plugin has always done.
- **Down**, then edit the path and **Enter**: the same tabs and splits, but
  every pane spawned in that directory instead. `~` works, the path must exist,
  and it's pre-filled with the directory of the workspace you came from, so
  confirming it unchanged lands you in the same place as the first option.
- **Down** twice, then **Enter**: open empty. See
  [Opening empty](#opening-empty).
- **Space**, on a box: tick or untick it. **Enter** from a box confirms the
  answer the popup opened on, which stays bold while you're down there.
- **Esc** — you didn't want this one after all: the new workspace is **closed**,
  not left behind empty. Ctrl-D does the same. See
  [Cancelling](#cancelling).

Typing jumps straight to the path field. **Tab** completes what's in it against
the directories on disk; **Backspace** deletes a character, **Ctrl-Backspace** a
word, **Ctrl-W** a whole path segment, and **Ctrl-U** clears it. Space belongs to
the row it's standing on: it toggles a box, types a space in the path field, and
does nothing on the other rows.

### A worktree's popup

It's the same popup, titled `new worktree`, minus the directory row:

```
  new worktree

  > clone current layout
      the same tabs, splits and pane directories as ~/Code/herdr-clone-layout

    open empty
      one tab and one shell, nothing cloned

    options
    [x] reopen the apps each pane was running
        [x] including agents

  ^ v switch    enter confirm    esc cancel
```

A worktree is a checkout of its own, made where it was made, and the layout worth
having in it is the one you came from — with its panes in the checkout, like the
branch you just left. Opening them somewhere else is a question about a new
workspace, not about a worktree, so it isn't asked here: **Enter** clones, and
open empty and the boxes are all there is left to decide. Typing a path does nothing, since
there's no field for it to go in.

Its panes come over in the directories they were in, named against the new
checkout — see [Pane directories in a worktree](#pane-directories-in-a-worktree).

The other difference is [cancelling](#cancelling): a worktree is never thrown
away.

### Pane directories in a worktree

A worktree is the same tree under a different root, so a pane's directory means
the same thing in both — one level down from `repo` or one level down from
`worktree`. Every pane of a worktree's clone opens in the directory its source
pane was in, named against the new checkout:

```
  ~/Code/credit_card                    ~/.herdr/worktrees/credit_card/fix-totals
  ┌──────────────────┬──────────────┐   ┌──────────────────┬──────────────┐
  │ product/dashboard│ (repo root)  ├──►│ product/dashboard│ (repo root)  │
  ├──────────────────┴──────────────┤   ├──────────────────┴──────────────┤
  │ src/components                  │   │ src/components                  │
  └─────────────────────────────────┘   └─────────────────────────────────┘
```

The rules, in full:

- **Only a new linked worktree** is treated this way, and only when the workspace
  it was cloned from is a checkout of the **same repository** — that is the one
  case where both directories are known to hold the same tree. A plain new
  workspace's panes inherit its own directory, as they always have.
- **A pane outside the checkout keeps the directory it had.** Notes in `$HOME`, a
  second repository: none of that is part of the tree being copied, so it is left
  exactly where it was rather than mapped onto a path in the new checkout.
- **A directory the new checkout doesn't have opens as deep as it can.** An
  ignored build directory, or one that only exists on the branch you came from,
  falls back to the nearest parent that does exist — never above the checkout
  itself. A pane opened a level up beats a pane that fails to open.
- **Symlinks don't hide the checkout.** A pane whose directory reaches the
  checkout through a symlink is still recognised as being inside it, so it crosses
  over rather than being left behind in the checkout it came from.
- **A directory you type into the popup still wins.** That row is a
  new-workspace question, and choosing a directory means *every* pane opens there
  — see [The dialog](#the-dialog).

Because a pane can't be respawned somewhere else once it exists, a first pane
that belongs in a subdirectory means every tab is created fresh and the
workspace's original root tab is closed. A first pane that belongs at the top of
the checkout is already where it should be, so that tab is reused and renamed as
before.

### Reopening the apps

With the box ticked, every pane in the clone reopens the command the pane
it was cloned from was running:

```
  source workspace              new workspace
  ┌───────────┬──────────┐      ┌───────────┬──────────┐
  │ nvim .    │ (prompt) │  ──► │ nvim .    │ (prompt) │
  ├───────────┴──────────┤      ├───────────┴──────────┤
  │ pnpm run dev         │      │ pnpm run dev         │
  └──────────────────────┘      └──────────────────────┘
```

herdr can't start a pane *on* a command — `pane split` and `tab create` only take
a directory — so each pane is created as a shell and the command is typed into it
with `herdr pane run`. What gets typed is the pane's real command line, read from
`herdr pane process-info`: the leader of the foreground process group, which is
the command you started rather than the children it went on to fork. A pane
sitting at its shell prompt contributes nothing and is left as a shell.

Source and clone have the same geometry, so their panes pair off by position —
top-to-bottom, then left-to-right. If a tab somehow comes out with a different
number of panes, that tab reopens nothing rather than risk typing a command into
the wrong pane.

**Agents are their own box.** A pane herdr has detected an agent in (Claude,
Codex, and the rest; the snapshot's `agent` field) reopens only while *including
agents* is ticked. Untick it to bring back your editor and dev server but leave
the agent panes as bare shells, so a clone never starts a fresh agent you didn't
ask for. It does nothing while the apps box is unticked.

**This runs your commands again.** A second dev server will fight the first for
its port, and an agent pane starts a fresh agent. Untick the box for bare shells
— see [Why geometry, and apps only if you ask](#why-geometry-and-apps-only-if-you-ask).

### Opening empty

Go **down** to *open empty* and **Enter**: the new workspace stays exactly as
herdr opened it, one tab and one shell.

The answer sticks. Every workspace *and worktree* created in the background
afterwards is left alone too, and the next popup opens with the cursor on *open
empty*, so **Enter** repeats it. Pick either clone answer in a later popup and
cloning is back on for everything. It's remembered in the plugin's state dir
(`clone-enabled`), so it survives restarts.

The [manual duplicate](#manual-duplicate) keeps working after an
*open empty*: invoking it *is* the answer to the question. (It does respect the
apps box, which is about what a clone copies rather than whether to make one.)

Only **Enter** writes the answers down, the box included. Pressing **Esc** after
toggling the box changes nothing.

### Cancelling

**Esc** (or **Ctrl-D**) means you didn't want the new workspace after all, so the
plugin closes it for you instead of leaving an empty workspace lying around.
herdr moves you to another workspace as it goes.

**A worktree is never closed this way.** It's a git checkout on disk with a branch
of its own; a dismissed popup is nowhere near reason enough to remove one, so it
stays with bare shells in it. If you do want it gone, that's herdr's job —
`remove_worktree` (unbound by default) or `herdr worktree remove --workspace <id>`.

Otherwise it only closes the workspace it was asked about, and only while that
workspace is still the empty thing it was asked about. The popup doesn't hold the
keyboard hostage — you can switch away, do something in the new workspace and
come back — so before closing it checks that the workspace still has one tab and
one pane, and that the pane isn't running anything. If any of that has changed
it's kept, and the log says why:

```
dialog: cancelled for w7
dialog: w7 is running nvim ., keeping it
```

Anything that survives being cancelled is recorded as settled, so focusing it
later doesn't ask the same question again — it's still one tab and one pane, which
is all "new" means to the hook.

A popup that ends any other way — killed, or its herdr going away — closes
nothing either. Only an explicit cancel does.

The popup only appears when you're actually looking at the new workspace or
worktree. One created in the background — a scripted `herdr workspace create` or
`herdr worktree create`, or the `apply` action below — clones without asking,
since there's nobody there to answer.

## How it works

herdr creates workspaces two different ways, and they emit different events:

| You create a workspace via… | herdr emits to plugins |
| --- | --- |
| `herdr worktree create` / `herdr workspace create` (CLI) | `worktree.created` **and** `workspace.created` |
| the **TUI** "new worktree / workspace" (in-app) | **only** `workspace.focused` (it focuses the new one on creation) |

So the hook listens for all three. On any of them it:

1. Reads the live session snapshot (`herdr api snapshot`).
2. Bails unless the workspace is **new**. Two things have to hold: it must be
   *fresh* — exactly 1 tab and 1 pane — and it must never have held a layout
   before. Freshness alone isn't enough, because a workspace you've closed all
   your tabs in looks exactly like one herdr just made; without the second test,
   closing tabs down to the last one would put the whole layout straight back.
   So every workspace seen holding more than one tab or pane is remembered, and
   is never cloned into again. Ids of closed workspaces are forgotten, so a
   recycled workspace id counts as new.
3. Picks the **source**: the currently-focused workspace, or — when the new one
   already has focus (the TUI path) — the most recent *other* workspace from a
   short focus history. Only a workspace with more than one tab or pane
   qualifies.
4. Takes an **atomic claim** on the new workspace id, so overlapping events
   can't clone it twice.
5. Decides whether to **ask**. Anything you aren't looking at is cloned right
   away, or skipped entirely if the popup was last answered with *open empty*:
   those paths show nothing, so the remembered answer is the only answer there
   is. Whatever *is* on screen opens the popup, which takes over the claim and
   does the cloning itself once you answer — a hook that sat waiting for a
   keypress would be blocking herdr the whole time. A new worktree fires all
   three events within a couple of milliseconds, so whichever handler wins the
   claim gives the focus a moment to settle and re-reads the snapshot before
   deciding; otherwise the popup would appear or not depending on which event
   got there first.
6. Reconstructs the source's split tree from the snapshot's pane/split
   rectangles, linearizes it into ordered split steps, and replays them with
   `herdr tab create` / `herdr pane split`. For a worktree, each step is given
   the `--cwd` its source pane was in, measured against the checkout that pane
   belonged to and read off the new one.
7. With the apps box ticked, reads each source tab's pane commands from
   `herdr pane process-info` before rebuilding it, then types them into the
   rebuilt panes with `herdr pane run`, pairing the two tabs' panes by position.

```
 new workspace (CLI or TUI) ──► clone-layout event hook
        ▼
   snapshot ─► new? ─► pick source ─► claim ─► ask? ─► plan.jq ─► replay
        │                                       │                   │
        │                                not focused ──────────────►┤
        └── not new / no source / already claimed ─► no-op          ▼
                                            tab 0  → reuse + rename the root tab
                                            tab N  → herdr tab create --label
                                            step   → herdr pane split --direction --ratio
```

With a directory chosen — or a first pane that belongs in a subdirectory of a
worktree — tab 0 is created fresh like the rest and the workspace's original root
tab is closed: that pane is already running in the workspace's own directory and
can't be respawned somewhere else.

The geometry analysis lives in [`lib/plan.jq`](./lib/plan.jq): herdr reports each
pane and split as a rectangle, and the plan rebuilds the binary split tree from
those rectangles, then flattens it into steps like *"split handle 0 to the right
at 0.65; the pane that creates becomes handle 1"*. It also names the source pane
each handle stands for, which is what lets a handle be given the directory its
own pane was in. It's the part with real logic,
so it has [tests](#development).

## Manual duplicate

The `apply` action creates a new workspace and duplicates the current one's
layout into it. From the CLI:

```sh
herdr plugin action invoke apply --plugin herdr-clone-layout
```

To put it on a key, bind it in your own `~/.config/herdr/config.toml`. herdr does
not read key bindings from a plugin's manifest, so this part is yours:

```toml
[[keys.command]]
key = "prefix+shift+d"
type = "plugin_action"
command = "herdr-clone-layout.apply"
description = "duplicate workspace layout into a new workspace"
```

Run `herdr server reload-config` or restart herdr to pick it up. Any key works:
change `key` above.

## Why geometry, and apps only if you ask

Tab labels and split geometry are always cloned. Whether the commands come with
them is the checkbox's call, and it's worth knowing what you're choosing
between.

The panes in a working layout are usually a coding agent, an editor, a dev
server, a log tail. Relaunching those in a brand-new worktree is sometimes
exactly what you want — the same four tools, pointed at the new branch, without
setting them up by hand. It's also sometimes redundant or destructive: a second
dev server fights the first for its port, a log tail follows a file the new
worktree doesn't have yet, and an agent pane starts a *fresh agent* that will
happily begin work you didn't ask for (and spend tokens doing it).

The box is ticked out of the box, so a clone is a working copy of what you had.
Untick it and panes open as bare shells — the layout without the launch — which
is the safer default if your panes tend to hold agents or servers.

Either way, nothing is *re*-attached: a reopened command is a new process, not
the old one moved. And nothing is replayed from a declarative config — if that's
what you want, see
[herdr-plugin-workspace-manager](https://github.com/razajamil/herdr-plugin-workspace-manager).

---

# Reference

## What gets cloned

| Cloned | Not cloned |
| --- | --- |
| Tab labels and their order | Pane titles |
| Pane split directions (`right` / `down`) | Working directories, *except* in a worktree — a new workspace's panes start in its own cwd ([details](#pane-directories-in-a-worktree)) |
| Pane split ratios | Which pane/tab was focused (the first tab is shown) |
| The command each pane was running, *with the box ticked* | Scrollback, environment, and anything else a process was holding: a reopened command is a new process |

## Environment variables

| Var | Default | Purpose |
| --- | --- | --- |
| `HERDR_CLONE_LAYOUT_LOG` | `1` | Set to `0` to disable the activity log. |
| `HERDR_PLUGIN_STATE_DIR` | set by herdr | Where the focus history, populated-workspace history, claims, the remembered answers (`clone-enabled` for clone vs. open empty, `reopen-apps` and `reopen-agents` for the boxes), and the log live. Falls back to `$XDG_STATE_HOME/herdr-clone-layout`. |
| `HERDR_PLUGIN_ROOT` | set by herdr | Plugin checkout root; falls back to the script's own directory. |
| `HERDR_BIN_PATH` | `herdr` | The herdr binary to drive. |

## Troubleshooting

The hook runs headless, so it logs what it decided:

```sh
tail -f ~/.local/state/herdr/plugins/herdr-clone-layout/clone-layout.log
```

Lines look like `clone w1 -> w7 (4 tabs)`, or a reason it did nothing
(`w7 not fresh, skip`, `w7 has held a layout before, skip`, `no source to clone
for w7`, `last answer was open empty, leaving w7 alone`). Every command it reopens is
logged as it is typed — `reopen in w9:p3: pnpm run dev` — or `not reopening in
w9:t2: 2 panes for 3 commands` when a tab came out the wrong shape. The dialog
logs its own decision too — `prompt for w7`, then `dialog: clone w1 -> w7 in
/some/dir`, `dialog: open empty, leaving w7 as it is`, or `dialog: cancelled for
w7` followed by either `dialog: closing w7` or the reason it was kept. herdr's
own plugin log is also worth a look:

```sh
herdr plugin log list --plugin herdr-clone-layout
```

The log is trimmed to its last 500 lines on each run.

## Notes & limitations

- **Only genuinely new workspaces are populated.** A workspace that already has
  more than one tab or pane is left alone — including after a restart that
  restores your session — and so is one that used to, however few tabs you've
  left in it since.
- **A zoomed tab clones as a single pane.** herdr reports the zoomed pane as
  filling the tab, so that's the geometry the plugin sees. Unzoom before cloning
  if you want the full split arrangement.
- **Splits are rebuilt, not pixel-copied.** Ratios come back exactly as reported,
  but herdr rounds to whole cells, so a rebuilt pane can land a cell off in a
  differently-sized window.
- **Additive.** The plugin builds panes and never tears them down. The one
  exception is the workspace's original root tab, closed when you pick a
  directory, because its pane can't be moved there.
- **Tab completes on the path field, and moves between rows everywhere else.**
  Only directories are offered — a directory is the only answer the field takes,
  so a file that matches is skipped. One match is filled in whole with a trailing
  slash, so the next Tab walks into it; several fill in as far as they agree and
  are then named under the field; none leaves what you typed exactly as it is and
  says so. Since Tab is completion there, that row is the one row Tab won't move
  you off — the arrow keys still do, and the hints under the field say which Tab
  you're getting.
- **The dialog edits at the end of the line.** Backspace by character,
  Ctrl-Backspace (or Alt-Backspace) by word, Ctrl-W by path segment, and Ctrl-U
  to start over; there's no cursor to move mid-path. A word ends at anything that
  isn't a letter or a digit, the way a shell's backward-kill-word does, so
  `~/test-test` goes to `~/test-`, then `~/`, then empty — while one Ctrl-W takes
  `test-test` whole. Ctrl-Backspace works because a terminal sends `010` for it
  and `0177` for a plain backspace; a terminal configured the other way round,
  sending `010` unmodified, deletes a word at a time here.
- **"Open empty" is remembered for that workspace too.** It keeps the workspace
  but settles it, so switching back to it later
  doesn't reopen the popup. Esc settles it the same way whenever the workspace
  survives — a worktree, or one that isn't empty any more.
- **A worktree's popup only appears if herdr put you in it.** The in-app
  `prefix+shift+g` focuses the new worktree, so you get asked. A scripted
  `herdr worktree create` doesn't focus it, so it clones silently on the
  remembered answers, exactly as it did before.
- **A reopened command runs where the pane opens, not where it ran.** Panes start
  in the new workspace's directory (or the one you typed), so a command that was
  running in a subdirectory — `pnpm run dev` in `apps/web` — comes back at the
  top of the new one. The pane's directory isn't cloned; only the command is.
- **The command is the process's, not your keystrokes.** `pnpm run dev` reads
  back from the process table as `node /usr/bin/pnpm run dev`, which re-runs the
  same thing but doesn't look like what you typed. Shell built-ins, aliases and
  functions leave no process behind at all, so a pane running one reopens as a
  bare shell.
- **The commands are read once,** just before each tab is rebuilt — a command
  started in the source workspace after that isn't seen.

## Trust & security

A herdr plugin is ordinary code that runs on your machine with your environment
and can drive the full herdr CLI. This one calls `herdr api snapshot`, `herdr tab
create/rename/focus/close`, `herdr pane split/process-info/run`, `herdr workspace
create/focus/close`, and `herdr plugin pane open` for the popup. The one thing it
closes is a workspace you just cancelled out of, and only while it is still
empty. It's ~800 lines of
POSIX sh plus a jq program; read them.

**With the apps box ticked it does run commands of yours** — the ones your own
panes were already running, read from `herdr pane process-info` and typed back
into the new panes with `herdr pane run`. It never invents a command, and it
never runs anything when the box is unticked. Every command it types is in the
log.

## Development

```sh
./tests/run.sh          # every fixture
./tests/run.sh grid     # fixtures matching "grid"
./tests/known.sh        # the "new workspace or merely emptied?" guard
./tests/prompt.sh       # who gets asked, how paths are read, the remembered answers
./tests/keys.sh         # the popup driven by its own keys
./tests/apps.sh         # reading pane commands back, and where they get typed
./tests/dirs.sh         # carrying pane directories across to a new checkout
```

`run.sh` covers `lib/plan.jq` — the snapshot-geometry analysis — against fixtures
in [`tests/fixtures/`](./tests/fixtures), each carrying a snapshot and the plan it
should produce. `keys.sh` runs the real popup with its keys on stdin, and it and
`apps.sh` use a stub herdr in place of a session — one that answers
`pane process-info` from fixtures and records every `pane run`. All five need
nothing but `jq`: no herdr server, no terminal, nothing to clean up, so they run
in CI.

Adding a case is one JSON file with `name`, `ws`, `snapshot`, and `expected`.
To capture a real layout to build one from:

```sh
herdr api snapshot | jq '.result.snapshot | {tabs, layouts}'
```

The repo carries the `herdr-plugin` GitHub topic, which is what lists it in the
herdr marketplace.

## License

[MIT](./LICENSE) © Danilo de Lucas
