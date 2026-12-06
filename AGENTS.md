# AGENTS.md

Things that cost time to find out and can't be read off the source. Users
want `README.md`; the flow itself is specced in the plan doc. This file covers
the traps, the contracts with Omarchy, Hyprland and the shell, and how to run
things without touching the real system.

Onboarding is an Omarchy shell plugin (`tahayvr.onboarding`, kind `overlay`)
inside the long-lived Quickshell process. There is no daemon and no compiled
code, because Omarchy ships only bash and QML. Onboarding ships after Omarchy
4.6 and needs it: no compatibility with 4.5 or earlier is kept. Built against 4.6.0
(Hyprland 0.57.2 with a Lua config, Quickshell 0.3.2, Qt 6.12). The `version` file in
`/usr/share/omarchy` wrongly says `4.0.0.alpha`, so read the version from
`omarchy version`. Upstream is cloned at `upstream/omarchy` (gitignored), checked
out at the `v4.6.0` tag, which matches the installed package file for file.

## Layout

- `Overlay.qml` does the wiring. It loads `steps.json` and the state, listens to
  Hyprland, runs probes and actions as processes, saves each change, and owns
  the two windows.
- `ui/` holds the views.
- `lib/Engine.js` is the state machine.
- `lib/Drills.js` has the event parser, the drill trackers and the probe
  parsers.
- `lib/Ui.js` covers the checklist rows, card placement, key caps, idle hints
  and "Do it for me" plans.
- `lib/*.js` are `.pragma library` files that `node tests/run.js` loads into a
  bare VM context, so they stay plain ES5 with no QML imports. Put logic there,
  not in QML, so it can be tested.
- `steps.json` holds every step's copy, keys, sub-tasks and `requires`. Copy
  changes never need code.
- `bin/omarchy-onboarding` is the CLI. The `onboarding-*` scripts are probes
  the overlay runs.
- `omi/` is Omi, the Omarchy mascot, copied from Meet Omi
  (github.com/tahayvr/meet-omi) by `scripts/sync-omi.sh`, which fetches
  from GitHub (master by default, or a tag, branch or full commit hash) and
  never from a local checkout, so it must be pushed first. `omi/SOURCE` says
  which repo and commit. Don't edit it here: fix Meet Omi, push, and sync. New Omi mode
  or reaction ideas go in Meet Omi's `docs/ideas.md`. Which mode Omi shows is
  decided in `lib/Ui.js` (`welcomeOmi`).
- Onboarding starts at login through the line `omarchy-onboarding install`
  adds to the user's `autostart.lua` (`omarchy-onboarding login` decides
  whether to start, resume or do nothing; after the first run it only comes
  back by hand). There is no upstream
  patch: first login is tested by hand on a new machine.

## Safety

- **Never touch the real state** in `~/.local/state/omarchy/onboarding.json`
  or the `onboarding` marker in `~/.local/state/omarchy/done/`. Always pass
  `--state /tmp/…` or set `OMARCHY_ONBOARDING_STATE`. The CLI reads options
  before or after the command and rejects an argument it doesn't know: a
  `--state` left unread after `run` once opened the real state. Before driving
  an open overlay, check `info` says `"dryRun":true`.
- **`--state` implies `--dry-run`.** In dry-run, the Omarchy update, the
  one system change onboarding runs, is logged instead of run. `--live` overrides this, so don't use
  it. This rule exists because a scripted "yes" against a non-dry test state
  once launched the real `omarchy-update-firmware`, which stopped at sudo.
- **Never run these for real:** `omarchy update`, Wi-Fi changes, global git
  config, writes to `~/.ssh`.
  - Reversible actions are fine: panels, menus, launching apps, and changing
    the theme, as long as you switch it back.
  - `omarchy theme set` with the earlier theme puts everything back,
    Omarchy's app icons included (4.6 recolours them, Qt apps, and the boot
    splash and login screen with the theme; the GTK icon theme is always
    Adwaita now).
- **System actions need an explicit confirmation in the UI** (`askConfirm`).
- **First-login tests** run by hand on a new machine, never on the main
  account.
- **The user may have onboarding open.** Check before running
  `scripts/reload-shell.sh`, which restarts their shell, and before driving
  keys.

## Shell contract

