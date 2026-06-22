# Tier 2 High-Impact Features — Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Add 5 high-impact features that transform the app from functional to genuinely delightful — a FAB for frictionless capture, global search, spending charts, receipt auto-parse, and per-item notification lead times.

**Architecture:** New views are created as focused single-file components. Model changes (lead time fields) are additive with defaults so existing data is unaffected. Swift Charts handles spending charts (requires iOS 16+, app targets iOS 17+). All UI uses LA design tokens throughout.

**Tech Stack:** SwiftUI, SwiftData, Swift Charts, Vision (existing), `ReceiptParser` (existing but UI needs LA design), `@Query`, `@Environment(\.modelContext)`

---

## File Map

| Task | Files |
|------|-------|
| 1 | `Life Admin/ContentView.swift` (FAB), new `Life Admin/Views/BrainDumpSheet.swift` |
| 2 | New `Life Admin/Views/GlobalSearchView.swift`, `Life Admin/ContentView.swift` (search trigger) |
| 3 | `Life Admin/Views/RenewalsView.swift` (chart section) |
| 4 | `Life Admin/Views/DocumentScannerView.swift` (full LA redesign + auto-title) |
| 5 | `Life Admin/Models.swift` (add fields), `Life Admin/Views/AddItemView.swift` (lead time picker), `Life Admin/NotificationEngine.swift` (use per-item lead days) |

---

### Task 1: Floating Action Button + Brain Dump Sheet

**Files:**
- Modify: `Life Admin/ContentView.swift`
- Create: `Life Admin/Views/BrainDumpSheet.swift`

The app has no quick-capture mechanism. Users who think "I need to renew my passport" have to navigate to a tab, tap +, fill in a form. A FAB above the tab bar opens a frictionless brain-dump sheet: one text field, one Save — zero friction.

- [ ] **Step 1: Create `BrainDumpSheet.swift`**

Create `/Users/jacobdale-rourke/Desktop/Life Admin/Life Admin/Life Admin/Views/BrainDumpSheet.swift`:

```swift
import SwiftUI
import SwiftData

struct BrainDumpSheet: View {
    @Environment(\.modelContext) private var context
    @Environment(\.dismiss) private var dismiss
    @Environment(\.colorScheme) private var colorScheme
    @FocusState private var isFocused: Bool

    @State private var text = ""
    @State private var selectedCategory: LifeCategory = .home
    @State private var dueDate = Calendar.current.date(byAdding: .day, value: 7, to: Date()) ?? Date()

    private var canSave: Bool { !text.trimmingCharacters(in: .whitespaces).isEmpty }

    var body: some View {
        NavigationStack {
            VStack(spacing: LASpacing.xl) {
                VStack(alignment: .leading, spacing: LASpacing.sm) {
                    Text("What's on your mind?")
                        .font(LAFont.title(22))
                        .foregroundStyle(Color.laPrimary)
                    Text("Capture a thought and sort it later.")
                        .font(LAFont.body(15))
                        .foregroundStyle(Color.laSecondary)
                }
                .frame(maxWidth: .infinity, alignment: .leading)

                TextEditor(text: $text)
                    .font(LAFont.body(16))
                    .focused($isFocused)
                    .frame(minHeight: 120, maxHeight: 200)
                    .padding(LASpacing.md)
                    .background(
                        RoundedRectangle(cornerRadius: LARadius.md, style: .continuous)
                            .fill(LAColors.card(colorScheme))
                            .shadow(color: .black.opacity(0.05), radius: 8, x: 0, y: 2)
                    )
                    .overlay(
                        Group {
                            if text.isEmpty {
                                Text("e.g. Renew passport before summer…")
                                    .font(LAFont.body(16))
                                    .foregroundStyle(Color.laTertiary)
                                    .padding(LASpacing.md + 4)
                                    .allowsHitTesting(false)
                            }
                        },
                        alignment: .topLeading
                    )

                VStack(spacing: LASpacing.sm) {
                    FormField(label: "Category") {
                        Picker("", selection: $selectedCategory) {
                            ForEach(LifeCategory.allCases.sorted { $0.rawValue < $1.rawValue }, id: \.self) { cat in
                                Label(cat.rawValue, systemImage: cat.icon).tag(cat)
                            }
                        }
                        .pickerStyle(.menu)
                        .tint(Color.laNavy)
                    }
                    FormField(label: "Remind me") {
                        DatePicker("", selection: $dueDate, displayedComponents: .date)
                            .labelsHidden()
                            .tint(Color.laNavy)
                    }
                }

                Button {
                    save()
                } label: {
                    Text("Save Reminder")
                        .font(LAFont.heading(16))
                        .foregroundStyle(.white)
                        .frame(maxWidth: .infinity)
                        .padding(.vertical, 16)
                        .background(
                            RoundedRectangle(cornerRadius: LARadius.md, style: .continuous)
                                .fill(canSave ? Color.laNavy : Color.laNavy.opacity(0.3))
                        )
                }
                .buttonStyle(.plain)
                .disabled(!canSave)

                Spacer()
            }
            .padding(LASpacing.lg)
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
        .onAppear { isFocused = true }
    }

    private func save() {
        let trimmed = text.trimmingCharacters(in: .whitespaces)
        guard !trimmed.isEmpty else { return }
        let lines = trimmed.components(separatedBy: .newlines)
        let title = lines.first ?? trimmed
        let notes = lines.dropFirst().joined(separator: "\n").trimmingCharacters(in: .whitespacesAndNewlines)
        let item = ReminderItem(title: title, category: selectedCategory, dueDate: dueDate, notes: notes)
        context.insert(item)
        try? context.save()
        NotificationEngine.shared.scheduleReminder(item)
        LALog("[BrainDumpSheet] Saved reminder: '\(title)'")
        dismiss()
    }
}
```

