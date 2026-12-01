# nvim-atlas

A Neovim-native sidebar for driving AI coding sessions (currently Claude
Code) across multiple repos and worktrees at once: see every live session
and the worktrees it has touched, review a worktree's diff, leave notes,
deliver them back into the session, check PR/CI status, and clean up
worktrees and branches once their work has landed.

Status: early MVP, built to validate the workflow before any thought of a
standalone (non-Neovim) tool.

## Usage

`<leader>ae` (`:AtlasToggle`) opens the sidebar: a tree of repos, the
live Claude Code sessions working in each, and the worktrees each
session changed, with PR/CI status and pending notes. The worktree the
session itself is in comes first (once it has changes, notes or a PR).
Worktrees a session only touched without changing are hidden. It
refreshes itself while open. Sessions that need you come first, then
finished ones, then working ones, newest first within each; repos follow
the same order, so what just finished is easy to spot. The cursor stays
on its row when rows move.

In the sidebar, the top bar shows the keys for the row under the cursor;
`?` shows the full list at the bottom.

| Key    | On a session row                         | On a worktree row                    |
|--------|------------------------------------------|--------------------------------------|
| `n`    | new worktree + Claude session in its repo (also on a repo row) |              |
| `<CR>` | open the session's tmux pane (live, interactive) | review its diff (unified)    |
| `v`    |                                          | review side by side (diffview) |
| `s`    | send all pending notes into the session  |                                      |
| `X`    | close the session, removing its finished worktrees (including its own) |    |
| `o`    |                                          | open its PR in the browser           |
| `y`    |                                          | copy its pending notes               |
| `r`    | refresh now (including PR/CI)            | same                                 |
| `q`    | close the sidebar                        | same                                 |
| `m`    | move it into a section (or a new one)    |                                      |
| `S`    | new section                              | same                                 |
| `←` `→` | on a section/repo header: collapse / expand (`⏎` also expands; `h`/`l` work too); inside a group, `←` collapses it | |
| `?`    | show/hide all keys                       | same                                 |

Under each repo, after its sessions, the sidebar also lists the repo's
other worktrees (from `git worktree list`), matched to what's running in
them:

- `◇ branch  not tracked`: Claude is running in a tmux pane there, but
  claude-status doesn't know it (it started before the hooks were
  installed, for example). `⏎` opens its live view.
- A plain worktree row: no session in it. It shows PR status, whether it
  has changes, and when it last had a Claude conversation. `⏎` reviews
  it, `v`, `o`, `y` and `X` work as on other worktree rows, and `c`
  starts Claude there in a new tmux window (`claude --continue` when it
  had a conversation before). Notes left in its review are kept for
  that worktree; `y` copies them.

At the bottom, **All sessions** (collapsed until you open it) lists
every Claude Code conversation on this machine, not just the ones
claude-status tracks: repo → worktree → conversation, most recently
active first, with live ones (their state, or `◇` for an untracked pane)
sorted to the top. It's read from Claude's own transcripts in
`~/.claude/projects`; folders that were removed, aren't in a git repo,
or are temp space are left out.

- `⏎` on a conversation resumes it (`claude --resume <id>` in a new
  tmux window) and opens its live view; on a live one it jumps in.
- `⏎` on a live worktree jumps into its session; otherwise it unfolds.
- `c` on a worktree starts Claude there (`claude --continue`), `n` makes
  a new worktree in its repo.
- Each worktree shows its latest ten conversations; `… N older` shows
  the rest. `←` folds one level up at a time.

It's built for a hundred-odd repos: nothing is scanned until it's open,
the scan runs in batches so Neovim doesn't stall, each conversation
folder's real path is read once and cached on disk, and titles are read
(from the end of each transcript) only for conversations you unfold.
While open it rescans every `history_poll_ms`; `r` rescans now.

Sections are your own groupings ("to deploy", "observability", ...):
`S` makes one, `m` on a session moves it in (or out), and on a section
row `R` renames it and `d` deletes it (its sessions go back under their
repo). Sections show first, in the order you made them, each session
with its repo name; everything else stays grouped by repo. Saved in
Neovim's state folder, so they survive restarts.

