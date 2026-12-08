<a id="readme-top"></a>

<h1 align="center">
  <img width="140" height="140" alt="Taavod Shih Tzu icon" src="native/Taavod/Resources/Mascot/ShihTzu-Icon.png" />
  <br />
  <b>Taavod</b>
</h1>

<p align="center">
  A native Mac workspace for learning BI, practicing SQL and Python, and preparing for your next role: lessons, exercises that run on your Mac, job tracking, and a Coach that sees what you are working on.
</p>

<p align="center">
  <img alt="SwiftUI" src="https://img.shields.io/badge/SwiftUI-F05138?style=for-the-badge&logo=swift&logoColor=white" />
  <img alt="Swift 6" src="https://img.shields.io/badge/Swift-6-F05138?style=for-the-badge&logo=swift&logoColor=white" />
  <img alt="macOS 26+" src="https://img.shields.io/badge/macOS-26%2B-000000?style=for-the-badge&logo=apple&logoColor=white" />
  <img alt="Apple silicon" src="https://img.shields.io/badge/Apple_silicon-arm64-555555?style=for-the-badge&logo=apple&logoColor=white" />
  <img alt="Anthropic and Groq" src="https://img.shields.io/badge/Coach-Anthropic_or_Groq-D97757?style=for-the-badge&logo=anthropic&logoColor=white" />
</p>

<p align="center">
  <a href="#about">About</a> &nbsp;|&nbsp;
  <a href="#architecture">Architecture</a> &nbsp;|&nbsp;
  <a href="#features">Features</a> &nbsp;|&nbsp;
  <a href="#tech-stack">Tech Stack</a> &nbsp;|&nbsp;
  <a href="#getting-started">Getting Started</a> &nbsp;|&nbsp;
  <a href="#project-structure">Project Structure</a> &nbsp;|&nbsp;
  <a href="#status">Status</a> &nbsp;|&nbsp;
  <a href="docs/DESIGN.md">Design notes</a>
</p>

---

## About

Taavod brings BI study, coding practice, portfolio evidence, job search, interview practice and a contextual Coach into one macOS app. The lessons and practice fixtures are generic. Your workspace records stay in your local Application Support folder, and provider keys stay in macOS Keychain.

The rule behind the design is **local first, and say what leaves the Mac.** SwiftUI owns every screen. SQL and Python exercises run in a separate WebKit worker that is only served by a loopback asset server, so learner code never goes to a grading service. The app needs no Node.js, Docker or web backend to run. The network is used only by the Coach (when you send a message or load the model list), the optional job search (Tavily and public company feeds), and the one-time download of the SQL and Python runtimes. The Coach sends the current screen context and your draft to the provider you chose, and Coach Settings says so.

The original React version is kept at the `legacy-react` tag (`9a11bdb`). The `main` branch is the native app.

---

## Architecture

![Taavod architecture: the SwiftUI app on your Mac talks to the Coach, which calls Anthropic or Groq and reads keys from Keychain; records live in Application Support; exercises run in a WebKit worker with PGlite, Pyodide, the Pagila sample and a local asset server; runtime packs download once from jsDelivr](docs/taavod-architecture.svg)

The diagram's source is [docs/taavod-architecture.excalidraw](docs/taavod-architecture.excalidraw): open it at [excalidraw.com](https://excalidraw.com) to edit it, then export it again as `docs/taavod-architecture.svg` (with "Embed scene" off). More on the privacy boundaries is in [agent_docs/architecture.md](agent_docs/architecture.md).

---

## Features

| Area | What it does |
|---|---|
| Learn | 10 tracks and 30 lessons with worked examples and sources |
| Practice | 81 exercises: 19 SQL, 6 Python, 24 quiz, 30 written and 2 external-tool. SQL and Python run in isolated WebKit workers |
| Sample data | Bundled Pagila database (DVD rental data, 1,000 films) for SQL exploration, with a schema explorer. Your drafts and results are stored separately |
| Jobs | Track roles by stage, add one by URL, search with Tavily, or pull a company's Greenhouse or Lever feed |
| Portfolio and interviews | Projects with evidence files, saved interview sessions and timed practice |
| Coach | Chat that knows your screen, draft and selection. It can search your workspace, read a record, look up the curriculum and read the Pagila schema. Choose Anthropic or Groq |
| Privacy | Local SwiftData workspace, JSON export from Settings, keys in Keychain and left out of exports |

