# 📚 ClassCrate – Android Learning & Study Resource App

<p align="center">
  <b>A student-focused Android application for accessing class learning resources in one place.</b>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Platform-Android-brightgreen?logo=android" alt="Android">
  <img src="https://img.shields.io/badge/Language-Java-orange?logo=java" alt="Java">
  <img src="https://img.shields.io/badge/UI-XML-blue" alt="XML">
  <img src="https://img.shields.io/badge/Compile%20SDK-35-informational" alt="Compile SDK 35">
  <img src="https://img.shields.io/badge/Version-1.1-success" alt="Version 1.1">
</p>

## 📖 About the Project

**ClassCrate** is an Android application developed to make academic learning resources easier for students to access. It provides a navigation-based interface through which users can move between app sections and access shared study material.

The project is built with **Java and XML** in Android Studio. Its codebase uses AndroidX Navigation, Material Components, Firebase services, and a PDF-viewer library. The app also includes common utility actions such as About, Share, Rate, Dark Mode, and Exit.

> **Repository:** [Yatendra-Kumar-111/ClassCrateApp](https://github.com/Yatendra-Kumar-111/ClassCrateApp)  
> **Application ID:** `com.learningwithteam.classcrate1`  
> **Current configured app version:** `1.1` (versionCode `2`)

---

## ✨ Features

The following features are reflected in the repository's current source/configuration:

- **Splash / launch screen:** `MainActivity` displays the initial screen and then opens the main navigation activity.
- **Navigation drawer:** Main app navigation is managed through `NavigationDrawerViewsActivity` and AndroidX Navigation.
- **Home destination:** The navigation graph is configured around the Home destination.
- **Dark Mode:** A navigation-drawer action switches the app's night-mode setting.
- **About screen:** Opens the app's About screen.
- **Rate and feedback:** Provides a rating dialog and submits rating/feedback data to Firebase Realtime Database under `app_ratings`.
- **Share:** Shares the configured Google Drive folder link through Android's share chooser.
- **Exit confirmation:** Displays a confirmation dialog before closing the app.
- **PDF resource support:** The project includes an Android PDF-viewer dependency for displaying PDF learning resources.
- **View Binding:** Enabled in the app module to access layout views safely.
- **Firebase integration:** Firebase Analytics, Realtime Database and Authentication dependencies are configured in the app module.

Some dependencies are configured in Gradle but their use may vary by screen or implementation. The feature list should be updated as the app evolves.

---

## 🧰 Tech Stack & Libraries

| Technology / Library | Usage |
|---|---|
| Java 11 language compatibility | Android application code |
| XML | Android layouts and resources |
| Android Studio | Development environment |
| Android Gradle Plugin 8.9.0 | Android build configuration |
| Android SDK 35 | Compile and target SDK |
| AndroidX AppCompat | Backward-compatible app components |
| Material Components | Material UI components |
| ConstraintLayout | Responsive UI layouts |
| AndroidX Navigation | Navigation between app destinations |
| ViewModel & LiveData | Lifecycle-aware UI data components |
| View Binding | Type-safe view access |
| Firebase Analytics | App analytics integration |
| Firebase Realtime Database | Rating and feedback data storage |
| Firebase Authentication | Authentication dependency configured in Gradle |
| Android PDF Viewer (`com.github.mhiew`) | PDF rendering support |
| Glide 4.16.0 | Image loading, including thumbnail use cases |
| AndroidX Credentials / Google Identity | Google sign-in related dependencies configured in Gradle |
| JUnit & Espresso | Unit and UI testing dependencies |

---

## 🏗️ Application Architecture

The project uses Android Activities and Fragments with AndroidX Navigation. The main navigation activity configures the drawer and navigation controller. View Binding is enabled in the app module.

The project also includes Lifecycle ViewModel and LiveData dependencies for lifecycle-aware UI state management.

### Main application flow

```text
App Launch
    |
    v
MainActivity
(Splash / Initial Screen)
    |
    v
NavigationDrawerViewsActivity
    |
    +---- Navigation Drawer
    |       |
    |       +---- Home
    |       +---- Dark Mode
    |       +---- About
    |       +---- Rate App
    |       +---- Share App
    |       +---- Exit
    |
    +---- Home / App Content
            |
            +---- Learning resources
            +---- PDF viewing support
```

*This is a high-level view of the flow and menu actions visible in the inspected source. Actual destinations and resource screens are defined by the app's navigation graph and UI implementation.*

---

## 🔥 Firebase Configuration

The app module configures the Google Services Gradle plugin and includes Firebase dependencies for:

- Firebase Analytics
- Firebase Realtime Database
- Firebase Authentication

The rating dialog writes submitted rating and feedback values to the Realtime Database path:

```text
app_ratings/
    <generated-record-key>/
        rating: <rating-value>
        feedback: <feedback-text>
```

### Important setup note

The repository must have a valid Firebase project configuration for Firebase-backed functionality to work. The Google Services configuration file is generally named `google-services.json` and belongs in the `app/` directory. Do not publish private credentials or sensitive configuration values in public repositories. Review Firebase Security Rules before using the app with real users.

---

## ⚙️ Requirements

- Android Studio compatible with the project's Android Gradle Plugin.
- Android SDK Platform 35.
- JDK 11-compatible Java toolchain for the configured source/target compatibility (use the Gradle/Android Studio recommended JDK if required by the build plugin).
- Android device or emulator running **Android 7.0 (API 24) or later**.
- Internet connection for Firebase and online shared resources.

The app module currently specifies:

| Setting | Value |
|---|---|
| Namespace | `com.learningwithteam.classcrate1` |
| Application ID | `com.learningwithteam.classcrate1` |
| Compile SDK | 35 |
| Minimum SDK | 24 |
| Target SDK | 35 |
| Version Name | 1.1 |
| Version Code | 2 |
| Java Source Compatibility | 11 |
| Java Target Compatibility | 11 |

---

## 🚀 Getting Started

### 1. Clone the repository

```bash
git clone https://github.com/Yatendra-Kumar-111/ClassCrateApp.git
```

### 2. Open the project

1. Launch Android Studio.
2. Select **Open**.
3. Choose the cloned `ClassCrateApp` project directory.
4. Allow Gradle to sync and download the required dependencies.

### 3. Configure Firebase

If you want to run Firebase-backed features:

1. Create or use a Firebase project.
2. Register an Android app with application ID `com.learningwithteam.classcrate1`.
3. Download the matching `google-services.json`.
4. Place it inside the `app/` directory.
5. Enable and configure the Firebase products used by the app.
6. Set appropriate Firebase Realtime Database Security Rules.

Do not commit service-account keys, private credentials, or other secrets.

### 4. Run the application

1. Connect an Android device with USB debugging enabled, or start an emulator.
2. Select the device in Android Studio.
3. Click **Run**.

### Build from the command line

On Windows:

```bash
gradlew.bat assembleDebug
```

On macOS / Linux:

```bash
./gradlew assembleDebug
```

The debug APK is normally generated under:

```text
app/build/outputs/apk/debug/
```

---

## 📂 Project Structure

The repository is an Android Gradle project. The following is a conceptual overview of its key locations; the exact Java package and resource contents are maintained in the `app/src/main/` directory.

```text
ClassCrateApp/
│
├── app/
│   ├── src/
│   │   └── main/
│   │       ├── java/
│   │       │   └── com/learningwithteam/classcrate1/
│   │       │       ├── MainActivity.java
│   │       │       ├── NavigationDrawerViewsActivity.java
│   │       │       ├── AboutUsLayout.java
│   │       │       ├── LoginActivity.java
│   │       │       └── ...
│   │       ├── res/
│   │       │   ├── layout/
│   │       │   ├── navigation/
│   │       │   ├── menu/
│   │       │   ├── drawable/
│   │       │   ├── anim/
│   │       │   └── values/
│   │       └── AndroidManifest.xml
│   └── build.gradle.kts
│
├── gradle/
│   └── libs.versions.toml
│
├── build.gradle.kts
├── gradle.properties
├── gradlew
├── gradlew.bat
├── settings.gradle.kts
└── README.md
```

The Java class names shown above are based on the manifest and inspected source files. Other folders and classes may be present in the repository.

---

## 🔐 Permissions

The application manifest declares the Internet permission:

```xml
<uses-permission android:name="android.permission.INTERNET" />
```

This is required for network-dependent functionality such as Firebase and online resources.

---

## 🖼️ Screenshots

Add screenshots of the running application in a repository folder such as `screenshots/`, then replace the placeholders below with the actual image paths.

| Screen | Preview |
|---|---|
| Home Screen | `screenshots/home.png` |
| Navigation Drawer | `screenshots/navigation-drawer.png` |
| PDF Viewer | `screenshots/pdf-viewer.png` |
| Dark Mode | `screenshots/dark-mode.png` |
| Rating Dialog | `screenshots/rating-dialog.png` |

Example Markdown:

```markdown
![ClassCrate Home Screen](screenshots/home.png)
```

---

## 🛣️ Future Enhancements

Potential improvements for upcoming versions:

- Organize study materials by subject, semester, and topic.
- Add search and filtering for learning resources.
- Add offline PDF downloads and a saved-materials section.
- Add bookmarks and recently viewed documents.
- Improve loading, empty-state, and network-error handling.
- Expand announcements, assignments, and timetable functionality.
- Add automated tests for navigation and key user flows.
- Review authentication and user-specific features if they become part of the product scope.

---

## 🤝 Contributing

Suggestions and improvements are welcome.

1. Fork the repository.
2. Create a feature branch:

   ```bash
   git checkout -b feature/your-feature-name
   ```

3. Make your changes and test the app.
4. Commit your changes:

   ```bash
   git commit -m "Add: describe your change"
   ```

5. Push the branch and open a Pull Request.

---

## 👨‍💻 Developer

**Yatendra Kumar**

- GitHub: [@Yatendra-Kumar-111](https://github.com/Yatendra-Kumar-111)
- Project: [ClassCrateApp](https://github.com/Yatendra-Kumar-111/ClassCrateApp)

---

## 📄 License

No license file was identified in the repository's root listing when this README was prepared. Unless a license is added, reuse and redistribution of this project's code are not automatically granted. Add a `LICENSE` file if you intend to specify reuse permissions.

---

<p align="center">
  Made with ❤️ for students and learning.
</p>