- [ ] **Step 2: Add FAB to `ContentView`**

Open `Life Admin/ContentView.swift`. In `struct ContentView: View`, add state:

```swift
@State private var showBrainDump = false
@State private var showGlobalSearch = false
```

Replace the `var body: some View` implementation:

```swift
var body: some View {
    ZStack(alignment: .bottom) {
        LAColors.background(colorScheme)
            .ignoresSafeArea()

        tabContent
            .frame(maxWidth: .infinity, maxHeight: .infinity)

        // FAB sits above the tab bar
        HStack {
            Spacer()
            Button {
                showBrainDump = true
            } label: {
                ZStack {
                    Circle()
                        .fill(Color.laNavy)
                        .frame(width: 52, height: 52)
                        .shadow(color: Color.laNavy.opacity(0.35), radius: 12, x: 0, y: 5)
                    Image(systemName: "plus")
                        .font(.system(size: 20, weight: .semibold))
                        .foregroundStyle(.white)
                }
            }
            .buttonStyle(.plain)
            .padding(.trailing, 20)
            .padding(.bottom, tabBarInset + 12)
        }

        FloatingTabBar(selectedTab: $selectedTab)
    }
    .ignoresSafeArea(edges: .bottom)
    .onReceive(NotificationCenter.default.publisher(for: .navigateToDashboard)) { _ in selectedTab = .dashboard }
    .onReceive(NotificationCenter.default.publisher(for: .navigateToDocuments)) { _ in selectedTab = .documents }
    .onReceive(NotificationCenter.default.publisher(for: .navigateToRenewals))  { _ in selectedTab = .renewals }
    .onReceive(NotificationCenter.default.publisher(for: .navigateToFamily))    { _ in selectedTab = .family }
    .onReceive(NotificationCenter.default.publisher(for: .navigateToProfile))   { _ in selectedTab = .profile }
    .sheet(isPresented: $showBrainDump) { BrainDumpSheet() }
    .sheet(isPresented: $showGlobalSearch) { GlobalSearchView() }
}
```

- [ ] **Step 3: Build and confirm**

`⌘B`. `GlobalSearchView` will fail to resolve until Task 2. Stub it out temporarily by creating an empty shell in ContentView just above the `#Preview`:

```swift
// Stub — replaced in Task 2
struct GlobalSearchView: View { var body: some View { Text("Search") } }
```

- [ ] **Step 4: Commit**

```bash
git add "Life Admin/ContentView.swift" "Life Admin/Views/BrainDumpSheet.swift"
git commit -m "feat: add FAB and brain dump quick-capture sheet"
```

---

### Task 2: Global Search

**Files:**
- Create: `Life Admin/Views/GlobalSearchView.swift`
- Modify: `Life Admin/ContentView.swift` (remove stub, add search trigger to toolbar of DashboardView is NOT needed — the FAB already handles add; instead, add a search bar trigger to the floating tab bar long-press OR add a search button to the Dashboard toolbar)

Global search lets users find anything across all data types without knowing which tab to look in. Shows results grouped by type: Reminders, Subscriptions, Documents, Appliances.

- [ ] **Step 1: Create `GlobalSearchView.swift`**

Create `/Users/jacobdale-rourke/Desktop/Life Admin/Life Admin/Life Admin/Views/GlobalSearchView.swift`:

