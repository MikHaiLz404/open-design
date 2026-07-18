# Asset Refresh Audit Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Complete issue #25 by auditing the current visual asset surface and turning the actual gaps into scoped GitHub issues under milestone `1-asset-refresh`.

**Architecture:** The app already has a Phase 7 asset system: `IconView` renders semantic food-group and achievement assets, `ApprovedIconView` renders the 48 approved asset-backed utility/copy/spot icons, and `Scripts/generate-v2-assets.py` regenerates the v2 asset catalog and review sheet. The remaining work should preserve that source-driven system instead of adding one-off image edits.

**Tech Stack:** SwiftUI, SwiftData, WidgetKit, XcodeGen, Swift Testing, GitHub Issues, self-contained HTML review artifacts.

---

## Source-Of-Truth Order

1. `DESIGNS.md` §§3-8 for app icon, launch mark, in-app icon inventory, v2 art style, and WS-E.
2. `PLAN.md` for roadmap status and GitHub issue mapping.
3. `Evolve/Assets.xcassets/` and `Scripts/generate-v2-assets.py` for the shippable asset catalog and reproducible generator.
4. `Evolve/DesignSystem/Icons/AppIcon.swift`, `IconView`, and `ApprovedIconView` for runtime rendering.
5. `EvolveTests/AppIconTests.swift` and `EvolveTests/ApprovedIconTests.swift` for asset-resolution gates.

## Audit Findings

| Area | Current Evidence | Decision | Issue |
|---|---|---|---|
| App icon | `Evolve/Assets.xcassets/AppIcon.appiconset/` has `icon-1024.png` and `icon-1024.svg`; `DESIGNS.md` §3 marks the v2 composition approved. | No new icon art issue. Verify legibility during visual regression. | #40 |
| Launch mark | `LaunchRingMark.imageset` has 1x/2x/3x PNGs and source SVG under `docs/store/sources/LaunchRingMark.svg`. | No new art issue. Verify source sizes and launch contrast during visual regression. | #40 |
| In-app semantic/approved assets | Asset catalog has 62 image sets. `ApprovedIconTests` guards 48 approved icons and family counts; `AppIconTests` guards 13 semantic asset names/resolution. | Keep the v2 asset system. Visible symbol/emoji affordances were cleaned up in #38. | #38 |
| Starter dish visuals | `Evolve/Data/StarterDishes.json` has 46 dishes with source-driven `visualKey` values. `Dish.visualKey` is defaulted for CloudKit and `DishVisual` resolves each key to approved app-owned artwork. | Completed with a taxonomy instead of 46 one-off illustrations so starter data stays maintainable. | #39 |
| Empty-state illustrations | All runtime `EmptyState` call sites use approved icons: `.emptyTodayPan`, `.utilityForkKnife`, `.utilityMagnifyingglass`, and `.copySpinPlate`. | No separate issue now; the unused emoji initializer was removed in #38. | #38 |
| Widget assets | Medium widget uses `.uiStreakFlame` and `.copyWidgetEyes`; small widget uses `RingView`. Live App Group data remains a separate entitlement issue. | Verify small/medium widget layouts in the asset-regression matrix. | #40 |
| Achievement visuals | Achievement grid and unlock sheet use `IconView(.achievement)` assets. `AchievementKind.emoji` remains as model fallback/copy. | No new achievement art issue. Fallback policy covered by #38. | #38 |
| Store screenshots/review index | `docs/store/screenshots/` now has refreshed 6.3-inch and 6.9-inch Phase 7 sets; `docs/store/review/index.html` points to the current review artifact, v2 icon sheet, AppIcon, and LaunchRingMark. | Completed in #41; captions now live in `docs/store/aso-metadata.md`. | #41 |

## Task 1: Remove Remaining Symbol And Emoji Fallbacks

**Files:**
- Modify: `Evolve/Views/ContentView.swift`
- Modify: `Evolve/Views/Dishes/DishListView.swift`
- Modify: `Evolve/Views/Home/SuggestionSectionView.swift`
- Modify: `Evolve/Views/Home/SuggestionCardView.swift`
- Modify: `Evolve/Views/Dishes/Planning/WeekPlanView.swift`
- Modify: `Evolve/DesignSystem/Icons/AppIcon.swift`
- Test: `EvolveTests/AppIconTests.swift`
- Test: `EvolveTests/ApprovedIconTests.swift`

GitHub issue: #38.

- [x] **Step 1: Re-run the fallback scan**

Run:

```bash
rtk rg -n "systemImage:|Image\\(systemName:|Label\\([^\\n]*systemImage|Text\\(\"⭐|\\.emoji|placeholderEmoji" Evolve EvolveWidget EvolveTests
```

Expected: matches are limited to the audit list in #38 before edits.

- [x] **Step 2: Decide asset coverage**

Decision used in #38:
- Today tab: `utility.ring`.
- Menu tab: `utility.forkKnife`.
- Spin tab: `copy.spinDice`.
- Achievements tab: `utility.trophy`.
- Settings tab: `utility.gear`.
- Add dish action: `utility.plus`.
- Refresh action: `utility.refresh01Loop`.
- Favorite state: `utility.star`.

If a SwiftUI tab API cannot render custom asset views reliably, keep the system tab symbols and document that exception in `ContentView.swift` and this plan before closing #38.

- [x] **Step 3: Update code and tests**

Replaced direct visible symbol/emoji affordances with `ApprovedIconView`, extended `ApprovedIcon`, added generated imagesets through `Scripts/generate-v2-assets.py`, and updated `ApprovedIconTests` family counts.

- [x] **Step 4: Verify fallback policy**

Run:

```bash
rtk rg -n "systemImage:|Image\\(systemName:|Label\\([^\\n]*systemImage|Text\\(\"⭐|\\.emoji|placeholderEmoji" Evolve EvolveWidget EvolveTests
```

Expected and observed: only documented `FoodGroup.emoji`, `AchievementKind.emoji`, `AppIcon.placeholderEmoji`, and their tests remain.

- [x] **Step 5: Run simulator tests**

Run:

```bash
rtk xcodegen generate
rtk xcodebuild -project Evolve.xcodeproj -scheme Evolve -destination 'platform=iOS Simulator,name=iPhone 17' test
```

Expected: project generation succeeds and the Swift Testing suite passes.

## Task 2: Add Starter Dish Visual Identity

**Files:**
- Modify: `Evolve/Data/StarterDishes.json`
- Modify: `Evolve/Models/Dish.swift`
- Modify: `Evolve/Data/StarterSeeder.swift`
- Modify: `Evolve/Views/Dishes/DishListView.swift`
- Modify: `Evolve/Views/Spin/SpinView.swift` or `Evolve/Views/Home/SuggestionCardView.swift`
- Create or modify: `Evolve/DesignSystem/Icons/DishVisual.swift`
- Create or modify: `Scripts/generate-v2-assets.py` or `Scripts/generate-dish-visual-assets.py`
- Test: `EvolveTests/StarterSeederTests.swift`
- Test: `EvolveTests/ApprovedIconTests.swift` or a new `EvolveTests/DishVisualTests.swift`

GitHub issue: #39.

- [x] **Step 1: Choose the V1 visual model**

Decision used in #39: source-driven taxonomy. The 46 starter dishes now store
deterministic `visualKey` values such as `stir_fry_pan`, `rice_plate`, and
`pasta_plate`; each key resolves through `DishVisual` to an approved icon asset
and the dish's primary 5-food-group color. This gives visible identity without
creating 46 one-off illustrations that would multiply review and maintenance
cost.

- [x] **Step 2: Add CloudKit-safe data**

Added `Dish.visualKey` with a `""` default and no new constraints or
relationships.

- [x] **Step 3: Seed all starters**

Added deterministic visual keys to all 46 entries in `StarterDishes.json`.
User-created dishes with missing or legacy visual keys infer a safe fallback from
category and food groups.

- [x] **Step 4: Render visuals in app surfaces**

Applied `DishVisualView` to `DishListView` rows and the Home suggestion hero.
Food-group chips stay visible because they remain functional ring information.

- [x] **Step 5: Add tests**

Tests must assert:
- `StarterDishes.json` still decodes all 46 dishes.
- Every starter resolves to a known visual key/asset.
- Missing or empty visual data falls back without crashing.

- [x] **Step 6: Run simulator tests**

Run:

```bash
rtk xcodegen generate
rtk xcodebuild -project Evolve.xcodeproj -scheme Evolve -destination 'platform=iOS Simulator,name=iPhone 17' test
```

Expected: project generation succeeds and the Swift Testing suite passes.

Observed for #39: the focused `DishVisualTests` slice failed red before the
production API existed, then passed after adding `DishVisual`, `Dish.visualKey`,
and the seeded JSON keys. The full simulator suite is part of the issue close
gate.

## Task 3: Run App And Widget Visual Regression Matrix

