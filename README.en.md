# Eir — synchronized viewing and screen sharing

[简体中文](README.md) · [Online room](https://eir.norns.cc.cd) · [Releases](https://github.com/NornsInteractive/Eir/releases) · [Privacy](docs/PRIVACY-POLICY-EN.md) · [Chinese privacy](docs/PRIVACY-POLICY-ZH.md)

Flutter cross-platform synchronized media viewing, screen sharing, voice and on-screen chat. The initial scope is a two-person room with local compatible MP4 and video URLs, playlists, playback controls, host/admin roles, Chinese and English and independent themes. Peer-to-peer WebRTC media transport with signaling: no account or ads are described in the first-version scope. 60 FPS and low latency are design goals, not universal guarantees.

## Quick use

The repository's verified [v1.0.40 release](https://github.com/NornsInteractive/Eir/releases/tag/v1.0.40) includes Windows x64 ZIP, a Store MSIX and APK. Use the matching authorized installer (an unsigned Store submission package may not be installable). Web users can open the online room; Android distribution is listed in the Chinese README. Only share content you own or have permission to transmit; never bypass DRM.

1. Use a reachable signaling address in Settings on both endpoints. Start a room, privately share the invitation and allow only the intended peer. `127.0.0.1` is local-only; remote use requires a reachable signaling service and WSS.
2. Test with a short compatible MP4 (H.264/AAC recommended) or an authorized HTTPS media URL; have the host play, pause and seek and verify that the peer follows.
3. For screen sharing or voice, grant normal OS/browser permission voluntarily, verify the intended content and stop capture when finished.

If connection fails, verify signaling, HTTPS/WSS, firewall/network, browser permissions, CORS/autoplay and codec support. Local-media bridging relies on Service Worker; HTTP is restricted to loopback. First version has no automatic transcoding, multi-peer swarm or TURN relay, so strict NAT may block direct links. Signaling does not store video; verified DataChannel transfers files on demand.

## Source development

Flutter 3.44.2 recommended; liquid_glass_widgets requires at least 3.41. In separate terminals:

```bash
flutter pub get
flutter build web
dart run server/signaling_server.dart 8080 :: build/web
flutter run -d linux
```

Linux requires GTK, libmpv, libsecret, Secret Service and PulseAudio. Repair desktop secret-service configuration rather than falling back to plaintext device keys; independent GRADLE_USER_HOME isolates Android Gradle overrides. [Cloudflare guide](cloudflare/README.md) describes separately authorized deployment; do not test on live rooms.

```bash
flutter analyze
flutter test
flutter test integration_test/room_session_url_test.dart -d linux
flutter test integration_test/room_session_local_media_test.dart -d linux
```

Use a real desktop or suitable Xvfb environment. `test/media/browser_probe.js` is for test entry only; product entry is `lib/main.dart`. [Platform results](docs/MVP-EXECUTION.md) historically record Linux/Android/Web runtime tests, Windows compilation but pending desktop run, macOS postponed and iOS lacking build environment; later artifacts alone do not establish all-platform runtime verification. Local delivery records are not necessarily committed. [Document index](docs/README.md) · [Store listing](docs/APP-STORE-LISTING.md). No fresh production or device test was performed for this README.