```swift
import SwiftUI
import SwiftData

struct GlobalSearchView: View {
    @Query private var reminders: [ReminderItem]
    @Query private var subscriptions: [SubscriptionItem]
    @Query private var documents: [DocumentItem]
    @Query private var appliances: [ApplianceItem]
    @Environment(\.colorScheme) private var colorScheme
    @Environment(\.dismiss) private var dismiss

    @State private var query = ""
    @State private var selectedReminder: ReminderItem? = nil
    @State private var selectedSubscription: SubscriptionItem? = nil
    @State private var selectedDocument: DocumentItem? = nil
    @FocusState private var searchFocused: Bool

    private var trimmed: String { query.trimmingCharacters(in: .whitespaces) }
    private var hasQuery: Bool { trimmed.count >= 2 }

    private var matchedReminders: [ReminderItem] {
        guard hasQuery else { return [] }
        return reminders.filter { !$0.isCompleted && ($0.title.localizedCaseInsensitiveContains(trimmed) || $0.notes.localizedCaseInsensitiveContains(trimmed)) }
    }
    private var matchedSubscriptions: [SubscriptionItem] {
        guard hasQuery else { return [] }
        return subscriptions.filter { $0.name.localizedCaseInsensitiveContains(trimmed) }
    }
    private var matchedDocuments: [DocumentItem] {
        guard hasQuery else { return [] }
        return documents.filter {
            $0.title.localizedCaseInsensitiveContains(trimmed) ||
            $0.tags.contains(where: { $0.localizedCaseInsensitiveContains(trimmed) }) ||
            $0.associatedItemName.localizedCaseInsensitiveContains(trimmed)
        }
    }
    private var matchedAppliances: [ApplianceItem] {
        guard hasQuery else { return [] }
        return appliances.filter { $0.name.localizedCaseInsensitiveContains(trimmed) }
    }
    private var totalResults: Int {
        matchedReminders.count + matchedSubscriptions.count + matchedDocuments.count + matchedAppliances.count
    }

    var body: some View {
        NavigationStack {
            VStack(spacing: 0) {
                searchBar
                    .padding(.horizontal, LASpacing.lg)
                    .padding(.top, LASpacing.sm)
                    .padding(.bottom, LASpacing.md)

                if !hasQuery {
                    Spacer()
                    VStack(spacing: LASpacing.md) {
                        Image(systemName: "magnifyingglass")
                            .font(.system(size: 40, weight: .light))
                            .foregroundStyle(Color.laTertiary)
                        Text("Search everything")
                            .font(LAFont.title(20))
                            .foregroundStyle(Color.laPrimary)
                        Text("Reminders, subscriptions, documents, and appliances.")
                            .font(LAFont.body(15))
                            .foregroundStyle(Color.laSecondary)
                            .multilineTextAlignment(.center)
                    }
                    .padding(.horizontal, LASpacing.xl)
                    Spacer()
                } else if totalResults == 0 {
                    Spacer()
                    CalmEmptyState(message: "No results for "\(trimmed)".", icon: "magnifyingglass")
                        .padding(.horizontal, LASpacing.lg)
                    Spacer()
                } else {
                    ScrollView(showsIndicators: false) {
                        VStack(alignment: .leading, spacing: LASpacing.xl) {
                            if !matchedReminders.isEmpty {
                                searchSection(title: "Reminders", count: matchedReminders.count) {
                                    ForEach(matchedReminders) { item in
                                        Button { selectedReminder = item } label: {
                                            ThisWeekRow(item: item)
                                        }
                                        .buttonStyle(.plain)
                                    }
                                }
                            }
                            if !matchedSubscriptions.isEmpty {
                                searchSection(title: "Subscriptions", count: matchedSubscriptions.count) {
                                    ForEach(matchedSubscriptions) { sub in
                                        Button { selectedSubscription = sub } label: {
                                            SearchSubscriptionRow(sub: sub)
                                        }
                                        .buttonStyle(.plain)
                                    }
                                }
                            }
                            if !matchedDocuments.isEmpty {
                                searchSection(title: "Documents", count: matchedDocuments.count) {
                                    ForEach(matchedDocuments) { doc in
                                        Button { selectedDocument = doc } label: {
                                            SearchDocumentRow(doc: doc)
                                        }
                                        .buttonStyle(.plain)
                                    }
                                }
                            }
                            if !matchedAppliances.isEmpty {
                                searchSection(title: "Appliances", count: matchedAppliances.count) {
                                    ForEach(matchedAppliances) { appliance in
                                        SearchApplianceRow(appliance: appliance)
                                    }
                                }
                            }
                        }
                        .padding(.horizontal, LASpacing.lg)
                        .padding(.bottom, LASpacing.xxl)
                    }
                }
            }
            .navigationTitle("Search")
            .navigationBarTitleDisplayMode(.inline)
            .toolbar {
                ToolbarItem(placement: .navigationBarTrailing) {
                    Button("Done") { dismiss() }
                        .foregroundStyle(Color.laNavy)
                }
            }
        }
        .sheet(item: $selectedReminder) { r in ReminderDetailView(item: r) }
        .sheet(item: $selectedSubscription) { s in SubscriptionDetailView(sub: s) }
        .sheet(item: $selectedDocument) { d in DocumentDetailView(document: d) }
        .onAppear { searchFocused = true }
    }

    private var searchBar: some View {
        HStack(spacing: LASpacing.sm) {
            Image(systemName: "magnifyingglass")
                .foregroundStyle(Color.laSecondary)
            TextField("Search reminders, docs, subscriptions…", text: $query)
                .font(LAFont.body())
                .focused($searchFocused)
                .submitLabel(.search)
            if !query.isEmpty {
                Button { query = "" } label: {
                    Image(systemName: "xmark.circle.fill")
                        .foregroundStyle(Color.laTertiary)
                }
            }
        }
        .padding(12)
        .background(
            RoundedRectangle(cornerRadius: LARadius.sm, style: .continuous)
                .fill(LAColors.card(colorScheme))
                .shadow(color: .black.opacity(0.04), radius: 6, x: 0, y: 2)
        )
    }

    @ViewBuilder
    private func searchSection<Content: View>(title: String, count: Int, @ViewBuilder content: () -> Content) -> some View {
        VStack(alignment: .leading, spacing: LASpacing.sm) {
            SectionHeader(title: title, subtitle: "\(count)")
            VStack(spacing: LASpacing.sm) {
                content()
            }
        }
    }
}

// MARK: - Search Result Rows

struct SearchSubscriptionRow: View {
    let sub: SubscriptionItem
    @Environment(\.colorScheme) private var colorScheme

    var body: some View {
        HStack(spacing: LASpacing.md) {
            ZStack {
                Circle()
                    .fill(Color(hex: sub.colorHex).opacity(0.15))
                    .frame(width: 36, height: 36)
                Image(systemName: "arrow.clockwise.circle.fill")
                    .font(.system(size: 14, weight: .semibold))
                    .foregroundStyle(Color(hex: sub.colorHex))
            }
            VStack(alignment: .leading, spacing: 2) {
                Text(sub.name)
                    .font(LAFont.heading(14))
                    .foregroundStyle(LAColors.primaryText(colorScheme))
                Text(sub.costLabel)
                    .font(LAFont.caption(12))
                    .foregroundStyle(Color.laSecondary)
            }
            Spacer()
            Text(sub.renewalLabel)
                .font(LAFont.caption(12))
                .foregroundStyle(sub.urgency.color)
        }
        .padding(LASpacing.md)
        .background(
            RoundedRectangle(cornerRadius: LARadius.sm, style: .continuous)
                .fill(LAColors.card(colorScheme))
                .shadow(color: .black.opacity(0.04), radius: 6, x: 0, y: 2)
        )
    }
}

struct SearchDocumentRow: View {
    let doc: DocumentItem
    @Environment(\.colorScheme) private var colorScheme

    var body: some View {
        HStack(spacing: LASpacing.md) {
            ZStack {
                Circle()
                    .fill(doc.category.color.opacity(0.15))
                    .frame(width: 36, height: 36)
                Image(systemName: doc.category.icon)
                    .font(.system(size: 14, weight: .semibold))
                    .foregroundStyle(doc.category.color)
            }
            VStack(alignment: .leading, spacing: 2) {
                Text(doc.title)
                    .font(LAFont.heading(14))
                    .foregroundStyle(LAColors.primaryText(colorScheme))
                Text(doc.category.rawValue)
                    .font(LAFont.caption(12))
                    .foregroundStyle(Color.laSecondary)
            }
            Spacer()
            if let label = doc.expiryLabel {
                Text(label)
                    .font(LAFont.micro(10))
                    .foregroundStyle(Color.urgencySoon)
            }
        }
        .padding(LASpacing.md)
        .background(
            RoundedRectangle(cornerRadius: LARadius.sm, style: .continuous)
                .fill(LAColors.card(colorScheme))
                .shadow(color: .black.opacity(0.04), radius: 6, x: 0, y: 2)
        )
    }
}

struct SearchApplianceRow: View {
    let appliance: ApplianceItem
    @Environment(\.colorScheme) private var colorScheme

    var body: some View {
        HStack(spacing: LASpacing.md) {
            ZStack {
                Circle()
                    .fill(appliance.category.softBackground)
                    .frame(width: 36, height: 36)
                Image(systemName: appliance.category.icon)
                    .font(.system(size: 14, weight: .semibold))
                    .foregroundStyle(appliance.category.color)
            }
            VStack(alignment: .leading, spacing: 2) {
                Text(appliance.name)
                    .font(LAFont.heading(14))
                    .foregroundStyle(LAColors.primaryText(colorScheme))
                Text(appliance.warrantyStatus)
                    .font(LAFont.caption(12))
                    .foregroundStyle(Color.laSecondary)
            }
            Spacer()
        }
        .padding(LASpacing.md)
        .background(
            RoundedRectangle(cornerRadius: LARadius.sm, style: .continuous)
                .fill(LAColors.card(colorScheme))
                .shadow(color: .black.opacity(0.04), radius: 6, x: 0, y: 2)
        )
    }
}
```

