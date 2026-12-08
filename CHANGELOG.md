# Changelog

All notable changes to sprig are documented here.
Format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).

---

## [Unreleased]

---

## [v0.9.19] - 2026-12-08

`sprig cd` stays in your PowerShell instead of opening a window you didn't ask for.

### Fixed
- `sprig cd` moves PowerShell in place again when set up from PowerShell 7.
- Windows PowerShell no longer gets blamed for PowerShell 7's module path.

---

## [v0.9.18] - 2026-11-27

A sharper tray icon, for those who run at 125 % and squint.

### Fixed
- Tray icon no longer blurs at 125 % and 175 % display scale.
- Dev build's inverted tray icon is sharper too.

---

## [v0.9.17] - 2026-11-26

Finding the slots you finished with weeks ago, without asking GitHub.

### Added
- **Tidy up** on the Workspaces page finds slots whose branch is done.
- Spots merged branches, squash and rebase merges included.
- Flags branches whose remote was deleted before they were merged.
- Shows each fetch and check as it goes.
- "Select the N merged" ticks them, ready to Free or Remove.
- Only runs when asked (fetching every repo isn't free).

---

## [v0.9.16] - 2026-11-25

Finding the workspace you meant, without scrolling for it.

### Added
- `sprig cd -s <text>` finds a workspace by ID, folder or branch; `sprig path -s` too.
- Every search word must match. One match goes straight there.
- Typing in the `sprig cd` lists hides what doesn't match.
- Escape clears the search first, then backs out.

---

## [v0.9.15] - 2026-11-24

Workspaces can lean on each other now, and repos show their shape before they run.

### Added
- **Linked workspaces** — `sprig link` feeds one workspace's inputs from another's outputs (your web branch against `main` of the API).
- `--input name=output` for names that don't match; `sprig unlink` undoes it.
- Links follow changes: linked workspaces get fresh files and a list of apps to restart. Nothing restarts behind your back.
- 🔗 in `sprig inputs` and `sprig workspaces`; a link to a vanished workspace shows red.
- Circular links are refused before they chase their own tail.
- **Repo graph** — the Repos page opens on the graph, drawn from the definition alone.
- Repo details in tabs with counts: Runs, Infra, Inputs, Offers.

---

## [v0.9.14] - 2026-11-23

Asking for a worktree now gets you into it, not just near it.

### Fixed
- **"Create a worktree with sprig" moves the session in** — Claude goes through `EnterWorktree`.

---

## [v0.9.13] - 2026-11-19

Health checks learn the letter s.

### Fixed
- **Health checks on https ports** — untrusted dev certs welcome.

---

## [v0.9.12] - 2026-11-19

Sprig moves into the tray permanently, like every chat app you've ever tried to close.

### Changed
- **Sprig stays in the tray** — closing the last window never quits. Quit does.
- **Start in the tray at sign-in** — opt-in, in Settings.
- **`sprig update` asks before quitting sprig** — apps paused, `--yes` to skip asking.
- **Sprig returns to the tray after an update.**
- **No host, no waiting** — finding nothing no longer takes half a second.
- **Dev builds wear an inverted icon** — magenta, for telling them apart.

---

## [v0.9.11] - 2026-11-18

Green used to mean "something's alive". It now means "it actually works".

### Changed
- **Workspaces read "starting" while their apps build** — blue, with how many are ready.
- **A running workspace with an app down goes red** — and says which.
- **Apps column counts ready apps** — "12 of 18 ready, 2 down".
- **`sprig workspaces` and `sprig info` agree.**

### Added
- **`readiness` on `sprig watch` workspaces** — health, counts, and what's down.

---

## [v0.9.10] - 2026-11-18

Sprig stops asking its host "anything yet?" every second. The host now says so itself.

### Added
- **`sprig watch`** — workspaces and apps as they change. `--json` for other tools.
- **`sprig wait`** — until the apps are ready, after `--no-wait`.
- **`sprig up --no-wait`** — return while the apps start.
- **`docker-unavailable`** — a `--json` code for when Docker isn't answering.
- **`sprig open --json`** — says whether the app was already running.

### Changed
- **States update the moment they change** — in the app and while the CLI waits.

---

## [v0.9.9] - 2026-11-18

Stopping everything was easy. Remembering what was running was your problem. Not any more.

### Added
- **Pause and Resume** — stop everything, then bring back just what was running.
- **Paused nodes go amber** — and stay put in Focus.
- **`sprig pause` and `sprig resume`** — the same, from the terminal.
- **Pause on quit** — reopen sprig, press Resume. On by default, in Settings.

### Changed
- **Start ▾ stays open after a ▶** — start several groups in a row.

---

## [v0.9.8] - 2026-11-17

Asked for a worktree, an agent started the whole stack. Thorough, but no.

### Added
- **`sprig checkout -b <branch>`** — a branch in a slot, ready to run. Nothing starts.

### Changed
- **`sprig up` only runs what's checked out** — `sprig up feat-x`, or the slot you're in.
- **`up -b` and `up --no-start` point you at `checkout`** — habits die hard.
- **The skills check out first** — agents start only what the work needs.

---

## [v0.9.7] - 2026-11-17

Sprig, for agents. They were going to use it anyway.

### Added
- **Claude Code plugins** — four, à la carte: onboarding, workspaces, worktree hooks, session context.
- **An agent's worktree is a sprig slot** — own ports, files and infra.
- **`sprig check`** — checks a definition by line, approving nothing.
- **`sprig schema` and `sprig docs`** — the schema and docs for the sprig you have.
- **Error codes under `--json`** — scripts can stop parsing English.
- **Failed starts say why** — the reason, the check, the log's last lines.
- **`sprig free --agent-made`** — reclaims slots agents forgot to give back.

### Fixed
- **Two check-outs at once never pick the same slot.**

### Changed
- **Problems and app states in `--json` are named** — `"Error"`, not `0`.

---

## [v0.9.6] - 2026-11-17

`sprig cd`, now with a way out.

### Changed
- **`sprig cd` always asks** — even when there's only one answer.

### Added
- **`sprig cd` can back out** — pick "none" or press Escape; you stay put.

---

## [v0.9.5] - 2026-11-17

One sprig, as many windows as you have desktops.

### Added
- **More than one window** — one per virtual desktop, if that's your filing system.
- **Open in a new window** — in a workspace's ⋯ menu; "New window" in the tray.
- **Launching sprig opens it on this desktop** — no more being whisked off to another.
- **`sprig open <id> <workspace>`** — straight to that workspace's page.
- **`sprig cd` and `sprig path`** — to a workspace's root, a repo, or a `cd:` folder.
- **`cd:` in `sprig.yaml`** — name the folders worth going straight to.
- **Open root in VS Code, a terminal or the file browser** — under ⋯.
- **Start at once** — a setting to build and start fewer apps together.
- **Graph focus** — just what's running and the infra it uses.
- **Quick links on the graph** — every page worth opening, when nothing's picked.
- **`~` in path fields** — means home, as your shell intended.

### Changed
- **Window titles name the workspace** — so Alt-Tab can tell them apart.
- **Reopening from the tray goes back to your workspace.**

---

## [v0.9.4] - 2026-11-17

The installer now includes the part that actually runs things.

### Fixed
- **Installed sprig starts workspaces** — `sprig-host` finally ships in the package.

---

## [v0.9.3] - 2026-11-16

Now with ten minutes of hindsight.

### Added
- **Sparklines on the Usage page** — ten minutes of CPU and memory.
- **Containers in `sprig ps`** — with one grand total.
- **A warning before stopping infra in use** — it names who'll notice.
- **`sprig stop <container>` says what's still running on it.**

### Changed
- **Definitions change when their content does** — not when merely saved.
- **One last make-ready per workspace** — on its first Start all after updating.
- **Repos and Orchestrations show live states.**
- **`sprig ps --json` gives `{ apps, infra }`** — it was the apps alone.

### Fixed
- **Linux and macOS count an app's child processes.**

---

## [v0.9.2] - 2026-11-13

Start means start, stop means stop, and you can finally see who's eating the RAM.

### Added
- **CPU and memory for every app and container** — builds and child processes included.
- **Usage over each graph node** — CPU over memory; memory alone when zoomed out.
- **A CPU · MEMORY column on the overview** — the hungry worktree owns up.
- **A Usage page** — workspaces sorted by appetite, against the whole machine.
- **CPU and Memory in `sprig ps`.**

### Changed
- **Making a workspace starts nothing** — infra waits until something needs it.
- **Start brings its infra** — whatever you start, plus what it depends on.
- **Stop all stops the infra too** — containers and data kept.
- **Bring up, Take down and Stop apps are gone** — Start ▾, Restart, Stop all.
- **Make ready again** — under ⋯; Start does it when a definition changes.
- **State is what's running** — running, stopped, failed or free, everywhere.
- **No window for start and stop** — a status line, with Cancel, instead.
- **Containers start one at a time from the graph.**
- **Random ports stay put through stop and start** — fresh only per branch.
- **`sprig start` and `sprig stop` take infra by name.**
- **`sprig up --no-apps` is now `--no-start`** — and means it.
- **`sprig up --run`'s Ctrl+C stops the infra too.**
- **A workspace opens on its graph.**

---

## [v0.9.1] - 2026-11-13

Main stops redecorating. It runs your checkout as it is, with your own infra, and writes nothing.

### Added
- **`main:` on a port** — the port your own config uses, for the main checkout.
- **Main checkouts get their own section** — on the Workspaces page and in `sprig ls`.
- **A MAIN CHECKOUT · YOUR INFRA badge** — so main never passes for a slot.
- **Your infra in the graph** — "yours · listening", or "yours · not listening".

### Changed
- **Main writes nothing into the checkout** — no env files, no inputs to fill. Leftovers from earlier runs are tidied away.
- **Main uses the infra you already run** — sprig never starts, stops or empties it.
- **Main won't start without its infra** — it names what isn't listening.
- **Main runs on the repo's own ports** — a taken app port stops it; slots are for moving.
- **Main's links appear once each app says its port.**
- **Double-clicking a graph node opens its details** — the log is on right-click.
- **Details always start open** — folding them is no longer remembered (it was mostly forgotten).

### Fixed
- **`sprig plan` on main** — previews main, not a slot in disguise.

---

## [v0.9.0] - 2026-11-13

A rebuild. Maps, pools and stacks are out; repos describe themselves, and sprig runs them. Nothing from 0.8 is migrated, so delete the old app's folders under `%LOCALAPPDATA%\sprig` when you're ready.

### Added
- **Definitions in YAML** — each repo describes itself in a `sprig.yaml`. Nothing compiles to read it.
- **A JSON Schema for the format** — IDEs complete and check `sprig.yaml`. Drafts point at it.
- **A docs site** — [arcticgizmo.github.io/sprig](https://arcticgizmo.github.io/sprig/). Install, guides, the whole format.
- **`sprig init`, then `sprig up`** — from a repo folder to running apps in two commands.
- **Sprig runs your apps** — in dependency order, each ready by health path or log line.
- **Jobs** — `once: true` for migrations. What waits for one waits for success.
- **Restart policies** — `restart: on-failure`, with a limit, and a count of restarts.
- **`main`, the checkout you already have** — runs in place. Nothing to set up.
- **Branches in numbered slots** — `sprig up -b feat-x`. Release a slot and keep its installs.
- **Groups** — start a slice of the apps, and only the infra it uses.
- **Start ▾ and Restart** — pick a group like a launch profile. Stopped apps stay stopped.
- **Inputs with defaults** — every repo runs on its own; set values per workspace.
- **Every value in a file the app reads** — plain `dotnet run` gets what sprig's run gets.
- **Settings files edited in place** — comments survive, and taken-over values come back.
- **Empty data** — fresh databases, migrations run again, everything else kept.
- **`copy-into-worktrees`** — the `.env` git doesn't have follows each slot.
- **Secrets stay hidden** — in all output, until `--unmask-secrets`.
- **pnpm** — pnpm workspaces install once and run `pnpm run dev`.
- **The workspace graph** — apps and infra, with live state, logs and start/stop.
- **Quick links** — `links: { Swagger: /swagger }`, at each workspace's own ports.
- **Logs you can work with** — select, copy, and see every app at that moment.
- **A Repos page** — each repo once, its definition in the repo or kept in sprig.
- **Definitions kept in sprig** — try sprig on a repo without committing a thing.
- **An editor that knows the format** — completion, hover docs and squiggles.
- **`sprig info`** — one workspace: apps, infra, ports and inputs.
- **Lives in the tray** — closing the window orphans nothing. Quitting stops every app.
- **Cancel up, down and remove** — Docker may take a moment to agree.
- **Port honesty** — says when an app ignores its port, and who holds one.
- **Fixed ports change hands** — a pinned port goes to whichever workspace is up.

### Changed
- **Approval asks about other people's code** — your own edits approve themselves.
- **Home shows what's running** — with first steps until there's a repo.
- **Orchestrations are greyed out** — several repos at once, back after a redesign.

### Removed
- **Maps, pools, stacks and `sprig map`** — repos and workspaces do their jobs now. They had a good run.

---

## [v0.8.2] - 2026-11-02

### Changed
- **Updating greys out the window** — progress shown centre stage. No more wondering if the click took.

---

## [v0.8.1] - 2026-11-02

### Added
- **The Maps page draws the wiring** — unmet needs in red. Checkout is no longer the first to know.
- **The graph is a canvas** — drag to pan, Ctrl+scroll to zoom. No scrollbars were harmed.
- **Maps are composed on the graph** — New map, then Add repo. Checkboxes retired.
- **One list of variables** — expand a row to link it or pin it.
- **Map constants** — beat any provider, shown in violet. Set with `sprig map constant`.
- **Hard-coded values flagged** — `localhost:1025` becomes a need in one click.
- **`sprig map check`** — exits 1 when a checkout would stop, and says why.

### Changed
- **`sprig cd` shows the workspace label** — `pool-03` stops being a mystery.
- **`sprig map show` reports the wiring** — rather than reciting the file.
- **Map wiring can name the repo** — `"billing/cache"` settles a tie. The error's suggested fix now works.

### Removed
- **Checking out from the Maps page** — the Workspaces page does it.

### Fixed
- **Editing a map in the app kept only name and repos** — wiring and constants now survive.

---

## [v0.8.0] - 2026-10-30

### Changed
- **Claude Code plugin speaks maps** — it was still asking for stacks.
- **`/sprig:sprig-create` → `/sprig:sprig-checkout`**, plus a new `/sprig:sprig-release`.
- **The app's infra "Reset" is "Restart"** — matching the CLI.
- **`sprig ws create` is no longer deprecated** — for single repos and map slices.
- **Hints suggest commands that exist.**
- **README and user guide catch up** — no stacks, and every workspace verb has its `ws`.

### Removed
- **`sprig ws reset`** — it outstayed its one release. Use `sprig ws restart`.

---

## [v0.7.5] - 2026-10-30

### Added
- **Edit as JSON** — paste or load a virtual config. Sometimes the form is the long way round.

---

## [v0.7.4] - 2026-10-30

### Added
- **Virtual repos** — the config lives in sprig. Try before you commit.
- **One checkout, many configs** — register it under several names.
- **"virtual · not committed" badges** — on repos and their workspaces.
- **Write to repo** — a finished config becomes a `.sprig.json`.

### Changed
- **Workspace variables, one per line** — selectable, and no longer said twice.
- **Install shrinks from 109 MB to 87 MB** — it stopped packing what sprig never calls.
- **`sprig.exe` is a single file** — brings its own runtime. No slower for it.

---

## [v0.7.3] - 2026-10-30

### Added
- **Claude Code worktree layout** — `--worktree-layout claude` nests worktrees in `.claude/worktrees`.
- **Sibling path kept as a junction** — for muscle memory.
- **`reconcile` checks the junction** — rebuilds it; never touches a real folder.

### Fixed
- **Saving ports keeps your other settings** — the changelog toggle had been quietly reverting.
- **`init` ignores nested checkouts** — a worktree inside the repo isn't more repo.

---

## [v0.7.2] - 2026-10-30

### Fixed
- **Release clears the label and note** — no more inheriting "waiting on review".
- **Free workspaces stop wearing their last label** — it's a hint in the reuse picker now.

---

## [v0.7.1] - 2026-10-30

### Added
- **`sprig shell install`** — reruns shim setup once you allow scripts.

### Changed
- **The installer adds the `sprig cd` shims** — PowerShell and cmd move in place.
- **PowerShell's shim needs scripts allowed** — `sprig shell install` names the culprit.

---

## [v0.7.0] - 2026-10-29

Stacks are gone. Repos now describe what they **provide** and **need**, and **maps** wire slices of them together by capability name. Schema v1 starts fresh, with no migration: recreate stack-era workspaces by hand. Workspaces also finally say what they're for, rather than leaving you to decode branch names.

### Added
- **Self-describing repos** — per-module `provides` and `needs`, referenced as `${sprig.<capability>.<output>}`.
- **Maps** — compose a slice of repos, storing only `wiring` and `defaults`.
- **Nearest-wins wiring** — a sibling module first, then the map; gaps listed.
- **Pooled workspaces** — `sprig pool checkout`, `release` and `status`, capped by `maxSlots`.
- **`sprig ws refresh`** — resync to base, keeping installed deps.
- **Degraded workspaces** — failed setup is flagged rather than handed over as healthy.
- **Labels and notes** — `sprig ws label` and `sprig ws note`, editable any time.
- **`sprig here`** — which workspace, repo and module you're in. `--json` is versioned.
- **Tags** — `ws tag`, `ws untag`, `ws ls --tag`. Sprig stores them and asks no questions.
- **`sprig ws switch`** — onto a new branch, an existing one or a ref. The old branch is never touched (sprig can't tell if your PR merged, and won't guess).
- **Detached checkout** — `pool checkout --detached`, for reviews and repros.
- **Entry points** — `open` and `probe` on a capability; `ws urls [--probe]` and `ws browse`.
- **`sprig code`** — one VS Code window per workspace, titled and colour-tinted.
- **`sprig ws colour`** — pick a workspace's colour; each slot has a default.
- **`sprig cd` moves your shell** — via PATH shims in PowerShell and cmd. The installer doesn't add them yet.
- **Examples sandbox** — `scripts/sandbox` builds tiny repos to test against. Real codebases may stand down.

### Changed
- **`ws ls` and app cards lead with the label** — slot, branch and note beneath.
- **Branches read live** — `git switch` in a worktree no longer fools sprig.
- **`sprig create` is map-based** — `--map` or `--repo`.
- **`sprig ws reset` → `sprig ws restart`** — `reset` lingers as an alias for one release.
- **Release stops containers** — it no longer tears down networks and volumes.
- **`sprig cd` titles its window** under Windows Terminal.
- **The app honours `SPRIG_STORE`**, as the CLI always has.

### Removed
- **Stacks** — the command, the builder canvas, shared ports and repo `inputs`.

### Deprecated
- **`sprig ws create`** — use `sprig pool checkout`.

---

## [v0.6.2] - 2026-08-09

### Added
- **Claude Code plugin** — configure, create and tear down workspaces without leaving the editor. Lives in `plugins/sprig`; the app and CLI are untouched.

---

## [v0.6.1] - 2026-08-09

### Added
- **Clone a stack** — right-click a stack, pick "Clone…", name the copy. A slight variation no longer means wiring one from scratch.

---

## [v0.6.0] - 2026-08-09

### Added
- **`sprig path`** — prints a workspace's repo/module directory, for scripts and shell wrappers.
- **`--no-interactive` / `--ni`** — the "never prompt, just fail" opt-out to `-i`.

### Changed
- **Interactive by default at a terminal** — run a command bare and it walks you through the choices; scripts, pipes and CI stay non-interactive and fail fast instead of hanging.
- **`cd`/`path` fill in the blanks** — name what you know, get asked for the rest.
- **`sprig cd` is navigate-only** — it opens a window; `--print`/`--json` moved to `sprig path`.
- **`sprig ws rm <name>` confirms at a terminal** — `--yes` is now only for skipping the prompt (and still required in scripts).
- **Consistent, coloured output** — green success ticks, colour-coded drift state, aligned tables. `--json` stays plain.

---

## [v0.5.6] - 2026-08-09

### Changed
- **Hand-added compose files get auto-detected too** — point a new compose row at a real file and sprig proposes the same container-name/port rewrites, and declares their inputs, as on first add. Files you loaded or overrides you've edited are left alone.

---

## [v0.5.5] - 2026-08-09

### Fixed
- **Real `.env` values now win over the template** — a worktree seeds from your actual gitignored file, not the placeholder. The template only stands in when the file's genuinely absent.

---

## [v0.5.4] - 2026-08-08

### Changed
- **A teardown that can't finish is now kept, not lost** — flagged in the list instead of vanishing half-dismantled.
- **`sprig ws rm` is idempotent** — re-run after fixing the blocker and it finishes the sweep (deleting the already-deleted is fine).
- **A stopped Docker no longer eats the workspace mid-teardown** — containers weren't stopped, so the record stays for a retry.
- **`ws ls`/`ws info` call out a failed teardown**, and the app badges it — so you know what still needs a retry.

---

## [v0.5.3] - 2026-08-08

### Changed
- **`sprig create` now starts the workspace's infra** — matching the app. `--skip-infra` leaves it created-only.
- **A stalled Docker no longer fails a create** — the workspace is kept, with a nudge toward `sprig ws up`.

---

## [v0.5.2] - 2026-08-08

### Added
- **`sprig cd`** — open a new terminal in a workspace's repo or module, in the shell you came from. `-i` picks interactively; `--print` if you only want the path.

---

## [v0.5.1] - 2026-08-08

### Added
- **`sprig ws create -i`** — pick the stack, repos, modules and name interactively (esc steps back).
- **`sprig ws rm -i`** — pick a workspace to destroy, with confirmation.
- **Per-command help** — `sprig stack --help` lists that group's own commands.

### Changed
- **Workspace verbs now live under `ws`** — `sprig ls` becomes `sprig ws ls`.
- **Create and destroy show a live checklist**, grouped per repo — no longer just a frozen pause.
- **List commands render as tables** — coloured in a terminal, plain when piped.
- **The app's workspace "Remove" button is now "Destroy"** — same button, more terminal.

---

## [v0.5.0] - 2026-08-07

### Added
- **`sprig settings`** — view and set the port range and restricted ports from the terminal.
- **`sprig stack edit`** — amend a stack in place, instead of deleting and recreating it.
- **`ws`/`workspace` prefix on workspace verbs** — `sprig ws ls`, for anyone who likes their nouns first.

### Changed
- **`--json` works on every command now**, not just the ones that felt like it.
- **`sprig info` shows the whole workspace in one place** — repos, ports, drift, and live containers.
- **Stricter arg parsing** — `--flag=value` works, `--` ends options, and a typo'd flag errors instead of being quietly ignored.
- **Retired `sprig templates`** — it was `stack ls` in a hat.

---

## [v0.4.10] - 2026-08-06

### Changed
- **Selectable compose values are grey, not green** — colour is saved for values you've actually replaced.

---

## [v0.4.9] - 2026-08-06

### Added
- **Drag to reorder sources and repos** on the wiring canvas — the order sticks.
- **"Tidy" button** — reorders sources and repos to cut cable crossings.
- **Hover a repo to dim everything it isn't wired to** — a busy stack, untangled at a glance.

### Changed
- **The stack editor opens in a resizable window** — the canvas grows with it, not a cramped overlay.
- **Guided coachmarks block click-through** — advance with their own buttons, not the UI underneath.

---

## [v0.4.8] - 2026-08-06

### Fixed
- **New stack opens on a clean canvas** — a previous session's ports no longer linger there.

---

## [v0.4.7] - 2026-08-06

### Changed
- **`sprig update` narrates itself** — names the feed it's querying instead of sitting silent through the slow bit.
- **Workspace branches are flat `sprig--<workspace>`** (was `sprig/<workspace>`) — a stray `sprig` branch no longer wedges the whole namespace.

### Fixed
- **Create checks the target branch first** — a pre-existing branch is flagged in the form, not a raw git `fatal` mid-run.

---

## [v0.4.6] - 2026-08-06

### Added
- **`sprig update`** — install a newer release from the terminal (`--check` just reports one).

### Changed
- **Update notice moved to the nav** — a quiet entry above Settings, not a banner; click to install.
- **"Show me a working setup" lives in Learn** — beside the lessons, off the nav.

---

## [v0.4.5] - 2026-08-06

### Fixed
- **Compose editor no longer hides its last line** — the bottom padding scrolls into view.

---

## [v0.4.4] - 2026-08-06

### Added
- **`sprig open`** — launch the desktop app from the terminal, for when you want something more hands-on.

---

## [v0.4.3] - 2026-08-06

### Added
- **The `sprig` CLI ships with the installer** — bundled with the app and added to your PATH, so `sprig --help` works from any new terminal. Removed on uninstall; no admin needed.

---

## [v0.4.2] - 2026-08-03

### Added
- **"Update now" on the update banner** — install the new version in place, no trip to the About page.

### Changed
- **Dismissing the update banner sticks** — it stays gone until a genuinely newer release turns up.
- **The update banner keeps out of lessons** — hidden during the tour and guides so it can't shove the coachmarks off their targets.

---

## [v0.4.1] - 2026-08-02

### Added
- **New Learn lesson: "Split a repo into modules"** — a hands-on monorepo walkthrough in the sandbox.

### Changed
- **Coachmark callouts no longer cover what they're explaining** — they park on a side with room.
- **The learning path threads modules in** — the first lesson now hands off to the new one.

---

## [v0.4.0] - 2026-08-01

### Added
- **Monorepo support** — a repo can declare many **modules**, each with its own `.env`, compose and setup.
- **Each module gets a `path`** — the subdirectory it lives in; setup runs there and its paths resolve under it.
- **Modules are tabs** — in the repo preview and editor, with **+ Add module** and delete, down to zero.
- **Inputs stay shared, pinned above the tabs** — declared once, referenced from any module, no duplicating.
- **Adding a repo asks: one module or many** — define each module's path and name; sprig autodetects each.
- **Module path fields suggest directories** — click one and it lists subfolders, no typing required.
- **File fields autocomplete within the module** — `.env`, compose and template paths suggest from the module's directory.
- **One-line installer** — `irm https://raw.githubusercontent.com/ArcticGizmo/sprig/main/install.ps1 | iex`; no admin, self-updates in-app.
- **Verified downloads** — the installer checks each release against its published `SHA256SUMS.txt` and refuses a mismatch.

### Changed
- **Schema 3** — `env`/`compose`/`setup` moved inside modules. Old files fold into a single `app` module on load (rewritten on next save).
- **`sprig init` emits schema 3**, and the CLI groups a workspace's setup output by module.
- **`${sprig.*}` autocomplete triggers on `$`** and matches any dot-segment.
- **Module editor polish** — section cards, prominent tabs, and a live path-exists check.

---

## [v0.3.3] - 2026-07-28

### Added
- **Partial workspaces** — untick the repos you don't need before creating.
- **A deselected repo gets nothing** — no worktree, no `.env`, no compose.
- **Ports left with no consumer aren't provisioned** — sprig names them before you commit.
- **`sprig create feat --stack web+api --without web`** (or `--only api`) for the terminal.
- **Guided tour** — "Show me a working setup" spins up a throwaway sample to explore, then deletes it.
- **Spotlight coachmarks** — the tour dims the page and rings each thing as it explains it.
- **Learn library** — four hands-on lessons: register a repo, wire a stack, run a workspace, recover from drift.
- **All in a throwaway sandbox** — a separate demo store, never your real repos, gone when you leave.
- **A licence** — MIT, in case anyone was waiting on that.

### Changed
- **The repo editor explains what sprig scaffolded** for you, instead of a pre-filled form with no backstory.
- **The stack builder opens pre-wired** — review the auto-wiring instead of a blank canvas.
- **"Example" is now "Example shape"** — it's documentation for the stack, never a value.
- **Port restrictions tuck behind a "restrict…" link** until you actually want them.

---

## [v0.3.2] - 2026-07-26

### Changed
- **Updates now come from GitHub Releases by default** — no environment variable needed to find them.

---

## [v0.3.1] - 2026-07-26

### Added
- **Setup commands.** A repo declares `setup` steps (`npm ci`, `dotnet restore`) that run in the fresh worktree on create.
- **A failed install warns instead of rolling back** — the worktree stays put so you can finish it by hand.
- **Create and teardown get a live progress window** — a non-blocking checklist, one row per step, that you can leave open while you carry on.
- **Each step shows its state at a glance** — waiting, running, done, warned, or failed.
- **Install commands appear as sub-items, streaming their output** — watch each one scroll past instead of guessing whether it hung.

---

## [v0.3.0] - 2026-07-25

### Added
- **Visual stack builder.** Drag repos, ports, and cables on a canvas instead of filling in a form.
- **Auto-wire.** One click maps every input to a port by convention, leaving anything you typed alone.
- **Transform nodes.** Fold several ports into one value — URLs, connection strings — with a per-line expression editor.
- **Shared ports.** Point two repos at one port on purpose; renaming it follows every binding.
- **Clickable env overrides.** Set a value straight from the file view, matching the compose overlay.
- **Undeclared inputs show as quick-add chips** — reference `${sprig.*}` first, declare it after.
- **One-click template guesses** for hard-coded local ports in URLs and connection strings.
- **"Delete config"** resets a repo's sprig state.

### Changed
- **The canvas is the only stack builder now — the form is retired.**
- **Saving a stack clears ports nothing uses.**
- **The repo picker refreshes when the registry changes.**

---

## [v0.2.0] - 2026-07-23

### Added
- **Per-input port restrictions.** Pin an input to fixed host ports with `"allowedPorts": "8100-8103"` — for the Auth0 callbacks you can only pre-register so many of.
- **Seed env files from templates.** An env override can seed from committed files like `.env.template` instead of clobbering with an empty one.
- **Auto-start Docker infra on workspace create.** New workspaces bring their containers up straight away; the detail view shows live container status.
- **Import/export stacks in the app.** Share a stack as a `.json` file, with a nudge to register any repos this machine hasn't met.
- **Dev builds get their own store.** A dev build uses `sprig (Dev)`, wears a pink `DEV` badge, and won't clobber your installed copy's data.

### Changed
- **A repo can override several compose files.** `compose` is now an array (monorepos keep several). **Breaking:** schema is now `2` — rewrite `"compose": { … }` as `"compose": [ { … } ]`, or re-run `sprig init`.
- **Adding a repo drops you straight into its editor** — no more returning to the list with the config a step away.
- **Scaffolding only overrides env files it can safely clobber.** Untracked files get overridden; committed ones become seed templates instead.

---

## [v0.1.0] - 2026-07-22

The first release. sprig runs isolated copies of your repos in parallel, so you can build a feature and a hotfix side by side without them colliding.

- Spin up isolated copies of one or more repos 
- Each workspace gets its own git **worktree** and branch, with your main checkout left untouched.
- Each workspace gets **non-colliding ports** (from a configurable range, with ports you can mark off-limits) and its own **docker infra** via a generated compose file.
- **Stacks** wire several repos together — a repo declares the inputs it needs, the stack supplies every value.
- **Drift-safe** — detect and repair a deleted or orphaned worktree, so a half-cleaned-up workspace is always recoverable.
- **Desktop app** with a guided Home → Repos → Stacks → Workspaces journey, port settings, and update notifications with in-app install.
- **CLI** covering everything the app does, with `--json` on read commands for scripting.