Written and external-tool exercises are self-reviewed. Taavod does not present them as automatically graded.

---

## Tech Stack

| Layer | Technology |
|---|---|
| App and interface | Swift 6, SwiftUI, AppKit, macOS 26 SDK |
| Local workspace | SwiftData (SQLite), records stored as JSON payloads |
| Exercise runtime | WebKit workers, PGlite 0.5.10 (Postgres in WebAssembly), Pyodide 314.0.7 |
| Runtime integrity | Versioned manifest with SHA-256 checks on every downloaded file |
| Coach | Anthropic Messages API or Groq chat API, streamed; optional Tavily search |
| Credentials | macOS Keychain |
| Project and build | XcodeGen, `xcodebuild`, shell scripts in `native/scripts/` |
| Tests | Swift Testing |

---

## Getting Started

Requirements: Apple silicon Mac, macOS 26 or later, Xcode with the macOS 26 SDK, and XcodeGen.

```sh
cd native
./scripts/build.sh
open build/Build/Products/Release/Taavod.app
```

The script generates the Xcode project and builds for arm64. Taavod downloads the pinned SQL or Python runtime pack the first time you need it and checks every file against the bundled manifest. Exercises (and the test runtime preparation) need an internet connection for that first download. No AI key is needed to build the app or run the tests.

Run the tests from `native/`:

```sh
./scripts/test.sh
```

Or install the current build: [Taavod-1.1.0-arm64.dmg](https://github.com/Hezi777/taavod/releases/download/v1.1.0/Taavod-1.1.0-arm64.dmg). It is ad hoc signed and not notarized, so macOS may ask you to allow it in Privacy & Security before it opens. SHA-256: `1973ca434a8a1e04f24b51697d61561ede3741dd09858a6a3bf56dc968c5730c`.

To use the Coach, add an Anthropic or Groq API key in Coach Settings. Add a Tavily key there too if you want web job search. Keys go to Keychain.

More: [setup and packaging](docs/SETUP.md), [verification](agent_docs/verification.md), [UX audit](docs/UX-AUDIT.md), [third-party notices](docs/THIRD_PARTY_NOTICES.md).

---

## Project Structure

```
native/
  Taavod/
    Core/        app state, SwiftData store, runtime packs, asset server, exercise runner
    Coach/       provider calls, tools, context, chat and settings views
    Learning/    lessons, editor, schema explorer, WebKit host
    UI/          app shell, Today, job discovery, design system
    Mascot/      Shih Tzu mascot and cursor-scrub video
    Resources/   curriculum.json, Pagila data, runtime-manifest.json, WebKit engine files
  TaavodTests/   Swift Testing suites
  scripts/       build, test, package
  project.yml    XcodeGen project definition
docs/            setup, design notes, UX audit, architecture diagram, license notices
agent_docs/      architecture and verification notes
```

---

## Status

Version 1.1.0 is released. The `main` branch is the native app only.

| Part | State |
|---|---|
| Learn, Practice, Jobs, Portfolio, Interviews, search, Settings | Built |
| SQL and Python exercises in WebKit, Pagila sample, schema explorer | Built |
| Coach with four read-only tools, Anthropic and Groq streaming, Keychain keys | Built |
| Tests | 25 tests in `native/TaavodTests/` (13 Coach, 4 cursor scrub, 3 learning, 3 runtime, 2 workspace), counted from the source. The v1.1.0 release notes say all passed |
| Live Anthropic, Groq and Tavily requests | Not covered by the release checks, which ran without keys |
| Screen-by-screen manual checks | Partly done; the rest is listed in the [UX audit](docs/UX-AUDIT.md) |
| Notarized installer | Not done: the DMG is ad hoc signed |
| Intel Macs, older macOS | Not supported (arm64, macOS 26+) |

No license file is included, so all rights are reserved. Third-party notices are in [docs/THIRD_PARTY_NOTICES.md](docs/THIRD_PARTY_NOTICES.md).

<p align="right">(<a href="#readme-top">back to top</a>)</p>