- [ ] **Step 2: Remove the stub from `ContentView.swift` and add search button to Dashboard toolbar**

In `ContentView.swift`, delete the stub `struct GlobalSearchView: View { ... }` added in Task 1.

Open `Life Admin/Views/DashboardView.swift`. Find the `toolbar` block. Add a leading search button:

```swift
ToolbarItem(placement: .navigationBarLeading) {
    Button {
        NotificationCenter.default.post(name: .showGlobalSearch, object: nil)
    } label: {
        Image(systemName: "magnifyingglass")
            .font(.system(size: 16, weight: .semibold))
            .foregroundStyle(Color.laNavy)
    }
}
```

Add the notification name to `ContentView.swift` extension block:

```swift
static let showGlobalSearch = Notification.Name("showGlobalSearch")
```

In `ContentView.var body`, add:

```swift
.onReceive(NotificationCenter.default.publisher(for: .showGlobalSearch)) { _ in showGlobalSearch = true }
```

- [ ] **Step 3: Build and confirm**

`⌘B`. Expected: compiles cleanly.

- [ ] **Step 4: Commit**

```bash
git add "Life Admin/Views/GlobalSearchView.swift" "Life Admin/ContentView.swift" "Life Admin/Views/DashboardView.swift"
git commit -m "feat: add global search across reminders, subscriptions, documents, and appliances"
```

---

### Task 3: Spending breakdown chart

**Files:**
- Modify: `Life Admin/Views/RenewalsView.swift`

