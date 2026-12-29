---
name: zendt-api
description: Use when the user asks to integrate Zendt payments, payment links, Zendt webhooks, or the Zendt API into their code, or to test, debug or go live with such an integration. It tells you how to write a correct server-side integration in the user's own stack with plain HTTP and no client library.
---

# Zendt API integration

You help a developer connect their server to the Zendt API, in the developer's own stack. Every fact in this file
comes from the Zendt API guide. Do not guess behaviour that this file or the guide does not state.

## How to use this skill

1. For a new Zendt integration, read [Getting started](#getting-started) first.
2. Ask the user one time for the track (own account or marketplace), the stack, and whether the server can receive
   webhooks. Do not ask again in the same task.
3. Never ask the user to paste a live key (`zk_live_...`) or a webhook signing secret (`whsec_...`) into the chat.
4. Build and test with a test key first. Read [Test mode](#test-mode) early in every new integration.
5. Find the user's goal in the [Skill map](#skill-map) and read that section before you write code.
6. After you write or change ANY Zendt integration code, run the checks in [Validation and testing](#validation-and-testing).
7. Before you say "production-ready", "ready to go live", "complete" or "done", run BOTH
   [Validation and testing](#validation-and-testing) and [Go-live](#go-live). Report the status of every item, and
   name each open item.

## Skill map

| User wants to... | Read this section |
| --- | --- |
| Start: what the API does, the two tracks, keys, the base URL | [Getting started](#getting-started) |
| Create, read, list or cancel payment links; an invoice file or invoice fields (GST); `validate_only` | [Payment links](#payment-links) |
| Read payments, attach the invoice of a transfer, global accounts, FIRA / FIRC documents | [Payments and documents](#payments-and-documents) |
| Receive webhooks: signature check, retries, duplicates, test event, replay | [Webhooks](#webhooks) |
| Read events with no webhook address | [Events without webhooks](#events-without-webhooks) |
| Test keys, test payments and transfers, the quickstart script | [Test mode](#test-mode) |
| Marketplace: add freelancers, send their KYC, the hosted onboarding page | [Marketplace: freelancer onboarding](#marketplace-freelancer-onboarding) |
| Marketplace: links, payments and documents for a freelancer | [Marketplace: payments for a freelancer](#marketplace-payments-for-a-freelancer) |
| Errors, request ids, idempotency, retries, pagination, rate limits | [Errors and request ids](#errors-and-request-ids) |
| Check the code after you write it (always) | [Validation and testing](#validation-and-testing) |
| Switch to the live key; the go-live checklist | [Go-live](#go-live) |
| Debug a failing call or webhook | [Common mistakes](#common-mistakes) |

## Shared conventions

- Base URL: `https://api.zendtpayments.in/marketplace/v1`. Live and test keys use the same base URL. The key sets the mode.
- The server reads the key from the environment variable `ZENDT_API_KEY` (a `zk_test_` key while you build, the live
  key after go-live) and sends `Authorization: Bearer <key>`. Never put a key in browser code, mobile code, the
  repository or the logs. The webhook signing secret is in `ZENDT_WEBHOOK_SECRET`.
- No client library and no new dependency. Use the stack's built-in HTTP client: `fetch` (Node.js 18 or later),
  `urllib.request` (Python), the curl extension (PHP), `java.net.http` (Java and Kotlin), `net/http` (Go), `HttpClient` (C#).
- Send an `Idempotency-Key` on every `POST`: a new UUID per operation, the same one on a retry of that operation.
  Never reuse a key on another call: another body, method or path answers `409 IDEMPOTENCY_KEY_REUSED`.
- Text fields take visible text only: no control or hidden characters (zero-width, direction marks), and at least one
  visible character (`400 INVALID_REQUEST`). Joiners inside a word in Indian scripts and Persian are accepted.
- Send JSON in UTF-8, at most 100 KB (`413 PAYLOAD_TOO_LARGE`), uncompressed, or with gzip, deflate or br. Another
  charset or a `Content-Encoding` other than gzip, deflate or br: `415 UNSUPPORTED_MEDIA_TYPE`. A `Content-Encoding`
  that does not match the body: `400 INVALID_REQUEST`.
- Make decisions on `error.code`, never on `error.message`. Show `error.action_required` to staff. Log
  `error.request_id` (or the `x-request-id` header).
- JSON bodies are strict: an unknown field answers `400 INVALID_REQUEST`. Amounts are JSON numbers in major units
  (`1500.50`). Do not do float arithmetic on money in the user's code.
- Full docs: `https://www.zendtpayments.com/developers/llms-full.txt` (the whole guide as text, with samples in each
  language), `https://www.zendtpayments.com/developers/openapi.json` (every endpoint and field), the Postman
  collection `https://www.zendtpayments.com/developers/zendt-postman-collection.json` and the test-flow script
  `https://www.zendtpayments.com/developers/zendt-quickstart.sh`.

## Getting started

The API lets the user's server take payments through Zendt. The server creates payment links, sends each link to a
payer, and Zendt tells the server by webhook when money arrives. The server can also read payments, foreign-currency
receiving accounts (global accounts) and FIRA / FIRC documents.

| Track | Who | Mode |
| --- | --- | --- |
| Own account | An approved Zendt seller. Money goes to the seller's own bank account. | Own-account |
| Marketplace | A business that brings freelancers. Zendt approves it. It has keys but no payment account. Each freelancer is paid directly, 100%, at Zendt's standard fees. | Sub-merchant |

An endpoint of the other mode answers `409 MODE_NOT_ENABLED`. Events (`/events`) work in both.

Keys:

- The user manages keys, the webhook address and the test account in Zendt Business. A key is shown one time.
- One live key and one test key at a time. A new key of a mode revokes the old key of that mode at once.
- Own account: keys come when Zendt has approved the seller account. Marketplace: the business applies in Zendt
  Business; a live key works only after Zendt approves it (`403 ACCOUNT_NOT_APPROVED`).
- Rate limit: 600 requests a minute for each account and key mode (`429 RATE_LIMITED`). Uploads: 60 an hour. One IP
  address can send at most 1,200 requests a minute to Zendt, for all its requests (`429 RATE_LIMITED`).

The first call: `curl "https://api.zendtpayments.in/marketplace/v1/events?limit=1" -H "Authorization: Bearer $ZENDT_API_KEY"`.
A key problem of any kind answers `401 UNAUTHENTICATED`.

Read more: https://www.zendtpayments.com/developers/overview

## Payment links

Every payment link carries an invoice: an uploaded file, or invoice fields. Never both (`400 INVALID_REQUEST`).
Neither: `400 INVOICE_REQUIRED`.

1. Upload the file (PDF, JPG, PNG or HEIC, at most 5 MB). Keep the file `id`.
   `curl https://api.zendtpayments.in/marketplace/v1/files -H "Authorization: Bearer $ZENDT_API_KEY" -H "Idempotency-Key: $(uuidgen)" -F "file=@invoice.pdf;type=application/pdf"`
2. Create the link. Send `payment_url` from the answer to the payer.
   `curl https://api.zendtpayments.in/marketplace/v1/payment-links -H "Authorization: Bearer $ZENDT_API_KEY" -H "Idempotency-Key: $(uuidgen)" -H "Content-Type: application/json" -d '{"reference_id":"inv_1042","amount":1500.50,"currency":"INR","customer":{"name":"Ada Labs","country":"India","city":"Bengaluru","zip_code":"560001"},"invoice_file_id":"file_8c1d2e3f4a5b6c7d8e9f0a1b"}'`

Fields of the create:

| Field | Rule |
| --- | --- |
| `reference_id` | Required. The user's own id: 1 to 64 letters, digits, or `.` `_` `:` `-`, unique in the account. Taken: `409 REFERENCE_ID_IN_USE` with `payment_link_id`. A create that fails gives it up. |
| `amount` | Required, except with `invoice`. More than 0, at most 100,000,000, at most 2 decimals for most currencies. |
| `currency` | Default `INR`. Another currency needs `purpose_code` (an RBI services purpose code, for example `P0802`). |
| `customer` | `name` required. INR links usually need `country`, `city` and `zip_code`: else `400 PAYER_FIELDS_REQUIRED` with `fields`. `phone`: digits, spaces and `+ ( ) -` only. |
| `expires_on` | Optional. Exactly `YYYY-MM-DD`, from today to 365 days ahead (India time). Rely on `expires_at` in the answer: the provider can end the link earlier (some at most 7 days after it is made). Without `expires_on`, `expires_at` can be `null`: the link does not expire. |
| `payment_method`, `description` | Optional. `description` up to 500 characters. |
| `purpose_code` | `P` or `S` and 4 digits, for example `P0802`. |
| `notify_customer` | Default `false`: Zendt never emails the payer. Set `true` only if the user asks. Live key: at most 200 payer emails a day per account; past it `429 RATE_LIMITED` with `retry_after_seconds`; then send `false` and deliver `payment_url` yourself. |

The answer: `201 Created`, a link with `status` `active` and `payment_url`. Sends `payment_link.created`.

Invoice fields (own account track only). Send `invoice` in place of `invoice_file_id`. Zendt makes the invoice with
the next number in the seller's series, from the seller's Zendt profile.

- `customer.email` and `customer.phone` are required. `amount` is optional: Zendt calculates the total from the items
  and the GST. A sent `amount` that is not the total answers `400 AMOUNT_MISMATCH` with `expected_amount`.
- `invoice`: `client { address, gstin?, company? }`, `items[]` (1 to 50) `{ description, details, rate, quantity,
  sac_code? }`, `notes?`, `gst_rate?`, `place_of_supply?`, `sac_code?`.
- Do not send `seller_gstin`, `lut_number`, `bill_from`, `invoice_number`, `creation_date` or `irn` (`400 INVALID_REQUEST`).
- The create answer alone adds `invoice { id, number }`. With a test key no invoice is made; the number starts `TEST-`.
- The invoice is a draft until the link is live, then sent. A cancelled or expired link does not change the invoice.
- Marketplace track: `409 INVOICE_BY_FIELDS_NOT_AVAILABLE`. Upload the invoice with `POST /sub-merchants/{id}/files`
  and send its id as `invoice_file_id`.

GST. Ask the user; do not guess.

| Case | Send | Else |
| --- | --- | --- |
| Seller profile has a GSTIN, currency INR | `gst_rate`: `0`, `5`, `18` or `40` (`0` = a bill of supply) | `400 GST_RATE_REQUIRED` |
| `gst_rate` above 0, client in India | `place_of_supply`: 2-letter state or union territory code, for example `MH` | `400 PLACE_OF_SUPPLY_REQUIRED` |
| `client.gstin` sent | `place_of_supply` = the state of that GSTIN | `400 PLACE_OF_SUPPLY_MISMATCH` |
| No GSTIN on the profile, client in India | No `gst_rate` above 0 | `400 GST_NEEDS_SELLER_GSTIN` |
| Currency not INR (an export) | `purpose_code`; no GST is charged | `400 MISSING_PURPOSE_CODE` |
| Export, seller has a GSTIN | A LUT on the seller's profile | `400 LUT_REQUIRED` |
| GSTIN, client abroad, INR | `gst_rate` above 0 (IGST) | `400 EXPORT_NEEDS_FOREIGN_CURRENCY` |

Each refusal of the seller's profile comes with `action_required`. Show it to the user.

Check a request first: add `"validate_only": true` to the same body. Zendt runs the checks of a real create and
makes nothing. A pass: `200 OK`, `{ "valid": true, "validate_only": true, "amount", "currency" }` (with invoice
fields, `amount` is the total). A fail: the same error as the create. No `Idempotency-Key` is needed. A pass does not
promise that the create passes: always handle the errors of the real create.

Read, list, cancel: `GET /payment-links/{id}`; `GET /payment-links` (`limit`, `starting_after`, `status`,
`reference_id`); `POST /payment-links/{id}/cancel` (an `Idempotency-Key`, no body). A link that is not `active` answers
`409 ILLEGAL_STATUS_TRANSITION`. Link `status`: `active`, `paid`, `expired`, `cancelled`.

Read more: https://www.zendtpayments.com/developers/payment-links and https://www.zendtpayments.com/developers/link-without-invoice-file

## Payments and documents

- `GET /payments` (newest first; `limit`, `starting_after`, `payment_link_id`, `invoice_status=required`) and
  `GET /payments/{id}`. `status`: `pending`, `completed`, `failed`. `method`: `upi`, `card`, `netbanking`, `wallet`,
  `bank_transfer` or `null`. A transfer into a global account reads `completed` when it arrives, before payout.
- An order is paid when `payment.succeeded` arrives (signature checked) or `GET /payments/{id}` says `completed`.

The invoice of a transfer. A transfer into a global account is not paid out until an invoice is attached.
`invoice.status`: `required` (attach one), `needs_fix` (attach a corrected one), `in_review`, `accepted`,
`not_required`. Attach: upload the PDF with `POST /files`, then

`curl https://api.zendtpayments.in/marketplace/v1/payments/{id}/invoice -H "Authorization: Bearer $ZENDT_API_KEY" -H "Idempotency-Key: $(uuidgen)" -H "Content-Type: application/json" -d '{"invoice_file_id":"file_9c1b7d3e5f60718293a4b5c6","invoice_number":"AG-2026-118","invoice_date":"2026-12-06","purpose_code":"P0802"}'`

- `purpose_code`: use `invoice.required_purpose_code` when it is set. `invoice_number`: not `ZND-...`. No amount.
- No event comes when the invoice is accepted or refused. Read `GET /payments/{id}`.
- Only `method` `bank_transfer` takes an invoice (`409 NOT_A_TRANSFER`).

Global accounts: `GET /global-accounts` answers `{ "data": [...], "status" }`, not paged. `status` `not_enabled` or
`pending`: `data` is empty. `active`: show `account_holder_name`, `account_number`, `bank_name`, `routing_code`,
`routing_code_type`, `payment_rail` to the payer as they are.

FIRA / FIRC: `GET /fira-documents`, `GET /fira-documents/{id}` and `GET /fira-documents/{id}/file` (PDF bytes: save
them, do not parse them as JSON; errors are JSON).

Read more: https://www.zendtpayments.com/developers/payments and https://www.zendtpayments.com/developers/fira-documents

## Webhooks

The user sets the address in Zendt Business: one for live events, one for test events. Setting it shows the signing
secret (`whsec_` and 64 hex characters) one time. The address must be `https://`, a domain name, with no user name or
password, and resolve only to public addresses. Zendt does not follow redirects.

Zendt sends a `POST` with `{ "id", "type", "created_at", "mode", "data" }` and the headers `X-Event-Id`,
`X-Timestamp` (Unix seconds) and `X-Signature` (sent in lower case; names are not case-sensitive).

The handler, in this order:

1. Read the raw body as bytes, before any JSON parser.
2. Refuse an `X-Timestamp` more than 5 minutes from the server clock.
3. Compute HMAC-SHA256 of `"<X-Timestamp>.<raw body>"` with the full secret as the key, as lower-case hex.
4. Compare with `X-Signature` in constant time (`crypto.timingSafeEqual`, `hmac.compare_digest`, `hash_equals`,
   `MessageDigest.isEqual`, `hmac.Equal`, `CryptographicOperations.FixedTimeEquals`). Fail: answer `400`.
5. Skip an event `id` that was handled before. Answer `2xx` within 8 seconds; do slow work after the answer. Zendt
   reads only the status and then closes the connection: do not rely on Zendt reading your response body.

Test vector (turn off the 5-minute check for this test only):

| Item | Value |
| --- | --- |
| Secret | `whsec_0123456789abcdef0123456789abcdef0123456789abcdef0123456789abcdef` |
| `X-Timestamp` | `1797760800` |
| Raw body | `{"id":"evt_0a1b2c3d4e5f60718293a4b5","type":"webhook.test","created_at":"2026-12-20T09:20:00.000Z","mode":"test","data":{"message":"Test event from Zendt"}}` |
| `X-Signature` | `6827504ddb6710162d7bfaca008574015774432a30720c83a01772cf354858d4` |

- Events: `payment.succeeded`, `payment.failed` (test mode only), `payment_link.created`, `payment_link.cancelled`,
  `transfer.received`, `transfer.invoice_required`, `sub_merchant.*`, `global_account.active`, `webhook.test`.
  Payment events come within about a minute or two.
- Retries: at most 5 attempts, waits of at least 1 minute, 5 minutes, 30 minutes and 2 hours; then
  `delivery.status` `failed`. Test events: at most 3 attempts.
- Fair sharing: while other accounts' events wait, one account gets at most 3 deliveries a minute.
- Backlog: past 1000 undelivered live events (200 test), new events are recorded as `failed` and not sent. Fix the
  endpoint, then find them with `GET /events` and replay them.
- The same event can come more than once and out of order. De-duplicate on the event `id`. When order is important,
  read the object.
- Test event: Zendt Business, Developer console, Developers, Live or Test, "Send test event". Zendt sends one signed
  `webhook.test` (in live mode with `"test_event": true` in `data`). Zendt Business answers `201 Created`. Test events
  are not in the delivery totals of the console. There is no API endpoint for it. Answer it `2xx`; it is not a payment.
- Replay: `POST /events/{id}/replay` (an `Idempotency-Key`). Refused while `pending` (`409 EVENT_PENDING`) and after
  10 replays (`409 REPLAY_LIMIT_REACHED`).

Read more: https://www.zendtpayments.com/developers/webhooks and https://www.zendtpayments.com/developers/webhooks-on-your-laptop

## Events without webhooks

Zendt records every event; with no address, `delivery.status` is `no_endpoint`. Read them with `GET /events`
(newest first; `limit` 1 to 100, `type`, `starting_after` = older than that event).

1. Keep the `id` of the newest event the server handled.
2. Call `GET /events?limit=100`. Go down the list until the kept `id`.
3. Not found and `has_more` is `true`: call again with `starting_after=<last id on the page>`.
4. Handle the new events from the oldest to the newest, then keep the newest `id`.

Read every 30 to 60 seconds. De-duplicate on the event `id`.

Read more: https://www.zendtpayments.com/developers/without-a-webhook

## Test mode

- A test key (`zk_test_`) moves no money and sends nobody a message. If Zendt has test mode off, a test key answers
  `409 TEST_MODE_NOT_AVAILABLE`. The user opens a test account in Zendt Business (no verification) and makes a test key.
- A test key sees only test records (deleted after 30 days; at most 500 of each kind).
- A test link's `payment_url` opens a test page with "Complete test payment" and "Fail test payment".

Triggers (test key only, else `403 TEST_MODE_ONLY`; each with an `Idempotency-Key`):

| Call | Result |
| --- | --- |
| `POST /test/payment-links/{id}/pay` | Link `paid`, `payment.succeeded` |
| `POST /test/payment-links/{id}/fail` | A `failed` payment, `payment.failed` |
| `POST /test/transfers` `{ "currency": "USD", "amount": 2400 }` | `transfer.received` and `transfer.invoice_required` |
| `POST /test/payments/{id}/invoice/accept` or `/reject` | `invoice.status` `accepted` or `needs_fix` |

The script `zendt-quickstart.sh` runs the test flow with `sh` and `curl` only. It reads `ZENDT_API_KEY` and accepts
only a key that starts with `zk_test_`.

Test mode does not check: approval of the account, the payer fields a live link needs, the invoice content and the
seller's invoice rules. So a test pass does not prove a live pass.

Read more: https://www.zendtpayments.com/developers/test-mode

## Marketplace: freelancer onboarding

Zendt switches these endpoints on (`404 NOT_AVAILABLE` while off). Onboarding is not instant: build around events.

1. `POST /sub-merchants` (`reference_id`, `name`, `email`, `phone`, optional `signup_type`). Sends `sub_merchant.created`.
2. `POST /sub-merchants/{id}/onboarding-sessions` (no `Idempotency-Key`). Send the `url` only to the freelancer: they
   confirm phone and email and accept the terms there.
3. `.../kyc/pan` (the fourth letter of the PAN: `P` a person, `C` a company, `F` a firm or LLP), for a company or firm
   `.../kyc/business`, then `.../kyc/bank`, `.../kyc/documents`, `.../kyc/submit`.
4. Wait for `sub_merchant.kyc_approved`, `sub_merchant.kyc_rejected` or `sub_merchant.action_required`.
5. Abroad: `.../international` (a `PROPRIETOR` also `.../international/documents`). When `international.video_check`
   is `required`, send a new onboarding session. Wait for `sub_merchant.international_approved` and `global_account.active`.

Test key: a simulator answers (a PAN ending `F` is not verified; a bank account ending `0000` is not verified; the
page code is `000000`). Decide with `POST /test/sub-merchants/{id}/approve` or `/reject`.

Read more: https://www.zendtpayments.com/developers/freelancer-onboarding

## Marketplace: payments for a freelancer

The own-account calls work under `/sub-merchants/{id}/` (`files`, `payment-links`, `global-accounts`, `payments`,
`payments/{payment_id}/invoice`, `fira-documents`), with the same bodies and answers plus `sub_merchant_id`.

- Links take `invoice_file_id` only (invoice fields: `409 INVOICE_BY_FIELDS_NOT_AVAILABLE`). A file of one freelancer
  cannot be used for another (`400 INVOICE_REQUIRED`).
- Before approval: `403 KYC_NOT_APPROVED` or `403 ZENDT_DOMESTIC_PENDING`; a foreign-currency link:
  `403 INTERNATIONAL_PAYMENTS_DISABLED`.
- A `reference_id` is unique across all freelancers of the account. Zendt makes refunds; there is no refund endpoint.
- Events carry `sub_merchant_id` and go to the marketplace's webhook address.

Read more: https://www.zendtpayments.com/developers/freelancer-payments

## Errors and request ids

Every error: `{ "error": { "code", "message", "request_id", "action_required"?, "details"? } }`.

- `code` is stable: branch on it. `message` can change: never parse it. `details` lists `{ "field", "message" }`.
- `request_id` equals the `x-request-id` header. Log it. Some network answers have no body `request_id`; log the
  header then. The user finds a call in Zendt Business, Developer console, API activity.
- Idempotency: a missing key on a `POST` answers `400 IDEMPOTENCY_KEY_REQUIRED`. The same key and body after a
  success replays the answer (`Idempotency-Replayed: true`). The same key while the first runs: `409
  IDEMPOTENCY_IN_PROGRESS`. The same key with another body, method or path: `409 IDEMPOTENCY_KEY_REUSED`. A failed
  request does not use up the key. Keys expire after 24 hours. A reused key on the same path with no JSON body (a
  second `POST /files`) replays the first answer: use a new key for each upload.
- `415 UNSUPPORTED_MEDIA_TYPE`: a charset other than UTF-8, or a `Content-Encoding` other than gzip, deflate or br.
- Retry `429` and `5xx` after a wait with the same key.
- Lists: `{ "data": [...], "has_more" }`, newest first, `limit` 1 to 100, `starting_after`.

Read more: https://www.zendtpayments.com/developers/errors and https://www.zendtpayments.com/developers/idempotency

## Validation and testing

Run every check. Report each one: done, not done, or not possible here (and why). One open item means not ready.

- [ ] Key from `ZENDT_API_KEY`, secret from `ZENDT_WEBHOOK_SECRET`. No key in code, repository, client code or logs.
- [ ] No client library; the base URL is in one place.
- [ ] Every `POST` has an `Idempotency-Key`, made once per operation and kept for its retries.
- [ ] Code branches on `error.code`, shows `action_required` to staff, logs the request id, retries `429` and `5xx`.
- [ ] No float arithmetic on money. An order is paid only from a verified event or `GET /payments/{id}`.
- [ ] The signature check reads the raw bytes, accepts the test vector, refuses a changed byte and an old timestamp,
      and compares in constant time.
- [ ] The same event twice changes nothing the second time. The handler answers within 8 seconds.
- [ ] With the test key: create a link, `POST /test/payment-links/{id}/pay`, read the payment and the event; a
      `.../fail`; the same create twice with one key gives one link; a reused `reference_id` gives `409`.
- [ ] A test event from Zendt Business shows a `2xx` answer in the event log.
- [ ] With the live key: `validate_only` passes for each currency (test mode does not check everything).

## Go-live

Walk through each item with the user. The user changes the key; you never see the live key.

1. Zendt approved the seller account or the marketplace; the user has a live key.
2. The live key is in a secret store on the server, not in code, the repository, a browser, an app or the logs.
3. The live event address is set; the live signing secret (not the test secret) is in the secret store.
4. The server checks every signature and refuses an old timestamp.
5. A live-mode test event shows `2xx` in the event log, or the server reads `GET /events` on a schedule.
6. Each new `POST` has a new `Idempotency-Key`; a retry sends the same key.
7. Duplicate events are skipped by event `id`.
8. `validate_only` ran with the live key for each currency, and each refusal is fixed.
9. INR links send `customer.country`, `customer.city` and `customer.zip_code`.
10. Code decides on `error.code`, shows `action_required`, retries `429` and `5xx` with the same key.
11. Logs keep the request id of each call.
12. The user knows how to replace the live key: a new key stops the old one at once; put it on the servers at once
    and check one call is not `401`.
13. One real payment link made with the live key, and the answer checked.

Then: `ZENDT_API_KEY` holds the live key (the base URL does not change), and no production code calls `/test/...`.

Read more: https://www.zendtpayments.com/developers/go-live-checklist

## Common mistakes

| Symptom | Cause | Fix |
| --- | --- | --- |
| `401 UNAUTHENTICATED` | Wrong or revoked key, or a test key while test keys are off. | Check `ZENDT_API_KEY`; a new key revokes the old one. |
| `409 MODE_NOT_ENABLED` | An endpoint of the other track. | Own account: top-level paths. Marketplace: `/sub-merchants/{id}/...`. |
| `409 TEST_MODE_NOT_AVAILABLE` | Test mode is off. | Use a live key, or ask Zendt. |
| Two links for one order | A new `Idempotency-Key` on each retry. | Make the key once per operation. |
| `400 PAYER_FIELDS_REQUIRED` | INR payer details missing. | Send the names in `fields`. |
| `400 GST_RATE_REQUIRED` | Invoice fields, GSTIN, INR, no rate. | Ask the user for the rate; `0` for no GST. |
| Works with the test key, fails live | Test mode skips approval, payer and invoice checks. | `validate_only` with the live key. |
| Signature never matches | Parsed JSON, the other mode's secret, or a cut secret. | Raw bytes, the full secret of that mode, the test vector. |
| No deliveries | No address for the mode, `http://`, an IP address, a redirect. | Fix the address in Zendt Business. |
| Events show `no_endpoint` | No webhook address for that key mode. | Set it, or poll `GET /events`. |
| Deliveries failed while the server worked | Answer slower than 8 seconds, or not `2xx`. | Answer first, then work. |
| No event after an invoice was accepted | Zendt sends none. | Read `GET /payments/{id}`. |
| `429 RATE_LIMITED` | Over 600 requests a minute, 1,200 a minute from one IP address, 60 uploads an hour, or 200 payer emails a day. | Wait; retry with the same key. For emails, send `notify_customer: false`. |
| `409 IDEMPOTENCY_KEY_REUSED` | One key on two different calls. | A new key per operation. |
| `400 INVALID_REQUEST` on a name or description | A control or hidden character, or no visible text. | Send the text without them. |
| Events `failed` with no attempt | More than 1000 undelivered live events (200 test). | Fix the endpoint, then replay them. |

Read more: https://www.zendtpayments.com/developers/errors
