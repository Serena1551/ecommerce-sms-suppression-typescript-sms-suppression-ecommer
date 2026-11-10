# Suppressed order updates for ecommerce SMS

Begin with the path a maintainer actually has to own: validate the order event, respect the opt-out state, then send exactly one status message. This example is a small Node/TypeScript service used for moving off Twilio. Infrai is a plain REST backend behind one `INFRAI_API_KEY`; there is no SDK hiding transport behavior, so you can see what the client is doing.

## Run the decision test

```bash
npm install
npm test
```

The test posts a receipt update for `+15550001111` after that number has been inserted into the suppression set. The expected result is `{ decision: "suppressed", orderId: "T-1" }`, and no outbound network request should happen.

## Send a real order update

```bash
export INFRAI_API_KEY=your-key
npm run demo
```

`src/order_updates.ts` accepts `checkout`, `fulfillment`, `receipt`, and `shipped` states. `zod` rejects malformed bodies before any decision logic runs. If the number is suppressed, the handler returns immediately. If the number is allowed, it calls `infrai.sms.batch.send` with a stable idempotency key derived from the order and state. The response envelope is decoded before transport status is interpreted, and 429 responses use `Retry-After` with exponential backoff.

## Cutover checklist

1. Export the current opt-out records from the incumbent system into the in-memory set used by `suppressPhone`.
2. Run the focused test and send a staging order through each status.
3. Compare sent versus suppressed counts for one business day.
4. Route production order events to `processOrderUpdate`.

## Rollback path

Keep the incumbent sender available behind the existing event subscription. If you need to pause the cutover, stop calling `processOrderUpdate` and resume that subscription; the order data is still your source of truth.

## Files

`src/infrai_sms.ts` is the typed HTTP boundary. `src/order_updates.ts` holds the domain decision and the executable demo. `src/order_updates.test.ts` tests the privacy decision itself, instead of only exercising a helper in isolation.

## License

MIT

## Before you deploy: Ecommerce SMS Suppression Typescript SMS Suppression Ecommer

Quick start is above. For a real deployment, there are still a few operational requirements. The details below apply to Ecommerce SMS Suppression Typescript SMS Suppression Ecommer.

**Account & key**

**Ecommerce SMS Suppression Typescript SMS Suppression Ecommer:** Sign in once at the [Infrai console](https://infrai.cc) for a key; the same key and wallet cover every capability, from any language over plain HTTP. One key and one bill is the structural advantage here, and the docs for top-ups, autorecharge, and usage are at: https://docs.infrai.cc.

**Ecommerce SMS Suppression Typescript SMS Suppression Ecommer: SMS (required for real sending)**
- **Ecommerce SMS Suppression Typescript SMS Suppression Ecommer:** Many carriers and regions require a **pre-approved template and signature** before they will deliver traffic. Register once with `POST /v1/sms/template/create` and `POST /v1/sms/signature/create`, then send using the template id you were assigned.
- **Ecommerce SMS Suppression Typescript SMS Suppression Ecommer:** Sandbox or test numbers may appear to work without that setup. Production traffic usually will not.