# DuoNotes

DuoNotes is a SwiftUI notes and flashcard app built for iPhone Duo as well as standard iPhone and iPad devices. It adapts automatically to the horizontal size class:

- **Compact width (outer display / iPhone):** A flashcard deck for creating, editing, and reviewing cards with flip-card recall tracking.
- **Regular width (inner display / iPad):** A split-view notes workspace with a toggleable sidebar, title and body editor, and an embedded PencilKit drawing canvas supporting both Apple Pencil and finger input.

All flashcards, notes, and drawings are persisted locally using SwiftData.

## Platform & Requirements

- **Deployment target:** iOS 27.2 / iPadOS 27.2 (`IPHONEOS_DEPLOYMENT_TARGET = 27.2` in `DuoNotes.xcodeproj/project.xcproj`)
- **Device family:** iPhone and iPad (`TARGETED_DEVICE_FAMILY = 1,2`)
- **Frameworks:** SwiftUI, SwiftData, PencilKit (no external dependencies)

## App Structure

All Swift source files live in `DuoNotes/`:

- **`DuoNotesApp.swift`** — `@main` entry point (`DuoNotesApp`), configuring the `WindowGroup` root (`ContentView`) with `.modelContainer(for: [Flashcard.self, Note.self])`.
- **`ContentView.swift`** — Reads `@Environment(\.horizontalSizeClass)` and routes `.compact` to `CardListView()` (flashcard deck) and `.regular` (non-compact) to `NotesView()` (split-view workspace).
- **`CardListView` (in `ContentView.swift`)** — Displays `@Query(sort: \Flashcard.createdAt)` in a `NavigationStack` `List` with toolbar actions for **Add** (inserts a new card and opens `CardEditorView` in a form sheet) and **Review** (pushes `ReviewView` via `.navigationDestination`), plus tap-to-edit on any card (`CardEditorView` sheet).
- **`ReviewView.swift`** — Flip-card recall view (tap to flip between front and back) with known/unknown tracking (`Flashcard.isKnown`) and an end-of-deck summary.
- **`CardEditorView.swift`** — Add/edit card form sheet (`New Card` / `Edit Card`) with Question and Answer fields, empty-field validation on Done and interactive dismissal, and Cancel handling (deletes newly created cards or reverts edits).
- **`NotesView.swift`** — Split-view workspace (`NavigationSplitView`) for regular width: reverse-chronological notes sidebar (`@Query(sort: \Note.createdAt, order: .reverse)`), toolbar buttons to create a note and toggle sidebar visibility, and `NoteDetailView` (title `TextField`, body `TextEditor`, and an embedded PencilKit `DrawingCanvas`).
- **`DrawingCanvas.swift`** — `UIViewRepresentable` wrapping `PKCanvasView` (`drawingPolicy = .anyInput` for Apple Pencil and finger input) with a `Coordinator: NSObject, PKCanvasViewDelegate` that writes `canvas.drawing.dataRepresentation()` back to the `Data?` binding on drawing changes.

## Data Model

Both persisted types are SwiftData `@Model` classes using `@Attribute(.externalStorage)` on `drawingData` so binary PencilKit drawing blobs stay out of the main SQLite record:

- **`Flashcard` (`DuoNotes/Flashcard.swift`)** — `front: String`, `back: String`, `createdAt: Date` (set to `.now` on creation), `isKnown: Bool = false`, and `@Attribute(.externalStorage) var drawingData: Data?`. Created via `init(front:back:drawingData:)` (`drawingData` defaults to `nil`).
- **`Note` (`DuoNotes/Note.swift`)** — `title: String = ""`, `body: String = ""`, `createdAt: Date = Date.now`, and `@Attribute(.externalStorage) var drawingData: Data?`. Created via `init(title:body:drawingData:)` (defaults `""`, `""`, `nil`).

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

## Limitations / Roadmap

- **No test target:** The project currently contains only the `DuoNotes` app target (SwiftUI + SwiftData) and has no automated test target.
- **No CI workflow:** The project uses a new-format `.xcodeproj` (`DuoNotes.xcodeproj/project.xcproj`) targeting iOS/iPadOS 27.2, which `macos-latest` (Xcode 26.6) cannot open; see issue #2 for the runner/Xcode-27 blocker.
- **No licence:** No licence is specified for this repository — this is a deliberate owner decision and is not added by tooling.
- **Xcode user state in `.gitignore`:** `.gitignore` tracks only `DuoNotes.xcodeproj/xcuserdata/billyking.xcuserdatad/xcschemes/xcschememanagement.plist`; everything else under `xcuserdata/` is ignored.

## Privacy

All data stays strictly on-device in the local SwiftData store. DuoNotes makes no network requests and collects no analytics or telemetry.

## Licence

No licence is currently specified for this repository.
