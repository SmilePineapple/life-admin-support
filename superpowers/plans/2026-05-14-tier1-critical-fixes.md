# Tier 1 Critical Fixes — Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Fix 11 critical bugs and missing wires that make core app features non-functional — purchases, notifications, document forms, deep links, and notification routing.

**Architecture:** All fixes are surgical — edit only the minimal code needed to make each feature work. No new abstractions, no structural refactors. Follow the existing LA design system (`LAFont`, `LAColors`, `LASpacing`, `LARadius`) throughout.

**Tech Stack:** SwiftUI, SwiftData, StoreKit 2 (`ObservableObject`), UserNotifications, `UNUserNotificationCenterDelegate`, `UIApplicationDelegateAdaptor`, `SKStoreReviewController`

---

## File Map

| Task | Files Modified |
|------|---------------|
| 1 | `Life Admin/Life_AdminApp.swift` |
| 2 | `Life Admin/Views/ProfileView.swift` (PremiumSheet, PremiumPriceButton) |
| 3 | `Life Admin/Views/ProfileView.swift` (CreateHouseholdSheet, JoinHouseholdSheet, HouseholdInviteQRCodeView) |
| 4 | `Life Admin/Views/DocumentsView.swift` (DocumentCard) |
| 5 | `Life Admin/Views/AddItemView.swift` (documentFields, save()) |
| 6 | `Life Admin/Views/AddItemView.swift` (applianceFields, save()) |
| 7 | `Life Admin/NotificationEngine.swift` |
| 8 | `Life Admin/Views/ProfileView.swift` (Support section) |
| 9 | `Info.plist`, `Life Admin/Life_AdminApp.swift`, `Life Admin/ContentView.swift` |
| 10 | `Life Admin/Life_AdminApp.swift` (AppDelegate) |
| 11 | `Life Admin/DesignSystem.swift` + all Swift files (find/replace) |

---

### Task 1: Create & inject StoreKitManager

**Files:**
- Modify: `Life Admin/Life_AdminApp.swift`

`StoreKitManager` is `ObservableObject` (not a singleton). It requires a `ModelContext` and must be created in `Life_AdminApp`, then injected as an environment object. Currently it is never created — the premium purchase sheet cannot work.

- [ ] **Step 1: Add `@StateObject` and inject via `.environmentObject`**

Open `Life Admin/Life_AdminApp.swift`. The struct has no `@StateObject` for `StoreKitManager`. Add it and inject it into both `ContentView` and `OnboardingView`.

Replace the entire `var body: some Scene` block with:

```swift
var body: some Scene {
    WindowGroup {
        if hasCompletedOnboarding {
            ContentView()
                .task { await scheduleNotificationsOnLaunch() }
                .environmentObject(StoreKitManager(modelContext: container.mainContext))
        } else {
            OnboardingView(hasCompletedOnboarding: $hasCompletedOnboarding)
                .environmentObject(StoreKitManager(modelContext: container.mainContext))
        }
    }
    .modelContainer(container)
}
```

Wait — `.environmentObject` called inline on `WindowGroup` content is fine but creating the manager inline means a new instance every render. Use a stored property instead.

The `Life_AdminApp` struct currently holds `let container: ModelContainer`. Add a `@StateObject` is not available on `App` — use a lazy stored property with `nonisolated(unsafe)` or create it in `init`.

Add to `Life_AdminApp` just before `init()`:

```swift
private var storeKitManager: StoreKitManager?
```

Then at the end of `init()`, after the `seedIfNeeded` call, add:

```swift
storeKitManager = StoreKitManager(modelContext: container.mainContext)
```

Then update `var body: some Scene`:

```swift
var body: some Scene {
    WindowGroup {
        if hasCompletedOnboarding {
            ContentView()
                .task { await scheduleNotificationsOnLaunch() }
                .environmentObject(storeKitManager!)
        } else {
            OnboardingView(hasCompletedOnboarding: $hasCompletedOnboarding)
                .environmentObject(storeKitManager!)
        }
    }
    .modelContainer(container)
}
```

- [ ] **Step 2: Build and confirm no compile errors**

Open Xcode. `⌘B`. Expected: builds cleanly. If `storeKitManager!` force-unwrap is flagged, it is safe — it is always set in `init()` before `body` is ever accessed.

- [ ] **Step 3: Commit**

```bash
git add "Life Admin/Life_AdminApp.swift"
git commit -m "feat: create and inject StoreKitManager from app entry point"
```

---

### Task 2: Wire premium purchase buttons

**Files:**
- Modify: `Life Admin/Views/ProfileView.swift` (lines 830–934)

`PremiumPriceButton` at line 902 has `Button {} label:` — the action closure is empty. `PremiumSheet` has no `@EnvironmentObject` for `StoreKitManager`. Tapping either price button does nothing.

- [ ] **Step 1: Add `action` parameter to `PremiumPriceButton`**

Find `struct PremiumPriceButton` (around line 896). Replace the entire struct with:

```swift
struct PremiumPriceButton: View {
    let title: String
    let subtitle: String
    let isRecommended: Bool
    let action: () -> Void

    var body: some View {
        Button(action: action) {
            HStack {
                VStack(alignment: .leading, spacing: 2) {
                    Text(title)
                        .font(LAFont.heading(16))
                        .foregroundStyle(isRecommended ? .white : Color.laNavy)
                    Text(subtitle)
                        .font(LAFont.caption(13))
                        .foregroundStyle(isRecommended ? .white.opacity(0.75) : Color.laSecondary)
                }
                Spacer()
                if isRecommended {
                    Text("Best Value")
                        .font(LAFont.micro(11))
                        .foregroundStyle(Color.laNavy)
                        .padding(.horizontal, 8)
                        .padding(.vertical, 4)
                        .background(Capsule().fill(.white.opacity(0.9)))
                }
            }
            .padding(LASpacing.lg)
            .background(
                RoundedRectangle(cornerRadius: LARadius.md, style: .continuous)
                    .fill(isRecommended
                        ? AnyShapeStyle(LinearGradient(colors: [Color.laNavy, Color.laSlate], startPoint: .leading, endPoint: .trailing))
                        : AnyShapeStyle(Color.laNavy.opacity(0.08))
                    )
                    .shadow(color: isRecommended ? Color.laNavy.opacity(0.3) : .clear, radius: 10, x: 0, y: 4)
            )
        }
        .buttonStyle(.plain)
    }
}
```

