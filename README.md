# Booking API Tests

My API tests for [Restful-booker](https://restful-booker.herokuapp.com), a public demo API for hotel bookings, written in C# with NUnit and plain `HttpClient`.
They check login and create / read / update / delete of bookings, and the bugs I found are written up in [docs/defects.md](docs/defects.md).

## What is inside

| Path | What it does |
|------|--------------|
| `src/BookingTests/BookingApiClient.cs` | Small HTTP client for the API - adds `Accept: application/json` and sends the token as a cookie. |
| `src/BookingTests/BookingBuilder.cs` | Builds a valid test booking, single fields can be changed. |
| `src/BookingTests/Models/Booking.cs` | Request and response models. Dates are strings, so broken dates can be sent too. |
| `src/BookingTests/Tests/ApiTestBase.cs` | Base class - creates the client, gets a token, deletes created bookings after each test. |
| `src/BookingTests/Tests/AuthTests.cs` | Login with valid and invalid credentials. |
| `src/BookingTests/Tests/CreateBookingTests.cs` | Creating bookings - price, dates and names by equivalence classes and boundary values. |
| `src/BookingTests/Tests/GetBookingTests.cs` | Get by id and the list with `firstname` / `checkin` filters. |
| `src/BookingTests/Tests/UpdateDeleteTests.cs` | `PUT`, `PATCH` and `DELETE` with a valid token, no token and a wrong token. |
| `scripts/run-tests.ps1` | Runs the tests, reads the TRX report and prints a short summary. |
| `docs/defects.md` | Bugs found in the API - steps, expected, actual. |

### CI

| Path | What it does |
|------|--------------|
| `.gitlab-ci.yml` | `test-linux` runs on every push in the `dotnet/sdk:10.0` image. `test-windows` runs on the shared Windows runner, only when started by hand. TRX is kept as an artifact. |
| `azure-pipelines.yml` | Runs the same script on Ubuntu and Windows and publishes the TRX to the Tests tab. |

## Requirements

- .NET 10 SDK.
- PowerShell 7, only for `scripts/run-tests.ps1`.
- No API keys. The address and login can be changed with environment variables, the defaults are the public demo values from the Restful-booker docs:
  - `BOOKING_BASE_URL` - default `https://restful-booker.herokuapp.com`
  - `BOOKING_USER` - default `admin`
  - `BOOKING_PASSWORD` - default `password123`

## How to run

```bash
dotnet test                                      # all tests, known bugs included
dotnet test --filter "TestCategory!=KnownBug"    # only tests that should pass
pwsh ./scripts/run-tests.ps1                     # same as CI - skips known bugs, prints a summary
pwsh ./scripts/run-tests.ps1 -Filter ""          # script with all tests
```

Tests that fail because of a bug in the API are marked `[Category("KnownBug")]` with the defect number (DEF-001 to DEF-007). The script and CI leave them out, so a red pipeline means something new broke.
The script returns exit code 1 if anything fails or if no tests ran at all (usually a typo in the filter).
Every test creates the bookings it needs and deletes them at the end, so nothing depends on data someone else put on the shared server.

## Results

`pwsh ./scripts/run-tests.ps1` (known bugs left out) on 2026-11-28:

| Run | Total | Passed | Failed | Skipped |
|-----|------:|-------:|-------:|--------:|
| Local, macOS | 30 | 30 | 0 | 0 |
| GitLab CI, Linux | 30 | 30 | 0 | 0 |
| GitLab CI, Windows | 30 | 30 | 0 | 0 |

- 41 test cases in 25 test methods, 11 of them marked `KnownBug`.
- 7 defects found:

| Defect | Request | Expected | Actual |
|--------|---------|---------:|-------:|
| DEF-001 | `POST /booking` with negative price | 400 | 200 |
| DEF-002 | `POST /booking` with checkout on or before checkin | 400 | 200 |
| DEF-003 | `POST /booking` with invalid date | 400 | 200 |
| DEF-004 | `POST /booking` with empty first or last name | 400 | 200 |
| DEF-005 | `POST /booking` without `lastname` | 400 | 500 |
| DEF-006 | `GET /booking?checkin=` skips bookings on that exact date | found | not found |
| DEF-007 | `DELETE` of a booking that doesn't exist | 404 | 405 |
