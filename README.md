<p align="center">
  <img src="img/logo-hero-transparent.png" width="460" alt="VoiceTerm">
</p>

Dictate a prompt into Codex or Claude Code from your terminal. VoiceTerm uses
Whisper on your machine to turn speech into text. Review the transcript before
sending it, or use a wake phrase for hands-free input.

## Demo

<p align="center">
  <a href="img/voiceterm-walkthrough.mp4"><img src="img/voiceterm-dictation.gif" width="880" alt="VoiceTerm recording and staging a prompt in Codex, followed by the VoiceTerm HUD in Claude Code"></a>
</p>

[Watch the 36-second walkthrough (MP4)](img/voiceterm-walkthrough.mp4) · [Voice controls](guides/USAGE.md#core-controls)

Watch a spoken phrase appear in Codex and see the same controls in Claude Code.
The walkthrough also shows Settings, Theme Studio, and all three HUD layouts.

## Install and start

Install VoiceTerm with Homebrew on macOS or Linux.

```sh
brew tap jguida941/voiceterm
brew install voiceterm
```

Sign in to your preferred CLI, then launch VoiceTerm from your project directory.

| CLI | Launch in Insert mode |
| --- | --- |
| Claude Code | `voiceterm --claude --voice-send-mode insert` |
| Codex | `voiceterm --codex --voice-send-mode insert` |

On first launch, allow microphone access and let the Whisper model download.
Press `Ctrl+R`, speak, then pause. Edit the transcript in the composer and
press Enter when you’re ready to send.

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
