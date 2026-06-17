# OK Test Automation Framework

<div align="center">

![Java](https://img.shields.io/badge/Java-17-orange?logo=openjdk&logoColor=white)
![Maven](https://img.shields.io/badge/Maven-3.9-C71A36?logo=apachemaven&logoColor=white)
![Selenium](https://img.shields.io/badge/Selenium-4.41-43B02A?logo=selenium&logoColor=white)
![TestNG](https://img.shields.io/badge/TestNG-7.12-DC143C?logo=testng&logoColor=white)
![Allure Report](https://img.shields.io/badge/Allure%20Report-2.34-brightgreen?logo=statuspage&logoColor=white)
![CI](https://img.shields.io/badge/CI-GitHub%20Actions-2088FF?logo=githubactions&logoColor=white)

A production-grade **Selenium WebDriver** test automation framework built in **Java**, following the **Page Object Model** pattern. Designed for scalability, parallel execution, and rich Allure reporting.

</div>

---

## Table of Contents

- [Overview](#overview)
- [Tech Stack](#tech-stack)
- [Project Structure](#project-structure)
- [Framework Architecture](#framework-architecture)
- [Test Coverage](#test-coverage)
- [Configuration](#configuration)
- [Prerequisites](#prerequisites)
- [Running Tests](#running-tests)
- [Reports and Outputs](#reports-and-outputs)
- [CI/CD Pipeline](#cicd-pipeline)

---

## Overview

This framework provides full UI automation coverage for two web applications:

| Application | URL |
|---|---|
| The Internet | https://the-internet.herokuapp.com |
| Automation Exercise | https://automationexercise.com |

**Key capabilities:**

- Thread-safe browser session management via `ThreadLocal<WebDriver>`
- Multi-browser support (Chrome, Edge) in local, headless, and remote modes
- Automatic screenshot capture and screen recording on test failure
- Allure report auto-generation with environment info and attachments
- REST API helpers via Rest-Assured for API-level verification
- Structured logging via Log4j2
- JSON and Properties-based test data management
- Custom TestNG listeners for full lifecycle control

---

## Tech Stack

| Layer | Technology | Version |
|---|---|---|
| Language | Java | 17 |
| Build | Apache Maven | 3.9+ |
| Browser Automation | Selenium WebDriver | 4.41.0 |
| Test Framework | TestNG | 7.12.0 |
| Reporting | Allure TestNG | 2.34.0 |
| Logging | Log4j2 | 2.25.3 |
| API Testing | Rest Assured | 5.5.0 |
| Data Parsing | Jackson Databind | 2.17.0 |
| Data Parsing | JSONPath / json-simple | 3.0.0 / 1.1.1 |
| Test Data | Java Faker | 1.0.2 |
| Media | JAVE (video encoding) | 3.5.0 |
| HTML Parsing | Jsoup | 1.22.1 |
| AOP Weaving | AspectJ Weaver | 1.9.20.1 |

---

## Project Structure

```
FirstSeleniumWebDriverFW/
|
+-- .github/
|   +-- workflows/
|       +-- E2E_Regression_Pipeline.yml     # GitHub Actions CI pipeline
|
+-- src/
|   +-- main/
|   |   +-- java/
|   |   |   +-- driver/                     # Browser driver layer
|   |   |   |   +-- AbstractDriver.java
|   |   |   |   +-- Browser.java            # Browser enum (CHROME, EDGE)
|   |   |   |   +-- BrowserOptions.java     # Chrome/Edge options builder
|   |   |   |   +-- Chrome.java
|   |   |   |   +-- Edge.java
|   |   |   |   +-- DriverFactory.java      # ThreadLocal WebDriver factory
|   |   |   |   +-- GUIDriver.java
|   |   |   |   +-- UITest.java
|   |   |   |   +-- WebDriverProvider.java
|   |   |   |
|   |   |   +-- pages/
|   |   |   |   +-- internet/               # 24 page objects for the-internet.herokuapp.com
|   |   |   |   |   +-- HomePage.java
|   |   |   |   |   +-- LoginPage.java
|   |   |   |   |   +-- CheckBoxPage.java
|   |   |   |   |   +-- DropDownPage.java
|   |   |   |   |   +-- DragAndDropPage.java
|   |   |   |   |   +-- FramesPage.java
|   |   |   |   |   +-- HoversPage.java
|   |   |   |   |   +-- JavaScriptAlertPage.java
|   |   |   |   |   +-- ShadowDomPage.java
|   |   |   |   |   +-- FileUploadPage.java
|   |   |   |   |   +-- ... (and more)
|   |   |   |   |
|   |   |   |   +-- com/automationexercices/
|   |   |   |       +-- pages/              # 13 page objects for automationexercise.com
|   |   |   |       |   +-- SignupLoginPage.java
|   |   |   |       |   +-- SignUpPage.java
|   |   |   |       |   +-- ProductsPage.java
|   |   |   |       |   +-- CartPage.java
|   |   |   |       |   +-- CheckoutPage.java
|   |   |   |       |   +-- PaymentPage.java
|   |   |   |       |   +-- ... (and more)
|   |   |   |       +-- components/         # Reusable UI components
|   |   |   |       +-- models/             # Data model classes
|   |   |   |       +-- apis/               # API helper classes
|   |   |   |       +-- base/               # Base page class
|   |   |   |
|   |   |   +-- utils/
|   |   |   |   +-- actions/                # Selenium action wrappers
|   |   |   |   |   +-- ElementActions.java
|   |   |   |   |   +-- AlertActions.java
|   |   |   |   |   +-- FramesActions.java
|   |   |   |   +-- api/                    # REST-Assured helpers
|   |   |   |   |   +-- RestHelper.java
|   |   |   |   |   +-- HeaderUtils.java
|   |   |   |   |   +-- QueryParamUtils.java
|   |   |   |   +-- dataReader/
|   |   |   |   |   +-- PropertyReader.java
|   |   |   |   |   +-- JsonReader.java
|   |   |   |   +-- logs/
|   |   |   |   |   +-- LogsManager.java
|   |   |   |   +-- media/
|   |   |   |   |   +-- ScreenshotManager.java
|   |   |   |   |   +-- ScreenRecordManager.java
|   |   |   |   +-- report/
|   |   |   |   |   +-- AllureReportGenerator.java
|   |   |   |   |   +-- AllureAttachmentManager.java
|   |   |   |   |   +-- AllureBinaryManager.java
|   |   |   |   |   +-- AllureConstants.java
|   |   |   |   |   +-- AllureEnvironmentManager.java
|   |   |   |   +-- validations/
|   |   |   |   |   +-- BaseAssertion.java
|   |   |   |   |   +-- Validation.java
|   |   |   |   |   +-- Verification.java
|   |   |   |   +-- BrowserManager.java
|   |   |   |   +-- WaitManager.java
|   |   |   |   +-- FileManager.java
|   |   |   |   +-- TimeManager.java
|   |   |   |   +-- LocatorUtils.java
|   |   |   |   +-- OSUtils.java
|   |   |   |   +-- TerminalUtils.java
|   |   |   |
|   |   |   +-- customlisteners/
|   |   |       +-- TestNGListeners.java    # Full lifecycle listener
|   |   |
|   |   +-- resources/                      # Framework configuration files
|   |
|   +-- test/
|       +-- java/
|           +-- internet/                   # 16 test modules for the-internet.herokuapp.com
|           |   +-- login/
|           |   +-- checkbox/
|           |   +-- dropdown/
|           |   +-- draganddrop/
|           |   +-- frames/
|           |   +-- hovers/
|           |   +-- js/
|           |   +-- modals/
|           |   +-- shadowdom/
|           |   +-- upload/
|           |   +-- navigation/
|           |   +-- actions/
|           |   +-- keys/
|           |   +-- wait/
|           |   +-- basicauth/
|           |   +-- base/
|           |
|           +-- com/automationexercices/   # 9 test classes for automationexercise.com
|               +-- BaseTests.java
|               +-- LoginTests.java
|               +-- RegisterTests.java
|               +-- ProductsTest.java
|               +-- ProductDetailsTests.java
|               +-- CartTests.java
|               +-- CheckoutTests.java
|               +-- PaymentTests.java
|               +-- E2ETests.java
|
+-- Flows/
|   +-- driver_factory_flow.svg             # Architecture flow diagram
|
+-- allure-results/                         # Raw Allure results (git-ignored)
+-- allure-report/                          # Generated HTML report (git-ignored)
+-- test-outputs/                           # Screenshots, videos, reports (git-ignored)
+-- pom.xml
```

---

## Framework Architecture

### Driver Layer

`DriverFactory` uses a `ThreadLocal<WebDriver>` to isolate browser sessions per thread, enabling safe parallel test execution. Browser instantiation is driven by the `Browser` enum and configured via `BrowserOptions`.

```
Browser enum (CHROME / EDGE)
        |
        v
AbstractDriver --> Chrome.java / Edge.java
        |
        v
BrowserOptions (local / headless / remote)
        |
        v
DriverFactory.initDriver() --> ThreadLocal<WebDriver>
```

### TestNG Listener Lifecycle

`TestNGListeners` hooks into every phase of execution to automate setup, media capture, and reporting:

```
onStart        -> Initialize Allure environment metadata
onTestStart    -> Begin screen recording
onTestSuccess  -> Attach execution logs to Allure
onTestFailure  -> Capture screenshot + stop recording -> attach both to Allure
onFinish       -> Generate Allure HTML report -> auto-open in browser
```

### Page Object Model

Every page class encapsulates locators and interactions for a single page. Tests interact exclusively with page object methods — never with raw WebDriver calls.

---

## Test Coverage

### The Internet — `the-internet.herokuapp.com`

| Module | What Is Tested |
|---|---|
| `login` | Valid / invalid login, secure area access |
| `checkbox` | Select and deselect checkboxes |
| `dropdown` | Single-select dropdown options |
| `draganddrop` | Drag-and-drop element interactions |
| `frames` | iFrames, nested frames, frame switching |
| `hovers` | Mouse hover reveals hidden content |
| `js` | JavaScript alerts (confirm, prompt, alert) |
| `modals` | Modal dialog open/close/confirm |
| `shadowdom` | Querying elements inside Shadow DOM |
| `upload` | File upload via input and drag-and-drop |
| `navigation` | Multiple windows, new tab handling |
| `actions` | Right-click context menu, mouse actions |
| `keys` | Key press events and keyboard input |
| `wait` | Dynamic loading (example 1 & 2), explicit waits |
| `basicauth` | HTTP Basic Authentication |

### Automation Exercise — `automationexercise.com`

| Test Class | What Is Tested |
|---|---|
| `LoginTests` | Valid login, invalid credentials, logout flow |
| `RegisterTests` | New user registration with generated Faker data |
| `ProductsTest` | Product listing page, search functionality |
| `ProductDetailsTests` | Product detail page content and actions |
| `CartTests` | Add to cart, view cart, remove items |
| `CheckoutTests` | Checkout flow, address form validation |
| `PaymentTests` | Payment form submission and confirmation |
| `E2ETests` | Full user journey from register to order completion |

---

## Configuration

All framework settings are driven by property files in `src/main/resources/`.

### `webApp.properties`

```properties
browserType=chrome          # chrome | edge
executionType=local         # local | localHeadless | remote
```

### Supported Execution Modes

| `browserType` | `executionType` | Description |
|---|---|---|
| `chrome` | `local` | Chrome with visible browser window |
| `chrome` | `localHeadless` | Chrome with no browser window |
| `edge` | `local` | Edge with visible browser window |
| `edge` | `localHeadless` | Edge with no browser window |
| `chrome` / `edge` | `remote` | Remote Selenium Grid |

> Any property can be overridden at runtime using `-D` JVM arguments.

---

## Prerequisites

| Requirement | Version |
|---|---|
| Java JDK | 17 or later |
| Apache Maven | 3.9 or later |
| Chrome or Edge browser | Latest stable |
| Allure CLI *(optional)* | Latest |

**Install Allure CLI (optional, for manual report generation):**

```bash
# macOS
brew install allure

# Windows via Scoop
scoop install allure
```

---

## Running Tests

**Run the full test suite:**

```bash
mvn clean test
```

**Run a specific test class:**

```bash
mvn -Dtest=LoginTests clean test
```

**Run multiple test classes:**

```bash
mvn -Dtest="LoginTests,RegisterTests,E2ETests" clean test
```

**Override browser and execution type at runtime:**

```bash
mvn -DbrowserType=edge -DexecutionType=localHeadless clean test
```

**Generate and open the Allure report manually:**

```bash
allure serve allure-results
```

---

## Reports and Outputs

Test execution produces the following artifacts automatically:

| Path | Contents |
|---|---|
| `test-outputs/reports/` | TestNG HTML report |
| `test-outputs/screenshots/` | PNG screenshots captured on failure |
| `test-outputs/videos/` | MP4 screen recordings captured on failure |
| `allure-results/` | Raw Allure JSON results |
| `allure-report/` | Generated Allure HTML report |

> All output folders are git-ignored and regenerated on each run.

The Allure report is auto-generated and opened in the browser at the end of every local run via `AllureReportGenerator`.

---

## CI/CD Pipeline

A GitHub Actions workflow runs on every push or pull request to `master`, and can also be triggered manually.

**File:** `.github/workflows/E2E_Regression_Pipeline.yml`

```
Trigger:   push / pull_request to master | workflow_dispatch (manual)

Job: Edge_Linux
  Runner:    ubuntu-latest
  Java:      Zulu 21
  Maven:     3.9.12
  Browser:   Chrome (Headless)
  Command:   mvn -DexecutionType=LocalHeadless -DbrowserType=Chrome clean test
  Artifact:  HTML report uploaded as "Edge_Linux_Report"
```

The pipeline uploads the HTML test report as a downloadable artifact after every run.

---

## Author

**Omar Kandeel**
GitHub: [OmarKandeel1](https://github.com/OmarKandeel1)
