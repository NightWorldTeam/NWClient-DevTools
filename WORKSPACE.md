# NWClient development workspace

This is the **multi-repository Gradle development workspace** on the
`new-architecture` branch. The five Java repositories remain
independent Git repositories; this repo pins them as **real Git submodules**.

## Fresh Windows checkout and IntelliJ setup

Requires **Git** (with access to the NightWorldTeam submodules), **JDK 17**,
**Python 3.11+** on PATH, and an installed NWLauncher **Minecraft 1.20 Dev**
instance (normally at `%APPDATA%\\.lexplosion`).

Open PowerShell in the folder where you keep projects. Clone the ROOT
workspace repository, rather than cloning `Cosmetic` on its own:

```powershell
git clone --branch new-architecture --recurse-submodules https://github.com/NightWorldTeam/NWClient-DevTools.git NWClient-Workspace
cd .\NWClient-Workspace
git submodule update --init --recursive
git branch --show-current
```

The last command should print `new-architecture`. The root must contain
`settings.gradle`, `build.gradle`, `.run/`, `Cosmetic/`, `MinecraftApi/`,
`MinecraftApi.Runtime/`, `LaunchLinker/` and `ReflectionTools/`.

The Gradle 8.10 wrapper is stored inside `Cosmetic`. **From the workspace root**
use `-p .` to select the correct root Gradle project:

```powershell
.\Cosmetic\gradlew.bat -p . projects
.\Cosmetic\gradlew.bat -p . devClasses
.\Cosmetic\gradlew.bat -p . devCheck
```

`projects` should list `:Cosmetics`, `:MinecraftApi`,
`:MinecraftApi.Runtime`, `:LaunchLinker` and `:ReflectionTools`.
`devCheck` runs `devPrepare` and validates the installed launcher files.
The first run may download Gradle dependencies and generate mappings.

In **IntelliJ IDEA Community 2025.2.x**:
1. **File → Open** → select the *folder* `NWClient-Workspace`, not a
   `.gradle` file and not the individual `Cosmetic` submodule.
2. Import/link the **root Gradle project**. Its **build script** is
   `build.gradle`; `settings.gradle` must NOT be selected as the build file.
3. **Settings → Build, Execution, Deployment → Build Tools → Gradle**:
   choose **Gradle JVM: JDK 17**. Reload all Gradle projects.
4. Select **NWClient - Minecraft Debug** (shared configuration from `.run/`)
   and press **Shift+F9**. The launcher starts Minecraft and attaches the
   debugger on `127.0.0.1:5005`.
5. **Ctrl+F9** compiles/reloads method-body changes while the debugger is
   attached. Saving an XML file under
   `Cosmetic/src/main/resources/assets/nightworld/cosmetic/ui/` hot-reloads
   the currently open Cosmetics screen. Standard JVM HotSwap cannot redefine
   class structure, and bytecode referencing remapped Minecraft symbols may
   not be compatible.

You can bind **F5** to the IntelliJ **Debug** action in
**Settings → Keymap** if desired. This is a *local IDE preference*.

### Fix: `settings.gradle` line 1 reports read-only `name`

If Gradle says:

```text
Build file '...\\settings.gradle' line: 1
Cannot set the value of read-only property 'name' for root project
```

IntelliJ (or a custom Gradle command) is very likely treating
`settings.gradle` **as the build script**. The line
`rootProject.name = 'NWClientWorkspace'` is **valid in a settings script**;
do not modify it to silence the error.

1. **Confirm outside IntelliJ** from the workspace root:

   ```powershell
   .\Cosmetic\gradlew.bat -p . projects
   ```

   If this works, the repository is fine and the old IntelliJ Gradle import
   is the likely cause.

2. In IntelliJ's **Gradle tool window**, **Unlink Gradle Project** for
   the incorrect `settings.gradle` link. Reopen the workspace *directory*
   using **File → Open** and link its root `build.gradle`.