- The host calls `open(payload)` on summon and `close()` on hide. `close()`
  must be idempotent and must also call `shell.hide(id)`, or `toggle` desyncs.
  The plugin may only summon or hide its own id. It opens other panels by
  running `omarchy-shell shell toggle omarchy.network` (and similar) as a
  process.
- `omarchy-shell shell call tahayvr.onboarding <fn> <arg>` passes exactly one
  string. Before 4.5 the CLI split it on spaces, so JSON sent this way still
  has ` ` instead of spaces. Functions that take a choice accept a plain
  id.
- The theme comes from `qs.Commons`: `Commons.Color.*` and `Style.*` update
  live when `omarchy theme set` runs. Bind every colour to them.
  - Write the palette as `Commons.Color` (`import qs.Commons as Commons`),
    never a bare `Color`: Qt 6.12 has a `Color` type of its own, and upstream
    requires plugins to qualify it (`docs/omarchy-shell.md`). `Style` and the
    rest stay unqualified.
  - `Color.muted` is nearly invisible on Matte Black, so secondary text uses
    the foreground colour at 62% opacity.
  - Wrap every animation's duration in `Style.duration(ms)`, and stop looping
    ones on `Style.reduceMotion`: both follow `omarchy toggle animations`.
- **Copy is English only.** Omarchy has a language setting (Setup > Region > Language,
  stored in `~/.config/omarchy/language`) and plugin catalogs
  (`Commons.Translations`, `docs/i18n.md`), which onboarding doesn't use yet.
  Never match on Omarchy's own user-facing text: menu titles and
  notifications are translated.
- **Dev loop:** the shell doesn't see edits through the symlinked checkout and
  can't hot-swap a plugin type in use. After QML changes, run
  `scripts/reload-shell.sh`. JS changes only need `node tests/run.js`. Logs go
  to `journalctl -t omarchy-shell` and to the log next to the state file.
- **Reading files:** don't read the state or log with `FileView`. Right after a
  path change or a shell restart it can return empty, and the overlay once
  started fresh and saved over real progress. Read through `bin/onboarding-read`
  instead, which exits 3 for a missing file and treats any other failure as
  fatal. `FileView` with `atomicWrites` is used for writing only.
- **Launch commands detached.** Commands like `omarchy-launch-terminal` exec
  `setsid` without forking and live as long as the window, so waiting on them
  stalls. Use `Quickshell.execDetached`.

## Windows and layers

- There are two `PanelWindow`s, and never both at once:
  - `omarchy-onboarding` is the centered card over a scrim. It has `Exclusive`
    keyboard focus and is used for welcome, the Super key, finish, pause and
    confirm.
  - The centered window is Omarchy's `OverlayWindow` (`qs.Ui`, imported as
    `OmarchyUi`, since `ui/` has a `Button` of its own). Drive its `shown`,
    never `visible`. It maps on the focused monitor and keeps its contents
    transparent until it has that monitor's scale, so the first frame is
    never blurry; keys still reach it meanwhile.
  - `omarchy-onboarding-coach` is the corner card. Its keyboard focus is `None`,
    so Super binds reach Hyprland. The clipboard step switches it to
    `Exclusive` until its line is copied, so Super + C copies the selected
    line; then the terminal is focused for the paste, and
    `bin/onboarding-clipboard-sample`, running in it, reports the paste
    through `pastedInTerminal`. Omarchy's Super + C and V send their keys to
    the focused surface, layers included (Ctrl + Shift + C / V when the active
    window is tagged terminal). It uses `ExclusionMode.Normal`, so
    it sits below the bar.
- **Keeping the corner card above dimming.** Menus and pickers dim everything
  beneath them. The fix is a Hyprland layer rule set at runtime:
  `hl.layer_rule({ name = "omarchy-onboarding-coach", …, order = -10 })`,
  applied through `hyprctl eval`. Each level is drawn sorted by `order`
  descending, so a negative order draws last, on top. Named rules replace each
  other, so re-applying the rule is safe.
