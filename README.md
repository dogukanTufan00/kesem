# Kesem

[![Android CI](https://github.com/dogukanTufan00/kesem/actions/workflows/android-ci.yml/badge.svg)](https://github.com/dogukanTufan00/kesem/actions/workflows/android-ci.yml)
![Kotlin](https://img.shields.io/badge/Kotlin-2.3-7F52FF?logo=kotlin)
![Platform](https://img.shields.io/badge/platform-Android-3DDC84?logo=android)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

An offline-first personal finance app for Android: accounts, budgets, debts, recurring transactions and an investment portfolio in one place. All financial data stays on the device. The app goes online only when you ask it to refresh portfolio prices from public market sources.

> **Status:** v1.0.0. Feature-complete for personal use, CI green. [Türkçe açıklama aşağıda.](#türkçe)

<!-- Screenshots: add when available (use demo data, never real balances)
<p>
  <img src="docs/screenshots/1.png" width="240" alt="Summary screen with account balances">
  <img src="docs/screenshots/2.png" width="240" alt="Monthly budget with warning thresholds">
  <img src="docs/screenshots/3.png" width="240" alt="Investment portfolio with live prices">
</p>
-->

## Features

**Accounts and transactions**
- [x] Multiple accounts (bank, cash, credit card, investment), archiving and balance adjustment
- [x] Credit cards with limit, statement day and due day; installment purchases managed as a group; one-tap card payment transfer
- [x] Income, expense and transfer records with tags and notes
- [x] Receipt photos from camera or gallery, compressed and kept in app storage (`FileProvider` for safe sharing)

**Budgets, recurring transactions and debts**
- [x] Monthly overall or per-category budgets with custom warning thresholds (`OK`, `WARNING`, `EXCEEDED`)
- [x] Weekly, monthly and yearly recurring rules, confirmed or skipped from the summary screen with one tap
- [x] Debt and receivable ledger with due dates and partial payments that can update account balances

**Investment portfolio**
- [x] 7 asset types: currency, gold/silver, BIST stocks, US stocks, TEFAS funds, crypto and time deposits with withholding tax
- [x] On-demand price refresh from public sources (Truncgil, TCMB, Yahoo Finance, Binance, TEFAS), buy/sell lots and manual prices

**Analysis, security and backup**
- [x] Personal period start (any day 1–28, e.g. payday)
- [x] Analysis screen: period income/expense comparison, category charts and savings rate
- [x] 4-digit PIN hashed with `PBKDF2WithHmacSHA256` (random salt, constant-time check), biometric unlock, auto-lock after 30 s in the background, one-tap balance hiding
- [x] Full JSON backup with preview before restore, CSV export of transactions
- [x] Light, dark and system themes

## Tech stack

| Concern | Choice |
|---|---|
| Language | Kotlin 2.3 |
| UI | Jetpack Compose + Material 3, Navigation Compose |
| Database | Room 2.8 (schema v4 with explicit migrations), KSP |
| Settings | Jetpack DataStore Preferences |
| Concurrency | Kotlin Coroutines, `StateFlow` |
| Architecture | MVVM, manual dependency injection (`AppContainer`) |
| Tests | JUnit 4 (11 unit test classes), GitHub Actions CI |

## Architecture

```text
app/src/main/java/io/github/dogukantufan00/kesem/
├── data/
│   ├── backup/        # JSON backup codec, BackupManager, CSV exporter
│   ├── local/         # Room database, DAOs, entities, migrations
│   ├── preferences/   # DataStore settings and security preferences
│   ├── remote/        # Market data service and response parsers
│   ├── repository/    # WalletRepository (single source of truth)
│   └── storage/       # Receipt image compression and FileProvider
├── model/             # Enums and UI models
├── ui/                # Screens, ViewModels, components, theme, navigation
├── util/              # Budget, installment, investment, period and analysis calculators, PinHasher
├── AppContainer.kt
├── KesemApp.kt
└── MainActivity.kt
```

Each screen has a ViewModel that exposes `StateFlow` state. ViewModels read and write data through `WalletRepository` (Room and the market data service) and the DataStore settings, all wired in `AppContainer`. The money logic (budgets, installments, periods, returns) lives in plain Kotlin calculators under `util/`, so it is covered by unit tests without an Android device. Schema changes always come with an explicit Room migration, never a destructive fallback, so user data survives updates.

## How this project is built (AI-assisted workflow)

- I designed the architecture, decided the feature scope and ran the testing and verification.
- **Google Antigravity** (an AI coding agent) wrote much of the implementation with me as a pair programmer. Claude helped with repository housekeeping and this README.
- Every change must pass the unit tests and a debug build (locally and in CI) before it is committed.

## Getting started

Requirements: Android Studio (recent), JDK 17 or 21, Android SDK (`compileSdk 37`, `minSdk 26`, `targetSdk 36`).

```bash
git clone https://github.com/dogukanTufan00/kesem.git
cd kesem
./gradlew testDebugUnitTest   # unit tests
./gradlew assembleDebug       # debug APK
```

On Windows PowerShell use `.\gradlew.bat` instead of `./gradlew`. You can also open the project in Android Studio and run it on a device or emulator.

## License

[MIT](LICENSE).

---

## Türkçe

**Kesem**, Android için çevrimdışı öncelikli bir kişisel finans uygulaması. Hesapları, kredi kartı ve taksitleri, aylık bütçeleri, düzenli işlemleri, borç/alacak defterini ve 7 varlık türünde yatırım portföyünü tek yerde takip eder. Tüm veriler cihazda kalır. İnternete yalnızca portföy fiyatlarını yenilemek istediğinde, halka açık kaynaklardan (Truncgil, TCMB, Yahoo Finance, Binance, TEFAS) bağlanır. PIN ve biyometrik kilit, JSON yedekleme ve CSV dışa aktarma da var.

Kotlin, Jetpack Compose (Material 3) ve Room ile MVVM mimarisinde yazıldı. Mimariyi, özellik kapsamını ve testleri ben yürüttüm. Kodun önemli bir kısmını yapay zekâ kodlama ajanı Google Antigravity ile birlikte yazdım. Ayrıntılar için yukarıdaki İngilizce bölümlere bakabilirsin.
