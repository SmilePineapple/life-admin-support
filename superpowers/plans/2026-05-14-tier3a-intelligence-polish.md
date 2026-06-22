# Tier 3a — Intelligence & Polish Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Add 6 features that make the app feel intelligent and thoughtful — spending insights, household starter templates, negotiation scripts, a household health score, VoiceOver accessibility, and family reaction emojis.

**Architecture:** Pure value-type engines (`SpendingInsightsEngine`, `LifeHealthScore`) compute results from existing SwiftData queries and feed focused view components. No new `@Model` classes required — only one additive field (`reactionEmoji: String?`) is added to `ReminderItem` (SwiftData tolerates this without migration). Template data is static Swift constants. All UI uses LA design tokens throughout.

**Tech Stack:** SwiftUI, SwiftData (`@Query`, `@Environment(\.modelContext)`), `@Environment(\.accessibilityReduceMotion)`, LA design system (LAFont, LAColors, LASpacing, LARadius, Color.laNavy etc.)

---

## File Map

| Task | Files |
|------|-------|
| 1 | Create `Life Admin/Managers/SpendingInsightsEngine.swift` · Modify `Life Admin/Views/RenewalsView.swift` |
| 2 | Create `Life Admin/Views/HouseholdTemplateView.swift` · Modify `Life Admin/Life_AdminApp.swift` |
| 3 | Create `Life Admin/Views/NegotiationScriptsView.swift` · Modify `Life Admin/Views/ProfileView.swift` |
| 4 | Create `Life Admin/Managers/LifeHealthScore.swift` · Create `Life Admin/Views/HealthScoreDetailView.swift` · Modify `Life Admin/Views/DashboardView.swift` |
| 5 | Modify `Life Admin/Views/DashboardView.swift` · Modify `Life Admin/ContentView.swift` |
| 6 | Modify `Life Admin/Models.swift` · Modify `Life Admin/Views/FamilyView.swift` · Modify `Life Admin/Views/DashboardView.swift` |

---

### Task 1: Spending Intelligence — "Cancel to Save" Insights

**Files:**
- Create: `Life Admin/Managers/SpendingInsightsEngine.swift`
- Modify: `Life Admin/Views/RenewalsView.swift`

Three rules are applied in sequence:
1. **Duplicate category**: 2+ active subscriptions in `.entertainment`, `.gaming`, or `.subscriptions` — suggest cancelling the cheapest
2. **Entertainment review**: 2+ active entertainment/gaming subscriptions — surface total and prompt review
3. **High single spend**: any active subscription > £30/month equivalent — flag it

- [ ] **Step 1: Create `SpendingInsightsEngine.swift`**

Create `/Users/jacobdale-rourke/Desktop/Life Admin/Life Admin/Life Admin/Managers/SpendingInsightsEngine.swift`:

```swift
import Foundation

struct SpendingInsight: Identifiable {
    let id = UUID()
    let title: String
    let detail: String
    let savingsAmount: Double?
    let icon: String
}

struct SpendingInsightsEngine {

    private static func monthly(for sub: SubscriptionItem) -> Double {
        switch sub.billingPeriod {
        case .weekly:    return sub.cost * 4.33
        case .monthly:   return sub.cost
        case .quarterly: return sub.cost / 3
        case .yearly:    return sub.cost / 12
        }
    }

    static func analyze(subscriptions: [SubscriptionItem], currency: Currency = .GBP) -> [SpendingInsight] {
        var insights: [SpendingInsight] = []
        let active = subscriptions.filter { $0.isActive }
        let sym = currency.symbol

        // Rule 1: duplicate category (entertainment / gaming / subscriptions only)
        let redundantCategories: Set<LifeCategory> = [.entertainment, .gaming, .subscriptions]
        let grouped = Dictionary(grouping: active.filter { redundantCategories.contains($0.category) }, by: \.category)
        for (category, subs) in grouped.sorted(by: { $0.key.rawValue < $1.key.rawValue }) where subs.count >= 2 {
            let sorted = subs.sorted { monthly(for: $0) < monthly(for: $1) }
            let cheapest = Array(sorted.dropLast())
            let savings = cheapest.reduce(0.0) { $0 + monthly(for: $1) }
            let names = cheapest.map(\.name).joined(separator: " and ")
            insights.append(SpendingInsight(
                title: "\(subs.count) \(category.rawValue.lowercased()) subscriptions",
                detail: "Cancelling \(names) would save \(sym)\(String(format: "%.2f", savings))/month.",
                savingsAmount: savings,
                icon: category.icon
            ))
        }

        // Rule 2: entertainment bundle review (avoids double-counting with Rule 1)
        let entertainmentCategories: Set<LifeCategory> = [.entertainment, .gaming]
        let entertainSubs = active.filter { entertainmentCategories.contains($0.category) }
        if entertainSubs.count >= 2 {
            let total = entertainSubs.reduce(0.0) { $0 + monthly(for: $1) }
            insights.append(SpendingInsight(
                title: "\(entertainSubs.count) entertainment subscriptions",
                detail: "\(sym)\(String(format: "%.2f", total))/month (\(sym)\(String(format: "%.2f", total * 12))/year) on entertainment. Worth a review?",
                savingsAmount: nil,
                icon: "tv.fill"
            ))
        }

        // Rule 3: high single spend > 30 per month equivalent
        for sub in active where monthly(for: sub) > 30 {
            let m = monthly(for: sub)
            insights.append(SpendingInsight(
                title: "\(sub.name) is a high spend",
                detail: "\(sym)\(String(format: "%.2f", m))/month (\(sym)\(String(format: "%.2f", m * 12))/year). Could you negotiate a better rate?",
                savingsAmount: nil,
                icon: "exclamationmark.circle.fill"
            ))
        }

        // Deduplicate by title and cap at 4
        var seen = Set<String>()
        return insights.filter { seen.insert($0.title).inserted }.prefix(4).map { $0 }
    }
}
```

- [ ] **Step 2: Add `insightsSection` to `RenewalsView.swift`**

Open `Life Admin/Views/RenewalsView.swift`.

In the `VStack` inside `var body`, insert `insightsSection` immediately after `spendChartSection`:

```swift
spendSummaryCard
spendChartSection
insightsSection    // ← add this line
if showTimeline {
```

Add the following computed property to `RenewalsView`, after `spendChartSection`:

```swift
// MARK: - Spending Insights

@ViewBuilder
private var insightsSection: some View {
    let insights = SpendingInsightsEngine.analyze(subscriptions: Array(subscriptions), currency: defaultCurrency)
    if !insights.isEmpty {
        VStack(alignment: .leading, spacing: LASpacing.md) {
            SectionHeader(title: "Insights", subtitle: "\(insights.count)")

            VStack(spacing: LASpacing.sm) {
                ForEach(insights) { insight in
                    InsightRow(insight: insight, currency: defaultCurrency)
                }
            }
            .padding(.horizontal, LASpacing.lg)
        }
    }
}
```

