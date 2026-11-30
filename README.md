<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/assets/hero-dark.png" />
  <source media="(prefers-color-scheme: light)" srcset="docs/assets/hero-light.png" />
  <img alt="NutriSnap — AI Nutrition, Body & Gym Tracker for iOS" src="docs/assets/hero-light.png" width="100%" />
</picture>

<br />
<br />

![Swift](https://img.shields.io/badge/Swift-5-0f172a?style=flat-square&logo=swift&logoColor=fb923c)
![SwiftUI](https://img.shields.io/badge/SwiftUI-SwiftData-16a34a?style=flat-square&logo=apple&logoColor=white)
![ActivityKit](https://img.shields.io/badge/Dynamic%20Island-Live%20Activity-0284c7?style=flat-square)
![HealthKit](https://img.shields.io/badge/Apple-HealthKit-ec4899?style=flat-square)
![Supabase](https://img.shields.io/badge/Sync-Supabase-0f172a?style=flat-square&logo=supabase&logoColor=3ecf8e)
[![License: MIT](https://img.shields.io/badge/License-MIT-475569?style=flat-square)](LICENSE)

<br />

[Features](#features) · [Apple Ecosystem](#apple-ecosystem-integration) · [Architecture](#architecture) · [Getting Started](#getting-started) · [Supabase Schema](#supabase-tables)

</div>

---

## Features

**NutriSnap** is a native SwiftUI iOS companion for fast daily nutrition logging, strength training, and body composition tracking — combining **Claude AI multimodal vision**, European barcode lookup, Apple HealthKit energy balance, and live Dynamic Island updates.

### Four Ways to Log Food

| Input | How it works |
| :--- | :--- |
| **Food Photo Recognition** | Snap a meal — `AIService` identifies the dish and estimates portion weight in grams via Claude vision. |
| **Nutrition Label OCR** | Photograph the back of any package in **English, German (`Eiweiß/Fett/Kohlenhydrate`), or Russian (`Белки/Жиры/Углеводы`)**; automatically normalises kJ → kcal and per-serving → per-100g. |
| **Natural Language Meal Parsing** | Type `"3 eggs, 2 tomatoes, splash of olive oil"` and split it into individual macro-scored items automatically. |
| **Barcode Scanner & Food Search** | Live camera barcode scanning backed by **OpenFoodFacts** *(3M+ European/German products)* and **Edamam** search, plus a personal **Saved Products** library. |

### Complete Daily Tracking (6 Tabs)

- **Today:** Animated calorie progress ring, tap-to-inspect **Protein / Fat / Carbs macro rings** showing per-food breakdown sheets, Apple Watch TDEE **Energy Balance**, hydration tracker, and meal sections.
- **History:** Multi-day log review and weekly calorie/macro trend charts.
- **Body:** Track weight, body fat %, chest, waist, hips, neck, bicep, and thigh measurements with HealthKit writeback.
- **Sport:** Live workout session timer, exercise set/rep/weight tracking, session history, and one-tap formatted clipboard export.
- **Products:** Reusable custom product catalog with default serving sizes.
- **Profile:** Multi-user switcher, TDEE & macro target calculator (custom or goal-based), and HealthKit permissions.

---

## Apple Ecosystem Integration

- **Dynamic Island & Lock Screen Live Activities (`ActivityKit`):** Live calorie progress, Protein / Fat / Carbs counters, and hydration right in compact, minimal, expanded Dynamic Island and StandBy views.
- **Home Screen Widgets (`WidgetKit`):** Shared local `SwiftData` container via App Groups (`group.com.daniil.NutriSnap`) keeps widgets and app state continuously in sync.
- **Siri & Shortcuts (`AppIntents`):** Hands-free logging via *"Log food in NutriSnap"* / *"Track meal in NutriSnap"*.
- **Apple HealthKit (`HealthKitManager`):** Bidirectional sync — writes dietary calories, protein, fat, carbs, water, weight, and body fat; reads Apple Watch `activeEnergyBurned` and `basalEnergyBurned` for live energy balance.

---

## Architecture

Three Xcode targets cleanly separate shared persistence/models, the main iOS app, and the widget/Live Activity extension:

```text
NutriSnap/
├── NutriSnap/                      # Main SwiftUI iOS target
│   ├── AppIntents/                 # Siri Shortcuts & QuickAddFoodIntent
│   ├── Helpers/                    # BarcodeScannerView, ImagePicker, NavigationState
│   ├── Services/                   # AIService (Claude), OpenFoodFacts, Edamam, HealthKit,
│   │                               # LiveActivityManager, SupabaseManager
│   ├── ViewModels/                 # DailyLogViewModel
│   ├── Views/                      # Today, History, Body, Sport, Products, Profile, Onboarding
│   └── NutriSnapApp.swift          # App entry point & SwiftData container
├── Config.swift.example            # API credentials template (copy -> NutriSnap/Config.swift)
├── NutriSnapShared/                # Shared target (App + Widget via App Groups)
│   ├── Models/                     # SwiftData models: DailyLog, MealEntry, FoodItem,
│   │                               # SavedProduct, GymSession, GymSet, BodyMeasurement, UserProfile
│   ├── Helpers/                    # NutritionCalculator
│   ├── NutriSnapActivityAttributes.swift
│   └── SharedModelContainer.swift
└── NutriSnapWidget/                # WidgetKit & ActivityKit extension
    ├── NutriSnapLiveActivity.swift # Dynamic Island & Lock Screen banner
    ├── NutriSnapWidget.swift
    └── NutriSnapWidgetViews.swift
```

---

## Getting Started

### Prerequisites

- **macOS** with **Xcode** and iOS SDK
- Optional API credentials for cloud/AI features *(barcode scanning via OpenFoodFacts and local SwiftData tracking work out of the box)*:
  - Anthropic Claude API key *(photo recognition, label OCR, natural-language parsing)*
  - Edamam RapidAPI key *(food text search)*
  - Supabase project URL & anon key *(cloud sync)*

### Setup & Run

```bash
git clone https://github.com/chilldanil/NutriSnap.git
cd NutriSnap

# 1. Create your local gitignored Config.swift from the template
cp Config.swift.example NutriSnap/Config.swift

# 2. Open in Xcode
open NutriSnap.xcodeproj
```

1. Fill in your keys in `NutriSnap/Config.swift` *(this file is in `.gitignore` and never committed)*.
2. Select your Apple Development Team under **Signing & Capabilities** for both `NutriSnap` and `NutriSnapWidget` targets (and update the App Group identifier if needed).
3. Press **⌘R** to build and run on an iOS Simulator or physical device.

---

## Supabase Tables

<details>
<summary><strong>Cloud sync tables used by <code>SupabaseManager</code></strong></summary>

<br />

| Table | Primary Key | Synced Data |
| :--- | :--- | :--- |
| `profiles` | `user_name` | Biometrics, goals, macro & water targets, onboarding & HealthKit flags |
| `daily_logs` | `id` (`<user>_yyyy-MM-dd`) | Daily calorie/macro targets, water intake, and nested meal/food JSON arrays |
| `saved_products` | `id` (UUID) | Custom saved foods with macros and default gram servings |
| `body_measurements` | `id` (UUID) | Weight, body fat %, chest, waist, hips, neck, bicep, thigh |
| `gym_sessions` | `id` (UUID) | Workout date, duration in seconds, and completed sets JSON |

</details>

---

<div align="center">

Released under the [MIT License](LICENSE)

</div>
