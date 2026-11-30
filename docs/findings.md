# Review findings

A pass over the studio window, the theme, and the commands an agent drives.
Each item is a failure that follows from the code, not a wish from the
roadmap. Line numbers will drift; the names will not.

Checked and not a bug: `QSaveFile`'s direct-write fallback is already off on
this Qt (`directWriteFallback()` is false). Studio saves do not truncate
`notes.md` when a temp file cannot be created.

## Directing

### Cue audio goes silent after a save, and stays silent

`Main.qml`'s `FrameAnimation` restarts sound only when the music player has
stopped and a track position exists. `syncSound()` is what starts
`cuePlayer`. Two films never hit that condition:

- Cues and no track. `player.source` is empty, so the check never runs.
- A track and cues. Saving the scene changes the cue WAV, because its URL is
  a hash of the cues. The cue player stops. The track player is still
  playing, so nothing restarts the cues.

Space still works, because `onPlayingChanged` calls `syncSound()`. A save
while the film is playing does not. `windowPlaysTheTrackAndCuesAsTheRenderWill`
only presses Space, so it never catches this.

### Clicking a gate does not open that gate's evidence

`StudioPanel.gateFile` maps each gate to one path: gate 1 opens `brief.md`,
gate 2 opens `shotlist.md`, and gates 3 to 5 all open `reviews/`. Gate 1 is
"References and assets" and never opens `assets/` or `assets.md`. Gate 2 is
"Style guide and shot list" and never opens `style-guide.md`. The README says
each gate opens the files that are its evidence. Approving gate 2 from the
window never shows the guide being approved.

### The window's contact sheet is not the one the README describes

`C` shows beat midpoints only (`sheetTimes` in `Main.qml`, drawn by
`ContactSheet.qml`). Strips of the fastest changes, and frames that do not
belong between their neighbors, exist only in `omotion sheet`, `review`, and
`deliver`. Those are the frames the roadmap says people missed by eye. The
window, which is where a person looks before anyone watches the film, does
not show them.

### Pinning a note can erase the agent's reply

`Studio::addNote` reads `notes.md`, appends, and writes the whole file back.
There is no lock and no re-read. If the agent ticks a note between the read
and the write, that tick is gone. That is the overlap the studio is built
for: the person pins a note while the agent is answering the previous one.

### "missing" in any cell marks the asset missing

`Studio::missingAssets` treats a table row as missing when the line contains
the substring `missing`. A source cell of "no longer missing" or "not
missing" still matches. The same test in `listedAssetFiles` then drops that
file from the manifest, so gate 1 will not say the file is absent, while the
window still lists it under Missing.

### A note's evidence path is opened even when it leaves the film

`notes.md` is written by the agent. The evidence line is taken as a path and
opened with the desktop's default app. `Backend::openStudioPath` joins a
relative path onto the studio root and does not clean `..`, and an absolute
path is opened as given. `QDir::filePath` leaves `..` in place, and
`QFileInfo::exists` then resolves it.

An evidence line of `../../.ssh/id_rsa`, or any absolute path, is a real
click in the notes panel. The same path is used as the thumbnail URL. The
click target should be required to stay under the studio root.

### Closing the window skips the export warning

`quit()` is only bound to `Q`. There is no `onClosing`. The compositor's
close button destroys the window, Qt quits on the last window, and
`Backend`'s destructor kills the render. The "Stop the export?" dialog never
appears.

`Q` is also disabled while the note editor is open (`enabled: !win.editing`),
so during typing the close button is the only quit. Escape closes the editor
(`CloseOnEscape` in `NoteEditor.qml`) and throws the draft away, which is the
safe answer for an unsaved note, but there is no way to quit cleanly from
that popup without losing it.

### Pinning a note and quitting drops the evidence frame

