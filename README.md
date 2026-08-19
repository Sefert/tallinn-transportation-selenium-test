# Tallinn Transportation UI Tests

Selenium UI test suite for the Tallinn public transport site, https://transport.tallinn.ee/.

## Approach

The suite is built on the page object pattern: each page and navigation area is modelled as its own class, so the tests describe intent while the locators stay in one place. Drivers come from a factory selected by a `DriverType` enum, which lets the same tests run on Firefox or Chrome without changing test code. Environment-specific values — driver binary paths and the target URL — are loaded from a properties file rather than hardcoded.

## Layout

```
src/test/java/Factory/      WebDriver factory
src/test/java/Enums/        supported driver types
src/test/java/Page/         page objects
  Page/NavBar/              main, area and info menus
  Page/TravelPlanner/       travel planner, basic and advanced
  Page/Header/              header and language selection
src/test/java/Util/         property and file helpers
src/test/java/BaseTest.java shared setup and teardown
```

## Stack

Java, Gradle, Selenium, JUnit 5, Lombok

## Setup

Set the driver paths and target URL in `src/test/resources/test.properties`:

```
firefoxDriver = <path to geckodriver>
chromeDriver  = <path to chromedriver>
homePage      = https://transport.tallinn.ee/
```

## Running

```
./gradlew test
```
