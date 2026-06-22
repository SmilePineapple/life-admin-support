# Bug Fixes & Design Polish Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Fix all design-system violations, logic bugs, and UX regressions identified in the app audit — everything that degrades polish without being a hard App Store blocker.

**Architecture:** All fixes are localised to existing files. No new files needed. Design tokens come from `DesignSystem.swift` (`LAFont`, `LAColors`, `LASpacing`, `LARadius`, `Color.laNavy`, etc.). Month calculations use `Calendar.dateComponents([.month],...)` instead of integer division. Widget timelines are refreshed on every save.

**Tech Stack:** SwiftUI, SwiftData, WidgetKit, UserNotifications

---

## File Map

| File | Action | Responsibility |
|------|--------|----------------|
| `Life Admin/Views/ProfileView.swift` | **Modify** | Fix QR code resolution (×2); remove dead `lifeAreasSection` |
| `Life Admin/Views/DocumentDetailView.swift` | **Modify** | Fix `ApplianceDetailView.applianceDetails` design violations |
| `Life Admin/Views/FamilyView.swift` | **Modify** | Remove local `Urgency` enum; fix birthday next-year logic |
| `Life Admin/Views/DashboardView.swift` | **Modify** | Fix hero animation memory leak; make `greetingFormatter` static |
| `Life Admin/NotificationEngine.swift` | **Modify** | Fix hardcoded `£` symbol — read currency from UserDefaults |
| `Life Admin/Models.swift` | **Modify** | Fix month approximation in `expiryLabel` (3 occurrences) |
| `Life Admin/Views/AddItemView.swift` | **Modify** | Reload widget timelines after every save |

---

### Task 1: Fix QR code resolution in `ProfileView`

**Files:**
- Modify: `Life Admin/Views/ProfileView.swift:1394-1406` and `:1623-1635`

The bug: `CIQRCodeGenerator` outputs a ~33×33pt image. Without scaling, `createCGImage` renders it blurry and tiny even inside a `.scaledToFit()` frame.

- [ ] **Step 1: Replace the first `generateQRCode` function (line ~1394)**

Find this function in `Life Admin/Views/ProfileView.swift`:

```swift
func generateQRCode(from string: String) -> Image {
    let context = CIContext()
    let filter = CIFilter(name: "CIQRCodeGenerator")!
    filter.setValue(Data(string.utf8), forKey: "inputMessage")
    filter.setValue("L", forKey: "inputCorrectionLevel")

    if let outputImage = filter.outputImage,
       let cgImage = context.createCGImage(outputImage, from: outputImage.extent) {
        return Image(decorative: cgImage, scale: 1)
    }

    return Image(systemName: "xmark.circle")
}
```

Replace it with:

```swift
func generateQRCode(from string: String) -> Image {
    let context = CIContext()
    guard let filter = CIFilter(name: "CIQRCodeGenerator") else { return Image(systemName: "xmark.circle") }
    filter.setValue(Data(string.utf8), forKey: "inputMessage")
    filter.setValue("L", forKey: "inputCorrectionLevel")
    guard let outputImage = filter.outputImage else { return Image(systemName: "xmark.circle") }
    let scaled = outputImage.transformed(by: CGAffineTransform(scaleX: 10, y: 10))
    guard let cgImage = context.createCGImage(scaled, from: scaled.extent) else { return Image(systemName: "xmark.circle") }
    return Image(decorative: cgImage, scale: 1)
}
```

- [ ] **Step 2: Replace the second (identical) `generateQRCode` function (line ~1623)**

Apply the same replacement to the second occurrence. Use the same code block as Step 1.

- [ ] **Step 3: Build to confirm no compilation errors**

```bash
xcodebuild -scheme "Life Admin" -destination "platform=iOS Simulator,name=iPhone 16" build 2>&1 | grep -E "error:|Build succeeded"
```

Expected: `Build succeeded`

- [ ] **Step 4: Commit**

