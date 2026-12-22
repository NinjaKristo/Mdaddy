<p align="center">
  <img src="docs/logo.png" alt="Mdaddy" width="420">
</p>

<p align="center">
  A fast, portable Markdown editor for Windows.
</p>

## What makes it different

- **One portable exe.** No installer. No telemetry.
- **Three views.** Visual, instant rendering, or split source.
- **Tabs that keep up.** They wrap into rows, tear off into new windows, and work from the keyboard.
- **Safe links.** Risky links are flagged. A document can never launch a program.
- **Drop browser tabs in.** They become a list of titled links.
- **Fold code blocks.** One at a time, or all at once.
- **AI with what you already pay for.** Claude Pro, ChatGPT Plus, or local Ollama.
- **Export anywhere.** PDF, HTML, Word, or long PNG.

<p align="center">
  <img src="docs/screenshots/main.png" alt="Mdaddy editor" width="100%">
</p>

## Download

Get `Mdaddy.exe` from [Releases](https://github.com/NinjaKristo/Mdaddy/releases). Run it. That's it.

Press <kbd>Ctrl</kbd>+<kbd>Shift</kbd>+<kbd>P</kbd> for every command. All shortcuts can be changed in Settings.

## Build

Windows 10/11, Node.js, Rust, and Git Bash.

```bash
npm install
bash scripts/build-release.sh
```

The exe lands in `release/Mdaddy.exe`.

## For contributors and AI agents

- [AGENTS.md](AGENTS.md): working rules
- [CLAUDE.md](CLAUDE.md): architecture, risky areas, shortcut map
- [tests/TEST-PLAN.md](tests/TEST-PLAN.md): how to test
- [docs/UI-BUTTONS.md](docs/UI-BUTTONS.md): controls and artwork

## License

MIT. See [LICENSE](LICENSE).
