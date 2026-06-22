# Plan 3b: Platform Extensions Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Add lock screen widget families, item-level deep link routing from widgets, Siri Shortcuts via AppIntents, and a real Live Activity for reminder countdowns — all on top of the existing widget extension and deep link infrastructure.

**Architecture:** Lock screen variants extend `UpcomingWidget` with three new `WidgetFamily` branches. Deep linking adds per-row `Link` views in widgets and URL query-param parsing in `Life_AdminApp`. AppIntents defines two intents and an `AppShortcutsProvider` in the main app target. The Live Activity replaces the Xcode boilerplate with `ReminderCountdownAttributes`, whose struct is duplicated in both the widget extension and main app (necessary without a shared framework; both definitions must stay identical).

**Tech Stack:** WidgetKit, ActivityKit (iOS 16.2+), AppIntents (iOS 17+), SwiftData, SwiftUI

---

## File Map

| File | Action | Purpose |
|---|---|---|
| `LifeAdminWidgets/UpcomingWidget.swift` | Modify (Task 1 + 2) | Lock screen accessory views; per-row deep link `Link` wrappers |
| `LifeAdminWidgets/LifeAdminWidgetsLiveActivity.swift` | Replace (Task 4) | Real `ReminderCountdownAttributes` + lock screen UI + Dynamic Island |
| `LifeAdminWidgets/LifeAdminWidgets.swift` | Modify (Task 4) | Add `ReminderCountdownActivity` to widget bundle |
| `Life Admin/ContentView.swift` | Modify (Task 2 + 3) | Add `.navigateToReminder` and `.showBrainDump` notification names |
| `Life Admin/Life_AdminApp.swift` | Modify (Task 2) | Parse `lifeadmin://reminder?id=<UUID>` deep link |
| `Life Admin/Views/DashboardView.swift` | Modify (Task 2) | Respond to `.navigateToReminder` and open detail sheet |
| `Life Admin/Managers/AppIntentsManager.swift` | Create (Task 3) | `OpenTabIntent`, `AddReminderIntent`, `LifeAdminShortcuts` provider |
| `Life Admin/Managers/LiveActivityManager.swift` | Create (Task 4) | Start/end live activities from the main app |
| `Life Admin/Views/ReminderDetailView.swift` | Modify (Task 4) | "Live Activity" button for reminders due today |
| `Info.plist` (main app) | Modify (Task 4) | Add `NSSupportsLiveActivities = YES` |

---

## Task 1: Lock Screen Widget Families

**Files:**
- Modify: `LifeAdminWidgets/UpcomingWidget.swift`

- [ ] **Step 1: Add the three accessory view branches to `UpcomingWidgetEntryView`**

Replace the `body` property and add the three `@ViewBuilder` computed properties. The `body` switches on `family`; `default` handles the existing `.systemSmall`/`.systemMedium` layout. Also fix `getSnapshot` to return a non-empty placeholder.

