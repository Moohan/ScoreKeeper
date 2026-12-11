# ScoreKeeper

A small Android app for keeping score during a game. Choose the number of players, optionally enter names, then use the score screen to record points. This repository contains the source; no store install is documented.

## Build from source

Open the project in Android Studio with JDK 17 and the Android 34 SDK. To build a debug APK or run the local JVM tests, use the Gradle wrapper from the repository root:

```sh
./gradlew :app:assembleDebug
./gradlew :app:testDebugUnitTest
```

The minimum Android version in the app configuration is Android 5.0 (API 21). The launcher and score screen are in the [Android app module](app/).

[MIT licence](LICENSE) for the original app source. Third-party components keep their own licences.
