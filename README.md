# Color Gate Escape

Color Gate Escape is an Android puzzle game built with Kotlin. Players solve grid-based arrow puzzles by guiding colored arrows toward matching colored gates around the board.

## Gameplay

- Solve levels on a grid of colored directional arrows.
- Match arrow colors with the gates at the board edges.
- Progress through generated levels with changing board patterns.
- Choose levels and adjust game settings.
- Enjoy visual completion effects and vibration feedback.

The level generator includes introductory patterns and larger ring-style puzzles with changing directional tie-break rules.

## Technology

- Kotlin
- Android SDK
- AndroidX AppCompat and Activity KTX
- Material Components
- ConstraintLayout
- View Binding

## Run the project

1. Clone this repository.
2. Open it in Android Studio.
3. Allow Gradle sync to complete.
4. Run the app on an Android device or emulator.

The project includes Gradle wrapper scripts (`gradlew` and `gradlew.bat`) for command-line builds where a compatible JDK and Android SDK are installed.

## Project structure

- `app/src/main/java/com/example/colorgateescape/` — game, level, activity, and UI logic
- `app/src/main/res/` — Android resources
- `app/src/test/` — unit tests
- `app/src/androidTest/` — instrumentation tests

## Notes

This README describes the checked-in Android project structure and level-generation code. Device compatibility and gameplay should be tested on an emulator or physical Android device.
