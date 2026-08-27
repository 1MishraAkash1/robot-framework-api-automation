# Robot Framework API Automation

> Production-style API automation framework demonstrating reusable
> Robot Framework architecture, REST validation, negative testing,
> JSON assertions and CI/CD quality gates.

## 🎯 Objective

The goal of this project is to demonstrate how a maintainable API
automation framework can replace repetitive manual API regression.

The framework focuses on:

- Reusable keywords
- API request abstraction
- JSON validation
- Positive and negative scenarios
- Test data management
- Clear reporting
- CI/CD execution

---

## 🏗️ Architecture

```text
Test Case
    ↓
Reusable Keyword
    ↓
API Request
    ↓
Response
    ↓
Validation
    ↓
Assertion
    ↓
Report
    ↓
CI Quality Gate

🛠️ Technology
Robot Framework
Python
RequestsLibrary
JSON validation
GitHub Actions
📁 Project Structure
tests/
resources/
data/
results/
.github/workflows/
🧪 Test Coverage
Area	Covered
GET APIs	✅
POST APIs	✅
PUT APIs	✅
DELETE APIs	✅
Positive scenarios	✅
Negative scenarios	✅
JSON validation	✅
Authentication	🔄
CI execution	🔄
▶️ Running Locally
pip install -r requirements.txt
robot tests/
🔄 CI/CD

GitHub Actions executes the automation suite on every push and pull
request.

Pipeline:

Checkout
   ↓
Install dependencies
   ↓
Run Robot Framework
   ↓
Generate report
   ↓
Quality Gate
📊 Example Result
Tests:      25
Passed:     24
Failed:      1

Quality Gate: FAILED
🧠 Engineering Decisions

The framework separates:

Test cases
Reusable keywords
Test data
Configuration
Validation logic

This keeps the test layer readable while allowing common behaviour
to be reused across multiple scenarios.

🔐 Security

No credentials, tokens or proprietary company data are stored in
this repository.

Environment-specific secrets should be provided through environment
variables or GitHub Actions secrets.

👨‍💻 Author

Akash Mishra

Senior Automation Test Engineer
