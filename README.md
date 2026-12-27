<p align="center"><img src="assets/icon.svg" width="96" height="96" alt="TerminalQ icon"></p>
<h1 align="center">TerminalQ</h1>
<p align="center">A desktop terminal where an agent can propose commands but never run them unseen.</p>

<p align="center"><img src="assets/screen-1.png" width="820" alt="An agent step waiting for approval"></p>

> Stage one, tested on Linux. Type-checked for Apple silicon but not yet run on a Mac.

## Features

- Every command is a block with its output, status and duration
- Agent steps wait for approval, editing or rejection
- Agent commands run in a sandbox with the network closed
- Replay of saved sessions
- AI is off until you choose a provider

## Stack

Rust, Tauri 2, React.

## Source

The code is in a private repository.
