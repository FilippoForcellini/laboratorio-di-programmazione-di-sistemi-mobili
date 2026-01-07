# Quiz App

Applicazione Android per quiz a risposta multipla sviluppata in Kotlin.

## Descrizione

Quiz App è un'applicazione mobile che permette agli utenti di testare le proprie conoscenze attraverso quiz a risposta multipla. L'app include domande di varie categorie come Informatica, Geografia, Storia, Arte, Scienza, Matematica, Sport e Cinema.

## Funzionalità

- **Quiz interattivo**: 10 domande a risposta multipla con feedback immediato
- **Sistema di punteggio**: 10 punti per ogni risposta corretta
- **Storico risultati**: Salvataggio locale dei risultati con Room Database
- **Classifica**: Visualizzazione dei migliori punteggi
- **UI moderna**: Interfaccia Material Design 3

## Architettura

L'app segue il pattern architetturale **MVVM** (Model-View-ViewModel):

```
com.example.quizapp/
├── activities/          # Activity (View)
│   ├── MainActivity.kt
│   ├── QuizActivity.kt
│   ├── ResultActivity.kt
│   └── HistoryActivity.kt
├── adapters/            # Adapter RecyclerView
│   └── HistoryAdapter.kt
├── database/            # Room Database
│   ├── QuizDatabase.kt
│   └── QuizResultDao.kt
├── models/              # Data classes
│   ├── Question.kt
│   ├── QuizResult.kt
│   └── QuizState.kt
├── repository/          # Repository pattern
│   ├── QuizRepository.kt
│   └── QuestionRepository.kt
├── viewmodels/          # ViewModel
│   └── QuizViewModel.kt
└── utils/               # Utility classes
```

## Tecnologie utilizzate

- **Linguaggio**: Kotlin
- **Min SDK**: 24 (Android 7.0)
- **Target SDK**: 34 (Android 14)
- **UI**: Material Design Components
- **Database**: Room
- **Architettura**: MVVM con ViewModel e LiveData
- **Concorrenza**: Kotlin Coroutines
- **View Binding**: Enabled

## Dipendenze principali

```kotlin
// AndroidX Core
implementation("androidx.core:core-ktx:1.12.0")
implementation("androidx.appcompat:appcompat:1.6.1")

// Material Design
implementation("com.google.android.material:material:1.11.0")

// ViewModel e LiveData
implementation("androidx.lifecycle:lifecycle-viewmodel-ktx:2.7.0")
implementation("androidx.lifecycle:lifecycle-livedata-ktx:2.7.0")

// Room Database
implementation("androidx.room:room-runtime:2.6.1")
implementation("androidx.room:room-ktx:2.6.1")
ksp("androidx.room:room-compiler:2.6.1")

// Coroutines
implementation("org.jetbrains.kotlinx:kotlinx-coroutines-android:1.7.3")
```

## Come eseguire

1. Aprire il progetto in Android Studio (Arctic Fox o superiore)
2. Sincronizzare Gradle
3. Eseguire su emulatore o dispositivo fisico

```bash
./gradlew assembleDebug
```

## Schermate

1. **Home**: Inserimento nome e avvio quiz
2. **Quiz**: Visualizzazione domande e selezione risposte
3. **Risultati**: Punteggio finale e valutazione
4. **Storico**: Lista dei quiz completati

## Autore

Progetto sviluppato per il corso di Laboratorio di Programmazione di Sistemi Mobili.

## Licenza

Questo progetto è rilasciato sotto licenza MIT.
