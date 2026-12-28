# Restful-Booker API Test Automation

[![API Tests](https://github.com/Khay-muel/restful-booker-api-testing/actions/workflows/api-tests.yml/badge.svg)](https://github.com/Khay-muel/restful-booker-api-testing/actions/workflows/api-tests.yml)

Automated REST API tests for the [Restful-Booker](https://restful-booker.herokuapp.com/) practice API, built with **Postman** and **Newman** and run automatically with **GitHub Actions**.

The suite covers the full booking lifecycle (create, read, update, delete), authentication, and negative scenarios.

## Technologies Used

- **API testing:** Postman (collection, environment variables, test scripts)
- **Command-line runner:** Newman, with the htmlextra reporter
- **Language:** JavaScript (Postman test scripts)
- **CI/CD:** GitHub Actions
- **Runtime:** Node.js
- **Version control:** Git and GitHub

## Test Coverage

The collection contains 10 requests and 23 assertions.

| Area | Request | What is verified |
|------|---------|------------------|
| Read | Get all booking IDs | Status 200, JSON content type, non-empty list with `bookingid` |
| Negative | Get non-existent booking | Status 404 |
| Auth | Create auth token | Status 200, token returned and stored for later requests |
| Negative | Create auth token with wrong password | No token issued, "Bad credentials" reason |
| Create | Create booking | Status 200, numeric booking ID, stored data matches the request |
| Read | Get booking by ID | Every field matches what was created |
| Negative | Update booking without token | Status 403 |
| Update | Update booking | Stored data matches the updated request |
| Delete | Delete booking | Status 201 |
| Negative | Get deleted booking | Status 404 |

### Design notes

- **Self-contained runs:** the collection creates its own token and booking at the start of every run and stores their IDs in environment variables. It never depends on old data, because the shared practice server clears bookings regularly.
- **Request order matters:** later requests use values saved by earlier ones, so the collection runs in a fixed order.
- **Negative testing:** invalid credentials, a missing token and a missing resource are all checked.

### Observed API behavior

Some responses are unusual and are asserted as the API actually behaves:

- A successful **delete returns 201** instead of the more common 204.
- **Wrong credentials return 200** with a `reason` message instead of 401.
- **Response time is not asserted here.** Latency on the shared public server varied from tens of milliseconds to several seconds between runs, so a fixed limit made the suite fail without any real defect. Speed is measured separately with proper load testing.

## Project Structure

```text
restful-booker-api-testing/
├── .github/
│   └── workflows/
│       └── api-tests.yml
├── postman/
│   ├── restful-booker.postman_collection.json
│   └── restful-booker.postman_environment.json
├── .gitignore
├── package.json
├── package-lock.json
└── README.md
```

## Getting Started

### Prerequisites

- Node.js
- Git

### Run the tests

```bash
git clone https://github.com/Khay-muel/restful-booker-api-testing.git
cd restful-booker-api-testing
npm install
npm test
```

The command runs the collection with Newman and writes an HTML report to `reports/report.html`.

## Continuous Integration

A GitHub Actions workflow runs the collection on every push to `main` and on every pull request. It installs dependencies with `npm ci`, runs Newman, and uploads the HTML report as a downloadable artifact named `newman-report`, even when the tests fail.

## Author

**Kemuel Chime**

QA Automation | API Testing | Software Testing | JavaScript

Also see my UI automation project: [ecommerce-qa-automation](https://github.com/Khay-muel/ecommerce-qa-automation)