```bash
git add "Life Admin/Views/ProfileView.swift"
git commit -m "$(cat <<'EOF'
fix: upscale QR code by 10x before CGImage creation to prevent blurry render

CIQRCodeGenerator output is ~33pt; transforming before createCGImage
produces a crisp, scannable code at all display sizes.

Co-Authored-By: Claude Sonnet 4.6 <noreply@anthropic.com>
EOF
)"
```

---

### Task 2: Fix `ApplianceDetailView.applianceDetails` design violations

**Files:**
- Modify: `Life Admin/Views/DocumentDetailView.swift:514-543` (`applianceDetails` computed property)
- Modify: `Life Admin/Views/DocumentDetailView.swift:718-725` (attachment `PhotosPicker` label)

Lines 524–538 use `Color.secondary`, `Color.blue`, `Color.primary`, raw `.font(.system(...))`, `.padding(8)`, and `.cornerRadius(8)` — all outside the LA design system.

- [ ] **Step 1: Replace the attachment block inside `applianceDetails` (lines ~524–538)**

Find this block inside `applianceDetails`:

```swift
if let attachmentData = appliance.attachmentData, !attachmentData.isEmpty {
    VStack(alignment: .leading, spacing: 8) {
        Text("Manual/Attachment")
            .font(.system(size: 12, weight: .semibold))
            .foregroundStyle(Color.secondary)
        HStack {
            Image(systemName: "doc.fill")
                .foregroundStyle(Color.blue)
            Text(appliance.attachmentFilename.isEmpty ? "Attachment" : appliance.attachmentFilename)
                .font(.system(size: 11))
                .foregroundStyle(Color.primary)
        }
        .padding(8)
        .background(Color.blue.opacity(0.1))
        .cornerRadius(8)
    }
    .padding(.horizontal, 20)
}
```

Replace with:

```swift
if let attachmentData = appliance.attachmentData, !attachmentData.isEmpty {
    VStack(alignment: .leading, spacing: LASpacing.xs) {
        Text("Manual/Attachment")
            .font(LAFont.caption(12))
            .foregroundStyle(Color.laSecondary)
        HStack {
            Image(systemName: "doc.fill")
                .foregroundStyle(Color.laNavy)
            Text(appliance.attachmentFilename.isEmpty ? "Attachment" : appliance.attachmentFilename)
                .font(LAFont.micro(11))
                .foregroundStyle(Color.laPrimary)
        }
        .padding(LASpacing.sm)
        .background(Color.laNavy.opacity(0.08))
        .clipShape(RoundedRectangle(cornerRadius: LARadius.sm, style: .continuous))
    }
    .padding(.horizontal, LASpacing.lg)
}
```

- [ ] **Step 2: Fix the attachment `PhotosPicker` label (line ~722)**

Find this in `DocumentDetailView`:

```swift
Image(systemName: attachmentData == nil ? "doc.badge.plus" : "doc.fill")
    .foregroundStyle(Color.blue)
```

Replace with:

```swift
Image(systemName: attachmentData == nil ? "doc.badge.plus" : "doc.fill")
    .foregroundStyle(Color.laNavy)
```

- [ ] **Step 3: Build to confirm no compilation errors**

```bash
xcodebuild -scheme "Life Admin" -destination "platform=iOS Simulator,name=iPhone 16" build 2>&1 | grep -E "error:|Build succeeded"
```

Expected: `Build succeeded`

- [ ] **Step 4: Commit**

```bash
git add "Life Admin/Views/DocumentDetailView.swift"
git commit -m "$(cat <<'EOF'
fix: replace system colors and fonts in ApplianceDetailView with LA design tokens

Co-Authored-By: Claude Sonnet 4.6 <noreply@anthropic.com>
EOF
)"
```

---

### Task 3: Remove local `Urgency` enum from `FamilyView`, use `UrgencyLevel`

**Files:**
- Modify: `Life Admin/Views/FamilyView.swift:433-448` (delete local `Urgency` enum)
- Modify: `Life Admin/Views/FamilyView.swift` (`FamilyTimelineEventRow.urgency` property and callers)