Add `InsightRow` as a file-private view at the bottom of `RenewalsView.swift`, before the `#Preview`:

```swift
private struct InsightRow: View {
    let insight: SpendingInsight
    let currency: Currency
    @Environment(\.colorScheme) private var colorScheme

    var body: some View {
        HStack(alignment: .top, spacing: LASpacing.md) {
            ZStack {
                Circle()
                    .fill(accentColor.opacity(0.12))
                    .frame(width: 36, height: 36)
                Image(systemName: insight.icon)
                    .font(.system(size: 14, weight: .semibold))
                    .foregroundStyle(accentColor)
            }
            VStack(alignment: .leading, spacing: 4) {
                Text(insight.title)
                    .font(LAFont.heading(14))
                    .foregroundStyle(LAColors.primaryText(colorScheme))
                Text(insight.detail)
                    .font(LAFont.body(13))
                    .foregroundStyle(Color.laSecondary)
                    .fixedSize(horizontal: false, vertical: true)
                if let savings = insight.savingsAmount {
                    Text("Save \(currency.symbol)\(String(format: "%.2f", savings))/mo")
                        .font(LAFont.micro(11))
                        .foregroundStyle(.white)
                        .padding(.horizontal, 10)
                        .padding(.vertical, 4)
                        .background(Capsule().fill(Color.laSage))
                }
            }
            Spacer(minLength: 0)
        }
        .padding(LASpacing.md)
        .background(
            RoundedRectangle(cornerRadius: LARadius.sm, style: .continuous)
                .fill(LAColors.card(colorScheme))
                .shadow(color: .black.opacity(0.04), radius: 6, x: 0, y: 2)
        )
    }

    private var accentColor: Color {
        insight.savingsAmount != nil ? Color.laSage : Color.laAmber
    }
}
```

- [ ] **Step 3: Build and confirm**

`⌘B`. Expected: compiles cleanly.

- [ ] **Step 4: Commit**

```bash
git add "Life Admin/Managers/SpendingInsightsEngine.swift" "Life Admin/Views/RenewalsView.swift"
git commit -m "feat: add spending insights engine with cancel-to-save suggestions"
```

---

### Task 2: Household Templates — Cold-Start Onboarding

**Files:**
- Create: `Life Admin/Views/HouseholdTemplateView.swift`
- Modify: `Life Admin/Life_AdminApp.swift`

A sheet appears once — immediately after onboarding completes — offering 4 curated starter templates. Tapping "Apply" inserts the template's reminder and appliance items into the SwiftData context. Tapping "Skip" records the preference and never shows again. The `hasAppliedTemplate` AppStorage flag gates display.

- [ ] **Step 1: Create `HouseholdTemplateView.swift`**

Create `/Users/jacobdale-rourke/Desktop/Life Admin/Life Admin/Life Admin/Views/HouseholdTemplateView.swift`:

```swift
import SwiftUI
import SwiftData

// MARK: - Template Data

struct HouseholdTemplate: Identifiable {
    let id = UUID()
    let name: String
    let emoji: String
    let description: String
    let colorHex: String
    let reminders: [(title: String, category: LifeCategory, daysFromNow: Int)]
    let appliances: [(name: String, category: LifeCategory)]

    static let all: [HouseholdTemplate] = [newHomeowner, familyWithKids, renter, petOwner]

    static let newHomeowner = HouseholdTemplate(
        name: "New Homeowner",
        emoji: "🏡",
        description: "Boiler, broadband, buildings insurance, and essential checks.",
        colorHex: "7A9E7E",
        reminders: [
            ("Annual boiler service", .home, 365),
            ("Buildings insurance renewal", .insurance, 365),
            ("Contents insurance renewal", .insurance, 365),
            ("Smoke alarm battery check", .home, 180),
            ("Broadband contract renewal", .bills, 365),
        ],
        appliances: [
            ("Boiler", .home),
            ("Washing Machine", .home),
            ("Dishwasher", .home),
        ]
    )

    static let familyWithKids = HouseholdTemplate(
        name: "Family with Kids",
        emoji: "👨‍👩‍👧",
        description: "School terms, health checks, and family milestone reminders.",
        colorHex: "D4956A",
        reminders: [
            ("Dental checkup — whole family", .health, 180),
            ("School uniform shop", .school, 60),
            ("Back to school supplies", .school, 90),
            ("Child vaccinations", .health, 365),
            ("Parents evening", .school, 90),
        ],
        appliances: [
            ("Refrigerator", .home),
            ("Washing Machine", .home),
        ]
    )

    static let renter = HouseholdTemplate(
        name: "Renter",
        emoji: "🔑",
        description: "Tenancy renewal, utilities, and deposit tracking.",
        colorHex: "6B8CAE",
        reminders: [
            ("Tenancy agreement renewal", .home, 365),
            ("Contents insurance renewal", .insurance, 365),
            ("Gas safety certificate check", .home, 365),
            ("Utility account review", .bills, 365),
            ("Deposit return reminder", .money, 30),
        ],
        appliances: [
            ("Washing Machine", .home),
            ("Refrigerator", .home),
        ]
    )

    static let petOwner = HouseholdTemplate(
        name: "Pet Owner",
        emoji: "🐾",
        description: "Vet visits, pet insurance, and vaccination reminders.",
        colorHex: "C47B5A",
        reminders: [
            ("Annual vet checkup", .pets, 365),
            ("Pet insurance renewal", .insurance, 365),
            ("Flea and worming treatment", .pets, 90),
            ("Vaccination booster", .pets, 365),
            ("Microchip registration review", .pets, 730),
        ],
        appliances: []
    )
}

// MARK: - View

struct HouseholdTemplateView: View {
    @Binding var hasAppliedTemplate: Bool
    @Environment(\.modelContext) private var context
    @Environment(\.colorScheme) private var colorScheme
    @State private var selectedTemplate: HouseholdTemplate? = nil
    @State private var applied = false

    var body: some View {
        NavigationStack {
            ScrollView(showsIndicators: false) {
                VStack(spacing: LASpacing.xl) {
                    VStack(spacing: LASpacing.sm) {
                        Text("Start with a template")
                            .font(LAFont.display(28))
                            .foregroundStyle(Color.laPrimary)
                            .multilineTextAlignment(.center)
                        Text("We'll add relevant reminders and appliances so you're not starting from scratch.")
                            .font(LAFont.body(15))
                            .foregroundStyle(Color.laSecondary)
                            .multilineTextAlignment(.center)
                    }
                    .padding(.horizontal, LASpacing.lg)
                    .padding(.top, LASpacing.md)

                    VStack(spacing: LASpacing.sm) {
                        ForEach(HouseholdTemplate.all) { template in
                            TemplateCard(
                                template: template,
                                isSelected: selectedTemplate?.id == template.id,
                                colorScheme: colorScheme
                            ) {
                                withAnimation(.spring(response: 0.3, dampingFraction: 0.75)) {
                                    selectedTemplate = selectedTemplate?.id == template.id ? nil : template
                                }
                            }
                        }
                    }
                    .padding(.horizontal, LASpacing.lg)

                    VStack(spacing: LASpacing.sm) {
                        Button {
                            if let t = selectedTemplate { applyTemplate(t) }
                            hasAppliedTemplate = true
                        } label: {
                            Text(selectedTemplate == nil ? "Continue without template" : "Apply \(selectedTemplate!.name)")
                                .font(LAFont.heading(16))
                                .foregroundStyle(.white)
                                .frame(maxWidth: .infinity)
                                .padding(.vertical, 16)
                                .background(
                                    RoundedRectangle(cornerRadius: LARadius.md, style: .continuous)
                                        .fill(selectedTemplate == nil ? Color.laNavy.opacity(0.4) : Color.laNavy)
                                )
                        }
                        .buttonStyle(.plain)
                        .padding(.horizontal, LASpacing.lg)

                        Button { hasAppliedTemplate = true } label: {
                            Text("Skip for now")
                                .font(LAFont.caption(13))
                                .foregroundStyle(Color.laSecondary)
                        }
                    }
                    .padding(.bottom, LASpacing.xl)
                }
            }
            .navigationTitle("")
            .navigationBarTitleDisplayMode(.inline)
        }
        .presentationDetents([.large])
        .presentationDragIndicator(.visible)
    }

    private func applyTemplate(_ template: HouseholdTemplate) {
        let now = Date()
        for r in template.reminders {
            let due = Calendar.current.date(byAdding: .day, value: r.daysFromNow, to: now) ?? now
            let item = ReminderItem(title: r.title, category: r.category, dueDate: due)
            context.insert(item)
        }
        for a in template.appliances {
            let appliance = ApplianceItem(name: a.name, category: a.category)
            context.insert(appliance)
        }
        try? context.save()
        LALog("[HouseholdTemplateView] Applied template '\(template.name)' — \(template.reminders.count) reminders, \(template.appliances.count) appliances")
    }
}

// MARK: - Template Card

private struct TemplateCard: View {
    let template: HouseholdTemplate
    let isSelected: Bool
    let colorScheme: ColorScheme
    let action: () -> Void

    private var accent: Color { Color(hex: template.colorHex) }

    var body: some View {
        Button(action: action) {
            HStack(spacing: LASpacing.md) {
                Text(template.emoji)
                    .font(.system(size: 28))
                    .frame(width: 44, height: 44)
                    .background(Circle().fill(accent.opacity(0.12)))

                VStack(alignment: .leading, spacing: 4) {
                    Text(template.name)
                        .font(LAFont.heading(15))
                        .foregroundStyle(LAColors.primaryText(colorScheme))
                    Text(template.description)
                        .font(LAFont.body(13))
                        .foregroundStyle(Color.laSecondary)
                        .fixedSize(horizontal: false, vertical: true)
                    Text("\(template.reminders.count) reminders · \(template.appliances.count) appliances")
                        .font(LAFont.micro(11))
                        .foregroundStyle(accent)
                }

                Spacer()

                ZStack {
                    Circle()
                        .strokeBorder(isSelected ? accent : Color.laTertiary, lineWidth: 2)
                        .frame(width: 22, height: 22)
                    if isSelected {
                        Circle()
                            .fill(accent)
                            .frame(width: 12, height: 12)
                    }
                }
            }
            .padding(LASpacing.md)
            .background(
                RoundedRectangle(cornerRadius: LARadius.md, style: .continuous)
                    .fill(isSelected ? accent.opacity(0.06) : LAColors.card(colorScheme))
                    .overlay(
                        RoundedRectangle(cornerRadius: LARadius.md, style: .continuous)
                            .strokeBorder(isSelected ? accent.opacity(0.4) : Color.clear, lineWidth: 1.5)
                    )
                    .shadow(color: .black.opacity(0.04), radius: 6, x: 0, y: 2)
            )
        }
        .buttonStyle(.plain)
    }
}
```

- [ ] **Step 2: Modify `Life_AdminApp.swift` to show template sheet**

Open `Life Admin/Life_AdminApp.swift`. Add `@AppStorage("hasAppliedTemplate")` immediately below the `cloudSyncEnabled` AppStorage line:

```swift
@AppStorage("cloudSyncEnabled") private var cloudSyncEnabled = true
@AppStorage("hasAppliedTemplate") private var hasAppliedTemplate = false
```

Replace the `if hasCompletedOnboarding` branch in `var body: some Scene`:

```swift
if hasCompletedOnboarding {
    ContentView()
        .task { await scheduleNotificationsOnLaunch() }
        .environmentObject(storeKitManager!)
        .onOpenURL { handleDeepLink($0) }
        .sheet(isPresented: .init(
            get: { !hasAppliedTemplate },
            set: { if !$0 { hasAppliedTemplate = true } }
        )) {
            HouseholdTemplateView(hasAppliedTemplate: $hasAppliedTemplate)
        }
} else {
    OnboardingView(hasCompletedOnboarding: $hasCompletedOnboarding)
        .environmentObject(storeKitManager!)
}
```

- [ ] **Step 3: Build and confirm**

`⌘B`. Expected: compiles cleanly.

- [ ] **Step 4: Commit**

```bash
git add "Life Admin/Views/HouseholdTemplateView.swift" "Life Admin/Life_AdminApp.swift"
git commit -m "feat: add household starter templates to solve cold-start problem"
```

---

### Task 3: Subscription Cost Negotiation Scripts

**Files:**
- Create: `Life Admin/Views/NegotiationScriptsView.swift`
- Modify: `Life Admin/Views/ProfileView.swift`

Static premium content: guided scripts for calling broadband, mobile, car insurance, and home insurance providers. Accessed from the Support section of ProfileView. No external API, no model changes — pure in-app content with a polished LA design presentation.

- [ ] **Step 1: Create `NegotiationScriptsView.swift`**

Create `/Users/jacobdale-rourke/Desktop/Life Admin/Life Admin/Life Admin/Views/NegotiationScriptsView.swift`:

```swift
import SwiftUI

// MARK: - Data

struct NegotiationScript: Identifiable {
    let id = UUID()
    let category: String
    let icon: String
    let colorHex: String
    let hook: String
    let beforeYouCall: [String]
    let script: String
    let proTip: String
}

private let scripts: [NegotiationScript] = [
    NegotiationScript(
        category: "Broadband",
        icon: "wifi",
        colorHex: "6B8CAE",
        hook: "Loyalty rarely pays. Providers save their best deals for customers threatening to leave.",
        beforeYouCall: [
            "Find a comparable deal with a competitor (e.g. Sky, BT, Virgin Media).",
            "Know your current monthly cost and how long you've been a customer.",
            "Check if you're in or out of contract.",
        ],
        script: """
            "Hi, I've been a customer for [X years] and I'm currently paying £[amount]/month. I've been looking at other providers and I can get the same speed with [Competitor] for £[lower amount]. I'd like to stay if you can match that — could you put me through to your retentions team?"

            If they can't match it: "In that case, I'd like to start the cancellation process please."

            (Nine times out of ten, retentions will offer a better deal.)
            """,
        proTip: "Call on a weekday morning for shorter hold times. Have your account number ready."
    ),
    NegotiationScript(
        category: "Mobile",
        icon: "phone.fill",
        colorHex: "7A9E7E",
        hook: "Your contract end date is your greatest leverage. Start negotiating 30–60 days before it expires.",
        beforeYouCall: [
            "Know your contract end date.",
            "Check SIM-only deals on Smarty, iD Mobile, or VOXI as benchmarks.",
            "Note your average data usage from your provider's app.",
        ],
        script: """
            "My contract ends on [date] and I'm reviewing my options. I've seen SIM-only deals for [competitor deal]. I've been a customer for [X years] — what's the best you can offer me to stay on a new contract or SIM-only?"

            Push for: reduced monthly cost, more data, or a new handset at the same price.
            """,
        proTip: "If you're happy with your phone, a SIM-only deal after contract end is almost always cheaper than renewing."
    ),
    NegotiationScript(
        category: "Car Insurance",
        icon: "car.fill",
        colorHex: "D4956A",
        hook: "Never auto-renew. The loyalty penalty is real — insurers charge more for staying than for switching.",
        beforeYouCall: [
            "Run a comparison on Compare the Market or Go Compare 3–4 weeks before renewal.",
            "Screenshot the cheapest equivalent quote.",
            "Have your current renewal notice in front of you.",
        ],
        script: """
            "I've received my renewal quote of £[amount]. I've been a customer for [X years] and I've found equivalent cover for £[cheaper amount] with [Competitor]. Can you match or beat that price?"

            If they can't: switch. Auto-switching takes 10 minutes and often saves £100–300/year.
            """,
        proTip: "The optimal time to buy car insurance is 23–26 days before your renewal date. Prices rise sharply in the final week."
    ),
    NegotiationScript(
        category: "Home Insurance",
        icon: "house.fill",
        colorHex: "C47B5A",
        hook: "Home insurance premiums rise by an average of 30% when auto-renewed. Shop around every year.",
        beforeYouCall: [
            "Get a comparison quote 30–60 days before renewal (Compare the Market, MoneySuperMarket).",
            "Note any changes to your home (new roof, security improvements) that might lower premiums.",
            "Have your buildings and contents values handy.",
        ],
        script: """
            "I've been a customer for [X years] and I've received a renewal quote of £[amount]. I've found equivalent cover elsewhere for £[lower amount]. Can you match that to keep my business?"

            Key point: mention if you've made any home improvements — new locks, smoke alarms, or security lights can reduce premiums.
            """,
        proTip: "Combining buildings and contents with the same insurer often unlocks a multi-policy discount."
    ),
]

// MARK: - View

struct NegotiationScriptsView: View {
    @Environment(\.colorScheme) private var colorScheme
    @State private var expandedId: UUID? = nil

    var body: some View {
        ScrollView(showsIndicators: false) {
            VStack(spacing: LASpacing.xl) {
                // Header
                VStack(alignment: .leading, spacing: LASpacing.sm) {
                    Text("Save on Bills")
                        .font(LAFont.display(28))
                        .foregroundStyle(Color.laPrimary)
                    Text("Proven scripts to negotiate lower bills. Most calls take under 10 minutes.")
                        .font(LAFont.body(15))
                        .foregroundStyle(Color.laSecondary)
                }
                .frame(maxWidth: .infinity, alignment: .leading)
                .padding(.horizontal, LASpacing.lg)
                .padding(.top, LASpacing.md)

                VStack(spacing: LASpacing.sm) {
                    ForEach(scripts) { script in
                        ScriptCard(
                            script: script,
                            isExpanded: expandedId == script.id,
                            colorScheme: colorScheme
                        ) {
                            withAnimation(.spring(response: 0.35, dampingFraction: 0.78)) {
                                expandedId = expandedId == script.id ? nil : script.id
                            }
                        }
                    }
                }
                .padding(.horizontal, LASpacing.lg)
                .padding(.bottom, LASpacing.xxl)
            }
        }
        .navigationTitle("Negotiation Scripts")
        .navigationBarTitleDisplayMode(.inline)
    }
}

// MARK: - Script Card

private struct ScriptCard: View {
    let script: NegotiationScript
    let isExpanded: Bool
    let colorScheme: ColorScheme
    let action: () -> Void

    private var accent: Color { Color(hex: script.colorHex) }

    var body: some View {
        VStack(alignment: .leading, spacing: 0) {
            // Header row (always visible)
            Button(action: action) {
                HStack(spacing: LASpacing.md) {
                    ZStack {
                        Circle()
                            .fill(accent.opacity(0.12))
                            .frame(width: 40, height: 40)
                        Image(systemName: script.icon)
                            .font(.system(size: 16, weight: .semibold))
                            .foregroundStyle(accent)
                    }
                    VStack(alignment: .leading, spacing: 2) {
                        Text(script.category)
                            .font(LAFont.heading(15))
                            .foregroundStyle(LAColors.primaryText(colorScheme))
                        Text(script.hook)
                            .font(LAFont.body(13))
                            .foregroundStyle(Color.laSecondary)
                            .lineLimit(isExpanded ? nil : 1)
                    }
                    Spacer()
                    Image(systemName: isExpanded ? "chevron.up" : "chevron.down")
                        .font(.system(size: 12, weight: .semibold))
                        .foregroundStyle(Color.laTertiary)
                }
                .padding(LASpacing.md)
            }
            .buttonStyle(.plain)

            // Expanded content
            if isExpanded {
                VStack(alignment: .leading, spacing: LASpacing.md) {
                    Divider()
                        .padding(.horizontal, LASpacing.md)

                    // Before you call
                    VStack(alignment: .leading, spacing: LASpacing.sm) {
                        Label("Before you call", systemImage: "checklist")
                            .font(LAFont.caption(12))
                            .foregroundStyle(accent)
                            .textCase(.uppercase)
                            .tracking(0.8)
                        ForEach(script.beforeYouCall, id: \.self) { step in
                            HStack(alignment: .top, spacing: LASpacing.sm) {
                                Image(systemName: "checkmark.circle.fill")
                                    .font(.system(size: 13))
                                    .foregroundStyle(accent.opacity(0.7))
                                    .padding(.top, 1)
                                Text(step)
                                    .font(LAFont.body(14))
                                    .foregroundStyle(Color.laSecondary)
                                    .fixedSize(horizontal: false, vertical: true)
                            }
                        }
                    }
                    .padding(.horizontal, LASpacing.md)

                    // Script
                    VStack(alignment: .leading, spacing: LASpacing.sm) {
                        Label("What to say", systemImage: "quote.bubble.fill")
                            .font(LAFont.caption(12))
                            .foregroundStyle(accent)
                            .textCase(.uppercase)
                            .tracking(0.8)
                        Text(script.script)
                            .font(LAFont.body(14))
                            .foregroundStyle(LAColors.primaryText(colorScheme))
                            .fixedSize(horizontal: false, vertical: true)
                            .padding(LASpacing.md)
                            .background(
                                RoundedRectangle(cornerRadius: LARadius.sm, style: .continuous)
                                    .fill(accent.opacity(0.06))
                            )
                    }
                    .padding(.horizontal, LASpacing.md)

                    // Pro tip
                    HStack(alignment: .top, spacing: LASpacing.sm) {
                        Image(systemName: "lightbulb.fill")
                            .font(.system(size: 13))
                            .foregroundStyle(Color.laAmber)
                        Text(script.proTip)
                            .font(LAFont.body(13))
                            .foregroundStyle(Color.laSecondary)
                            .fixedSize(horizontal: false, vertical: true)
                    }
                    .padding(LASpacing.md)
                    .background(
                        RoundedRectangle(cornerRadius: LARadius.sm, style: .continuous)
                            .fill(Color.laAmber.opacity(0.07))
                    )
                    .padding(.horizontal, LASpacing.md)
                    .padding(.bottom, LASpacing.md)
                }
            }
        }
        .background(
            RoundedRectangle(cornerRadius: LARadius.md, style: .continuous)
                .fill(LAColors.card(colorScheme))
                .shadow(color: .black.opacity(0.04), radius: 6, x: 0, y: 2)
        )
    }
}
```

