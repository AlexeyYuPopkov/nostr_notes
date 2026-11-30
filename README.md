# Private Notes (Nostr) — Monorepo

Two Flutter apps built on the [Nostr](https://nostr.com) protocol, sharing a protocol library and common code:

- **Private Notes** (`packages/notes`) — end-to-end encrypted notes. Notes are encrypted on-device with NIP-44, signed with secp256k1, and stored on user-selected relays. No server, no accounts — only a keypair. **Platforms:** iOS · Android · macOS · Web.
- **Mosty** (`packages/chat`) — 1-1 encrypted chat with audio/video calls. Messages are NIP-44 encrypted Nostr events; calls are WebRTC (our signaling, STUN and TURN servers). **Platforms:** iOS · Android. Status: demo, distributed to testers through TestFlight and Google Play internal testing.

---

## Packages

| Package | Description |
|---------|-------------|
| [`packages/notes`](packages/notes/) | Private Notes app |
| [`packages/chat`](packages/chat/) | Mosty chat app: chats, profile, relays, calls; Firebase Remote Config for server addresses |
| [`packages/webrtc_call`](packages/webrtc_call/) | 1-1 WebRTC calls behind a replaceable signaling channel; no Nostr, DI or routing. `example/` calls between two devices without the chat |
| [`packages/common`](packages/common/) | Shared UI components, theme, database (drift), repositories and use cases |
| [`packages/nostr`](packages/nostr/) | Pure Nostr protocol library — client, relay, event models, NIPs |
| [`packages/app_test_kit`](packages/app_test_kit/) | Test-only helpers and BDD steps shared by both apps |
| [`packages/notes_test_kit`](packages/notes_test_kit/) | Test-only helpers and BDD steps for notes |

## Native crypto module

`cpp/ffi/` contains a native secp256k1 crypto module (CMake). Built as an `.xcframework` for iOS/macOS and `.so` for Android. Consumed via `CryptoService`.

---

## Requirements

- **Flutter:** the version pinned in [`.fvmrc`](.fvmrc), managed via [FVM](https://fvm.app) — use `fvm flutter`. CI reads the same file.
- **Melos:** workspace dependency management and scripts
- **Ruby / Bundler:** fastlane (store builds) and relay management (`make relay_up`)

---

## Quick start

```bash
# Install workspace dependencies
make bootstrap       # runs: melos bootstrap

# Run all tests with coverage
make test

# Regenerate l10n after editing .arb files
make l10n

# Run build_runner in every package (JSON, Riverpod, auto_route, BDD tests)
make codegen

# Build release APK (notes)
make build_apk
```

A pre-commit hook runs the formatter, the analyzer and all tests.

### Running the chat

```bash
cd packages/chat
fvm flutter run                                                    # calls over STUN only
fvm flutter run --dart-define-from-file=../../config/turn.dev.json # with TURN
```

`config/turn.dev.json` is git-ignored; create it from `config/turn.dev.example.json` (see [`config/README.md`](config/README.md)). In VS Code use the **Chat (debug)** / **Chat (debug, TURN)** configurations. Server addresses and call flags come from Firebase Remote Config, with built-in defaults ([`doc/firebase-plan.md`](doc/firebase-plan.md)).

### Native FFI (secp256k1)

```bash
make ffi-ios      # builds crypto_module.xcframework for iOS
make ffi-macos    # builds crypto_module.xcframework for macOS
```

### Local relay (for integration tests)

```bash
make relay_up     # starts relay in Docker via Fastlane
make relay_down
make relay_clean
```

---

## Store builds (GitHub Actions)

All deploy workflows are started by hand (Actions → workflow → **Run workflow**); a push never ships a build. Tests are not run in CI — the pre-commit hook covers them.

| Workflow | App | Target |
|---|---|---|
| `Chat Android internal testing` | Mosty | Google Play, internal testing track |
| `Chat iOS TestFlight` | Mosty | TestFlight |
| `Android CI/CD` | Private Notes | Google Play |
| `iOS TestFlight Deploy` | Private Notes | TestFlight |
| `macOS TestFlight Deploy` | Private Notes | TestFlight (macOS) |
| `Deploy Flutter Web to GH Pages Repo` | Private Notes | GitHub Pages (web) |

Builds use fastlane (`packages/*/ios`, `packages/*/android`); build numbers come from the store. Chat setup, signing and secrets: [`doc/ci-cd-plan.md`](doc/ci-cd-plan.md).

---

## Documentation

| Document | About |
|---|---|
| [`doc/webrtc-plan.md`](doc/webrtc-plan.md) | Calls: stages and status |
| [`doc/webrtc-backend.md`](doc/webrtc-backend.md) | Signaling, STUN/TURN and relay servers |
| [`doc/webrtc-assumptions.md`](doc/webrtc-assumptions.md) | Accepted shortcuts and risks (calls, Firebase, CI) |
| [`doc/firebase-plan.md`](doc/firebase-plan.md) | Firebase and Remote Config in the chat |
| [`doc/ci-cd-plan.md`](doc/ci-cd-plan.md) | Chat store builds |
| [`CLAUDE.md`](CLAUDE.md) | Architecture and conventions (also read by AI agents) |

---

## Repository layout

```
packages/
  notes/            ← Private Notes app
  chat/             ← Mosty chat app
  webrtc_call/      ← Calls package (+ example/)
  common/           ← Shared package (no app entry point)
  nostr/            ← Protocol library (no UI)
  app_test_kit/     ← Test helpers for both apps
  notes_test_kit/   ← Test helpers for notes
cpp/
  ffi/              ← secp256k1 native module (CMake)
  secp256k1/        ← secp256k1 C library source
config/             ← Local build config (git-ignored secrets + examples)
doc/                ← Plans, backend notes, assumptions journal
Makefile            ← All common commands
melos.yaml          ← Workspace config
```
