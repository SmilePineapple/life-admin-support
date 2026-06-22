# StoreKit + App Store Compliance Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Fix the critical App Store blockers and StoreKit correctness issues that would cause review rejection or subscription revenue loss.

**Architecture:** `StoreKitManager` is the canonical subscription manager (injected via `@EnvironmentObject`). `SubscriptionManager` is a dead, insecure duplicate that must be deleted. Subscription limits are enforced at the `AddItemView.save()` call-site, with a `PremiumSheet` upsell on overflow. `PremiumSheet` needs Apple-mandated disclosures added before submission.

**Tech Stack:** StoreKit 2, SwiftData, SwiftUI, UserNotifications

---

## File Map

| File | Action | Responsibility |
|------|--------|----------------|
| `Life Admin/Managers/SubscriptionManager.swift` | **Delete** | Dead singleton with `unsafePayloadValue` security bug |
| `Life Admin/StoreKitManager.swift` | **Modify** | Fix expiry calculation; add `canAddReminder` / `canAddDocument` helpers |
| `Life Admin/Views/AddItemView.swift` | **Modify** | Enforce free-tier limits before `context.insert`; reload widgets after save |
| `Life Admin/Views/ProfileView.swift` | **Modify** | Add App Store disclosures to `PremiumSheet`; fix hardcoded version string |

---

### Task 1: Delete `SubscriptionManager.swift`

**Files:**
- Delete: `Life Admin/Managers/SubscriptionManager.swift`

- [ ] **Step 1: Verify zero references to `SubscriptionManager` outside its own file**

```bash
grep -rn "SubscriptionManager" "Life Admin/" --include="*.swift" | grep -v "SubscriptionManager.swift"
```

Expected output: no lines printed. If any file references it, remove those references first before continuing.

- [ ] **Step 2: Delete the file**

In Xcode: select `SubscriptionManager.swift` in the Project Navigator → Delete → Move to Trash.

Or from terminal:

```bash
rm "Life Admin/Managers/SubscriptionManager.swift"
```

Then in `project.pbxproj`, remove the corresponding `PBXBuildFile` and `PBXFileReference` entries (Xcode does this automatically when you delete via the navigator).

- [ ] **Step 3: Build to confirm no compilation errors**

```bash
xcodebuild -scheme "Life Admin" -destination "platform=iOS Simulator,name=iPhone 16" build 2>&1 | grep -E "error:|Build succeeded"
```

Expected: `Build succeeded`

- [ ] **Step 4: Commit**

```bash
git add -A
git commit -m "$(cat <<'EOF'
refactor: delete dead SubscriptionManager with unsafePayloadValue security bug

StoreKitManager is the canonical implementation — SubscriptionManager was
an unreferenced singleton that bypassed cryptographic transaction verification.

Co-Authored-By: Claude Sonnet 4.6 <noreply@anthropic.com>
EOF
)"
```

---

### Task 2: Fix subscription expiry calculation in `StoreKitManager`

**Files:**
- Modify: `Life Admin/StoreKitManager.swift:66-92`

The bug: `handleSubscriptionTransaction` ignores `transaction.expirationDate` and instead hardcodes 30 days from purchase date. For annual subscriptions this silently marks the user as expired after 30 days.

- [ ] **Step 1: Replace `handleSubscriptionTransaction` with the correct implementation**

In `Life Admin/StoreKitManager.swift`, replace lines 66–92:

```swift
private func handleSubscriptionTransaction(_ transaction: Transaction) async {
    let isActive = transaction.revocationDate == nil && transaction.productType == .autoRenewable

    if isActive {
        let expiryDate = transaction.expirationDate  // use real expiry from App Store

        let appSubscription = AppSubscription(
            subscriptionType: .premium,
            startDate: transaction.purchaseDate,
            expiryDate: expiryDate,
            autoRenew: true,
            transactionId: transaction.id.description
        )

        modelContext.insert(appSubscription)
        try? modelContext.save()

        subscriptionStatus = .premium
        LALog("[StoreKitManager] Subscription activated, expires: \(String(describing: expiryDate))")
    }

    await finishTransaction(transaction)
}
```

- [ ] **Step 2: Build to confirm no compilation errors**

```bash
xcodebuild -scheme "Life Admin" -destination "platform=iOS Simulator,name=iPhone 16" build 2>&1 | grep -E "error:|Build succeeded"
```

Expected: `Build succeeded`

- [ ] **Step 3: Commit**