- [ ] **Step 2: Add entry point to `ProfileView.swift`**

Open `Life Admin/Views/ProfileView.swift`. Find the Support section inside `settingsSections` (around line 651). It looks like:

```swift
SettingsSection(title: "Support") {
```

Add a navigation link row as the first item inside that `SettingsSection`:

```swift
SettingsSection(title: "Support") {
    NavigationLink {
        NegotiationScriptsView()
    } label: {
        HStack(spacing: LASpacing.md) {
            ZStack {
                Circle()
                    .fill(Color.laSage.opacity(0.12))
                    .frame(width: 32, height: 32)
                Image(systemName: "banknote.fill")
                    .font(.system(size: 14, weight: .semibold))
                    .foregroundStyle(Color.laSage)
            }
            VStack(alignment: .leading, spacing: 2) {
                Text("Save on Bills")
                    .font(LAFont.body(15))
                    .foregroundStyle(LAColors.primaryText(colorScheme))
                Text("Negotiation scripts for broadband, mobile & insurance")
                    .font(LAFont.caption(12))
                    .foregroundStyle(Color.laSecondary)
            }
            Spacer()
        }
        .padding(.vertical, 4)
    }
    // ... existing support rows follow
```

(The `// ... existing support rows follow` comment is a reminder — do NOT delete the existing rows below, just prepend the NavigationLink above them.)

- [ ] **Step 3: Build and confirm**

`⌘B`. Expected: compiles cleanly. Navigate to Profile → Support section and confirm "Save on Bills" appears.

- [ ] **Step 4: Commit**

```bash
git add "Life Admin/Views/NegotiationScriptsView.swift" "Life Admin/Views/ProfileView.swift"
git commit -m "feat: add subscription negotiation scripts premium content in Profile"
```

---

### Task 4: Life Health Score Dashboard Card

**Files:**
- Create: `Life Admin/Managers/LifeHealthScore.swift`
- Create: `Life Admin/Views/HealthScoreDetailView.swift`
- Modify: `Life Admin/Views/DashboardView.swift`

A single 0–100 score displayed as a subtle dashboard card framed as "Your household is 84% sorted." Four equal components of 25 pts each: reminders on time, subscriptions tracked, documents stored, appliances logged. Tapping reveals a breakdown sheet.

- [ ] **Step 1: Create `LifeHealthScore.swift`**

Create `/Users/jacobdale-rourke/Desktop/Life Admin/Life Admin/Life Admin/Managers/LifeHealthScore.swift`:

```swift
import Foundation

struct HealthScoreFactor: Identifiable {
    let id = UUID()
    let label: String
    let icon: String
    let earned: Int
    let max: Int
    let detail: String
}

struct HealthScoreResult {
    let score: Int
    let factors: [HealthScoreFactor]
    var label: String {
        switch score {
        case 90...100: return "Excellent — everything in order."
        case 75..<90:  return "Looking good — a few things to tidy up."
        case 50..<75:  return "Getting there — add more to improve."
        default:       return "Just getting started — build your household profile."
        }
    }
}

struct LifeHealthScore {
    static func calculate(
        reminders: [ReminderItem],
        subscriptions: [SubscriptionItem],
        documents: [DocumentItem],
        appliances: [ApplianceItem]
    ) -> HealthScoreResult {
        // Factor 1: Reminders on time (25 pts) — start at 25, -5 per overdue item
        let overdueCount = reminders.filter { !$0.isCompleted && $0.daysUntil < 0 }.count
        let reminderPts = max(0, 25 - overdueCount * 5)

        // Factor 2: Subscriptions tracked (25 pts) — each subscription = 5 pts, max 25
        let subPts = min(25, subscriptions.filter { $0.isActive }.count * 5)

        // Factor 3: Documents catalogued (25 pts) — each document = 5 pts, max 25
        let docPts = min(25, documents.count * 5)

        // Factor 4: Appliances logged (25 pts) — each appliance = 5 pts, max 25
        let appPts = min(25, appliances.count * 5)

        let total = reminderPts + subPts + docPts + appPts

        let factors = [
            HealthScoreFactor(
                label: "Reminders on time",
                icon: "checkmark.circle.fill",
                earned: reminderPts,
                max: 25,
                detail: overdueCount == 0 ? "Nothing overdue." : "\(overdueCount) overdue item\(overdueCount == 1 ? "" : "s")."
            ),
            HealthScoreFactor(
                label: "Subscriptions tracked",
                icon: "arrow.clockwise.circle.fill",
                earned: subPts,
                max: 25,
                detail: subPts == 25 ? "5+ subscriptions logged." : "\(subscriptions.filter { $0.isActive }.count) of 5 logged."
            ),
            HealthScoreFactor(
                label: "Documents catalogued",
                icon: "doc.fill",
                earned: docPts,
                max: 25,
                detail: docPts == 25 ? "5+ documents stored." : "\(documents.count) of 5 stored."
            ),
            HealthScoreFactor(
                label: "Appliances logged",
                icon: "wrench.and.screwdriver.fill",
                earned: appPts,
                max: 25,
                detail: appPts == 25 ? "5+ appliances tracked." : "\(appliances.count) of 5 tracked."
            ),
        ]

        return HealthScoreResult(score: total, factors: factors)
    }
}
```

