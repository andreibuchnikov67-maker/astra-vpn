# ASTRA VPN

Android-first community-powered VPN project.

## Current stage

This repository is being initialized. The first milestone is an installable Android app shell and a reproducible GitHub Actions build.

**Important:** the initial app does not yet provide a working VPN tunnel or real advertisements. A verified, authorized WireGuard endpoint and an ad-network SDK/account are required before those features can be enabled.

## Planned architecture

- Android app: Kotlin + Jetpack Compose
- VPN tunnel: WireGuard
- CI: GitHub Actions
- Node catalogue and moderation: Supabase
- API, DNS and edge services: Cloudflare
- Ads: bottom banner; interstitial shown only after a user-initiated connection attempt, subject to ad-network policy and consent

## Safety principles

- Community-submitted nodes are not trusted automatically.
- Nodes must be reviewed and health-checked before being offered.
- Never promise anonymity or a no-logs policy without enforceable controls.
- Ads must remain inside the app UI and must not inspect or modify VPN traffic.

## Build

The Android debug APK is built by the workflow in `.github/workflows/android.yml`.
