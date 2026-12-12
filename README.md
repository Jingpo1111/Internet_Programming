# NAME: PHAI JINPO
# ID: e20230182
# Date: 12/12/2026

# Week 7 practice: a database with Prisma and PostgreSQL

The week 6 API, moving its data from memory into PostgreSQL.

Requires Node 24 LTS (npm 11) and PostgreSQL (Docker is the easy way).

```bash
cp .env.example .env         # then edit DATABASE_URL if needed
docker compose up -d         # PostgreSQL on localhost:5432 (skip if you run it yourself)
npm install
```

# Test Database 
```bash
docker exec -it <container_name> psql -U postgres -d campus_events
```

Without Docker, create the two databases yourself:
`docker exec -it campus-events-api-week07-db-1 psql -U postgres -d campus_events`

- **A** `prisma/schema.prisma`: add the Booking model, then
  `npx prisma migrate dev --name init` and `npx prisma db seed`
- **B** `src/events/events.service.ts`: create, update, delete with Prisma
- **C** `src/bookings/bookings.service.ts`: bookings in a transaction, safe when two students book the last seat

```bash
npm run start:dev            # http://localhost:3000
npm run test:e2e             # 17 HTTP tests against the campus_events_test database
npx prisma studio            # browse the data in the browser
```

You are done when `npm run test:e2e` passes and `npm run build` shows no errors.

## Answers

**1. Why does Booking have `eventId` but Event has no `bookingIds`?**
In a 1-N relation the foreign key always goes on the "many" side, so each booking row stores the one event it belongs to. A column can hold only one value, so Event cannot store a list of booking ids without breaking the table design. `bookings Booking[]` in the Prisma schema is not a column. Prisma finds an event's bookings with `WHERE eventId = ?`.

**2. Why keep `booked` if we could compute it with COUNT/SUM?**
Reading one number is fast and easy, and the conditional update can check `booked` and change it in a single row. Summing all the bookings on every request costs more. Because `booked` is a copy, the code must change it in the same transaction as the bookings: `increment` it when a booking is created and `decrement` it when a booking is deleted. That way the two can never disagree.

**3. `prisma migrate dev` vs `prisma generate`?**
`prisma migrate dev` compares `schema.prisma` with the database, writes a SQL migration file and runs it, so it changes the database. It also runs `generate` at the end. `prisma generate` only rebuilds the TypeScript client in `src/generated/prisma` from the schema and never touches the database.

**4. 1 query vs 21 queries for 20 events with their bookings?**
This is the N+1 query problem: one query loads the 20 events, then the code runs one more query for each event's bookings (1 + 20 = 21). `include` makes Prisma load the related bookings together with the events:
```ts
prisma.event.findMany({ include: { bookings: true } });
```
Prisma fetches all the bookings in one batched query instead of one query per event.

**5. Two students book the last seat at the same moment**
Read-check-update: (1) A reads `booked = 49` (capacity 50). (2) B also reads `booked = 49`. (3) Both check 49 + 1 ≤ 50 in JavaScript and both pass. (4) Both update, and two seats are sold for one free seat. Conditional `updateMany({ where: { id, booked: { lte: capacity - seats } }, data: { booked: { increment: seats } } })` does the check and the update in one SQL statement. The database locks the row, so A's update runs first and sets `booked = 50`. B's update then checks the condition again, matches 0 rows (`count === 0`), and B gets 409 Conflict.
