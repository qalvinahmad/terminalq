# TerminalQ documentation

TerminalQ is a desktop terminal where an agent can propose commands but never run them unseen. Every command is a block with its output, status and duration, and each agent step waits for approval, editing or rejection before it runs in a sandbox with the network closed. This is stage one: it is tested on Linux and type-checked for Apple silicon, but has not yet been run on a Mac.

## Contents

- [Try it](#try-it)
- [Features](#features)
- [Platforms and technology](#platforms-and-technology)
- [Source code](#source-code)

## Try it

- Open the [live demo](https://terminalq.vercel.app) in a browser.
- Watch the [promo video](../assets/demo.mp4).
- See the screenshots in the [README](../README.md).

## Features

- Every command is a block with its output, status and duration
- Agent steps wait for approval, editing or rejection
- Agent commands run in a sandbox with the network closed
- Replay of saved sessions
- AI is off until you choose a provider

## Platforms and technology

| | |
|---|---|
| Version | 0.1.0 |
| Category | Developer Tools |
| Platforms | Linux, macOS |
| Built with | Rust, Tauri, React, TypeScript, xterm.js, Vite |

## Source code

This repository is the public showcase. The source code is kept in a private repository and is available on request for hiring and client reviews.

Changes are listed in the [changelog](../CHANGELOG.md).
