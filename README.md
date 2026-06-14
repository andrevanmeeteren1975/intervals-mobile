# Intervals Mobile

Een native Android app waarmee je je trainingen van [intervals.icu](https://intervals.icu) op je mobiel kunt zien.

## Features

✅ **Trainingen ophalen** van intervals.icu API  
✅ **Lokale opslag** met Room database  
✅ **Offline support** - trainingen beschikbaar zonder internet  
✅ **Mooie UI** met Jetpack Compose  
✅ **Synchronisatie** met refresh knop  

## Requirements

- Android Studio Giraffe (2022.3) of nieuwer
- Android SDK 28+
- Kotlin 1.8.20+
- Gradle 8.0.0+

## Setup

### 1. Clone de repository
```bash
git clone https://github.com/andrevanmeeteren1975/intervals-mobile.git
cd intervals-mobile
```

### 2. Open in Android Studio
- Open Android Studio
- Kies: File → Open
- Selecteer het `intervals-mobile` project
- Wacht tot Gradle sync is afgerond

### 3. Verkrijg je API key van intervals.icu
- Log in op [intervals.icu](https://intervals.icu)
- Ga naar je account instellingen
- Genereer een API key
- Zorg dat je de key veilig bewaart

### 4. Run de app
- Verbind je Android device of start een emulator
- Kies Run → Run 'app'
- Voer je API key in de app in
- Klik "Trainingen Laden"

## Architectuur

```
app/src/main/java/com/intervals/mobile/
├── MainActivity.kt                 # Main entry point
├── IntervalsApplication.kt        # Hilt application
├── data/
│   ├── api/                        # Retrofit API service
│   ├── database/                   # Room database setup
│   ├── models/                     # Data models (Workout)
│   └── repository/                 # Repository pattern
├── di/                             # Dependency injection (Hilt)
├── ui/
│   ├── screens/                    # UI screens (Compose)
│   ├── viewmodel/                  # ViewModel
│   └── theme/                      # UI theme
└── ...
```

## Gebruikte technologieën

- **Kotlin** - Programmeertaal
- **Jetpack Compose** - Modern UI framework
- **Retrofit** - HTTP client
- **Room** - Local database
- **Hilt** - Dependency injection
- **Coroutines** - Async operations

## API Integration

De app gebruikt de intervals.icu API endpoint:
```
GET https://intervals.icu/v1/athlete/workouts
Header: Authorization: Bearer {API_KEY}
```

## Licentie

MIT License - zie LICENSE bestand

## Support

Heb je vragen of problemen? Open een [GitHub issue](https://github.com/andrevanmeeteren1975/intervals-mobile/issues).
