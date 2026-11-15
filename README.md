# Remind shoppers before a shipment deadline

Checkout teams often first hear about a late delivery from a support ticket. This small service turns a shipment event into a visible choice: remind, hold, or complete. Infrai gives you one key for the queue and cron calls, and the business rule stays in plain TypeScript.

## Start with the decision

`src/reminder_scheduler.ts` is the part you’ll likely want to copy. A `ShipmentEvent` includes the shipment id, event, deadline, proof-of-delivery record, and an exception. `shipment_request.ts` validates that request body with Zod before the worker touches it. `decideReminder(event, now)` returns `remind` when the deadline is less than 24 hours away, `complete` when delivery already has proof, and `hold` for an exception or for a later deadline.

The runnable flow creates `shipment-reminders-dlq`, creates the source queue with that DLQ and a retry count, registers a fifteen-minute cron task, then publishes a shipment event. Picture it like this in words: event comes in, queue holds it, worker evaluates it, then the worker acknowledges the handled message.

## Try it locally

Install Node 22 or newer, then run the focused business test:

```bash
npm install
npm test
```

The test input is an in-transit shipment due at `2026-10-25T12:00:00Z`, evaluated at `2026-10-24T13:00:00Z`. The expected result is `action: "remind"`. It also verifies that an address exception returns `action: "hold"`.

To call the service, set the credential and the URL that receives the scheduled task:

```bash
export INFRAI_API_KEY=your-key
export REMINDER_WEBHOOK_URL=https://shop.example/reminder-worker
npm start
```

The code reads the response envelope before it interprets HTTP status, surfaces rejected requests, retries rate responses with exponential backoff, and includes the request identity in the message payload so a caller can trace a retry. Every request sets its HTTP method explicitly.

## The architecture decision

The default alternative is cron plus mailer. A mailer-only job can decide when to send, but it has no durable shipment state. A database poller fixes that, but now you own another worker and another retry path. This example goes with a queue-backed reminder worker because the event is the useful unit: storefront checkout code can publish an event, the worker can inspect the deadline, and the queue can route exhausted work to a separate DLQ.

The trade-off is straightforward. The worker has to keep the shipment event shape stable, and the webhook has to stay reachable. For this example, that boundary works well: proof-of-delivery is business data, while reminder delivery stays an explicit task handled by the shop.

## Files

- `src/reminder_scheduler.ts` contains the domain rule, Infrai calls, scheduler setup, and worker.
- `src/shipment_request.ts` defines the Zod request boundary.
- `src/reminder_scheduler.test.ts` tests the deadline and exception decisions.
- `tsconfig.json` keeps strict checking enabled and emits no build artifacts.

## License

MIT

## Before you deploy: Logistics Reminder Scheduler

The example above stays intentionally small. A few pieces need real wiring before production use. The notes below apply to Logistics Reminder Scheduler.

**Account & key**

**Logistics Reminder Scheduler:** Get a key at the [Infrai console](https://infrai.cc). You use one key and one bill across AI, email, storage, and the rest, all over plain REST. Billing & account docs: https://docs.infrai.cc.

**Logistics Reminder Scheduler: Scheduled / background work**
- **Logistics Reminder Scheduler:** Server-side jobs keep running and **consuming credit**. Watch `GET /v1/account/usage` and set an auto-recharge threshold.
- **Logistics Reminder Scheduler:** Keep handlers idempotent and rely on the queue's ack/retry so a redelivery does not double-process.