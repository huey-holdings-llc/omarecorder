# OmaRecorder

Record conversations and meetings from the Omarchy bar, keep the audio, and
transcribe it locally, later, with voxtype, the whisper engine Omarchy offers
for dictation. One click to record, a library to browse, a transcript beside every
recording, and a note in Obsidian when you want one. Nothing leaves your machine.

![OmaRecorder](preview.png)

## Quick start

1. Install it: `omarchy plugin add https://github.com/huey-holdings-llc/omarecorder --enable`
2. Click the OmaRecorder icon in the bar. If anything is missing, a "Setup
   needed" card says what, and downloads a transcription model with one click.
3. Press `r` (or Start recording) to record, and `r` again to stop. For a
   call, press `c` first until the source is Mic + system audio, and wear
   headphones; [Which source to pick](#which-source-to-pick) says why.
4. Press `l` for the Library, pick the recording, and press `Enter` to
   transcribe it.

The rest of this README covers each step in detail: [Install](#install),
[Use](#use), and [Privacy and security](#privacy-and-security).

## About this project

OmaRecorder was built with AI assistance (Claude Code) by a hobbyist, not a
professional developer. Every effort was made to follow good practice anyway:
the code is reviewed by a second model on larger pull requests, every CLI
behaviour has a test, the security posture was audited and fixed before release,
and every claim in this README was checked against the code. Please read the
source with that in mind, and if you know better, open an issue or a pull
request. Contributions from people who do this for a living are very welcome.
See [CONTRIBUTING.md](CONTRIBUTING.md) for the principles the project follows
and a "help wanted" list: languages other than English, UI improvements that
keep it simple, accessibility, other hardware.

This is a part-time project. Issues and pull requests are read and handled as
time allows, not on a schedule. If you need something sooner, fork it and make
it your own; the MIT license is there for exactly that.

If you are on macOS or Windows, go look at
[Samurai Scribe](https://samuraiscribe.com/) instead: a polished, far more
feature-rich local transcription app whose "record, keep, transcribe, browse"
shape inspired this plugin. To be clear, its developer had no discussion with
or input into OmaRecorder; the inspiration was entirely from admiring their
work. OmaRecorder exists because nothing like it fit an Omarchy desktop.

## Privacy and security

Local first is the rule, not a feature. Everything runs on your machine:

* Audio and transcripts stay on disk. Transcription runs on your CPU or GPU via
  voxtype. The only network activity is voxtype's model download, and only when
  you ask for a model you do not have.
* Everything the plugin writes is private to your user: `umask 077`, so
  recordings, transcripts, notes, config and state are `0600` files in `0700`
  folders.
* Runtime state (pids, jobs, the live level) lives only in
  `$XDG_RUNTIME_DIR/omarecorder/` (`0700`). It never falls back to `/tmp`; with
  no runtime directory the CLI stops instead.
* Titles, paths and ids are data. They travel as arguments and `jq --arg`, never
  inside a shell string, a `jq` filter or a unit body. whisper's stderr (which
  can echo decoded text) goes to a per-job file, not the shared log.
* It does not edit your Hyprland, Omarchy or Obsidian configuration (Obsidian's
  `obsidian.json` and `app.json` are only read), runs no daemon, runs nothing
  while idle (a 30-second liveness check ticks only while something is
  recording or working),
  and uploads nothing.
* Outside a recording folder it deletes only its own state and runtime files,
  and the source file of an `import --move` once the recording has it. A whole
  recording folder goes with `rm -rf` in two cases only: `delete --permanent`,
  and the folder a failed start or import has just made.

**Local only, by design.** OmaRecorder does everything with tools that ship
with Omarchy and sends nothing anywhere. That includes the transcript
clean-up: the Tidy pass that breaks the text into paragraphs and removes
repeated passages is a deterministic script, not a language model. This
plugin will not call an AI service, hosted or otherwise, and no such feature
is planned for it.

The author does use AI to polish transcripts further, but does so inside the
Obsidian vault after Send to Obsidian, with the tools of his choosing. That
step is a personal workflow outside this plugin, and it stays outside so that
the plugin's privacy statement remains simple and true.

## Prior art and thanks

* [Samurai Scribe](https://samuraiscribe.com/), a local transcription app for
  macOS and Windows. Its "record, keep, transcribe, browse" idea inspired this
  plugin, from a distance: its developer had no involvement in OmaRecorder and
  deserves none of the blame for it. If you are on either platform, use Samurai
  Scribe; it is far more polished than this.
* [voxtype](https://github.com/peteonrails/voxtype), the push-to-talk dictation
  engine Omarchy ships. OmaRecorder is a library around its `transcribe` command.
* [omarchy-voxtype-osd](https://github.com/rmacy/omarchy-voxtype-osd) for the
  level meter ideas.
* [omarchy-voxtype-enhance](https://github.com/iamcheyan/omarchy-voxtype-enhance)
  for the model download cards.
* [omarchy-todoist](https://github.com/Aryan-Techie/omarchy-todoist) and
  [omarchy-github](https://github.com/robzolkos/omarchy-github) for the panel
  and manifest conventions.
* [syncshell](https://github.com/ilyaZar/syncshell) (omarchy-syncthing) for the
  service and panel split and its test suite.
* [anarlog](https://anarlog.so/) for the "session library" shape.

Contributors:

* Horacio ([kansoit](https://github.com/kansoit)) for the first outside
  contributions: the Whisper engine fix and the dictionary opening in the
  Omarchy editor ([#83](https://github.com/huey-holdings-llc/omarecorder/pull/83)),
  the Parakeet testing that shaped multilingual support, and testing Spanish.

## What it does

* **Bar widget**: record/stop with a running timer and a live input meter that
  reads CLIP when the microphone is too hot; a source picker (microphone,
  system audio, or both); recent recordings; import; settings.
* **Library overlay**: every recording with date, duration and status. Rename,
  play and scrub on the waveform, trim losslessly with the original kept,
  transcribe (Fast, Balanced or Accurate, with time estimates learned from your
  own hardware), read, copy, send to Obsidian, delete.
* **Long takes**: anything over 30 minutes is transcribed in pieces. The
  transcript fills in piece by piece, and cancelling keeps what is done.
* **CLI**: everything the UI does is `omarecorder <command>`, so keybindings,
  the Omarchy menu and your own scripts get the same behaviour.
* **Local-first, no bloat**: no daemons, nothing running while idle. Recording is `pw-record`,
  transcription is `voxtype transcribe` in a detached `systemd-run --user` unit,
  and the shell only watches a few small files.

## Requirements

Every external tool the CLI calls, with the Arch package that provides it. All
of them ship with Omarchy 4 except voxtype, which one command adds. Since
Omarchy 4.5 the default dictation app is Superwhisper, so voxtype is no longer
there unless you chose it. `omarchy pkg add voxtype-bin` installs it without
touching your dictation setup. If you want voxtype for dictation as well, run
`omarchy install dictation voxtype` instead (it replaces Superwhisper).
`omarecorder setup check` tells you what is missing.

| Tool | Package | Used for | In Omarchy 4 |
|---|---|---|---|
| `voxtype` | `omarchy pkg add voxtype-bin` | transcription engine, model downloads | one command away |
| `pw-record`, `pw-play` | `pipewire` | recording; playback fallback | yes |
| `pactl` | `libpulse` | finding the microphone and monitor | yes (with pipewire-pulse) |
| `ffmpeg`, `ffprobe` | `ffmpeg` | import, mixing, levels, live meter, waveform, trim, chunking | yes |
| `jq` | `jq` | all state and metadata | yes |
| `systemd-run`, `systemctl`, `systemd-inhibit` | `systemd` | detached jobs, keep-awake | yes |
| `flock`, `setsid` | `util-linux` | state locking, detaching | yes |
| `mpv` | `mpv` | playback from the CLI (`pw-play` if absent) | yes |
| `wl-copy` | `wl-clipboard` | `copy` to the clipboard | yes |
| `gio` | `glib2` | `delete` moves to the trash | yes |
| `xdg-open` | `xdg-utils` | open folder, `obsidian://` links | yes |
| `omarchy-notification-send` (`notify-send` fallback), `omarchy-launch-editor`, `omarchy-shell` | Omarchy | notifications, open transcript and dictionary, Library toggle | yes |
| Obsidian | `obsidian` | Send to Obsidian (optional; without it the note lands next to the recording) | yes |

Only voxtype, pw-record, pactl, ffmpeg/ffprobe, jq, flock and setsid are
required. Each of the others switches off one feature when missing:
without `mpv`, for instance, playback falls back to `pw-play`, which plays
the take but cannot be scrubbed, paused or re-sped from the Library.

## Install

```bash
omarchy plugin add https://github.com/huey-holdings-llc/omarecorder --enable
```

Pick a bar section when asked, or later with
`omarchy bar move io.github.huey-holdings-llc.omarecorder --section right`.

Needed for the `omarecorder` commands in this README, and for keybindings, the
menu and scripts. The widget and the Library call the CLI by its own path and
work without it:

```bash
ln -s ~/.config/omarchy/plugins/io.github.huey-holdings-llc.omarecorder/bin/omarecorder ~/.local/bin/omarecorder
```

First run: open the popup. If a requirement is missing (no whisper model yet, a
tool not installed, no microphone while the source records one), a "Setup
needed" card lists each one with the package that provides it (and the one
command that adds voxtype), and downloads the default model with one click.

## Update

```bash
omarchy plugin update io.github.huey-holdings-llc.omarecorder
omarchy-restart-shell
```

Restart the shell after an update: until it restarts it keeps running the old
version's QML from its cache.

## Remove

```bash
omarchy plugin remove io.github.huey-holdings-llc.omarecorder
rm -f ~/.local/bin/omarecorder   # if you made the symlink
```

Your recordings in `~/Recordings` and your config in `~/.config/omarecorder`
are left untouched, and so are:

* the log, measured model speeds and any saved engine errors, in
  `~/.local/state/omarecorder`;
* the whisper models, in `~/.local/share/voxtype/models`. voxtype's own
  dictation uses the same folder, so keep any model it still needs.

Delete whichever of these you no longer want.

## Use

* **Bar icon**: a pair of tape reels when idle. Left-click opens the popup, right-click
  starts or stops recording. While recording it becomes a red record glyph with
  a running `HH:MM:SS`, replaced by CLIP while the input is on the rails. Turn
  on **Hide timer** in the popup's settings (or run `omarecorder config set
  hideTimer true`) for a glyph-only bar while recording. The clipping warning
  stays visible; elapsed time is still available in the popup and tooltip.
  An hourglass means a transcription is running.
* **Popup keys**: `r` record/stop, `u` resume the last take (when offered),
  `c` cycle the source (`C` goes back), `l` library, `i` import, `s` settings,
  `d` add a dictionary entry, `x` dismiss an error message, `Up`/`Down` (or
  `j`/`k`) and `Enter` on recent rows, `Esc`. With settings
  open the Recent list folds away and the same keys walk the settings: an
  accent bar marks the control under the cursor, and `Enter` or `Space` opens
  a dropdown, flips a toggle, presses a button or starts editing the folder
  field (`Enter` saves, `Esc` cancels, and the keys come back either way).
* **Resume after a break**: stopping a recording arms a resume offer. While
  it stands, a "Resume last recording · stopped 12m ago" button sits under
  Record in the popup (the take's title is in its tooltip), and `omarecorder
  record resume` does the same from a script. There is no time limit: the
  offer stays until you resume, start a new recording, or trim or delete the
  take. Resuming is never automatic: the bar right-click, the keybinding and
  the Record button always start a new recording. The continuation is captured
  as a separate segment file and joined losslessly onto the take when you stop
  (for a "both" take the fresh pair is mixed and all three tracks are joined);
  duration, size, levels and the waveform update, the seam offsets are kept in
  `meta.json` as `resume_seams`, and an existing transcript is flagged stale,
  like trim. Only the most recently stopped take is offered, and a trimmed
  take is not resumable: restore it first, then resume and recut. If the
  recorder dies mid-resume, the original take is untouched and the segment is
  joined by the normal crash recovery on the next command. This is
  deliberately not general editing; there is no appending to older takes.
* **Library keys**: type to search titles, notes and transcript text (transcript
  matches join the list a beat later; `Ctrl+U` clears the search, as in every
  Omarchy panel). `Up`/`Down`, `PgUp`/`PgDn`, `Home`/`End` select. `Enter`
  opens the transcript, or transcribes if there is none (`Shift+Enter`
  transcribes again). `Space` plays or pauses, and `Left`/`Right` seek 5
  seconds when the search box is empty. `Del` moves to the trash (confirmed,
  defaults to Cancel). `Esc` dismisses an error message, then leaves trim
  mode, then clears the search, then closes.
* **Hold Ctrl for the rest**: hold `Ctrl` for a moment and every shortcut
  shows as a small badge on its control, so the footer only lists the keys
  above. The F-row is never needed; the F-keys that exist still work.

  | Key | Does | Also |
  |---|---|---|
  | `Ctrl+R` | rename | `F2` |
  | `Ctrl+N` | edit the note | |
  | `Ctrl+T` | trim mode (`[` and `]` mark start and end at the playhead) | `F3` |
  | `Ctrl+Shift+T` | restore the untrimmed original | |
  | `Ctrl+D` | switch between the tidy and raw transcript | `F4` |
  | `Ctrl+P` | show the previous transcript, after a re-transcribe | |
  | `Ctrl+M` | next model preset (`Ctrl+Shift+M` goes back) | |
  | `Ctrl+S` | playback speed, 1x to 2x, kept for the session (`Ctrl+Shift+S` back) | speed chip |
  | `Ctrl+C` | copy the transcript | |
  | `Ctrl+O` | send the transcript to Obsidian | |
  | `Ctrl+E` | open the take's folder | |
  | `Ctrl+X` | cancel a model download | |

  On a narrow screen the footer drops its least useful keys first, so it never
  cuts off mid-line.
* **Notes**: every recording has a free-text note, shown as an "Add a note" box
  under the transcript in the Library and set from the CLI with `omarecorder
  note <id> <text>` (empty text clears it). It is stored in the take's
  `meta.json` and travels into the Obsidian note on export. `Ctrl+N` puts the
  cursor in the box (`Enter` saves, `Esc` cancels).
* **When something fails**: the error shows in red, above the content in the
  popup and above the list in the Library, and names what failed ("Import
  failed: file not found: ..."). A × dismisses it (`x` in the popup, `Esc` in
  the Library); otherwise it stays until that same action succeeds. A read
  that fails (the recordings list, the model catalogue) names itself there
  rather than leaving a surface looking merely empty, and a model download that
  fails is also said beside the Library's button until the next try.
* **Notifications**: "Recording saved" is clickable and transcribes with your
  default model. "Transcript ready" is clickable and opens the text. A take
  whose recorder died (power loss, shell killed) is repaired and reported as
  "Recording recovered" on the next command.
* **Live meter and clipping**: while recording, an `ffmpeg astats` reader on the
  same source writes `$XDG_RUNTIME_DIR/omarecorder/level` a few times a second,
  and the popup, the Library and the bar show it. After stop and after import
  every take is measured again; a clipped one gets a warning in the lists and a
  "mic gain too high" notification. Fix it at the source: lower the input level
  (Audio popup, Input; or `wpctl set-volume @DEFAULT_AUDIO_SOURCE@ 0.30`) and
  check a short take with `omarecorder analyze <id>` (`clipped: false`). Laptop
  microphones commonly ship far too hot. 30 to 40 percent is a normal starting
  point, and whisper copes with quiet audio much better than with distorted audio.
* **Transcribing**: Fast, Balanced or Accurate. A preset you do not have yet
  shows its size on its chip (`1.6 GB ↓`) and fetches in the background, with
  the percentage on the Library's button. Fast and Balanced understand English
  only (see Models). Takes
  over 30 minutes (`OMARECORDER_CHUNK_S`, default 1800) are cut into equal
  pieces with the seams snapped to the nearest silence, then transcribed one
  after another inside one `systemd-run --user` unit. The Library shows "2/4"
  and the transcript grows as pieces finish. Cancel keeps the finished pieces
  and marks the transcript partial. Transcribing again keeps the old text as
  `transcript.prev.md`.
* **Tidy**: every transcript also gets a `transcript.tidy.md`: the same words
  laid out in paragraphs at sentence ends and at the piece boundaries of a long
  take, with passages that whisper repeated back to back collapsed to one copy
  (a 2 h 35 m session lost 4,200 words of loops this way, one phrase 208
  times). It is a deterministic script, local, and it never touches the raw
  file. The Library shows the tidy version and a Raw / Tidy button switches;
  `copy` and Send to Obsidian use whichever is showing (`--raw` on the CLI).
  `omarecorder tidy <id>` rebuilds it; older transcripts get one the first time
  the Library lists them.
* **Dictionary**: tidy also applies your corrections dictionary, a plain text
  file of `what whisper wrote -> what you meant` lines
  (`~/.config/omarecorder/dictionary`). Matching is literal, case-insensitive
  and whole words or phrases only, never regex, and it only ever touches the
  tidy text; the raw transcript stays exactly what whisper produced. It comes
  seeded with a starter set of things whisper reliably mishears ("hyper land"
  for Hyprland, "owl bear" for owlbear, "clawed code" for Claude Code), created
  once and never rewritten by the app afterwards. Settings has the entry count
  with Edit, Add, Copy prompt and Paste entries; "Copy prompt" puts a ready
  request on the clipboard for your favorite LLM to suggest entries for your
  own vocabulary, and "Paste entries" merges its answer back in (duplicates
  skipped, a conflicting entry keeps yours). Edit the file and the Library
  refreshes affected transcripts the next time it lists them.
* **Play and trim**: the waveform strip in the Library is a scrubber. Click to
  seek, `Space` to play or pause. Playback runs in mpv, driven over its IPC
  socket and started only while something plays; `omarecorder play` uses the
  same player from the CLI. The
  scissors button (or `Ctrl+T`, or `F3`) enters trim mode: two drag handles with start and
  end badges, or play and press `[` and `]` to mark the range at the playhead.
  Preview plays the range, Trim asks once ("Keep 00:12 to 24:36 and cut the
  rest?") and cuts losslessly (`-c copy`). The first original is kept as
  `audio.orig.wav` and a restore button (`Ctrl+Shift+T`) appears while it exists. The meta line
  says "trimmed", an existing transcript is flagged stale until you transcribe
  again, and the raw `mic.wav` and `system.wav` of a "both" take are never
  touched. Recordings made before 1.0 get their waveform drawn the first time
  the Library lists them.
* **Send to Obsidian**: the button above the transcript writes a Markdown note
  (YAML frontmatter with title, date, duration, source, model, the recording's
  note, its id and `tags: [omarecorder]`) into the folder where Obsidian itself
  files new notes (it reads the vault's `.obsidian/app.json`), then opens it via
  `obsidian://`. The open vault is used unless Settings picks one. With no
  Obsidian at all the note lands next to the recording. The Library meta line
  says "in Obsidian" afterwards, or "exported" when no vault was involved.
  Sending again writes a new note (`Title (2).md`) and never touches one you
  may have edited since.
* **Import**: press `i` in the popup and type a path (`~/Downloads/meeting.m4a`),
  or run `omarecorder import <file>`. Anything ffmpeg reads is converted to
  16 kHz mono, and the id comes from the file's modification time. The popup
  shows "Importing meeting.m4a…" until it is done. There is
  deliberately no graphical file picker: a QtQuick FileDialog crashes Quickshell
  on Omarchy 4.

### Which source to pick

Tested on a laptop with its built-in microphone and speakers, playing a video
while talking:

| Source | What ends up in the file | How it transcribed |
|---|---|---|
| Microphone | Your voice, plus whatever the speakers play, as the mic hears it (room sound, echo). Sounds rough. | Well. whisper kept to the voice and mostly ignored the speaker bleed. |
| System audio | A clean digital copy of what the computer plays. No room, no mic, none of you. | Well. |
| Mic + system audio | Both tracks kept (`mic.wav`, `system.wav`) and mixed into `audio.wav`. On speakers the mix carries the video twice, once clean and once through the mic. | Your voice was fine; the parts where the video was playing were not. |

So: for a webinar or a video you only listen to, **System audio** (it records
none of you). For your own voice, **Microphone**.
For a conversation where you talk and the computer plays the other side,
**Mic + system audio**, and wear headphones: then the mic only hears you, the
monitor only carries them, and the mix is clean. Headphones are the single
biggest improvement for any take that involves the speakers. The raw tracks
stay in the folder, so a bad mix can be redone by hand with ffmpeg.

### Where things live

```
~/Recordings/
└── 2026-08-29_193012 Sons of Suds/     id + title; rename = folder rename
    ├── audio.wav                       16 kHz mono s16 (whisper-native, about 115 MB per hour)
    ├── audio.orig.wav                  only after a trim (unless --replace)
    ├── waveform.png                    2400x128 strip, redrawn on stop, import, trim and analyze
    ├── meta.json                       title, notes, source, duration, levels, transcript, trim, resume_seams, exported_to
    ├── transcript.md                   header line + plain text, exactly as whisper wrote it
    ├── transcript.tidy.md              paragraphs, repeated passages removed (what the Library shows)
    ├── transcript.prev.md              the previous transcript, kept when you transcribe again
    └── mic.wav + system.wav            only for "both"; kept, audio.wav is the mix
```

`transcript.md` starts with one comment line:
`<!-- omarecorder model=base.en language=en created=... range=0-end chunks=1 -->`
(`partial=true` while pieces are still missing). `copy`, the Library and Send to
Obsidian strip it.

| What | Where |
|---|---|
| Config | `~/.config/omarecorder/config.json` (popup settings, or `omarecorder config set ...`) |
| Speed measurements | `~/.local/state/omarecorder/bench.json` (per model, from takes of 60 s or more) |
| Log | `~/.local/state/omarecorder/omarecorder.log`, rotated to `.log.1` at 1 MB |
| whisper stderr of a failed job | `~/.local/state/omarecorder/tx-<id>.err` (kept only on failure) |
| Runtime state | `$XDG_RUNTIME_DIR/omarecorder/`: `state.json`, `state.lock`, `level`, `play.pid`, `mpv.sock`, `tx-<id>.*` while a transcription runs, `open/<id>` links for the editor. Never `/tmp` |

Config keys (`omarecorder config get --json`): `recordingsDir` (`~/Recordings`),
`defaultSource` (`mic`), `defaultModel` (`base.en`), `language` (`en`),
`keepAwake` (`true`, a systemd idle/sleep inhibitor while recording),
`hideTimer` (`false`; hides the elapsed timer in the bar, not the recording
icon, clipping warning, popup or tooltip),
`autoTranscribe` (`false`; when `true`, stopping a recording starts a
transcription with the default model, but only if that model is already
downloaded), `enhanceAudio` (`false`; when `true`, transcription runs an
audio cleanup pass, a highpass filter, noise reduction and loudness
normalization, on a temporary copy of the audio and transcribes that copy;
`audio.wav` is never modified, and `transcribe <id> --enhance` /
`--no-enhance` override the setting for one run), `threads` (`0` lets voxtype
decide), `obsidianVault` (empty = the open vault), `exportDir` (empty =
automatic). `defaultModel` has to name one of the three presets, `language` has
to be `auto` or a two-letter code, and `exportDir` has to not be an existing
file; the directory itself is created on the first export.

`export` picks its destination in this order: `--dir`, then `--vault` or a
configured `obsidianVault`, then a configured `exportDir`, then the first
Obsidian vault found on the machine, then the recording's own folder. A setting
you made beats a vault the plugin guessed at.

Environment: `OMARECORDER_DIR` overrides `recordingsDir`, `OMARECORDER_CHUNK_S`
sets the piece length.

### Models

Three presets, mapped to voxtype's whisper models: Fast = `base.en` (142 MB),
Balanced = `small.en` (466 MB), Accurate = `large-v3-turbo` (1.6 GB). Downloads
run `voxtype setup --download` in a `systemd-run --user` unit. Estimates start
from a default speed and are replaced by what your machine measured the first
time each model transcribes a take of 60 seconds or more.

Fast and Balanced are English-only models (the `.en` in their names). For any
other language, or with `language` set to `auto`, use Accurate. The Library
says so when the language setting and the chosen preset disagree, and
`transcribe` prints a warning.

Languages: English is tested by the maintainer. Spanish is tested by Horacio
([kansoit](https://github.com/kansoit)), who records in Spanish every day and
retests when a new OmaRecorder or voxtype release lands. Their testing found voxtype's
Parakeet engine handles Spanish better than any Whisper size, and a Parakeet
preset is being worked on in
[#80](https://github.com/huey-holdings-llc/omarecorder/issues/80). Every other
language is untested; if you record in one and want to check it, say so in #80.

### CLI

```
omarecorder record start [--source mic|system|both] [--title T]   start a recording
omarecorder record resume                                          continue the last stopped recording
omarecorder record stop [--guard] | toggle | status [--json]        control / inspect
omarecorder import <file> [--move] [--title T]                     bring an existing audio file in
omarecorder list [--json] | show <id> [--json] | analyze <id>      browse / measure levels
omarecorder search <text>                                          ids whose title, note or transcript contains the text
omarecorder rename <id> <title>                                    retitle (empty title clears it)
omarecorder delete <id> [--yes] [--permanent]                      remove (trash unless --permanent)
omarecorder note <id> <text>                                       set a note on a recording (empty text clears it)
omarecorder trim <id> --from s --to s [--replace] | trim <id> --restore  cut the audio (first original kept)
omarecorder copy <id> [--raw] [--print]                            transcript text to the clipboard
omarecorder tidy <id>                                              rebuild transcript.tidy.md (paragraphs, loops removed)
omarecorder dictionary [--json] | dictionary add <heard> <written> corrections tidy applies (whisper mishearings)
omarecorder dictionary edit | prompt [--copy] | export [path] | import <file|--clipboard>
omarecorder export <id> [--vault P | --dir P] [--no-open] [--raw]   transcript to an Obsidian note
omarecorder vaults [--json]                                        Obsidian vaults on this machine (* = open)
omarecorder transcribe <id> [--model M] [--language L] [--threads N] [--from s --to s]
                            [--chunk-s N] [--enhance|--no-enhance] [--download]
omarecorder cancel <id> | estimate <id> [--model M]
omarecorder models [--json] | model download <name> | model cancel <name>
omarecorder play <id> [--from s] | stop-play | open <id> [--raw] | folder <id>
omarecorder config get [key|--json] | config set <key> <value>
omarecorder setup check [--json] | library | status [--json] | version
```

`delete` moves the folder to the trash with `gio` and refuses if it cannot, and
says `trashed <id>` when it did; `--permanent` is the only command that
`rm -rf`s a recording, and says `deleted <id>` (the only other `rm -rf` removes
the folder a failed start or import has just made). Without a terminal it needs `--yes`. `setup check --json`
returns `tools[]` and `missing[]` with the package for each tool, and exits
non-zero until everything needed is there. `version` is read from
`manifest.json`.

`transcribe` returns as soon as the job is queued. A script that needs the
text waits for it: poll `omarecorder status --json` until `.jobs` no longer
lists the id, then read it with `omarecorder copy <id> --print`.

Every flag that takes a value has to be given one, and every command that
accepts `--json` rejects anything else in that position rather than quietly
printing the human output instead.

### Keybinding and menu (optional)

`~/.config/hypr/bindings.lua`:

```lua
o.bind("SUPER + ALT + R", "Record audio", "omarecorder record toggle")
```

`~/.config/omarchy/extensions/omarchy-menu.jsonc`:

```jsonc
"trigger.record": { "icon": "󰑊", "label": "Record Audio", "aliases": ["record"],
  "action": "omarecorder record toggle" },
"trigger.record.library": { "icon": "󰈔", "label": "Recording Library",
  "action": "omarchy-shell shell toggle io.github.huey-holdings-llc.omarecorder" }
```

The plugin never edits these files for you.

One guard on long takes: once a recording passes an hour, the toggle (the
keybinding, the bar right-click, `r`) asks before stopping; stop again within
10 seconds to confirm, and the popup says so while it waits. The popup's Stop
button still stops in one click, and so does `omarecorder record stop` from a
script; `record stop --guard` asks first, the way the toggle does.
`OMARECORDER_STOP_CONFIRM_S` moves the threshold (0 turns the guard off).

## FAQ

**How is this different from voxtype, which Omarchy offers for dictation?**
Same engine, different job. voxtype is dictation: hold a key, speak, and the
text is typed into whatever window has focus, right away. OmaRecorder is for
recordings you want to keep: meetings, calls, game sessions, lectures. It adds
three things on top of voxtype:

1. **A library.** Every take is a folder with the audio, its metadata and its
   transcript, listed in one place where you can search, play, trim, rename and
   delete.
2. **You decide when to transcribe.** Recording is cheap; transcription is not.
   Record now, pick a model and transcribe later, or never, or again with a
   better model.
3. **A path into your notes.** One click sends a transcript to Obsidian as a
   note in the folder where you keep new notes.

The two share models: a model downloaded for one is available to the other.

**Does anything leave my machine?**
No. Recording, transcription and export are local. The only network traffic is
voxtype downloading a model you asked for. See Privacy and security above.

**Which model should I use?**
Fast (`base.en`) for a quick look, Balanced (`small.en`) for most things,
Accurate (`large-v3-turbo`) when the words matter. The picker shows an estimate
for each, learned from your own machine after the first run.

**Why is a long recording transcribed in pieces?**
Pieces mean visible progress, a cancel that keeps what is already done, and
small temporary files. whisper also drifts into repeating itself on long
inputs; pieces help, but the reliable cure is the Tidy pass, which removes
back-to-back repeats whatever their cause.

**Does the audio cleanup pass change my recording?**
No, never. With `enhanceAudio` on (or `transcribe <id> --enhance`), the cleanup
runs on a temporary copy that only whisper hears and that is deleted
afterwards; `audio.wav` stays exactly as recorded, and playback always plays
what was actually recorded.

When to turn it on: it helps close-microphone recordings in noisy rooms (a
fan, a loud laptop). On distant-microphone recordings of several people, a
D&D table say, it measurably hurt accuracy in testing, which is why it ships
off by default. Try it per recording with `--enhance` before flipping the
toggle.

**Can I bring in recordings from elsewhere?**
Yes. `omarecorder import <file>` (or `i` in the popup) takes anything ffmpeg can
read: phone recordings, downloaded audio, video files.

**Why no timestamps or speaker names?**
voxtype's `transcribe` returns plain text. Timestamps and speaker attribution
would need another engine, and the project does not add packages Omarchy does
not ship. If Omarchy ever ships one, it is on the roadmap.

**Will it ever use AI to clean up or summarize a transcript?**
Not this plugin. It is local only, by design, and stays that way; see "Local
only, by design" under Privacy and security for the reasoning and what the
author does instead. The Tidy pass (paragraphs, repeated passages removed) is
a plain script and runs on every transcript.

**Does it need Obsidian?**
No. Without a vault the note lands next to the recording. Everything else works
the same.

**Why doesn't the starter dictionary fix "cash" to "cache" or "get" to "git"?**
Because those left sides are ordinary English, and a whole-word substitution
would corrupt normal speech ("I paid cash"). The safe form is a longer phrase:
the starter ships `get push -> git push` instead of `get -> git`, and the same
rule is worth following in your own entries. Two mishearings substitution
cannot fix at all: "respec" comes out as "respect" and "gnoll" comes out as
"null", both real words. A dictionary entry would do more harm than good
there, so those stay as they are.

## Troubleshooting

* **"clipped" in the lists, CLIP in the bar**: microphone gain is too high. See
  "Live meter and clipping" above.
* **"Model ... is not downloaded"**: the popup's Setup card downloads it;
  `omarecorder model download base.en` does the same. `transcribe` exits 3 in
  this case.
* **Something missing?** `omarecorder setup check` lists every tool with its
  package and whether a microphone and the recordings folder are usable.
* **The popup says "Service unavailable"**: since Omarchy 4.0.3 only the
  built-in bar hands a plugin its own service. A third-party replacement bar
  gets a restricted handle with no services, so the bar widget cannot reach the
  recorder there. Use the built-in bar, or record with `omarecorder record
  toggle` on a keybinding (see Keybinding and menu above).
* **A transcription looks stuck**: `systemctl --user status omarecorder-tx-<id>`
  (downloads: `omarecorder-dl-<model>`, dots replaced by dashes). `omarecorder
  status` drops finished units from the state on its own; `omarecorder cancel
  <id>` stops one.
* **Logs**: `~/.local/state/omarecorder/omarecorder.log`. A failed job leaves
  `~/.local/state/omarecorder/tx-<id>.err`.
* **"both" saved but mixing failed**: `mic.wav` and `system.wav` are kept in the
  folder and the notification names the log with ffmpeg's error.

## Development

Put a copy of this repository (or your fork of it) in `~/projects/omarecorder`,
then:

```bash
cd ~/projects/omarecorder
scripts/dev-sync.sh --enable      # rsync into the plugin dir, validate, symlink the CLI, rescan plugins
omarchy-restart-shell             # QML changes need this: rescan keeps Qt's component cache
bash tests/cli.test.sh            # CLI tests against a throwaway XDG tree (about 8 minutes)
bash tests/lint.sh                # shellcheck, manifest schema, QML hygiene, README sections
```

The tests use the real microphone, ffmpeg and voxtype with `base.en`. A missing
engine, model or microphone is a failure unless `OMARECORDER_TEST_ALLOW_SKIP=1`
(CI runs `tests/lint.sh` and the CLI tests that way in an Arch container; the
summary line counts what was skipped). The suite is made of independent
sections: `OMARECORDER_TEST_ONLY=export,tidy` runs only those, and `--list`
prints the names. The sandbox lives under `~/.cache/omarecorder-tests/` (or
`OMARECORDER_TEST_TMP`) and is kept, with the CLI log, when a test fails or
`OMARECORDER_TEST_KEEP=1` is set. `OMARECORDER_SYNC=1` runs jobs inline
instead of under `systemd-run`. `OMARECORDER_RUN_DIR` (tests only) moves the
runtime state out of `$XDG_RUNTIME_DIR` so the real user manager stays
reachable. The QML side has no runtime harness: `tests/lint.sh` runs `qmllint`
against the shell's own modules (on a machine with Omarchy installed) and the
pure helpers in `ui/format.js` and `ui/state.js` under node
(`tests/format.test.js`, `tests/state.test.js`), and greps
for the things the hardening passes settled (plain text for user strings,
theme tokens only, argv arrays for commands). The views themselves are
verified by reading them and restarting the shell; the screenshots in
`docs/screenshots/` are the reference for how it should look.

Design history (superseded, kept for the record):
`docs/superpowers/specs/2026-08-29-omarecorder-design.md` is the approved v0.1
design and `docs/superpowers/specs/2026-08-30-v1.0-design.md` is the v1.0
implementation plan. Both describe a roadmap this project has since decided
against, whisper-cpp and sherpa-onnx and Ollama summaries among it; the README
and the [issue tracker](https://github.com/huey-holdings-llc/omarecorder/issues)
are the current word on any of that. Contribution principles:
[CONTRIBUTING.md](CONTRIBUTING.md).

## Roadmap

The roadmap lives in the
[issue tracker](https://github.com/huey-holdings-llc/omarecorder/issues); the
pinned [1.x roadmap](https://github.com/huey-holdings-llc/omarecorder/issues/25)
issue is the overview. No dates, no order beyond the labels; if something there
matters to you, a comment or a PR moves it up.

Not planned: bundling `whisper-cpp` or `sherpa-onnx`. voxtype is the engine.

## Say thanks

OmaRecorder is free and always will be. If it saved you some time and you feel
like it, you can [buy us a coffee](https://buymeacoffee.com/hueyholdings).
No pressure, no perks, no tiers.

## License

MIT, see `LICENSE`. The tools it calls and their licenses are in
`THIRD-PARTY.md`; none of them is bundled.
