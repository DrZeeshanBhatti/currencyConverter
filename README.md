# currencyConverter

Developed by Dr. Zeeshan Bhatti

## Overview
`currencyConverter` (package: `com.bsit.currencyconverter`) is an Android Studio Java educational example that converts currency values between US Dollars (USD) and Pakistani Rupees (PKR) using a fixed exchange rate (`1 USD = 280.0 PKR`).

## Learning Objectives
- Reading and validating text input from an `EditText` (`!input.isEmpty()`).
- Parsing numeric values with `Double.parseDouble()`.
- Implementing two-way conversion buttons using `View.OnClickListener`.
- Displaying formatted conversion results and empty-input prompts in a `TextView`.

## Technologies Used
- **Language:** Java (Java 11)
- **UI & Layouts:** XML, `ConstraintLayout`
- **AndroidX Libraries:** `appcompat` (1.7.1), `activity` (1.10.1), `constraintlayout` (2.2.1)
- **Design:** Material Components (`com.google.android.material:material` 1.12.0)
- **Build System:** Gradle 8.13 (Kotlin DSL) with Android Gradle Plugin 8.11.1
- **Testing Dependencies:** JUnit 4, AndroidX JUnit, Espresso

## Project Features
- **USD to PKR (`btnPKR`):** Multiplies the entered amount by `RATE` (`280.0`) and displays `<usd> USD = <pkr> PKR`.
- **PKR to USD (`btnUSD`):** Divides the entered amount by `RATE` (`280.0`) and displays `<pkr> PKR = <usd> USD`.
- **Empty Input Check:** Prompts `"Please Enter an Amount"` if the input field is empty.

## Project Structure
```text
currencyConverter/
├── app/
│   ├── build.gradle.kts
│   └── src/main/
│       ├── AndroidManifest.xml
│       ├── java/com/bsit/currencyconverter/
│       │   └── MainActivity.java
│       └── res/
│           ├── layout/activity_main.xml
│           └── values/strings.xml
├── gradle/
│   ├── libs.versions.toml
│   └── wrapper/
├── build.gradle.kts
├── settings.gradle.kts
├── gradle.properties
├── gradlew
└── gradlew.bat
```

## Requirements
- **Android Studio:** Compatible with AGP 8.11.1 (exact version Not specified in project files)
- **JDK:** Java 11 (`sourceCompatibility` / `targetCompatibility` = `JavaVersion.VERSION_11`)
- **Gradle:** 8.13 (configured via Gradle Wrapper)
- **Android SDK:** `minSdk 24`, `compileSdk 36`, `targetSdk 36`

## How to Run
1. Clone or download this repository.
2. Open **Android Studio** and select **Open**.
3. Choose the `currencyConverter` folder.
4. Wait for Gradle Sync to finish.
5. Run on an emulator or physical Android device (API 24+).

## Educational Purpose
This project is an educational example for introductory Android application development classes covering input parsing, arithmetic calculations, and event handling.

## Author
Dr. Zeeshan Bhatti

GitHub:
https://github.com/DrZeeshanBhatti
