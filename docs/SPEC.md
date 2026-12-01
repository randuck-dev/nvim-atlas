# nvim-atlas: behaviour spec

What atlas does **today**. First written from the code (not the README) at
`1d2625d`, 2026-12-01, and kept in step since: change a behaviour here and
in the code together.

- Every behaviour has an id (`SB-3`). Refer to ids in issues, commits, notes.
- `[T]`: a test covers this behaviour, or the main part of it. Not marked: none found.
- Section 13 lists where today's behaviour is wrong, limited or undocumented
  (`GAP-n`; fixed ones are removed and their numbers not reused). Sections 1-12 describe what *is*, with links to those gaps.
- `scripts/test.sh` passes, 215 tests in 14 files (Neovim 0.12.4,
  tmux 3.7b, macOS).

## 1. Purpose and scope

A Neovim sidebar for driving many Claude Code sessions across many repos and
worktrees: see what is running and what needs you, jump into a session, review
what it changed, send notes back, start new work, clean up landed work.

- SC-1 Claude Code only. No other agents.
- SC-2 One user, one machine. Nothing remote except GitHub through `gh`.
- SC-3 atlas doesn't track sessions itself; it reads other tools (section 11).
- SC-4 Design target: about a hundred repos, about 40 worktrees in one repo.

## 2. Concepts

| Term | Meaning |
|---|---|
| Session | A live Claude Code conversation that `claude-status` knows |
| State | `input` (needs you) ●, `done` (your turn) ◆, `working` spinner |
| Touched worktree | One a session worked in **outside its own worktree** (from `claude-status touched`) |
| Own worktree | The worktree a session's folder (cwd) is in |
| Untracked pane | Claude running in a tmux pane that `claude-status` doesn't know, ◇ |
| Background session | A Claude Code session with no tmux pane, listed by `claude agents` |
| Idle worktree | A linked worktree with no session or Claude pane in it, not touched by a live one |
| Conversation | A transcript on disk in `~/.claude/projects`, live or not |
| Target | Branch a worktree is compared with: origin/HEAD, else origin/main, origin/master, main, master |
| Note | A comment on a line or range in a review, kept until sent |
| Section | A user-named group of sessions |

## 3. Commands, keys, options

- CFG-1 `:AtlasToggle`, `<leader>ae`: open/close the sidebar.
- CFG-2 `:AtlasAnnotate` (takes a range), `<leader>aa` in normal and visual mode: add a note.
- CFG-3 `:AtlasStats [reset]`: performance report. [T]
- CFG-4 Nothing exists until `require("atlas").setup()` is called.

| `setup()` option | Default | Meaning |
|---|---|---|
| `bin_dir` | none | Where `claude-status` / `git-review` are, before PATH [T]; see GAP-9 |
| `poll_ms` | 5000 | Local refresh while open |
| `pr_poll_ms` | 30000 | PR/CI refresh |
| `history_poll_ms` | 30000 | All sessions rescan while expanded |
| `idle_check_ms` | 60000 | Longest time between change checks of a worktree without a session |
| `max_jobs` | 4 | Queued background processes at once [T] |
| `pr_icons` | Octicons | PR icons; broken, GAP-2 |
| `keys.toggle`, `keys.annotate` | `<leader>ae`, `<leader>aa` | Global keys |
| `keys.leave_view` | `<C-q>` | Back to the sidebar from a session view |

## 4. Sidebar

### 4.1 Window

- SB-1 Opens far left, full height, 40 columns, fixed width, no line numbers or wrap. [T]
- SB-2 Toggle acts on the current tab. The buffer is wiped when it's no longer shown.
- SB-3 Reopening shows the last known state at once, then refreshes. First open shows "loading sessions…". [T]
- SB-4 Opening forces a full refresh including PR/CI. See GAP-27.
- SB-5 The top bar shows the main keys for the row under the cursor. `?` adds the full key list and PR icon legend at the bottom. [T]

### 4.2 Order and grouping

Top to bottom:

1. SB-10 The user's sections, in creation order, also when empty. [T]
2. SB-11 Repo groups: sessions not in a section, under the repo that owns their folder (main checkout name). [T] Groups in the order of their first session (SB-13), then by name. [T]
3. SB-12 **All sessions** (section 5).

