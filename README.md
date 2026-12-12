# Remote worker clock-in on Flutter

Clocks a remote worker in with a live face check. Built for Flutter in Dart.

The worker captures from their laptop; liveness plus a match decides whether the punch counts.

The face matching runs through the FaceOnLive SDK, so photos never leave your device or server.

## Running it

1. Run `flutter pub get`.
2. Check the path to the plugin in `pubspec.yaml`.
3. Run `flutter run` on a phone. The camera doesn't work in the simulator.

## Files

- `lib/main.dart`
- `pubspec.yaml`

## Notes

The gallery lives on the device, so enrolled faces are gone after an uninstall.

## See also

A fuller orchestrated version (doc scan, match, liveness) is at https://github.com/faceonlive/idv-agent.

Small PRs welcome. Nothing here is set in stone.
