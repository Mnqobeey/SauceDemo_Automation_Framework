# SauceDemo Automation Framework

[![CI](https://github.com/Mnqobeey/SauceDemo_Automation_Framework/actions/workflows/ci.yml/badge.svg)](https://github.com/Mnqobeey/SauceDemo_Automation_Framework/actions/workflows/ci.yml)
![Java 17](https://img.shields.io/badge/Java-17-007396?logo=openjdk&logoColor=white)
![Selenium 4](https://img.shields.io/badge/Selenium-4-43B02A?logo=selenium&logoColor=white)
![Cucumber](https://img.shields.io/badge/Cucumber-BDD-23D96C?logo=cucumber&logoColor=white)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)

End-to-end UI test framework for the [SauceDemo](https://www.saucedemo.com/) store. It drives the checkout journey from login to order confirmation, with a layered design that is easy to extend, configure per environment and run in CI.

**Latest test report:** [mnqobeey.github.io/SauceDemo_Automation_Framework](https://mnqobeey.github.io/SauceDemo_Automation_Framework/)

## Coverage

| Feature | Scenario | Tags |
| --- | --- | --- |
| Checkout | Log in, add two products, verify the cart, enter shipping details, complete the order and assert the confirmation message | `@smoke` `@checkout` |

## Architecture

```text
Feature files (Gherkin)          what the business expects
        │
Step definitions                 maps each step to page actions and assertions
        │
Page objects                     one class per screen; locators live here only
        │
BasePage                         explicit waits and safe interaction helpers
        │
DriverFactory  ◄── TestConfig    thread-local WebDriver; layered configuration
```

- **Page Object Model.** Locators and page behaviour are kept out of the steps, so a UI change is fixed in one place.
- **Explicit waits.** `BasePage` wraps every interaction in a `WebDriverWait`, which avoids brittle sleeps.
- **Thread-local driver.** `DriverFactory` keeps one browser per thread, so the suite is ready for parallel runs.
- **Layered configuration.** `TestConfig` resolves each key from a JVM system property, then an environment variable, then `test.properties`. The same build runs locally and in CI without code changes.
- **Failure evidence.** A Cucumber hook attaches a screenshot to the report whenever a scenario fails.

## Tech stack

Java 17 · Selenium WebDriver 4 · Cucumber 7 · JUnit 4 · WebDriverManager · Log4j 2 · Maven · GitHub Actions · Jenkins

## Getting started

Prerequisites: JDK 17+, Maven 3.9+ and Google Chrome.

```bash
mvn test                      # run with a visible browser
mvn test -Dheadless=true      # run headless
```

Run a subset by tag:

```bash
mvn test -Dcucumber.filter.tags="@smoke"
```

## Configuration

Defaults live in [`src/test/resources/config/test.properties`](src/test/resources/config/test.properties). Override any key without editing the file:

| Key | Default | Override example |
| --- | --- | --- |
| `base.url` | `https://www.saucedemo.com/` | `-Dbase.url=...` or `BASE_URL=...` |
| `headless` | `false` | `-Dheadless=true` or `HEADLESS=true` |
| `timeout.seconds` | `15` | `-Dtimeout.seconds=30` |
| `page.load.timeout.seconds` | `30` | `PAGE_LOAD_TIMEOUT_SECONDS=60` |

Environment variable names are the key in upper case, with dots replaced by underscores.

## Reports

Each run writes reports to `target/`:

| File | Format |
| --- | --- |
| `cucumber-report.html` | Readable HTML report, with screenshots of failures |
| `cucumber-report.json` | Machine-readable results for dashboards |
| `cucumber-report.xml` | JUnit XML for CI test summaries |

## Continuous integration

- **GitHub Actions** ([`ci.yml`](.github/workflows/ci.yml)) runs the suite headless on every push, on every pull request and weekly. It uploads the reports as a build artifact and publishes the latest `main` run to [GitHub Pages](https://mnqobeey.github.io/SauceDemo_Automation_Framework/).
- **Jenkins** ([`Jenkinsfile`](Jenkinsfile)) runs a declarative pipeline with compile and test stages. It publishes JUnit results and archives the Cucumber reports.

## Project structure

```text
src/test/java/com/mnqobeey/saucedemo/
├── config/      TestConfig: layered configuration lookup
├── core/        DriverFactory: browser lifecycle
├── hooks/       Cucumber before/after hooks, screenshots on failure
├── pages/       BasePage and one page object per screen
├── runners/     JUnit Cucumber runner and report plugins
└── steps/       Step definitions
src/test/resources/
├── config/      test.properties
├── features/    Gherkin feature files
└── log4j2.properties
```

## Notes

- Uses SauceDemo's public demo credentials only. No private accounts or secrets are stored in the repository.
- Browser drivers are resolved at runtime, so none are committed.

## License

[MIT](LICENSE)
