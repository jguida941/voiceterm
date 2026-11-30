<p align="center">
  <img src="img/logo-hero-transparent.png" width="460" alt="VoiceTerm">
</p>

Dictate a prompt into Codex or Claude Code from your terminal. VoiceTerm uses
Whisper on your machine to turn speech into text. Review the transcript before
sending it, or use a wake phrase for hands-free input.

## Demo

<p align="center">
  <a href="img/voiceterm-walkthrough.mp4"><img src="img/voiceterm-dictation.gif" width="760" alt="VoiceTerm records a spoken phrase, shows the live microphone level, and places the transcript in the Codex composer"></a>
</p>

[Watch the 33-second walkthrough (MP4)](img/voiceterm-walkthrough.mp4) · [Voice controls](guides/USAGE.md#core-controls)

Recorded in the VS Code terminal with Codex. The full video also shows voice
settings, Theme Studio, four palettes, and the Full, Minimal, and Hidden HUDs.

## Install and start

With Codex or Claude Code installed and signed in, run these commands from your
project directory on macOS or Linux. Allow microphone access and let the first
launch download a Whisper model.

```sh
brew tap jguida941/voiceterm
brew install voiceterm
voiceterm --voice-send-mode insert
```

Press `Ctrl+R`, speak, then pause. Your words appear in the composer. Edit them
and press Enter when you’re ready to send. For Claude Code, add `--claude` to
the launch command.

[First-run guide](QUICK_START.md) · [PyPI, source, macOS app, and WSL2 installation](guides/INSTALL.md#choose-an-install-path)

## Customize the terminal

| Voice settings · `Ctrl+O` | Theme Studio · `Ctrl+Y` |
| :---: | :---: |
| [<img src="img/vscode-voice-settings.png" width="400" alt="Voice settings with microphone sensitivity selected and wake-word, send-mode, and macros controls visible">](img/vscode-voice-settings.png) | [<img src="img/vscode-theme-studio.png" width="400" alt="Theme Studio with HUD borders selected and the palette, glyph, and animation controls visible">](img/vscode-theme-studio.png) |
| [Set up voice capture](guides/USAGE.md#settings-menu) | [Open Theme Studio](guides/USAGE.md#theme-studio) or [change the HUD layout](guides/USAGE.md#hud-styles) |

## Documentation

- [Usage guide](guides/USAGE.md) — shortcuts, wake phrases, image prompts, transcript history, and project macros.
- [Compatibility](guides/USAGE.md#ide-compatibility) — tested terminal hosts and [supported AI CLIs](guides/USAGE.md#backend-support).
- [CLI flags](guides/CLI_FLAGS.md) and [Whisper models](guides/WHISPER.md) — configure startup, voice behavior, and transcription.
- [Troubleshooting](guides/TROUBLESHOOTING.md) — diagnose audio, model, backend, and terminal issues.
- [Contributor guide](.github/CONTRIBUTING.md) — build, test, and propose changes.

[All guides](guides/README.md) · [Changelog](CHANGELOG.md) · [Issues](https://github.com/jguida941/voiceterm/issues) · [Security](.github/SECURITY.md) · [Proprietary evaluation license](LICENSE)
