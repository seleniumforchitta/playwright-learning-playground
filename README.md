# Playwright Automation Project

## Overview
This repository contains a comprehensive suite of automated tests using Playwright, designed to ensure the functionality and reliability of web applications. The tests are organized using the Cucumber framework, allowing for behavior-driven development (BDD) practices.

## Table of Contents
- [Features](#features)
- [Installation](#installation)
- [Configuration](#configuration)
- [Running Tests](#running-tests)
- [Directory Structure](#directory-structure)
- [Contributing](#contributing)
- [License](#license)

## Features
- **Cross-browser testing**: Supports multiple browsers including Chromium, Firefox, and WebKit.
- **BDD support**: Utilizes Cucumber for writing tests in a human-readable format.
- **Parallel execution**: Tests can be run in parallel to speed up the testing process.
- **Detailed reporting**: Generates detailed reports for test results and coverage.

## Installation
1. **Clone the repository**:
   ```bash
   git clone https://github.com/yourusername/PlayWrightAutomation-Dec2026.git
   cd PlayWrightAutomation-Dec2026
   ```
2. **Install dependencies**:
   ```bash
   npm install
   ```

## Configuration
- Configuration files are located in the root directory:
  - `playwright.config.js`: Main configuration for Playwright.
  - `cucumber.js`: Configuration for Cucumber.

## Running Tests
- To run all tests, use the following command:
  ```bash
  npm test
  ```
- To run a specific feature file:
  ```bash
  npx cucumber-js features/YourFeature.feature
  ```

## Directory Structure
```
/Users/chittaranjanswain/Developer/PlayWrightAutomation-Dec2026
├── allure-report/          # Allure report files
├── features/               # Cucumber feature files
├── pageobjects/            # Page object models
├── tests/                  # Test specifications
├── utils/                  # Utility functions
├── package.json            # Project metadata and dependencies
└── playwright.config.js     # Playwright configuration
```  

## Contributing
Contributions are welcome! Please follow these steps:
1. Fork the repository.
2. Create a new branch (`git checkout -b feature/YourFeature`).
3. Make your changes and commit them (`git commit -m 'Add some feature'`).
4. Push to the branch (`git push origin feature/YourFeature`).
5. Open a pull request.

## License
This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

---

For more information, please refer to the documentation of Playwright and Cucumber.