3. If that does not clear the saved link, close IntelliJ, then back up
   its local project configuration **only if `.idea` exists**:

   ```powershell
   Rename-Item .idea .idea.before-reimport
   ```

   Reopen the workspace folder and reimport Gradle. The tracked `.run/`
   debug configurations remain intact.
4. Ensure no Gradle command or run configuration passes
   `-b settings.gradle` or `--build-file settings.gradle`.

If the PowerShell `projects` task also fails, investigate its full console
output; a different Gradle issue may be involved.

## Repository pins

| Directory | Branch for explicit updates | Pinned commit |
| --- | --- | --- |
| Cosmetic | new-architecture | c3727c032b367c817d0d04786cfe0ef49eb5d6bc |
| MinecraftApi | new-architecture | 700419e7c88b5e1462401a5a309c6f8aa0c7da24 |
| MinecraftApi.Runtime | experiment/unified-workspace-compat | 54dcedddb39adbed4571fdd94943052b33078daa |
| LaunchLinker | new-architecture | 3fbb477c08a37140986b3212646784e5db929341 |
| ReflectionTools | main | 9c2fa0ab48c3aacea24b352289d1269b2aaa8958 |

Submodules pin commits, **not moving branch tips**. Updates must be explicit:

```powershell
git submodule update --init --recursive
git submodule update --remote Cosmetic MinecraftApi LaunchLinker ReflectionTools
# Runtime: select a compatible commit explicitly; its configured branch may lag the workspace pin.
git add Cosmetic MinecraftApi MinecraftApi.Runtime LaunchLinker ReflectionTools
git commit -m "chore: update NWClient submodule pins"
```

## Installation discovery

The default offline dev launcher resolves the NWLauncher game-data directory
with this **exact precedence**:

1. **`deploy.toml`**, if it exists in the workspace: read it first. Use its
   configured path, or `%APPDATA%/.lexplosion` when no path is specified.
   It is authoritative regardless of whether
   `NWCLIENT_HOME` or the standard APPDATA installation exists.
2. **`NWCLIENT_HOME`**, if set and the installation is complete.
3. **`%APPDATA%/.lexplosion`**, the normal NWLauncher game-data directory,
   if the installation is complete.

If `deploy.toml` exists, it is always read. Explicit installation paths
override all automatic detection. **If the file does not specify any game
location**, its unspecified path defaults to `%APPDATA%/.lexplosion` —
there is no need to edit the file just to set the standard path.

An explicitly configured but invalid directory produces an error instead
of silently launching a different installation. Invalid TOML also produces
an error. If no `deploy.toml` exists, discovery falls back to
`NWCLIENT_HOME`, then `%APPDATA%/.lexplosion`.

The minimal private override is:

```toml
[launch]
root = "D:/Games/NightWorld"
```

The config also supports `[launch].libraries` or top-level `target`
(pointing to `libraries/org/nightworld`), provided that all specified
paths refer to the same installation. The offline dev tasks read only
installation paths from `deploy.toml`; they ignore any stored launcher
command, Java setting, or authentication tokens.

## IntelliJ IDEA Community Edition 2025.2 — Debug/F5

This workspace is configured for **IntelliJ IDEA Community 2025.2.x on Windows**.
Open the **workspace root directory** (the folder with `settings.gradle`)
using **File → Open**, import it as a Gradle project and use JDK 17.

Two shared configurations are committed in `.run/`:

- `NWClient - Start Debug JVM` (Gradle): runs `devDebugStart`, which
  incrementally compiles and remaps only changed Vanilla JARs, then starts
  Minecraft with `-agentlib:jdwp=...suspend=y,address=127.0.0.1:5005`.
  It returns after the JVM has opened the debugger endpoint, leaving Minecraft
  running. Output: `build/dev-logs/minecraft-debug.log`.
- `NWClient - Minecraft Debug` (Remote JVM Debug): its **Before Launch →
  Run Another Configuration** action runs `NWClient - Start Debug JVM`
  first and then attaches IntelliJ's Java debugger to localhost:5005.
  This enables Java breakpoints before Minecraft begins executing.