The local `Urgency` enum uses `Color.red`, `Color.orange`, `Color.gray` — these violate the "no harsh reds" design principle. `UrgencyLevel` in `Models.swift` uses the correct design tokens.

- [ ] **Step 1: Delete the local `Urgency` enum**

In `Life Admin/Views/FamilyView.swift`, delete the entire `enum Urgency` block (lines 433–448):

```swift
enum Urgency {
    case urgent
    case soon
    case normal

    var color: Color {
        switch self {
        case .urgent: return Color.red
        case .soon: return Color.orange
        case .normal: return Color.gray
        }
    }
}
```

- [ ] **Step 2: Update `FamilyTimelineEventRow.urgency` to return `UrgencyLevel`**

Find the `urgency` computed property in `FamilyTimelineEventRow`:

```swift
private var urgency: Urgency {
    if daysUntil <= 7 { return .urgent }
    if daysUntil <= 30 { return .soon }
    return .normal
}
```

Replace with:

```swift
private var urgency: UrgencyLevel {
    if daysUntil <= 7 { return .near }
    if daysUntil <= 30 { return .soon }
    return .calm
}
```

The `.color` property on `UrgencyLevel` already returns LA design tokens (`Color(hex: "7A9E7E")`, `Color(hex: "D4956A")`, `Color(hex: "C47B5A")`). No changes needed at the call site — `.foregroundStyle(urgency.color)` continues to work.

- [ ] **Step 3: Build to confirm no compilation errors**

```bash
xcodebuild -scheme "Life Admin" -destination "platform=iOS Simulator,name=iPhone 16" build 2>&1 | grep -E "error:|Build succeeded"
```

Expected: `Build succeeded`

- [ ] **Step 4: Commit**

```bash
git add "Life Admin/Views/FamilyView.swift"
git commit -m "$(cat <<'EOF'
fix: remove local Urgency enum in FamilyView, use UrgencyLevel design tokens

Eliminates Color.red/orange/gray violations from the timeline event row.

Co-Authored-By: Claude Sonnet 4.6 <noreply@anthropic.com>
EOF
)"
```

---

### Task 4: Remove dead `lifeAreasSection` from `ProfileView`

**Files:**
- Modify: `Life Admin/Views/ProfileView.swift:461`

`lifeAreasSection` is a computed property that is never called from `body`. Dead code increases cognitive overhead.

- [ ] **Step 1: Find and confirm the property is dead**

```bash
grep -n "lifeAreasSection" "Life Admin/Views/ProfileView.swift"
```

Expected: one definition line and zero call-site lines. If it appears in `body`, stop — it is not dead and should not be deleted.

- [ ] **Step 2: Delete the `lifeAreasSection` computed property**

In `Life Admin/Views/ProfileView.swift`, delete the entire `private var lifeAreasSection: some View { ... }` block starting at line 461.

- [ ] **Step 3: Build to confirm no compilation errors**

```bash
xcodebuild -scheme "Life Admin" -destination "platform=iOS Simulator,name=iPhone 16" build 2>&1 | grep -E "error:|Build succeeded"
```

Expected: `Build succeeded`

- [ ] **Step 4: Commit**

```bash
git add "Life Admin/Views/ProfileView.swift"
git commit -m "$(cat <<'EOF'
refactor: remove dead lifeAreasSection computed property from ProfileView

Co-Authored-By: Claude Sonnet 4.6 <noreply@anthropic.com>
EOF
)"
```

---

### Task 5: Fix hero animation memory leak in `DashboardView`

**Files:**
- Modify: `Life Admin/Views/DashboardView.swift:105-107`

The bug: every time `DashboardView` appears (e.g. tab switch), `.onAppear` starts a **new** `repeatForever` animation without cancelling the previous one. Each animation holds a timer, leaking memory and causing visual glitches.

- [ ] **Step 1: Add a guard flag to prevent re-triggering the animation**

In `Life Admin/Views/DashboardView.swift`, in the `@State` properties section (near `@State private var animateHero = false`), add:

```swift
@State private var heroAnimationStarted = false
```

- [ ] **Step 2: Update the `.onAppear` handler (line ~105)**

Find:

