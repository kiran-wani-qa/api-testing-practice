# API Testing Practice — Real-Life Questions, Answers & Working Endpoints

By Kiran Wani · Senior Automation QA Engineer, 7+ years

Healthcare · Travel · Insurance · E-commerce · [LinkedIn](https://www.linkedin.com/in/kiran-wani-8690ab172)

A hands-on API testing practice set:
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

- `postman/API-Practice.postman_collection.json` — Postman collection I built by hand:
  schema checks on GET user, login with token saved to a collection variable,
  protected endpoint with Bearer token, and wrong-token negative test (401).
- - `data/login-cases.json` — data file I wrote for data-driven login tests (4 cases: valid, wrong password, unknown user, empty password), run via Postman Runner with expected-status assertions.