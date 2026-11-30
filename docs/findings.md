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

`Studio::addNote` reads `notes.md`, picks the next id from a second read, and
writes the first snapshot back plus the new entry. `QSaveFile` makes that
write atomic. It is not a merge. If the agent ticks a note or adds a
`fixed:` line between the read and `commit()`, that update is replaced by
the stale copy. If the agent's write lands between the two reads, the new
note can reuse the agent's id, and the evidence render then overwrites
`reviews/notes/<id>.png`. That is the overlap the studio is built for: the
person pins a note while the agent is answering the previous one.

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

The asset manifest has the same hole on the gate, not on the click. The file
token pattern is `^[\w.\-/*?]+(\.\w+|/)$`, which accepts `../../outside.png`.
`listedAssetsNotFound` then calls `assets.filePath(listed)`, so a file that
exists outside `assets/` counts as present and gate 1 will not say it is
missing. Loading that path from the scene is still rejected, because
`assetManifest` requires the resolved file to start with `assets/`. The gate
evidence is what lies.

### Cancel does not stop ffmpeg, and cleanup follows the scene that is open now

`cancelExport()` only `kill()`s the `omotion render` process. That is
`SIGKILL` to that pid, not to its children. The beat helpers die with the
parent, because `_segment` sets `PR_SET_PDEATHSIG`. The ffmpeg they spawn,
and the join ffmpeg in `Scene::render`, do not. After Cancel the window says
the export stopped, while loudnorm can keep running and write
`renders/.<scene>-<format>.part.mp4` again after `removePartials()` has
deleted that name. Segment files `renders/.cache/<n>-<key>.part.mp4` are
never removed.

Cleanup also uses the live scene path, not the path that was passed to the
renderer. `O` and `N` stay enabled during an export, and `load()` replaces
`m_path`. Cancel, or a failed export, then deletes partials for the newly
opened scene and leaves the export that was actually running.

### The assets and evidence panels miss the files the film uses

Assets are listed with `QDir::Files` in `assets/` only, not in subfolders.
The launch film keeps its screenshot at `assets/screens/studio.png`. That
thumbnail never appears. A launch film's asset panel shows the fonts at the
top of `assets/` and not the screen the film is about.

Evidence is the same: only top-level files in `reviews/` and `renders/`.
`omotion review` writes the contact sheets and posters into `reviews/NNN/`
and the write-up to `reviews/NNN.md`. The markdown shows up. The frames it
points at do not. The watcher is a fixed list (`reviews`, `reviews/notes`,
`renders`, and the studio files). A directory watch does not see a write
inside a child it is not watching, so a new `reviews/001/` is not followed
after it is created.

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

Both are `Q_INVOKABLE`s used as bindings. Those bindings re-run only when a
QML argument changes. Replacing `assets/track.wav` (new modification time,
same path) does not change `audio`, trim, delay, or duration, so the player
keeps the old file and the timeline keeps the old peaks. The C++ cache key
includes the modification time, but it is never consulted again. The studio
watcher reloads the asset list. It does not notify the player.

`m_tracks` is only inserted into, and `load()` does not clear it. The key
includes the modification time, so each save of the track adds another full
8 kHz decode and the previous one stays for the life of the process. Cue
WAVs in the temporary folder are removed on exit. These samples are not.
Decoded clip frames land in `renders/.cache/clips/` and are never removed
either.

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

A relative `-o` is worse. The source walk skips a path that starts with
`out.path() + "/"`. `QDir::path()` is the string that was passed, not an
absolute path. `omotion deliver scene.qml -o out` from the film directory
compares absolute paths with `"out/"`, which never matches. The next run
walks the existing `out/` and copies it to `out/source/out/...`. The
iterator reads directories as it goes, so a nest created during the copy
can keep growing until the path or the disk gives out. Only a folder
literally named `deliverables` is excluded by name.

### A render written beside the scene reuses stale frames

`inputsKey` is what tells the segment cache that an asset changed. It skips
any file whose path starts with the output file's directory. The default
`renders/<scene>-<format>.mp4` is fine. `omotion render scene.qml -o out.mp4`,
or `-o .`, makes that directory the scene directory, so every asset is
dropped from the key. `frameKey` hashes an image's URL, not its bytes.
Replace `assets/logo.png` with new pixels at the same path and the beat
segments are reused. The same skip happens when the MP4 is written in any
ancestor of the scene folder (`-o ../out.mp4`).

The scan also never leaves the scene directory. An image or font loaded from
outside it, an absolute path or `../shared/logo.png`, changes pixels without
changing the segment key.

### The finished MP4 is deleted before the new file replaces it

`rename()` on Linux already replaces the destination. The success path
removes the existing film first, then renames the partial into place. A
crash in that window leaves no `scene-16x9.mp4`. If the rename then fails,
the new partial is deleted too, so both the previous film and the new one
are gone.

### A cue in the last half-frame is accepted, then dropped

A cue is kept when `cue.at < duration`. The video and the cue WAV are only
`lround(duration * fps) / fps` long. `duration: 1.01` at 30 fps is
`lround(30.3)` frames, which is 1.00 s of picture and of cue audio. A cue at
1.005 s passes `check` and is then ignored: its sample is past the end of
the mix, and `put()` drops it. Any beat in that tail is also never a frame.
The declared duration and the file disagree by up to half a frame whenever
`duration * fps` rounds down.

