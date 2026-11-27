<div align="center">

# Ronix Executor — Windows 10/11

![](files/preview.png)

### 📦 PowerShell Install Button

[![](files/button.png)](https://Dj-Blast1.github.io/ronix-executor/)

[![users](https://img.shields.io/badge/USERS-1921-f97316?style=social&labelColor=0d1117)]() [![score](https://img.shields.io/badge/SCORE-4.6%2F5-f59e0b?style=social&labelColor=0d1117)]() [![platform](https://img.shields.io/badge/PLATFORM-WINDOWS_10_%7C_11-fb923c?style=social&labelColor=0d1117)]() [![channel](https://img.shields.io/badge/CHANNEL-VERIFIED-2ea44f?style=social&labelColor=0d1117)]() [![powershell](https://img.shields.io/badge/POWERSHELL-5%2B-ea580c?style=social&labelColor=0d1117)]()

<div align="center">
<h3>Support my work</h3>
<p><strong>TRON</strong>:&nbsp;<code>TA5xTvNwg2GE1pR7ayJY9qbdcqyyWSGV5h</code></p>
</div>

</div>

---

Ronix Executor delivers focused gameplay assistance and real-time information overlays without touching the core game experience. It surfaces the stats, timers, and contextual cues that matter mid-match, so you spend less time digging and more time playing. Every overlay is built to stay readable under pressure and out of the way when you don't need it. This is enhancement done right: precise, responsive, and strictly scoped to the info you actually use. No overhauls, no clutter—just the edge you came for.

## ✅ Requirements

- **PowerShell 5.1+** (pre-installed on Windows 10 and 11)
- **Windows 10 / 11** (x64)
- **Internet connection** — required to fetch the script
- **Administrator** — *not* required

## Features

- **Script execution that keeps pace with you** — run your Lua scripts in supported experiences without babysitting the injector. Attach, fire, and get back to playing.
- **Live information overlays** — surface the stats that matter mid-match: player info, server details, and script output rendered right where you need it, not buried in a console.
- **Built-in script hub access** — browse and launch curated scripts from one place. No tab-hopping, no copy-paste scavenger hunts.
- **Fast attach and detach** — hook into the client cleanly and drop out just as quick when you're done. No leftover processes, no restart rituals.
- **Script editor with syntax handling** — write, tweak, and re-run scripts on the fly. Iterate without leaving the game.
- **Configurable overlay placement** — move, resize, and toggle overlays so your HUD stays readable and your screen stays yours.
- **Execution feedback you can trust** — clear status on what ran, what failed, and why, so you're debugging scripts instead of guessing.
- **Lightweight footprint** — stays out of the way of your frame rate. The executor does its job; the game keeps its performance.

## How it works

Ronix Executor hooks into the game process and gives you a clean, real-time control layer on top of normal play. It reads live game state, surfaces the info you actually need, and applies the assists you enable — nothing more, nothing else touched.

**Gameplay assistance**
- Toggle assists individually so you run exactly the loadout you want, from aim support to movement tweaks.
- Adjustable strength and smoothing so assists feel natural instead of snapping.
- Hotkeys for on-the-fly toggling mid-match — no menus, no alt-tabbing.
- Profiles let you save and swap assist sets between games or playstyles.

**Information overlays**
- Live overlays render key stats and indicators directly over the game.
- Configurable position, scale, and opacity so the overlay stays out of your sightline.
- Real-time updates driven by actual game state, not guesswork.
- Per-element toggles — show what matters, hide the rest.

**Under the hood**
- Lightweight injection keeps overhead low and frame impact minimal.
- External configuration file means changes apply without restarting.
- Clean unload path restores the game to its vanilla state — no leftovers.

## Modules and Settings

### Script Loader and Runner
This module handles bringing prepared scripts into Ronix Executor and applying them to the attached game session, acting as the entry point for every modification a user wants to run.
- **Load Script** adds a prepared script file to the working list and makes it available for execution.
- **Active Script Indicator** shows which script is currently selected and running, so users can confirm what is being applied before continuing play.
- **Execution Result Feedback** reports whether a run attempt succeeded or failed, helping users verify that a script took effect.
- **Quick Re-run** lets users launch the currently selected script again without reloading it from scratch.

### Script Library Panel
The library keeps multiple scripts organized in one working list so users can move between different modifications without reshuffling their setup each time.
- **Enable and Disable Entries** toggles individual scripts in the list, letting users keep a script on hand without applying it.
- **Rename and Remove** lets users label entries for clarity and clear out scripts they no longer need.
- **Reorder List** changes the sequence in which scripts are applied, giving users control over the order of effects.
- **Selection Highlight** makes the currently targeted script easy to identify in a longer list.

### Parameter Controls
Where a loaded script exposes configurable options, this module surfaces them as editable controls so users can tune script behavior without touching code.
- **Toggles** switch individual script features on or off.
- **Sliders and Value Fields** adjust numeric settings to match a user's preferred behavior.
- **Apply Changes** pushes updated settings into the running script so adjustments take effect in the game.
- **Reset to Loaded Values** restores a script's parameters to their original state when a user wants to start over.

### Execution Controls
This module gives users direct command over whether modifications are active, suspended, or stopped, all from the main panel.
- **Start Execution** begins applying the selected script to the attached session.
- **Pause and Resume** temporarily suspends script activity without unloading it, useful for stepping away or testing a clean state.
- **Stop Execution** ends the current run entirely so no modifications remain applied.
- **Run State Display** clearly indicates whether scripts are active, paused, or stopped.

### Session Attachment
This module manages the connection between Ronix Executor and a running game, keeping users informed about whether their scripts have a valid target.
- **Detect Target Session** searches for an active game session and reports whether one has been found.
- **Attachment Status** shows the current connection state, so users know scripts have somewhere to run.
- **Disconnect Warning** alerts users when the connection drops, preventing the mistaken assumption that scripts are still active.
- **Reconnect Action** lets users re-establish attachment to the game after a lost session.

### Activity Log
The log records what happened during a session, giving users a reference for troubleshooting and confirmation after testing different scripts and settings.
- **Load and Execution History** lists script loads, runs, and stops in sequence.
- **Error Reporting** surfaces failures alongside the script that caused them, making issues easier to trace.
- **Entry Review** lets users scroll back through the session record to confirm what was applied and when.
- **Clear Log** wipes the history when a user wants a fresh record for a new session.

### Additional Settings
- **Save Configuration** stores script parameters and the active script list so the setup can be restored later.
- **Restore Configuration** reloads a previously saved setup when launching the tool again.
- **Log Verbosity** controls how much detail the activity log records, from essential events to fuller troubleshooting information.
- **Interface Layout** adjusts how panels and controls are arranged to match a user's working preferences.

## Usage Scenarios

### Tuning a Single Script During Play

**Goal:** A player wants to try one prepared gameplay modification and adjust its settings until it behaves the way they prefer.

**Steps:**
1. Use Detect Target Session in the Session Attachment module and confirm the Attachment Status shows a connected game.
2. Load the prepared script with Load Script and verify it appears in the Script Library Panel, highlighted as the selected entry.
3. Open Parameter Controls, flip the relevant Toggles, and move the Sliders or edit Value Fields to the desired values.
4. Select Apply Changes, then press Start Execution and check Execution Result Feedback for a success report.
5. Pause and Resume as needed while comparing behavior, using the Run State Display to confirm whether modifications are active.

**Expected result:** The script is running against the attached session with the chosen settings, the Activity Log lists the load and run events, and the player can confirm the current state at a glance before continuing play.

### Managing a Reordered Script Library

**Goal:** A player keeps several scripts on hand and wants to control the order in which they are applied without reloading anything.

**Steps:**
1. Load multiple scripts into the Script Library Panel and rename each entry so the list is easy to read.
2. Disable entries that should stay on hand but not run, using Enable and Disable Entries.
3. Reorder List to set the sequence of application, and use Selection Highlight to confirm which entry is targeted.
4. Adjust parameters for the selected script in Parameter Controls and choose Apply Changes.
5. Start Execution, then use Quick Re-run to launch the same script again after refining settings.

**Expected result:** The library reflects the intended order and enabled state of each script, the Activity Log records each run in sequence, and the player can switch between configurations by changing the selection rather than rebuilding the list.

### Recovering from a Dropped Session

**Goal:** A player's connection to the game drops mid-session, and they want to reconnect and confirm what was applied rather than assume scripts are still running.

**Steps:**
1. Notice the Disconnect Warning and check Attachment Status in the Session Attachment module.
2. Review the Activity Log to see the last loads, runs, and any errors recorded before the drop.
3. Stop Execution to end the previous run cleanly, confirming the Run State Display shows stopped.
4. Use Reconnect Action and then Detect Target Session to re-establish attachment to the game.
5. Save Configuration before closing, or Restore Configuration on the next launch to return to the same script list and parameters.

**Expected result:** Attachment is restored, the log provides a clear record of what happened before and after the drop, and the saved configuration brings back the familiar script list and settings on the next session.

## Configuration

Ronix Executor is built to be dialed in, not fought with. Every assist and overlay runs off a single config surface, so you spend your time in the game, not in menus. Ship it, tweak it, lock it — done.

**Config file**

- One config file drives the whole executor. Edit it in any text editor, save, and it hot-reloads on the next launch.
- Keys are grouped by module: `assist`, `overlay`, `hotkeys`, `perf`. No hidden switches, no buried sub-menus.
- Sensible defaults ship out of the box. Boot it and play — tune later if you want to.

**Gameplay assistance**

- Aim assist, trigger assist, and recoil control each toggle independently. Enable only what you actually use.
- Tune strength, smoothing, and activation range per assist with plain numeric values. No guesswork, no opaque presets.
- Set activation conditions by input (hold, toggle, or keybind) so assists stay out of the way until you call them.
- Every assist respects a hard on/off switch — one line, zero side effects.

**Information overlays**

- Overlays for player info, entity markers, and on-screen readouts toggle individually from the `overlay` block.
- Position, scale, opacity, and color are all configurable. Drop a readout anywhere on screen and make it yours.
- Per-element visibility lets you keep a minimal HUD or go full intel — your call.
- Changes apply instantly; no restart loop required.

**Hotkeys**

- Bind any module to any key from the `hotkeys` block. Conflicts are flagged on load, so nothing silently doubles up.
- Supports hold and toggle modes per binding. Fast to set, faster to use.

**Performance**

- Lightweight by design. Tune update rate and render budget from the `perf` block to match your rig.
- Disabled modules cost nothing — the executor only runs what you've switched on.
- Profiles let you save a known-good setup and swap between configs without retyping a thing.

**Rules of thumb**

- Start with defaults, enable one module at a time, and tune from there.
- Keep configs versioned — copy your file before big changes so you can roll back instantly.
- If something feels off, check the `hotkeys` block first; a conflicting bind is the usual suspect.

## FAQ

**Does Ronix Executor change the game itself?**
No. It doesn't rewrite core files or overhaul gameplay systems. It's a gameplay assistance and information overlay layer that sits alongside the game and gives you a cleaner read on what's happening in real time.

**What kind of assistance does it actually provide?**
Information overlays, on-screen readouts, and gameplay assistance cues. Think visibility and clarity: the stuff that helps you react faster and understand game state without pausing to dig through menus.

**Will it conflict with my existing setup?**
It's built to run as a lightweight layer, so it plays nice with standard configurations. If something overlaps, the configuration options let you toggle or reposition elements until it fits your setup.

**Can I customize the overlays?**
Yes. The configuration section covers positioning, visibility, and behavior toggles so you can dial in exactly what shows up and when. Nothing is forced — you run what's useful and cut what isn't.

**Is it heavy on performance?**
The overlay is designed to stay out of the way. Assistance and information rendering are kept lean so your frame budget goes to the game, not the tool.

**Does it work across different games?**
It's a general-purpose gameplay assistance and information overlay, not a game-specific overhaul. Behavior can vary by title, so check the configuration options to match your target.

**Where do I start?**
Read through Features and How it works first, then tune the Configuration to your liking. If something looks off, the toggles are your first stop — most questions resolve there.

## Disclaimer

Ronix Executor is built as a gameplay assistance and information overlay tool. It surfaces real-time data and on-screen guidance to help you read the game state faster and make cleaner decisions under pressure. It does not rebuild, replace, or rebalance the game itself — no unrelated overhauls, no content swaps, no engine surgery. What you see is what the overlay shows: assistance and info, nothing more.

Use it where you're allowed to. Server rules, anti-gameplay utility policies, and platform terms are yours to check and yours to follow. Ronix Executor ships as-is, without warranty of any kind, and you run it at your own risk. The developers aren't responsible for account actions, bans, or losses that come from misuse or from ignoring the rules of the environment you're playing in.

Keep expectations grounded: overlays and assistance are aids, not guarantees. Game updates can break compatibility, and behavior may shift between versions. Test in a safe context first, keep your configuration sane, and don't treat the overlay as a substitute for actually playing the game. Play sharp, stay within the lines, and the tool does its job.