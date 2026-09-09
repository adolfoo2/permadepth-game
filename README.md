# Permadepth

Permadepth is an independent 2D roguelike game currently in active development.

The project is being developed in Godot 4 for desktop and Android, with a focus on turn-based exploration, procedural progression, tactical combat, spell systems, and cooperative multiplayer.

Development started in 2025 and is ongoing.

## Project Status

Permadepth is an active private-source game project. This public repository exists to share development progress, the technical stack, selected screenshots, videos, and high-level project information for portfolio and recruiting purposes.

The source code and production assets are not public while the game is under development.

## Development Role

This is an independent project developed by Adolfo Herrera Figueroa.

Responsibilities include:

- Game systems programming.
- Godot 4 and GDScript development.
- Multiplayer networking architecture.
- Android build/export workflow.
- Firebase integration.
- UI implementation.
- Automated testing and regression validation.
- Debugging and stabilization across desktop and mobile.

## Technical Stack

- Engine: Godot 4.
- Language: GDScript.
- Platforms: Desktop and Android.
- Multiplayer: WebRTC P2P data channels.
- Signaling and cloud services: Firebase Auth, Firestore, Firebase Storage.
- Connectivity: STUN/TURN ICE configuration.
- Testing: GdUnit and command-line Godot test runs.
- Version control: Git with private source repository.

## Current Focus

- Stabilizing cooperative multiplayer over the internet.
- Improving reconnection and disconnected-player behavior.
- Refining turn-based state synchronization.
- Expanding gameplay systems while preserving deterministic host-authoritative validation.
- Preparing private builds for testing.

## Screenshots

Selected in-development screenshots are included to show the current state of the project.

| Cooperative gameplay | Android gameplay |
| --- | --- |
| ![Cooperative gameplay on desktop](media/screenshots/gameplay-coop-desktop.png) | ![Cooperative gameplay on Android](media/screenshots/gameplay-coop-mobile.png) |

| Multiplayer lobby browser | Party exploration |
| --- | --- |
| ![Multiplayer lobby browser](media/screenshots/multiplayer-lobby-browser.png) | ![Party exploration close-up](media/screenshots/party-gameplay-closeup.png) |

| Forest exploration | Dungeon encounter |
| --- | --- |
| ![Forest exploration on Android](media/screenshots/forest-exploration-mobile.png) | ![Dungeon encounter on Android](media/screenshots/dungeon-encounter-mobile.png) |

| Multiplayer waiting state |
| --- |
| ![Multiplayer waiting state on Android](media/screenshots/coop-waiting-state-mobile.png) |

Additional screenshots and videos will be added under `media/` as the project evolves.

## Source Code

The source code is private because Permadepth is an unreleased game in active development. This repository intentionally does not include game source files, proprietary assets, APK builds, or internal configuration.

For recruiting or professional review, I can discuss the technical architecture, development process, and engineering decisions behind the project.