- [ ] **Step 2: Wire `PremiumSheet` to use `StoreKitManager`**

Find `struct PremiumSheet: View` (around line 830). Replace the entire struct with:

```swift
struct PremiumSheet: View {
    @Environment(\.dismiss) private var dismiss
    @EnvironmentObject private var storeKit: StoreKitManager

    private let features = [
        ("Unlimited reminders & documents", "infinity"),
        ("Family sharing & shared household", "person.2.fill"),
        ("Smart recurring reminders", "arrow.clockwise.circle.fill"),
        ("iCloud sync across all devices", "icloud.fill"),
        ("Premium widgets", "rectangle.3.group.fill"),
        ("Document scanning", "doc.viewfinder.fill"),
    ]

    var body: some View {
        ScrollView {
            VStack(spacing: LASpacing.xl) {
                VStack(spacing: LASpacing.sm) {
                    Image(systemName: "sparkles")
                        .font(.system(size: 36, weight: .semibold))
                        .foregroundStyle(
                            LinearGradient(colors: [Color.laNavy, Color.laSlate], startPoint: .top, endPoint: .bottom)
                        )
                    Text("Life Admin Premium")
                        .font(LAFont.display(28))
                    Text("Everything under control.")
                        .font(LAFont.body(16))
                        .foregroundStyle(Color.laSecondary)
                }
                .padding(.top, LASpacing.xl)

                VStack(spacing: LASpacing.sm) {
                    ForEach(features, id: \.0) { feature, icon in
                        HStack(spacing: LASpacing.md) {
                            Image(systemName: icon)
                                .font(.system(size: 16, weight: .semibold))
                                .foregroundStyle(Color.laNavy)
                                .frame(width: 24)
                            Text(feature)
                                .font(LAFont.body(15))
                            Spacer()
                        }
                    }
                }
                .padding(LASpacing.lg)
                .background(
                    RoundedRectangle(cornerRadius: LARadius.lg, style: .continuous)
                        .fill(Color.laNavy.opacity(0.05))
                )
                .padding(.horizontal, LASpacing.lg)

                if storeKit.isLoading {
                    ProgressView()
                        .tint(Color.laNavy)
                }

                VStack(spacing: LASpacing.md) {
                    PremiumPriceButton(
                        title: storeKit.premiumMonthlyProduct?.displayPrice.map { "\($0) / month" } ?? "£2.99 / month",
                        subtitle: "Billed monthly",
                        isRecommended: false
                    ) {
                        guard let product = storeKit.premiumMonthlyProduct else { return }
                        Task { try? await storeKit.purchase(product) }
                    }
                    PremiumPriceButton(
                        title: storeKit.premiumYearlyProduct?.displayPrice.map { "\($0) / year" } ?? "£24.99 / year",
                        subtitle: "Save 30% · Best value",
                        isRecommended: true
                    ) {
                        guard let product = storeKit.premiumYearlyProduct else { return }
                        Task { try? await storeKit.purchase(product) }
                    }
                }
                .padding(.horizontal, LASpacing.lg)

                Button {
                    Task { await storeKit.restorePurchases() }
                } label: {
                    Text("Restore Purchases")
                        .font(LAFont.caption(13))
                        .foregroundStyle(Color.laSecondary)
                }

                Button { dismiss() } label: {
                    Text("Maybe later")
                        .font(LAFont.caption(13))
                        .foregroundStyle(Color.laTertiary)
                }
            }
            .padding(.bottom, LASpacing.xxl)
        }
    }
}
```

- [ ] **Step 3: Build and confirm no compile errors**

`⌘B`. If `storeKit.premiumMonthlyProduct?.displayPrice` doesn't compile, `Product.displayPrice` is already a `String` — use the product directly:

```swift
title: storeKit.premiumMonthlyProduct.map { "\($0.displayPrice) / month" } ?? "£2.99 / month",
```

- [ ] **Step 4: Commit**

```bash
git add "Life Admin/Views/ProfileView.swift"
git commit -m "fix: wire StoreKit purchase buttons in PremiumSheet"
```

---

### Task 3: Redesign household sheets to LA design system

**Files:**
- Modify: `Life Admin/Views/ProfileView.swift` (lines 1341–1530)

`CreateHouseholdSheet`, `JoinHouseholdSheet`, and `HouseholdInviteQRCodeView` use system styles (`.blue`, `.borderedProminent`, `.roundedBorder`, `.secondary`) instead of the LA design system. They look jarring compared to every other sheet in the app.

- [ ] **Step 1: Replace `CreateHouseholdSheet`**

Find `struct CreateHouseholdSheet` (line 1341). Replace it with:

```swift
struct CreateHouseholdSheet: View {
    @Binding var householdName: String
    let onCreate: () -> Void
    @Environment(\.colorScheme) private var colorScheme
    @Environment(\.dismiss) private var dismiss

    var body: some View {
        NavigationStack {
            VStack(spacing: LASpacing.xl) {
                VStack(spacing: LASpacing.sm) {
                    ZStack {
                        Circle()
                            .fill(Color.laNavy.opacity(0.1))
                            .frame(width: 72, height: 72)
                        Image(systemName: "house.fill")
                            .font(.system(size: 28, weight: .semibold))
                            .foregroundStyle(Color.laNavy)
                    }
                    Text("Create Household")
                        .font(LAFont.title(22))
                        .foregroundStyle(Color.laPrimary)
                    Text("Share your data with family members")
                        .font(LAFont.body(15))
                        .foregroundStyle(Color.laSecondary)
                        .multilineTextAlignment(.center)
                }
                .padding(.top, LASpacing.md)

                FormField(label: "Name") {
                    TextField("e.g. The Smith Family", text: $householdName)
                        .font(LAFont.body())
                        .autocorrectionDisabled()
                }
                .padding(.horizontal, LASpacing.lg)

                Button {
                    onCreate()
                } label: {
                    Text("Create Household")
                        .font(LAFont.heading(16))
                        .foregroundStyle(.white)
                        .frame(maxWidth: .infinity)
                        .padding(.vertical, 16)
                        .background(
                            RoundedRectangle(cornerRadius: LARadius.md, style: .continuous)
                                .fill(householdName.isEmpty ? Color.laNavy.opacity(0.3) : Color.laNavy)
                        )
                }
                .buttonStyle(.plain)
                .disabled(householdName.isEmpty)
                .padding(.horizontal, LASpacing.lg)

                Spacer()
            }
            .navigationTitle("")
            .navigationBarTitleDisplayMode(.inline)
            .toolbar {
                ToolbarItem(placement: .navigationBarTrailing) {
                    Button("Cancel") { dismiss() }
                        .foregroundStyle(Color.laSecondary)
                }
            }
        }
        .presentationDetents([.medium])
        .presentationDragIndicator(.visible)
    }
}
```