```swift
.onAppear {
    guard !reduceMotion else { return }
    withAnimation(.easeInOut(duration: 1.6).repeatForever(autoreverses: true)) { animateHero = true }
}
```

Replace with:

```swift
.onAppear {
    guard !reduceMotion, !heroAnimationStarted else { return }
    heroAnimationStarted = true
    withAnimation(.easeInOut(duration: 1.6).repeatForever(autoreverses: true)) { animateHero = true }
}
```

- [ ] **Step 3: Build to confirm no compilation errors**

```bash
xcodebuild -scheme "Life Admin" -destination "platform=iOS Simulator,name=iPhone 16" build 2>&1 | grep -E "error:|Build succeeded"
```

Expected: `Build succeeded`

- [ ] **Step 4: Commit**

```bash
git add "Life Admin/Views/DashboardView.swift"
git commit -m "$(cat <<'EOF'
fix: guard hero animation start flag to prevent repeated timer leak on re-appear

withAnimation repeatForever was called on every tab switch, stacking timers.

Co-Authored-By: Claude Sonnet 4.6 <noreply@anthropic.com>
EOF
)"
```

---

### Task 6: Make `greetingFormatter` a static constant in `DashboardView`

**Files:**
- Modify: `Life Admin/Views/DashboardView.swift:210-215`

The bug: `greetingText` creates a new `DateFormatter` instance on every single render pass. `DateFormatter` is expensive to allocate.

- [ ] **Step 1: Replace the instance `DateFormatter` in `greetingText` with a static one**

In `Life Admin/Views/DashboardView.swift`, find:

```swift
private var greetingText: String {
    let f = DateFormatter()
    f.dateFormat = "EEEE, d MMMM"
    return f.string(from: Date())
}
```

Replace with:

```swift
private static let greetingFormatter: DateFormatter = {
    let f = DateFormatter()
    f.dateFormat = "EEEE, d MMMM"
    return f
}()

private var greetingText: String {
    Self.greetingFormatter.string(from: Date())
}
```

- [ ] **Step 2: Build to confirm no compilation errors**

```bash
xcodebuild -scheme "Life Admin" -destination "platform=iOS Simulator,name=iPhone 16" build 2>&1 | grep -E "error:|Build succeeded"
```

Expected: `Build succeeded`

- [ ] **Step 3: Commit**

```bash
git add "Life Admin/Views/DashboardView.swift"
git commit -m "$(cat <<'EOF'
perf: make greetingFormatter a static let to avoid DateFormatter allocation per render

Co-Authored-By: Claude Sonnet 4.6 <noreply@anthropic.com>
EOF
)"
```

---

### Task 7: Fix hardcoded `£` symbol in `NotificationEngine.scheduleSubscription`

**Files:**
- Modify: `Life Admin/NotificationEngine.swift:144`

The bug: `sub.costLabel` (no-arg form) always formats with `£`, regardless of the user's chosen currency stored under `"defaultCurrency"` in `UserDefaults.standard`.

- [ ] **Step 1: Replace the notification body in `scheduleSubscription` (line ~144)**

In `Life Admin/NotificationEngine.swift`, find:

```swift
content.body = "\(sub.costLabel) — renewing in \(effectiveLead) days. Open Life Admin to review."
```

Replace with:

```swift
let currencyCode = UserDefaults.standard.string(forKey: "defaultCurrency") ?? "GBP"
let currency = Currency(rawValue: currencyCode) ?? .GBP
content.body = "\(sub.costLabel(currency: currency)) — renewing in \(effectiveLead) days. Open Life Admin to review."
```

- [ ] **Step 2: Build to confirm no compilation errors**

```bash
xcodebuild -scheme "Life Admin" -destination "platform=iOS Simulator,name=iPhone 16" build 2>&1 | grep -E "error:|Build succeeded"
```

Expected: `Build succeeded`

- [ ] **Step 3: Commit**

