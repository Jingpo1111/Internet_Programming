# Week 6 practice: a REST API with NestJS

The Campus Events API. Data is kept in memory this week (it resets when the server restarts);
week 7 moves it to PostgreSQL.

Requires Node 24 LTS (npm 11).

```bash
npm install
npm run start:dev    # http://localhost:3000, restarts when you save
npm test             # unit tests (services): 8 tests
npm run test:e2e     # HTTP tests (status codes, validation): 13 tests
```

Read `docs/api-contract.md` first: it is the specification the tests check.

- **A** `src/events/dto/create-event.dto.ts`: validation rules
- **B** `src/events/events.service.ts` and `events.controller.ts`: create, update, delete
- **C** `src/bookings/`: booking rules, including 409 when there are not enough seats

`requests.http` has ready-made requests for the VS Code REST Client extension.
You are done when both test commands pass and `npm run build` shows no errors.

# Week 06 – Answers

## 1. Is DELETE idempotent?
Yes. Idempotent means repeating a request leaves the server in the same state as sending it once; after the first DELETE the event is gone, and the second call changes nothing (404 is only a different response, not a different state).

## 2. Who blocks the response without CORS?
The browser blocks it, because port 5173 and port 3000 are different origins (same-origin policy). The server still sends the response, and curl is not a browser, so it doesn't apply this rule.

## 3. Who creates EventsService?
Nest's dependency injection container creates it once, when the app starts. That single instance (a singleton) is passed into EventsController and BookingsService, so they share the same data.

## 4. Who refuses "booked": 50?
`forbidNonWhitelisted: true` in the ValidationPipe (setup.ts) returns 400 "property booked should not exist". Without it, `whitelist: true` would silently remove booked, and it would still be 0 because create() sets `booked: 0` itself.

## 5. Why is the seat rule in BookingsService?
Anyone can skip the Vue form with curl or Postman, and the controller only maps HTTP to the service. The service holds the data, so checking and updating the seats in one method keeps the data from being left half updated.