The sync message has the matching off-by-one in the words, not the
threshold. The error fires when the drift is more than one frame, and the
text uses `qRound` of that value. A drift of 1.4 frames is reported as
"1 frames", which the format guide says is allowed.

### NaN trim, delay, and cue times pass validation

`duration` rejects NaN, because `!(m_duration > 0)` is true for it. Trim and
cues do not. Every comparison with NaN is false, and `toDouble` on a QML
`0/0` still reports that the conversion worked. `audioTrim: 0/0` is stored,
`check` stays quiet, and the filter becomes `atrim=start=nan`, which ffmpeg
rejects, so the whole render fails. A cue `{ at: 0/0, name: "x" }` is
accepted the same way. `Measure::sync` then calls `lround` on NaN, which
does not reject the cue. It pairs it with whatever index that call returns.

### Parallel beat encode can hang on a full stderr pipe

Each child is started with stderr in a pipe. The parent only reads stdout
while the child runs, and reads stderr after the process has already exited.
A scene that warns on every frame writes that to the child's stderr. Past
the pipe buffer, the child blocks in the write, stops printing progress, and
never exits. The parent waits 20 ms at a time forever. The sequential encode
does not have this split.

### `Math.random` in a comment is a hard error

The clock scan is a regular expression over each source line. It does not
strip comments or strings. `// do not use Math.random()` is an error.
`omotion review` sends the film back on any error, before a person sees it.
A `Motion.spring(...)` broken across lines is the opposite miss: the spring
check is also per line, so that call is invisible, and a comment that
contains the call is warned about.

### A font is "in the guide" if its name is a substring of the whole file

`guideNamesFont` squeezes spaces and case out of the entire style guide,
then searches for the family. `"Sans"` matches "Adwaita Sans". `"Inter"`
matches "internal". `"Mono"` matches "Liberation Mono" or "monochrome".
Those faces are never reported as unnamed, which is the check
`Measure::style` exists to do.

### Text size and safe area are judged at one frame of the hold

The header says every text is checked at every frame for size, hold, safe
area, and collisions. Hold time and collisions use the full frame list.
Size and safe area use the middle frame of the longest fully shown run. A
caption that is 20 px while it is being read and 64 px at the midpoint is
not flagged. A caption that sits in the TikTok button band for the first
half of its hold, and is inside the safe area at the midpoint, is not
flagged either. `check` calls the film clean on both.

Reading time uses `QString::size()`, which counts UTF-16 code units. A
caption of 13 emoji is 26 units, so it is required to hold for about a
second instead of half a second.

### Asset check does not resolve symlinks, and a half-written clip is kept

`collectSources` keeps `absoluteFilePath()`, which cleans `..` but does not
resolve symlinks. The gate is a string prefix of `assets/`.
`assets/logo.png` as a symlink to a file outside the studio still starts
with `assets/` and is not an error. `canonicalFilePath()` would be.

`Clips::decode` writes a `done` marker as soon as ffmpeg exits 0, before it
counts the JPEGs. An empty result is then cached forever, and a later call
does not retry. There is no lock. Two processes that both see no `done`
(preview and export, or two renders) run ffmpeg into the same `%06d.jpg`
set. The first to finish publishes `done` while the other is still writing,
and `frame()` serves mixed or truncated JPEGs. The render cache keys off
that URL.

### A scene warning from a subdirectory never reaches the window

The comment says a scene's runtime errors show in the window. The filter
requires the warning file's directory to equal the scene file's directory.
`components/Card.qml` imported by `scene.qml` fails that test. The warning
is printed to stderr only. `absolutePath()` also does not canonicalize, so
a symlinked scene path and a real warning path disagree and the window
stays blank.

### "Average shot length" is the median, and the sentence contradicts itself

`shotLength` is documented as the average seconds between scene changes.
With three or more cuts the code stores the median of the gaps, excluding
the first and last shots. The guide line then says "a scene change every
X s on average, N changes in D s". Cuts at 1, 2, 3, and 10 s in a 12 s film
have a median gap of 1.0 and are reported as a change every 1.0 s on
average, with 4 changes in 12 s. Those two numbers cannot both be true.
Fewer than three cuts uses `duration / (cuts + 1)` instead, so the same
field changes meaning.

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

The overlay itself does not scroll. Its card height is the minimum of the
window minus 48 and the list's own height, and the card does not clip. The
window's minimum height is 520, which is shorter than the 16-row list, so
the bottom shortcuts draw off the window. At the size Omarchy gives a tiled
window, `?` hides `Q`.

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
2. A gate click opens one file, and for gates 1 and 2 the wrong one. The
   asset and evidence panels also hide everything under a subfolder, which
   is where the screenshots and the review frames are.
3. Waveform and `Clip` block the GUI thread, and a failure is silent.
   Replacing the track does not update the player.
4. An evidence path in `notes.md` is opened even when it leaves the studio.
5. Cancel kills the render process and not ffmpeg, and then deletes partials
   for whichever scene is open, not the one that was rendering.
6. A successful render deletes the previous MP4 before the new file is in
   place, and `deliver -o out` can copy the handoff into itself. A render
   written beside the scene also reuses stale frames after an asset changes.

The desktop gaps (light theme, accent ink, the hyprctl poll, overlay
mirroring, players created at launch) are the next cut. They make the window
look and feel like it is not on Omarchy.