- SB-13 Within a group or section, sessions sort input, done, working; within each, the one that entered that state last comes first. [T] So a session that just finished is at the top of the finished ones. See GAP-28.
- SB-17 Sections keep the user's order; a session finishing doesn't move its section.
- SB-18 When rows move, the cursor stays on its row. [T] If the row is gone, it goes to what the row turned into (an idle worktree and the session started in it, either way) [T], else to its group's header, never to another session. [T]
- SB-14 A session outside any repo gets its own group, `<folder> (not a repo)`, or `(folder removed)` when the folder is gone. [T] See GAP-26.
- SB-15 Only repos with a live session appear as repo groups; with all its sessions in sections, a repo shows only if it has untracked panes or idle worktrees. Other repos are reachable through All sessions only.
- SB-16 With no live sessions: "(no live Claude Code sessions)".

### 4.3 Session rows

- SB-20 `<state> <title>  [repo name, in a section]  <time in this state>` (s, m, h).
- SB-21 Title: the name atlas gave it (`n`), else claude-status's title, else the session id. [T] See GAP-8.
- SB-22 `working` shows a blue spinner, animated without touching buffer text. [T]
- SB-23 A background session's state comes from `claude agents`: blocked → input, busy → working, else done. [T]

### 4.4 Worktree rows under a session

- SB-30 One per touched worktree that exists and has changes or pending notes. [T]
- SB-31 The session's own worktree comes first, when it has changes, pending notes or a PR. [T] That includes the main checkout, if the session is in it. [T] Listed once if it was touched too. [T]
- SB-32 "Has changes": uncommitted or untracked files, or commits not in its target. In a new repo, any commit counts. [T]
- SB-33 `<PR icon> <folder name>  #<PR> <CI>  [n notes]`. Without a PR the icon slot is blank so names align. [T]

### 4.5 Other rows under a repo

- SB-40 After its sessions: untracked panes, then idle worktrees, most recent conversation first. [T]
- SB-41 Untracked pane: `◇ <branch>  not tracked`.
- SB-42 Idle worktree: PR icon, folder name, PR and CI, note count, `changes`, `chat <ago>` or `no chat`.
- SB-43 The main checkout is never shown as idle. See GAP-24.

### 4.6 PR and CI

- PR-1 Kind, in priority order: merged, closed, draft, approved, changes requested, in review. [T]
- PR-2 CI: ✓ passing, ✗ failing, … pending, • no checks. Failing wins over pending. Neutral and skipped pass, cancelled and timed out fail. [T] See GAP-6.
- PR-3 Matched by branch name only (the first PR `gh` returns for it, also from a fork), one `gh pr list` per GitHub repo, not per worktree. See GAP-5.
- PR-4 Only github.com remotes, and only `origin`. [T]
- PR-5 Never blocks rendering; arrives later. [T] Reused between polls. [T]

### 4.7 Sections and folding

- SEC-1 `S` new, `m` move a session in, out or to a new section, `R` rename, `d` delete after confirming; sessions go back to their repos. [T]
- SEC-2 Names are unique and not empty. [T] Sections can't be reordered.
- SEC-3 Only sessions can be in a section, not worktrees or repos.
- SEC-4 Sections and repo groups fold (`←`/`h`, `→`/`l`, `⏎`). [T] Collapsed, a group shows its session count and ● if one waits on you. [T]
- SEC-5 Sections, assignments and folds survive restarts. [T]

### 4.8 Keys by row

| Key | Section | Repo | Session | Worktree | Idle worktree | Untracked pane |
|---|---|---|---|---|---|---|
| `⏎` | expand | expand | live view | unified review | unified review | live view |
| `v` | | | | side by side | side by side | |
| `n` | | new worktree | new worktree | new worktree | new worktree | new worktree |
| `c` | | | | | start Claude | |
| `o` | | | | open PR | open PR | |
| `y` | | | | copy notes | copy notes | |
| `s` | | | send notes | | | |
| `m` | | | move to section | | | |
| `R` `d` | rename, delete | | | | | |
| `X` | | | clean up | | clean up | |

On a worktree row `n` uses the session's repo. `m` and `n` warn where they don't
apply; other keys do nothing. Any row: `S` new section, `r` refresh, `?` help, `q` close, `←→hl` fold.

## 5. All sessions