The spend summary card shows a total but nothing visual. A horizontal bar chart of spend by category (top 5) makes the breakdown immediately legible. Uses Swift Charts (available iOS 16+, this app is iOS 17+).

- [ ] **Step 1: Add `import Charts` to `RenewalsView.swift`**

At the top of `Life Admin/Views/RenewalsView.swift`, add:

```swift
import Charts
```

- [ ] **Step 2: Add `spendByCategory` computed property**

In `RenewalsView`, after `formattedMonthlySpend`, add:

```swift
private var spendByCategory: [(category: LifeCategory, monthly: Double)] {
    var totals: [LifeCategory: Double] = [:]
    for sub in subscriptions.filter({ $0.isActive }) {
        let monthly: Double
        switch sub.billingPeriod {
        case .weekly:    monthly = sub.cost * 4.33
        case .monthly:   monthly = sub.cost
        case .quarterly: monthly = sub.cost / 3
        case .yearly:    monthly = sub.cost / 12
        }
        totals[sub.category, default: 0] += monthly
    }
    return totals.map { ($0.key, $0.value) }
        .sorted { $0.monthly > $1.monthly }
        .prefix(5)
        .map { $0 }
}
```

- [ ] **Step 3: Add `spendChartSection` view and insert after `spendSummaryCard`**

Add this computed property to `RenewalsView`:

```swift
@ViewBuilder
private var spendChartSection: some View {
    if spendByCategory.isEmpty { EmptyView() } else {
        VStack(alignment: .leading, spacing: LASpacing.md) {
            SectionHeader(title: "Spend by Category")

            Chart(spendByCategory, id: \.category) { item in
                BarMark(
                    x: .value("Amount", item.monthly),
                    y: .value("Category", item.category.rawValue)
                )
                .foregroundStyle(item.category.color)
                .cornerRadius(6)
            }
            .chartXAxis {
                AxisMarks(position: .bottom) { value in
                    AxisGridLine(stroke: StrokeStyle(dash: [3]))
                        .foregroundStyle(Color.laTertiary.opacity(0.4))
                    AxisValueLabel {
                        if let v = value.as(Double.self) {
                            Text("\(defaultCurrency.symbol)\(Int(v))")
                                .font(LAFont.micro(10))
                                .foregroundStyle(Color.laSecondary)
                        }
                    }
                }
            }
            .chartYAxis {
                AxisMarks { value in
                    AxisValueLabel()
                        .font(LAFont.caption(12))
                }
            }
            .frame(height: CGFloat(spendByCategory.count) * 44 + 20)
            .padding(LASpacing.md)
            .background(
                RoundedRectangle(cornerRadius: LARadius.lg, style: .continuous)
                    .fill(LAColors.card(colorScheme))
                    .shadow(color: .black.opacity(0.05), radius: 10, x: 0, y: 3)
            )
            .padding(.horizontal, LASpacing.lg)
        }
    }
}
```

In `var body`, inside the `ScrollView` `VStack`, insert `spendChartSection` after `spendSummaryCard`:

```swift
spendSummaryCard
spendChartSection   // ← add this line
if showTimeline {
```

- [ ] **Step 4: Build and confirm**

`⌘B`. If `Charts` isn't automatically found, make sure the deployment target in the project is iOS 16+. The app targets iOS 17+ so this should be fine.

- [ ] **Step 5: Commit**

```bash
git add "Life Admin/Views/RenewalsView.swift"
git commit -m "feat: add spend breakdown bar chart to Renewals view"
```

---

### Task 4: Receipt auto-parse UI — LA design system redesign

**Files:**
- Modify: `Life Admin/Views/DocumentScannerView.swift`

`DocumentScannerView` already calls `ReceiptParser.parseReceipt` and shows extracted data — the logic works. The problem is the UI uses `.blue`, `.borderedProminent`, `.roundedBorder`, and `.secondary` — jarring against the rest of the app. Additionally, when a receipt is detected and `parsedReceipt.merchantName` is populated, the `documentTitle` field should auto-fill with the merchant name.

- [ ] **Step 1: Replace `DocumentScannerView` body with LA design**

Open `Life Admin/Views/DocumentScannerView.swift`. Replace the entire struct `DocumentScannerView`:

```swift
struct DocumentScannerView: View {
    var initialImageData: Data? = nil

    @Environment(\.dismiss) private var dismiss
    @Environment(\.modelContext) private var context
    @Environment(\.colorScheme) private var colorScheme
    @State private var selectedImageData: Data?
    @State private var selectedItem: PhotosPickerItem?
    @State private var documentTitle = ""
    @State private var selectedCategory: DocumentCategory = .home
    @State private var showSaveAlert = false
    @State private var errorMessage: String?
    @State private var extractedText: String = ""
    @State private var isProcessing = false
    @State private var parsedReceipt: ReceiptParser.ParsedReceipt?
    @State private var showParsedInfo = false

    var body: some View {
        NavigationStack {
            ScrollView(showsIndicators: false) {
                VStack(spacing: LASpacing.xl) {
                    // Image preview or placeholder
                    if let imageData = selectedImageData, let uiImage = UIImage(data: imageData) {
                        Image(uiImage: uiImage)
                            .resizable()
                            .scaledToFit()
                            .frame(maxHeight: 260)
                            .clipShape(RoundedRectangle(cornerRadius: LARadius.md, style: .continuous))
                            .shadow(color: .black.opacity(0.08), radius: 10, x: 0, y: 4)
                    } else {
                        ZStack {
                            RoundedRectangle(cornerRadius: LARadius.md, style: .continuous)
                                .fill(Color.laNavy.opacity(0.06))
                                .frame(height: 160)
                            VStack(spacing: LASpacing.sm) {
                                Image(systemName: "doc.viewfinder")
                                    .font(.system(size: 36, weight: .light))
                                    .foregroundStyle(Color.laNavy.opacity(0.5))
                                Text("Select a photo to scan")
                                    .font(LAFont.body(15))
                                    .foregroundStyle(Color.laSecondary)
                            }
                        }
                    }

                    // Photo picker button
                    PhotosPicker(selection: $selectedItem, matching: .images) {
                        HStack(spacing: LASpacing.sm) {
                            Image(systemName: "photo.on.rectangle")
                                .font(.system(size: 15, weight: .semibold))
                            Text(selectedImageData == nil ? "Choose from Photos" : "Change Photo")
                                .font(LAFont.heading(15))
                        }
                        .foregroundStyle(Color.laNavy)
                        .frame(maxWidth: .infinity)
                        .padding(.vertical, 14)
                        .background(
                            RoundedRectangle(cornerRadius: LARadius.md, style: .continuous)
                                .fill(Color.laNavy.opacity(0.08))
                        )
                    }
                    .disabled(isProcessing)

                    // Processing indicator
                    if isProcessing {
                        HStack(spacing: LASpacing.sm) {
                            ProgressView().tint(Color.laNavy)
                            Text("Extracting text…")
                                .font(LAFont.caption(13))
                                .foregroundStyle(Color.laSecondary)
                        }
                    }

                    // Receipt detected banner
                    if let parsed = parsedReceipt, parsed.totalAmount != nil || parsed.merchantName != nil {
                        receiptDetectedBanner(parsed: parsed)
                    }

                    // Save form
                    if selectedImageData != nil {
                        VStack(spacing: LASpacing.sm) {
                            FormField(label: "Title") {
                                TextField("Document title", text: $documentTitle)
                                    .font(LAFont.body())
                            }
                            FormField(label: "Category") {
                                Picker("", selection: $selectedCategory) {
                                    ForEach(DocumentCategory.allCases, id: \.self) { cat in
                                        Label(cat.rawValue, systemImage: cat.icon).tag(cat)
                                    }
                                }
                                .pickerStyle(.menu)
                                .tint(Color.laNavy)
                            }
                        }

                        Button(action: saveDocument) {
                            HStack {
                                if isProcessing {
                                    ProgressView().tint(.white)
                                } else {
                                    Text("Save Document")
                                        .font(LAFont.heading(16))
                                }
                            }
                            .foregroundStyle(.white)
                            .frame(maxWidth: .infinity)
                            .padding(.vertical, 16)
                            .background(
                                RoundedRectangle(cornerRadius: LARadius.md, style: .continuous)
                                    .fill(documentTitle.isEmpty ? Color.laNavy.opacity(0.3) : Color.laNavy)
                            )
                        }
                        .buttonStyle(.plain)
                        .disabled(documentTitle.isEmpty || isProcessing)
                    }
                }
                .padding(LASpacing.lg)
            }
            .navigationTitle("Scan Document")
            .navigationBarTitleDisplayMode(.inline)
            .toolbar {
                ToolbarItem(placement: .navigationBarLeading) {
                    Button("Cancel") { dismiss() }
                        .foregroundStyle(Color.laSecondary)
                }
            }
            .alert("Document Saved", isPresented: $showSaveAlert) {
                Button("OK") { dismiss() }
            } message: {
                Text("Your document has been saved successfully.")
            }
            .alert("Error", isPresented: .constant(errorMessage != nil)) {
                Button("OK") { errorMessage = nil }
            } message: {
                if let error = errorMessage { Text(error) }
            }
            .onChange(of: selectedItem) { _, newValue in
                Task { await loadImage(from: newValue) }
            }
            .onAppear {
                if let data = initialImageData {
                    selectedImageData = data
                    if let uiImage = UIImage(data: data) {
                        Task { await extractText(from: uiImage) }
                    }
                }
            }
        }
    }

    @ViewBuilder
    private func receiptDetectedBanner(parsed: ReceiptParser.ParsedReceipt) -> some View {
        VStack(alignment: .leading, spacing: LASpacing.sm) {
            HStack(spacing: LASpacing.sm) {
                Image(systemName: "receipt.fill")
                    .font(.system(size: 14, weight: .semibold))
                    .foregroundStyle(Color.laSage)
                Text("Receipt detected")
                    .font(LAFont.heading(14))
                    .foregroundStyle(Color.laSage)
                Spacer()
                Button {
                    withAnimation { showParsedInfo.toggle() }
                } label: {
                    Image(systemName: showParsedInfo ? "chevron.up" : "chevron.down")
                        .font(.system(size: 12, weight: .semibold))
                        .foregroundStyle(Color.laSecondary)
                }
            }

            if showParsedInfo {
                VStack(spacing: LASpacing.xs) {
                    if let merchant = parsed.merchantName {
                        InfoRow(label: "Merchant", value: merchant)
                    }
                    if let amount = parsed.totalAmount {
                        InfoRow(label: "Amount", value: String(format: "%.2f", amount))
                    }
                    if let date = parsed.date {
                        InfoRow(label: "Date", value: formattedDate(from: date))
                    }
                    if let payment = parsed.paymentMethod {
                        InfoRow(label: "Payment", value: payment)
                    }
                }
            }
        }
        .padding(LASpacing.md)
        .background(
            RoundedRectangle(cornerRadius: LARadius.md, style: .continuous)
                .fill(Color.laSage.opacity(0.08))
        )
    }

    // MARK: - Load Image

    private func loadImage(from item: PhotosPickerItem?) async {
        guard let item = item else { return }
        do {
            if let data = try await item.loadTransferable(type: Data.self) {
                selectedImageData = data
                if let uiImage = UIImage(data: data) {
                    await extractText(from: uiImage)
                }
            }
        } catch {
            errorMessage = "Failed to load image: \(error.localizedDescription)"
        }
    }

    // MARK: - Extract Text

    private func extractText(from image: UIImage) async {
        guard let cgImage = image.cgImage else { return }
        isProcessing = true

        let request = VNRecognizeTextRequest { request, error in
            if let error = error {
                LALog("[DocumentScanner] Text recognition error: \(error.localizedDescription)")
                return
            }
            guard let observations = request.results as? [VNRecognizedTextObservation] else { return }
            let recognized = observations.compactMap { $0.topCandidates(1).first?.string }.joined(separator: "\n")
            Task { @MainActor in
                extractedText = recognized
                parsedReceipt = ReceiptParser.parseReceipt(from: recognized)
                // Auto-populate title from merchant name if title is still empty
                if documentTitle.isEmpty, let merchant = parsedReceipt?.merchantName {
                    documentTitle = merchant
                }
                // Auto-select receipts category when receipt data found
                if parsedReceipt?.totalAmount != nil {
                    selectedCategory = .receipts
                }
                LALog("[DocumentScanner] Receipt parsed: merchant=\(parsedReceipt?.merchantName ?? "nil"), amount=\(String(describing: parsedReceipt?.totalAmount))")
                isProcessing = false
            }
        }
        request.recognitionLevel = .accurate
        request.recognitionLanguages = ["en-US"]
        let handler = VNImageRequestHandler(cgImage: cgImage, options: [:])
        do {
            try handler.perform([request])
        } catch {
            LALog("[DocumentScanner] Failed to perform text recognition: \(error.localizedDescription)")
            isProcessing = false
        }
    }

    // MARK: - Save

    private func saveDocument() {
        guard let imageData = selectedImageData else { return }
        isProcessing = true
        let document = DocumentItem(title: documentTitle, category: selectedCategory)
        document.imageData = imageData
        document.extractedText = extractedText
        document.dateAdded = Date()
        context.insert(document)
        do {
            try context.save()
            LALog("[DocumentScanner] Document saved: \(document.title)")
            isProcessing = false
            showSaveAlert = true
        } catch {
            errorMessage = "Failed to save document: \(error.localizedDescription)"
            isProcessing = false
        }
    }
}
```

