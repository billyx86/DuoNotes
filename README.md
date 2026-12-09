# DuoNotes

DuoNotes is a SwiftUI notes and flashcard app built for iPhone Duo as well as standard iPhone and iPad devices. It adapts automatically to the horizontal size class:

- **Compact width (outer display / iPhone):** A flashcard deck for creating, editing, and reviewing cards with flip-card recall tracking.
- **Regular width (inner display / iPad):** A split-view notes workspace with a toggleable sidebar, title and body editor, and an embedded PencilKit drawing canvas supporting both Apple Pencil and finger input.

All flashcards, notes, and drawings are persisted locally using SwiftData.

## Platform & Requirements

- **Deployment target:** iOS 27.2 / iPadOS 27.2 (`IPHONEOS_DEPLOYMENT_TARGET = 27.2` in `DuoNotes.xcodeproj/project.xcproj`)
- **Device family:** iPhone and iPad (`TARGETED_DEVICE_FAMILY = 1,2`)
- **Frameworks:** SwiftUI, SwiftData, PencilKit (no external dependencies)

## Opening & Building

Open `DuoNotes.xcodeproj` in Xcode, select the **DuoNotes** scheme, and run on an iPhone or iPad Simulator (or a signed device).

To build unsigned for the iOS Simulator from the command line:

```bash
xcodebuild -project "DuoNotes.xcodeproj" \
  -scheme "DuoNotes" \
  -configuration Debug \
  -destination 'generic/platform=iOS Simulator' \
  -derivedDataPath build/DerivedData \
  CODE_SIGNING_ALLOWED=NO CODE_SIGNING_REQUIRED=NO CODE_SIGN_IDENTITY="" \
  build
```

## Tests & CI

There is currently no automated test target in the project, and no CI workflow — the project is a new-format `.xcodeproj` (`project.xcproj`) targeting iOS/iPadOS 27.2, which the `macos-latest` runner (Xcode 26.6) cannot open. See issue #2 for the runner/Xcode-27 blocker.

## Privacy

All data stays strictly on-device in the local SwiftData store. DuoNotes makes no network requests and collects no analytics or telemetry.

## Licence

No licence is currently specified for this repository.
