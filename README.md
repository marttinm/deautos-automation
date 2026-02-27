# DeAutos.Automation

QA automation framework for the **DeAutos** platform (automotive classifieds portal). Built in C# with Selenium WebDriver and MSTest, following the **Page Object Model (POM)** pattern.

---

## Table of Contents

- [Architecture](#architecture)
- [Projects](#projects)
- [Requirements](#requirements)
- [Configuration](#configuration)
- [Running Tests](#running-tests)
- [Test Categories](#test-categories)
- [Coverage Areas](#coverage-areas)
- [Runner CLI](#runner-cli)
- [Folder Structure](#folder-structure)

---

## Architecture

The project follows the **Page Object Model** pattern: page classes encapsulate UI selectors and actions, and tests consume those abstractions without any knowledge of the DOM implementation details.

Execution can be performed **locally** (browser instance on the same machine) or **remotely** via **Selenium Grid**.

```
Tests (Integration) → Pages (POM) → Framework (Driver/Resolver) → Browser
```

---

## Projects

| Project | Description |
|---|---|
| `DeAutos.Automation.Base` | Base classes for integration and unit tests |
| `DeAutos.Automation.Framework` | Framework core: drivers, custom conditions, DTOs, extensions, and configuration resolvers |
| `DeAutos.Automation.Integration` | Integration/E2E test suite organized by module |
| `DeAutos.Automation.Integration.Pages` | Page Objects representing each page/section of the application |
| `DeAutos.Automation.Model` | Data models (Entity Framework) for database access |
| `DeAutos.Automation.Unit` | Unit tests |
| `DeAutos.Automation.Runner` | CLI tool for JavaScript error detection on pages |

---

## Requirements

- **Visual Studio** 2012 or later (the solution uses VS 2012+ format)
- **.NET Framework** 4.x
- **Selenium WebDriver** (included via NuGet)
- **MSTest** (Microsoft.VisualStudio.QualityTools.UnitTestFramework)
- One of the following browsers installed:
  - Mozilla Firefox (recommended for remote execution)
  - Google Chrome
  - Internet Explorer
- **Selenium Grid** configured if using `Remote` mode (see configuration)

---

## Configuration

Configuration files are located in the `Configuration/` folder and organized by environment:

```
Configuration/
├── env.database.config        # Database connection strings
├── env.environment.config     # Environment parameters (browser, mode, timeouts)
├── env.formdata.config        # Form data and test credentials
├── env.urlapi.config          # API URLs
├── env.urlpresentation.config # Application view URLs
├── dev/                       # Development environment overrides
├── qa/                        # QA environment overrides
└── prod/                      # Production environment overrides
```

### Key parameters (`env.environment.config`)

| Key | Description | Example |
|---|---|---|
| `RemoteAddress` | Selenium Grid Hub URL | `http://host:4444/wd/hub` |
| `DefaultBrowser` | Default browser | `Firefox`, `Chrome`, `IE` |
| `ExecutionMode` | Execution mode | `Local`, `Remote` |
| `Timeout.ImplicitWait.Seconds` | Selenium implicit wait timeout (seconds) | `30` |
| `maxInputTries` | Maximum input retries | `10` |

To switch environments, point to the corresponding configuration files or replace the root files with those from the desired environment folder (`dev/`, `qa/`, `prod/`).

---

## Running Tests

### From Visual Studio

1. Open `DeAutos.Automation.sln`.
2. Build the solution (`Build > Build Solution`).
3. Open the **Test Explorer** (`Test > Windows > Test Explorer`).
4. Run all tests or filter by category.

### From the command line (MSTest)

```bash
mstest /testcontainer:DeAutos.Automation.Integration\bin\Debug\DeAutos.Automation.Integration.dll /category:"CriticalDev"
```

### Filtering by category

```bash
# Critical smoke tests only
mstest /testcontainer:...\DeAutos.Automation.Integration.dll /category:"CriticalDev"

# By module
mstest /testcontainer:...\DeAutos.Automation.Integration.dll /category:"Backoffice"
```

---

## Test Categories

| Category | Description |
|---|---|
| `CriticalDev` | Critical smoke tests for environment validation |
| `Auth` / `Login` | User authentication and registration |
| `Backoffice` | Admin panel features |
| `Publish` | Listing publication (end user and agency) |
| `Listing` | Filters and contact from listing pages |
| `MyAccount` | User account management |
| `Search` | Header and page search functionality |
| `Contact` | Contact forms |
| `Others` | Miscellaneous tests |

---

## Coverage Areas

| Module | Tests Included |
|---|---|
| **Auth** | Secondary login, social login (Google/Facebook), registration |
| **Header** | Logo, header login, global search |
| **Home** | Home search, Solr index import |
| **Listing** | Filters (brand, zone), contact |
| **VIP** | Vehicle detail sheet |
| **Catalogue** | Catalogue search, catalogue sheet |
| **Publish** | End-user publication, agency publication (new/used) |
| **MyAccount** | Personal data, contact data, company |
| **Store** | Dealerships and stands |
| **Campaign** | Promotional campaigns |
| **Landing** | Landing pages |
| **Promotions** | Promotions module |
| **BackOffice - User** | Login as, agency user management |
| **BackOffice - Listing** | Default auto-publication, strategic auto-publication, sponsors |
| **BackOffice - BlackList** | Email blacklist management |
| **ErrorsJS** | JavaScript error detection on pages |

---

## Runner CLI

The `DeAutos.Automation.Runner` project provides a command-line utility for detecting JavaScript errors on any URL. It uses **JSErrorCollector** with Firefox.

### Usage

```bash
DeAutos.Automation.Runner.exe --javascript=<url>
```

### Example

```bash
DeAutos.Automation.Runner.exe --javascript=http://www.deautos.com
```

Returns `exit code 0` if no JS errors are found, or `exit code 1` listing all errors encountered.

---

## Folder Structure

```
DeAutos.Automation.sln
├── Configuration/                          # Environment configuration files
├── BrowserExtensions/
│   └── Firefox/JSErrorCollector.NET/       # Firefox plugin for JS error capture
├── DeAutos.Automation.Base/
│   ├── BaseTest.cs
│   ├── Integration/BaseIntegrationTest.cs  # Driver setup/teardown
│   └── Unit/BaseUnitTest.cs
├── DeAutos.Automation.Framework/
│   ├── Drivers/Browser.cs                  # Supported browsers enum
│   ├── Conditions/                         # Custom expected conditions
│   ├── DTO/                                # Data Transfer Objects
│   ├── Extensions/                         # Selenium extension methods
│   └── Resolver/                           # Url.cs, Env.cs, FormData.cs
├── DeAutos.Automation.Integration/         # E2E tests organized by module
│   ├── Auth/
│   ├── BackOffice/
│   ├── Catalogue/
│   ├── Header/
│   ├── Home/
│   ├── Listing/
│   ├── MyAccount/
│   ├── Publish/
│   ├── Store/
│   └── VIP/
├── DeAutos.Automation.Integration.Pages/   # Page Objects by module
├── DeAutos.Automation.Model/               # Entity Framework models
├── DeAutos.Automation.Unit/                # Unit tests
└── DeAutos.Automation.Runner/              # JS error detection CLI
```