- ALL-1 Every Claude conversation on disk: repo → worktree → conversation. [T]
- ALL-2 Collapsed by default, and nothing is scanned until it's opened. [T] Expansion survives restarts.
- ALL-3 Repos and worktrees sort live first, then most recent [T]; conversations by time only. Live ones show their state, or ◇ if untracked.
- ALL-4 Left out: removed folders, folders outside git, temp folders (unless something runs there), empty transcripts. [T]
- ALL-5 Ten conversations per worktree, then `… N older`. [T]
- ALL-6 Conversation title: `/rename` name, else Claude's title, else `claude -n` name, else last prompt, else `(untitled) <id>`. [T] A live one shows claude-status's title first.
- ALL-7 `⏎` on a stopped conversation runs `claude --resume` in a new tmux window and opens its view. [T] On a live conversation or worktree it jumps in. [T] See GAP-25.
- ALL-8 `c` on a worktree (also a main checkout, or one where Claude already runs) starts Claude there, `n` makes a new worktree in the repo. [T] `←` folds one level at a time. [T]
- ALL-9 `X`, `s`, `v`, `o`, `y` do nothing here, `m` warns. No search or filter.

## 6. Session view

- VW-1 A real tmux client in a Neovim terminal, on a temporary grouped session, in the first non-sidebar window (or a new split). [T]
- VW-2 Opens in terminal mode. [T] `⏎` on the session already shown jumps back in. [T]
- VW-3 `<C-q>` goes to the session's sidebar row, with the view still running. [T] Without a sidebar in the tab it only leaves terminal mode. See GAP-7.
- VW-4 `q` in normal mode ends the client; the session keeps running. See GAP-18.
- VW-5 One view at a time; opening another ends the first. [T] So does hiding its buffer, or quitting Neovim.
- VW-6 The status bar is hidden in the view only. [T] The shared tmux window resizes to fit and the session's pane becomes its active pane.
- VW-7 Background sessions open with `claude attach <id>`. [T]
- VW-8 A session with neither a pane nor a background id gives a warning. [T]
- VW-9 Only real pane ids (`%N`) are ever used as tmux pane targets. [T]

## 7. Review

- RV-1 Compares with the merge base of the target: committed, uncommitted and untracked. [T] Nothing is fetched first.
- RV-2 A repo with nothing to compare with (no commits, no target or merge base, or no remote and on its target) is compared with the empty tree. [T]
- RV-3 **Unified** (`⏎`): one buffer in a new tab, old/new line numbers, treesitter highlighting from whole files. [T] See GAP-3, GAP-4.
- RV-4 Keys: `]c`/`[c` hunk, `]f`/`[f` file, `r` reload (same merge base, GAP-23), `q` close. [T] `⏎` opens the file at that line in a split (not on removed lines).
- RV-5 File panel on the left: folder tree, status M/A/D/R, +/- counts, current file highlighted, folders fold. [T]
- RV-6 **Side by side** (`v`): diffview.nvim in a new tab. [T]
- RV-7 The unified review doesn't update itself. The side by side one does (diffview).
- RV-8 No whole-session review, committing, or marking files as viewed. Side by side has diffview's own keys: `S`/`U` stage and unstage all, `X` restores a file to the base.

## 8. Notes

- NT-1 `<leader>aa` in either review adds a note on a line or a selection. [T] Elsewhere it warns. [T]
- NT-2 A note stores worktree, file, line range (new side) and text. On a removed line it attaches to where the line was. [T] Side by side it stores the line of whichever pane the cursor is in, see GAP-29.
- NT-3 A selection across files keeps only the first file's lines.
- NT-4 Shown as diagnostics in atlas's own namespace, below the line. [T] LSP diagnostics look the same as before. [T]
- NT-5 Stored per session; for an idle worktree, under an id derived from its path.
- NT-6 `s` pastes all of a session's notes (its own worktree's too), grouped by worktree, into its tmux pane as one message and presses Enter; then clears them. [T] See GAP-22.
- NT-7 Bracketed paste, so line breaks don't submit early. [T]
- NT-8 `y` copies one worktree's notes to the clipboard and keeps them.
- NT-9 Notes can't be edited, deleted or listed. Line numbers don't follow later edits. See GAP-13.

## 9. Starting work

- ST-1 `n` asks for a branch, then makes a worktree with `wt switch -c`, or `git worktree add ../<repo>-<branch>` without `wt`. [T]
- ST-2 It starts `claude -n <branch>-<6 hex>` in a background tmux window named after the branch, and opens its view. [T]
- ST-3 The window stays as a shell after Claude exits. It is marked `@claude` with `monitor-silence 30`. [T] See GAP-20.
- ST-4 `c` starts Claude in an idle worktree: `claude --continue` if it had a conversation. [T] It stays in the sidebar.
- ST-5 If the tmux session already has a window with that name, that window is used and nothing is started. [T] See GAP-10.
- ST-6 Needs Neovim to run inside tmux. Creating the worktree blocks Neovim.
- ST-7 No way to choose the base branch (without `wt` it's the main checkout's HEAD) or give a first prompt. Starting in a main checkout only works from All sessions (`c`).

