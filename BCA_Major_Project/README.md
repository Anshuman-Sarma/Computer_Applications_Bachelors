# BCA MAJOR PROJECT

## PROJECT TITLE
**Hey Mom!: A Childcare Assistant App for New Mothers**

---

## STUDENT DETAILS
* **Course:** Bachelor of Computer Applications (BCA)
* **Project:** Major Project (6th Semester)
* **Project Members:**
  * Anshuman Sarma
  * Nyubenlo Seb
  * Owen Warlarpih

---

## PROJECT OVERVIEW
This Major Project was developed as part of the BCA curriculum. **Hey Mom!** is an intuitive Android-based childcare assistant application built to support new mothers and parents by centralizing essential baby care routines-from feeding and sleep tracking to vaccination reminders-in one place. With smart integrations like Google Maps and real-time, weather-based suggestions, the app goes beyond a simple tracker and serves as a practical maternal and infant care companion.

---

## FOLDER CONTENTS
1. **Project_Report/**
   Contains the complete Major Project report, including the problem statement, objectives, methodology, system design, implementation details, results, and references.
2. **Implementation_Video/**
   Contains a demonstration video showing the working of the application and its major features.
3. **Presentation/**
   Contains the presentation materials prepared for the Major Project.
4. **Project_Source_Code/**
   Contains the Android application source code and related project files.

---

## KEY FEATURES

### Feeding Schedule Tracker
* Log and monitor breast or bottle feeding sessions
* Track feeding duration, quantity, and intervals
* Receive reminders for upcoming feeding times
* View feeding history and patterns over time

### Sleep Time Monitor
* Record sleep and wake cycles throughout the day
* Visualize sleep patterns to identify trends
* Set gentle reminders for nap schedules
* Track total daily sleep duration

### Vaccination Reminders
* Built-in vaccination schedule based on standard pediatric guidelines
* Timely push notifications before upcoming vaccine dates
* Log completed vaccinations with date and notes

### Nearby Clinic Locator (Google Maps API)
* Locate child clinics, pediatricians, and hospitals nearby
* Interactive map view with markers for healthcare facilities
* Get directions directly within the app
* View clinic details such as contact info and operating hours

### Weather-Based Baby Care Suggestions
* Real-time weather data integrated into the app
* Contextual tips for baby comfort based on current conditions (e.g., hydration reminders on hot days, layering advice on cold days)
* Alerts for weather conditions that may affect outdoor activities

### Simple & Intuitive UI
* Clean, parent-friendly interface designed for quick access and minimal learning curve
* Accessible design with readable fonts, clear visual hierarchy, and a soft color palette

---

## TECHNOLOGIES USED
| Layer | Technology |
|---|---|
| Platform | Android SDK (Kotlin / Java) |
| IDE | Android Studio |
| UI Components | XML / Android Material Design |
| Database / Storage | MySQL / SQLite (Room Database) |
| Maps & Location | Google Maps API |
| Weather Data | Weather API (OpenWeatherMap or similar) |
| Notifications | Android AlarmManager / WorkManager |

---

## GETTING STARTED (SOURCE CODE)

### Prerequisites
* Android Studio (latest stable version)
* Android SDK 21 (Lollipop) or higher
* A Google Maps API key
* A Weather API key (e.g., OpenWeatherMap)

### Setup
1. Open **Android Studio** and select **Open an existing project**.
2. Navigate to the `Project_Source_Code/` directory.
3. Add your API keys to `local.properties` or `strings.xml`:
   ```xml
   <string name="google_maps_key">YOUR_GOOGLE_MAPS_API_KEY</string>
   <string name="weather_api_key">YOUR_WEATHER_API_KEY</string>
