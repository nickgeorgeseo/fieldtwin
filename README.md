# fieldtwin
[![Indexed on TensorBlock MCP Index](https://mcp-index.tensorblock.co/v1/servers/github-nickgeorgeseo-fieldtwin-e684e73f/badge.svg)](https://www.tensorblock.co/mcp/servers/github-nickgeorgeseo-fieldtwin-e684e73f)


[![CI](https://github.com/nickgeorgeseo/fieldtwin/actions/workflows/ci.yml/badge.svg)](https://github.com/nickgeorgeseo/fieldtwin/actions/workflows/ci.yml)
[![License: Apache 2.0](https://img.shields.io/badge/license-Apache%202.0-blue.svg)](LICENSE)
[![Node 22+](https://img.shields.io/badge/node-22%2B-brightgreen.svg)](#quick-start)

**fieldtwin is a fake Jobber, Housecall Pro, and QuickBooks Online that runs on your computer.** Use it to build and test your code and your AI agents. You never touch a real customer's account.

[Watch the two-minute demo.](https://nickgeorgeai.com/fieldtwin#demo)

## What it does

- **It acts like the real APIs.** Same paths, same headers, same JSON. You only change the base URL.
- **It comes with a fake business.** A trades company with customers, techs, and months of jobs, quotes, invoices, and payments. The same business lives in all three apps.
- **It breaks when you ask.** Slow down QuickBooks. Lose the answer to a write. Send a webhook twice.
- **It skips ahead in time.** Hours of retries and token expiry take seconds.
- **It shows what your code changed, and can undo it.** Mark a moment, run your code, read the list of changes, then rewind.
- **It gives the same result every time.** Each run starts from a seed. If you hit a bug once, you can hit it again.

## Quick start

You need Node 22 or newer. Start the twin:

```bash
npx fieldtwin
```

```text
fieldtwin: Rowntree Electric is open for business at http://localhost:4010
fieldtwin: auth is any-token: ANY Bearer token is accepted. Set FIELDTWIN_AUTH=oauth for real OAuth checks.
```

That's it. Open http://localhost:4010 in a browser to see what's there.

Now try a few calls from a second terminal. Any token works for now (see [Authentication](#authentication)).

Read a customer from QuickBooks:

```bash
curl -H "Authorization: Bearer dev" \
  http://localhost:4010/v3/company/9341000000000001/customer/1
```

List clients from Jobber:

```bash
curl -X POST http://localhost:4010/api/graphql \
  -H "Authorization: Bearer dev" \
  -H "X-JOBBER-GRAPHQL-VERSION: 2025-04-16" \
  -H "Content-Type: application/json" \
  -d '{"query":"{ clients(first: 5) { nodes { id name } totalCount } }"}'
```

List scheduled jobs from Housecall Pro (any API key works):

```bash
curl -H "Authorization: Token dev" \
  "http://localhost:4010/housecallpro/jobs?work_status[]=scheduled&page_size=5"
```

**Want a harder test?** Start in a ready-made situation, like `npx fieldtwin flaky-apis`. See [Scenarios and faults](#scenarios-and-faults). Run `npx fieldtwin --help` to list every scenario and setting.

**Want to run the [dashboard](#the-dashboard) or the [worked example](#a-worked-example-jobber-to-quickbooks)?** Clone the repo instead:

```bash
git clone https://github.com/nickgeorgeseo/fieldtwin && cd fieldtwin && npm ci && npm start
```

## Using it with your code

Change only the base URL. Paths, headers, and body shapes match the real APIs.

| Vendor | Real base URL | Twin base URL |
|---|---|---|
| QuickBooks Online | `https://quickbooks.api.intuit.com` | `http://localhost:4010` |
| Jobber | `https://api.getjobber.com` | `http://localhost:4010` |
| Housecall Pro | `https://api.housecallpro.com` | `http://localhost:4010/housecallpro` |

- The QuickBooks twin has one company: realm `9341000000000001`.
- Housecall Pro lives under `/housecallpro`. Some of its paths (like `/api/invoices/{uuid}`) start the same way Jobber's do, so it needs its own prefix.

### Rate limits

The QuickBooks and Jobber twins follow each vendor's published rate limits, in twin time:

- **Jobber** answers `THROTTLED` when a query costs more than its budget has left.
- **QuickBooks** answers HTTP 429 after 500 requests in a minute.
- **Housecall Pro** doesn't publish its limits. Its twin only throttles when a fault rule tells it to.

Move the clock forward and the limits refill. A reset fills them up. Fault rules can add more throttling on top.

### Settings

| Variable | Default | What it does |
|---|---|---|
| `FIELDTWIN_PORT` | `4010` | The port to listen on |
| `FIELDTWIN_HOST` | `127.0.0.1` | The address to listen on. Use `0.0.0.0` to reach it from a container or another machine. Only do this on a network you trust: anyone who can reach the twin can control it ([SECURITY.md](SECURITY.md)) |
| `FIELDTWIN_AUTH` | `any-token` | Set to `oauth` to check tokens the way the real APIs do |
| `FIELDTWIN_SEED` | `42` | Which fake business to build. The same seed always builds the same one |

## See what changed, and undo it

Mark a moment. Let your code run. Then read what it did:

```bash
curl -X POST localhost:4010/_twin/checkpoints/before-agent           # mark this moment
# ...run your code or agent against http://localhost:4010...
curl -s "localhost:4010/_twin/checkpoints/before-agent/changes?source=api" | jq -r '.[].summary'
```

```text
2026-07-13T11:00:00.000Z  quickbooks  CustomerCreated Id=26 "Dana Whitfield" SyncToken=0  (api)
2026-07-13T11:00:00.000Z  quickbooks  InvoiceCreated Id=29 DocNumber=1001 "Dana Whitfield" TotalAmt=185.00 Balance=185.00  (api)
2026-07-13T11:00:00.000Z  quickbooks  CustomerUpdated Id=3 "Harper Alder Jr" SyncToken=1  (api)
```

Now undo all of it, as if it never happened:

```bash
curl -X POST localhost:4010/_twin/checkpoints/before-agent/rewind
```

`?source=api` shows only what your code did. Leave it off to see everything, including what the twin's own scenario did.

### Testing an AI agent

An agent needs a safe place to make mistakes, again and again. You need proof of what it really did.

1. Mark a checkpoint.
2. Let the agent work against the twin.
3. Judge it by the change list, not by what it says it did.
4. Rewind and run it again.

Load `flaky-apis` to see if it gives up when the APIs fight back. Load `mismatched-books` to see if it notices that Jobber, Housecall Pro, and QuickBooks disagree. To let a coding agent drive the twin itself, use the [MCP server](#using-it-from-a-coding-agent-mcp).

## Why fieldtwin

If you build software for trades businesses, you have three ways to test today. None of them is great:

- **Test on a client's real account**, and hope nothing breaks.
- **Wait for a vendor sandbox**, then fill an empty account by hand.
- **Write mocks** that return what you expect. They never catch what you didn't expect.

None of these work for an AI agent, either. An agent needs room to fail many times, many copies at once.

| | A client's real account | Vendor sandbox | Hand-written mocks | **fieldtwin** |
|---|---|---|---|---|
| Safe to break | No | Yes | Yes | **Yes** |
| How you get it | Wait until the client trusts you | Make a developer account and an app, then set it up | Write each endpoint yourself | **`npx fieldtwin`** |
| Real-looking data | Yes | Generic samples, or none | Only what you typed | **A fake business with months of history** |
| Jobber, Housecall Pro, and QuickBooks match | Yes | No | No | **Yes, or out of sync on purpose** |
| Back to a clean start | Never | By hand | Restart | **`POST /_twin/reset`** |
| 429s, 5xx, lost answers, and double webhooks when you ask | No | No | Only the ones you thought of | **Yes, in the vendor's own error format** |
| Skip ahead in time (token expiry, retries, scheduled events) | No | No | Rarely | **Yes, right away** |
| See what your code changed, and undo it | No | No | No | **Yes: checkpoints, change lists, rewind** |
| Offline, in CI, many copies at once | No | No | Yes | **Yes** |
| Exactly like production | Yes | Nearly | No | **No. It's built from the public docs. [FIDELITY.md](FIDELITY.md) says how close it is** |

fieldtwin doesn't replace the vendor sandboxes. It covers what they can't. A last check in a real sandbox before you go live is still a good idea. If you have a sandbox, the [conformance suite](conformance/README.md) records what the real API does and scores the twin against it.

### Who it's for

- **Developers who build integrations for trades software.** The bugs that hurt most are the ones you can't make happen on purpose: a throttled API, a lost answer, a webhook sent twice, a token that expires mid-sync. fieldtwin makes them happen when you ask. You find the bad night in testing, not in a customer's books.
- **Teams building AI agents that touch a business's money.** Give the agent a whole business to work in, and get an exact record of what it did.
- **Agencies that sell to trades businesses.** You can make a promise you can keep: "We test against a full copy of your Jobber or Housecall Pro and your QuickBooks before we touch your account."
- **The businesses themselves**, even though they never run it. They get syncs that don't make duplicate customers, drop invoices, or record a payment twice.

fieldtwin is built by Nick George. Both demo videos are at [nickgeorgeai.com/fieldtwin](https://nickgeorgeai.com/fieldtwin). More of his work, and how to reach him, is at [nickgeorgeai.com](https://nickgeorgeai.com).

## What's modeled

| | QuickBooks Online | Jobber | Housecall Pro |
|---|---|---|---|
| Records | Customers, items, invoices, payments | Clients, jobs, visits, quotes, invoices, users | Customers and their addresses, employees, jobs with appointments and line items, estimates, invoices |
| Reading | By Id; the query language (`WHERE` with `=`, `<`, `>`, `LIKE`, `IN`, joined by `AND`; `ORDERBY`; paging; `COUNT(*)`); change data capture | GraphQL, with Relay paging both ways, encoded ids, and dated API versions | REST lists with `page` and `page_size`, sorting, customer search, and the documented job and invoice filters |
| Writing | Create and update customers and invoices with SyncTokens (5010 when stale), sparse or full; create and apply payments; `requestid` for safe retries | `clientCreate` | Create and update customers; add addresses; create, schedule, and dispatch jobs |
| Rate limits | 500 requests a minute per company, then HTTP 429 | A query-cost budget of 10,000 points that refills 500 a second, then `THROTTLED` | Not published. Fault rules can make 429s, with `RateLimit-Reset` |
| Webhooks | CloudEvents, signed, retried on Intuit's schedule | HMAC-signed, delivered at least once, retried | The whole record, signed with `Api-Timestamp` and `Api-Signature`, tried once |
| OAuth 2.0 | Authorize, tokens, refresh (rolling 100 days), revoke | Authorize with PKCE, tokens, refresh tokens that rotate | Authorize, tokens (30 days), refresh tokens that rotate; API keys as `Authorization: Token` |

Anything not on this list fails clearly, in the vendor's own error format. It never makes up data. [FIDELITY.md](FIDELITY.md) lists every behavior, how close it is, and the docs page it comes from.

## Testing on every commit

Your tests can start a twin of their own. Each test gets a fresh world, runs your code, and checks the change list. That list shows what your code really did, not what it logged. Twin time skips the waiting, so retries and token expiry take seconds. And since every world comes from a seed, a test that fails in CI fails the same way on your laptop.

**1. Install it.**

```bash
npm install --save-dev fieldtwin
```

**2. Write a test.** This one catches a common bug. QuickBooks lets two invoices share a number. So if your code retries a create after a timeout, and doesn't send a `requestid`, it books the same work twice.

```ts
// test/sync.test.ts in your project
import assert from "node:assert/strict";
import { after, beforeEach, test } from "node:test";
import { startTwin } from "fieldtwin";
import { syncPaidInvoices } from "../src/sync.ts"; // your code

const running = await startTwin(); // a twin of this file's own, on a free port
after(() => running.close());

/** Something the twin recorded: what changed, in which vendor, with the whole record as that vendor's API returns it. */
interface Change {
  vendor: string;
  type: string;
  data: any;
}

/** A request to the twin's control plane, failing the test with the twin's reason if it refuses. */
async function twin(method: string, path: string) {
  const response = await fetch(`${running.url}/_twin${path}`, { method });
  if (!response.ok) throw new Error(`${method} /_twin${path}: ${await response.text()}`);
  return response.json();
}

beforeEach(async () => {
  await twin("POST", "/scenarios/flaky-apis"); // a fresh world for each test: 429s, 503s, and writes whose answer is lost
  await twin("POST", "/checkpoints/before-sync");
});

test("books each invoice once, even when QuickBooks loses the answer to a write", async () => {
  await syncPaidInvoices({ jobberUrl: running.url, quickbooksUrl: running.url });

  const changes: Change[] = await twin("GET", "/checkpoints/before-sync/changes?source=api"); // what your code did
  const booked = changes
    .filter((change) => change.vendor === "quickbooks" && change.type === "InvoiceCreated")
    .map((change) => change.data.invoice.DocNumber);

  assert.ok(booked.length > 0, "the sync booked no invoices");
  assert.equal(new Set(booked).size, booked.length, `an invoice was booked twice: ${booked.join(", ")}`);
});
```

This uses Node's built-in test runner. Vitest works the same way. Jest needs its [ESM mode](https://jestjs.io/docs/ecmascript-modules), because fieldtwin is an ES module.

If your sync retries without a `requestid`, the test fails and shows the duplicate:

```text
✖ books each invoice once, even when QuickBooks loses the answer to a write
  AssertionError [ERR_ASSERTION]: an invoice was booked twice: 41, 41
```

**3. Run it.** Use `node --test` (or `npm test`). You don't need to start anything else. The test file starts its own twin and closes it.

Node 22.18 and newer (and 23.6 and newer) can run a `.ts` test file as it is. On an older Node, run `node --test --experimental-strip-types`. Without that flag, `node --test` finds no tests.

**4. Run it on every commit.** The same command works in CI, since fieldtwin is a normal dev dependency.

If your tests aren't in Node, or you want one twin for all of them, start the twin as its own step. Then wait until it answers. In GitHub Actions:

```yaml
# .github/workflows/test.yml in your project
name: Tests
on: [push, pull_request]

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v7
      - uses: actions/setup-node@v7
        with:
          node-version: 22
      - name: Start the twin
        run: |
          nohup npx -y fieldtwin@0.5 > twin.log 2>&1 & # pin the version for repeatable runs
          timeout 60 bash -c 'until curl -sf localhost:4010/_twin > /dev/null; do sleep 1; done'
      - run: npm ci && npm test # your tests, with the twin at http://localhost:4010
      - name: Keep the twin's event log
        if: failure()
        run: curl -s localhost:4010/_twin/log.jsonl > fieldtwin-log.jsonl
      - if: failure()
        uses: actions/upload-artifact@v7
        with:
          name: fieldtwin-log
          path: fieldtwin-log.jsonl
```

When a run fails, it keeps the twin's event log. That log holds everything your code did to the twin, so you can read it or replay it.

### Good to know

- **Each `startTwin()` gets its own world.** So test files can run at the same time. Tests inside one file take turns, which is what Node's runner and Vitest do by default. If all your tests share one twin started beside them, run the files one at a time: `node --test --test-concurrency=1`, Vitest's `--no-file-parallelism`, or Jest's `--runInBand`.
- **`startTwin()` takes the same settings as the command:** `seed`, `auth` (`"any-token"` or `"oauth"`), `scenario` (a ready-made name or a YAML file's path), and `port` (a free one if you leave it out). It gives back `url`, `port`, and `close()`.
- **`flaky-apis` checks OAuth tokens for real.** So your code has to sign in through the twin's [OAuth endpoints](#authentication), just like in production. To test only retries, load the scenario, then send `PUT /_twin/auth` with `{"mode": "any-token"}`.
- **Want a stronger check?** See the reference integration's [flaky test](examples/sync-jobber-invoice-to-quickbooks/test/sync-flaky.test.ts). It syncs through `flaky-apis`, then checks that the books end up exactly the same as after a clean run.

## A worked example: Jobber to QuickBooks

[`examples/sync-jobber-invoice-to-quickbooks`](examples/sync-jobber-invoice-to-quickbooks) is a full sample integration, written like real production code. Feel free to copy it.

It copies every paid Jobber invoice into QuickBooks: the customer, the invoice, and the payment. It runs on a schedule, and also whenever a Jobber webhook says a customer paid. It handles everything the twins throw at it:

- 429s and 5xx errors, with backoff
- answers lost after a write
- Jobber's query-cost throttle
- OAuth tokens that expire and rotate
- stale SyncTokens
- customers spelled differently in each system
- webhooks that arrive twice or late
- two syncs running at once

Run it from a clone:

```bash
npm start                  # terminal 1
npm run example:sync       # terminal 2
```

Its tests show why a twin helps. Under `flaky-apis`, the sync goes through more than a hundred retries. It still ends with exactly the same books as a clean run. And the two hours it waits for tokens to expire take no real time.

## Authentication

> **By default, the twin accepts any bearer token.** That keeps the quick start to one command. But it won't test
> your OAuth code. To make the twin check tokens the way the real APIs do, start it with
> `FIELDTWIN_AUTH=oauth npx fieldtwin`, put `auth: oauth` in a scenario, or switch a running twin:
> `curl -X PUT localhost:4010/_twin/auth -H "Content-Type: application/json" -d '{"mode":"oauth"}'`.

Each vendor has a twin OAuth 2.0 server at the vendor's own paths. (Housecall Pro's are under `/housecallpro`.) Your OAuth client only needs new URLs:

| Endpoint | Real URL | Twin URL |
|---|---|---|
| QuickBooks authorize | `https://appcenter.intuit.com/connect/oauth2` | `http://localhost:4010/connect/oauth2` |
| QuickBooks tokens | `https://oauth.platform.intuit.com/oauth2/v1/tokens/bearer` | `http://localhost:4010/oauth2/v1/tokens/bearer` |
| QuickBooks revoke | `https://developer.api.intuit.com/v2/oauth2/tokens/revoke` | `http://localhost:4010/v2/oauth2/tokens/revoke` |
| Jobber authorize | `https://api.getjobber.com/api/oauth/authorize` | `http://localhost:4010/api/oauth/authorize` |
| Jobber tokens | `https://api.getjobber.com/api/oauth/token` | `http://localhost:4010/api/oauth/token` |
| Housecall Pro authorize | `https://pro.housecallpro.com/oauth/authorize` | `http://localhost:4010/housecallpro/oauth/authorize` |
| Housecall Pro tokens | `https://api.housecallpro.com/oauth/token` | `http://localhost:4010/housecallpro/oauth/token` |

How the twin's OAuth works:

- It approves every request right away. There is no consent page.
- It accepts any `client_id` and `client_secret`.
- After that, it follows the vendors' docs. A code works only once. Access tokens last 60 minutes (30 days for Housecall Pro).
- Jobber and Housecall Pro rotate refresh tokens and reject the old one. QuickBooks keeps its refresh token for a rolling 100 days.
- Tokens expire in twin time. So `POST /_twin/clock/advance {"minutes": 60}` tests your refresh code in one second.
- Jobber's access tokens are JWTs, and their `exp` is in twin time too. Compare it with the twin's clock, not your own.

**Housecall Pro API keys.** A Pro's own Housecall Pro integration uses an API key instead, sent as `Authorization: Token <key>`. The twin can't know which keys a Pro made, so it takes any key, in either auth mode.

To get a Jobber token from the command line:

```bash
CODE=$(curl -s -o /dev/null -w '%{redirect_url}' \
  "http://localhost:4010/api/oauth/authorize?response_type=code&client_id=my-app&redirect_uri=http://localhost:3000/callback" \
  | sed -E 's/.*code=([^&]+).*/\1/')
curl -s -X POST http://localhost:4010/api/oauth/token \
  -d client_id=my-app -d client_secret=dev -d grant_type=authorization_code \
  -d code=$CODE -d redirect_uri=http://localhost:3000/callback
```

## Webhooks

Each twin sends webhooks the way its vendor does. With the real vendors, you set up webhooks for each app, in a developer portal (or in the Pro's own settings, for Housecall Pro). With the twin, you use the control plane (or the `twin_set_webhooks` MCP tool):

```bash
curl -X PUT localhost:4010/_twin/webhooks -H "Content-Type: application/json" -d '[
  {"vendor":"jobber","url":"http://localhost:3000/webhooks/jobber","topics":["INVOICE_UPDATE"],"clientId":"my-app","clientSecret":"dev"},
  {"vendor":"quickbooks","url":"http://localhost:3000/webhooks/qbo","topics":["qbo.payment.created.v1"],"clientId":"my-app","clientSecret":"my-verifier-token"},
  {"vendor":"housecallpro","url":"http://localhost:3000/webhooks/hcp","topics":["invoice.paid"],"clientId":"my-app","clientSecret":"my-signing-secret"}
]'
curl -X POST localhost:4010/_twin/actions/jobber/payInvoices -H "Content-Type: application/json" -d '2'
curl -X POST localhost:4010/_twin/actions/housecallpro/payInvoices -H "Content-Type: application/json" -d '2'
```

### Jobber

- **Payload:** Jobber's documented shape: `{ "data": { "webHookEvent": { "topic", "appId", "accountId", "itemId", "occurredAt" } } }`.
- **Signature:** `X-Jobber-Hmac-SHA256`, made with the subscription's client secret. Your check code runs as it is.
- **Delivery:** at least once, like Jobber. Paying an invoice sends `INVOICE_UPDATE` twice. If your app doesn't accept a delivery within one second, the twin sends it again later in twin time.
- **Topics so far:** `CLIENT_CREATE` and `INVOICE_UPDATE`.

### QuickBooks

- **Payload:** CloudEvents, the format Intuit sends today. It's a JSON array of events like `{ "specversion": "1.0", "type": "qbo.invoice.updated.v1", "intuitentityid": "130", "intuitaccountid": "9341000000000001", ... }`.
- **Signature:** `intuit-signature`. The subscription's `clientSecret` stands in for your app's verifier token.
- **Topics:** customers, invoices, and payments created or updated through the API: `qbo.customer.created.v1`, `qbo.customer.updated.v1`, `qbo.invoice.created.v1`, `qbo.invoice.updated.v1`, and `qbo.payment.created.v1`. A payment also announces each invoice it pays.
- **Retries:** your app has 3 seconds to answer HTTP 200. If it doesn't, the twin tries again on Intuit's schedule, from 10 seconds up to every 6 hours of twin time.

### Housecall Pro

- **Payload:** the documented shared fields (`event`, `company_id`, `event_occurred_at`, `event_created_at`) plus the whole record, as the event left it: `{ "event": "job.created", ..., "job": { ... } }`.
- **Signature:** `Api-Timestamp` and `Api-Signature`, made the way the docs describe. It's an HMAC-SHA256 of the timestamp, a dot, and the payload. The key is the subscription's `clientSecret`, standing in for your signing secret.
- **Topics so far:** `customer.created`, `customer.updated`, `job.created`, `job.scheduled`, `job.completed`, `job.paid`, `invoice.created`, `invoice.sent`, `invoice.payment.succeeded`, and `invoice.paid`.
- **Retries:** none. The docs promise no retries, so the twin tries each delivery once.

Three actions move Housecall Pro jobs along: `completeJobs`, `invoiceJobs`, and `payInvoices`. Run them in a scenario's timeline or through the control plane. Invoicing a job sends `invoice.created`, then `invoice.sent`. Paying an invoice sends `invoice.payment.succeeded`, `invoice.paid`, and `job.paid`, in that order.

### All vendors

Each URL gets its deliveries one at a time, in order. A slow app doesn't hold up deliveries to another app. `GET /_twin/webhooks` shows each recent delivery and how your app answered.

To make deliveries misbehave, give a fault rule a `webhook` topic (`INVOICE_UPDATE`, `qbo.invoice.updated.v1`, `job.created`, or `"*"`). Then it acts on deliveries instead of requests. It can send them twice, or so late that newer ones pass them. Faulted deliveries carry `X-Twin-Fault`.

```yaml
faults:
  - name: jobber-webhooks-twice
    vendor: jobber
    webhook: INVOICE_UPDATE
    rate: 0.3
    effect: { duplicate: true }
  - name: jobber-webhooks-late
    vendor: jobber
    webhook: "*"
    rate: 0.2
    effect: { delayMs: 300000 }   # five minutes of twin time late
```

## Scenarios and faults

A scenario is a YAML file. It sets the seed, the start time, the world's size, the faults, and what happens as time passes. Start the twin with a ready-made one by name, or with your own file:

```bash
npx fieldtwin heat-wave-monday
npx fieldtwin my-scenario.yaml
```

| Scenario | What it tests |
|---|---|
| `heat-wave-monday` | A busy HVAC Monday: 120 customers, throttled QuickBooks writes, a slow Jobber, and new clients calling in all morning |
| `mismatched-books` | Jobber and Housecall Pro disagree with QuickBooks: names spelled differently (same email), customers only in the field apps with unsynced work, customers only in QuickBooks, and a customer QuickBooks marks inactive who has paid for new work since |
| `flaky-apis` | Retry testing: real OAuth checks plus many faults, while customers keep paying. QuickBooks: 429s, 503s, and lost answers to writes. Jobber: 429s, 502s, and webhooks sent twice or late. Housecall Pro: 429s with `RateLimit-Reset`, 502s, lost answers to writes, and late webhooks |

### Fault rules

A fault rule picks requests by vendor, method, and path. Use `pathIncludes` to match a path, and `pathExcludes` to skip some paths (like a vendor's OAuth endpoints). The rule fires at a rate:

```yaml
faults:
  - name: qbo-throttled-writes
    vendor: quickbooks
    method: POST
    rate: 0.2            # one in five matching requests
    effect: { status: 429, message: "ThrottleExceeded" }
```

A fake failure comes back in the vendor's own error format, with the headers that vendor sends. (A Housecall Pro 429 has `RateLimit-Reset`, in twin time.) It also has an `X-Twin-Fault` header, so you can tell it apart from a real bug.

An `effect` can also:

- **Slow a request down**, with `latencyMs`.
- **Lose the answer**, with `lostResponse: true`. The twin does the work, then answers with an error anyway. It's like a gateway timeout that hides a write that worked. Your retry must not do the write twice. (For QuickBooks, send a `requestid`.)

```yaml
  - name: qbo-lost-answers
    vendor: quickbooks
    method: POST
    rate: 0.1
    effect: { status: 504, lostResponse: true }
```

### Timelines

A scenario can also plan what happens as twin time passes. When you move the clock forward, each entry runs at its own time. Its changes are recorded with source `scenario`.

```yaml
timeline:
  - at: "08:00"                  # business time; also "+90m", "+2h", or "2026-07-13T15:00:00Z"
    jobber: { newClients: 12 }   # new clients call in
  - at: "13:00"
    jobber: { payInvoices: 4 }   # the longest-open invoices get paid
  - at: "16:00"
    housecallpro: { completeJobs: 2, invoiceJobs: 2, payInvoices: 1 }   # techs finish work, the Pro invoices it, a customer pays
```

Housecall Pro also has `newCustomers`, like Jobber's `newClients`. A few rules keep its jobs realistic:

- `completeJobs` only finishes a job once all of its visits have started.
- Finishing a job doesn't invoice it. `invoiceJobs` invoices finished work, oldest first.
- Only then can `payInvoices` pay it.

If a scenario has a typo, an unknown key, or a time with no UTC offset, the twin refuses it when it loads. It tells you why, and it stays as it was.

## The control plane

Everything under `/_twin` controls the fake world. It doesn't act like any vendor.

| Request | What it does |
|---|---|
| `GET /_twin` | Shows the company, seed, scenario, twin time, event count, auth mode, active faults, webhook subscriptions, checkpoints, and what's coming up next |
| `POST /_twin/reset` | Goes back to the start: the seeded world (or the loaded scenario's), with its timeline and faults |
| `POST /_twin/clock/advance` `{"minutes": 60}` | Moves time forward. Rate limits refill, tokens expire, and scheduled events (and their webhooks) happen |
| `POST /_twin/actions/:vendor/:action` (body: params) | Makes something happen now, as if someone did it in the vendor's own app. For example: `jobber/payInvoices` with `2`, `jobber/newClients` with `3`, `housecallpro/invoiceJobs` with `1` |
| `POST /_twin/checkpoints/:name` | Marks this moment |
| `GET /_twin/checkpoints/:name/changes?source=api` | Lists what your code changed since then, each with a one-line `summary`. Use `seed`, `scenario`, or `control` for other sources, or leave `source` off for all. Add `after=` to read on from an earlier read |
| `POST /_twin/checkpoints/:name/rewind` | Undoes everything after the checkpoint. The same requests then meet the same faults |
| `PUT /_twin/faults` | Replaces the active fault rules |
| `PUT /_twin/auth` `{"mode": "oauth"}` | Checks bearer tokens for real (`oauth`), or accepts any (`any-token`) |
| `GET /_twin/scenarios` | Lists the ready-made scenarios and what each one tests |
| `POST /_twin/scenarios/:name` | Loads a ready-made scenario |
| `POST /_twin/scenario` (YAML body) | Loads your own scenario |
| `GET /_twin/log.jsonl?since=:checkpoint` | The event log, one event per line (all of it if you leave off `since`). With the seed, it's everything a bug report needs. The `X-Twin-Log-Position` header says where the log ends |
| `GET /_twin/log.jsonl?after=:position` | Only what came after a position from an earlier read (or after an event's `seq`). Use it to follow the log as it grows. A 409 means the log changed in between (a reset, rewind, scenario, or restart), so read it again from the start |
| `PUT /_twin/webhooks` | Replaces the webhook subscriptions (see [Webhooks](#webhooks)) |
| `GET /_twin/webhooks` | Shows the subscriptions, and each recent delivery with how your app answered |

## The dashboard

[`dashboard/`](dashboard/README.md) is a web dashboard for a running twin. It does everything the control plane does, from a browser. It shows the event log as it grows. It also puts QuickBooks side by side with Jobber or Housecall Pro, and marks each customer and invoice as matching or out of sync.

Run it from a clone:

```bash
npm start                                   # terminal 1: the twin
cd dashboard && npm ci && npm run dev       # terminal 2: http://localhost:4020
```

It's a separate Next.js package. It talks to the twin like any other client, using only `/_twin`. So watching your code uses up no rate limit and sets off no faults.

## Using it from a coding agent (MCP)

`npx fieldtwin mcp` starts the twin plus an MCP server over stdio. (In a clone, use `npm run --silent mcp`, so npm's own output stays off stdout.)

Add it to Claude Code:

```bash
claude mcp add fieldtwin -- npx -y fieldtwin mcp
```

Other MCP clients (Cursor, Claude Desktop, VS Code) take the same command in their JSON config:

```json
{ "mcpServers": { "fieldtwin": { "command": "npx", "args": ["-y", "fieldtwin", "mcp"] } } }
```

It's in the [official MCP Registry](https://registry.modelcontextprotocol.io/v0.1/servers?search=io.github.nickgeorgeseo/fieldtwin) as `io.github.nickgeorgeseo/fieldtwin`. Clients and directories that read the registry install it with the same command and settings.

**Good to know:**

- Add a scenario's name after `mcp` to start in that scenario.
- The MCP server starts its own twin, on port 4010 unless `FIELDTWIN_PORT` says otherwise. Stop any other twin on that port first, or pick another port: `claude mcp add -e FIELDTWIN_PORT=4011 ...`.
- It stops when the agent closes the session.
- The MCP tools only control the test world. Your agent still calls the vendor APIs over HTTP, just like production code will.

The tools match the control plane:

| Tool | What it does |
|---|---|
| `twin_status` | Shows the company, seed, scenario, twin time, auth mode, active faults, checkpoints, and what's coming up next |
| `twin_reset` | Goes back to the start of the loaded scenario (or the default world) |
| `twin_advance_clock` | Moves time forward. Scheduled scenario events happen along the way |
| `twin_checkpoint`, `twin_changes`, `twin_rewind` | Marks a moment, lists what changed since (or only your API calls), and undoes it |
| `twin_list_scenarios`, `twin_load_scenario` | Picks a ready-made scenario by name, or loads your own YAML |
| `twin_set_faults` | Makes the APIs misbehave on purpose |
| `twin_set_auth` | Accepts any token, or checks OAuth tokens for real |
| `twin_export_log` | Gives the event log as JSON Lines, all of it or since a checkpoint |
| `twin_run_action` | Makes something happen now: customers pay, clients call in, techs finish jobs, finished work gets invoiced |
| `twin_set_webhooks`, `twin_webhooks` | Subscribes your app to webhooks, and shows what was delivered and how your app answered |

Each tool carries MCP's tool annotations. That way, a client that asks before running risky tools knows which ones change things:

- **Read-only:** the five tools that only look.
- **Destructive:** the ones that replace or throw away what's there. That's resetting, rewinding, loading a scenario, setting faults or webhooks, and reusing a checkpoint's name.
- **Reach outside the twin:** only `twin_advance_clock` and `twin_run_action`, because they deliver webhooks to the URLs you subscribed.

## When something looks wrong

| You see | What it means |
|---|---|
| `fieldtwin: port 4010 is already in use` | Another twin (or something else) is using the port. Pick another one: `FIELDTWIN_PORT=4011 npx fieldtwin` |
| HTTP 401 from any vendor | The twin is checking tokens (`auth` is `oauth`, set by `FIELDTWIN_AUTH`, a scenario, or `PUT /_twin/auth`). Get a token from the twin's OAuth endpoints, or switch back to `any-token`. Housecall Pro also answers 401 if the `Authorization` header isn't written exactly as `Token <key>` or `Bearer <token>` |
| Jobber `THROTTLED` on every try | The query asks for more than the whole 10,000-point budget, so it can never run. Ask for fewer nodes with `first` or `last` |
| QuickBooks 5010 `Stale Object` | Your update sent an old `SyncToken`. The real API would refuse it too. Read the record again and retry |
| An `X-Twin-Fault` header | A fault rule fired, on purpose. `GET /_twin` lists the active ones |
| A 500 that mentions a bug in fieldtwin | Please [open an issue](https://github.com/nickgeorgeseo/fieldtwin/issues). Include the twin's output and `GET /_twin/log.jsonl` |

## Project layout

```text
src/
  core/        the twin runtime: event log, clock, seeded randomness, OAuth server, vendor contract
  world/       the vendor-neutral fake business: customers, price list, months of work history, drift
  vendors/
    quickbooks/  one folder per vendor, all with the same shape
    jobber/
    housecallpro/
  faults/      makes vendor APIs misbehave on purpose
  control/     /_twin HTTP routes, MCP tools, scenarios (one shared operations.ts)
  app.ts       wires it together
  start.ts     startTwin(): a twin on its own port, from code
  index.ts     what `import { startTwin } from "fieldtwin"` gets
  cli.ts       the fieldtwin command
  server.ts    entry point for `npm start`
  mcp.ts       entry point for `npm run mcp` and `fieldtwin mcp`
scenarios/     ready-made situations (heat-wave-monday, mismatched-books, flaky-apis)
examples/      code that uses the twins the way yours will: over HTTP, never importing src/
  sync-jobber-invoice-to-quickbooks/   the reference integration, its demo, and its tests
conformance/   the same scripted sessions against a real sandbox and the twin, compared and scored
dashboard/     a web dashboard for a running twin (Next.js, a package of its own), over HTTP like examples/
test/          tests by vendor and area, plus core and the architecture guards
```

[ARCHITECTURE.md](ARCHITECTURE.md) explains how it all fits together, and the three rules that keep it easy to change. Read it before you change anything in `core/`.

## Contributing

Contributions are welcome, most of all ones that make the twins more like the real APIs.

- **Add an endpoint.** [CONTRIBUTING.md](CONTRIBUTING.md) walks you through it: from the vendor's docs page, to the test, to the FIDELITY.md row. Every vendor folder has the same shape, so once you know one, you know them all.
- **Record the conformance suite.** Do you keep a QuickBooks sandbox company, a Jobber testing account, or a Housecall Pro account on the MAX or XL plan for testing? Then the most helpful thing you can do is record the [conformance suite](conformance/README.md) against it. `npm run conformance:record` turns the twin's guesses into proof. First, check that the vendor's API terms allow it ([links to each](conformance/README.md#recording)).
- **Use public docs only.** Never paste vendor code, private docs, or real customer data.

**What's next:** more Jobber writes as their inputs reach the public docs, recordings from real sandboxes, more of Housecall Pro, then more vendors (Samsara or Motive, EDI trading partners), and a benchmark for dispatch and operations agents. See the [roadmap](ARCHITECTURE.md#roadmap).

## Disclaimer and license

fieldtwin is an independent project. It is not affiliated with, endorsed by, or supported by Jobber, Intuit, or Housecall Pro. Jobber, QuickBooks, and Housecall Pro are trademarks of their respective owners.

Copyright 2026 [Nick George](https://nickgeorgeai.com). Licensed under the [Apache License 2.0](LICENSE).