```swift
// MARK: - Upcoming Widget View

struct UpcomingWidgetEntryView: View {
    var entry: UpcomingProvider.Entry
    @Environment(\.widgetFamily) var family

    var body: some View {
        switch family {
        case .accessoryInline:      accessoryInlineView
        case .accessoryCircular:    accessoryCircularView
        case .accessoryRectangular: accessoryRectangularView
        default:                    regularView
        }
    }

    // MARK: - Home Screen (existing layout, unchanged)

    @ViewBuilder
    private var regularView: some View {
        VStack(alignment: .leading, spacing: 8) {
            Text("Upcoming")
                .font(.headline)
                .foregroundColor(.primary)

            if entry.reminders.isEmpty {
                Text("No upcoming reminders")
                    .font(.caption)
                    .foregroundColor(.secondary)
            } else {
                let displayReminders: [UpcomingReminder] = family == .systemSmall
                    ? Array(entry.reminders.prefix(1))
                    : Array(entry.reminders.prefix(3))

                ForEach(displayReminders) { reminder in
                    HStack {
                        Circle()
                            .fill(categoryColor(for: reminder.category))
                            .frame(width: 6, height: 6)
                        Text(reminder.title)
                            .font(.caption)
                            .lineLimit(1)
                            .strikethrough(reminder.isCompleted)
                        Spacer()
                        Text(dueDateText(for: reminder.dueDate))
                            .font(.caption2)
                            .foregroundColor(.secondary)
                    }
                }
            }
        }
        .padding()
    }

    // MARK: - Lock Screen Accessories

    @ViewBuilder
    private var accessoryInlineView: some View {
        if let next = entry.reminders.first {
            Label(next.title, systemImage: "bell.fill")
        } else {
            Label("All clear", systemImage: "checkmark.circle")
        }
    }

    @ViewBuilder
    private var accessoryCircularView: some View {
        ZStack {
            AccessoryWidgetBackground()
            if let next = entry.reminders.first {
                let days = max(0, Calendar.current.dateComponents([.day], from: Date(), to: next.dueDate).day ?? 0)
                VStack(spacing: 0) {
                    Text("\(days)")
                        .font(.system(size: 18, weight: .bold))
                        .widgetAccentable()
                    Text("days")
                        .font(.system(size: 9))
                }
            } else {
                Image(systemName: "checkmark.circle")
                    .font(.system(size: 20))
                    .widgetAccentable()
            }
        }
    }

    @ViewBuilder
    private var accessoryRectangularView: some View {
        VStack(alignment: .leading, spacing: 2) {
            if entry.reminders.isEmpty {
                Text("All clear")
                    .font(.system(size: 13, weight: .semibold))
                    .widgetAccentable()
                Text("No upcoming reminders")
                    .font(.system(size: 11))
                    .foregroundColor(.secondary)
            } else {
                ForEach(entry.reminders.prefix(2)) { r in
                    HStack(spacing: 4) {
                        Text(r.title)
                            .font(.system(size: 11, weight: .semibold))
                            .lineLimit(1)
                            .widgetAccentable()
                        Spacer()
                        Text(dueDateText(for: r.dueDate))
                            .font(.system(size: 10))
                            .foregroundColor(.secondary)
                    }
                }
            }
        }
    }

    // MARK: - Helpers (keep existing categoryColor and dueDateText unchanged)

    private func categoryColor(for category: String) -> Color {
        switch category.lowercased() {
        case "money", "subscriptions": return .orange
        case "health", "medical":       return .red
        case "home", "maintenance":     return .blue
        case "family", "personal":      return .purple
        case "work":                    return .green
        default:                        return .gray
        }
    }

    private func dueDateText(for date: Date) -> String {
        let calendar = Calendar.current
        let now = Date()
        if calendar.isDateInToday(date)     { return "Today" }
        if calendar.isDateInTomorrow(date)  { return "Tomorrow" }
        if let days = calendar.dateComponents([.day], from: now, to: date).day, days > 0 {
            return "\(days)d"
        }
        let formatter = DateFormatter()
        formatter.dateFormat = "MMM d"
        return formatter.string(from: date)
    }
}
```

- [ ] **Step 2: Fix `getSnapshot` to return a non-empty entry (previews were blank)**

In `UpcomingProvider`:

```swift
func getSnapshot(in context: Context, completion: @escaping (UpcomingEntry) -> Void) {
    let entry = UpcomingEntry(date: Date(), reminders: [
        UpcomingReminder(id: UUID(), title: "Pay electricity bill",
                         dueDate: Date().addingTimeInterval(86400),
                         category: "Money", isCompleted: false),
        UpcomingReminder(id: UUID(), title: "Car insurance renewal",
                         dueDate: Date().addingTimeInterval(86400 * 5),
                         category: "Home", isCompleted: false)
    ])
    completion(entry)
}
```

- [ ] **Step 3: Add the new families to `supportedFamilies`**

In `UpcomingWidget`:

```swift
.supportedFamilies([
    .systemSmall, .systemMedium,
    .accessoryCircular, .accessoryRectangular, .accessoryInline
])
```

- [ ] **Step 4: Build the widget extension target and verify no compile errors**

In Xcode: select the `LifeAdminWidgets` scheme → Product → Build (⌘B). Expected: Build Succeeded. The lock screen widget families will appear in the widget gallery on a real device or simulator with iOS 17 lock screen.

- [ ] **Step 5: Commit**

```bash
git add "LifeAdminWidgets/UpcomingWidget.swift"
git commit -m "feat: add lock screen accessory families to UpcomingWidget"
```

