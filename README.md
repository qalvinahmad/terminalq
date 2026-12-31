<p align="center"><img src="assets/icon.svg" width="96" height="96" alt="TerminalQ icon"></p>
<h1 align="center">TerminalQ</h1>
<p align="center">A desktop terminal where an agent can propose commands but never run them unseen.</p>

<p align="center"><img src="assets/screen-1.png" width="820" alt="An agent step waiting for approval"></p>

> Stage one, tested on Linux. Type-checked for Apple silicon but not yet run on a Mac.

**[Live demo](https://terminalq.vercel.app)**

## Features

- Every command is a block with its output, status and duration
- Agent steps wait for approval, editing or rejection
- Agent commands run in a sandbox with the network closed
- Replay of saved sessions
- AI is off until you choose a provider

## Stack

Rust, Tauri 2, React.

## Documentation

- [Documentation](docs/README.md): features, platforms and how to try it
- [Changelog](CHANGELOG.md): what changed and when

## Source

The code is in a private repository.

<p align="center"><img src="assets/source/private-repo.png" width="760" alt="Private repository on GitHub" /><br><sub>The private repository on GitHub.</sub></p>

## Previews

| | |
|---|---|
| ![](assets/previews/preview-1.png) | ![](assets/previews/preview-2.png) |
| ![](assets/previews/preview-3.png) | ![](assets/previews/preview-4.png) |
| ![](assets/previews/preview-5.png) | ![](assets/previews/preview-6.png) |

[Watch the demo video](assets/demo.mp4)
