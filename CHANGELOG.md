# Changelog

All notable changes to this project are documented here. Format follows
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/); versions follow SemVer.

## [Unreleased]

### Added
- A keyboard-accessible **Hide timer** toggle in the popup's settings, also
  available as `omarecorder config set hideTimer true`. The bar keeps its
  recording glyph and clipping warning; elapsed time remains in the popup
  and tooltip. The timer stays visible by default.

## [1.5.1] - 2026-11-20

### Fixed
- The setup card, `setup check` and the README told you to run
  `omarchy install dictation`, which no longer exists on Omarchy 4.5. They now
  say `omarchy pkg add voxtype-bin`, which installs the transcription engine
  and leaves your dictation app alone, and mention
  `omarchy install dictation voxtype` for people who want voxtype for
  dictation too. Omarchy 4.5 ships Superwhisper as its default dictation app,
  so voxtype is usually missing on a new install.

### Changed
- README credits contributors, and lists which languages are tested and by
  whom: English by the maintainer, Spanish by Horacio (kansoit).

### Fixed
- Transcription asks voxtype for the Whisper engine. A Whisper model name on
  its own only sets voxtype's `[whisper]` model, so with another engine in
  voxtype's config (Parakeet, for example) that engine transcribed instead,
  while the transcript header named the Whisper model. Thanks to Horacio
  (kansoit) for the report and the fix (#83).
- `dictionary edit` opens the file in the editor chosen in Omarchy
  (`omarchy-launch-editor`), as opening a transcript already does, instead of
  whatever app `xdg-open` picks for plain text. `xdg-open` stays the fallback.
  Also from Horacio (#83).
- GitHub shows the license as MIT instead of "Other". The dependency list at
  the bottom of `LICENSE` defeated its detector; it moved to `THIRD-PARTY.md`,
  and lint fails if anything is appended to `LICENSE` again. The license
  itself did not change.

## [1.5.0] - 2026-09-13

### Added
- The Obsidian export carries the recording's note as a `note:` property; the
  README always said it did.
- CLI `search` matches titles and notes as well as transcripts, as the
  Library's search box does, and refuses an option instead of searching for it.
- `record stop --guard` asks before stopping a long take, as the toggle does.
- `vaults` with no vaults says how to get one.
- Notes are searchable: the Library's search matches a recording's note as
  well as its title, date and transcript.
- While an import runs, the popup says so ("Importing meeting.m4a…"). A long
  file converts for a while, and nothing on screen said it was working.
- Lint checks that every nested Omarchy kit token the plugin uses
  (`Style.spacing.*`, `Style.font.*`, `Style.bar.*`) still exists in the
  shell. qmllint cannot see those, so a renamed one would only have failed at
  runtime. CI has no shell and skips it, as it skips qmllint, but runs the
  parser against a fixture. Lint also checks that every `Text` sets
  `textFormat`.
- Every Library action has a Ctrl key, so the F-row is never needed: `Ctrl+N`
  note, `Ctrl+R` rename, `Ctrl+T` trim, `Ctrl+Shift+T` restore the original,
  `Ctrl+D` tidy or raw, `Ctrl+P` previous transcript, `Ctrl+E` open the folder
  and `Ctrl+X` cancel a model download. F2, F3 and F4 still work.
- Hold `Ctrl` in the Library and each shortcut shows as a small badge just
  above its control, only where the control is showing.
- The popup's settings can be worked from the keyboard. With settings open,
  `Up`/`Down` (or `j`/`k`) walk the controls, an accent bar marks the one under
  the cursor, and `Enter` or `Space` works it.
- The popup's source has a key: `c` steps through Microphone, System and Both
  (`C` goes back). `x` dismisses an error message in the popup, and `Esc` does
  the same in the Library before it does anything else.
- Icon buttons give a screen reader their shortcut as the accessible
  description (for when Quickshell exposes its windows; today no reader
  reaches them, see CONTRIBUTING).

### Changed
- A plain `record stop` stops at once, as the README always said a script's
  stop does. The popup's `r`, the toggle and the keybinding still ask first
  past an hour (they pass `--guard`), and the popup now says so while it
  waits. `--force` is kept as the old spelling of a plain stop.
- `config set recordingsDir` creates the folder, as record and import do, and
  refuses a relative path (it would land somewhere different for each caller).
- `export` writes its temporary file exclusively (`mktemp`), so nothing planted
  in a synced vault can redirect the note.
- An `import --move` whose source cannot be removed (a read-only folder) still
  completes the take and logs the leftover instead of failing halfway.
- The Library gets out of the way when it opens the editor, the file manager
  or Obsidian; they opened underneath it.
- A title or note being typed is saved when another take is clicked or the
  Library closes, the way Enter saves it; `Esc` still cancels.
- Models are named as the chips name them (Fast, Balanced, Accurate) in the
  meta line, the progress line and the rows.
- Tidy's counts moved into the Tidy button's tooltip, so the meta line no
  longer wraps on long takes and moves everything below it.
- Setting labels fit: "Clean up audio first", and the dictionary's "Prompt"
  and "Paste". The popup's legend lists the Recent keys.
- Install hints name the package instead of a `pacman -S` command, and
  `scripts/dev-install.sh` is now `scripts/dev-sync.sh`: the marketplace read
  both as capabilities a reviewer has to accept. Lint keeps them out.
- `open` hands the editor a path through a private link named by the id, so a
  title never reaches a terminal's command line.
- rename, trim, note and delete claim the take for as long as they run, so a
  transcription or resume cannot start on it halfway.
- The crash sweep only touches folders the CLI made (a `.omarecorder` marker),
  and an import converts under a temporary name until it is done.
- The Library's footer lists only the keys that are not Ctrl keys, ends with
  "hold Ctrl for shortcuts", and is measured item by item: on a narrow screen
  it drops its least useful keys first instead of cutting off mid-line.
- The setup card names the package to install ("install the X package"), the
  way the CLI's own hints do, instead of printing a `sudo` command.
- The README's development section says where to put the source instead of
  spelling out a clone command.
- An error names the action that failed ("Import failed: ...") without the
  CLI's `omarecorder:` prefix, sits above the Library's list instead of under
  the selected take, and stays until it is dismissed or that same action
  succeeds. Any success used to clear it, often before it could be read.
- While a model downloads, the Library's button shows the percentage.
- Fast and Balanced say they understand English only: in the chip tooltip, in
  a note in the Library when the language setting is not English, as a warning
  from `transcribe`, and in the README.
- README: Update says to restart the shell; the CLI symlink is described as
  what the README's commands need; Remove lists what stays behind; the privacy
  notes (and SECURITY.md) say exactly what gets deleted, including the source
  of an `import --move`.
- The Library's copy and Send to Obsidian buttons confirm with a tick in the
  icon's place. The "Copied" and "Sent" labels pushed the next button sideways.
- While a title or note is being typed, the footer says how to finish
  (`Enter` save, `Esc` cancel). The caption that appeared above the meta line
  instead, shifting everything below it, is gone.
- A recording that is not transcribed yet shows an empty circle in the lists.
  It was a microphone, which read as "recording".
- The Library's meta line puts warnings (clipped, partial transcript) right
  after the length, so they are no longer the first thing cut off.
- A saved note shows in full colour instead of the placeholder's dim grey.
- The setup card names the default model the way the rest of the UI does
  ("Fast · base.en").
- An empty Library names the folder it is looking in, so a changed recordings
  folder does not look like lost recordings.
- The popup's note for a switched-off Recent list names the setting to change.
- The README opens with a quick start.
- CI pins how many CLI test blocks may skip in its container, as it already
  did for lint, so a block that goes quiet fails the run.

### Fixed
- A newline in a synced vault's new-note folder setting could send an export
  one folder above the vault.
- The empty Library's message ran out of its column. It wraps, and names the
  folder with your real home folder.
- The popup's Recent list could not be turned off (0 read as 5), and said it
  was off during the very first recording.
- A rejected recordings folder showed its error out of view and left the bad
  path in the field; the reason now shows under the field.
- The setup card said nothing when a model download failed.
- Setup was not checked again after the source changed.
- A long import could be taken for a crashed take by the recovery sweep.
- A title starting `--urgency=` or similar was read as an option by the
  notification sender.
- A resumed take's transcript was described as trimmed.
- The Library said "in Obsidian" for an export that went somewhere else.
- `cancel` said "cancelled" when nothing was running.
- An action whose command never started left what waited on it (an
  "Importing…" line) up for good.
- The Language setting showed a blank for a code set from the CLI.
- The bar shows a download glyph while a model downloads.
- The note field stops at the 500 characters the CLI keeps, the title at 80.
- A machine with no microphone stayed on "Setup needed" even with System audio
  as the source. A microphone is now required only when the source records
  one, and `setup check --json` says whether it is (`mic_required`).
- On a long recording the Library's model chips were cut off ("Accurat") by
  the wider time readout. The main button now drops to its icon first, with
  its label in the tooltip.
- On a long list, a refresh (a note saved, a transcription finishing) scrolled
  the Library back to the top and left the selected recording out of sight.
  It now keeps the selection in view, unless you have scrolled away from it.
- Renaming a recording to a title whose folder already existed moved the take
  inside that folder and then failed, leaving it hidden. Rename now refuses.
- `transcribe --language` took any value. It gets the same check as
  `config set language`.
- A title with `&` or `<` in it could break the notification it appeared in.
- The tidy transcript was rewritten in place, so anything reading it at that
  moment could get half a file. It is now written beside it and renamed in.
- The waveform's start time sat on top of the playhead.
- A model download that failed was only a desktop notification, and the
  Library's button quietly went back to "Download". The Library now says so
  beside the button until the next try.
- A second click on Transcribe (a double click, or one because nothing seemed
  to happen) either cancelled the job it had just started, once Cancel had
  appeared, or ran a second transcription that failed as already running.
  Cancel ignores clicks for its first second, and a second press waits for
  the first.
- `c` and then `r` in quick succession recorded with the previous source, and
  two quick presses of `c` could save the wrong one. After a pick from the
  popup's Source dropdown, `c` changed the source but the dropdown kept
  showing the old one.
- The popup's key legend could wrap with a dot at the start of its second line.
- After a shell restart the Library's model chips could show Fast while
  Transcribe used the configured default, until another take was selected.
  The chips now always show the model Transcribe will use.
- A background refresh (a transcription piece finishing, a download ticking,
  any CLI command) wiped a title or note you were in the middle of typing in
  the Library.
- After a trim handle had been dragged, `[` and `]` moved the trim numbers but
  no longer the handles.
- A refresh asked for while the list was already loading was dropped, so a
  rename during another take's transcription could leave the transcript pane
  blank. Each loader now runs again when it finishes.
- A recorder or transcription worker that died without saying so kept showing
  as running until the next command. The service now re-checks when the popup
  or the Library opens, and every 30 seconds while something is recording or
  working.
- Clicking a take in the popup's Recent list opened the Library on the newest
  take instead of the one clicked.
- `open` and the "Transcript ready" notification opened the raw transcript.
  They now open the tidy one, as the Library shows it; `open --raw` gives
  whisper's own.
- Two starts or imports in the same second could share a folder, and the one
  that failed then deleted it. Picking an id and creating its folder is now one
  locked step.
- `record stop` and the reconcile signalled recorder pids from state.json
  without checking they were still recorders. A recycled pid is now left alone.
- An Obsidian vault whose settings put new notes in a folder outside the vault
  (`../`) sent exports there. Such a folder is now ignored and notes go to the
  vault root.
- A permanent delete left whisper's saved error output, which can echo speech,
  behind in the state folder.
- The runtime folder (pids, the player socket) is refused if it is a symlink or
  not owned by you.
- `Esc` in the Library's title or note field, or in the popup's recordings
  folder field, detached the field from what it shows. Every recording
  selected afterwards kept the old text, and `Enter` in the title field then
  renamed that recording with the old name. It had been there since 1.4.1;
  the new `Ctrl+R` and `Ctrl+N` made it easy to hit.
- Saving or cancelling a settings field, or adding a dictionary entry, in the
  popup let go of the keyboard with nothing to take it back, so the popup's
  keys did nothing until it was reopened.
- `stop-play` left mpv's IPC socket behind in the runtime directory.
- The shell logged a missing `state.json` on every start after a boot, before
  the CLI had first run.

## [1.4.1] - 2026-09-08

### Fixed
- Playing a take on a machine without `mpv` stopped after five seconds with no
  explanation. The CLI falls back to `pw-play`, which has no IPC socket, and
  the Library read the missing socket as a dead player and killed a perfectly
  good playback. It leaves it alone now; there is nothing to scrub, pause or
  re-speed without the socket, so the readout says "playing", the speed chip
  hides, and a second `Space` stops. There is no end-of-file event without the
  socket either, so the take's own length decides when playback is over.
- The popup's Transcribe and the Library's Transcribe were not the same
  button. The Library asked the CLI to fetch a missing model and chain the
  transcription onto it; the popup asked for neither and failed with "model is
  not downloaded", which is what a new user would meet first. Both download now.
- An error message stayed on screen forever. It was cleared only by the next
  successful action, and a refresh is not an action, so one failure survived
  selection changes, closing and reopening. Both surfaces have a dismiss
  button, and a failed read (the recordings list, the model catalogue) now
  names itself instead of leaving a surface looking merely empty.
- Flags that take a value now say so. `record start --source` with nothing
  after it died with bash's "unbound variable" rather than an OmaRecorder
  message, as did `--title`, `import --title` and every `transcribe` flag.
- `estimate` had no option parsing at all: `estimate <id> --mdoel small.en`
  exited 0 having quietly estimated the default model.
- A mistyped `--json` printed the human output and exited 0, so a script
  parsing `list --jsonn` got prose. Every command that takes `--json` rejects
  anything else in that position.
- `config set` accepted any value for `defaultModel`, `language` and
  `exportDir`. A misspelt model surfaced much later as a failed transcription.
- A configured `exportDir` could never take effect on a machine with Obsidian
  installed: an autodetected vault outranked it. A setting you made now beats a
  vault the plugin guessed at, and the README writes the order down.
- `setup check` promised the README every tool with its package and listed
  eleven of twenty-one, and its human output printed two of its fields as
  compact JSON on one line. It lists them all, `notify-send` included, as a
  table.
- `folder` had no usage line, and it and `dictionary edit` reported success on
  a machine with no `xdg-open` to hand the path to.
- `delete` said "deleted" for a move to the trash. It says "trashed" for that
  and keeps "deleted" for `--permanent`.
- The recording row, which is the main list item in both the popup and the
  Library, had no accessible role or name, so a screen reader announced
  nothing for any recording. The popup's key legend never mentioned `u`, which
  it implements, and the Library's dim text was a slightly different colour
  from everywhere else.
- Two overlapping trims of one take shared a fixed temp filename; it carries
  the pid now, like every other temp in the script.
- CI had been red since the 1.4.0 release on one test that assumed voxtype
  was installed; it now runs against a stand-in engine, and the two import
  checks that silently never ran in CI (no alsa speech file there) use a
  generated fixture instead. The `lint-and-test` check is now required
  before anything merges to `main`.
- A take whose recorder was killed mid-recording (power loss, a crashed
  session) is now really repaired on recovery. The recorder never writes the
  WAV sizes; ffprobe still guessed the right duration from the file size, so
  the take looked fine in the Library while whisper read zero samples and
  every transcription of it failed. Recovery now checks the header's own
  data size and rewrites it when it does not fit the file.
- `rename` refuses to move a folder whose `meta.json` it cannot read, instead
  of moving it and then failing to write the title.
- Three small QML fixes found by running qmllint against the shell's modules:
  the recording row no longer shadows two properties of the shell's
  `CursorSurface` (its hover and selected fills ignored the colours the popup
  set), the level meter's `clip` property no longer shadows `Item.clip`, and
  the model picker no longer receives `null` for the duration of a live take.
  The dictionary status line renders as plain text like every other user
  string.

### Development
- CI never ran the two node test suites. The workflow did not install `nodejs`
  and `tests/lint.sh` guards both steps on having it, so 95 assertions covering
  `ui/format.js` and `ui/state.js` printed "skipped" on every pull request and
  had never once run. They are the safety net for the QML-to-JS extraction,
  which is the change that most needed one. The reason nobody noticed is the
  reason qmllint sat dead for weeks: a skipped check let the run pass. Skips
  are counted now and `LINT_EXPECT_SKIPS` fails the run when the count moves.
- A new `argcheck` test section covers the option and value handling above, and
  the export and delete sections cover the destination order and the two
  delete verbs: 718 CLI tests, up from 676.
- `scripts/dev-install.sh` no longer mirrors `AGENTS.md` or `.claude/` into the
  plugin directory. A real install is a plain clone and has neither, and
  `AGENTS.md` is the file the marketplace asked to be kept out of a distributed
  plugin in the first place.
- Both design specs under `docs/superpowers/specs/` carry a Superseded banner,
  and the README calls them design history. Their roadmaps promise whisper-cpp,
  sherpa-onnx speaker attribution and Ollama summaries, all of which this
  project has ruled out; linking them as current design contradicted the
  README's central promise.
- `SECURITY.md` says which versions get fixes. The two confirm dialogs share
  one declaration of their theme properties instead of two copies.
- The CLI test suite is split into sections that each start from a clean
  state, so `OMARECORDER_TEST_ONLY=export,tidy` runs just those. Failures now
  show the exit code and the command's last lines, skips are counted in the
  summary, the sandbox (with the CLI log) is kept when anything fails and is
  uploaded as a CI artifact, and the race and lock tests wait on the state
  they need instead of sleeping a fixed time. The sandbox moved out of the
  plugin tree to `~/.cache/omarecorder-tests/`. Two tests that reached past
  the sandbox (one into the real runtime dir, one stopping a unit on the real
  user manager) no longer do.
- The failure paths are tested, without hardware, in CI: a transcription
  whose engine dies (job removed, stderr kept, finished pieces published as
  partial), a cancel that lands mid-piece, the detached path under a stand-in
  `systemd-run`/`systemctl` (job carries its unit, reconcile drops a finished
  unit, cancel and `model cancel` stop a live one, a manager that refuses to
  start leaves no job), header repair of crash leftovers, a start with no
  microphone or a dead recorder, a stop whose mix or join fails, a corrupt or
  read-only `meta.json`, malformed ids against every command, the
  notification click action's argv, and the player's pid handling. The
  long-take stop confirmation and busy guards moved from the real-mic block
  to the fake stack. A suite-end check fails on any temp file left behind.
- A local kcov pass over the CLI test suite (not a CI gate, and it never will
  be; CONTRIBUTING says how to run one) found the lines no test reached, and
  a `surface` section now covers them: the usage error of every dispatcher,
  the human-readable output of `status`, `models` and `setup check`, the
  wl-clipboard paths of `copy`, `dictionary prompt --copy` and `dictionary
  import --clipboard`, the editor and shell hand-offs of `open`, `dictionary
  edit` and `library`, the notify-send fallback, the `/run/user` fallback
  when `XDG_RUNTIME_DIR` is unset, and a dictionary import with nothing
  usable. Three behaviour-neutral touches make the CLI traceable end to end,
  because kcov 43 stops recording a bash process once it traces a word that
  holds both a newline and a single quote, and cannot parse a script with a
  backslash-octal escape: the tidy awk program receives its one single quote
  (in the sentence-end regex) through `-v sq="'"`, its empty-word sentinel is
  `-` instead of `\001`, and the title and note sanitizers strip `[:cntrl:]`
  instead of an octal range (DEL now becomes a space too).
- The decisions the shell used to make inline in QML now live in `ui/state.js`
  as pure functions with node tests: which state changes are worth a re-list
  (and when an unchanged signature still is), which download finished, which
  rows a Library filter keeps (instant title/id/date matches plus the
  transcript hits, only when they answer the current query), and where the
  selection lands on arrow keys, on open and after a delete. `Service.qml`
  and `Library.qml` call them; nothing user-visible changed. The lint field
  contract check now reads `ui/*.js` too, so a CLI key rename cannot hide
  behind the move.
- `tests/lint.sh` runs qmllint for real (the binary lives off PATH on Arch, so
  the old check never fired) with the shell's modules registered, unit-tests
  `ui/format.js` under node, cross-checks the help text against the command
  dispatcher and the JSON fields the QML reads against the CLI, and enforces
  plain text, theme tokens and argv arrays in QML with grep. Checks that
  cannot run on a machine say so instead of showing a tick.

## [1.4.0] - 2026-09-02

### Changed
- The popup's key legend is pinned below the scroll area (it never scrolls
  out of view), wraps only at its separators, and opening settings (or
  pressing `d`) reliably lands on the whole section down to the dictionary
  card. Every screenshot and the marketplace preview were retaken from this
  release's UI.
- Pre-release polish from a four-persona UX review. The dictionary card's
  buttons explain themselves (tooltips, a plain-language caption), report
  their failures instead of going quiet, and got a keyboard path (`d` in the
  popup opens straight into adding an entry). The Library metadata line now
  says when a transcript came from cleaned-up audio and how many dictionary
  corrections tidy applied. `dictionary list --json` accepts the trailing
  flag like every other command, `--json` splits multi-arrow entries the
  same way the engine does, large imports are no longer slow, a failed
  export dies in the house voice, and an unknown model no longer gets a
  download suggestion that cannot work. An empty `list` at a terminal says
  how to start; the "Transcript ready" notification says when the cleanup
  pass fell back to the original audio; the LLM prompt tells the model to
  ask rather than guess when the "I talk about" line was left unfilled. The
  README's CLI block and two stale claims (idle icon, playback engine) were
  brought back in line with the code.

### Added
- The last stopped recording can be resumed: `record resume` on the CLI, and
  a full-width "Resume last recording · stopped 12m ago" button under Record
  in the popup (the take's title is in its tooltip), continue the most
  recently stopped take. The continuation is captured as a separate segment
  and joined losslessly on stop; the seam offsets land in `meta.json` as
  `resume_seams`, duration, size, levels and the waveform are refreshed, and
  an existing transcript is flagged stale the way trim does it. There is no
  time limit: the offer stands until it is used, a new recording starts, or
  the take is trimmed or deleted, and it is never automatic: the bar toggle
  and Record always start a new recording, and a trimmed take asks to be
  restored first. A crash mid-resume leaves the original untouched and joins
  the segment through the existing crash recovery. (#49)
- An optional audio cleanup pass at transcription time, off by default. With
  the `enhanceAudio` config toggle on (popup settings, next to the transcribe
  toggle) or `transcribe <id> --enhance`, the transcription pipeline copies
  the audio to a temporary WAV, runs a highpass filter, noise reduction
  (`afftdn`) and two-pass loudness normalization on the copy, transcribes the
  copy and deletes it. The recording itself is never modified. When the pass
  ran, the transcript header and `meta.json` say so; when it fails, the
  original audio is transcribed instead and the fallback is logged.
  `--no-enhance` overrides the config for one run. (#48)
- A corrections dictionary tidy applies to every transcript: plain text at
  `~/.config/omarecorder/dictionary`, one `what whisper wrote -> what you
  meant` per line, matched literally, case-insensitively and on whole words
  or phrases only. The raw transcript is never touched. It arrives seeded
  with a starter set of real whisper mishearings (Omarchy names, terminal
  vocabulary, tabletop and gaming words), created once and never rewritten
  by the app. `omarecorder dictionary` lists, `add` appends, `edit` opens
  the file, `export`/`import` move lists around (import merges: duplicates
  skipped, a conflicting entry keeps yours, malformed lines named), and
  `prompt --copy` puts a ready-made request on the clipboard so your own
  LLM can suggest entries; Settings grew a row with all of it. Editing the
  dictionary refreshes affected tidy transcripts the next time the Library
  lists them. (#47)

## [1.3.1] - 2026-09-02

### Fixed
- The model chips no longer get clipped. The playback readout reserved width
  even while invisible, and the width changed with the speed label, so
  "Accurate" was cut off by varying amounts. The readout now sits in a
  fixed-width slot sized to the recording's own duration, and on panes too
  narrow for the full labels the chips drop their estimates (names only,
  estimate in the tooltip) instead of getting cut off. (#42)

### Changed
- The playback speed is a small chip to the right of the time readout, where
  it clearly belongs to playback rather than transcription. It is visible
  before you press play, clicking it cycles the speed, and Ctrl+S still
  works. (#42)

## [1.3.0] - 2026-09-02

### Added
- Typing in the Library now searches transcript text as well as titles. A new
  read-only `search <text>` command greps what you actually read (the tidy
  transcript when it exists, raw otherwise) with case-insensitive fixed
  strings; the Library asks it a beat behind the keystrokes and folds the
  matches into the list, so title matching stays instant. (#41)
- A config toggle, off by default: `autoTranscribe` starts the transcription
  the moment a recording stops, with the default model, when that model is
  already downloaded. When it is missing nothing downloads on its own; the
  clickable notification stays as the consent step. The switch lives in the
  popup settings. (#40)
- The loop warning's advice is now a button. `transcribe <id> --chunk-s N`
  overrides the piece length per run, the length used is recorded in the
  transcript metadata, and the banner offers "Re-transcribe in shorter
  pieces", halving the recorded length each press down to a 300 second
  floor. (#38)
- A running model download can be cancelled: `model cancel <name>` on the
  CLI, and a cancel button in the Library action row while the picked model
  downloads. A queued chained transcription is dropped with the download and
  the notification says so; partial download files stay for voxtype to
  resume. (#39)
- `Ctrl+S` cycles the playback speed (1x, 1.25x, 1.5x, 2x; `Ctrl+Shift+S`
  backwards). The position readout shows the multiplier, and the choice
  holds for the whole session. (#42)
- Picking a model that is not downloaded yet now downloads it and transcribes
  the recording as soon as the download lands, in one press. The intent rides
  on the download job in state.json, so it survives switching recordings,
  closing the Library, even a shell restart; pressing the button for another
  recording mid-download re-aims the chain (last press wins). The CLI grew
  `transcribe <id> --download` for the same behaviour, and the clickable
  "Recording saved" notification uses it too instead of failing silently when
  the default model is missing. (#13)
- `Ctrl+M` in the Library cycles the model preset (Fast, Balanced, Accurate)
  without a mouse trip to the dropdown; `Ctrl+Shift+M` cycles backwards. Plain
  letters keep feeding the search filter as before. (#16)

### Changed
- The model picker in the Library is now three chips instead of a dropdown:
  Fast, Balanced and Accurate sit side by side, each showing its time
  estimate for the selected take (~4m) or its download size when the model
  is not installed, so the trade-off is visible before committing to a long
  transcription. One click (or Ctrl+M) switches; the engine model name moved
  into the chip tooltip. The settings section keeps its dropdown. (#26)
- The Recent list folds away while the popup settings are open, so on smaller
  displays the settings are in reach without scrolling past it. The section
  header stays put and says where the list went. (#15)

### Fixed
- A finished model download now removes its own job entry instead of leaving
  it for the next reconcile, so the bar no longer says "Downloading model"
  after the download is done, and the Library learns a model is installed the
  moment its download finishes instead of on the next reopen. (#13)

## [1.2.0] - 2026-09-02

### Added
- Every recording can carry a short note. `omarecorder note <id> <text>` sets
  it (empty text clears it), it shows up in `show --json` and `list --json`,
  and the Library detail pane has a quiet "Add a note" box under the metadata
  line. Notes are capped at 500 characters and stored in meta.json, so they
  stay with the recording through renames. (#9)
- Tidy now marks every spot where it collapsed a back-to-back repeated phrase
  with "(repeated Nx)" on the last kept word, so the reader knows the raw text
  holds more there. The markers flow into `copy` and `export` output like the
  rest of the tidy text; the `--raw` variants avoid them. (#14)
- Transcripts that contained a long repetition loop are flagged: when one
  collapse removed at least 40 words (tunable via `OMARECORDER_LOOP_WARN_WORDS`),
  `tidy` records `loop_warning` in the metadata and the Library shows a banner
  suggesting a re-transcribe with a larger model or a shorter chunk length.
  Tidy also records the number of collapse points and the longest run of
  removed words. (#20)

## [1.1.2] - 2026-09-02

### Fixed
- Library playback no longer stops when the recording list refreshes in the
  background (a transcription or download finishing, a rename). The selection
  handler now compares recording ids instead of row object identity, so only
  genuinely moving to a different recording resets playback and view state.
  (#30)
- The waveform strip is drawn at 2400x128 instead of 800x64, so it stays sharp
  on wide windows and high-DPI screens. Existing recordings get their strip
  redrawn once, the first time the list sees the old size. (#17)

### Removed
- `AGENTS.md` is no longer tracked in git. The marketplace review flagged it:
  a plugin install is a plain git clone, so a tracked agent-instruction file
  would land in every user's plugin directory and quietly steer any coding
  agent run there. The file stays in the maintainer's working copy for the
  review workflow; nothing about the plugin itself changes.

### Changed
- The idle bar icon is now a pair of tape reels instead of a microphone, so it
  no longer looks like a mic on/off toggle. Suggested by a Reddit reader who
  had already swapped theirs for a record dot. The panel hero and the Library
  header use the same reels; recording keeps the red dot and timer, and
  transcribing keeps the hourglass.

## [1.1.1] - 2026-08-30

### Fixed
- The orphan sweep no longer uses a recursive delete at all. The only folders
  it may remove are empty or hold nothing but the recorder's own header-stub
  WAV files, so it now removes exactly those files and `rmdir`s the folder,
  which refuses if anything unexpected appeared in the meantime. Found by a
  second-model review of the full 1.1.0 diff.

## [1.1.0] - 2026-08-30

The first evening of the public roadmap: everything below came off the issue
tracker (the pinned overview is issue #25), including two data-loss holes a
second-model review caught before they ever shipped.

### Added
- **Long-take stop guard.** Once a recording passes an hour, the keybinding,
  the bar right-click and `r` ask for a second stop within 10 seconds instead
  of stopping outright. The popup's Stop button and `record stop --force`
  still stop in one click. `OMARECORDER_STOP_CONFIRM_S` moves the threshold
  (0 disables).
- **Previous transcript in the Library.** Re-transcribing keeps the old text
  as `transcript.prev.md`; a "Previous" switch next to Raw / Tidy now shows
  it, with a notice that copy and export still use the current text.
  `list --json` / `show --json` gain `has_prev`, `prev_path` and `prev_text`.
- **Playback position readout.** "00:12 / 00:33" sits in the Library action
  row while a recording plays.
- Accessible names on every icon-only button and on the bar widget, derived
  from the tooltips they already had.

### Changed
- The Library's recording list scales with the card (30 % with a floor)
  instead of a fixed width. At the default card cap nothing moves; narrow
  screens keep a usable detail pane and scaled themes get more room.
- CI fully upgrades the Arch container (`pacman -Syu`) before installing.

### Fixed
- A crash between mkdir and the meta write left an orphan recording folder
  that the list skipped but whose id stayed blocked forever. Reconcile now
  sweeps them, carefully: folders younger than five minutes and folders
  holding anything the recorder did not write are never touched, anything
  with audio in it is salvaged through the normal crash recovery, and only
  an empty husk is removed.
- Two transcriptions finishing together could lose a `bench.json` speed
  measurement; the update now runs under the same lock as `state.json`.
- The transcription worker wrote its range-cut and chunk WAVs into
  `$XDG_RUNTIME_DIR`, which is RAM; a long take could push hundreds of MB
  there. They now live next to the recording as `audio.tx.*` and are cleaned
  on start, finish, cancel and the kill trap.
- The cancel-mid-chunk test could race on a very fast machine; it now waits
  until the worker is provably mid-flight on a non-final chunk.
- The 1.0.0 notes claimed in-process QtMultimedia playback; Library playback
  runs in mpv over its IPC socket and the notes now say so.

## [1.0.0] - 2026-08-30

First public release, on the Omarchy plugin marketplace. Everything below was
built on top of 0.1.1 in one sprint: the v0.2 roadmap, one v0.3 item (Obsidian),
a security pass, and a documentation rewrite in which every claim was checked
against the code.

### Added
- **Chunked transcription.** Takes longer than 30 minutes (`OMARECORDER_CHUNK_S`)
  are transcribed in equal pieces inside the one `systemd-run --user` unit, seams
  snapped to the nearest silence. `transcript.md` is republished after every
  piece, the Library shows "2/4 · 00:12", and **Cancel keeps the finished pieces**
  (`meta.transcript.partial`, "partial transcript" in the lists, a notice above
  the text). The speed estimate still learns from a cancelled run. This is also
  the mitigation for whisper's repetition loops on long inputs.
- **Live input meter.** While recording, an `ffmpeg -f pulse … astats` reader
  writes `$XDG_RUNTIME_DIR/omarecorder/level` four times a second; the popup and
  the Library show a level bar, and the bar widget reads **CLIP** instead of the
  timer while the input sits on the rails (held 1.5 s). Independent of the shell;
  it dies with the recorder.
- **Waveform strip, scrubber and trim.** `waveform.png` (800×64) is drawn on
  stop/import (and once, lazily, for recordings made before 1.0). In the Library
  the strip is a scrubber (click, `Space`, `←`/`→` ±5 s; playback runs in mpv
  outside the shell, driven over its IPC socket). `F3` / the scissors enter trim
  mode with two drag handles, **Preview**, and **Trim** (confirmed). `omarecorder
  trim <id> --from s --to s [--replace] | --restore`: lossless `-c copy`, the first
  original kept as `audio.orig.wav`, transcript flagged stale until re-transcribed.
- **Send to Obsidian.** `omarecorder export <id>` writes a note (YAML frontmatter
  + transcript) into the folder where Obsidian itself files new notes (read from
  the vault's `.obsidian/app.json`, never overridden), then opens it via
  `obsidian://`. `omarecorder vaults` lists vaults; Settings gets a vault picker;
  config `obsidianVault` / `exportDir`; without Obsidian the note lands next to
  the recording.
- **Tidy transcripts.** Every transcription also writes `transcript.tidy.md`:
  paragraphs at sentence ends and piece boundaries, and phrases whisper repeated
  back to back collapsed to one copy (a deterministic awk script, local, raw file
  untouched). The Library shows it by default with a Raw / Tidy switch; `copy` and
  `export` use it unless `--raw`; `omarecorder tidy <id>` rebuilds it; older
  transcripts get one on the next listing.
- **Import from the popup** (`i`): a path field that runs `omarecorder import`.
- `omarecorder copy <id>` (transcript → clipboard), `delete --permanent`,
  `import` accepts `~`, `setup check --json` reports `tools[]` / `missing[]` with
  the package for each tool; the Setup card lists them.
- Download progress is published into the state file by the download worker.
- `tests/lint.sh` (shellcheck, manifest schema, QML hygiene, README sections) and
  a GitHub Actions workflow that runs it plus the CLI tests in an Arch container.
- `AGENTS.md` for second-model code review.

### Changed
- **No polling, for real.** The shell no longer re-runs `list --json` every
  second while a job runs; every update arrives through the watched state file,
  the level file and the transcript file.
- `state.json` read-modify-write runs under `flock`; workers receive
  `XDG_RUNTIME_DIR`/`HOME`; the transcription worker only ever signals its own
  child, never the process group.
- `delete` says what it does: it moves to the trash with `gio` and **refuses**
  when that is impossible; `--permanent` is the only path to `rm -rf`. Without a
  terminal it requires `--yes`.
- "both": crash recovery mixes `mic.wav` + `system.wav`; a failed mix is a
  reported error, never a 0-second "saved".
- whisper's stderr goes to a per-job file (kept only on failure as
  `~/.local/state/omarecorder/tx-<id>.err`); the log rotates at 1 MB and is no
  longer mined for failure messages.
- The version is read from `manifest.json` (one source). Manifest gains
  `homepage`.
- Tests: 67 → 200+ assertions; a missing engine/model/mic is a failure unless
  `OMARECORDER_TEST_ALLOW_SKIP=1`; new coverage for hostile titles, `--from/--to`,
  delete safety, file modes, concurrency, `both` crash recovery, chunking and
  cancel, the meter parser and a live meter, `system`/`both` sources, the real
  systemd path, trim/restore, vaults/export.
- Popup hero names the job ("Transcribing 00:24:36 · Sons of Suds…"); the take
  being recorded is no longer repeated in Recent; the hero toggle switch is gone.
- Recent rows show the transcription's elapsed time; the Library shows it once.
- Settings no longer duplicate the popup's Source control; rename hint shown
  once; re-transcribe preselects the model that made the visible transcript.
- Library: "open in editor" / "copy transcript" / "send to Obsidian" sit at the
  top-left of the transcript box, outside the scroll area, with "Copied" / "Sent"
  confirmations; the action row is compact (three presets, "Re-transcribe").
- Clipping detection skips the first 2 s and decides on the share of samples at
  the rail (`levels.clipped_pct` > 0.05 %). README recommends 30 to 40 % input for
  laptop mics.

### Fixed
- "System audio" recorded the microphone. `pw-record --target <sink>.monitor` silently
  falls back to the default source because PipeWire has no node by that name; the
  recorder now targets the sink with `stream.capture.sink=true` and the tests check
  the live PipeWire links. "Mic + system audio" had been two copies of the mic.
- `show --json` failed with "Argument list too long" on a long transcript.
- Newlines in a title were deleted instead of becoming spaces; two same-second
  recordings could share an id; `import` swallowed unknown flags; `config get`
  of an unknown key printed `null`; `recordingsDir` accepted any string.
- `meta.json` could be blanked by a failing measurement (empty JSON is refused;
  values go through `--arg`/`--argjson`).
- A first import on a fresh profile skipped the waveform (`$STATE_DIR` did not
  exist yet).
- A home directory with a space broke every CLI call from the shell.

### Security
- **Command injection** via a recording title in "Copy transcript"
  (`bash -c "sed … <path> | wl-copy"`; an imported file with a hostile name was
  enough). The clipboard copy is a CLI command called with an argv array; no
  shell string is built from data anywhere.
- **No `/tmp` fallback** for runtime state: `$XDG_RUNTIME_DIR` (or
  `/run/user/UID`) only, `0700`; the CLI refuses to run without one.
- **Private files**: `umask 077` for recordings, transcripts, notes, config and state.
- `--from`/`--to` (transcribe, play, trim) validated as non-negative numbers and
  passed as arguments, never word-split into ffmpeg/mpv.
- User strings render as plain text in every QML `Text` (titles, meta line,
  errors, dialogs).
- `stop-play` only signals a pid whose `comm` is `mpv`/`pw-play`.

### Removed
- The graphical file picker that was planned for popup import: a QtQuick
  `FileDialog` crashes Quickshell on Omarchy 4 (in-shell and in its own
  process). Back once that is fixed upstream.
- From the roadmap: `whisper-cpp` and `sherpa-onnx` engines: they would be new packages.

## [0.1.1] - 2026-08-30

First polish round, driven by two persona walkthroughs (a first-time user and
a professional audio recordist; the first-time user's notes weighed more).

### Added
- Clipping detection: every stop/import measures peak/RMS/flatness with
  `ffmpeg astats` and stores `levels` in `meta.json`. Clipped takes get a
  "⚠ clipped" mark in every list, a note in the Library, and a "mic gain too
  high" warning in the saved notification. `omarecorder analyze <id>` measures
  existing recordings.
- Crash recovery: if the recorder died (power loss, shell killed), the next
  command repairs the WAV header, fills in the duration/levels and notifies.
- Re-transcribing keeps the previous text as `transcript.prev.md`.
- Friendly names for untitled recordings ("Recording · Aug 29, 23:56").
- The in-progress take shows live in Recent and the Library ("Recording… 00:04:25");
  it cannot be transcribed or deleted until it is stopped.
- Library: search box in the header, recording count, key hints in a footer,
  "Renaming: Enter saves, Esc cancels" cue, Space types into a non-empty search.

### Changed
- Bar: the slot grows with the timer instead of overflowing into neighbours;
  idle shows a microphone glyph (recording = red record glyph + timer).
- Popup rows use words for the main action ("Transcribe" / "Open") instead of
  icons only; opening settings scrolls them into view.
- Library uses the theme's `[popups]` chrome (same as the bar popup); newest
  recording is selected on open; delete dialog says "Move to trash" and
  defaults to Cancel.
- Notifications name the recording and say what happens next; cancelling a
  transcription produces "Transcription cancelled" instead of a failed unit.
- Speed estimates: "≈ 2m (est.)" until measured; the estimate learns only from
  clips ≥ 60 s and uses sub-second timing.
- `omarecorder list` prints durations as HH:MM:SS.

### Fixed
- Importing two files with the same mtime second failed (`date` parse error).
- Recent rows showed "0s" right after stopping (state bumped after finalize).
- Cancelling a transcription no longer trips the systemd "failed unit" toast.

## [0.1.0] - 2026-08-29

### Added

* `bin/omarecorder` CLI: record (mic / system / both via `pw-record`), import, list, rename, delete (trash),
  transcribe with voxtype in a detached `systemd-run` unit, model catalog + background downloads,
  per-machine speed calibration for estimates, config, setup check.
* Bar widget + popup: record/stop toggle with timer, source picker, recent recordings, settings, setup card.
* Library overlay: search, list, editable title, model picker with estimates, transcribe/cancel, play,
  open/copy transcript, open folder, delete with confirmation, transcript view.
* Design spec: `docs/superpowers/specs/2026-08-29-omarecorder-design.md`.