The note is written, then a child `omotion frame` is started. That
`QProcess` is parented to `Backend`. Nothing holds a `QEventLoopLocker`.
Closing the last window destroys `Backend`, which kills the child before
`QSaveFile::commit()`. `notes.md` points at `reviews/notes/NNN.png`, and the
PNG is missing. The error path never runs, because the process is killed
during shutdown.

## The window on the desktop

### Opening a scene with audio or footage freezes the window

Two QML bindings call C++ that blocks on `ffmpeg` with `waitForFinished(-1)`
on the GUI thread:

- `backend.waveform(...)` in `Main.qml` decodes the whole track
  (`Sound::decode`).
- `Clip.qml` calls `Clips.frame` and `Clips.length`. The first call decodes
  every frame to JPEG (`Clips::decode`). `asynchronous: false` then loads
  each JPEG on the GUI thread during playback, so a clip stutters even after
  the decode.

Both are `Q_INVOKABLE`s used as bindings. Nothing notifies the waveform
binding when the file changes, so a replaced track keeps the old shape until
trim, delay, or duration changes. The decoded samples are also kept for the
life of the process.

A failed decode is cached as an empty list under the file's modification
time, and the error string is thrown away. If ffmpeg is missing, the
timeline has no waveform and no message. Installing ffmpeg later does not
help until the file's time changes or the app restarts. A `Clip` that fails
to decode does the same: a blank image, and nothing said.

### Two media players are created before anything plays

`Main.qml` constructs two `MediaPlayer`s and two `AudioOutput`s before any
scene is open. Creating those starts Qt Multimedia's decoder probe on the
GUI thread. On an NVIDIA machine that adds about two seconds to every
launch, including a silent film. They belong in a `Loader` that turns on
with the first track or cue.

### Light themes are ignored

`Theme` only reads `accent`. The window is hardcoded dark: `color: "#0e0e10"`
and `Material.theme: Material.Dark`. Panels, the timeline, the note editor,
and the quit dialog use the same fixed grays (`#121215`, `#141417`,
`#1d1d22`, `#b4b4bb`, and the rest).

Catppuccin Latte is `mode = "light"` with `background = "#eff1f5"`. On that
theme the accent turns blue and the studio stays near-black. `readAccent()`
also requires a quoted 6-digit hex, so a bare `accent = #112233` falls back
to `#FFD60A`. Current Omarchy themes quote the accent, so that second gap is
latent. The colors watcher does re-arm; that part is fine.

### Highlighted buttons do not use the accent's ink

The play button draws with `theme.accentForeground`. Open Scene, Export, and
Pin Note are `highlighted: true`, so Material paints the caption with
`primaryHighlightedTextColor`. The window is forced dark, so that color is
white. White on the fallback accent `#FFD60A` does not read, nor on light
Omarchy accents such as kanagawa `#dcd7ba`, hackerman `#82FB9C`, and
starship `#ff9f0a`. The play button already knows to replace the content
item. These three do not.

### Corner radius is polled with hyprctl every second

Rounding is not taken from Hyprland's event socket. `Theme` starts a
one-second timer and runs `hyprctl -j getoption decoration:rounding` for the
life of the window, including while it is inactive. The poll is never
stopped. Rounding still updates, up to a second late, instead of when
Hyprland sends `configreloaded`.

### Right-to-left stops at the overlay

The studio column mirrors, because it sits under the item whose
`LayoutMirroring` follows the locale. The note editor is reparented to
`Overlay.overlay`. Shortcut help and the quit dialog are siblings of the
mirrored item, and neither sets mirroring on its content. Arabic, Hebrew,
Persian, and Urdu mirror the panels and leave those three left to right.

### A style-guide motion change does not reach a paused frame

`Style.colors` and `Style.fonts` are properties with `NOTIFY changed`, so a
color binding updates when the guide is saved. `Style.rule()` is a
`Q_INVOKABLE`. `Motion.rule()` calls it, so a binding such as
`opacity: Motion.rule("headline", t, 0)` depends on `t`, not on
`Style.changed`. Springs stay on the old stiffness until the playhead moves.
`style.h` says a guide change reaches every frame. It does not, while the
film is paused.

