# CloudTAK Native

> [!WARNING]
> **This repository is deprecated.** It has been replaced by the Tauri Desktop
> beta, which is built and released from the main
> [CloudTAK](https://github.com/dfpc-coe/CloudTAK) repository. Desktop
> installers are published with each
> [CloudTAK release](https://github.com/dfpc-coe/CloudTAK/releases).
> No further updates will be made here.

Native wrappers around the CloudTAK web app:

| Target  | Tech       | Entry point           |
|---------|------------|-----------------------|
| Desktop | Electron   | `index.js`            |
| Android | Capacitor  | `android/`            |
| iOS     | Capacitor  | `ios/`                |

All three targets share the **`setup-ui/`** Vue 3 app for first-run server
selection. After the user picks (or types) a CloudTAK server URL the
wrapper navigates to the remote PWA.

## Setup

```bash
npm install
```

## Desktop (Electron)

```bash
npm start              # development
npm run build          # produce installers under dist/
```

## Android

```bash
npm run cap:android    # open the project in Android Studio
npm run cap:run:android
```

## iOS

iOS builds require a macOS host with Xcode and CocoaPods installed.

```bash
npm run cap:ios        # builds setup-ui, runs `cap sync`, opens Xcode
npm run cap:run:ios    # build and launch on a simulator / device
```

The iOS project lives in `ios/App` and is opened as `App.xcworkspace`.

### Background location & status-bar indicator

CloudTAK needs the user's position even while backgrounded so the team
sees an accurate self-marker. The iOS wrapper enables this in two
places:

1. **`ios/App/App/Info.plist`** declares `UIBackgroundModes = location`
   together with `NSLocationWhenInUseUsageDescription`,
   `NSLocationAlwaysAndWhenInUseUsageDescription` and
   `NSLocationAlwaysUsageDescription`.
2. **`ios/App/App/AppDelegate.swift`** owns a long-lived
   `CLLocationManager` that requests *Always* authorization, sets
   `allowsBackgroundLocationUpdates = true` and
   `showsBackgroundLocationIndicator = true`, and calls
   `startUpdatingLocation()`. This is what causes iOS to show the blue
   "in use" pill in the status bar / Dynamic Island whenever CloudTAK
   is using location — including while backgrounded.

Web-side code (CloudTAK's `navigator.geolocation.watchPosition` calls)
continues to be served by the `@capacitor/geolocation` plugin; the
delegate just keeps the background session alive and visible.

## Resetting the saved server URL

* **Electron:** delete `config.json` in the app's user data directory
  (`~/.config/CloudTAK/config.json` on Linux,
  `%APPDATA%\CloudTAK\config.json` on Windows,
  `~/Library/Application Support/CloudTAK/config.json` on macOS), or use
  `File → Change Server URL` from the menu.
* **Capacitor (Android / iOS):** uninstall the app, or clear its
  storage, to forget the saved `serverUrl` Preference.
