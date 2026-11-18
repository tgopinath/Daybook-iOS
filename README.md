# Daybook for iPhone

A native SwiftUI shell (WKWebView, iOS 17+) around the live web app at https://daybook-livid-one.vercel.app, generated from the
[Kolam iOS shell template](https://github.com/tgopinath/kolam-design-system/tree/main/ios/shell-template).
Inside this app the page switches to Apple's Human Interface Guidelines look (Kolam iOS kit: large titles,
Liquid Glass tab bar, back + inline title, haptics); in Safari or any other browser it keeps its own web look.
The public deployment runs in demo mode: a private sample account (fictional user Alex Rivera) per device,
reset after a while; AI and sync need a private deployment with a database and API key.
Web app source: https://github.com/tgopinath/daybook

<img src="screenshots/overview.jpg" width="200" alt="Overview"> <img src="screenshots/tasks.jpg" width="200" alt="Tasks"> <img src="screenshots/habits.jpg" width="200" alt="Habits">

## Run it

```sh
xcodebuild -project Daybook.xcodeproj -scheme Daybook \
  -destination 'platform=iOS Simulator,name=iPhone 17 Pro' -derivedDataPath build CODE_SIGNING_ALLOWED=NO build
```

Then install `build/Build/Products/Debug-iphonesimulator/Daybook.app` with `xcrun simctl install booted …`.
Debug builds accept `-KolamStartURL "<url>"` (open another route) and `-KolamJS "<line>"` (run one line of
JavaScript after the first load) on `simctl launch`, for screenshots.
Installing on other people's iPhones needs TestFlight or the App Store (Apple Developer Program).
