# 2048: Daily & Classic Puzzle

Slide and merge number tiles on four board sizes. The game plays offline and saves every board.

<p align="center">
  <img src="assets/play-store/feature_graphic.webp" width="760" alt="2048 Feature Graphic"/>
</p>

## Features
- **4 Board Sizes & Custom Goals**: Play Small (3×3), Classic (4×4), Big (5×5), and Huge (6×6) grids with **1024**, **2048**, **4096**, or **Endless** targets and smart Resume.
- **Daily Challenge & 2m Rush**: Solve deterministic daily seeded 4×4 puzzles to build your streak or compete against a fast 2-minute Rush timer.
- **11 Handcrafted Studio Themes**: Switch between Glass Tile, Midnight Neon, Bubbles, Retro Arcade, Matcha Zen, Sunset Warm, Blue Ocean, Pastel Color, Pink Monochrome, Solarized Dark, and System Dynamic.
- **Smart Undo & Hammer Power-Ups**: Step back with Undo or target and smash any blocking tile with the Hammer.
- **Statistics & Visual Game Guide**: Track win rate, win streaks, daily solves, and per-board records, with built-in merge examples and strategy tips.
- **Tactile Controls & Board Sharing**: Synthesized merge chimes, haptic feedback, optional 10% 4-tile spawns, swipe/arrow/WASD support, and one-tap board snapshot sharing.

## Live Demo

Play 2048 on Google Play: [https://play.google.com/store/apps/details?id=com.app.slidesum](https://play.google.com/store/apps/details?id=com.app.slidesum)

## Technology Stack

- **Android-App**:
  - **Android (Kotlin)** – Native Android development using Kotlin and Jetpack Compose
  - **Jetpack Compose & Material 3** – Declarative UI with custom `SuperellipseShape` geometry, spring/physics animations, and Material You Dynamic theming
  - **MVP + Repository Architecture** – Decouples pure-Kotlin game logic (`Board2048`) from Compose UI for fast unit testing and clean state persistence
  - **Navigation Compose** – Single-activity navigation across Home, Gameplay, Theme Studio, Statistics, Settings, and Guide
  - **Procedural Audio & Haptics** – Low-latency synthesized sound effects and tactile merge feedback
  - **Google AdMob** – Compact native image and video ads in the colours of each game theme, adaptive banner fallback, interstitial, and optional rewarded ads
  - **Firebase Suite** – Remote Config for live ad-frequency rules, Analytics gameplay telemetry, and Crashlytics crash reporting
  - **Testing & Code Quality** – JUnit 4 unit tests, Roborazzi + Robolectric Compose screenshot tests, Compose UI instrumented tests, LeakCanary, StrictMode, and Android Lint

## Screenshots

<table>
  <tr>
    <td align="center"><img src="assets/play-store/screenshot_01.webp" width="250" alt="2048 Pastel Theme Gameplay"/></td>
    <td align="center"><img src="assets/play-store/screenshot_02.webp" width="250" alt="2048 Offline Play in Blue Ocean Theme"/></td>
    <td align="center"><img src="assets/play-store/screenshot_03.webp" width="250" alt="2048 Daily Challenge"/></td>
  </tr>
  <tr>
    <td align="center"><img src="assets/play-store/screenshot_04.webp" width="250" alt="2048 2m Rush Mode"/></td>
    <td align="center"><img src="assets/play-store/screenshot_05.webp" width="250" alt="2048 11 Studio Themes"/></td>
    <td align="center"><img src="assets/play-store/screenshot_06.webp" width="250" alt="2048 Home Screen and Saved Boards"/></td>
  </tr>
</table>
