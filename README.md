BizCards is an Android flashcard app for studying business and economics terms. You can add your own cards, study them one at a time, and your cards are saved on the phone so they are still there after the app is closed.

[Software Demo Video](https://youtu.be/V5F1AEzmd1E)

<img src="docs/Screenshot_20261222-121434.png" alt="BizCards card list" width="250"> <img src="docs/Screenshot_20261222-121453.png" alt="BizCards term side" width="250"> <img src="docs/Screenshot_20261222-121511.png" alt="BizCards definition side" width="250">

# Development Environment

I built the app in Android Studio and tested it on a Nokia 1.4 phone running Android 11. I used Git and GitHub for version control.

The app is written in Kotlin. It uses these libraries and tools:
* Jetpack Compose with Material 3, for the screens and buttons
* Navigation Compose 2.8.9, to move between the deck list and the study screen
* Room 2.8.5, a database library that saves the cards on the phone
* KSP 2.3.6, which generates the database code that Room needs
* Android Gradle Plugin 9.1.1, which builds the app

# Useful Websites

* [Android Developers: Room](https://developer.android.com/training/data-storage/room)
* [Android Developers: Jetpack Compose](https://developer.android.com/jetpack/compose)
* [Android Developers: Migrate from kapt to KSP](https://developer.android.com/build/migrate-to-ksp)
* [Android Developers: Migrate to built-in Kotlin](https://developer.android.com/build/migrate-to-built-in-kotlin)
* [Kotlin Documentation](https://kotlinlang.org/docs/home.html)

# Future Work

* Edit and delete cards
* Search the cards, and shuffle them in the study screen
* Show a list of the cards marked "Review again"
* Add unit tests for the scoring logic
* Add a button that reads the term aloud
* Build the app automatically with GitHub Actions
* Sync the cards online with a cloud database