- [ ] **Step 2: Replace `JoinHouseholdSheet`**

Find `struct JoinHouseholdSheet` (line 1387). Replace it with:

```swift
struct JoinHouseholdSheet: View {
    @Binding var joinCode: String
    let onJoin: () -> Void
    @Environment(\.colorScheme) private var colorScheme
    @Environment(\.dismiss) private var dismiss

    var body: some View {
        NavigationStack {
            VStack(spacing: LASpacing.xl) {
                VStack(spacing: LASpacing.sm) {
                    ZStack {
                        Circle()
                            .fill(Color.laSage.opacity(0.15))
                            .frame(width: 72, height: 72)
                        Image(systemName: "arrow.right.circle.fill")
                            .font(.system(size: 28, weight: .semibold))
                            .foregroundStyle(Color.laSage)
                    }
                    Text("Join Household")
                        .font(LAFont.title(22))
                        .foregroundStyle(Color.laPrimary)
                    Text("Enter the 6-character join code")
                        .font(LAFont.body(15))
                        .foregroundStyle(Color.laSecondary)
                }
                .padding(.top, LASpacing.md)

                FormField(label: "Join Code") {
                    TextField("XXXXXX", text: $joinCode)
                        .font(LAFont.heading(16))
                        .textCase(.uppercase)
                        .autocorrectionDisabled()
                        .onChange(of: joinCode) { _, newValue in
                            joinCode = String(newValue.prefix(6)).uppercased()
                        }
                }
                .padding(.horizontal, LASpacing.lg)

                Button {
                    onJoin()
                } label: {
                    Text("Join Household")
                        .font(LAFont.heading(16))
                        .foregroundStyle(.white)
                        .frame(maxWidth: .infinity)
                        .padding(.vertical, 16)
                        .background(
                            RoundedRectangle(cornerRadius: LARadius.md, style: .continuous)
                                .fill(joinCode.count != 6 ? Color.laSage.opacity(0.3) : Color.laSage)
                        )
                }
                .buttonStyle(.plain)
                .disabled(joinCode.count != 6)
                .padding(.horizontal, LASpacing.lg)

                Spacer()
            }
            .navigationTitle("")
            .navigationBarTitleDisplayMode(.inline)
            .toolbar {
                ToolbarItem(placement: .navigationBarTrailing) {
                    Button("Cancel") { dismiss() }
                        .foregroundStyle(Color.laSecondary)
                }
            }
        }
        .presentationDetents([.medium])
        .presentationDragIndicator(.visible)
    }
}
```

- [ ] **Step 3: Replace `HouseholdInviteQRCodeView` header/instructions colours**

Find `struct HouseholdInviteQRCodeView` (line 1437). The QR code generation is fine; only the instruction text and icon colours use `.blue`. Replace every `.foregroundStyle(.blue)` inside the struct with `.foregroundStyle(Color.laNavy)`, and replace `font(.caption)` / `font(.title2.bold())` with LA font tokens.

Find this block (lines ~1474–1506):

```swift
VStack(alignment: .leading, spacing: 12) {
    HStack(spacing: 12) {
        Image(systemName: "1.circle.fill")
            .foregroundStyle(.blue)
        Text("Scan this QR code or enter the join code")
            .font(.caption)
    }
    
    HStack(spacing: 12) {
        Image(systemName: "2.circle.fill")
            .foregroundStyle(.blue)
        Text("Open Life Admin on your family member's device")
            .font(.caption)
    }
    
    HStack(spacing: 12) {
        Image(systemName: "3.circle.fill")
```

Replace with:

```swift
VStack(alignment: .leading, spacing: LASpacing.md) {
    HStack(spacing: LASpacing.md) {
        Image(systemName: "1.circle.fill")
            .foregroundStyle(Color.laNavy)
        Text("Scan this QR code or enter the join code")
            .font(LAFont.body(15))
            .foregroundStyle(Color.laPrimary)
    }
    HStack(spacing: LASpacing.md) {
        Image(systemName: "2.circle.fill")
            .foregroundStyle(Color.laNavy)
        Text("Open Life Admin on your family member's device")
            .font(LAFont.body(15))
            .foregroundStyle(Color.laPrimary)
    }
    HStack(spacing: LASpacing.md) {
        Image(systemName: "3.circle.fill")
```

Then find the remainder of the third instruction and any `.foregroundStyle(.blue)` — replace all with `.foregroundStyle(Color.laNavy)`. Replace any remaining `font(.caption)` with `font(LAFont.body(15))` and `font(.title2.bold())` with `font(LAFont.title(22))`.

- [ ] **Step 4: Build and confirm**

`⌘B`. Expected: compiles cleanly.

- [ ] **Step 5: Commit**

```bash
git add "Life Admin/Views/ProfileView.swift"
git commit -m "fix: apply LA design system to household sheets"
```

---

### Task 4: Show scanned image thumbnail in DocumentCard

**Files:**
- Modify: `Life Admin/Views/DocumentsView.swift` (DocumentCard struct, lines 215–273)

`DocumentCard` never renders `document.imageData` even though `DocumentItem.imageData: Data?` is populated when the user scans a document. The card always shows the category icon, making scanned documents indistinguishable.

- [ ] **Step 1: Replace `DocumentCard` to show thumbnail when imageData exists**

Find `struct DocumentCard: View` (line 215). Replace the entire struct with:

```swift
struct DocumentCard: View {
    let document: DocumentItem
    @Environment(\.colorScheme) private var colorScheme

    var body: some View {
        VStack(alignment: .leading, spacing: 10) {
            if let data = document.imageData, let uiImage = UIImage(data: data) {
                Image(uiImage: uiImage)
                    .resizable()
                    .scaledToFill()
                    .frame(maxWidth: .infinity)
                    .frame(height: 80)
                    .clipped()
                    .clipShape(RoundedRectangle(cornerRadius: LARadius.sm, style: .continuous))
            } else {
                HStack {
                    ZStack {
                        RoundedRectangle(cornerRadius: 10, style: .continuous)
                            .fill(document.category.color.opacity(0.15))
                            .frame(width: 38, height: 38)
                        Image(systemName: document.category.icon)
                            .font(.system(size: 16, weight: .semibold))
                            .foregroundStyle(document.category.color)
                    }
                    Spacer()
                    if let label = document.expiryLabel {
                        Text(label)
                            .font(LAFont.micro(10))
                            .foregroundStyle(Color.urgencySoon)
                            .padding(.horizontal, 6)
                            .padding(.vertical, 3)
                            .background(Capsule().fill(Color.urgencySoon.opacity(0.1)))
                    }
                }
            }

            Text(document.title)
                .font(LAFont.heading(14))
                .foregroundStyle(LAColors.primaryText(colorScheme))
                .lineLimit(2)

            if !document.associatedItemName.isEmpty {
                Text(document.associatedItemName)
                    .font(LAFont.caption(12))
                    .foregroundStyle(Color.laSecondary)
                    .lineLimit(1)
            }

            if !document.tags.isEmpty {
                HStack(spacing: 4) {
                    ForEach(document.tags.prefix(2), id: \.self) { tag in
                        Text(tag)
                            .font(LAFont.micro(10))
                            .foregroundStyle(Color.laSecondary)
                            .padding(.horizontal, 6)
                            .padding(.vertical, 2)
                            .background(Capsule().fill(Color.laSurface))
                    }
                }
            }
        }
        .padding(LASpacing.md)
        .background(
            RoundedRectangle(cornerRadius: LARadius.md, style: .continuous)
                .fill(LAColors.card(colorScheme))
                .shadow(color: .black.opacity(colorScheme == .dark ? 0.2 : 0.055), radius: 10, x: 0, y: 3)
        )
    }
}
```

- [ ] **Step 2: Build and confirm**

`⌘B`. Expected: compiles cleanly.

- [ ] **Step 3: Commit**

```bash
git add "Life Admin/Views/DocumentsView.swift"
git commit -m "fix: show scanned image thumbnail in DocumentCard"
```

---

### Task 5: Complete document form fields in AddItemView

**Files:**
- Modify: `Life Admin/Views/AddItemView.swift`

`documentFields` only shows a category picker. The `DocumentItem` model has `expiryDate: Date?`, `tags: [String]`, and `associatedItemName: String` — none of these can be set when creating a document. The `save()` call for `.document` also never sets them.

- [ ] **Step 1: Add document-specific state variables**

Find the `@State private var docCategory: DocumentCategory = .home` line (around line 54). Add directly below it:

```swift
@State private var docHasExpiry = false
@State private var docExpiryDate = Calendar.current.date(byAdding: .year, value: 1, to: Date()) ?? Date()
@State private var docTagsInput = ""
@State private var docAssociatedItem = ""
```

- [ ] **Step 2: Replace `documentFields` with full form**

Find `private var documentFields: some View` (around line 266). Replace it with:

```swift
private var documentFields: some View {
    Group {
        FormField(label: "Category") {
            Picker("", selection: $docCategory) {
                ForEach(DocumentCategory.allCases, id: \.self) { cat in
                    Label(cat.rawValue, systemImage: cat.icon).tag(cat)
                }
            }
            .pickerStyle(.menu)
            .tint(Color.laNavy)
        }
        FormField(label: "Has Expiry") {
            Toggle("", isOn: $docHasExpiry)
                .labelsHidden()
                .tint(Color.laNavy)
        }
        if docHasExpiry {
            FormField(label: "Expiry Date") {
                DatePicker("", selection: $docExpiryDate, displayedComponents: .date)
                    .labelsHidden()
                    .tint(Color.laNavy)
            }
        }
        FormField(label: "Linked Item") {
            TextField("e.g. Boiler, Car", text: $docAssociatedItem)
                .font(LAFont.body())
        }
        FormField(label: "Tags") {
            TextField("e.g. warranty, insurance", text: $docTagsInput)
                .font(LAFont.body())
                .autocorrectionDisabled()
        }
    }
}
```

- [ ] **Step 3: Update `save()` for `.document` case**

Find the `.document` case in `save()` (around line 315):

```swift
case .document:
    let doc = DocumentItem(title: trimmedTitle, category: docCategory, notes: notes)
    doc.familyMemberId = ownerId
    context.insert(doc)
    try? context.save()
    print("[AddItemView] Document saved — '\(trimmedTitle)', owner: \(ownerName), category: \(docCategory.rawValue)")
```

Replace with:

```swift
case .document:
    let doc = DocumentItem(title: trimmedTitle, category: docCategory, notes: notes)
    doc.familyMemberId = ownerId
    if docHasExpiry { doc.expiryDate = docExpiryDate }
    doc.associatedItemName = docAssociatedItem.trimmingCharacters(in: .whitespaces)
    let rawTags = docTagsInput.components(separatedBy: ",").map { $0.trimmingCharacters(in: .whitespaces) }.filter { !$0.isEmpty }
    doc.tags = rawTags
    context.insert(doc)
    try? context.save()
    if docHasExpiry {
        NotificationEngine.shared.scheduleDocumentExpiry(doc)
    }
    print("[AddItemView] Document saved — '\(trimmedTitle)', expiry: \(String(describing: doc.expiryDate)), tags: \(rawTags)")
```

- [ ] **Step 4: Build and confirm**

`⌘B`. The `scheduleDocumentExpiry` call will fail until Task 7 adds it to `NotificationEngine`. That's expected — do Task 7 before this can fully build. Alternatively, comment it out temporarily:

```swift
// NotificationEngine.shared.scheduleDocumentExpiry(doc)  // wired in Task 7
```

- [ ] **Step 5: Commit**

```bash
git add "Life Admin/Views/AddItemView.swift"
git commit -m "feat: add expiry date, tags, and linked item fields to document form"
```

---

### Task 6: Complete appliance form fields in AddItemView

**Files:**
- Modify: `Life Admin/Views/AddItemView.swift`

`applianceFields` only shows a category picker. The `ApplianceItem` model has `serialNumber`, `modelNumber`, `purchaseDate: Date?`, and `warrantyExpiryDate: Date?` — none are settable from the add form.

- [ ] **Step 1: Add appliance-specific state variables**

Find the line `@State private var docAssociatedItem = ""` added in Task 5. Add directly below it:

```swift
@State private var applianceSerial = ""
@State private var applianceModel = ""
@State private var applianceHasPurchaseDate = false
@State private var appliancePurchaseDate = Date()
@State private var applianceHasWarranty = false
@State private var applianceWarrantyDate = Calendar.current.date(byAdding: .year, value: 2, to: Date()) ?? Date()
```

- [ ] **Step 2: Replace `applianceFields` with full form**

Find `private var applianceFields: some View` (around line 278). Replace it with:

```swift
private var applianceFields: some View {
    Group {
        FormField(label: "Category") {
            Picker("", selection: $selectedCategory) {
                ForEach([LifeCategory.home, .car, .health, .pets], id: \.self) { cat in
                    Label(cat.rawValue, systemImage: cat.icon).tag(cat)
                }
            }
            .pickerStyle(.menu)
            .tint(Color.laNavy)
        }
        FormField(label: "Serial No.") {
            TextField("Optional", text: $applianceSerial)
                .font(LAFont.body())
                .autocorrectionDisabled()
        }
        FormField(label: "Model No.") {
            TextField("Optional", text: $applianceModel)
                .font(LAFont.body())
                .autocorrectionDisabled()
        }
        FormField(label: "Purchase Date") {
            Toggle("", isOn: $applianceHasPurchaseDate)
                .labelsHidden()
                .tint(Color.laNavy)
        }
        if applianceHasPurchaseDate {
            FormField(label: "Date Purchased") {
                DatePicker("", selection: $appliancePurchaseDate, in: ...Date(), displayedComponents: .date)
                    .labelsHidden()
                    .tint(Color.laNavy)
            }
        }
        FormField(label: "Has Warranty") {
            Toggle("", isOn: $applianceHasWarranty)
                .labelsHidden()
                .tint(Color.laNavy)
        }
        if applianceHasWarranty {
            FormField(label: "Warranty Expiry") {
                DatePicker("", selection: $applianceWarrantyDate, displayedComponents: .date)
                    .labelsHidden()
                    .tint(Color.laNavy)
            }
        }
    }
}
```

- [ ] **Step 3: Update `save()` for `.appliance` case**

Find the `.appliance` case in `save()` (around line 321):

```swift
case .appliance:
    let appliance = ApplianceItem(name: trimmedTitle, category: selectedCategory, notes: notes)
    appliance.familyMemberId = ownerId
    context.insert(appliance)
    try? context.save()
    print("[AddItemView] Appliance saved — '\(trimmedTitle)', owner: \(ownerName), category: \(selectedCategory.rawValue)")
```

Replace with:

```swift
case .appliance:
    let appliance = ApplianceItem(name: trimmedTitle, category: selectedCategory, notes: notes)
    appliance.familyMemberId = ownerId
    appliance.serialNumber = applianceSerial.trimmingCharacters(in: .whitespaces)
    appliance.modelNumber = applianceModel.trimmingCharacters(in: .whitespaces)
    if applianceHasPurchaseDate { appliance.purchaseDate = appliancePurchaseDate }
    if applianceHasWarranty { appliance.warrantyExpiryDate = applianceWarrantyDate }
    context.insert(appliance)
    try? context.save()
    if applianceHasWarranty {
        NotificationEngine.shared.scheduleApplianceWarranty(appliance)
    }
    print("[AddItemView] Appliance saved — '\(trimmedTitle)', serial: \(appliance.serialNumber), warranty: \(String(describing: appliance.warrantyExpiryDate))")
```

- [ ] **Step 4: Build (expect error on `scheduleApplianceWarranty` until Task 7)**

Comment out the `NotificationEngine.shared.scheduleApplianceWarranty(appliance)` call with `// wired in Task 7` if building before Task 7 is done.

- [ ] **Step 5: Commit**

```bash
git add "Life Admin/Views/AddItemView.swift"
git commit -m "feat: add serial, model, purchase date, and warranty fields to appliance form"
```

---

### Task 7: Add document expiry & appliance warranty notifications

**Files:**
- Modify: `Life Admin/NotificationEngine.swift`

`NotificationEngine` has `scheduleReminder` and `scheduleSubscription` but is missing equivalent methods for `DocumentItem` (expiry) and `ApplianceItem` (warranty). `shouldNotify` already correctly handles both types — we just need the scheduling methods and cancel helpers.

- [ ] **Step 1: Add `scheduleDocumentExpiry` and `cancelDocument`**

Find the `// MARK: - Cancel` section (around line 174). Insert the following block immediately after the `// MARK: - Bulk Schedule` closing brace (after line 171) and before `// MARK: - Cancel`:

```swift
// MARK: - Schedule Document Expiry Notification

func scheduleDocumentExpiry(_ doc: DocumentItem, familyMember: FamilyMember? = nil, leadDays: Int = 14) {
    guard shouldNotify(for: doc, familyMember: familyMember) else { return }
    guard let expiryDate = doc.expiryDate else { return }

    let center = UNUserNotificationCenter.current()
    let identifier = "document-\(doc.id.uuidString)"
    center.removePendingNotificationRequests(withIdentifiers: [identifier])

    guard let triggerDate = Calendar.current.date(byAdding: .day, value: -leadDays, to: expiryDate),
          triggerDate > Date() else {
        print("[NotificationEngine] Document expiry trigger in past, skipping: '\(doc.title)'")
        return
    }

    var components = Calendar.current.dateComponents([.year, .month, .day], from: triggerDate)
    components.hour = 9
    components.minute = 0

    let content = UNMutableNotificationContent()
    content.title = "\(doc.title) expires soon"
    content.body = "Your document expires in \(leadDays) days. Open Life Admin to review."
    content.sound = .default
    content.categoryIdentifier = "DOCUMENT"
    content.userInfo = ["itemId": doc.id.uuidString, "type": "document"]

    let trigger = UNCalendarNotificationTrigger(dateMatching: components, repeats: false)
    let request = UNNotificationRequest(identifier: identifier, content: content, trigger: trigger)
    let titleCopy = doc.title

    center.add(request) { error in
        if let error {
            print("[NotificationEngine] Failed to schedule document '\(titleCopy)': \(error.localizedDescription)")
        } else {
            print("[NotificationEngine] Scheduled document expiry '\(titleCopy)'")
        }
    }
}

// MARK: - Schedule Appliance Warranty Notification

func scheduleApplianceWarranty(_ appliance: ApplianceItem, familyMember: FamilyMember? = nil, leadDays: Int = 30) {
    guard shouldNotify(for: appliance, familyMember: familyMember) else { return }
    guard let warrantyDate = appliance.warrantyExpiryDate else { return }

    let center = UNUserNotificationCenter.current()
    let identifier = "appliance-\(appliance.id.uuidString)"
    center.removePendingNotificationRequests(withIdentifiers: [identifier])

    guard let triggerDate = Calendar.current.date(byAdding: .day, value: -leadDays, to: warrantyDate),
          triggerDate > Date() else {
        print("[NotificationEngine] Appliance warranty trigger in past, skipping: '\(appliance.name)'")
        return
    }

    var components = Calendar.current.dateComponents([.year, .month, .day], from: triggerDate)
    components.hour = 9
    components.minute = 0

    let content = UNMutableNotificationContent()
    content.title = "\(appliance.name) warranty ending"
    content.body = "Warranty expires in \(leadDays) days. Review your coverage in Life Admin."
    content.sound = .default
    content.categoryIdentifier = "APPLIANCE"
    content.userInfo = ["itemId": appliance.id.uuidString, "type": "appliance"]

    let trigger = UNCalendarNotificationTrigger(dateMatching: components, repeats: false)
    let request = UNNotificationRequest(identifier: identifier, content: content, trigger: trigger)
    let nameCopy = appliance.name

    center.add(request) { error in
        if let error {
            print("[NotificationEngine] Failed to schedule appliance '\(nameCopy)': \(error.localizedDescription)")
        } else {
            print("[NotificationEngine] Scheduled appliance warranty '\(nameCopy)'")
        }
    }
}
```

- [ ] **Step 2: Add cancel helpers**

Find `func cancelSubscription` (line 181). After its closing brace, add:

```swift
func cancelDocument(_ doc: DocumentItem) {
    let id = "document-\(doc.id.uuidString)"
    UNUserNotificationCenter.current().removePendingNotificationRequests(withIdentifiers: [id])
    print("[NotificationEngine] Cancelled document notification for '\(doc.title)'")
}

func cancelAppliance(_ appliance: ApplianceItem) {
    let id = "appliance-\(appliance.id.uuidString)"
    UNUserNotificationCenter.current().removePendingNotificationRequests(withIdentifiers: [id])
    print("[NotificationEngine] Cancelled appliance notification for '\(appliance.name)'")
}
```

- [ ] **Step 3: Update `scheduleAll` to accept documents and appliances**

Find `func scheduleAll(reminders: [ReminderItem], subscriptions: [SubscriptionItem])` (line 163). Replace it with:

```swift
func scheduleAll(reminders: [ReminderItem], subscriptions: [SubscriptionItem],
                 documents: [DocumentItem] = [], appliances: [ApplianceItem] = []) {
    print("[NotificationEngine] Bulk scheduling \(reminders.count) reminders + \(subscriptions.count) subscriptions + \(documents.count) documents + \(appliances.count) appliances")
    for item in reminders { scheduleReminder(item) }
    for sub in subscriptions { scheduleSubscription(sub) }
    for doc in documents { scheduleDocumentExpiry(doc) }
    for appliance in appliances { scheduleApplianceWarranty(appliance) }
}
```

- [ ] **Step 4: Update `scheduleNotificationsOnLaunch` in `Life_AdminApp` to pass documents and appliances**

Open `Life Admin/Life_AdminApp.swift`. Find `scheduleNotificationsOnLaunch()`. Replace:

```swift
NotificationEngine.shared.scheduleAll(reminders: reminders, subscriptions: subs)
print("[Life_AdminApp] Notifications scheduled on launch — \(reminders.count) reminders, \(subs.count) subscriptions")
```

With:

```swift
let docs = (try? container.mainContext.fetch(FetchDescriptor<DocumentItem>())) ?? []
let appliances = (try? container.mainContext.fetch(FetchDescriptor<ApplianceItem>())) ?? []
NotificationEngine.shared.scheduleAll(reminders: reminders, subscriptions: subs, documents: docs, appliances: appliances)
print("[Life_AdminApp] Notifications scheduled on launch — \(reminders.count) reminders, \(subs.count) subscriptions, \(docs.count) documents, \(appliances.count) appliances")
```

- [ ] **Step 5: Remove the temporary comments from Tasks 5 and 6**

In `AddItemView.swift`, uncomment the `scheduleDocumentExpiry` and `scheduleApplianceWarranty` calls from Tasks 5 and 6.

- [ ] **Step 6: Build and confirm**

`⌘B`. Expected: all files compile cleanly.

- [ ] **Step 7: Commit**

```bash
git add "Life Admin/NotificationEngine.swift" "Life Admin/Life_AdminApp.swift" "Life Admin/Views/AddItemView.swift"
git commit -m "feat: add document expiry and appliance warranty notifications"
```

---

### Task 8: Wire Help/Feedback and Rate App rows

**Files:**
- Modify: `Life Admin/Views/ProfileView.swift` (Support section, around line 650)

The Support section has two `SettingsLinkRow` rows placed bare — not inside any `Button`. Tapping either row does nothing.