## 10. Cleanup (`X`)

- CL-1 On a session: its touched worktrees plus its own, which counts as the session's own also if it was touched. [T] On an idle worktree: that one. Asks first, with a reason per worktree [T]; with nothing to do it only says why.
- CL-2 Removable only if it's a linked worktree on a branch, clean, and either its PR is merged and has all its commits, or its branch is contained in its target. An open PR keeps it. [T]
- CL-9 "Has all its commits": HEAD is the PR's last commit or behind it. If that commit was never fetched, everything must have been pushed. [T]
- CL-10 The PR is found from a subfolder of the worktree too. [T]
- CL-3 `git worktree remove` then `git branch -d`, never forced. [T] Remote branches are never touched. Ignored files go with the worktree.
- CL-4 The session's own worktree is removed only after its pane is closed; if there is no pane or closing fails, it's kept. [T]
- CL-5 Own worktree not removable: offers closing the session and keeping the worktree. [T]
- CL-6 Folder already removed: offers closing the session only. [T]
- CL-7 PR status is the last one fetched, so the prompt doesn't wait on GitHub. [T] A PR merged since then counts as open until the next fetch or `r`. Before the first fetch, it does wait.
- CL-8 Closing a session ends its view, keeps the window and sidebar width, and puts the cursor in the sidebar. [T]

## 11. Data, refresh, performance

### Sources

| Source | Gives |
|---|---|
| `claude-status json` / `touched` | Sessions and state / touched worktrees (kept 14 days) |
| `claude agents --json` | Background sessions; asked only when a session has no pane |
| `git-review --base` | Merge base and target |
| `git`, `gh pr list` | Worktrees, changes, repos / PR and CI |
| `tmux list-panes`, `ps` | Panes running Claude, every refresh |
| `~/.claude/projects` | Conversations, read-only |

### Stored in `stdpath("state")/nvim-atlas/`

`sections.json`, `names.json` (worktree → name given by `n`),
`annotations/<id>.json`, `history-dirs.json` (cache). No locking between
Neovim instances: the last write wins.

### Refresh

- RF-1 Polls while the sidebar is open in any tab [T], and stops when closed [T]. Reading sessions doesn't overlap; loading worktrees and panes can.
- RF-2 Steps: sessions → touched → repos → render → worktrees and panes → changes and PRs, rendering on every poll and PR fetch, and when worktrees or changes differ.
- RF-3 Worktrees of live sessions (a main checkout only when a session is in it or touched it) are checked for changes on every poll. [T] Others when their index or HEAD changes [T], every `idle_check_ms`, or on `r` (GAP-27).
- RF-4 "Commits ahead" is cached until HEAD or the target moves. [T]
- RF-5 Queued background processes are capped [T], with session state first. Actions you trigger (tmux, `n`, `X`, building a diff) run directly and block.
- RF-6 Everything atlas starts itself (not diffview) runs with `GIT_OPTIONAL_LOCKS=0`, so it can't make Claude's git commands fail on `index.lock`. [T]

### Observability

- OB-1 `:AtlasStats`: processes by command, main-thread Lua time, CPU of Neovim and its children, lock failures; refreshes every 2s. [T]
- OB-2 `scripts/stress.sh`: isolated load test (default 40 worktrees, 12 live sessions, 60s).

## 12. Dependencies

Required: Neovim 0.11 or newer, tmux, git, ps, claude-status, git-review (plus jq, which claude-status
uses). For parts: `gh` (PRs), diffview.nvim (`v`), `wt` (`n`, optional),
`claude` (`n`, `c`, resume, attach, background sessions), a Nerd Font (PR icons).

## 13. Gaps

Confirmed **R**: reproduced by running it. **C**: read from the code only.

### Wrong behaviour

