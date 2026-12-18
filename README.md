# Veeva QA Automation Suite

Enterprise multi-module Java Test Automation Framework built with **Selenium 4**, **TestNG 7**, **Maven 3.9**, **Page Object Model**, and **Java 17 HttpClient**, automating end-to-end UI and REST API workflows.

---

## 🛠 Tech Stack & Architecture

| Layer | Technologies |
| :--- | :--- |
| **Language & Build** | Java 17, Apache Maven 3.9 (Multi-Module Reactor) |
| **UI Automation** | Selenium WebDriver 4, Page Object Model (`@FindBy` & `By`), Explicit & Fluent Waits |
| **API Automation** | `java.net.http.HttpClient`, Jackson / Gson JSON Parsing |
| **Test Framework** | TestNG 7 (Groups, DataProviders, Parallel Execution, Listeners, Retry Analyzer) |
| **Data & Reporting** | Properties, CSV, JSON, Log4j2, Custom HTML Summary & CSV Defect Logger |

---

## 📦 Multi-Module Structure

```text
veeva-qa-suite/
├── framework-core/      # Thread-safe DriverFactory, BasePage, Data Readers, Log4j2, Retry & Listeners
├── web-tests/           # UI Automation Suites (SauceDemo & The Internet)
├── api-tests/           # REST API Integration Suites (*IT for JSONPlaceholder)
└── pom.xml              # Parent POM with Dependency Management, Plugins & Maven Profiles
```

### Core Framework Capabilities (`framework-core`)
* **Thread-Safe Driver Management:** `ThreadLocal<WebDriver>` supporting Chrome and Firefox (headless & headed modes) for parallel execution.
* **Resilient Page Interactions:** `BasePage` wrappers with explicit and fluent waits—zero `Thread.sleep()`.
* **Data-Driven Engine:** Unified `@DataProvider` backed by `ConfigReader` (with CLI system property overrides), RFC-compliant `CsvReader`, and `JsonReader`.
* **Observability & Self-Healing:** Thread-aware Log4j2 logging, automatic failure screenshots, `IRetryAnalyzer` via `IAnnotationTransformer`, thread-safe `defects.csv` tracking, and custom `summary.html` reporting.

---

## 🎯 Automated Systems Under Test

1. **SauceDemo E-Commerce (`web-tests`)** — 14 UI test cases covering authentication, data-driven login validation, product integrity, sorting (`BigDecimal`), cart & checkout calculations, end-to-end order flow, protected routes, and exploratory defect hunting.
2. **The Internet (`web-tests`)** — 11 UI test cases covering form auth, checkboxes, dropdowns, dynamic controls/loading, windows/tabs, nested & TinyMCE iframes, JS alerts, sortable tables, file upload/download, and mouse/keyboard actions.
3. **JSONPlaceholder REST API (`api-tests`)** — 6 integration test cases (`*IT`) covering `GET`, `POST`, `PUT`, `DELETE`, query filtering, response time SLAs, and 404 handling.

---

## 🚀 Execution & Maven Profiles

```bash
# Run Smoke Suite on Chrome
mvn clean test -Psmoke -Dbrowser=chrome

# Run Full Regression Suite on Firefox
mvn clean test -Pregression -Dbrowser=firefox

# Run REST API Integration Tests (Failsafe)
mvn clean verify -Papi

# Run Headless Mode
mvn clean test -Psmoke -Dbrowser=chrome -Dheadless=true
```

---

## 📚 Training & Practice Repository

Core Java, OOP, Selenium WebDriver, TestNG, and REST Assured practice exercises developed prior to and alongside this framework are maintained in **[Veeva_System_Training](https://github.com/ChandanLabs/Veeva_System_Training)**.
