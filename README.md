# Design Patterns 🧩

Kotlin examples of common **creational design patterns**. Results are printed to Logcat.

## 📚 What I Practiced

- **Builder** – `UserProfileBuilder` builds a user profile step by step
- **Factory** – `CreatorNotification` creates an Email or SMS notification from a type
- **Singleton** – one shared `DataBase` instance using `object`

## 🛠️ Tech Stack

| | |
|---|---|
| Language | Kotlin |
| Min SDK | 26 |

## 🗂️ Structure

```
creationalpattern/
├── builderpattern/    → UserProfileBuilder
├── factorypattern/    → Notification, EmailNotification, SmsNotification, CreatorNotification
└── singletonpattern/  → DataBase
```

## ▶️ Getting Started

1. Clone the repo:
   ```bash
   git clone https://github.com/mahmoudragap77/DesignPattern.git
   ```
2. Open it in **Android Studio**.
3. Wait for Gradle sync, then run it on an emulator or a device.
