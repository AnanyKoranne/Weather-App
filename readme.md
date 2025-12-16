# Weather App (Android)

A simple Android weather app (Kotlin) that fetches current weather for a city using WeatherAPI and displays the temperature in Celsius or Fahrenheit.

Key points
- Language: Kotlin
- Architecture: Single-Activity small demo app
- Networking: OkHttp
- JSON parsing: Gson

Features
- Enter a city name and tap "Find!" to fetch current weather
- Toggle temperature units between Celsius and Fahrenheit

Dependencies (declared in `app/build.gradle.kts`)
- com.squareup.okhttp3:okhttp:4.12.0
- com.google.code.gson:gson:2.8.9
- AndroidX libraries (AppCompat, ConstraintLayout, Material, core-ktx)

How it works (brief)
- The app sends a GET request to WeatherAPI's current weather endpoint (current.json).
- The response is parsed into Kotlin data classes (`WeatherResponse`, `Location`, `Current`) defined in `app/src/main/java/com/example/weather/weatherData.kt`.
- `MainActivity` updates the UI on the main thread using `runOnUiThread` after receiving the response.

Important: API key
- The example app currently contains a hard-coded API key in `MainActivity.kt` (variable `apiKey`).
- For production or sharing, do NOT commit your API key. Move it to a safe place, for example:
	- `local.properties` (not committed) and read from code via a gradle property
	- `gradle.properties` (also not committed/shared), or
	- Android `strings.xml` using build-time injection (or use a secure backend)

Build & run (quick)
1. Install Android Studio and the Android SDK (the project uses compileSdk 33).
2. Open the project folder in Android Studio.
3. (Optional) Replace the hard-coded API key in `app/src/main/java/com/example/weather/MainActivity.kt` with your key or wire it via a properties file.
4. Run on an emulator or a connected device via the Run button.

Command-line (Windows PowerShell) using the Gradle wrapper
```powershell
.
# from project root
.\gradlew.bat assembleDebug
.\gradlew.bat installDebug  # installs on a connected device/emulator
```