| Id | | What happens | Consequence |
|---|---|---|---|
| GAP-2 | R | `setup({ pr_icons = … })` throws: `configure` uses `PR_ICON` before it's declared | Setup fails; the documented option can't be used |
| GAP-3 | R | Unified review drops removed lines that start with `-- ` and added lines that start with `++ ` (they look like `---`/`+++` headers) | Removed Lua/SQL comments are missing, and later line numbers are off; an added `++ b/x` moves the lines after it to file `x` |
| GAP-4 | R | Unified review doesn't recognise `diff.noprefix` output or quoted (e.g. non-ASCII) paths | `noprefix`: no header or lines. Quoted: shown under the previous file, so notes go to the wrong file |
| GAP-5 | C | `gh pr list` runs without `--limit`, so it returns the 30 newest PRs | In a busy repo older PRs show as "no PR", and `X` doesn't see that they're merged or open |
| GAP-6 | R | Checks reported as commit statuses have `state`, not `conclusion`, and count as pending | CI looks pending forever, also when it failed |
| GAP-7 | C | A view opened by `n` or resume is known by its pane id, a tracked session row by its session id | `<C-q>` doesn't land on the row; `⏎` rebuilds the view instead of jumping in |
| GAP-8 | C | The name from `n` is kept for the folder forever and wins over the real title | `/rename` and later sessions in that worktree show the old name |
| GAP-9 | C | Cleanup calls `git-review` by name, ignoring `bin_dir` | When it's not on PATH, `X` errors for worktrees without an open or merged PR |
| GAP-10 | R | Windows are matched by name only, not folder, and reused even after Claude exited | The same branch name in two repos opens the other repo's window; `c` and resume can report success with Claude not running |
| GAP-11 | C | `X` doesn't check whether another session is in a touched worktree, or in the session's own; a clean new branch counts as merged | It can offer to remove a worktree another session is working in |
| GAP-12 | R | `git branch -d` refuses after a squash merge once the remote branch is gone, and without an upstream whenever the main checkout is behind | The worktree is removed, but reported as a failure and not counted; the branch stays |
| GAP-13 | C | Notes of an ended session, and of an idle worktree once a session starts there, have no row | Notes become unreachable without being sent |
| GAP-14 | C | Processes have no timeout | A hung `claude-status` stops all refreshes; a hung `gh` stops PR updates; four hung ones block everything; a hung direct call freezes Neovim |
| GAP-15 | R | With `claude-status` missing, the same error shows on every poll | An error message every 5 seconds |
| GAP-16 | C | A failed `gh` call counts as "no PRs" and replaces what was known | PR icons disappear without a message, and `X` doesn't know the PRs |
| GAP-17 | R | With the sidebar open in two tabs, closing one with the toggle key stops polling for both | The other goes stale with no sign of it |
| GAP-18 | C | `q`, and switching to another session, leave the ended terminal's buffer behind | Dead buffers pile up |
| GAP-19 | C | The tmux view session is removed by Neovim, so not if Neovim is killed | Leftover `atlas-view-*` tmux sessions |
| GAP-20 | R | Window options are set by window name, which tmux reads as an index if it's a number | Starting branch `1` marks another window `@claude` |
| GAP-22 | C | `s` doesn't check the session's state | Its Enter could answer a permission prompt |
| GAP-23 | C | `r` in the unified review keeps the old merge base; a failed diff shows as "no changes" | After a rebase it shows other people's commits |
| GAP-24 | R | In a bare repo the first linked worktree is taken for the main checkout | It's never listed as idle |
| GAP-25 | C | Conversations of untracked panes aren't known to be live | `⏎` on one resumes a second copy |
| GAP-26 | C | A folder's repo is looked up once per Neovim | `(folder removed)` or a new `git init` can be missed until a restart |
| GAP-27 | C | A refresh asked for while one runs is dropped | `r` or opening sometimes doesn't refresh |
| GAP-28 | R | Background sessions keep claude-status's time with a state from `claude agents`; a session that just started counts as just finished | Their place in the order can be wrong |
| GAP-29 | C | Side by side, a note takes the cursor line of any pane | Notes from the base side or the file panel point at the wrong line |

### Limits

| Id | What's missing |
|---|---|
| GAP-30 | Background sessions: `s` doesn't work, and `X` can't close them or remove their own worktree (no tmux pane) |
| GAP-31 | Idle worktrees: notes can only be copied, not sent |
| GAP-32 | Untracked panes: only `⏎` and `n`; no review, notes or cleanup |
| GAP-33 | Review never fetches; the target can be out of date |
| GAP-34 | Merge requests outside github.com aren't supported |
| GAP-35 | No search or filter anywhere in the sidebar |
| GAP-37 | Closing the sidebar fails when it's the only window |
| GAP-36 | Nothing notifies you when a session starts waiting while the sidebar is closed |

### README differs from the code

| Id | README | Code |
|---|---|---|
| GAP-40 | `X` works on worktree rows | Only on session and idle rows |
| GAP-41 | Depends on toggleterm.nvim | Not used |
| GAP-42 | `n` opens its window in the background | Also opens the view and moves you there |
| GAP-43 | Doesn't mention `keys.toggle`, `keys.annotate` | Both work |