```bash
git add "Life Admin/NotificationEngine.swift"
git commit -m "$(cat <<'EOF'
fix: read user currency from UserDefaults in subscription renewal notification

Hardcoded £ was shown regardless of the user's currency setting.

Co-Authored-By: Claude Sonnet 4.6 <noreply@anthropic.com>
EOF
)"
```

---

### Task 8: Fix birthday next-year fallback in `FamilyView`

**Files:**
- Modify: `Life Admin/Views/FamilyView.swift:38-49`

The bug: when a family member's birthday has already passed this year, the timeline drops it entirely instead of showing next year's date.

- [ ] **Step 1: Replace the birthday date selection block (lines ~38–49)**

In `Life Admin/Views/FamilyView.swift`, find:

```swift
if let thisYearBirthday = calendar.date(from: dateComponents) {
    if thisYearBirthday >= now {
        timelineEvents.append(FamilyTimelineEvent(
            id: UUID(),
            title: "\(member.name)'s Birthday",
            date: thisYearBirthday,
            type: .birthday,
            memberName: member.name,
            memberEmoji: member.emoji,
            memberColor: member.color
        ))
    }
}
```

Replace with:

```swift
if let thisYearBirthday = calendar.date(from: dateComponents) {
    let birthdayDate: Date
    if thisYearBirthday >= calendar.startOfDay(for: now) {
        birthdayDate = thisYearBirthday
    } else {
        var nextYearComponents = dateComponents
        nextYearComponents.year = calendar.component(.year, from: now) + 1
        birthdayDate = calendar.date(from: nextYearComponents) ?? thisYearBirthday
    }
    timelineEvents.append(FamilyTimelineEvent(
        id: UUID(),
        title: "\(member.name)'s Birthday",
        date: birthdayDate,
        type: .birthday,
        memberName: member.name,
        memberEmoji: member.emoji,
        memberColor: member.color
    ))
}
```

- [ ] **Step 2: Build to confirm no compilation errors**

```bash
xcodebuild -scheme "Life Admin" -destination "platform=iOS Simulator,name=iPhone 16" build 2>&1 | grep -E "error:|Build succeeded"
```

Expected: `Build succeeded`

- [ ] **Step 3: Commit**

```bash
git add "Life Admin/Views/FamilyView.swift"
git commit -m "$(cat <<'EOF'
fix: show next year's birthday when current year's has already passed

Previously the birthday disappeared from the timeline entirely after the date.

Co-Authored-By: Claude Sonnet 4.6 <noreply@anthropic.com>
EOF
)"
```

---

### Task 9: Fix rough month approximation in `Models.swift`

**Files:**
- Modify: `Life Admin/Models.swift:388` (`DocumentItem.expiryLabel`)
- Modify: `Life Admin/Models.swift:476` (`SubscriptionItem.expiryLabel`)
- Modify: `Life Admin/Models.swift:526` (`ApplianceItem.warrantyStatus`)

The bug: all three use integer division `days / 30` for month display. A 59-day span shows "1mo" instead of "1mo"; a 61-day span shows "2mo". `Calendar.dateComponents([.month],...)` is accurate and handles variable-length months.

- [ ] **Step 1: Fix `DocumentItem.expiryLabel` (line ~388)**

In `Life Admin/Models.swift`, find (inside `DocumentItem.expiryLabel`):

```swift
let months = days / 30
return "Expires in \(months)mo"
```

Replace with:

```swift
let months = Calendar.current.dateComponents([.month], from: Date(), to: expiry).month ?? 1
return "Expires in \(months)mo"
```

- [ ] **Step 2: Fix `SubscriptionItem.expiryLabel` (line ~476)**

Find (inside `SubscriptionItem.expiryLabel` or equivalent):

```swift
let months = days / 30
return "Ends in \(months)mo"
```

Replace with:

```swift
let months = Calendar.current.dateComponents([.month], from: Date(), to: expiry).month ?? 1
return "Ends in \(months)mo"
```

- [ ] **Step 3: Fix `ApplianceItem.warrantyStatus` (line ~526)**

Find:

```swift
let months = days / 30
if months < 1 { return "Warranty ends in \(days)d" }
return "Warranty: \(months)mo left"
```

