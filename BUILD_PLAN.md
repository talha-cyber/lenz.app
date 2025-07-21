# Lenz Lab: Detailed Build Plan

This document outlines a phased development plan for building Lenz Lab, an on-device, privacy-first camera filter creation app for iOS 18. It is tailored for an experienced iOS developer and leverages Apple's latest frameworks, including Foundation Models, SwiftUI, and Core Image.

## 1. Project Overview

*   **App Concept:** A camera-filter creation app that translates natural language "vibes" into custom photo/video filters using on-device AI.
*   **Core Features:**
    *   Natural language prompt-to-filter generation.
    *   On-device, offline, and private processing.
    *   Real-time preview of original vs. filtered content.
    *   Fine-tuning of filter parameters.
    *   Local preset library for saving and managing filters.
    *   Export filters as JSON, CUBE (LUT), or XMP sidecar files.
*   **Target Audience:** Photographers, content creators, and casual users interested in unique, custom-made photo aesthetics.
*   **Technical Stack:**
    *   **Platform:** iOS 18.0+ (A17 Pro / M-series chip required for Foundation Models)
    *   **Language:** Swift 5.9+
    *   **UI:** SwiftUI, Async/Await, Combine
    *   **AI:** Apple's Foundation Models (on-device)
    *   **Graphics:** Core Image & Metal for filter rendering.
    *   **Persistence:** SwiftData
    *   **Dependencies:** Swift Package Manager (SPM)
    *   **CI/CD:** GitHub Actions

## 2. Phased Development Plan

This project is broken down into six distinct phases, from initial setup to release readiness.

### Phase 1: Project Scaffolding & Core Architecture (Est. 3-4 days)

**Goal:** Establish a robust, modular, and scalable foundation for the project.

*   **Tasks:**
    1.  **Initialize Git & Xcode Project:**
        *   Create a new Xcode project for an iOS app using SwiftUI.
        *   Set the deployment target to iOS 18.0.
        *   Initialize a Git repository and create `main` and `develop` branches.
    2.  **Define SPM Module Structure:**
        *   Create local Swift Packages for each distinct feature module. This enforces separation of concerns and improves build times.
        *   Folder Structure:
            ```
            Lenz/
            ├── App/ (Main Application Target)
            ├── Packages/
            │   ├── SharedTypes/
            │   ├── FoundationModelsService/
            │   ├── ImageProcessing/
            │   ├── FilterEngine/
            │   ├── PresetManager/
            │   └── UI/
            └── ... (Project files)
            ```
    3.  **Implement `SharedTypes` Module:**
        *   Define the core `FilterSettings` struct. This `Codable` struct will be the central data model produced by the LLM and consumed by the filter engine.
            ```swift
            // In SharedTypes module
            public struct FilterSettings: Codable, Hashable {
                public var name: String // e.g., "60s Rainy Tunnel"
                public var color: ColorSettings
                public var vignette: VignetteSettings
                public var grain: GrainSettings
                public var blur: BlurSettings
                // Add other effects as needed
            }
            // Define sub-structs for color, vignette, etc.
            ```
        *   Define `AppError` enum and `Preset` model (for Phase 4).
    4.  **Setup Logging & Error Handling:**
        *   Establish a lightweight logging protocol (`LoggingProvider`) and a concrete implementation using `os.Logger`.
        *   Inject the logger into modules where needed.
    5.  **Initial UI Placeholders:**
        *   Create placeholder `SwiftUI` views for the main screens (`PromptView`, `PreviewView`, `LibraryView`) within the `UI` module to facilitate navigation setup.

### Phase 2: AI & Filter Engine Integration (Est. 1 week)

**Goal:** Implement the core logic for parsing natural language prompts and applying the resulting filters to an image.

*   **Tasks:**
    1.  **Implement `FoundationModelsService`:**
        *   Create a protocol `FoundationModelServiceProtocol` to abstract the implementation.
        *   Implement a concrete `FoundationModelService` class.
        *   Add a runtime check to ensure Foundation Models are available: `if #available(iOS 18.0, *)` and check for the required hardware.
        *   Load the on-device model suitable for text-to-JSON generation.
        *   Implement the primary method: `func generateFilterSettings(from prompt: String) async throws -> FilterSettings`.
        *   **Prompt Engineering:** The prompt sent to the model must include the JSON schema for `FilterSettings` to guide the output.
            *Example Prompt:* `"Given the user's vibe description, generate a JSON object that conforms to the following Swift Codable struct: <PASTE FilterSettings STRUCT DEFINITION HERE>. User's vibe: \"60s rainy tunnel look\""`
        *   Handle potential errors: model loading failure, inference failure, JSON decoding failure.
    2.  **Implement `ImageProcessing` Module:**
        *   Create a set of stateless functions that take a `CIImage` and effect parameters, and return a new `CIImage`.
        *   Example: `func applyGrain(to image: CIImage, intensity: Float) -> CIImage`.
        *   Use `CIFilter` for each operation.
    3.  **Implement `FilterEngine` Module:**
        *   Create a `FilterEngine` class that depends on the `ImageProcessing` module.
        *   Implement the main method: `func apply(settings: FilterSettings, to image: CIImage) -> CIImage`.
        *   This method will chain the `ImageProcessing` functions together in the correct order based on the `FilterSettings`.
    4.  **Unit Testing:**
        *   Write unit tests for `FoundationModelsService` with mock prompts and expected JSON output.
        *   Write unit tests for `FilterEngine` to ensure settings are applied correctly.

### Phase 3: Main User Interface & Experience (Est. 1 week)

**Goal:** Build a simple, yet extensible, user interface for the core user flow. The UI will be modular to allow for easy future enhancements (like real-time tweaking).