The unified review shows everything the worktree changed since its merge
base (committed, uncommitted and untracked) in one buffer, GitHub style,
with old/new line numbers and syntax highlighting (from each file's
whole current/base version, like diffview), and a panel of changed files
on the left as a folder tree (status, +/- counts; `⏎` or `→` jumps to a file;
`←`/`→` fold and open folders; the file you're reading is highlighted). In the diff: `]c`/`[c` next/previous hunk, `]f`/`[f` next/
previous file, `⏎` opens the file at that line in a split, `r` reloads,
`q` closes.

While reviewing (unified or side by side), `<leader>aa` adds a note on the
current line, or on the selected lines in visual mode. Notes show as
diagnostics (hint severity, ✎ in the gutter) in a virtual line below the
line they're on; `]d`/`[d` and diagnostic lists include them. That display
applies to atlas's own diagnostic namespace only, not your LSP diagnostics.

Enter on a session opens it ready to type (Enter again jumps back into the
running view). In the session view: `i` to type again, `<C-q>` (from typing
or normal mode) back to the session's row in the sidebar, with the view
still running, and `q` in normal mode to close it. Change the key with
`setup({ keys = { leave_view = "<C-q>" } })`. It's a real tmux client on a temporary
grouped session, so it renders exactly like tmux; while you type there,
the shared tmux window resizes to fit the Neovim window.

A worktree with a PR starts with its status icon (Nerd Font Octicons):
merged (purple), approved (green check), open in review (green), changes
requested (red), draft (gray), closed (red); the PR number and CI result
follow the name. `?` lists what each icon means. Other fonts:
`setup({ pr_icons = { merged = "M", ... } })`.

`n` asks for a branch name, creates the worktree with worktrunk
(`wt switch -c`, falling back to `git worktree add`) and opens a tmux
window named after the branch running `claude -n <branch>-<6 hex>`, in
the background: the session is named after its branch plus a short
random suffix, and the sidebar shows that name right away.

A session whose folder was removed (e.g. with `wt remove` while Claude
kept running) shows as `(folder removed)`; `X` on it closes the leftover
session.

Cleanup also offers the session's own worktree (e.g. one made with
`n`); confirming closes that session's tmux pane first. It only removes
linked worktrees whose PR is merged (and has all the branch's commits)
or whose branch is already in its target, with no uncommitted or
untracked changes. A session without a tmux pane keeps its own worktree,
as there's nothing atlas can close. It asks first, and
uses `git worktree remove` / `git branch -d` (never force). Remote
branches are left alone. If the session's own worktree isn't finished,
`X` offers to close the session and keep the worktree instead.

Closing a session also closes its live view, if open, and puts the
cursor back in the sidebar. The PR status `X` decides with is the one
the sidebar last fetched (at most `pr_poll_ms` old), so the prompt
doesn't wait on GitHub; a PR merged since then counts as open, and its
worktree is kept until a refresh (`r`).

### Where time and CPU go

`:AtlasStats` shows what atlas has been doing since Neovim started (or
since `:AtlasStats reset`; `R` in the window does the same): every
process it started, by command (how many, how long, failures), Lua work
on Neovim's main thread, and CPU as a share of one core, both Neovim's
own and that of its child processes (e.g. git, and the `jq` calls inside
claude-status). It's always recording and costs next to nothing, so
when the fan spins up, open it in that Neovim. It refreshes every 2s
while open.

Background git calls run with `GIT_OPTIONAL_LOCKS=0`, so a poll never
takes `.git/index.lock` and can't make a `git add` or `git commit` that
Claude runs at the same moment fail. The report counts any git call
that still fails on a lock.

## Options

```lua
require("atlas").setup({
  bin_dir = "~/.dotfiles/bin", -- where claude-status/git-review live, if not on Neovim's PATH
  poll_ms = 5000,              -- session state refresh while the sidebar is open
  pr_poll_ms = 30000,          -- PR/CI status refresh (gh, network)
  history_poll_ms = 30000,     -- "All sessions" rescan while it's open
  idle_check_ms = 60000,       -- how often worktrees without a live session are checked for changes
  max_jobs = 4,                -- background processes (git, claude-status, gh) at once
})
```

Worktrees a live session is in, or has touched, are checked for changes
on every poll. Others are checked when their git state moves (staged,
committed, switched branch: a file stat, no process), at least every
`idle_check_ms` (to catch plain edits), and on `r`. A clean worktree's
"commits ahead of its target" answer is kept until HEAD or the target
moves.

## Depends on

- [`claude-status`](https://github.com/randuck-dev/dotfiles/blob/main/bin/claude-status)
  and [`git-review`](https://github.com/randuck-dev/dotfiles/blob/main/bin/git-review)
  on `$PATH` — session/worktree tracking and merge-base diffing. If
  Neovim's own launch environment doesn't have them on `$PATH` (common
  for GUI/terminal-launched Neovim, which doesn't always inherit an
  interactive shell's sourced `.zshrc`/`.bashrc`), pass `bin_dir` to
  `setup()` instead of trying to fix `$PATH` globally:
  `require("atlas").setup({ bin_dir = "~/.dotfiles/bin" })`.
- [`gh`](https://cli.github.com/) — PR/CI status.
- [`diffview.nvim`](https://github.com/sindrets/diffview.nvim) and
  [`toggleterm.nvim`](https://github.com/akinsho/toggleterm.nvim).

## Testing

```
scripts/test.sh
```

Runs the plenary.nvim suite under `tests/atlas/` (clones plenary into
`.deps/` on first run). Tests exercise the real external processes
(`git`, `gh`, `claude-status`, terminal buffers) rather than mocking them
— see individual test files for the fixtures used.

```
scripts/stress.sh
```

A stress test, not part of the suite: one repo with 40 worktrees, live
Claude sessions (some working), conversations on disk for every
worktree, PRs and tmux panes, with "Claude" running `git add` in a few
worktrees throughout. It runs the sidebar headless for a minute and
prints the `:AtlasStats` report, the worst main-thread stalls, total CPU
measured from outside, and how often Claude's `git add` hit
`.git/index.lock`. Everything is isolated in a temp folder (own HOME,
claude-status folder, tmux server, fake `gh` and `claude`). Sizes are
set through `ATLAS_STRESS_*` variables (see the top of the script);
`ATLAS_STRESS_PLUGIN=<other checkout>` runs the same test against an
older version to compare.

## License

MIT, see [LICENSE](LICENSE).