```bash
git add "Life Admin/StoreKitManager.swift"
git commit -m "$(cat <<'EOF'
fix: use transaction.expirationDate for subscription expiry, not hardcoded 30 days

Annual subscribers were being incorrectly marked as expired after one month.

Co-Authored-By: Claude Sonnet 4.6 <noreply@anthropic.com>
EOF
)"
```

---

### Task 3: Add subscription limit helpers to `StoreKitManager`

**Files:**
- Modify: `Life Admin/StoreKitManager.swift`

Free tier limits: 20 reminders, 25 documents (mirrors what `SubscriptionManager` defined).

- [ ] **Step 1: Add the limit constants and helpers after `loadSubscriptionStatus` in `StoreKitManager`**

In `Life Admin/StoreKitManager.swift`, add the following section after the closing brace of `loadSubscriptionStatus()` (around line 180):

```swift
// MARK: - Free Tier Limits

private let freeTierReminderLimit = 20
private let freeTierDocumentLimit = 25

func canAddReminder(currentCount: Int) -> Bool {
    subscriptionStatus == .premium || currentCount < freeTierReminderLimit
}

func canAddDocument(currentCount: Int) -> Bool {
    subscriptionStatus == .premium || currentCount < freeTierDocumentLimit
}
```

- [ ] **Step 2: Build to confirm no compilation errors**

```bash
xcodebuild -scheme "Life Admin" -destination "platform=iOS Simulator,name=iPhone 16" build 2>&1 | grep -E "error:|Build succeeded"
```

Expected: `Build succeeded`

- [ ] **Step 3: Commit**

```bash
git add "Life Admin/StoreKitManager.swift"
git commit -m "$(cat <<'EOF'
feat: add canAddReminder/canAddDocument limit helpers to StoreKitManager

Free tier caps: 20 reminders, 25 documents. Premium bypasses limits.

Co-Authored-By: Claude Sonnet 4.6 <noreply@anthropic.com>
EOF
)"
```

---

### Task 4: Enforce free-tier limits in `AddItemView.save()`

**Files:**
- Modify: `Life Admin/Views/AddItemView.swift`

Free users can currently add unlimited items. The limit check must happen before `context.insert` and present `PremiumSheet` on overflow.

- [ ] **Step 1: Add required imports, queries, and state to `AddItemView`**

In `Life Admin/Views/AddItemView.swift`, after the existing `@Query(sort: \FamilyMember.name) private var familyMembers` line, add:

```swift
@Query private var reminders: [ReminderItem]
@Query private var documents: [DocumentItem]
@EnvironmentObject private var storeKit: StoreKitManager

@State private var showPremiumSheet = false
```

- [ ] **Step 2: Add `PremiumSheet` presentation to the view's modifier chain**

In `AddItemView.body`, after the existing `.sheet` or toolbar modifiers, add:

```swift
.sheet(isPresented: $showPremiumSheet) { PremiumSheet() }
```

- [ ] **Step 3: Add a limit-check helper to `AddItemView`**

Add this private method to `AddItemView` (above `save()`):

```swift
private func checkLimitAndSave() {
    switch selectedType {
    case .reminder:
        guard storeKit.canAddReminder(currentCount: reminders.count) else {
            showPremiumSheet = true
            return
        }
    case .document:
        guard storeKit.canAddDocument(currentCount: documents.count) else {
            showPremiumSheet = true
            return
        }
    case .subscription, .appliance:
        break  // no free-tier cap on these types
    }
    save()
}
```

- [ ] **Step 4: Find the save button in `AddItemView` and call `checkLimitAndSave()` instead of `save()`**

Search for the toolbar save button (it calls `save()`):

```bash
grep -n "save()" "Life Admin/Views/AddItemView.swift" | head -5
```

Replace each call to `save()` inside button actions with `checkLimitAndSave()`. The `save()` function itself stays unchanged.

- [ ] **Step 5: Build to confirm no compilation errors**

```bash
xcodebuild -scheme "Life Admin" -destination "platform=iOS Simulator,name=iPhone 16" build 2>&1 | grep -E "error:|Build succeeded"
```

Expected: `Build succeeded`

- [ ] **Step 6: Commit**

```bash
git add "Life Admin/Views/AddItemView.swift"
git commit -m "$(cat <<'EOF'
feat: enforce free-tier limits in AddItemView, surface PremiumSheet on overflow

Reminder cap: 20 items. Document cap: 25 items. Premium bypasses all limits.

Co-Authored-By: Claude Sonnet 4.6 <noreply@anthropic.com>
EOF
)"
```

