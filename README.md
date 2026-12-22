# API Testing Practice — Real-Life Questions, Answers & Working Endpoints

By Kiran Wani · Senior Automation QA Engineer, 7+ years

Healthcare · Travel · Insurance · E-commerce · [LinkedIn](https://www.linkedin.com/in/kiran-wani-8690ab172)

A hands-on API testing practice set built for a 7+ years automation QA profile:
normal API testing, authentication testing and data-driven testing — each topic
with real-life interview-style questions, model answers, and **working public
endpoints** you can hit right now in Postman or Playwright.

## Working endpoints (verified live)

| Service | Base URL | What it is good for |
| --- | --- | --- |
| JSONPlaceholder | `https://jsonplaceholder.typicode.com` | CRUD basics: `/users`, `/posts`, `/comments` |
| ReqRes | `https://reqres.in/api` | Login/register auth flows, pagination: `/users?page=2`, `/login`, `/register` |
| DummyJSON | `https://dummyjson.com` | Auth with JWT: `POST /auth/login`, `GET /auth/me`, products/cart |
| httpbin | `https://httpbin.org` | Headers, status codes, echo: `/get`, `/status/404`, `/headers`, `/bearer` |

Demo credentials (public, safe to commit):
- ReqRes login: `eve.holt@reqres.in` / `cityslicka`
- DummyJSON login: `emilys` / `emilyspass`

## What's inside

- `exercises/01-normal-api-testing.md` — status codes, schema, CRUD, pagination, error handling
- `exercises/02-authentication-testing.md` — token flows, expiry, negative auth, role checks
- `exercises/03-data-driven-testing.md` — CSV/JSON-driven cases, boundary data, negative data sets
- `solutions/` — model answers with Postman scripts and Playwright API snippets
- `data/users.csv`, `data/login-cases.json` — ready-to-use data files for data-driven runs

## How to practise

1. Read the question, answer it aloud like an interview (2 minutes max).
2. Hit the endpoint in Postman and verify your answer against the real response.
3. Compare with the model answer in `solutions/`.
4. Automate one scenario per day in Playwright's `request` context.