---

## Task 2: Deep Link Widget Routing

Tapping a specific reminder row in the medium widget should open the app and present that reminder's detail sheet.

URL scheme: `lifeadmin://reminder?id=<UUID>`

**Files:**
- Modify: `LifeAdminWidgets/UpcomingWidget.swift` (per-row `Link` in `regularView`)
- Modify: `Life Admin/ContentView.swift` (add `.navigateToReminder` notification name)
- Modify: `Life Admin/Life_AdminApp.swift` (parse item-level URL)
- Modify: `Life Admin/Views/DashboardView.swift` (open sheet on notification)

- [ ] **Step 1: Add `.navigateToReminder` to the notification name extension in `ContentView.swift`**

In the `extension Notification.Name` block at the top of `Life Admin/ContentView.swift`, add:

```swift
static let navigateToReminder = Notification.Name("navigateToReminder")
static let showBrainDump      = Notification.Name("showBrainDump")
```

(`showBrainDump` is needed by Task 3 — adding it now avoids a second touch to this block.)

Also add an `.onReceive` for `showBrainDump` in `ContentView.body`:

```swift
.onReceive(NotificationCenter.default.publisher(for: .showBrainDump)) { _ in showBrainDump = true }
```

Place it alongside the other `.onReceive` calls at the bottom of `ContentView.body`.

- [ ] **Step 2: Wrap each reminder row in `regularView` with a `Link` in `UpcomingWidget.swift`**

Replace the `ForEach` inside `regularView` with:

```swift
ForEach(displayReminders) { reminder in
    Link(destination: URL(string: "lifeadmin://reminder?id=\(reminder.id.uuidString)")!) {
        HStack {
            Circle()
                .fill(categoryColor(for: reminder.category))
                .frame(width: 6, height: 6)
            Text(reminder.title)
                .font(.caption)
                .lineLimit(1)
                .strikethrough(reminder.isCompleted)
            Spacer()
            Text(dueDateText(for: reminder.dueDate))
                .font(.caption2)
                .foregroundColor(.secondary)
        }
    }
}
```

