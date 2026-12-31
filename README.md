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

## What I have practised so far

### Normal API testing
- Status code and schema checks on GET user (id is a number, email format is valid)

### Authentication
- Logged in and saved the token to a collection variable
- Called the protected endpoint (/auth/me) with the Bearer token
- Negative test: wrong token returns 401

### Data-driven testing
- One login request driven by a data file with 4 cases (valid, wrong password, unknown user, empty password)
- Expected status also comes from the data file
- Run through the Postman Runner

### Environments
- baseUrl and credentials kept in environment variables, not inside requests
- Variable priority: data file > environment > collection > global

### Request chaining / CRUD flow
- Create product, save the returned ID, then Read, Update price and Delete using that ID
- DummyJSON is a fake API and does not persist created products, so ID-based steps fail there. The flow is correct; that is a limitation of the demo API.

### Status codes learnt
- 200 OK, 201 Created, 400 Bad Request, 401 Unauthorized, 404 Not Found
- 2xx = success, 4xx = client error, 5xx = server error

### Pre-request scripts
- Generated a unique email with Date.now() so create-user tests can run again and again without 409 Conflict
- Used Postman dynamic variables ({{$randomFirstName}}, {{$randomEmail}}) for ready-made random data
- Scripts are for computed data (dates, totals, conditions); dynamic variables are for simple random values
- Built an HMAC-SHA256 signature in a pre-request script using Web Crypto (crypto.subtle), sent as X-Signature header with a timestamp to prevent replay attacks
- CryptoJS is deprecated in Postman; Web Crypto is the current way

### Schema validation (AJV)
- Validated the full response structure with one JSON schema instead of checking fields one by one
- Schema covers required fields, types, minimum values, email format and nested objects (address, company)
- Broke the schema on purpose (id as string) to see the error message — AJV reports exactly which field failed and why
- This is the base of contract testing: if the backend changes the response shape, the test fails
- Next: enum and additionalProperties on the product schema
- Product schema with enum validation for availabilityStatus
- additionalProperties: false catches extra fields (strict schema); commented it for flexible regression checks