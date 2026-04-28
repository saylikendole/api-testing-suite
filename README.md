# 🔌 API Testing Suite — Newman + Postman

A production-grade API test automation suite built with **Newman** and **Postman**, testing the [JSONPlaceholder](https://jsonplaceholder.typicode.com) REST API across Posts, Users, and Comments endpoints.

![CI](https://github.com/saylikendole/api-testing-suite/actions/workflows/api-tests.yml/badge.svg)
![Newman](https://img.shields.io/badge/Newman-6.1-green)
![Tests](https://img.shields.io/badge/Tests-25%2B-blue)

---

## 📋 What's Tested

### Posts (`/posts`)
| Method | Endpoint | Test Cases |
|---|---|---|
| GET | `/posts` | 200 status, 100 items, schema validation, response time |
| GET | `/posts/1` | 200 status, correct id, field types |
| GET | `/posts/99999` | 404 not found |
| GET | `/posts?userId=1` | Filter by userId, all posts match |
| POST | `/posts` | 201 created, response body, id assigned |
| PUT | `/posts/1` | 200 status, title updated, id unchanged |
| PATCH | `/posts/1` | 200 status, partial update works |
| DELETE | `/posts/1` | 200 status, empty response |

### Users (`/users`)
| Method | Endpoint | Test Cases |
|---|---|---|
| GET | `/users` | 200 status, 10 users, schema, email format validation |
| GET | `/users/1` | Schema, nested address & geo fields |
| GET | `/users/99999` | 404 not found |
| GET | `/users/1/posts` | All posts belong to userId 1 |

### Comments (`/comments`)
| Method | Endpoint | Test Cases |
|---|---|---|
| GET | `/comments` | 200 status, 500 items, schema validation |
| GET | `/posts/1/comments` | All comments belong to postId 1, email validation |
| GET | `/comments?postId=2` | Filter by postId works correctly |

---

## 🚀 Getting Started

### Prerequisites
- Node.js 18+
- npm

### Installation
```bash
git clone https://github.com/saylikendole/api-testing-suite.git
cd api-testing-suite
npm install
```

### Run Tests
```bash
# Run all tests with HTML report
npm test

# Run only Posts tests
npm run test:posts

# Run only Users tests
npm run test:users

# Run only Comments tests
npm run test:comments

# Run with JSON output
npm run test:json
```

### View Report
After running `npm test`, open `reports/report.html` in your browser.

---

## 📁 Project Structure

```
api-testing-suite/
├── collections/
│   └── JSONPlaceholder.postman_collection.json   # All test cases
├── environments/
│   └── dev.postman_environment.json              # Environment variables
├── reports/                                      # Generated after test run
├── .github/
│   └── workflows/
│       └── api-tests.yml                         # CI/CD pipeline
└── package.json
```

---

## ✅ Test Coverage

- **Positive tests** — happy path, valid data, correct status codes
- **Negative tests** — 404 for non-existent resources
- **Schema validation** — field types and structure
- **Response time** — all responses under 2000ms
- **Data integrity** — filtered results match query params
- **Format validation** — email regex on users and comments

## ⚙️ CI/CD

Tests run automatically on push, pull request, and daily at 7am UTC via GitHub Actions. Reports are uploaded as artifacts.

---

> Built against [JSONPlaceholder](https://jsonplaceholder.typicode.com) — a free, reliable REST API for testing.