Replace with:

```swift
let months = Calendar.current.dateComponents([.month], from: Date(), to: expiry).month ?? 0
if months < 1 { return "Warranty ends in \(days)d" }
return "Warranty: \(months)mo left"
```

- [ ] **Step 4: Build to confirm no compilation errors**

```bash
xcodebuild -scheme "Life Admin" -destination "platform=iOS Simulator,name=iPhone 16" build 2>&1 | grep -E "error:|Build succeeded"
```

Expected: `Build succeeded`

- [ ] **Step 5: Commit**

```bash
git add "Life Admin/Models.swift"
git commit -m "$(cat <<'EOF'
fix: use Calendar.dateComponents([.month]) for month display, not days/30 approximation

Co-Authored-By: Claude Sonnet 4.6 <noreply@anthropic.com>
EOF
)"
```

---

### Task 10: Reload widget timelines after every save in `AddItemView`

**Files:**
- Modify: `Life Admin/Views/AddItemView.swift`

The bug: widgets can show stale data for up to 1 hour after a new item is added. `WidgetCenter.shared.reloadAllTimelines()` forces an immediate refresh.

- [ ] **Step 1: Add `import WidgetKit` to `AddItemView.swift`**

In `Life Admin/Views/AddItemView.swift`, the imports currently are:

```swift
import SwiftUI
import SwiftData
```

Add after them:

```swift
import WidgetKit
```

- [ ] **Step 2: Add `WidgetCenter.shared.reloadAllTimelines()` after every `try? context.save()` in `save()`**

In `Life Admin/Views/AddItemView.swift`, the `save()` function has four branches (reminder, subscription, document, appliance). In each branch, the last call before `LALog(...)` is `try? context.save()`. Add the widget reload call after each one.

For the reminder branch (line ~398):

```swift
context.insert(item)
try? context.save()
WidgetCenter.shared.reloadAllTimelines()
NotificationEngine.shared.scheduleReminder(item)
```

For the subscription branch (line ~407):

```swift
context.insert(sub)
try? context.save()
WidgetCenter.shared.reloadAllTimelines()
NotificationEngine.shared.scheduleSubscription(sub)
```

For the document branch (line ~420):

```swift
context.insert(doc)
try? context.save()
WidgetCenter.shared.reloadAllTimelines()
if docHasExpiry { NotificationEngine.shared.scheduleDocumentExpiry(doc) }
```

For the appliance branch (line ~431):

```swift
context.insert(appliance)
try? context.save()
WidgetCenter.shared.reloadAllTimelines()
if applianceHasWarranty { NotificationEngine.shared.scheduleApplianceWarranty(appliance) }
```

- [ ] **Step 3: Build to confirm no compilation errors**

```bash
xcodebuild -scheme "Life Admin" -destination "platform=iOS Simulator,name=iPhone 16" build 2>&1 | grep -E "error:|Build succeeded"
```

Expected: `Build succeeded`

- [ ] **Step 4: Commit**

```bash
git add "Life Admin/Views/AddItemView.swift"
git commit -m "$(cat <<'EOF'
fix: reload all widget timelines immediately after saving any new item

Previously widgets could show stale data for up to 60 minutes after adding.

Co-Authored-By: Claude Sonnet 4.6 <noreply@anthropic.com>
EOF
)"
```

---

## Self-Review

**Spec coverage:**
- ✅ QR code blurry/tiny — Task 1
- ✅ `ApplianceDetailView` design violations — Task 2
- ✅ Local `Urgency` enum with harsh colors — Task 3
- ✅ Dead `lifeAreasSection` — Task 4
- ✅ Hero animation memory leak — Task 5
- ✅ `DateFormatter` per-render allocation — Task 6
- ✅ Hardcoded `£` in notifications — Task 7
- ✅ Birthday disappears after date passes — Task 8
- ✅ Month approximation `days / 30` — Task 9
- ✅ Widgets stale after save — Task 10

**Not included (already covered elsewhere):**
- Free-tier limit enforcement → Plan A (Task 4)
- Version string → Plan A (Task 6)