- [ ] **Step 2: Keep the helper types below the struct unchanged**

`InfoRow`, `formattedDate`, and the `#Preview` at the bottom of the file can stay as-is. The only change is the `DocumentScannerView` struct itself.

- [ ] **Step 3: Build and confirm**

`⌘B`. Expected: compiles cleanly.

- [ ] **Step 4: Commit**

```bash
git add "Life Admin/Views/DocumentScannerView.swift"
git commit -m "fix: redesign DocumentScannerView with LA design system; auto-fill title from receipt merchant"
```

---

### Task 5: Per-item notification lead times

**Files:**
- Modify: `Life Admin/Models.swift`
- Modify: `Life Admin/Views/AddItemView.swift`
- Modify: `Life Admin/NotificationEngine.swift`

Currently all reminders notify 3 days before due and all subscriptions notify 3 days before renewal — hardcoded in `NotificationEngine.scheduleReminder(leadDays: 3)`. A "Doctor's appointment" should notify 1 day before; a "Car insurance renewal" should notify 30 days before. This adds a `notificationLeadDays` field to both models so each item carries its own preference.

- [ ] **Step 1: Add `notificationLeadDays` to `ReminderItem` and `SubscriptionItem` in `Models.swift`**

In `Models.swift`, find `final class ReminderItem`. After `var colorHex: String = "3498DB"`, add:

```swift
var notificationLeadDays: Int = 3
```

Find `final class SubscriptionItem`. After `var colorHex: String = "2C3E6B"`, add:

```swift
var notificationLeadDays: Int = 3
```

SwiftData is schema-migration tolerant for new properties with defaults — no migration file needed.

- [ ] **Step 2: Add lead time picker to `reminderFields` in `AddItemView.swift`**

In `AddItemView`, add state:

```swift
@State private var reminderLeadDays: Int = 3
@State private var subscriptionLeadDays: Int = 3
```