**Files:**
- Read: `DESIGNS.md`
- Read: `Evolve/Services/StoreScreenshotSeeder.swift`
- Inspect: `Evolve/Assets.xcassets/AppIcon.appiconset/`
- Inspect: `Evolve/Assets.xcassets/LaunchRingMark.imageset/`
- Inspect: `EvolveWidget/EvolveWidgetEntryView.swift`
- Modify: `docs/superpowers/plans/2026-07-06-asset-refresh-audit.md`

GitHub issue: #40.

- [x] **Step 1: Build the current app and widget**

Run:

```bash
rtk xcodegen generate
rtk xcodebuild -project Evolve.xcodeproj -scheme Evolve -destination 'platform=iOS Simulator,name=iPhone 17' build
```

Expected: app and widget targets build.

- [x] **Step 2: Capture app surfaces**

Use simulator screenshots for all five tabs in light and dark mode. Include Home, Menu, Spin, Achievements, and Settings. Record screenshot paths in this plan or a dated review directory.

- [x] **Step 3: Capture widget surfaces**

Smoke small and medium widget families. Confirm `RingView`, `.uiStreakFlame`, and `.copyWidgetEyes` render without clipping or mismatched tint.

- [x] **Step 4: Check app icon and launch mark**

Verify:
- `icon-1024.png` reads at 60x60.
- `LaunchRingMark` reads at 120, 240, and 360 px.
- Launch background contrast matches `DESIGNS.md` §4 in light and dark.

- [x] **Step 5: File defects separately**

If visual defects are found, create one issue per defect with a screenshot, expected behavior, actual behavior, and simulator/device context.

Observed for #40:
- Review artifact: `docs/store/review/asset-refresh-visual-regression-2026-07-06/index.html`.
- Captured app tabs in light and dark, small/medium widgets in light and dark,
  AppIcon 60/1024 checks, and LaunchRingMark 120/240/360 checks.
- Found oversized custom tab icons in the first pass, filed [#42](https://github.com/MikHaiLz404/lunchbox-evolve/issues/42),
  fixed tab-bar rendering with 24pt app-owned tab images, and re-captured the app
  matrix. No unresolved visual defects remain from the #40 pass.

## Task 4: Regenerate Store Screenshots And Review Captions

**Files:**
- Modify: `docs/store/screenshots/`
- Modify: `docs/store/review/`
- Modify: `docs/store/aso-metadata.md`
- Read or modify: `Evolve/Services/StoreScreenshotSeeder.swift`

GitHub issue: #41.

- [x] **Step 1: Confirm screenshot seed scenarios**

Read `StoreScreenshotSeeder` and confirm each required screenshot state still reflects current UI:
- Home ring
- Spin result
- Home suggestion card
- Achievements
- Weekly planning
- Dish list

- [x] **Step 2: Regenerate screenshots**

Captured fresh 6.9-inch and 6.3-inch screenshot sets from the current app. The
third scenario was renamed to `03-home-suggestion-card.png` because the current
`suggestions` route intentionally shows the Home tab, not a locked state.

- [x] **Step 3: Update review artifacts**

Create a dated `docs/store/review/phase7-assets-YYYY-MM-DD/` directory or update the current Phase 7 review index. Include links to:
- screenshots
- `docs/store/review/icons-v2-2026-07-02/index.html`
- app icon
- launch mark

- [x] **Step 4: Sync captions**

Update `docs/store/aso-metadata.md` so captions match visible UI. Remove any caption that describes stale Phase 6 or Variant B visuals.

- [x] **Step 5: Render-check HTML**

Served the changed HTML locally:

```bash
rtk python3 -m http.server 8787
```

Opened the store review hub, Phase 7 screenshot review, and companion design
artifacts in Playwright at desktop and mobile widths. Browser checks reported
no broken images and no horizontal overflow; temporary screenshots were removed
and the server was stopped.

## Completion Checklist For #25

- [x] Audited app icon, launch mark, 58 in-app image sets, starter dishes, direct symbol/emoji paths, empty states, widget assets, achievements, screenshots, and store review artifacts.
- [x] Grouped follow-up work by effort and dependency.
- [x] Created sub-issues #38, #39, #40, and #41 under milestone `1-asset-refresh`.
- [x] Updated `PLAN.md` with milestone and open work queue links.
- [x] Added this plan as the detailed audit record.

## Provenance

Formalized by Open Design from candidate 2c7169a0-d661-4b3f-a8cf-d4aba5d8ae02.
