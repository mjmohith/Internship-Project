# Arogya-Sahaya Local

Arogya-Sahaya is a comprehensive health management and emergency assistance application designed to bridge the gap between users and essential healthcare services, particularly for rural and underserved communities.

## 🚀 Features

- **🆘 SOS Emergency**: A one-tap emergency alert system for immediate assistance.
- **💊 Pill Reminders**: Set and manage medication schedules with timely notifications to ensure adherence.
- **📊 Vital Log**: Record and monitor vital health metrics such as Blood Pressure and Heart Rate with visual charts for trend analysis.
- **👤 Medical Profile**: Maintain a digital record of personal health information, allergies, and medical history.
- **🤝 ASHA Connect**: A dedicated module to facilitate communication and data sharing with ASHA (Accredited Social Health Activist) workers.
- **🔔 Smart Notifications**: High-priority alerts for medication and health check-ups.

## 🛠 Technology Stack

- **Language**: Kotlin
- **UI Framework**: Jetpack Compose (Modern, declarative UI)
- **Architecture**: MVVM (Model-View-ViewModel)
- **Database**: Room Persistence Library (Offline-first approach)
- **Navigation**: Jetpack Compose Navigation
- **Visuals**: MPAndroidChart for health metric visualization
- **Concurrency**: Kotlin Coroutines & Flow
- **Dependency Injection**: KSP (Kotlin Symbol Processing)

## 📋 Prerequisites

- **Android Studio**: Iguana | 2023.2.1 or newer
- **JDK**: Version 17
- **Android SDK**: Level 34 (Compile & Target)
- **Min SDK**: Level 24 (Android 7.0+)

## ⚙️ Installation & Setup

1. **Clone the repository**:
   ```bash
   git clone <repository-url>
   ```

2. **Open in Android Studio**:
   Launch Android Studio and select "Open" to choose the `Internship` project folder.

3. **Configure SDK**:
   Ensure `local.properties` contains your Android SDK path:
   ```properties
   sdk.dir=C\:\\Users\\YourUser\\AppData\\Local\\Android\\Sdk
   ```

4. **Sync Project**:
   Click "Sync Project with Gradle Files" to download dependencies and configure the project structure.

5. **Run the App**:
   Connect an Android device or use an emulator and click the green **Run** button.

## 📂 Project Structure

- `app/src/main/java/.../alarms`: Notification and alarm management.
- `app/src/main/java/.../data`: Room DB, DAOs, and Entity models.
- `app/src/main/java/.../ui`: UI components and Compose screens.
- `app/src/main/java/.../viewmodel`: Business logic and UI state management.

## 🛡️ Permissions

- `SCHEDULE_EXACT_ALARM`: For precise medication reminders.
- `POST_NOTIFICATIONS`: To show alerts on Android 13+.
- `WAKE_LOCK` & `RECEIVE_BOOT_COMPLETED`: To ensure reminders persist after device restart.
- `VIBRATE`: For tactile emergency and reminder alerts.

## 📄 License

This project is part of an internship development program. All rights reserved.