In `reminderFields`, after the `Recurring` toggle, add:

```swift
FormField(label: "Notify me") {
    Picker("", selection: $reminderLeadDays) {
        Text("Same day").tag(0)
        Text("1 day before").tag(1)
        Text("3 days before").tag(3)
        Text("1 week before").tag(7)
        Text("2 weeks before").tag(14)
        Text("1 month before").tag(30)
    }
    .pickerStyle(.menu)
    .tint(Color.laNavy)
}
```

In `subscriptionFields`, after the `Contract End` field, add:

```swift
FormField(label: "Notify me") {
    Picker("", selection: $subscriptionLeadDays) {
        Text("3 days before").tag(3)
        Text("1 week before").tag(7)
        Text("2 weeks before").tag(14)
        Text("1 month before").tag(30)
    }
    .pickerStyle(.menu)
    .tint(Color.laNavy)
}
```

- [ ] **Step 3: Use per-item lead days in `save()`**

In `save()`, `.reminder` case, after creating `item`, add before `NotificationEngine.shared.scheduleReminder(item)`:

```swift
item.notificationLeadDays = reminderLeadDays
```

In `.subscription` case, after creating `sub`, add before `NotificationEngine.shared.scheduleSubscription(sub)`:

```swift
sub.notificationLeadDays = subscriptionLeadDays
```

- [ ] **Step 4: Update `NotificationEngine` to use per-item lead days**

In `NotificationEngine.swift`, update `scheduleReminder` to pass the item's own lead days when the default of 3 is not overridden by the caller. Change the signature default and internal call:

Find:
```swift
func scheduleReminder(_ item: ReminderItem, familyMember: FamilyMember? = nil, leadDays: Int = 3) {
```

Replace with:
```swift
func scheduleReminder(_ item: ReminderItem, familyMember: FamilyMember? = nil, leadDays: Int? = nil) {
    let effectiveLead = leadDays ?? item.notificationLeadDays
```

Then replace every reference to `leadDays` inside the function body with `effectiveLead`. The two references are in the guard for `triggerDate` and in `notificationBody(for:leadDays:)`:

```swift
guard let triggerDate = Calendar.current.date(byAdding: .day, value: -effectiveLead, to: item.dueDate) else {
```
```swift
content.body = notificationBody(for: item, leadDays: effectiveLead)
```
```swift
print("[NotificationEngine] Scheduled '\(titleCopy)' — trigger: \(triggerCopy.formatted(...))") // no change needed
```

Similarly for `scheduleSubscription`:

Find:
```swift
func scheduleSubscription(_ sub: SubscriptionItem, familyMember: FamilyMember? = nil, leadDays: Int = 3) {
```

Replace with:
```swift
func scheduleSubscription(_ sub: SubscriptionItem, familyMember: FamilyMember? = nil, leadDays: Int? = nil) {
    let effectiveLead = leadDays ?? sub.notificationLeadDays
```

Replace `leadDays` in function body with `effectiveLead` (two occurrences: `date(byAdding: .day, value: -effectiveLead` and the body string `"renewing in \(effectiveLead) days"`).

- [ ] **Step 5: Build and confirm**

`⌘B`. Any callers of `scheduleReminder(_, leadDays: 3)` or `scheduleSubscription(_, leadDays: 3)` still compile because `Int?` accepts `nil` — and explicit `Int` values still work as `Int?` is satisfied by `Int` directly.

Wait — `Int` is not automatically coerced to `Int?` in all call sites. Check all callers:

```bash
grep -rn "scheduleReminder\|scheduleSubscription" "/Users/jacobdale-rourke/Desktop/Life Admin/Life Admin/Life Admin/" --include="*.swift"
```

Any site that passes an explicit `leadDays:` integer argument will still compile. Sites that pass nothing now use `nil` (→ falls back to item's own field). `scheduleAll` passes no `leadDays` so it works correctly.

- [ ] **Step 6: Commit**

```bash
git add "Life Admin/Models.swift" "Life Admin/Views/AddItemView.swift" "Life Admin/NotificationEngine.swift"
git commit -m "feat: per-item notification lead time — set days before reminder/subscription alerts"
```

---

## Completion Checklist

After all 5 tasks:

- [ ] FAB (navy circle +) is visible above the floating tab bar on every screen
- [ ] Tapping the FAB opens BrainDumpSheet with keyboard auto-focused
- [ ] Saving a brain dump creates a ReminderItem and schedules a notification
- [ ] Tapping the search icon on the Dashboard opens GlobalSearchView
- [ ] Typing 2+ characters shows results grouped by type; tapping a result opens its detail sheet
- [ ] RenewalsView shows a horizontal bar chart of monthly spend by category (top 5)
- [ ] DocumentScannerView uses LA design tokens (no `.blue`, `.borderedProminent`, or `.roundedBorder`)
- [ ] When a scanned image contains a merchant name, `documentTitle` auto-fills with it
- [ ] When a receipt is detected, the category auto-sets to `.receipts`
- [ ] AddItemView reminder form has "Notify me" picker (same day → 1 month)
- [ ] AddItemView subscription form has "Notify me" picker (3 days → 1 month)
- [ ] Saved reminders/subscriptions fire notifications at their chosen lead time
