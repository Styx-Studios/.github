# Styx Studios

We make **Local**, a family of desktop apps for Windows and Linux that keep your files on your
computer and work without an account. Every app is written in Rust, including the interface.

| App | What it is |
|---|---|
| [Local Writer](https://github.com/Styx-Studios/Local-Writer) | word processor (`.docx`, `.odt`) |
| [Local Sheets](https://github.com/Styx-Studios/Local-Sheets) | spreadsheets (`.xlsx`, `.ods`, `.csv`) |
| [Local Slides](https://github.com/Styx-Studios/Local-Slides) | presentations (`.pptx`) |
| [Local PDF](https://github.com/Styx-Studios/Local-PDF) | PDF reader and editor |
| [Local Keys](https://github.com/Styx-Studios/Local-Keys) | password manager, desktop and Android |
| [Local Image](https://github.com/Styx-Studios/Local-Image) | image viewer |
| [Local Photo](https://github.com/Styx-Studios/Local-Photo) | RAW photo editor and library |
| [Local Raster](https://github.com/Styx-Studios/Local-Raster) | raster image editor |
| [Local Vector](https://github.com/Styx-Studios/Local-Vector) | vector graphics editor |
| [Local Player](https://github.com/Styx-Studios/Local-Player) | video and audio player |
| [Local Sound](https://github.com/Styx-Studios/Local-Sound) | multitrack audio workstation: mixer, MIDI and score |
| [Local Notebook](https://github.com/Styx-Studios/Local-Notebook) | Markdown notes over a folder of files, desktop and Android |
| [Local Mind](https://github.com/Styx-Studios/Local-Mindmap) | mind maps |
| [Local Agenda](https://github.com/Styx-Studios/Local-Agenda) | calendar, tasks and reminders, desktop and Android |
| [Local Utils](https://github.com/Styx-Studios/Local-Utils) | small everyday tools |

Each app's README says what it does and where it comes from; its `ROADMAP.md` says honestly what
works, what is weak and what is planned. All of them live in this
organization.

## How we make the Local apps

These decisions hold for every app.

- **Local files, no account.** The apps open and save files on your disk. Nothing needs a login or a
  server of ours. The only network use is the update check on GitHub, and AI if you turn it on.
- **Rust only, including the UI.** One toolchain, memory safety by default, and no native libraries
  to install. The interface is [egui](https://github.com/emilk/egui) on wgpu. Cryptography and TLS
  are pure Rust too (RustCrypto): no `ring`, `aws-lc` or OpenSSL in the programs.
- **One repository per app, self-contained.** Each app vendors what it builds with (our forks of
  egui and winit, and the shared crates), so a release depends only on its repository and
  crates.io. Shared code (updater, AI panel, MCP server, icons) has one source and is mirrored into
  every app with a hash check.
- **Forks with selective sync.** Most apps start from an open-source Rust app, credited in its
  README. The fork is ours: the upstream is a source of fixes (crashes, data loss, security, file
  compatibility), reviewed one by one, not of direction.
- **Dependencies are governed.** A dependency is added only after checking its license and source,
  and every app's inventory is kept in one place. No git dependencies, no pre-built binaries.
  `cargo-deny` checks advisories, licenses and bans on every build.
- **Releases are reproducible from a tag.** GitHub Actions builds every release from a tagged commit
  with locked dependencies, on Windows and Linux, and publishes a SHA-256 checksum for every file. The in-app
  updater refuses a download whose checksum doesn't match, or that has none.
- **AI is optional and yours.** No model or key ships with the apps. You bring a provider, in the
  cloud or local (llama.cpp, Ollama); the app sends only what you ask it to.
- **Agents can use the apps.** Every app exposes its commands over MCP, so an AI agent can operate it
  the way a person does.
- **Windows and Linux.** That is what we use and test. Android exists where it makes sense (Keys,
  Notebook), with the same file format as the desktop. Other systems may build, but are not
  published.

## Made with AI agents

Most of the code in these apps is written by AI coding agents (Claude Code and OpenCode), working
from written plans and reviewed by the maintainer, who decides what gets built and how. Every change
has to pass the same local checks (format, lints, tests, layer rules, license audit) and the CI on
Windows and Linux before it is released. We say this so you can judge the code with that in mind.
If something is wrong, open an issue in the app's repository.
