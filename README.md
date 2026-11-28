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

## 1. Is DELETE still idempotent?
Idempotent means that sending the same request many times leaves the server in the same state as sending it once. After the first DELETE /events/2 the event is gone, and the second call does not change anything: the event is still gone. The status code is different (204 then 404), but idempotency is about the state of the server, not the response, so DELETE is still idempotent.

## 2. Who blocks the response without CORS?
The browser blocks it, not the server: the API still receives the request and sends a response, but the browser refuses to give it to the Vue code because port 5173 and port 3000 are different origins. This is the same-origin policy, which protects users from one website reading data from another site with their cookies. curl is not a browser and does not apply this policy, so it simply prints the response.

## 3. Who creates EventsService?
Nest's dependency injection container creates it when the application starts (during bootstrap), before any request arrives. Because EventsService is marked @Injectable() and listed as a provider in its module, Nest makes one single instance (a singleton) and passes it into the constructor of every class that asks for it. So EventsController and BookingsService receive the same object, which is why they see the same list of events.

## 4. Who refuses "booked": 50?
The ValidationPipe option `forbidNonWhitelisted: true` in src/setup.ts refuses it: booked has no decorator in CreateEventDto, so the request gets 400 with "property booked should not exist". Without that option, `whitelist: true` would silently remove booked and the event would still be created. Either way booked stays 0, because EventsService.create() sets `booked: 0` itself and never copies it from the client.

## 5. Why is the seat rule in BookingsService?
The Vue form can be skipped: anyone can send a request with curl or Postman, so the server must check the rule itself. The controller only maps HTTP to service calls, while the service holds the data and the rules, so every route or test that books seats goes through the same check. Because the check, the increase of booked and the saving of the booking happen together in one service method, the data cannot be left half updated.