- [ ] **Step 2: Create `HealthScoreDetailView.swift`**

Create `/Users/jacobdale-rourke/Desktop/Life Admin/Life Admin/Life Admin/Views/HealthScoreDetailView.swift`:

```swift
import SwiftUI
import SwiftData

struct HealthScoreDetailView: View {
    @Query(sort: \ReminderItem.dueDate) private var reminders: [ReminderItem]
    @Query(sort: \SubscriptionItem.renewalDate) private var subscriptions: [SubscriptionItem]
    @Query(sort: \DocumentItem.dateAdded) private var documents: [DocumentItem]
    @Query private var appliances: [ApplianceItem]
    @Environment(\.colorScheme) private var colorScheme
    @Environment(\.dismiss) private var dismiss

    private var result: HealthScoreResult {
        LifeHealthScore.calculate(
            reminders: Array(reminders),
            subscriptions: Array(subscriptions),
            documents: Array(documents),
            appliances: Array(appliances)
        )
    }

    var body: some View {
        NavigationStack {
            ScrollView(showsIndicators: false) {
                VStack(spacing: LASpacing.xl) {
                    // Big score
                    VStack(spacing: LASpacing.sm) {
                        ZStack {
                            Circle()
                                .strokeBorder(Color.laNavy.opacity(0.12), lineWidth: 8)
                                .frame(width: 120, height: 120)
                            Circle()
                                .trim(from: 0, to: CGFloat(result.score) / 100)
                                .stroke(scoreColor, style: StrokeStyle(lineWidth: 8, lineCap: .round))
                                .frame(width: 120, height: 120)
                                .rotationEffect(.degrees(-90))
                                .animation(.spring(response: 0.8, dampingFraction: 0.75), value: result.score)
                            VStack(spacing: 2) {
                                Text("\(result.score)")
                                    .font(LAFont.display(34))
                                    .foregroundStyle(scoreColor)
                                Text("/ 100")
                                    .font(LAFont.caption(13))
                                    .foregroundStyle(Color.laSecondary)
                            }
                        }
                        Text(result.label)
                            .font(LAFont.body(15))
                            .foregroundStyle(Color.laSecondary)
                            .multilineTextAlignment(.center)
                    }
                    .padding(.top, LASpacing.lg)

                    // Factors
                    VStack(spacing: LASpacing.sm) {
                        ForEach(result.factors) { factor in
                            FactorRow(factor: factor, colorScheme: colorScheme)
                        }
                    }
                    .padding(.horizontal, LASpacing.lg)
                    .padding(.bottom, LASpacing.xxl)
                }
            }
            .navigationTitle("Household Score")
            .navigationBarTitleDisplayMode(.inline)
            .toolbar {
                ToolbarItem(placement: .navigationBarTrailing) {
                    Button("Done") { dismiss() }
                        .foregroundStyle(Color.laNavy)
                }
            }
        }
    }

    private var scoreColor: Color {
        switch result.score {
        case 90...100: return Color.laSage
        case 75..<90:  return Color.laNavy
        case 50..<75:  return Color.laAmber
        default:       return Color.laTerracotta
        }
    }
}

private struct FactorRow: View {
    let factor: HealthScoreFactor
    let colorScheme: ColorScheme

    var body: some View {
        HStack(spacing: LASpacing.md) {
            ZStack {
                Circle()
                    .fill(barColor.opacity(0.12))
                    .frame(width: 36, height: 36)
                Image(systemName: factor.icon)
                    .font(.system(size: 14, weight: .semibold))
                    .foregroundStyle(barColor)
            }
            VStack(alignment: .leading, spacing: 4) {
                HStack {
                    Text(factor.label)
                        .font(LAFont.heading(14))
                        .foregroundStyle(LAColors.primaryText(colorScheme))
                    Spacer()
                    Text("\(factor.earned)/\(factor.max)")
                        .font(LAFont.caption(12))
                        .foregroundStyle(Color.laSecondary)
                }
                GeometryReader { geo in
                    ZStack(alignment: .leading) {
                        RoundedRectangle(cornerRadius: 4, style: .continuous)
                            .fill(Color.laTertiary.opacity(0.2))
                            .frame(height: 6)
                        RoundedRectangle(cornerRadius: 4, style: .continuous)
                            .fill(barColor)
                            .frame(width: geo.size.width * CGFloat(factor.earned) / CGFloat(factor.max), height: 6)
                            .animation(.spring(response: 0.6, dampingFraction: 0.8), value: factor.earned)
                    }
                }
                .frame(height: 6)
                Text(factor.detail)
                    .font(LAFont.body(12))
                    .foregroundStyle(Color.laSecondary)
            }
        }
        .padding(LASpacing.md)
        .background(
            RoundedRectangle(cornerRadius: LARadius.sm, style: .continuous)
                .fill(LAColors.card(colorScheme))
                .shadow(color: .black.opacity(0.04), radius: 6, x: 0, y: 2)
        )
    }

    private var barColor: Color {
        let pct = Double(factor.earned) / Double(factor.max)
        if pct >= 1.0 { return Color.laSage }
        if pct >= 0.5 { return Color.laNavy }
        return Color.laAmber
    }
}
```

- [ ] **Step 3: Add `@Query private var appliances` to `DashboardView` and add `healthScoreCard`**

Open `Life Admin/Views/DashboardView.swift`.

Add the `appliances` query directly below the `documents` query (line 9):

```swift
@Query(sort: \DocumentItem.dateAdded) private var documents: [DocumentItem]
@Query private var appliances: [ApplianceItem]                                // ← add this line
@Environment(\.colorScheme) private var colorScheme
```

Add `@State private var showHealthScore = false` below the other `@State` declarations:

```swift
@State private var selectedCategory: LifeCategory? = nil
@State private var showHealthScore = false                                    // ← add this line
```

In `var body`, insert `healthScoreCard` between `heroSection` and `subscriptionsEmptyStateSection`:

```swift
heroSection
healthScoreCard                // ← add this line
subscriptionsEmptyStateSection
```

Add the sheet at the end of `var body`'s modifier chain:

```swift
.sheet(item: $selectedCategory) { cat in CategoryDetailView(category: cat) }
.sheet(isPresented: $showHealthScore) { HealthScoreDetailView() }            // ← add this line
.onAppear { ... }
```

Add `healthScoreCard` as a private computed property after `heroSection`:

```swift
// MARK: - Health Score

private var healthScoreCard: some View {
    let result = LifeHealthScore.calculate(
        reminders: Array(reminders),
        subscriptions: Array(subscriptions),
        documents: Array(documents),
        appliances: Array(appliances)
    )
    return Button { showHealthScore = true } label: {
        HStack(spacing: LASpacing.md) {
            ZStack {
                Circle()
                    .strokeBorder(scoreColor(for: result.score).opacity(0.2), lineWidth: 3)
                    .frame(width: 44, height: 44)
                Circle()
                    .trim(from: 0, to: CGFloat(result.score) / 100)
                    .stroke(scoreColor(for: result.score), style: StrokeStyle(lineWidth: 3, lineCap: .round))
                    .frame(width: 44, height: 44)
                    .rotationEffect(.degrees(-90))
                Text("\(result.score)")
                    .font(LAFont.micro(11))
                    .foregroundStyle(scoreColor(for: result.score))
            }
            VStack(alignment: .leading, spacing: 2) {
                Text("Your household is \(result.score)% sorted")
                    .font(LAFont.heading(14))
                    .foregroundStyle(LAColors.primaryText(colorScheme))
                Text(result.label)
                    .font(LAFont.body(13))
                    .foregroundStyle(Color.laSecondary)
            }
            Spacer()
            Image(systemName: "chevron.right")
                .font(.system(size: 12, weight: .semibold))
                .foregroundStyle(Color.laTertiary)
        }
        .padding(LASpacing.md)
        .background(
            RoundedRectangle(cornerRadius: LARadius.md, style: .continuous)
                .fill(LAColors.card(colorScheme))
                .shadow(color: .black.opacity(colorScheme == .dark ? 0.2 : 0.05), radius: 8, x: 0, y: 2)
        )
        .padding(.horizontal, LASpacing.lg)
    }
    .buttonStyle(.plain)
}

private func scoreColor(for score: Int) -> Color {
    switch score {
    case 90...100: return Color.laSage
    case 75..<90:  return Color.laNavy
    case 50..<75:  return Color.laAmber
    default:       return Color.laTerracotta
    }
}
```

- [ ] **Step 4: Build and confirm**

`⌘B`. Expected: compiles cleanly.

- [ ] **Step 5: Commit**

```bash
git add "Life Admin/Managers/LifeHealthScore.swift" "Life Admin/Views/HealthScoreDetailView.swift" "Life Admin/Views/DashboardView.swift"
git commit -m "feat: add Life Health Score dashboard card with breakdown sheet"
```

---

### Task 5: Accessibility — VoiceOver & Reduced Motion

**Files:**
- Modify: `Life Admin/Views/DashboardView.swift`
- Modify: `Life Admin/ContentView.swift`

Three targeted improvements: (1) disable the hero gradient animation when the user has enabled Reduce Motion, (2) add accessibility labels/hints to `ThisWeekRow` and `TabBarItem`, (3) combine the hero section into a single accessibility element.

- [ ] **Step 1: Add `reduceMotion` to `DashboardView` and guard hero animation**

Open `Life Admin/Views/DashboardView.swift`.

Add `@Environment(\.accessibilityReduceMotion) private var reduceMotion` immediately after `@Environment(\.colorScheme)`:

```swift
@Environment(\.colorScheme) private var colorScheme
@Environment(\.accessibilityReduceMotion) private var reduceMotion
```

Find the `.onAppear` call at the end of `var body`:

```swift
.onAppear { withAnimation(.easeInOut(duration: 1.6).repeatForever(autoreverses: true)) { animateHero = true } }
```

Replace it with:

```swift
.onAppear {
    guard !reduceMotion else { return }
    withAnimation(.easeInOut(duration: 1.6).repeatForever(autoreverses: true)) { animateHero = true }
}
```

- [ ] **Step 2: Add accessibility to `heroSection`**

Find `private var heroSection: some View` in `DashboardView.swift`. Add `.accessibilityElement(children: .combine)` and `.accessibilityLabel` to the outer `ZStack`:

```swift
private var heroSection: some View {
    ZStack(alignment: .bottomLeading) {
        heroGradient
            .frame(height: 120)
            .clipped()

        VStack(alignment: .leading, spacing: 4) {
            Text(greetingText)
                ...
            Text("Good \(timeOfDay)\(displayFirstName.isEmpty ? "" : ", \(displayFirstName)")")
                ...
            Text(heroSubtitle)
                ...
        }
        .padding(.horizontal, LASpacing.lg)
        .padding(.bottom, LASpacing.md)
    }
    .accessibilityElement(children: .combine)
    .accessibilityLabel("Good \(timeOfDay)\(displayFirstName.isEmpty ? "" : ", \(displayFirstName)"). \(heroSubtitle)")
}
```

- [ ] **Step 3: Add accessibility labels to `ThisWeekRow`**

Find `struct ThisWeekRow: View` in `DashboardView.swift`. The entire card is a Button in its callers. Add `.accessibilityElement(children: .combine)` and `.accessibilityLabel` on the inner `HStack` that forms the card:

The whole content of `var body: some View` in `ThisWeekRow` ends with the outer HStack background. Add after the last line of the `.background(...)` modifier:

```swift
        .accessibilityElement(children: .combine)
        .accessibilityLabel("\(item.title), \(item.familyMemberName.isEmpty ? "" : "for \(item.familyMemberName), ")\(item.dueDateLabel)")
        .accessibilityHint("Tap to view details")
```

The full `ThisWeekRow.var body` should end like:

```swift
    var body: some View {
        HStack(spacing: LASpacing.md) {
            // ... existing content ...
        }
        .padding(LASpacing.md)
        .background(
            RoundedRectangle(cornerRadius: LARadius.sm, style: .continuous)
                .fill(LAColors.card(colorScheme))
                .shadow(color: .black.opacity(0.04), radius: 6, x: 0, y: 2)
        )
        .accessibilityElement(children: .combine)
        .accessibilityLabel("\(item.title)\(item.familyMemberName.isEmpty ? "" : ", for \(item.familyMemberName)"), \(item.dueDateLabel)")
        .accessibilityHint("Tap to view details")
    }
```

- [ ] **Step 4: Add accessibility to `TabBarItem` in `ContentView.swift`**

Open `Life Admin/ContentView.swift`. Find `struct TabBarItem: View`. The `Button(action: action)` contains a `VStack`. Add `.accessibilityLabel` and `.accessibilityHint` to the outer `Button`:

```swift
    var body: some View {
        Button(action: action) {
            VStack(spacing: 3) {
                Image(systemName: tab.icon)
                    ...
                Text(tab.label)
                    ...
            }
            .frame(maxWidth: .infinity)
            .contentShape(Rectangle())
        }
        .buttonStyle(.plain)
        .animation(.spring(response: 0.3, dampingFraction: 0.72), value: isSelected)
        .accessibilityLabel(tab.label)
        .accessibilityHint(isSelected ? "Currently selected" : "Switch to \(tab.label)")
        .accessibilityAddTraits(isSelected ? .isSelected : [])
    }
```

