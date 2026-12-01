# SwiftUI-NavigationKit

A dependency-free Swift 6 navigation and presentation toolkit for SwiftUI.

SwiftUI-NavigationKit provides a feature-typed `Router`, an iOS `NavigationContainer`, shared app-level toast and alert presentation state, and compatibility APIs for existing projects.

## Requirements

- Swift 6
- iOS 17+
- macOS 14+ for router and state testing
- Xcode 16 or newer

> `NavigationContainer` and the scene-level toast host are available for iOS. Router state and presentation models can be built and tested on macOS.

## Installation

In Xcode, choose **File → Add Package Dependencies…**, enter:

```text
https://github.com/MarianPliatsko/SwiftUI-NavigationKit
```

Select the `main` branch and add the **IOSNavigationKit** library product to your app target.

You can also add it to `Package.swift`:

```swift
dependencies: [
    .package(url: "https://github.com/MarianPliatsko/SwiftUI-NavigationKit", branch: "main")
]
```

Then add `IOSNavigationKit` to your target dependencies.

## Navigation

The application owns the route enums and the router lifetime:

```swift
import SwiftUI
import IOSNavigationKit

@MainActor
struct AppCoordinator: View {
    enum PushRoute: Hashable { case details(Int) }
    enum SheetRoute: Hashable { case help }
    enum CoverRoute: Hashable { case welcome }

    @State private var router = Router<PushRoute, SheetRoute, CoverRoute>()

    var body: some View {
        NavigationContainer(router: router) {
            VStack {
                Button("Open details") { router.push(.details(42)) }
                Button("Help") { router.presentSheet(.help) }
                Button("Welcome") { router.presentFullScreenCover(.welcome) }
            }
        } destination: { route in
            switch route {
            case .details(let id):
                Text("Details: \(id)")
            }
        } sheetDestination: { route in
            switch route {
            case .help:
                Text("Help")
            }
        } fullScreenDestination: { route in
            switch route {
            case .welcome:
                Text("Welcome")
            }
        }
    }
}
```

Use `Never` for presentation channels that a coordinator does not use:

```swift
@State private var router = Router<ProfileRoute, Never, Never>()

NavigationContainer(router: router) {
    ProfileRoot()
} destination: { route in
    switch route {
    case .settings:
        SettingsView()
    }
}
```

`UnifiedRouter<Route>` is a convenience typealias for `Router<Route, Route, Route>`. Modal route identity is the complete `Hashable` route value.

## Router API

- `push(_:)` appends a route and permits duplicates.
- `pop()` removes the final route.
- `pop(_:)` removes at most the requested number of routes.
- `popToRoot()` removes every pushed route.
- `presentSheet(_:)` replaces the sheet slot.
- `presentFullScreenCover(_:)` replaces the cover slot.
- `dismiss()` clears, in order, the alert, sheet, or full-screen cover slot.
- `dismissAllPresentations()` clears sheet, cover, alert, and toast state.

Push, sheet, cover, alert, and toast state are independent. The router does not arbitrate overlapping presentations or close the containing SwiftUI flow.

## App-Level Toasts and Alerts

Install one presentation scope at the application root:

```swift
enum AppToastKind: Sendable {
    case success
    case failure
}

@main
struct MyApp: App {
    var body: some Scene {
        WindowGroup {
            AppCoordinator()
                .navigationPresentations(toastKind: AppToastKind.self) { toast in
                    CustomToastView(toast: toast)
                } alert: { alert in
                    CustomAlertView(alert: alert)
                }
        }
    }
}
```

Descendants can access the shared presentation context and typed toast store:

```swift
struct ProfileView: View {
    @Environment(\.presentationContext) private var presentation
    @Environment(ToastStore<AppToastKind>.self) private var toastStore

    var body: some View {
        VStack {
            Button("Save") {
                toastStore.showToast(.init("Profile updated", kind: .success))
            }

            Button("Delete") {
                presentation.showAlert(.init(
                    title: "Delete account?",
                    message: "This action cannot be undone.",
                    actions: [
                        .init(title: "Delete", role: .destructive) {
                            // Application-defined action.
                        },
                        .init(title: "Cancel", role: .cancel)
                    ]
                ))
            }
        }
    }
}
```

A complete example is available in [Examples/AppLevelPresentations.swift](Examples/AppLevelPresentations.swift).

### Toast behavior

`ToastMessage<Kind>` is design-free and includes:

- `message`
- an application-defined `kind`
- optional `duration`
- suggested `bottomPadding`

Positive, finite durations dismiss automatically. Nil, nonpositive, or nonfinite durations remain visible until dismissed. Showing a toast replaces the current toast and restarts its timer.

```swift
toastStore.dismissToast()

toastStore.dismissToast(id: toast.id)
```

The application controls toast styling, animation, layout, accessibility, and hit testing.

### Alert behavior

`AlertRequest` supports any number of app-defined actions:

```swift
presentation.showAlert(.init(
    title: "Saved",
    actions: [.init(title: "OK")]
))
```

Run actions through `PresentationContext` rather than calling a handler directly:

```swift
presentation.perform(action, for: alert)
```

The context validates request membership and request identity before executing an action, so stale actions cannot affect a replacement request. The alert is dismissed after the action unless the action replaces it with a new alert.

```swift
presentation.dismissAlert(id: alert.id)
```

## Nested navigation

Nested coordinators can retain independent routers:

```swift
struct ProfileCoordinator: View {
    enum Route: Hashable { case settings }

    @State private var router = Router<Route, Never, Never>()

    var body: some View {
        NavigationContainer(router: router) {
            ProfileView()
        } destination: { route in
            switch route {
            case .settings:
                SettingsView()
            }
        }
    }
}
```

A nested `.navigationPresentations` modifier reuses the ancestor context and does not install another host. The outermost toast and alert builders take precedence.

## Compatibility APIs

The package retains legacy APIs under the compatibility layer:

- `AlertPresentation`
- `ToastData`
- `NavigationToastModifier`
- legacy router and `Routable` behavior

The legacy APIs remain source-compatible, but new code should prefer:

- `AlertRequest` and `PresentationContext`
- `ToastMessage<Kind>` and `ToastStore<Kind>`
- `.navigationPresentations(toastKind:toast:alert:)`

Legacy alerts retain at most three actions. Legacy toast equality excludes background and leading content.

## Validation

```sh
swift build
swift test
```

The test suite covers router behavior, independent presentation state, presentation-context lifecycle, alert replacement, toast timing and cancellation, stale requests, nested scopes, and iOS presentation surfaces.

## Package layout

- `Sources/IOSNavigationKit/` — public navigation and presentation APIs
- `Sources/IOSNavigationKit/Compatibility/` — legacy APIs
- `Tests/IOSNavigationKitTests/` — Swift package tests
- `Examples/AppLevelPresentations.swift` — app-owned toast and alert UI example
- `Documentation/Extraction.md` — extraction notes and compatibility details