---

### Task 5: Add App Store subscription disclosures to `PremiumSheet`

**Files:**
- Modify: `Life Admin/Views/ProfileView.swift:872` (`PremiumSheet` struct)

Apple requires: a link to your privacy policy, a link to your terms of use, and billing disclosure text near purchase buttons. Missing these causes guaranteed App Review rejection.

- [ ] **Step 1: Add the disclosure footer to `PremiumSheet.body`**

In `Life Admin/Views/ProfileView.swift`, locate `PremiumSheet.body`. Find the `Button { dismiss() }` "Maybe later" button (near the bottom of the `VStack`). Add the following disclosure block **after** the "Maybe later" button, still inside the `VStack`:

```swift
VStack(spacing: LASpacing.xs) {
    Text("Subscription automatically renews unless cancelled at least 24 hours before the end of the current period. Manage or cancel in App Store Settings.")
        .font(LAFont.micro(11))
        .foregroundStyle(Color.laTertiary)
        .multilineTextAlignment(.center)
        .padding(.horizontal, LASpacing.lg)

    HStack(spacing: LASpacing.md) {
        Link("Privacy Policy", destination: URL(string: "https://lifeadminapp.com/privacy")!)
            .font(LAFont.micro(11))
            .foregroundStyle(Color.laSecondary)
        Text("·")
            .font(LAFont.micro(11))
            .foregroundStyle(Color.laTertiary)
        Link("Terms of Use", destination: URL(string: "https://www.apple.com/legal/internet-services/itunes/dev/stdeula/")!)
            .font(LAFont.micro(11))
            .foregroundStyle(Color.laSecondary)
    }
}
.padding(.bottom, LASpacing.lg)
```

> **Note:** Replace `https://lifeadminapp.com/privacy` with the actual privacy policy URL before App Store submission.

- [ ] **Step 2: Build to confirm no compilation errors**

```bash
xcodebuild -scheme "Life Admin" -destination "platform=iOS Simulator,name=iPhone 16" build 2>&1 | grep -E "error:|Build succeeded"
```

Expected: `Build succeeded`

- [ ] **Step 3: Commit**

```bash
git add "Life Admin/Views/ProfileView.swift"
git commit -m "$(cat <<'EOF'
feat: add Apple-required subscription disclosures to PremiumSheet

Adds auto-renewal notice, Privacy Policy link, and Terms of Use link.
Required by App Store Review Guidelines section 3.1.2.

Co-Authored-By: Claude Sonnet 4.6 <noreply@anthropic.com>
EOF
)"
```

---

### Task 6: Fix hardcoded version string in `ProfileView`

**Files:**
- Modify: `Life Admin/Views/ProfileView.swift:747`

`Text("Life Admin · Version 1.0")` must read from the bundle so it stays in sync with the marketing version set in Xcode.

- [ ] **Step 1: Add the `appVersion` computed property to `ProfileView`**

In `Life Admin/Views/ProfileView.swift`, inside the `ProfileView` struct (near other private computed properties), add:

```swift
private var appVersion: String {
    Bundle.main.infoDictionary?["CFBundleShortVersionString"] as? String ?? "1.0"
}
```

- [ ] **Step 2: Replace the hardcoded version text**

Find line 747:

```swift
Text("Life Admin · Version 1.0")
```

Replace with:

```swift
Text("Life Admin · Version \(appVersion)")
```

- [ ] **Step 3: Build to confirm no compilation errors**

```bash
xcodebuild -scheme "Life Admin" -destination "platform=iOS Simulator,name=iPhone 16" build 2>&1 | grep -E "error:|Build succeeded"
```

Expected: `Build succeeded`

- [ ] **Step 4: Commit**

```bash
git add "Life Admin/Views/ProfileView.swift"
git commit -m "$(cat <<'EOF'
fix: read app version from bundle instead of hardcoding "1.0"

Co-Authored-By: Claude Sonnet 4.6 <noreply@anthropic.com>
EOF
)"
```

---

## Self-Review

**Spec coverage:**
- ✅ Security bug (`unsafePayloadValue`) — Task 1 (delete file entirely)
- ✅ Subscription expiry hardcoded 30 days — Task 2
- ✅ No free-tier enforcement — Tasks 3 + 4
- ✅ App Store disclosures missing — Task 5
- ✅ Hardcoded version string — Task 6

**Skipped (separate epic):**
- CloudKit family sharing architecture mismatch (private vs shared DB) — multi-day rewrite, out of scope here