- [ ] **Step 5: Build and confirm**

`⌘B`. Expected: compiles cleanly. Enable VoiceOver in iOS Simulator (Settings → Accessibility → VoiceOver) and verify the tab bar announces labels and the hero section reads the greeting.

- [ ] **Step 6: Commit**

```bash
git add "Life Admin/Views/DashboardView.swift" "Life Admin/ContentView.swift"
git commit -m "feat: add VoiceOver labels and reduce-motion guard for hero animation"
```

---

### Task 6: Family Reaction Emojis

**Files:**
- Modify: `Life Admin/Models.swift`
- Modify: `Life Admin/Views/FamilyView.swift`
- Modify: `Life Admin/Views/DashboardView.swift`

Each `ReminderItem` gets a `reactionEmoji: String?` field. In `FamilyView`, each reminder row gains a compact emoji tray (✅ 👀 ❓ 💪 ⏰) that sets the reaction. `ThisWeekRow` shows a subtle badge if a reaction is set. SwiftData handles new optional fields with defaults without a migration file.

- [ ] **Step 1: Add `reactionEmoji` to `ReminderItem` in `Models.swift`**

Open `Life Admin/Models.swift`. Find `final class ReminderItem`. After the `notificationLeadDays` field, add:

```swift
var notificationLeadDays: Int = 3
var reactionEmoji: String? = nil
```

- [ ] **Step 2: Show reaction badge in `ThisWeekRow`**

Open `Life Admin/Views/DashboardView.swift`. Find `struct ThisWeekRow`. In the `HStack`, replace the `Spacer()` + date label section with:

```swift
            Spacer()

            HStack(spacing: LASpacing.xs) {
                if let emoji = item.reactionEmoji {
                    Text(emoji)
                        .font(.system(size: 14))
                        .padding(4)
                        .background(Circle().fill(Color.laTertiary.opacity(0.15)))
                }
                Text(item.dueDateLabel)
                    .font(LAFont.caption(12))
                    .foregroundStyle(item.urgency.color)
                    .padding(.horizontal, 10)
                    .padding(.vertical, 4)
                    .background(Capsule().fill(item.urgency.color.opacity(0.1)))
            }
```

- [ ] **Step 3: Add reaction tray to `FamilyView` reminders section**

Open `Life Admin/Views/FamilyView.swift`. Find `private var remindersSection`. Replace the inner `ForEach` block:

Current code:
```swift
                VStack(spacing: LASpacing.sm) {
                    ForEach(filteredReminders.prefix(10)) { item in
                        Button(action: {
                            selectedReminder = item
                            LALog("[FamilyView] Tapped reminder: \(item.title)")
                        }) {
                            ThisWeekRow(item: item)
                        }
                        .buttonStyle(.plain)
                    }
                }
```

Replace with:
```swift
                VStack(spacing: LASpacing.sm) {
                    ForEach(filteredReminders.prefix(10)) { item in
                        VStack(spacing: 0) {
                            Button(action: {
                                selectedReminder = item
                                LALog("[FamilyView] Tapped reminder: \(item.title)")
                            }) {
                                ThisWeekRow(item: item)
                            }
                            .buttonStyle(.plain)

                            ReactionTray(item: item)
                        }
                    }
                }
```

- [ ] **Step 4: Create `ReactionTray` view at the bottom of `FamilyView.swift`**

At the bottom of `Life Admin/Views/FamilyView.swift`, before the `#Preview` macro, add:

```swift
// MARK: - Reaction Tray

struct ReactionTray: View {
    @Bindable var item: ReminderItem
    @Environment(\.colorScheme) private var colorScheme

    private let reactions = ["✅", "👀", "❓", "💪", "⏰"]

    var body: some View {
        HStack(spacing: 0) {
            ForEach(reactions, id: \.self) { emoji in
                Button {
                    withAnimation(.spring(response: 0.3, dampingFraction: 0.7)) {
                        item.reactionEmoji = item.reactionEmoji == emoji ? nil : emoji
                    }
                    LALog("[ReactionTray] Reaction '\(emoji)' set for '\(item.title)'")
                } label: {
                    Text(emoji)
                        .font(.system(size: 18))
                        .padding(.vertical, 8)
                        .frame(maxWidth: .infinity)
                        .background(
                            item.reactionEmoji == emoji
                                ? Color.laNavy.opacity(0.08)
                                : Color.clear
                        )
                }
                .buttonStyle(.plain)
            }
        }
        .background(LAColors.card(colorScheme).opacity(0.6))
        .clipShape(
            UnevenRoundedRectangle(
                topLeadingRadius: 0, bottomLeadingRadius: LARadius.sm,
                bottomTrailingRadius: LARadius.sm, topTrailingRadius: 0,
                style: .continuous
            )
        )
    }
}
```

- [ ] **Step 5: Build and confirm**

`⌘B`. Expected: compiles cleanly. Navigate to the Family tab, find a reminder — a row of 5 emoji buttons should appear below each reminder card.

- [ ] **Step 6: Commit**

```bash
git add "Life Admin/Models.swift" "Life Admin/Views/FamilyView.swift" "Life Admin/Views/DashboardView.swift"
git commit -m "feat: add family reaction emojis on reminders in Family tab"
```

---

## Completion Checklist

After all 6 tasks:

- [ ] RenewalsView shows "Insights" section below the chart — duplicate category, entertainment bundle, and high-spend rules fire correctly
- [ ] On first launch after onboarding, `HouseholdTemplateView` sheet appears; selecting a template and tapping Apply creates reminders and appliances in the database
- [ ] Tapping Skip sets `hasAppliedTemplate = true` and never shows the sheet again
- [ ] Profile → Support section has a "Save on Bills" row that opens `NegotiationScriptsView`
- [ ] Each script card is collapsible; expanded shows checklist, script block, and pro tip
- [ ] Dashboard shows a circular progress health score card below the hero; tapping opens the breakdown sheet
- [ ] Score correctly reflects: -5 per overdue reminder, +5 per active subscription (max 25), +5 per document (max 25), +5 per appliance (max 25)
- [ ] Hero gradient animation is suppressed when Reduce Motion is enabled in Accessibility settings
- [ ] VoiceOver reads each `ThisWeekRow` as a combined element: title + owner + date label
- [ ] VoiceOver reads each tab bar item with its label and selected state
- [ ] Family tab shows an emoji reaction tray (✅ 👀 ❓ 💪 ⏰) below each reminder row
- [ ] Tapping an emoji toggles the reaction; tapping the same emoji again clears it
- [ ] The selected reaction appears as a badge on `ThisWeekRow` everywhere it's used (Dashboard, Family, Global Search)
