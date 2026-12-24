<p align="center">
  <img src="native/Taavod/Resources/Mascot/ShihTzu-Icon.png" width="128" alt="Taavod icon, a Shih Tzu">
</p>

<h1 align="center">Taavod</h1>

<p align="center">
  A native Mac app for practicing SQL and Python and running a job search, with an AI coach that sees what you're working on.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Swift_6-F05138?style=for-the-badge&logo=swift&logoColor=white" alt="Swift 6">
  <img src="https://img.shields.io/badge/SwiftUI-0A84FF?style=for-the-badge&logo=swift&logoColor=white" alt="SwiftUI">
  <img src="https://img.shields.io/badge/macOS_26+-000000?style=for-the-badge&logo=apple&logoColor=white" alt="macOS 26+">
  <img src="https://img.shields.io/badge/Claude_API-D97757?style=for-the-badge&logo=claude&logoColor=white" alt="Claude API">
  <img src="https://img.shields.io/github/v/release/Hezi777/taavod?style=for-the-badge&label=release" alt="Latest release">
</p>

<p align="center">
  <a href="https://github.com/Hezi777/taavod/releases/latest">Download</a> ·
  <a href="docs/SETUP.md">Setup</a> ·
  <a href="agent_docs/architecture.md">Architecture</a> ·
  <a href="docs/DESIGN.md">Design notes</a>
</p>

![A SQL exercise in Taavod with its results](docs/screenshots/practice.webp)

Taavod puts BI study, coding practice, job tracking and interview practice in one window. Everything runs locally: your records stay in Application Support, your keys stay in Keychain, and the code you write runs on your Mac instead of a grading service.

## Features

- **Learn.** 10 tracks and 30 lessons with worked examples and sources.
- **Practice.** 81 exercises across SQL, Python, quizzes and written answers. SQL and Python run in isolated workers.
- **Real sample data.** The Pagila database is bundled, with a schema explorer.
- **Jobs.** Track roles by stage, add one by URL, search with Tavily, or follow a company's Greenhouse or Lever feed.
- **Interviews and portfolio.** Timed practice, saved sessions, and projects with evidence files.
- **Coach.** Chat with Anthropic or Groq models that know your screen, draft and selection. Its four tools can only read.

| Learn | Coach |
|---|---|
| ![Learning paths in Taavod](docs/screenshots/learn.webp) | ![The Coach explaining an exercise](docs/screenshots/coach.webp) |

## Install

Requires an Apple silicon Mac with macOS 26 or later.

Download the DMG from the [latest release](https://github.com/Hezi777/taavod/releases/latest). It is ad hoc signed and not notarized, so macOS may ask you to allow it in **Privacy & Security** the first time.

The Coach needs an Anthropic or Groq key, added in Coach Settings. Everything else works without one.

## Build from source

You also need Xcode with the macOS 26 SDK and [XcodeGen](https://github.com/yonaskolb/XcodeGen).

```bash
git clone https://github.com/Hezi777/taavod.git
cd taavod/native
./scripts/build.sh
open build/Build/Products/Release/Taavod.app
```

Run the tests with `./scripts/test.sh`. The SQL and Python runtimes download once, on first use, and every file is checked against a SHA-256 manifest.

## How it works

![Taavod architecture: the SwiftUI app talks to the Coach, which calls Anthropic or Groq and reads keys from Keychain, while exercises run in a WebKit worker with PGlite and Pyodide](docs/taavod-architecture.svg)

SwiftUI owns every screen. Exercises run in a WebKit worker served only by a loopback server, with [PGlite](https://pglite.dev) for Postgres and [Pyodide](https://pyodide.org) for Python.

The network is used for three things: Coach messages, the optional job search, and that one-time runtime download. The Coach sends your current screen context and draft to the provider you chose, and Coach Settings says so.

## Tech stack

| Layer | Technology |
|---|---|
| App | Swift 6, SwiftUI, AppKit |
| Storage | SwiftData, with keys in Keychain |
| Exercises | WebKit workers, PGlite (Postgres in WebAssembly), Pyodide |
| Coach | Anthropic or Groq, streamed. Optional Tavily search |
| Build | XcodeGen, `xcodebuild` |
| Testing | Swift Testing |

## Project structure

```
native/Taavod/       app source: Core, Coach, Learning, UI, Resources
native/TaavodTests/  tests
native/scripts/      build, test, package
docs/                setup, design notes, UX audit, notices
agent_docs/          architecture and verification
```

## Status

Version 1.1.0 is released. Written and external-tool exercises are self-reviewed, not auto-graded. The release checks ran without API keys, so live Coach and job-search requests aren't covered by them. The original React version is kept at the `legacy-react` tag.

## License

No license file is included, so all rights are reserved. Bundled components are listed in [third-party notices](docs/THIRD_PARTY_NOTICES.md).