### The preview does not see every file a scene imports

`Backend::signature` lists `*.qml`, `*.js`, `*.mjs`, and `qmldir` in the
scene's own directory, not in subdirectories. The watcher is on that
directory and on the scene file. A directory watch fires when a file is
added or renamed, not when one is written in place. A component under
`components/`, or a sibling saved in place by an editor that does not
rename, does not reload the preview.

### Type size does not follow the desktop

Studio labels are fixed pixel sizes. They do not follow Omarchy's text size
(`shell.toml` `base-size`, or the settings portal's `text-scaling-factor`),
so a large desktop text setting leaves the panels small.

### Shortcuts claim the application, not the window

Every `Shortcut` uses `Qt.ApplicationShortcut`. With one window that is the
same as the window context. A second window would have each key claimed
twice.

## Commands

### `omotion skill install --json` is rejected

The README says every command takes `--json`, exits 0 or 1, and writes
errors to stderr. `skill` never adds that option. `QCommandLineParser`
prints `Unknown option 'json'.` and exits 1 without writing the skill.
Agents that follow the README cannot drive this command.

### Re-delivering deletes the previous video first

`Deliver::write` copies a finished render with `QFile::remove` and then
`QFile::copy`. If the copy fails, `deliverables/videos/…mp4` is already
gone. The render in `renders/` is still there. Posters, contact sheets, and
`storyboard.pdf` are written straight to the final path (`QImage::save`,
`QPdfWriter`), so a crash leaves a truncated file.

### Loudness is one pass

Export runs `loudnorm=I=-14:TP=-1.5:LRA=11` without a measured first pass.
On a short film that often misses the -14 LUFS the comment claims. A second
pass with the measured values is what actually hits one loudness.

### The version string never left 0.1.0

`omotionVersion` is `"0.1.0"`. `--version` and every skill stamp say 0.1.0
after the v0.2 through v1.0 work. The hash still detects a stale skill. The
version in the message does not.

### `P` in a tiled window is not what the README says

Under 1100 px, which is Omarchy's half-screen tile, `P` cycles Film, Studio,
and Notes. It does not hide the panels. The `?` overlay describes both
behaviors. The README only says "Show or hide the studio panels." Escape
closes help and the contact sheet, and is in neither the README nor the
overlay.

## Language

### A language picked before its directory exists is never seen

`Translator::reload` watches the language file's directory only if that
directory already exists. It does not walk up to the nearest directory that
does. Creating `~/.config/omarchy/language` later does not wake the watcher,
so the window stays in English until restart.

### Plural fallback uses the UI language, not the catalog the string came from

String fallback (English, then `pt`, then `pt-BR`) is implemented. Counted
forms are not. `translate()` always calls `pluralCategory(m_language, n)` on
whatever object won, including an English object. A French UI with a missing
plural uses French rules on the English object. French treats 0 as `"one"`,
so 0 notes becomes the English singular. Russian 21 is `"one"` in Russian
and `"other"` in English, so a missing Russian entry shows the English
singular for 21.

The two counted strings are in every catalog today, so this hits the next
untranslated `%n` string, not the ones shipping now. The translator also
has no lock around the catalog. Nothing in this app translates on a worker
thread today, so that race is latent.

## What to fix first

The directing loop is wrong in four places that a person hits without trying:

1. Cue audio dies on save while playing, and is not started again.
2. A gate click opens one file, and for gates 1 and 2 the wrong one.
3. Waveform and `Clip` block the GUI thread, and a failure is silent.
4. An evidence path in `notes.md` is opened even when it leaves the studio.

The desktop gaps (light theme, accent ink, the hyprctl poll, overlay
mirroring, players created at launch) are the next cut. They make the window
look and feel like it is not on Omarchy.