*   **Core UI Components & Flow:**
    1.  **Main View (`TabView`):**
        *   A `TabView` will serve as the main navigation.
        *   **Tab 1: Create:** Hosts the prompt input and preview.
        *   **Tab 2: Library:** Hosts the grid of saved filters.

    2.  **Create View (Tab 1):**
        *   **Prompt Input:** A text field at the bottom (similar to a chat input) for the user to describe their desired filter and a "Generate" button.
        *   **Image Preview:** A prominent view showing a sample image. It will display the "before" and "after" side-by-side once a filter is generated.
        *   **Save Filter Button:** A button that, when tapped, presents a sheet asking the user to name the filter before saving it as a preset to the library.
        *   **Save Image Button:** A button to save the currently previewed "after" image to the user's photo library.

    3.  **Library View (Tab 2):**
        *   A simple grid or list displaying all saved filter presets.
        *   Each item will show the preset name and a thumbnail preview.
        *   Tapping a preset will switch to the "Create" tab and apply the filter to the preview image.

*   **Implementation Tasks:**
    1.  **Setup `TabView` Navigation:** Create the main `TabView` with "Create" and "Library" tabs.
    2.  **Implement the Create View:**
        *   Build the prompt input field and connect its "Generate" action to the `FoundationModelsService`.
        *   Create the side-by-side preview area. Use a static, bundled sample image for now.
    3.  **Implement Save Buttons:**
        *   **Save Filter:** Wire this to the `PresetManager`. It should prompt for a name.
        *   **Save Image:** Use `UIImageWriteToSavedPhotosAlbum` after requesting photo library permissions.
    4.  **Implement the Library View:**
        *   Fetch presets from the `PresetManager`.
        *   Display them in a `ScrollView` with a `LazyVGrid`.
        *   Implement the logic to apply a selected filter.

### Phase 4: Preset Management & Persistence (Est. 4-5 days)

**Goal:** Allow users to save, browse, and manage their created filters.

*   **Tasks:**
    1.  **Implement `PresetManager` with SwiftData:**
        *   Define the `Preset` model in the `SharedTypes` module, annotated for SwiftData (`@Model`). It should store the `FilterSettings` (as `Codable` data) and a user-given name.
        *   Create a `PresetManager` class to handle all database operations (save, fetch, delete).
    2.  **Integrate with UI ViewModels:**
        *   Provide the `PresetManager` to the relevant ViewModels via dependency injection.
        *   Ensure the `LibraryView` correctly fetches and displays presets.
        *   Connect the "Save Filter" button's action to the `save` method.
    3.  **Unit Testing:**
        *   Write unit tests for the `PresetManager` to verify that saving, fetching, and deleting work as expected.

### Phase 5: Advanced Features & Polish (Est. 4-5 days)

**Goal:** Add high-value export features and refine the overall user experience.

*   **Tasks:**
    1.  **Implement Export Functionality:**
        *   Create an `ExportService`.
        *   **JSON:** Easy - use `JSONEncoder` on the `FilterSettings`.
        *   **.CUBE (LUT):** This is more complex. Generate a 3D identity LUT (a `CIImage` of a color gradient) and apply the `FilterEngine`'s filter chain to it. The resulting `CIImage` data can be formatted and saved as a `.cube` file.
        *   **.XMP:** Generate an XML file containing the filter parameters according to the Adobe Camera Raw standard.
    2.  **Implement Sharing:**
        *   Use SwiftUI's `ShareLink` in the `PreviewView` to share the exported file (`.cube`, `.json`, etc.) or the filtered image itself.
    3.  **UI Polish:** Add subtle animations, refine layouts, and ensure a smooth user experience.
    4.  **Accessibility:** Implement VoiceOver labels, adjustable font sizes, and other accessibility best practices.

### Phase 6: Testing, CI/CD, and Release Prep (Est. 1 week)

**Goal:** Ensure the app is stable, performant, and ready for the App Store.

*   **Tasks:**
    1.  **End-to-End UI Testing:**
        *   Create `XCUITest`s for the main user flows (e.g., enter prompt -> see preview -> tweak -> save -> export).
    2.  **Performance Profiling:**
        *   Use Instruments to profile the filter-rendering performance, especially on video frames if that feature is added. Optimize the Core Image pipeline as needed.
    3.  **Setup CI/CD with GitHub Actions:**
        *   Create a `.github/workflows/ci.yml` file.
        *   The workflow should:
            *   Trigger on pushes to `develop` and pull requests to `main`.
            *   Install dependencies.
            *   Build the app (`xcodebuild build`).
            *   Run all unit and UI tests (`xcodebuild test`).
            *   (Optional) Run SwiftLint and upload test results as artifacts.
    4.  **Finalize Project Settings:**
        *   Add required `Info.plist` keys: `NSPhotoLibraryUsageDescription`, `NSCameraUsageDescription`.
        *   Configure app icons, version numbers, and capabilities.
    5.  **App Store Connect:** Prepare screenshots, description, and privacy nutrition labels.

## 4. Key Architectural Decisions

*   **On-Device AI:** We will exclusively use Apple's on-device Foundation Models. This is a core selling point for privacy and offline capability. We must provide graceful error handling for users on unsupported hardware.
*   **Core Image & Metal:** For maximum performance, all filter rendering will be done on the GPU via Core Image.
*   **MVVM:** The Model-View-ViewModel pattern will be used throughout the `UI` module to separate view logic from business logic, improving testability and maintainability.
*   **Security & Privacy:**
    *   No network calls for core functionality.
    *   No hardcoded secrets.
    *   Use data protection for presets saved with SwiftData.
    *   Clearly explain privacy benefits to the user.

This build plan provides a clear path forward. The next step is to begin Phase 1 by setting up the project structure. 