- [ ] **Step 1: Add `import StoreKit` if not already present**

Check the top of `ProfileView.swift`. If `import StoreKit` is not there, add it after `import CoreImage.CIFilterBuiltins`:

```swift
import StoreKit
```

- [ ] **Step 2: Replace the Support section**

Find this block in `settingsSections` (around line 650):

```swift
SettingsSection(title: "Support") {
    SettingsLinkRow(icon: "questionmark.circle.fill", iconColor: Color.laTerracotta, label: "Help & Feedback", detail: nil)
    SettingsLinkRow(icon: "star.fill", iconColor: Color.laAmber, label: "Rate Life Admin", detail: nil)
}
```

Replace with:

```swift
SettingsSection(title: "Support") {
    Button {
        if let url = URL(string: "mailto:support@lifeadmin.app") {
            UIApplication.shared.open(url)
        }
        print("[ProfileView] Help & Feedback tapped")
    } label: {
        SettingsLinkRow(icon: "questionmark.circle.fill", iconColor: Color.laTerracotta, label: "Help & Feedback", detail: nil)
    }
    .buttonStyle(.plain)
    Button {
        if let scene = UIApplication.shared.connectedScenes.first(where: { $0.activationState == .foregroundActive }) as? UIWindowScene {
            SKStoreReviewController.requestReview(in: scene)
            print("[ProfileView] Rate Life Admin tapped")
        }
    } label: {
        SettingsLinkRow(icon: "star.fill", iconColor: Color.laAmber, label: "Rate Life Admin", detail: nil)
    }
    .buttonStyle(.plain)
}
```

- [ ] **Step 3: Build and confirm**

`⌘B`. Expected: compiles cleanly.

- [ ] **Step 4: Commit**

```bash
git add "Life Admin/Views/ProfileView.swift"
git commit -m "fix: wire Help/Feedback mailto and Rate App StoreKit review prompt"
```

---

### Task 9: Register URL scheme and add deep link routing

**Files:**
- Modify: `Info.plist` (root: `/Users/jacobdale-rourke/Desktop/Life Admin/Life Admin/Info.plist`)
- Modify: `Life Admin/Life_AdminApp.swift`
- Modify: `Life Admin/ContentView.swift`

The widgets and (soon) notification taps will deep link into the app using `lifeadmin://` URLs. The scheme is declared in widgets (`lifeadmin://upcoming`, `lifeadmin://renewals`, etc.) but is NOT registered in `Info.plist` and the app has no `onOpenURL` handler. Tapping a widget does nothing.

- [ ] **Step 1: Register the URL scheme in `Info.plist`**

Open `/Users/jacobdale-rourke/Desktop/Life Admin/Life Admin/Info.plist` in Xcode. Add a `CFBundleURLTypes` key at the root level.

In the XML source, add this block before the closing `</dict>`:

```xml
<key>CFBundleURLTypes</key>
<array>
    <dict>
        <key>CFBundleURLName</key>
        <string>com.lifeadmin.app</string>
        <key>CFBundleURLSchemes</key>
        <array>
            <string>lifeadmin</string>
        </array>
    </dict>
</array>
```

- [ ] **Step 2: Add navigation notification names**

Open `Life Admin/ContentView.swift`. Add this extension before `enum Tab`:

```swift
extension Notification.Name {
    static let navigateToDashboard  = Notification.Name("navigateToDashboard")
    static let navigateToDocuments  = Notification.Name("navigateToDocuments")
    static let navigateToRenewals   = Notification.Name("navigateToRenewals")
    static let navigateToFamily     = Notification.Name("navigateToFamily")
    static let navigateToProfile    = Notification.Name("navigateToProfile")
}
```

- [ ] **Step 3: Add `.onReceive` handlers to `ContentView`**

In `ContentView`, replace the `var body: some View` body:

```swift
var body: some View {
    ZStack(alignment: .bottom) {
        LAColors.background(colorScheme)
            .ignoresSafeArea()

        tabContent
            .frame(maxWidth: .infinity, maxHeight: .infinity)

        FloatingTabBar(selectedTab: $selectedTab)
    }
    .ignoresSafeArea(edges: .bottom)
    .onReceive(NotificationCenter.default.publisher(for: .navigateToDashboard))  { _ in selectedTab = .dashboard }
    .onReceive(NotificationCenter.default.publisher(for: .navigateToDocuments))  { _ in selectedTab = .documents }
    .onReceive(NotificationCenter.default.publisher(for: .navigateToRenewals))   { _ in selectedTab = .renewals }
    .onReceive(NotificationCenter.default.publisher(for: .navigateToFamily))     { _ in selectedTab = .family }
    .onReceive(NotificationCenter.default.publisher(for: .navigateToProfile))    { _ in selectedTab = .profile }
}
```

- [ ] **Step 4: Add `handleDeepLink` to `Life_AdminApp`**

In `Life Admin/Life_AdminApp.swift`, add this private function to the `Life_AdminApp` struct (after `syncDataToAppGroups`):

```swift
private func handleDeepLink(_ url: URL) {
    print("[Life_AdminApp] Deep link received: \(url.absoluteString)")
    guard url.scheme == "lifeadmin" else { return }
    let center = NotificationCenter.default
    switch url.host {
    case "dashboard":  center.post(name: .navigateToDashboard, object: nil)
    case "documents":  center.post(name: .navigateToDocuments, object: nil)
    case "renewals", "upcoming": center.post(name: .navigateToRenewals, object: nil)
    case "family":     center.post(name: .navigateToFamily, object: nil)
    case "profile":    center.post(name: .navigateToProfile, object: nil)
    default:           center.post(name: .navigateToDashboard, object: nil)
    }
}
```

Then update `var body: some Scene` to wire `onOpenURL`. The `ContentView()` line in the scene becomes:

```swift
ContentView()
    .task { await scheduleNotificationsOnLaunch() }
    .environmentObject(storeKitManager!)
    .onOpenURL { handleDeepLink($0) }
```

- [ ] **Step 5: Build and confirm**

`⌘B`. Expected: compiles cleanly.

- [ ] **Step 6: Commit**