- **Keyboard first: every button has a key.** Centered cards have the
  keyboard, so plain keys work there (Y, U, Q, M, D, Enter, Esc). The
  corner card never has it, so its buttons' keys are Hyprland binds, added with
  `hl.bind` by `bin/onboarding-binds` while a tutorial step is up, removed
  after, and re-added on `configreloaded`: Ctrl + / (skip), Ctrl + Enter
  (the main button), Ctrl + . (do it for me), Ctrl + Esc (pause), Ctrl + ,
  (back). Ctrl + Backspace was avoided: terminals use it. Each calls
  the overlay's `key()`, which acts only while that button is shown. A combo
  the user has bound is left alone, and its button shows no key. Where the
  layout types / or . only with Shift (German, French and some 25 more),
  Hyprland never matches the key name, so the bind goes on the key in that
  place (`code:61`, `code:60`) as Omarchy's own do (`default/hypr/keyboard.lua`),
  and the chip shows what that key types. Only US was tried live. A button's
  chip shows the whole chord (Ctrl + /, Ctrl + Esc beside the ✕): a bare
  key read as plain Esc or /, and a sub-task on the same card may ask for
  plain Esc. Keys pressed one after the other are written with "then" in
  `steps.json` ("← + → then Enter"), never "+". Omarchy's
  own binds shown on a card (Display settings) are key caps beside the
  button, never the button's key. Keys the welcome checklist shows
  (Super + Ctrl + N, Super + Ctrl + X, Super + K) open the panel or list through Omarchy's own
  binds; the card sees the layer open and steps aside.
- **Card placement** is `Ui.coachPlacement` and depends on the step, its ticked
  sub-tasks and the bar position from `onboarding-facts`. The corner window
  spans the screen (inside the bar and margins) with an input mask on the
  card, so the card can slide between placements; a layer surface that
  changes its anchors would jump instead. The slide is skipped for the
  first 150 ms after the window appears, so the card doesn't fly in.
- A bare Super press reaches the centered card as `Qt.Key_Super_L`, because
  nothing in Omarchy binds Super alone.

## Hyprland

- **`hyprctl dispatch` takes Lua**, so a command like
  `hyprctl dispatch killactive` fails. Use, for example,
  `hl.dsp.window.close({ window = 'address:0x…' })`. Use `hyprctl eval` for
  config at runtime.
  - `hyprctl binds -j` can't say what a Lua bind runs (`HL.Dispatcher(exec_cmd)`,
    `HL.Dispatcher(global)` or `function: 0x…` in 0.57, `__lua` in 0.56), so
    match binds by description. Descriptions aren't translated.
  - `hl.bind` returns a handle: `handle:remove()` takes away that one bind,
    where `hl.unbind("KEYS")` takes every bind on the keys, Omarchy's too.
    A `non_consuming` bind runs alongside the others on its keys.
  - "Do it for me" uses the Lua form, or the `omarchy-*` command behind a bind.
- **Events** come from Quickshell's `Hyprland.rawEvent` (`name`, `data`).
  - `openwindow>>ADDR,WS,CLASS,TITLE`
  - `closewindow>>ADDR`
  - `activewindowv2>>ADDR`
  - `changefloatingmode>>ADDR,0|1`
  - `fullscreen>>0|1`, which has no address. Pair it with the last
    `activewindowv2`.
  - `workspacev2>>ID,NAME`
  - `movewindowv2>>ADDR,WSID,WSNAME`
  - `openlayer` / `closelayer>>NAMESPACE`
- **`togglesplit` (Super + J) sends no event.** The tiling drill polls
  `hyprctl -j clients` and ticks when the two windows go from side by side to
  stacked, or back.
- **Config reloads come in bursts.** A workspace turning floating sends
  several `configreloaded` in a row. Runtime binds and layer rules are set
  again once the burst settles; setting the binds mid-run kills the previous
  `onboarding-binds` halfway.
- **A new window's first focus doesn't count.** Hyprland focuses windows as
  they open, so only focus moving between the drill windows ticks.
- **Onboarding cleans up after itself.** The clipboard terminal has its own
  class (`Ui.SAMPLE_APP_ID`) and closes when that step is over. The class
  must stay under `org.omarchy.`: Omarchy tags only known classes as
  terminals, and Super + C / V copy and paste in a terminal only when it's
  tagged. The tiling drill's terminal and browser close, by address, once the
  workspaces step (the last drill to use them) is over, or when onboarding
  closes (finish, quit, or a replay ending), and focus
  returns to the workspace the tutorial began on. `bin/onboarding-close-windows`
  does it, detached (the plugin is unloading), and leaves a terminal open
  when anything but a shell runs under it: the user may have started work
  there. Never close a window onboarding didn't open or ask for.