(`Link` only works in `.systemMedium`/`.systemLarge` widgets; it's ignored in small. The widget-level `.widgetURL` remains the fallback for `.systemSmall`.)

- [ ] **Step 3: Update `handleDeepLink` in `Life_AdminApp.swift` to parse item-level reminder URLs**

Replace the `case "upcoming"` branch and add a new `case "reminder"` branch. The full updated `handleDeepLink` method:

```swift
private func handleDeepLink(_ url: URL) {
    LALog("[Life_AdminApp] Deep link received: \(url.absoluteString)")
    guard url.scheme == "lifeadmin" else { return }
    let center = NotificationCenter.default
    switch url.host {
    case "reminder":
        if let components = URLComponents(url: url, resolvingAgainstBaseURL: false),
           let idStr = components.queryItems?.first(where: { $0.name == "id" })?.value {
            center.post(name: .navigateToReminder, object: idStr)
        }
        center.post(name: .navigateToDashboard, object: nil)
    case "dashboard":            center.post(name: .navigateToDashboard, object: nil)
    case "documents":            center.post(name: .navigateToDocuments, object: nil)
    case "renewals", "upcoming", "spend": center.post(name: .navigateToRenewals, object: nil)
    case "family", "timeline":   center.post(name: .navigateToFamily, object: nil)
    case "profile":              center.post(name: .navigateToProfile, object: nil)
    default:                     center.post(name: .navigateToDashboard, object: nil)
    }
}
```

- [ ] **Step 4: Add `.onReceive` for `.navigateToReminder` in `DashboardView.swift`**

In `DashboardView.body`, add alongside the existing `.sheet` modifiers:

```swift
.onReceive(NotificationCenter.default.publisher(for: .navigateToReminder)) { note in
    if let idStr = note.object as? String,
       let id = UUID(uuidString: idStr),
       let match = reminders.first(where: { $0.id == id }) {
        selectedReminder = match
    }
}
```

- [ ] **Step 5: Build and manually test the deep link**

Build (⌘B). To test without a widget installed: run the app in a simulator, then in a second terminal:

```bash
xcrun simctl openurl booted "lifeadmin://reminder?id=00000000-0000-0000-0000-000000000000"
```

Expected: app opens on Dashboard (no sheet shown for unknown ID). Replace with a real UUID from sample data to confirm the sheet opens.

- [ ] **Step 6: Commit**

```bash
git add "LifeAdminWidgets/UpcomingWidget.swift" \
        "Life Admin/ContentView.swift" \
        "Life Admin/Life_AdminApp.swift" \
        "Life Admin/Views/DashboardView.swift"
git commit -m "feat: item-level deep link routing from UpcomingWidget rows"
```

---

## Task 3: Siri Shortcuts via AppIntents

Two intents: `OpenTabIntent` (open any tab by name) and `AddReminderIntent` (bring app to foreground and show BrainDump sheet). An `AppShortcutsProvider` surfaces both automatically in Siri Suggestions without the user needing to add them manually.

**Files:**
- Create: `Life Admin/Managers/AppIntentsManager.swift`

> **Note:** This file lives in the **main app target only** (not the widget extension). Verify it is added to the `Life Admin` target in Xcode's file inspector after creating it.

- [ ] **Step 1: Create `Life Admin/Managers/AppIntentsManager.swift`**

```swift
import AppIntents
import SwiftUI

// MARK: - AppTab Enum

enum AppTab: String, AppEnum {
    case dashboard = "dashboard"
    case documents = "documents"
    case renewals  = "renewals"
    case family    = "family"
    case profile   = "profile"

    static var typeDisplayRepresentation: TypeDisplayRepresentation { "Section" }
    static var caseDisplayRepresentations: [AppTab: DisplayRepresentation] = [
        .dashboard: "Home",
        .documents: "Documents",
        .renewals:  "Renewals",
        .family:    "Family",
        .profile:   "Profile",
    ]
}

// MARK: - Open Tab Intent

struct OpenTabIntent: AppIntent {
    static let title: LocalizedStringResource = "Open Life Admin Section"
    static let description = IntentDescription("Navigate to a specific section of Life Admin")
    static var openAppWhenRun: Bool { true }

    @Parameter(title: "Section", default: .dashboard)
    var tab: AppTab

    init() { tab = .dashboard }
    init(tab: AppTab) { self.tab = tab }

    func perform() async throws -> some IntentResult {
        await MainActor.run {
            let center = NotificationCenter.default
            switch tab {
            case .dashboard:  center.post(name: .navigateToDashboard, object: nil)
            case .documents:  center.post(name: .navigateToDocuments, object: nil)
            case .renewals:   center.post(name: .navigateToRenewals,  object: nil)
            case .family:     center.post(name: .navigateToFamily,    object: nil)
            case .profile:    center.post(name: .navigateToProfile,   object: nil)
            }
        }
        return .result()
    }
}

// MARK: - Add Reminder Intent

struct AddReminderIntent: AppIntent {
    static let title: LocalizedStringResource = "Add Reminder"
    static let description = IntentDescription("Open Life Admin to quickly add a new reminder")
    static var openAppWhenRun: Bool { true }

    func perform() async throws -> some IntentResult {
        await MainActor.run {
            NotificationCenter.default.post(name: .showBrainDump, object: nil)
        }
        return .result()
    }
}

// MARK: - App Shortcuts Provider

struct LifeAdminShortcuts: AppShortcutsProvider {
    static var appShortcuts: [AppShortcut] {
        AppShortcut(
            intent: OpenTabIntent(),
            phrases: [
                "Open \(.applicationName)",
                "Show my \(.applicationName) dashboard",
            ],
            shortTitle: "Open Life Admin",
            systemImageName: "square.grid.2x2.fill"
        )
        AppShortcut(
            intent: AddReminderIntent(),
            phrases: [
                "Add a reminder in \(.applicationName)",
                "New \(.applicationName) reminder",
            ],
            shortTitle: "Add Reminder",
            systemImageName: "plus.circle.fill"
        )
    }
}
```

- [ ] **Step 2: Build and verify no compile errors (⌘B)**

Expected: Build Succeeded. If you see `'AppShortcutsProvider' requires iOS 17` — confirm `IPHONEOS_DEPLOYMENT_TARGET` is 17.0+ in the main app target's Build Settings.

- [ ] **Step 3: Verify the shortcuts appear in the Shortcuts app**

Run the app on a simulator or device. Open the Shortcuts app → My Shortcuts → Automation → All Shortcuts. Search "Life Admin" — "Open Life Admin" and "Add Reminder" should appear. (App Shortcuts surface automatically without user action in iOS 17.)

- [ ] **Step 4: Commit**

```bash
git add "Life Admin/Managers/AppIntentsManager.swift"
git commit -m "feat: add Siri Shortcuts via AppIntents — OpenTabIntent and AddReminderIntent"
```

---

## Task 4: Live Activity — Reminder Countdown

Replace the Xcode-generated boilerplate live activity with a real "Reminder Countdown" live activity. The lock screen banner shows the reminder title, category, and a countdown timer. The Dynamic Island shows compact icon + timer, and expanded details.

**Files:**
- Modify: `Info.plist` (main app) — enable Live Activities
- Replace: `LifeAdminWidgets/LifeAdminWidgetsLiveActivity.swift`
- Modify: `LifeAdminWidgets/LifeAdminWidgets.swift`
- Create: `Life Admin/Managers/LiveActivityManager.swift`
- Modify: `Life Admin/Views/ReminderDetailView.swift`

> **Shared struct:** `ReminderCountdownAttributes` must be defined identically in both `LifeAdminWidgetsLiveActivity.swift` (widget extension target) and `LiveActivityManager.swift` (main app target). There is no shared framework, so the struct is intentionally duplicated. If you change one, update the other.

- [ ] **Step 1: Add `NSSupportsLiveActivities` to the main app's `Info.plist`**

Add inside the `<dict>` in `Info.plist`:

```xml
<key>NSSupportsLiveActivities</key>
<true/>
```

- [ ] **Step 2: Replace `LifeAdminWidgets/LifeAdminWidgetsLiveActivity.swift` entirely**

```swift
import ActivityKit
import WidgetKit
import SwiftUI

// MARK: - Attributes
// IMPORTANT: Must stay identical to ReminderCountdownAttributes in LiveActivityManager.swift

struct ReminderCountdownAttributes: ActivityAttributes {
    let title: String
    let category: String
    let icon: String

    struct ContentState: Codable, Hashable {
        var dueDate: Date
        var isCompleted: Bool
    }
}

// MARK: - Widget

struct ReminderCountdownActivity: Widget {
    var body: some WidgetConfiguration {
        ActivityConfiguration(for: ReminderCountdownAttributes.self) { context in

            // Lock screen / notification banner
            HStack(spacing: 12) {
                ZStack {
                    Circle()
                        .fill(Color.blue.opacity(0.15))
                        .frame(width: 44, height: 44)
                    Image(systemName: context.attributes.icon)
                        .font(.system(size: 18, weight: .semibold))
                        .foregroundStyle(Color.blue)
                }
                VStack(alignment: .leading, spacing: 2) {
                    Text(context.attributes.title)
                        .font(.system(size: 15, weight: .semibold))
                        .lineLimit(1)
                    Text(context.attributes.category)
                        .font(.system(size: 12))
                        .foregroundColor(.secondary)
                }
                Spacer()
                if context.state.isCompleted {
                    Image(systemName: "checkmark.circle.fill")
                        .font(.system(size: 22))
                        .foregroundStyle(Color.green)
                } else {
                    VStack(alignment: .trailing, spacing: 0) {
                        Text(context.state.dueDate, style: .timer)
                            .font(.system(size: 15, weight: .medium).monospacedDigit())
                        Text("remaining")
                            .font(.system(size: 10))
                            .foregroundColor(.secondary)
                    }
                }
            }
            .padding()
            .activityBackgroundTint(Color(UIColor.systemBackground))
            .activitySystemActionForegroundColor(Color.primary)
            .widgetURL(URL(string: "lifeadmin://dashboard"))

        } dynamicIsland: { context in
            DynamicIsland {
                DynamicIslandExpandedRegion(.leading) {
                    HStack(spacing: 8) {
                        Image(systemName: context.attributes.icon)
                            .font(.system(size: 16, weight: .semibold))
                            .foregroundStyle(Color.blue)
                        Text(context.attributes.title)
                            .font(.system(size: 13, weight: .semibold))
                            .lineLimit(1)
                    }
                    .padding(.leading, 8)
                }
                DynamicIslandExpandedRegion(.trailing) {
                    Group {
                        if context.state.isCompleted {
                            Image(systemName: "checkmark.circle.fill")
                                .foregroundStyle(Color.green)
                        } else {
                            Text(context.state.dueDate, style: .timer)
                                .font(.system(size: 13).monospacedDigit())
                        }
                    }
                    .padding(.trailing, 8)
                }
                DynamicIslandExpandedRegion(.bottom) {
                    Text(context.state.isCompleted
                         ? "Completed"
                         : "Due \(context.state.dueDate.formatted(date: .omitted, time: .shortened))")
                        .font(.caption)
                        .foregroundColor(.secondary)
                }
            } compactLeading: {
                Image(systemName: context.attributes.icon)
                    .font(.system(size: 12, weight: .semibold))
                    .foregroundStyle(Color.blue)
            } compactTrailing: {
                if context.state.isCompleted {
                    Image(systemName: "checkmark.circle.fill")
                        .foregroundStyle(Color.green)
                } else {
                    Text(context.state.dueDate, style: .timer)
                        .font(.system(size: 11).monospacedDigit())
                }
            } minimal: {
                Image(systemName: context.attributes.icon)
                    .font(.system(size: 12))
                    .foregroundStyle(Color.blue)
            }
            .widgetURL(URL(string: "lifeadmin://dashboard"))
            .keylineTint(Color.blue)
        }
    }
}

// MARK: - Preview

extension ReminderCountdownAttributes {
    fileprivate static var preview: ReminderCountdownAttributes {
        ReminderCountdownAttributes(title: "Car insurance renewal", category: "Money", icon: "car.fill")
    }
}

extension ReminderCountdownAttributes.ContentState {
    fileprivate static var upcoming: ReminderCountdownAttributes.ContentState {
        .init(dueDate: Date().addingTimeInterval(3600 * 4), isCompleted: false)
    }
    fileprivate static var completed: ReminderCountdownAttributes.ContentState {
        .init(dueDate: Date(), isCompleted: true)
    }
}

#Preview("Live Activity", as: .content, using: ReminderCountdownAttributes.preview) {
    ReminderCountdownActivity()
} contentStates: {
    ReminderCountdownAttributes.ContentState.upcoming
    ReminderCountdownAttributes.ContentState.completed
}
```

- [ ] **Step 3: Add `ReminderCountdownActivity` to the widget bundle in `LifeAdminWidgets/LifeAdminWidgets.swift`**

```swift
import WidgetKit
import SwiftUI

@main
struct LifeAdminWidgets: WidgetBundle {
    var body: some Widget {
        UpcomingWidget()
        TimelineWidget()
        SpendWidget()
        ReminderCountdownActivity()
    }
}
```

- [ ] **Step 4: Create `Life Admin/Managers/LiveActivityManager.swift`**

> **Add this file to the `Life Admin` main app target only** (not the widget extension) in Xcode's file inspector.

```swift
import ActivityKit
import SwiftUI

// MARK: - Attributes
// IMPORTANT: Must stay identical to ReminderCountdownAttributes in LifeAdminWidgetsLiveActivity.swift

struct ReminderCountdownAttributes: ActivityAttributes {
    let title: String
    let category: String
    let icon: String

    struct ContentState: Codable, Hashable {
        var dueDate: Date
        var isCompleted: Bool
    }
}

// MARK: - Manager

@MainActor
final class LiveActivityManager {
    static let shared = LiveActivityManager()
    private var currentActivity: Activity<ReminderCountdownAttributes>?

    func startActivity(title: String, category: String, icon: String, dueDate: Date) {
        guard ActivityAuthorizationInfo().areActivitiesEnabled else {
            LALog("[LiveActivityManager] Live Activities are disabled")
            return
        }
        endCurrentActivity()

        let attrs = ReminderCountdownAttributes(title: title, category: category, icon: icon)
        let state = ReminderCountdownAttributes.ContentState(dueDate: dueDate, isCompleted: false)
        let content = ActivityContent(state: state, staleDate: dueDate.addingTimeInterval(3600))

        do {
            currentActivity = try Activity.request(attributes: attrs, content: content)
            LALog("[LiveActivityManager] Started live activity for '\(title)'")
        } catch {
            LALog("[LiveActivityManager] Failed to start live activity: \(error.localizedDescription)")
        }
    }

    func endCurrentActivity() {
        guard let activity = currentActivity else { return }
        let state = ReminderCountdownAttributes.ContentState(dueDate: Date(), isCompleted: true)
        let content = ActivityContent(state: state, staleDate: nil)
        Task { await activity.end(content, dismissalPolicy: .immediate) }
        currentActivity = nil
        LALog("[LiveActivityManager] Ended live activity")
    }
}
```

- [ ] **Step 5: Add a "Live Activity" button in `ReminderDetailView.swift`**

In the `actionButtons` computed property (around line 226 in `Life Admin/Views/ReminderDetailView.swift`), add a third button after the Delete button, inside the `VStack(spacing: LASpacing.sm)`:

```swift
// Live Activity — only for reminders due today that are not yet complete
if item.daysUntil == 0 && !item.isCompleted {
    Button {
        LiveActivityManager.shared.startActivity(
            title: item.title,
            category: item.category.rawValue,
            icon: item.category.icon,
            dueDate: item.dueDate
        )
    } label: {
        Label("Start Live Activity", systemImage: "circle.dashed")
            .font(LAFont.heading(15))
            .foregroundStyle(Color.laNavy)
            .frame(maxWidth: .infinity)
            .padding(.vertical, 16)
            .background(
                RoundedRectangle(cornerRadius: LARadius.md, style: .continuous)
                    .fill(Color.laNavy.opacity(0.08))
            )
    }
    .buttonStyle(.plain)
}
```

- [ ] **Step 6: Build both targets and verify no compile errors**

Select the `Life Admin` scheme → Build (⌘B). Then select the `LifeAdminWidgets` scheme → Build (⌘B). Both must succeed. If there is a "redeclaration of `ReminderCountdownAttributes`" error, it means the file has been accidentally added to both targets — remove it from one via Xcode's file inspector (Target Membership).

- [ ] **Step 7: Test the Live Activity manually**

Run the app. Navigate to a reminder that is due today. Open its detail sheet. Tap "Start Live Activity". Lock the device (or use the simulator's lock screen). Expected: the countdown timer appears on the lock screen banner showing the reminder title and time remaining.

- [ ] **Step 8: Commit**

```bash
git add "Info.plist" \
        "LifeAdminWidgets/LifeAdminWidgetsLiveActivity.swift" \
        "LifeAdminWidgets/LifeAdminWidgets.swift" \
        "Life Admin/Managers/LiveActivityManager.swift" \
        "Life Admin/Views/ReminderDetailView.swift"
git commit -m "feat: Live Activity reminder countdown — lock screen banner + Dynamic Island"
```

---

## Self-Review

**Spec coverage:**
- Lock Screen Widgets ✅ Task 1 — `.accessoryCircular`, `.accessoryRectangular`, `.accessoryInline` in UpcomingWidget
- Deep Link Widget Routing ✅ Task 2 — per-row `Link` + `lifeadmin://reminder?id=` + `DashboardView` sheet
- Siri Shortcuts ✅ Task 3 — `OpenTabIntent`, `AddReminderIntent`, `LifeAdminShortcuts` provider
- Live Activities ✅ Task 4 — `ReminderCountdownActivity` replacing boilerplate, `LiveActivityManager`, button in `ReminderDetailView`

**Type consistency:**
- `ReminderCountdownAttributes` is referenced identically in Tasks 4 Step 2 (widget) and Step 4 (main app) ✅
- `Notification.Name.showBrainDump` defined in Task 2 Step 1, consumed by `AddReminderIntent` in Task 3 ✅
- `Notification.Name.navigateToReminder` defined in Task 2 Step 1, posted in Task 2 Step 3, received in Task 2 Step 4 ✅
- `LiveActivityManager.shared.startActivity(title:category:icon:dueDate:)` called in Task 4 Step 5 with params that match the definition in Step 4 ✅

**No placeholders:** All code blocks are complete. No "TBD", "implement later", or vague steps.