```bash
git add "Info.plist" "Life Admin/Life_AdminApp.swift" "Life Admin/ContentView.swift"
git commit -m "feat: register lifeadmin:// URL scheme and wire deep link routing"
```

---

### Task 10: Notification tap routing via AppDelegate

**Files:**
- Modify: `Life Admin/Life_AdminApp.swift`

Tapping a notification currently opens the app to whatever tab was last visible. The notification `userInfo` already has `"type"` and `"itemId"` keys (set in `NotificationEngine`) but there is no `UNUserNotificationCenterDelegate` to read them and navigate.

- [ ] **Step 1: Add `AppDelegate` class at the bottom of `Life_AdminApp.swift`**

Add this class at the bottom of `Life_AdminApp.swift`, after the `Life_AdminApp` struct:

```swift
// MARK: - App Delegate

class AppDelegate: NSObject, UIApplicationDelegate, UNUserNotificationCenterDelegate {

    func application(_ application: UIApplication,
                     didFinishLaunchingWithOptions launchOptions: [UIApplication.LaunchOptionsKey: Any]? = nil) -> Bool {
        UNUserNotificationCenter.current().delegate = self
        return true
    }

    func userNotificationCenter(_ center: UNUserNotificationCenter,
                                 didReceive response: UNNotificationResponse,
                                 withCompletionHandler completionHandler: @escaping () -> Void) {
        let userInfo = response.notification.request.content.userInfo
        let type = userInfo["type"] as? String ?? ""
        print("[AppDelegate] Notification tapped — type: \(type)")

        let notificationCenter = NotificationCenter.default
        switch type {
        case "reminder":      notificationCenter.post(name: .navigateToDashboard, object: nil)
        case "subscription":  notificationCenter.post(name: .navigateToRenewals, object: nil)
        case "document":      notificationCenter.post(name: .navigateToDocuments, object: nil)
        case "appliance":     notificationCenter.post(name: .navigateToDocuments, object: nil)
        default:              notificationCenter.post(name: .navigateToDashboard, object: nil)
        }
        completionHandler()
    }

    func userNotificationCenter(_ center: UNUserNotificationCenter,
                                 willPresent notification: UNNotification,
                                 withCompletionHandler completionHandler: @escaping (UNNotificationPresentationOptions) -> Void) {
        completionHandler([.banner, .sound])
    }
}
```

- [ ] **Step 2: Wire `AppDelegate` in `Life_AdminApp`**

Add `@UIApplicationDelegateAdaptor(AppDelegate.self) var delegate` as a property inside `struct Life_AdminApp: App`, before `let container: ModelContainer`:

```swift
@UIApplicationDelegateAdaptor(AppDelegate.self) var delegate
```

- [ ] **Step 3: Build and confirm**

`⌘B`. Expected: compiles cleanly. The `UNUserNotificationCenter.current().delegate = self` in `AppDelegate.application(_:didFinishLaunchingWithOptions:)` supersedes any delegate set elsewhere.

- [ ] **Step 4: Commit**

```bash
git add "Life Admin/Life_AdminApp.swift"
git commit -m "feat: add AppDelegate UNUserNotificationCenterDelegate for notification tap routing"
```

---

### Task 11: Guard `print()` calls with `#if DEBUG`

**Files:**
- Modify: `Life Admin/DesignSystem.swift`
- Modify: All Swift files in the `Life Admin` target (find/replace)

Every `print(...)` call ships to App Store builds. This adds noise to crash logs, slightly impacts release performance, and leaks internal implementation details. Adding a `LALog` wrapper that compiles away in release is a one-shot fix.

- [ ] **Step 1: Add `LALog` to `DesignSystem.swift`**

Open `Life Admin/DesignSystem.swift`. At the very end of the file, add:

```swift
// MARK: - Debug Logging

#if DEBUG
func LALog(_ message: String, file: String = #file, line: Int = #line) {
    print(message)
}
#else
@inline(__always)
func LALog(_ message: String, file: String = #file, line: Int = #line) {}
#endif
```

- [ ] **Step 2: Find/replace `print(` → `LALog(` across all target Swift files**

In Xcode: `⌘⇧F` (Find Navigator), select "Find and Replace", make sure scope is the `Life Admin` group (not the widget extension), search for:

```
print(
```

Replace all with:

```
LALog(
```

**Do not replace** occurrences in:
- `LifeAdminWidgets/` (widget extension — different module, no access to `LALog`)
- `LifeAdminWidgetsExtension.entitlements`
- Any `.plist` or non-Swift file

After the replacement, do a quick scan for any `LALog("[` pattern to confirm all were replaced cleanly.

- [ ] **Step 3: Build and confirm**

`⌘B`. Expected: compiles cleanly. If any widget file accidentally got `LALog`, revert those changes.

- [ ] **Step 4: Commit**

```bash
git add "Life Admin/DesignSystem.swift"
git add "Life Admin/Views/" "Life Admin/Managers/" "Life Admin/NotificationEngine.swift"
git add "Life Admin/Life_AdminApp.swift" "Life Admin/ContentView.swift" "Life Admin/StoreKitManager.swift"
git commit -m "refactor: replace print() with LALog() debug wrapper — strips logs from release builds"
```

---

## Completion Checklist

After all 11 tasks are done:

- [ ] Tapping "£2.99 / month" or "£24.99 / year" in PremiumSheet triggers a StoreKit purchase flow
- [ ] Tapping "Restore Purchases" calls `storeKit.restorePurchases()`
- [ ] Household sheets use LA design language (navy/sage colours, LA fonts, no `.borderedProminent`)
- [ ] Scanned documents show their image as a thumbnail in the grid
- [ ] Document add form has expiry date, tags, and linked item fields
- [ ] Appliance add form has serial number, model number, purchase date, and warranty date fields
- [ ] Adding a document with an expiry date schedules a notification 14 days before expiry
- [ ] Adding an appliance with a warranty date schedules a notification 30 days before expiry
- [ ] Tapping "Help & Feedback" opens Mail to `support@lifeadmin.app`
- [ ] Tapping "Rate Life Admin" shows the system review prompt
- [ ] Tapping a widget navigates to the correct tab
- [ ] Tapping a notification navigates to the correct tab
- [ ] `print()` is gone from the main target — all logging uses `LALog()`
