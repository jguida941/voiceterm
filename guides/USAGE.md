<a id="usage-guide"></a>

# VoiceTerm usage guide

Dictate into Claude Code or Codex, review what Whisper transcribed on your machine, and send it from the same terminal. If you still need to install VoiceTerm, follow the [quick start](../QUICK_START.md).

<a id="recommended-reading-paths"></a>

[First prompt](#dictate-your-first-prompt) · [Voice modes](#voice-modes) · [Shortcuts](#core-controls) · [Settings](#settings-menu) · [HUD and themes](#customization) · [Microphone setup](#microphone-and-diagnostics)

<a id="start-in-60-seconds"></a>
<a id="how-voice-input-works"></a>

## Dictate your first prompt

From your project directory, launch your CLI in **Insert** mode so you can review the transcript.

| CLI | Launch command |
| --- | --- |
| Claude Code | `voiceterm --claude --voice-send-mode insert` |
| Codex | `voiceterm --codex --voice-send-mode insert` |

1. Press `Ctrl+R` and say “Show me where this project starts.”
2. Pause. Your words appear in the CLI’s input field.
3. Edit the text and press `Enter` to send it.

While recording in Insert mode, press `Ctrl+E` to finish early and review the text. Pressing `Ctrl+R` again during recording discards that take. [Watch the terminal walkthrough](../README.md#demo).

## Voice modes

<a id="auto-voice-x-send-mode"></a>
<a id="practical-notes"></a>

Choose when recording starts and what happens to the transcript. These controls work independently.

| Control | Choices |
| --- | --- |
| `Ctrl+V` toggles auto-voice | **Off** starts a recording when you press `Ctrl+R`. **On** listens automatically when the prompt is ready. |
| `Ctrl+T` toggles send mode | **Insert** leaves the transcript in the input field for review. **Auto** submits it immediately and is the default on a fresh install. |

<a id="wake--voice-send-flow-hands-free"></a>

### Dictate and send hands-free

Open Settings with `Ctrl+O`. Turn on **Wake word** and **Auto-voice**, then choose **Insert** as the send mode. Wake-word listening is off by default.

1. Say “hey claude” or “hey codex,” then speak your prompt.
2. Pause and review the transcript in the terminal.
3. Say “send,” “send message,” or “submit.” You can also say “hey claude send” or “hey codex send” to submit staged text.

To start with these settings, add `--auto-voice --wake-word --voice-send-mode insert` to your preferred CLI launch command.

<a id="long-dictation-auto-voice--insert"></a>

For longer prompts, use auto-voice with Insert mode. VoiceTerm transcribes in chunks of up to 30 seconds by default. Each chunk appears in the input field, and you decide when to send the whole prompt. [Capture timing and duration flags](CLI_FLAGS.md#capture-tuning).

### Built-in voice navigation commands

| Say this as a separate phrase | What happens |
| --- | --- |
| “scroll up” or “scroll down” | Scrolls one terminal page. |
| “show last error” | Displays the latest error line in the HUD. |
| “copy last error” | Copies that line to the clipboard. |
| “explain last error” | Sends the error to the active CLI and asks for an explanation. |

[Project voice macros](#project-voice-macros) take precedence when phrases overlap. Use “voice scroll up” or “voice scroll down” to request scrolling explicitly.

## Core controls

<a id="capture-and-send"></a>
<a id="hud-and-overlays"></a>
<a id="session-control"></a>

| Task | Shortcut |
| --- | --- |
| Start or cancel a voice recording | `Ctrl+R` |
| Finish early in Insert mode, then send when ready | `Ctrl+E` to transcribe, `Enter` to send |
| Toggle auto-voice or send mode | `Ctrl+V` for auto-voice, `Ctrl+T` for Insert/Auto |
| Capture a screenshot prompt | `Ctrl+X` |
| Open transcript or notification history | `Ctrl+H` for transcripts, `Ctrl+N` for notifications |
| Open settings or Theme Studio | `Ctrl+O` for settings, `Ctrl+Y` for the studio |
| Cycle the color theme or HUD layout | `Ctrl+G` for colors, `Ctrl+U` for layout |
| Show shortcut help | `?` |
| Interrupt the CLI, send end-of-input, or quit VoiceTerm | `Ctrl+C`, `Ctrl+D`, or `Ctrl+Q`, respectively |

With mouse support enabled, click a HUD button or select it with the Left/Right arrows and press Enter. In Cursor, turn **Mouse** off for wheel or touchpad scrolling. You can drag the scrollbar in either mode.

## Settings menu

Press `Ctrl+O`. Use Up/Down to select a row, Left/Right to change a value, Enter to activate it, and Esc to return to the CLI.

- **Voice** controls auto-voice, wake-word sensitivity and cooldown, send mode, and mic threshold.
- **Input and display** options include image capture, project macros, mouse controls, and the transcription latency badge.
- **Backend** and **Pipeline** show which CLI and transcription pipeline the session uses.

VoiceTerm saves settings in `~/.config/voiceterm/config.toml`. A launch flag overrides the saved value for that session. [View the settings screen](../img/vscode-voice-settings.png).

## Customization

### HUD styles

Press `Ctrl+U` to cycle layouts or choose a layout at launch. For example, `voiceterm --hud-style minimal` starts with a single status line.

| Layout | What you see |
| --- | --- |
| Full (default) | A multi-row HUD with recording status, microphone level, and clickable controls. |
| Minimal | A single status line that leaves more room for the conversation. |
| Hidden | A small launcher when idle and a recording indicator while listening. Select **hide** to collapse the launcher. Select **open** once to restore it and again to switch layouts. |

### Themes

Press `Ctrl+G` to cycle palettes, or select a named palette in Theme Studio. To launch with the same colors each time, use a flag such as `--theme catppuccin`. Use `--no-color` for a plain terminal. [Palette names and display flags](CLI_FLAGS.md#themes--display).

### Theme Studio

Press `Ctrl+Y`. Tab and Shift+Tab move between pages. Use Up/Down to select a control, Left/Right to adjust a value, and Enter to apply a selection.

| Page | What you can do |
| --- | --- |
| Home | Pick a theme, adjust the HUD, and undo, redo, or roll back edits. |
| Colors and Borders | Edit individual colors on **Colors**. Choose a frame style on **Borders**. |
| Components and Preview | Check which colors each component uses, then preview the HUD and notifications. |
| Export | Save a theme to `~/.config/voiceterm/themes/`, copy it, or import a theme file. |

To use an exported theme, launch with `--theme-file <path>`. VoiceTerm reloads valid edits while it runs. [View Theme Studio](../img/vscode-theme-studio.png).

## Image mode (picture prompts)

Press `Ctrl+X` for a single screenshot. For repeated captures, turn on **Image mode** in Settings. The HUD’s **[rec]** button then takes screenshots, and `Ctrl+R` still records your voice.

VoiceTerm saves the PNG under `.voiceterm/captures/` in your project and inserts an image prompt into the CLI. Insert mode lets you review it. Auto mode sends it immediately. macOS uses `screencapture`. On other platforms, set `--image-capture-command` to a command that writes to `VOICETERM_IMAGE_PATH`. [Image capture options](CLI_FLAGS.md#voice-behavior).

## Transcript history

Press `Ctrl+H`, type to filter, and use Up/Down to select an entry. Press Enter on a **mic** or **you** entry to put it back into the CLI input. **ai** entries are read-only. Esc closes history.

To keep a conversation across sessions, launch with `--session-memory`. The default file is `.voiceterm/session-memory.md` in your project. [Session logging options](CLI_FLAGS.md#logging).

### Notification history

Press `Ctrl+N` to revisit messages after they disappear from the HUD. Each entry shows its severity, including warnings and errors. Press Esc to close.

## Project voice macros

Map phrases you use often to reusable text in `.voiceterm/macros.yaml` in your project. Turn on **Macros** in Settings to enable matching. It is off by default.

```yaml
macros:
  run tests:
    template: "cargo test --all-features"
    mode: insert
```

Say “run tests” to put `cargo test --all-features` in the CLI’s input field for review. Matching ignores case and extra whitespace. Use `{TRANSCRIPT}` in a template to include the words spoken after its trigger.

From a VoiceTerm source checkout, run `./scripts/macros.sh wizard` to install a starter pack. [Macro wizard and starter packs](../scripts/README.md#macrossh).

<a id="common-tasks"></a>
<a id="adjust-microphone-sensitivity"></a>
<a id="check-or-select-audio-devices"></a>
<a id="run-diagnostics"></a>
<a id="tune-auto-voice-timing"></a>
<a id="launch-recipes"></a>

## Microphone and diagnostics

| Task | What to run or press |
| --- | --- |
| Choose a microphone | Run `voiceterm --list-input-devices`, then launch with `--input-device "Device Name"`. |
| Calibrate sensitivity | Run `voiceterm --mic-meter`. During a session, `Ctrl+]` makes the mic less sensitive and `Ctrl+\` or `Ctrl+/` makes it more sensitive. |
| Check your setup | Run `voiceterm --doctor` for diagnostics. |
| Test one recording | Run `voiceterm --capture-once --format text` to print the transcript and exit. |
| Set the transcription language | Add `--lang en` for English. See the [Whisper guide](WHISPER.md) for language and model settings. |
| Adjust when auto-voice starts | Add `--auto-voice-idle-ms 1200` to set the idle wait in milliseconds. See [voice behavior flags](CLI_FLAGS.md#voice-behavior). |

### Startup splash behavior

Set `VOICETERM_STARTUP_SPLASH_MS=0` to skip the splash delay or `VOICETERM_NO_STARTUP_BANNER=1` to hide the banner. [Startup environment variables](CLI_FLAGS.md#environment-variables).

### Notification sounds

Launch with `--sounds` for audio notifications. Use `--sound-on-complete` or `--sound-on-error` to select a single event. [Sound options](CLI_FLAGS.md#sounds).

## Status line reference

| HUD message | What it means |
| --- | --- |
| `Ready` / `Listening Manual Mode` | Idle and ready for input / recording after a manual trigger. |
| `Processing` / `Responding` | Whisper is transcribing / VoiceTerm sent a prompt and is waiting for backend output. |
| `Transcript queued (N)` | Claude Code is busy. VoiceTerm holds the transcript until Claude is ready. With Codex, the transcript goes straight into its input field. |
| `No speech detected` | The capture ended without enough speech. Check the input device and mic sensitivity. |
| `Wake: ON` / `PAUSED` / `ERR` | The wake listener is active, temporarily paused, or failed to start. |

The optional latency badge measures transcription time after a recording ends. Choose **RTF** in Settings to see transcription time divided by speech duration. A value below 1 means transcription was faster than real time. [Troubleshoot audio, latency, and display issues](TROUBLESHOOTING.md).

## Backend support

**Claude Code** (`--claude`) and **Codex** (`--codex`, also the default) are supported. For first-time sign-in, run `voiceterm --login --claude` or `voiceterm --login --codex`.

Aider, OpenCode, and custom commands use an experimental overlay. Aider and OpenCode are unverified. The Gemini CLI integration is currently nonfunctional. [Backend selection flags](CLI_FLAGS.md#backend-selection).

## IDE compatibility

| Terminal host | Support for Claude Code and Codex |
| --- | --- |
| Cursor | Verified |
| JetBrains terminals, including IntelliJ, PyCharm, WebStorm, and CLion | Verified |
| AntiGravity | Unsupported |
| Other IDE terminals | Unverified |

If the HUD flickers or leaves stale lines, resize the terminal by one row or column to redraw it. [Terminal and IDE troubleshooting](TROUBLESHOOTING.md#terminal-and-ide-issues).

<a id="see-also"></a>

[All guides](README.md) · [CLI flags](CLI_FLAGS.md) · [Troubleshooting](TROUBLESHOOTING.md) · [Changelog](../CHANGELOG.md)
