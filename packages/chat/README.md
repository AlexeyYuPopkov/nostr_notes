# packages/chat — Mosty

1-1 encrypted chat with audio/video calls, built on Nostr. iOS and Android; bundle id / application id `com.aleksei.yu.mosty`. Demo stage: distributed to testers through TestFlight and Google Play internal testing.

## Features

- Onboarding with a keypair and relay selection; our relay is suggested.
- Chats: kind 31014 direct messages with NIP-44 content, offline-first (local store + outbox).
- Contact search (kind 0), own profile editing.
- Calls over [`packages/webrtc_call`](../webrtc_call/): invite, decline and cancel travel as chat messages; the call itself goes through our signaling, STUN and TURN servers. A connected call survives network changes (signaling reconnect, ICE restart).
- Firebase Remote Config for server addresses and call flags, with built-in defaults.

## Architecture

| Aspect | notes | chat |
|--------|-------|------|
| DI | `di_storage` | `get_it` |
| Routing | `go_router` | `auto_route` + coordinators |
| State | `flutter_bloc` + `Vm` | Riverpod (screens), MVVM VMs (small widgets) |

```
lib/
  common/     ← DI, Remote Config, session, relays page
  unauth/     ← Onboarding
  auth/       ← home, chat, call, settings
  router/     ← auto_route setup and coordinators
  main.dart
```

Details and rules: the chat section of [`CLAUDE.md`](../../CLAUDE.md).

## Running

```bash
fvm flutter run                                                    # calls over STUN only
fvm flutter run --dart-define-from-file=../../config/turn.dev.json # with TURN
```

See [`config/README.md`](../../config/README.md) for the local overrides. iOS uses Swift Package Manager only (no CocoaPods).

## Builds

Store builds run from GitHub Actions (**Chat Android internal testing**, **Chat iOS TestFlight**) with fastlane in `android/fastlane` and `ios/fastlane`. Android release signing reads the git-ignored `android/key.properties`; without it, release builds use the debug key. Setup and secrets: [`doc/ci-cd-plan.md`](../../doc/ci-cd-plan.md).

## Docs

- Calls: [`doc/webrtc-plan.md`](../../doc/webrtc-plan.md), [`doc/webrtc-backend.md`](../../doc/webrtc-backend.md), [`doc/webrtc-assumptions.md`](../../doc/webrtc-assumptions.md)
- Firebase: [`doc/firebase-plan.md`](../../doc/firebase-plan.md), Remote Config template [`firebase/remote_config_template.json`](firebase/remote_config_template.json)

## Known issues

- `analysis_options.yaml` excludes `build/**`, so Swift packages checked out under `build/` don't reach the analyzer.
