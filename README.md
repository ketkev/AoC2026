# Advent of Code 2026

Advent of Code 2026 in Kotlin. AI-free puzzle solving.

## Run

Requires JDK 21.

    ./gradlew run                  # Last registered day
    ./gradlew run --args="1"       # Day 1
    ./gradlew run --args="1 2"     # Days 1 and 2
    ./gradlew run --args="all"     # All registered days

For a new day, copy `days/Template.txt` to `days/Day01.kt` under `src/main/kotlin/dev/ketkev/`. Add `Day01()` to the list in `Main.kt` and import it. Save your input in `input/01.txt`.
