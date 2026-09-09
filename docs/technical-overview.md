# Technical Overview

Permadepth is built in Godot 4 using GDScript.

The project combines traditional game-development work with backend, networking, mobile, and testing concerns. The engineering focus is to keep gameplay state consistent between players while supporting desktop and Android clients.

## Architecture Highlights

- Host-authoritative cooperative multiplayer.
- Player actions represented as validated gameplay intents.
- Snapshot-based synchronization and resync support.
- WebRTC P2P data-channel communication for real internet play.
- Firebase-backed identity, session discovery, and signaling flows.
- Android APK export and device testing.
- Automated tests for serialization, UI contracts, map transitions, input behavior, and multiplayer edge cases.

## Why The Code Is Private

The full game source, assets, and internal configuration are kept private while the project is in active development. Public documentation is limited to project status, technical stack, screenshots, videos, and high-level architecture.

## Technologies Used

- Godot 4.
- GDScript.
- WebRTC P2P.
- Firebase Auth.
- Firestore.
- Firebase Storage.
- STUN/TURN.
- Android export pipeline.
- GdUnit.
- Git.
