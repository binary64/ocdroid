# ocdroid — Hermes Android client (twin of ocdesktop)

Android sibling of **ocdesktop**. Same play: fork the official Telegram client,
rip out MTProto, feed it Hermes data over the WS bridge. Desktop intercepts at
the C++ `WsGateway`; Android intercepts at the Java `ConnectionsManager` (the
JNI bridge to the native `tgnet` MTProto core).

## Goal
**Two packages every iteration**: ocdesktop → AppImage (Linux), ocdroid → APK
(Android). Kept in lock-step — same protocol version, same feature set, released
together.

## Repos & branch discipline (HARD RULES)
- Fork: `binary64/ocdroid` (origin) ← parent `DrKLO/Telegram` (upstream).
- **upstream = PULL-ONLY.** Push URL set to `DISABLED_PULL_ONLY`. All work →
  `origin`. (Mirrors ocdesktop's tdesktop rule.)
- `gh` fork trap: pin `--repo binary64/ocdroid` on all gh commands.
- Upstream default branch: `master` (Android uses master, unlike tdesktop's dev).
- Feature branch: `feat/hermes-gateway` (mirror desktop's branch name).

## The shared contract
`../ocdesktop/docs/HERMES_WS_PROTOCOL.md` is the single source of truth for BOTH
clients. The WS bridge (`~/.hermes/.../hermes_ws_bridge.py`, service
`ocdesktop-ws`) is **client-agnostic** — already serving the desktop on
`ws://100.99.160.15:8770/ocdesktop`, Tailscale-only, bearer-token auth. No bridge
changes needed for Android; the phone just needs to be on the tailnet.

Protocol v1 ops: auth, sessions.list, history, message.send, typing, peer.full.
Updates: typing / stream.start / stream.delta / message.new.

## Architecture mapping (desktop → android)
| Concern        | ocdesktop (C++/Qt)        | ocdroid (Java/JNI)                    |
|----------------|---------------------------|--------------------------------------|
| Hook point     | WsGateway : GatewayIface  | shim at tgnet/ConnectionsManager     |
| WS transport   | hand-rolled RFC6455/QTcp  | OkHttp WebSocket (already a dep)      |
| Data store     | reads SessionDB via bridge| same bridge, same JSON               |
| Session→peer   | PeerId = hash(session_id) | identical mapping                    |
| Streaming      | edit-message path         | MessagesController.updateMessageText |

Key file: `TMessagesProj/src/main/java/org/telegram/tgnet/ConnectionsManager.java`

## Build toolchain (verified present)
- Android SDK: `/mnt/arthur/Android/Sdk` (platform-34, build-tools 34.0.0)
- NDK: `26.1.10909125` (r26b)  ·  CMake: `3.22.1`
- JDK 17  ·  Gradle wrapper in repo
- Build disk `/` : ~845 GB free
- Reference Gradle project for env/SDK setup: `../tv-portal-android`

## Build commands
- Debug APK: `./gradlew :TMessagesProj_AppStandalone:assembleStandaloneDebug`
  (Standalone flavour = no Play Services / Huawei baggage — closest to a
  side-loadable Arthur build.)
- Output: `TMessagesProj_AppStandalone/build/outputs/apk/...`
- First build pulls all native deps via NDK — expect long initial compile.

## Status
- [x] Fork created, cloned, remotes wired (pull-only guard on upstream)
- [x] Toolchain installed & verified (NDK r26b, CMake 3.22.1)
- [x] Hook point located (ConnectionsManager.java)
- [x] `feat/hermes-gateway` branch + baseline build GREEN — untouched upstream
      Standalone APK compiles clean. Task: `:TMessagesProj_AppStandalone:assembleAfatStandalone`
      (afat = all-ABI fat, standalone = no Play/Huawei services). First build
      44m (full native FFmpeg/BoringSSL/WebRTC/tgnet); incremental = minutes.
      Output: `TMessagesProj_AppStandalone/build/outputs/apk/afat/standalone/app.apk`
      (79MB, org.telegram.messenger.web v12.7.3, minSDK21, native all ABIs).
      Build auto-pulled NDK 27.2.12479018 (preferred over r26b) during configure.
- [ ] WS client (OkHttp — already a dep) + JSON protocol layer
- [ ] ConnectionsManager shim: serve sessions/history/send from bridge
- [ ] Streaming → MessagesController bubble edits
- [ ] Connect screen (URL + bearer token), Tailscale reachability
- [ ] First Arthur APK, side-load + smoke test on phone

## Build gotchas (learned)
- Task name is `assembleAfatStandalone`, NOT `assembleAfat_SDK23Release` (that
  guess failed config). Always `gradlew :module:tasks --all` before assuming.
- `local.properties` must set `sdk.dir=/mnt/arthur/Android/Sdk`.
- Build env: `ANDROID_HOME` + `ANDROID_SDK_ROOT` + `JAVA_HOME` (JDK17) exported.
- `-x lint` to skip the lint task; `--no-daemon` for clean bg runs.

## Twin-track release ritual (per iteration)
1. Land protocol/feature change in BOTH repos against the same protocol version.
2. ocdesktop → AppImage (Rocky8/glibc-2.28 portable repackage — see ocdesktop log).
3. ocdroid → Standalone APK.
4. Deliver both via Telegram large-file send (file:// staging, see skill
   `telegram-large-file-send`).
5. Bump protocol version only when wire contract changes; keep clients in sync.
