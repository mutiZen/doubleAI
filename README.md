<h1 align="center">doubleAI</h1>

<p align="center">
  <img src="logo.png" alt="doubleAI logo" width="180" />
</p>

<p align="center">
  <strong>An enhanced open-source desktop client for GeForce NOW with advanced cloud features.</strong>
</p>

<p align="center">
  Browse the catalog, tune your stream, manage cloud sessions, and launch games from a feature-rich community-built app.
</p>

<p align="center">
  <a href="https://github.com/mutiZen/doubleAI/releases">
    <img src="https://img.shields.io/github/v/tag/mutiZen/doubleAI?style=for-the-badge&label=Download&color=brightgreen" alt="Download">
  </a>
  <a href="LICENSE">
    <img src="https://img.shields.io/github/license/mutiZen/doubleAI?style=flat-square" alt="License">
  </a>
</p>

> [!WARNING]
> doubleAI is under active development. Expect occasional bugs, rough edges, and platform-specific issues while the client matures.

> [!IMPORTANT]
> doubleAI is an independent community project and is not affiliated with, endorsed by, or sponsored by NVIDIA. NVIDIA and GeForce NOW are trademarks of NVIDIA Corporation. You must use your own GeForce NOW account.
> This project is forked from [AINOW-GIT](https://github.com/goldodemon/AINOW-GIT), which is based on [OpenNOW](https://github.com/OpenCloudGaming/OpenNOW).

## Overview

doubleAI is an enhanced Electron app for playing GeForce NOW with additional cloud gaming features. The active implementation lives in [`opennow-stable/`](opennow-stable) and uses Electron, React, and TypeScript across the main, preload, and renderer processes.

The project builds on the OpenNOW foundation and adds advanced cloud features for a better gaming experience.

## Highlights

- Open-source desktop client for Windows, macOS, and Linux
- Catalog and public game browsing with search and library-aware session handling
- Stream controls for codec, resolution, FPS, aspect ratio, region, and quality preferences
- In-stream diagnostics overlay with latency, packet loss, decode, and render stats
- Built-in screenshots, recording, microphone controls, and controller-friendly navigation
- Local settings storage and zero-telemetry project direction

### New Cloud Features (doubleAI)

- **Stream Quality Presets** - One-click presets for Low Bandwidth, Balanced, High Quality, and Ultra modes
- **Auto-Reconnect** - Automatically reconnect to sessions after connection drops with configurable retry behavior
- **Bandwidth Monitor** - Real-time bandwidth usage tracking with configurable limits and alerts
- **Network Diagnostics** - Built-in network health checks including jitter, packet loss, and route analysis
- **Session History** - Track and browse your past gaming sessions with playtime analytics
- **Data Usage Tracking** - Monitor cumulative data consumption per session and over time

## Quick Start

### Download

Grab the latest build from [GitHub Releases](https://github.com/mutiZen/doubleAI/releases).

Current packaging targets:

| Platform | Formats |
| --- | --- |
| Windows x64 | NSIS installer, portable executable, auto-update metadata |
| Windows ARM64 | NSIS installer, portable executable |
| macOS | `dmg`, `zip` |
| Linux x64 | `AppImage`, `deb` |
| Linux ARM64 | `AppImage`, `deb` |

### Develop Locally

From the repository root:

```bash
cd opennow-stable
npm install
cd ..
npm run dev
```

Useful root scripts:

```bash
npm run dev
npm run build
npm run typecheck
npm run dist
```

For a fuller setup guide, see [docs/development.md](docs/development.md).

## Repository Layout

```text
.
├── opennow-stable/   Electron app workspace
├── docs/             Local project documentation
├── .github/          Workflows, templates, contributing docs
├── logo.png          Project logo
└── img.png           App preview image
```

## Documentation

- [Development Guide](docs/development.md)
- [Contributing Guide](.github/CONTRIBUTING.md)

## Architecture At A Glance

doubleAI is split into three Electron layers:

| Layer | Tech | Responsibility |
| --- | --- | --- |
| Main | Electron + Node.js | OAuth, CloudMatch/session orchestration, signaling, caching, local file handling, cloud features |
| Preload | Electron `contextBridge` | Safe IPC bridge between the app shell and UI |
| Renderer | React + TypeScript | Login flow, browsing, settings, WebRTC playback, diagnostics, controls, cloud dashboard |

The code lives under [`opennow-stable/src/`](opennow-stable/src), with shared TypeScript types and IPC contracts in [`opennow-stable/src/shared/`](opennow-stable/src/shared).

## Contributing

Contributions are welcome. If you want to help:

1. Read the [contributing guide](.github/CONTRIBUTING.md).
2. Run `npm run typecheck` and `npm run build` before opening a PR.
3. Keep changes focused and explain user-facing impact clearly.

## FAQ

### Is this the official GeForce NOW client?

No. doubleAI is a third-party, community-maintained client.

### Does doubleAI collect telemetry?

The current project direction is zero telemetry. Settings and media stay on the local machine, and authentication is performed against NVIDIA services.

## License

doubleAI is licensed under the [MIT License](LICENSE).
