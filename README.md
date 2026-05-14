# 🚴 Parisara-Cycle

> **Green Commuter Guide** — Android App powered by GenAI

A community-driven cycling navigation app for tier-2 and tier-3
towns in India, built as part of the MindMatrix VTU Internship Program.

---

## 📱 Features

| Feature | Description |
|---------|-------------|
| 🗺️ Safe Route Map | OpenStreetMap with hazard overlays |
| ⚠️ Hazard Reporting | Pin potholes & dangerous intersections |
| 🌿 Eco Stats | Track CO₂ saved (1km = 120g CO₂) |
| 👥 Buddy System | Find cycling companions on same route |
| 🤖 AI Safety Tips | Gemini AI powered route summaries |

---

## 🛠️ Tech Stack

- Language: Kotlin
- UI: Jetpack Compose
- Architecture: MVVM + Repository Pattern
- DI: Hilt
- Maps: OSMDroid (OpenStreetMap)
- Backend: Firebase (Auth, Firestore, Realtime DB)
- AI: Google Gemini API
- Local DB: Room Database


---

## 🚀 Setup Instructions

### Prerequisites
- Android Studio Ladybug or newer
- Android device / emulator (API 26+)
- Firebase account
- Gemini API key

### 1. Clone the repository
```bash
git clone https://github.com/YOUR_USERNAME/parisara-cycle.git
cd parisara-cycle

