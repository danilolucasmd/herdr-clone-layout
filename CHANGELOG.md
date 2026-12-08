# Changelog

All notable changes to this project are documented here. The format follows
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and this project
adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [0.10.1]

### Fixed

- **`prefix+shift+d` did nothing.** herdr ignores `[[keys.command]]` in a plugin manifest, so the manual duplicate's binding never registered. It is gone from the manifest, and the README's [Manual duplicate](README.md#manual-duplicate) section now shows the binding to add to your own `config.toml`.

## [0.10.0]

### Added

- **Agent panes can be left out of reopening apps.** A new *including agents* box sits under *reopen the apps each pane was running*. Untick it and any pane herdr has detected an agent in (the snapshot's `agent` field) is rebuilt as a bare shell while the rest of the panes still reopen their commands, so a clone never starts a fresh agent you didn't ask for. It starts ticked, so nothing changes until you untick it, and it is remembered in the state dir (`reopen-agents`) like the other box. The log names each agent it skips. The popup is a row taller to fit.

## [0.9.0]

### Changed

- **"Open empty" is an answer of its own.** The *clone layouts into new workspaces* checkbox is gone; the popup now offers *open empty* as a row beside *clone current layout* and *panes open in*, and Enter on it leaves the new workspace as herdr opened it. It is remembered the way the box was (`clone-enabled`): background workspaces and worktrees stay empty after it, and the next popup opens with the cursor on it, until a clone answer is picked again. The *reopen apps* box is the only option left, and Enter from it confirms the answer the popup opened on. The popup is a row taller to fit.

## [0.8.0]

### Added

- **A worktree's panes open in the directories they were in.** A worktree is the
  same tree under a different root, so a pane in `repo/product/dashboard` belongs
  in `worktree/product/dashboard` — but a pane inherits the workspace's own
  directory, so every one of them used to land at the top of the checkout and had
  to be walked back down by hand. Each pane's directory is now measured against
  the checkout it was cloned from and read off the new one. A pane that was
  outside that checkout — notes in `$HOME`, a second repository — keeps the
  directory it had, since it is not part of the tree being copied. A directory the
  new checkout does not have, an ignored build directory or one that only exists
  on the branch you came from, opens as deep as it can instead: the nearest parent
  that is there, never above the checkout, because a pane opened a level up beats
  a pane that fails to open. A directory reached through a symlink still counts as
  inside the checkout, so it crosses over rather than being left behind in the one
  it came from.

  Only a new *linked worktree* is treated this way, and only when the workspace it
  was cloned from is a checkout of the same repository: that is the one case where
  the two directories are known to hold the same tree. A plain new workspace's
  panes inherit its directory exactly as before, and a directory typed into the
  popup still puts every pane in it — choosing one is what that row is for.

### Changed

- **A worktree's popup says what it clones.** The line under `clone current
  layout` read `the same tabs and splits as <dir>`, which is now half the story
  there: it reads `the same tabs, splits and pane directories as <dir>`. A plain
  new workspace's popup is unchanged.
- **`lib/plan.jq` reports which source pane each handle stands for.** The plan
  described the shape of a tab and nothing about what filled it, so there was no
  way to ask where a given pane in it had been sitting. Each tab entry now carries
  a `panes` map from handle to source pane id, alongside the split steps it
  already had. Geometry is still all the plan decides — the map is identity, not
  behaviour.

## [0.7.0]

### Added

- **Tab completes the popup's directory field.** It completes against the
  directories on disk — only directories, since that is the only answer the field
  takes, so a file whose name matches is passed over. One match is filled in
  whole with the slash that takes the next Tab into it; several fill in as far as
  they agree and are then named under the field; none leaves what was typed
  untouched and says so. Tab still moves between rows from every other row, but
  not from that one: completion is what the key is for in a field, the arrow keys
  still leave it, and the hint line under it says which Tab is on offer.
- **Ctrl-Backspace deletes a word in the popup's directory field.** A terminal
  sends `0177` for backspace and `010` for ctrl-backspace, but the dialog treated
  the two bytes as the same key and deleted one character either way — so the
  modifier did nothing here while working everywhere else in the terminal. `010`
  now deletes backwards a word at a time, the way a shell's backward-kill-word
  does: any punctuation at the end goes first, then the run of letters and digits
  in front of it, so `~/test-test` becomes `~/test-`, then `~/`. Alt-Backspace
  (`ESC` `0177`) is the same key. Plain backspace still deletes a character, and
  Ctrl-W still takes a whole path segment — `test-test` and its slash in one
  press. A terminal configured to send `010` for an unmodified backspace deletes
  a word at a time in this field.

## [0.6.0]

### Changed

- **A worktree's popup no longer offers a directory for its panes.** A worktree
  is a checkout of its own, made where it was made, and the layout worth having
  in it is the one you came from — panes in the checkout, like the branch you
  just left. Opening them somewhere else is a question about a new workspace, so
  the `panes open in` row is gone from `new worktree`: the two checkboxes move up
  a row, Enter clones as-is from any of them, and typing a path does nothing
  since there's no field to type it into. A new workspace's popup is unchanged.

## [0.5.2]

### Fixed

- **The layout was sometimes cloned before you answered the popup.** Claims for
  workspaces that no longer exist are swept on every pass, but "no longer exists"
  was decided from the snapshot the sweeping hook happened to be carrying. Hooks
  run concurrently and each reads its own, so a workspace created a moment ago is
  missing from the snapshot a hook that started first is holding — and it dropped
  a claim that was very much alive. That handed the same new workspace to a
  second hook, whose `plugin pane open` failed because the first one's popup was
  already up, so it fell through to cloning directly: the layout appeared behind
  the popup before you had answered it, and cancelling could no longer undo it
  ("is not empty any more, keeping it"). A claim is now only swept once it is old
  enough that no build could still be behind it, so a live one is never taken
  away.

## [0.5.1]

### Fixed

- Shellcheck failure in CI. `tests/apps.sh` piped `cat` into `tr`, which is
  SC2002 — a style warning that shellcheck 0.9.0 (what the runner installs)
  reports and newer versions no longer do by default, so it passed locally and
  failed on push. The file is read with a redirect now.

## [0.5.0]

### Added

- **New worktrees get the popup too.** Creating one with `prefix+shift+g` now
  asks the same question a new workspace does, titled `new worktree`, with the
  directory row already on the worktree's checkout — so confirming it unchanged
  does exactly what a worktree did when it was never asked. The point is the two
  checkboxes: a worktree's directory was settled when you created it, but what
  the clone copies wasn't, and the popup is the only place to change it. A
  worktree created in the background still clones silently on the remembered
  answers, since herdr doesn't focus one and there's nobody to answer.

### Changed

- Cancelling never removes a worktree. It's a git checkout on disk with a branch
  of its own, so unlike an empty new workspace it stays, with bare shells in it.
  Anything that survives a cancel is now recorded as settled, so focusing it
  later doesn't ask the same question again.

### Fixed

- Stop the activity log from being truncated by its own trimming. Three hooks
  fire at once for a new worktree and all trimmed through one shared temp path,
  so their writes interleaved and the winner of the race moved a truncated log
  into place — with `mv: cannot stat` from the losers in herdr's plugin log.
- Decide whether to ask about a new worktree only after its focus has settled.
  Its three events arrive within a couple of milliseconds of each other, so
  whichever won the claim could read a snapshot from before the focus landed and
  clone silently instead of asking.

## [0.4.1]

### Changed

- **Esc closes the new workspace** instead of leaving it behind empty: cancelling
  the popup now undoes the whole thing, and herdr moves you to another workspace
  as it goes. Ctrl-D does the same. It only closes the workspace it was asked
  about, and only while that workspace still has the one tab and one pane it was
  asked about and nothing running in it — the popup doesn't hold the keyboard,
  so anything you put in there in the meantime keeps it alive, with the reason
  logged.

### Fixed

- Drop claims left behind by a workspace that no longer exists. A popup whose
  workspace is closed from somewhere else is orphaned rather than signalled, so
  its trap never runs and its claim stayed forever; since herdr recycles short
  workspace ids, that claim would silently stop the next workspace given the same
  id from ever being cloned into.

## [0.4.0]

### Added

- A **second checkbox** below the first — `[x] reopen the apps each pane was
  running` — and with it the end of geometry-only cloning. Ticked, every pane in
  the clone reopens the command the pane it was cloned from was running: herdr
  cannot start a pane *on* a command, so the pane is created as a shell and the
  command is typed into it with `herdr pane run`. The command is the pane's real
  one, read from `herdr pane process-info` — the foreground process group leader,
  not the children it forked — and a pane at its shell prompt stays a shell.
  Source and clone have the same geometry, so their panes pair off by position; a
  tab that comes out with a different number of panes reopens nothing rather than
  type a command into the wrong pane. Remembered like the first box, and it
  applies to worktrees and `prefix+shift+d` too.
- **This box starts ticked**, so out of the box a clone now re-runs your
  commands: a second dev server will fight the first for its port, and an agent
  pane starts a fresh agent. Untick it for the old bare-shell behaviour.
- `tests/apps.sh`, covering the command reading and the pane pairing against a
  stub herdr that answers `pane process-info` from fixtures and records every
  `pane run`.

## [0.3.0]

### Added

- A **checkbox** on the popup's last row — `[x] clone layouts into new
  workspaces` — turning the plugin off. The two rows above it still decide where
  the panes open; the box decides whether anything is cloned at all. Go down to
  it, Space to untick, back up to either directory answer, and Enter now leaves
  the new workspace exactly as herdr opened it. The answer is remembered in the
  state dir (`clone-enabled`), so it outlives the popup and a restart: while it
  is unticked nothing is cloned into any new workspace or worktree, including the
  paths that never showed a popup. The popup still opens for a plain new
  workspace, since that is where the box is; Space and Enter put everything back.
  `prefix+shift+d` is unaffected either way — invoking it is itself the answer.
  Only Enter writes the answer down, so toggling the box and pressing Esc cancels
  that too.
- `tests/keys.sh`, driving the popup through its own key handling — the keys
  arrive on stdin and a stub herdr stands in for the session, so it needs no
  terminal and runs in CI alongside the rest.

## [0.2.0]

### Added

- A popup when you create a plain workspace, offering either the layout as-is or
  the same layout with every pane opened in a directory you type. It starts on
  "clone current layout", and the directory field is pre-filled with the
  directory of the workspace you came from, so Enter either way gives you what
  the plugin did before. Esc leaves the new workspace bare.
- Worktrees are unaffected: a new worktree already had its directory chosen when
  it was created, so it still clones straight away with no dialog. Workspaces
  built in the background (scripted `herdr workspace create`) also clone without
  asking, since there's nobody at the keyboard to answer.

### Fixed

- Clone tabs in tab-bar display order instead of `.number` order. A tab keeps
  its `.number` when you drag it to a new position, so manually reordering the
  tabs in a workspace had no effect on the clone — the new workspace came out in
  the order the tabs were originally created in.
- Stop re-cloning a workspace whose tabs you have just closed. "1 tab and 1
  pane" was the test for a brand-new workspace, but a workspace you have emptied
  out looks identical, so closing tabs down to the last one put the whole layout
  straight back. Workspaces that have held a layout are now remembered and never
  cloned into again.
- `apply` no longer risks stacking a second copy of the layout on top of the one
  the `workspace.created` / `workspace.focused` hooks build for the same new
  workspace.
- A failed or empty snapshot is no longer read as "every workspace was closed".

## [0.1.0] — Unreleased

First public release.

### Added

- Clone the tab layout (labels + order) and pane-split geometry (directions +
  ratios) of the previously-focused workspace into every newly created
  workspace or worktree.
- Covers both creation paths: the CLI (`worktree.created` / `workspace.created`)
  and the herdr TUI (`workspace.focused` only), deduped with an atomic claim so
  a layout is built exactly once.
- `apply` action and a `prefix+shift+d` keybinding to duplicate the current
  workspace's layout into a new workspace on demand.
- Activity log with a 500-line cap, silenced with `HERDR_CLONE_LAYOUT_LOG=0`.
- Offline fixture tests for the snapshot-geometry analysis (`./tests/run.sh`).

[0.7.0]: https://github.com/danilolucasmd/herdr-clone-layout/releases/tag/v0.7.0
[0.6.0]: https://github.com/danilolucasmd/herdr-clone-layout/releases/tag/v0.6.0
[0.5.2]: https://github.com/danilolucasmd/herdr-clone-layout/releases/tag/v0.5.2
[0.5.1]: https://github.com/danilolucasmd/herdr-clone-layout/releases/tag/v0.5.1
[0.5.0]: https://github.com/danilolucasmd/herdr-clone-layout/releases/tag/v0.5.0
[0.4.1]: https://github.com/danilolucasmd/herdr-clone-layout/releases/tag/v0.4.1
[0.4.0]: https://github.com/danilolucasmd/herdr-clone-layout/releases/tag/v0.4.0
[0.3.0]: https://github.com/danilolucasmd/herdr-clone-layout/releases/tag/v0.3.0
[0.2.0]: https://github.com/danilolucasmd/herdr-clone-layout/releases/tag/v0.2.0
[0.1.0]: https://github.com/danilolucasmd/herdr-clone-layout/releases/tag/v0.1.0
