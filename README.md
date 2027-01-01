# UE4.27 headless Android feasibility test

This repository is a **public test** for one question only:

> Can a free public GitHub Actions runner build a minimal Unreal Engine 4.27 Android package without a local UE install?

## Status

- The repository is public so that GitHub Actions standard-runner usage is free
  (public reproduction: 4 vCPU / 16 GB RAM / 14 GB SSD).
- **Blocked at the first step:** the official Unreal Engine 4.27 container image
  (`ghcr.io/epicgames/unreal-engine:dev-4.27`) requires a GitHub account linked
  to an Epic Games account. The current `zhs141` account is not linked to Epic.
- No UE4 engine or game code is committed here.

## What must happen before a real build test

1. Link `zhs141` (or another test account) to Epic Games:
   <https://www.unrealengine.com/en-US/ue4-on-github>
2. Add a GitHub token that can read the UE GHCR package as a repository secret
   (never commit a token).
3. Re-run the probe; then attempt a minimal UE4.27 Blueprint-only Android build
   on the public standard runner.
4. If installation/build fails on 4 vCPU / 16 GB / 14 GB, the remaining options
   are a paid larger runner, a self-hosted runner, or a cloud workstation.

## Constraints and expectations

- Headless means no display/GPU rendering; it does **not** remove CPU, RAM, or
  disk requirements.
- UE4.27's official Linux guidance is 32 GB RAM / 8 GB VRAM recommended; building
  is recommended on 12–16 cores. A 4-core/16 GB free runner is below the
  comfortable range, and 14 GB free disk is likely the first hard blocker.
- No game assets, paid marketplace content, or credentials are in this repo.