Select **NWClient - Minecraft Debug** from the top Run/Debug selector.
Use **Shift+F9** (IntelliJ's default Debug shortcut). For Visual-Studio-like
**F5**, configure IntelliJ **Settings → Keymap → Run → Debug**, add F5,
and resolve any key conflict. Keymaps are per-user and cannot reliably be
forced by a project file. This is a one-time IDE preference.

If the `Before Launch` entry did not import into IntelliJ, edit
`NWClient - Minecraft Debug` → **Modify options → Add before launch task →
Run Another Configuration**, select `NWClient - Start Debug JVM`,
and **Store as project file**. The shared Remote configuration should show
`127.0.0.1:5005` as the target.

If `NWClient - Start Debug JVM` was launched manually and is already
waiting for the debugger on port 5005, the F5 prelaunch task **reuses that
same JVM** rather than trying to start another. The existing process is
matched against its saved PID and expected Java executable. An unrelated
process on port 5005 remains an error.

Closing the IDE debugger might leave the game open. Close Minecraft
before starting a **fresh** debug launch, because JDWP port 5005 can be
owned by only one Minecraft instance. The launcher uses the same installation-path precedence
and offline identity as `devRun`, and does not change installed JARs.

`devRun` remains available for normal launches. IntelliJ's **Debug**
button on a Gradle task by itself debugs the Gradle process, not Minecraft;
use the provided **Remote JVM Debug** configuration.

The IntelliJ configuration files have static XML tests, but
an actual IntelliJ Debug → Minecraft session with working breakpoints was confirmed on Windows.

## Plug-and-play Windows development

With no override file, the default tasks are **configuration-free**:

```powershell
git pull
git submodule update --init --recursive
.\Cosmetic\gradlew.bat -p . devCheck
.\Cosmetic\gradlew.bat -p . devRun
# Or run with JDWP remote debugger on 127.0.0.1:5005:
.\Cosmetic\gradlew.bat -p . devDebug
```

- Launcher root: `%APPDATA%/.lexplosion`
- Libraries: `%APPDATA%/.lexplosion/libraries`
- Java: the launcher's `java-runtime-gamma`, or Gradle's JDK if not installed
- NWClient JARs: `workspace/build/dev-artifacts` (staged by `devPrepare`)

**`deploy.toml` is optional.** If it exists, its installation paths override
all automatic discovery for `devRun`, `devDebug`, and `devCheck`.
These tasks use the committed `dev-launch-template.txt` and
the existing Minecraft 1.20 files already installed by the NWLauncher.
The launch template was derived from the existing client launch profile,
without an authlib-injector agent, account tokens, or remote authentication
flags. It uses an **offline development identity only**, suitable for local
UI tests, not authenticated multiplayer or NightWorld services.

The workspace loads the five staged NWClient JARs **directly**, so these
default dev tasks do not overwrite the launcher's installed JARs. The launch
profile still points to the existing `nwclient dev` Minecraft instance for
assets, natives and `client.jar`. If that instance is not installed, run the
NWLauncher once to create it, or add a separate template in a future task.

`devCheck` validates expected files and the classpath without launching.
`devDebug` adds JDWP on `127.0.0.1:5005`; attach a Remote JVM Debugger in
your IDE. JVM HotSwap of compatible method bodies and XAML Hot Reload are available in the development profile.

For an **authenticated** profile, we will need a supported handoff from the
NWLauncher to obtain an authorized *current session*. We do not extract,
invent, or embed credentials in the repository. The historical
`deploy.toml`/`example.deploy.toml` remain only for legacy/manual workflows;
the default offline dev tasks use only their installation path fields.

### Current validation status

Windows testing confirmed `devClasses`, `devPrepare`, `devCheck`, IntelliJ\'s Minecraft debugger and working breakpoints. XML Hot Reload and Java HotSwap of a method body in `TabControl` were also verified in Minecraft.

## Java HotSwap — IntelliJ IDEA Community 2025.2

Minecraft already starts with Java 17 JDWP on `127.0.0.1:5005` when
**NWClient - Minecraft Debug** is selected. The debugger can use the JVM's
built-in HotSwap for *method-body changes*; no second Java agent is needed.

**One-time local IntelliJ setup (user preferences, not shared project files):**

1. Open **Settings → Build, Execution, Deployment → Debugger → HotSwap**.
   Set **Reload classes after compilation** to **Always**, and enable
   **Build project before reloading classes**.
2. Under **Settings → Build, Execution, Deployment → Build Tools → Gradle**,
   use **Gradle** in the **Build and run using** field for this workspace.
3. Launch **NWClient - Minecraft Debug** with **Shift+F9**, and open
   the Cosmetics GUI. The Java debugger must be attached.

**Controlled test without Minecraft-mapped method references:**

1. Open
   `MinecraftApi/src/main/java/org/nightworld/minecraftapi/gui/components/TabControl.java`.
2. In the **private computeTabWidth(TabItem tab)** method, change only
   `return Math.max(MIN_TAB_WIDTH, textW + TAB_TEXT_PADDING);` to
   `return Math.max(MIN_TAB_WIDTH, textW + TAB_TEXT_PADDING + 30);`.
   Do not rename members or add fields.
3. Use **Ctrl+F9 (Build Project)** or right-click the file and choose
   **Compile and Reload Modified Files**. If prompted, apply HotSwap.
4. The tab headers on the already-open Cosmetics screen should become
   wider immediately. Confirm in the IntelliJ Debugger event output that
   the modified class was actually reloaded.
5. Revert the source edit and repeat the compile/reload to restore the
   original width without restarting Minecraft.

The JVM does not support adding or deleting fields/methods or changing their
signatures using standard HotSwap; restart F5 after such changes.

**Important: this is an initial test, not yet a verified general-purpose
HotSwap implementation.** Our running Minecraft loads **Vanilla-remapped**
JAR files, whereas IntelliJ may offer *unremapped* `build/classes/java/main`
bytecode. A Java body that calls Minecraft classes or members whose names
change during remapping may be incompatible when redefined directly by the
IDE. The test above deliberately modifies only UI-library arithmetic.
Do not assume that all Cosmetics or MinecraftApi.Runtime classes are safe
to HotSwap until the compatibility test succeeds. If a reload fails or
the game reports `NoSuchMethodError`/`NoClassDefFoundError`, restart the
debug session, which rebuilds the remapped JARs using `devPrepare`.
A remap-aware HotSwap pipeline would be a separate follow-up.

Source: JetBrains IDEA's built-in **Reload modified classes** documentation.
The settings in this section are local to each IntelliJ installation; Git
cannot change those user preferences through the shared `.run` files.

## XML / XAML Hot Reload (experimental)

The workspace pins the `MinecraftApi` branch
`new-architecture`. The launch tasks `devRun` and
`devDebugStart` pass the **workspace root** using the JVM property
`nwclient.xaml.dir`. MinecraftApi.XamlView then reads edited XAML source files
from `Cosmetic/src/main/resources/assets/nightworld/cosmetic/ui/` without
restaging JARs.

1. `git pull`, `git submodule update --init --recursive`, and reload Gradle
   in IntelliJ.
2. Start **NWClient - Minecraft Debug** using Shift+F9 and open an existing
   XAML-backed Cosmetics screen.
3. Edit and save `Cosmetic/src/main/resources/assets/nightworld/cosmetic/ui/cosmetic_settings.xml`.
4. While that screen is open, it checks for saved changes approximately every
   350 ms and replaces its UI element tree automatically.

If XML parsing fails, the old UI remains visible; the error is written to the
Minecraft log. Saving a corrected file triggers another attempt. Reloading
recreates widget instances and clears keyboard focus, so temporary UI state
(including selected tabs and text input) is reset.

The feature watches files only when the JVM option is set. Production builds
and the normal installed launcher do not gain file polling. The JAR packaged
resource remains the fallback if an XML source file is unavailable.

**Verified in a Windows Minecraft session.** This is an experimental source-watching implementation, not a
general external filesystem watcher.

## Current scope

- `devClasses`: incrementally compile both Cosmetic and MinecraftApi.Runtime (plus dependencies), without intentionally invoking packaging/remapping. All Java compile tasks use UTF-8 in this workspace.
- `devBuild`: run the current module build tasks. These still include the
  child projects' Windows-only `postBuild` remapping, which is not optimized yet.
- `devPrepare`, `devCheck`, `devRun` and `devDebug` now exist as experimental tasks. The
  existing `build.py` and `deploy.py` remain available but are not invoked
  by these tasks. XML source Hot Reload is available as described above.
- User testing confirmed `devClasses --rerun-tasks` and `devPrepare` succeeded. An offline Minecraft debug launch was subsequently verified as described above.

Do not store Minecraft access tokens or expanded launch commands in committed
configuration, CI logs, or shared scripts.

## Cosmetic account development profiles (XAML framework branch)

Use the workspace-pinned commits together; see Repository pins above. The default dev profile now enables a mock cosmetic catalog when neither account environment variable is set. It has 23 sample cards in each category and local-only selection. It does not authenticate to Minecraft or simulate the 3D cosmetic models.

For real cosmetic account requests, configure **Run → Edit Configurations → NWClient - Start Debug JVM → Environment variables** (use Modify options if hidden). Keep the configuration local (disable Store as project file); do not put secrets in tracked .run files. Set:

- NWCLIENT_ACCOUNT_UUID: the UUID of your own NightWorld account, with or without hyphens.
- NWCLIENT_ACCESS_TOKEN: the current authorized NightWorld cosmetic access token.

Both are required for this mode. Close the old game completely before switching, since the prelaunch task can reuse an existing JVM. Launch NWClient - Minecraft Debug as usual. The Python launcher passes the UUID to the game and selects the cosmetic account mode; the token is inherited in the process environment and read by NWCosmeticsProvider. Minecraft itself still uses the offline launch template with --accessToken 0: this is NOT authenticated multiplayer or a skin/authlib session. Do not use tokens from unrelated accounts or services. Do not share logs containing secrets. If the IDE does not expose environment variables for the Gradle configuration, set them in a private PowerShell session and run the IDE from that environment, or run the devDebugStart Gradle task in that session and attach the remote debugger. Remove both variables for mock mode.

The debug game log is build/dev-logs/minecraft-debug.log. Catalog errors now report sanitized HTTP status or exception type rather than the request URI. No live NightWorld account requests are covered by this setup's automated tests.

## Vector rendering and GUI scale

`MinecraftApi` separates logical layout coordinates from framebuffer raster pixels. `Path` accepts SVG path data (absolute and relative M/L/H/V/C/S/Q/T/A/Z), defaults to a 24 × 24 view box, and supports even-odd fill and rounded stroke joins/caps. It is not a complete SVG document renderer. Fill and stroke colors are ARGB. Geometry is rasterized with 4 × 4 coverage samples per raster pixel; cached spans are rebuilt when geometry, paint, layout size or effective raster dimensions change. The raster scale is capped at 8 per axis.

`IDrawContext.getPixelScaleX/Y()` reports physical pixels per logical unit. Runtime `CanvasGraphics` includes both Minecraft GUI scale and the UI coordinate scale. `fillCoverage` receives ordered spans `[left, top, right, bottom, ARGB]` in raster coordinates; right and bottom are exclusive. The runtime converts these back to fractional logical coordinates and submits GUI quads. Legacy contexts default to scale 1 and integer rectangle drawing. Rounded rectangles also use framebuffer coverage.

For regression testing, run from the workspace root:

```powershell
.\Cosmetic\gradlew.bat -p . :MinecraftApi:test --tests "*ShapeDrawingTest"
.\Cosmetic\gradlew.bat -p . :Cosmetics:test --tests "*CosmeticSettingsScreenTest"
```

The existing tests cover path commands, holes, malformed input, coverage after scale changes and action icons without texture assets. For visual verification, open Cosmetics at several Minecraft GUI scale settings, resize the window, and inspect icon edges, rounded corners, clipping and click alignment. These manual checks are not replaced by the unit tests. Restart Minecraft after changes to renderer class structure.