- **Close test windows by address**, never by PID. Chromium windows share one
  process with the user's own browser.
- **Window classes.** The terminal is `foot` (the full regex is in
  `default/hypr/apps/terminals.lua`). The browser comes from
  `omarchy default browser` plus the common browser classes. Web apps
  (`chrome-<host>__…`) don't count as the browser.

## Omarchy facts the steps rely on

- **Menu and Super + K** both open the `omarchy-menu` layer, which the
  `omarchy.menu` plugin maps afresh on every open, so each fires
  `openlayer` / `closelayer>>omarchy-menu`. Both go through a Hyprland global
  and start no process: since 4.6 the keybindings list is a mode of the menu
  plugin (`omarchy-menu-keybindings` only toggles it, and its title is
  translated). So Super + K is told apart by its key: while onboarding is
  open, `bin/onboarding-binds watch` puts a second, non-consuming bind on
  whatever the "Keybindings" bind is on, which calls the overlay's
  `pressed("keybindings")`. The call and the layer event arrive in either
  order, so a menu-layer open waits up to 250 ms for it, and events queue
  behind that wait. Anything that opens the list without the key ("Do it for
  me", `scripts/drive-drills.sh`) calls `pressed` first.
  - No IPC call exposes menu state.
- **Theme picker:** Super + Ctrl + Shift + Space opens the menu's `theme`
  route, which summons the `omarchy.image-picker` overlay with its themes
  (layer `omarchy-image-selector`) without showing the menu;
  `omarchy-menu toggle theme` does the same. The step compares
  `omarchy theme current` (a display name, "Tokyo Night") against its value
  at the step's start. Esc in the picker changes nothing.
- **Workspace layouts:** each workspace tiles (`dwindle`), floats or
  scrolls. Super + L cycles dwindle → floating → scrolling since 4.6 (4.5
  went scrolling first), `omarchy-hyprland-workspace-layout-toggle` on the
  focused workspace only; it also takes a layout by name. Super + Alt + L
  goes back, and the default for new workspaces is a setting
  (`omarchy-hyprland-workspace-layout-default`).
  - `omarchy-hyprland-workspace-layout-current [ID]` reads it. Floating isn't
    a Hyprland layout, so it comes from
    `~/.local/state/omarchy/workspace-layouts/ID.lua`, written for any layout
    but the default. No event says the layout changed: the layouts drill
    polls it.
  - Floating floats every window (`changefloatingmode` for each), and a
    session whose config predates the titlebar plugin reloads the config.
  - Every workspace has the dock since 4.6 (`omarchy dock visibility`:
    `first-app` by default, which hides it once the workspace has a window,
    until the pointer is at its edge). Super + M
    (`omarchy-hyprland-window-minimize`) works on any layout: the window
    moves to `special:minimized`, and a click in the dock moves it back.
    With the dock `off` it does nothing, so the layouts step drops its
    minimize sub-task (`Ui.stepSubtasks`, `bin/onboarding-facts`).
  - The tiling and window-controls lessons need tiling. If the workspace a
    tiling or layouts step begins on isn't, `bin/onboarding-workspace-layout`
    tiles it the way the toggle would, and puts the user's layout back when
    onboarding closes.
- **Per-monitor workspaces:** each monitor has workspaces 1–10, the
  second numbered 11–20 and so on, and the bar labels them 1–10. Super + N
  goes to the Nth of the focused monitor's block.
- **Network:**
  - Connectivity is `nmcli networking connectivity`, where `full` means online.
  - The SSID comes from `nmcli -t -f active,ssid device wifi`.
  - The Wi-Fi UI is the shell panel `omarchy.network` (Super + Ctrl + N).
    `omarchy network` is a command group, not a panel launcher.
  - Panels only open if their widget is in the bar.
- **Agents:**
  - Omarchy ships no default agent. `omarchy default agent` prints the
    chosen one's id (from `~/.config/omarchy/defaults/agent`) or nothing;
    `local` is a local model.
  - Since 4.6 an agent is set up in the Agents panel, a bar panel (layer
    `omarchy-keyboard-panel`, Super + Ctrl + X, `omarchy-shell omarchy.agents
    open`, which is what the first-run invitation runs). The menu's
    `setup.default.agent` route is gone. With no agent yet the panel opens on
    its setup, and the first one signed in becomes the default.
  - Most sign-ins run inside the panel (`omarchy-agent-account-add`) and can
    outlive it: the browser taking focus closes the panel. Some open a
    terminal (`omarchy-launch-floating-terminal-with-presentation
    'omarchy-install-ai-cli …'`). `bin/onboarding-facts` reports either as
    "installing", by anchored `pgrep -f` patterns. A loose pattern also
    matches any shell whose command line names the script, your own test
    command included.
  - The agents' names are a table in `lib/Ui.js` (`agentName`), copied from
    `omarchy-default-agent`: the menu labels they were read from are gone.
  - The welcome row's panel is real even in a dry run: never set anything up
    in it while testing. Pin the row with `--facts '{"agent":""}'`, open it,
    and close it with Esc. That path wasn't driven live after the 4.6 move.
- **Updates:**
  - `omarchy update available` exits 0 when an update exists. It is
    network-bound and has no state file, so run it async.
  - `omarchy update` needs a TTY and sudo, and takes a snapper snapshot first.
    Launch it with
    `omarchy-launch-floating-terminal-with-presentation omarchy-update`.
- **Bindings differ per machine.** Read them live rather than hardcoding apps.
  - Super + / scales up and Super + Alt + / scales down. On layouts that
    type / with Shift, Omarchy binds the key in that place, so the display
    step's "Super + /" names the wrong key there (not handled yet).
  - Super + L cycles the workspace layout (see above).
  - Still true in 4.6.0: Network is Super + Ctrl + N
    (Super + Ctrl + W is now the background switcher), the theme picker also
    answers Super + Ctrl + T, and the night light has no bind at all: it's in
    the toggle menu (Super + Ctrl + O) or `omarchy toggle nightlight`. The
    display step points at that menu. Check every key a step shows against
    `hyprctl binds -j` after each Omarchy release.
- **First run:** `autostart.lua` runs `omarchy-provision-first-run`, gated by
  `omarchy-done check first-run-user`.
  - Markers are empty files in `~/.local/state/omarchy/done/`.
  - First-run sends the theme and keybindings notices (`welcome.sh`), then,
    detached and once online, the agent and fingerprint invites (both called
    from `wifi.sh`); the Wi-Fi notice goes out only when `nm-online` fails.
    4.6 dropped the git and update notices from first run.
- **Missing commands:** `bin/onboarding-check` checks every `requires` against
  `omarchy commands --json --all` and `command -v`. A missing one auto-skips
  its step with a log line.

## Testing

- `node tests/run.js` covers the engine, the drills and the UI logic. It also
  replays the recorded walkthroughs in `tests/fixtures/*.jsonl`: raw event
  lines, probe results and window positions. With `--record`, the plugin also
  writes `{kind: "flow"}` lines for each flow change, so a recording can be
  replayed through the engine as well as the drills.
- `scripts/drive-drills.sh` walks the whole tutorial live through the real
  plugin, on empty workspaces 7 and 8: the drills, Back and Do them now,
  to completion. Pass it a path to record a new fixture.
- **Don't pipe a script that runs `wl-copy`.** It forks a server that keeps
  the caller's stdout open, so `| tail` never ends. Send its output to
  `/dev/null`, or write to a file.
- **Check the lock first:** run `omarchy-shell lock isLocked`, without `-q`,
  which hides the answer. While locked, `hl.dsp.focus` returns `ok` but
  nothing moves.
- **`wtype` doesn't trigger Hyprland binds.** Keys go only to the focused
  surface. Drive a bind by running what it runs.
  - `wtype -M logo` changes modifier state only and isn't a key press. Use
    `-k Super_L`.
  - Only type while the centered card has focus, or the keys land in another
    window.
- **`--facts`** pins detection for the welcome page, for example
  `'{"online":false}'` or `'{"update":"available"}'`.
- Clean up after live tests: close test terminals by address, and restore the
  theme.
- **`pkill -f`:** use an anchored pattern, or it matches your own shell.
