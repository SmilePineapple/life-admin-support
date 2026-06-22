# Add Event Type to AddItemView Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Add "Event" as a 5th type tab in `AddItemView`, identical in behaviour to `AddFamilyEventView`, so users can create family calendar events from the Dashboard `+` button without opening the Family tab first.

**Architecture:** `AddItemType` enum gains a `.event` case. Event-specific `@State` vars (event type, date, all-day, remind-days) are added to `AddItemView`. `formFields` switch and `save()` switch each get a `.event` branch. The `FamilyEvent` model is already in `Models.swift` and is ready to use. No new files needed.

**Tech Stack:** SwiftUI, SwiftData, WidgetKit

---

## File Map

| File | Action | Responsibility |
|------|--------|----------------|
| `Life Admin/Views/AddItemView.swift` | **Modify** | Add `.event` to enum; add state vars; add `eventFields`; update `save()` |

---

### Task 1: Add Event type to `AddItemView`

**Files:**
- Modify: `Life Admin/Views/AddItemView.swift`

All changes are in one file. The existing type picker iterates `AddItemType.allCases`, so adding the `.event` case is enough to show the new tab automatically.

- [ ] **Step 1: Add `.event` to the `AddItemType` enum**

In `Life Admin/Views/AddItemView.swift`, find the `AddItemType` enum and add `.event`:

```swift
enum AddItemType: String, CaseIterable {
    case reminder      = "Reminder"
    case subscription  = "Subscription"
    case document      = "Document"
    case appliance     = "Appliance"
    case event         = "Event"

    var icon: String {
        switch self {
        case .reminder:     return "bell.fill"
        case .subscription: return "arrow.clockwise.circle.fill"
        case .document:     return "doc.fill"
        case .appliance:    return "archivebox.fill"
        case .event:        return "calendar.fill"
        }
    }

    var color: Color {
        switch self {
        case .reminder:     return Color(hex: "D4956A")
        case .subscription: return Color(hex: "2C3E6B")
        case .document:     return Color(hex: "6B8CAE")
        case .appliance:    return Color(hex: "7A9E7E")
        case .event:        return Color(hex: "8A7BAF")
        }
    }
}
```

- [ ] **Step 2: Add event-specific `@State` vars**

In `Life Admin/Views/AddItemView.swift`, in the `AddItemView` struct's `@State` property section (after the existing `@State private var subscriptionLeadDays: Int = 3` line), add:

```swift
@State private var selectedEventType: FamilyEventType = .other
@State private var isAllDay = true
@State private var eventReminderDaysBefore: Int = 0
```

> Note: the event date reuses the existing `@State private var dueDate` (already present, defaults to 7 days from now). No new date var needed.

- [ ] **Step 3: Add `.event` to `titlePlaceholder`**

Find the `titlePlaceholder` computed property:

```swift
private var titlePlaceholder: String {
    switch selectedType {
    case .reminder:     return "e.g. Car insurance renewal"
    case .subscription: return "e.g. Netflix"
    case .document:     return "e.g. Boiler warranty"
    case .appliance:    return "e.g. Washing machine"
    }
}
```

Replace with:

```swift
private var titlePlaceholder: String {
    switch selectedType {
    case .reminder:     return "e.g. Car insurance renewal"
    case .subscription: return "e.g. Netflix"
    case .document:     return "e.g. Boiler warranty"
    case .appliance:    return "e.g. Washing machine"
    case .event:        return "e.g. Christmas Dinner"
    }
}
```

- [ ] **Step 4: Add `eventFields` computed property**

Add the following `private var eventFields` to `AddItemView`, alongside the other `*Fields` computed properties:

```swift
@ViewBuilder
private var eventFields: some View {
    FormField(label: "Event Type") {
        Picker("", selection: $selectedEventType) {
            ForEach(FamilyEventType.allCases, id: \.self) { type in
                Label(type.rawValue, systemImage: type.icon).tag(type)
            }
        }
        .pickerStyle(.menu)
        .tint(Color.laNavy)
    }

    FormField(label: "Date") {
        DatePicker("", selection: $dueDate, displayedComponents: .date)
            .labelsHidden()
            .tint(Color.laNavy)
    }

    FormField(label: "All Day") {
        Toggle("", isOn: $isAllDay)
            .labelsHidden()
            .tint(Color.laNavy)
    }

    FormField(label: "Remind Me") {
        Picker("", selection: $eventReminderDaysBefore) {
            Text("No reminder").tag(0)
            Text("1 day before").tag(1)
            Text("3 days before").tag(3)
            Text("1 week before").tag(7)
        }
        .pickerStyle(.menu)
        .tint(Color.laNavy)
    }
}
```

- [ ] **Step 5: Add `.event` branch to `formFields` switch**

In `formFields`, find the switch statement:

```swift
switch selectedType {
case .reminder:
    reminderFields
case .subscription:
    subscriptionFields
case .document:
    documentFields
case .appliance:
    applianceFields
}
```

Replace with:

```swift
switch selectedType {
case .reminder:
    reminderFields
case .subscription:
    subscriptionFields
case .document:
    documentFields
case .appliance:
    applianceFields
case .event:
    eventFields
}
```

- [ ] **Step 6: Add `.event` branch to `save()`**

In `save()`, find the switch statement (which currently has `.reminder`, `.subscription`, `.document`, `.appliance` branches and ends with `dismiss()`). Add the `.event` branch:

```swift
case .event:
    let event = FamilyEvent(
        title: trimmedTitle,
        eventDate: dueDate,
        eventType: selectedEventType,
        notes: notes,
        isAllDay: isAllDay,
        reminderDaysBefore: eventReminderDaysBefore,
        colorHex: selectedEventType.defaultColorHex,
        familyMemberId: ownerId
    )
    context.insert(event)
    try? context.save()
    WidgetCenter.shared.reloadAllTimelines()
    LALog("[AddItemView] Event saved — '\(trimmedTitle)', type: \(selectedEventType.rawValue), date: \(dueDate)")
```

> `WidgetCenter` is already imported if Task 10 of Plan B has been completed. If not, add `import WidgetKit` at the top of the file first.

- [ ] **Step 7: Build to confirm no compilation errors**

```bash
xcodebuild -scheme "Life Admin" -destination "platform=iOS Simulator,name=iPhone 16" build 2>&1 | grep -E "error:|Build succeeded"
```

Expected: `Build succeeded`

- [ ] **Step 8: Commit**

```bash
git add "Life Admin/Views/AddItemView.swift"
git commit -m "$(cat <<'EOF'
feat: add Event type to AddItemView for quick event creation from Dashboard

Users can now create family calendar events from the + button on any tab,
not just from the Family page. Uses the same FamilyEvent model.

Co-Authored-By: Claude Sonnet 4.6 <noreply@anthropic.com>
EOF
)"
```

---

## Self-Review

**Spec coverage:**
- ✅ "Event" appears as a 5th tab in the type picker
- ✅ Event Type picker (all `FamilyEventType` cases)
- ✅ Date picker (reuses `dueDate`)
- ✅ All Day toggle
- ✅ Remind Me picker (0 / 1 / 3 / 7 days before)
- ✅ Family member "Owner/For" picker (shared field already present)
- ✅ Notes field (shared field already present)
- ✅ Saves `FamilyEvent` to SwiftData context
- ✅ Reloads widget timelines after save
- ✅ No notification scheduling (matches `AddFamilyEventView` behaviour)
