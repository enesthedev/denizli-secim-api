<p align="center">
  <img src=".github/assets/logo.svg" alt="Denizli Secim API logo" width="160">
</p>

<h1 align="center">Denizli Secim API</h1>

<p align="center">
  An open-source Java console app that replays an election in any Turkish city.
</p>

<p align="center">
  <a href="#features">Features</a> ·
  <a href="#requirements">Requirements</a> ·
  <a href="#getting-started">Getting started</a> ·
  <a href="#tests-and-coverage">Tests and coverage</a> ·
  <a href="#project-structure">Project structure</a>
</p>

Denizli Secim API models a city, the parties running in it and their vote counts. The demo in `Main.java` sets up Denizli with four parties, casts a few sample votes and prints the tally to the console. Console output is in Turkish.

## Features

- **Any city.** A `CityService` takes a city name and a list of parties, so the same code replays an election in any province.
- **Vote counting.** Add or remove a vote for a party by name. A vote count never drops below zero.
- **Clear errors.** Asking for a party that is not in the city's list throws an `IllegalArgumentException`.
- **Results list.** `getPartyVotes()` returns each party with its current vote count.

## Requirements

| Tool | Version |
|---|---|
| JDK | 18 (the version CI uses) |
| Maven | Any recent 3.x |

## Getting started

1. Clone the repository and open it in your IDE, or work from the command line.
2. Let Maven download the dependencies, then compile:

```bash
mvn compile
```

3. Run the demo:

```bash
java -cp target/classes tr.edu.medipol.h5210017.presentation.system.Main
```

## Tests and coverage

Tests use JUnit 5. JaCoCo writes a coverage report to `target/site/jacoco/index.html` during the test phase.

```bash
mvn test
```

GitHub Actions runs `mvn -B test` on every push and pull request to `master` and posts the coverage result on pull requests.

| Coverage | Note |
|---|---|
| 50.34% | `presentation/system/Main.java` is not covered. It is a console entry point with no return value, so it cannot be tested directly. |

## Project structure

```text
src/main/java/tr/edu/medipol/h5210017/
├── domain/Party.java                          Party name and vote count
├── infrastructure/services/CityService.java   City, its parties and vote operations
└── presentation/system/Main.java              Console demo
```
