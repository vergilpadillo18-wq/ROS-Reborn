# ROS Reborn: Architecture (Phase 1)

## Goal
Android battle royale, third-person, 16 players first, 100 later.

## Components
- Client: Unity (C#), touch controls
- Netcode: Netcode for GameObjects or Mirror (decided in Phase 2)
- Game server: headless Unity Linux build, one match per instance
- Backend: login, lobbies, matchmaking
- Source control: GitHub

## Workflow (mobile-only)
- Phone: write code and docs (github.dev), test APKs
- Cloud: Unity Editor (remote desktop), APK builds, game servers

## Folders
docs/, Assets/, Server/, Backend/, .github/workflows/
