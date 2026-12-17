# Pocket Konata (native iOS SwiftUI)

Native SwiftUI starter project. Includes:
- User-provided Konata images, burger, cola, shower image, and voice clip.
- Care stats, feeding inventory, coins, shower, sleep, mini-game reward stubs.
- Local daily reminders for feeding (13:00), bathing (18:00), and sleep (21:30).
- App icon generated from the supplied Konata artwork.
- GitHub Actions workflow builds an **unsigned** IPA artifact.

## Build
Install XcodeGen, then:
```bash
xcodegen generate
xcodebuild -project PocketKonata.xcodeproj -scheme PocketKonata -configuration Release -sdk iphoneos -derivedDataPath build CODE_SIGNING_ALLOWED=NO
```
Unsigned IPA is not directly installable on iPhone. Sign it with a valid Apple development/distribution certificate and provisioning profile (or an authorized sideloading workflow).

Notifications are scheduled after the user grants notification permission. The app currently uses fixed local reminder times, not real-time hunger simulation while closed.
