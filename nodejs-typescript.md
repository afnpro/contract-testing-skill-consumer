# Reference: Node.js / TypeScript — @pact-foundation/pact

## Dependencies

```bash
npm install --save-dev @pact-foundation/pact @pact-foundation/pact-node
```

Verify `package.json` includes:
```json
{
  "devDependencies": {
    "@pact-foundation/pact": "^12.x",
    "@pact-foundation/pact-node": "^10.x"
  }
}
```

If `@pact-foundation/pact` is already installed, check the version. v12+ uses the DSL shown
below. v9 and below use a different API — adjust template accordingly if needed.

---

## Jest Configuration

If the project doesn't have a Pact-specific Jest config, add this to `package.json`:

```json
{
  "scripts": {
    "test:pact": "jest --testPathPattern=pact.spec --forceExit --testTimeout=30000"
  },
  "jest": {
    "testTimeout": 30000
  }
}
```

The `--forceExit` flag is important — Pact's mock server can prevent Jest from exiting cleanly.

---

## Full Test File Template

Filename: `src/__tests__/<provider-name>.pact.spec.ts`

```typescript
import path from 'path';
import { Pact, Matchers } from '@pact-foundation/pact';

// Import the REAL HTTP client used in the consumer — never make raw HTTP calls in Pact tests.
// The test must exercise the actual integration code path.
import { PaymentClient } from '../clients/payment.client';

const { like, eachLike, term } = Matchers;

// ─── Pact Provider Instance ──────────────────────────────────────────────────
// Consumer and provider names must be kebab-case and consistent across all teams.
// They directly determine the contract filename: <consumer>-<provider>.json
const provider = new Pact({
  consumer: 'order-service',         // ← replace with actual consumer name (kebab-case)
  provider: 'payment-service',       // ← replace with actual provider name (kebab-case)
  port: 8080,                        // ← choose a free port; must not conflict with other services
  log: path.resolve(process.cwd(), 'pact', 'logs', 'pact.log'),
  dir: path.resolve(process.cwd(), 'pact', 'pacts'),  // ← generated JSON contract lives here
  logLevel: 'warn',
});

// ─── Test Suite ──────────────────────────────────────────────────────────────
describe('payment-service Contract', () => {
  beforeAll(() => provider.setup());
  afterAll(() => provider.finalize());  // writes the .json contract file
  afterEach(() => provider.verify());   // validates each interaction after the test

  // ── Interaction: GET /payments/:id — success ─────────────────────────────
  describe('GET /payments/:id', () => {
    describe('when the payment exists', () => {
      beforeEach(() =>
        provider.addInteraction({
          // providerState: must describe a concrete, implementable data condition.
          // The provider team will use this string to set up test data.
          state: 'a payment with id abc-123 exists and is in APPROVED status',
          uponReceiving: 'a GET request for payment abc-123',
          withRequest: {
            method: 'GET',
            path: '/payments/abc-123',
            headers: {
              Accept: term({
                generate: 'application/json',
                matcher: 'application/json.*',
              }),
              // If the consumer sends an Authorization header, model it here.
              // Never use a real token — always use a regex matcher:
              // Authorization: term({ generate: 'Bearer test-token', matcher: 'Bearer .+' }),
            },
          },
          willRespondWith: {
            status: 200,
            headers: {
              'Content-Type': term({
                generate: 'application/json',
                matcher: 'application/json.*',
              }),
            },
            body: {
              // RULE: include ONLY the fields the consumer actually reads.
              // Use matchers — never hard-coded values.
              id: like('abc-123'),           // any string
              amount: like(150.00),           // any number
              currency: like('BRL'),          // any string
              status: term({
                generate: 'APPROVED',
                matcher: 'APPROVED|PENDING|REJECTED',  // regex of valid enum values
              }),
            },
          },
        })
      );

      it('returns the payment data', async () => {
        const client = new PaymentClient(`http://localhost:8080`);
        const payment = await client.getPayment('abc-123');

        // Assertions validate the consumer's usage, not the full response shape.
        expect(payment.id).toBeDefined();
        expect(payment.amount).toBeGreaterThan(0);
        expect(payment.status).toMatch(/APPROVED|PENDING|REJECTED/);
      });
    });

    // ── Interaction: GET /payments/:id — not found ────────────────────────
    describe('when the payment does not exist', () => {
      beforeEach(() =>
        provider.addInteraction({
          state: 'no payment with id xyz-999 exists',
          uponReceiving: 'a GET request for a non-existent payment xyz-999',
          withRequest: {
            method: 'GET',
            path: '/payments/xyz-999',
            headers: {
              Accept: term({ generate: 'application/json', matcher: 'application/json.*' }),
            },
          },
          willRespondWith: {
            status: 404,
            headers: {
              'Content-Type': term({ generate: 'application/json', matcher: 'application/json.*' }),
            },
            body: {
              error: like('Payment not found'),
            },
          },
        })
      );

      it('throws an error for missing payment', async () => {
        const client = new PaymentClient(`http://localhost:8080`);
        await expect(client.getPayment('xyz-999')).rejects.toThrow();
      });
    });
  });

  // ── Interaction: POST /payments — success ────────────────────────────────
  describe('POST /payments', () => {
    describe('with a valid payment payload', () => {
      beforeEach(() =>
        provider.addInteraction({
          state: 'the payment service is available and accepting requests',
          uponReceiving: 'a POST request to create a payment',
          withRequest: {
            method: 'POST',
            path: '/payments',
            headers: {
              'Content-Type': term({
                generate: 'application/json',
                matcher: 'application/json.*',
              }),
              Accept: term({ generate: 'application/json', matcher: 'application/json.*' }),
            },
            body: {
              // Request body matchers: validate that the consumer sends the correct shape,
              // not exact values (the actual values come from the consumer's runtime data).
              amount: like(100.00),
              currency: like('BRL'),
              orderId: like('order-456'),
            },
          },
          willRespondWith: {
            status: 201,
            headers: {
              'Content-Type': term({ generate: 'application/json', matcher: 'application/json.*' }),
            },
            body: {
              id: like('new-payment-id'),
              status: like('PENDING'),
            },
          },
        })
      );

      it('returns the created payment', async () => {
        const client = new PaymentClient(`http://localhost:8080`);
        const result = await client.createPayment({
          amount: 100.00,
          currency: 'BRL',
          orderId: 'order-456',
        });

        expect(result.id).toBeDefined();
        expect(result.status).toBeDefined();
      });
    });

    // ── Interaction: POST /payments — validation error ───────────────────
    describe('with an invalid payload', () => {
      beforeEach(() =>
        provider.addInteraction({
          state: 'the payment service rejects payloads with missing required fields',
          uponReceiving: 'a POST request with an invalid payment payload',
          withRequest: {
            method: 'POST',
            path: '/payments',
            headers: {
              'Content-Type': term({ generate: 'application/json', matcher: 'application/json.*' }),
            },
            body: {
              amount: like(100.00),
              // intentionally missing: currency and orderId
            },
          },
          willRespondWith: {
            status: 400,
            body: {
              error: like('Validation failed'),
            },
          },
        })
      );

      it('throws a validation error', async () => {
        const client = new PaymentClient(`http://localhost:8080`);
        await expect(
          client.createPayment({ amount: 100.00 } as any)
        ).rejects.toThrow();
      });
    });
  });
});
```

---

## .env.pact Template

```env
# Pact Broker configuration
# Fill in before publishing. Never commit real tokens to source control.
PACT_BROKER_URL=https://broker.mycompany.com
PACT_BROKER_TOKEN=your-token-here
```

---

## Matcher Quick Reference

| Use case | Matcher | Example |
|----------|---------|---------|
| Any string | `like('value')` | `like('abc')` |
| Any number (int or float) | `like(42)` | `like(0.0)` |
| Any boolean | `like(true)` | — |
| Any object with this shape | `like({ id: 'x', amount: 0 })` | — |
| Array with at least 1 item matching shape | `eachLike(item)` | `eachLike({ id: like('1') })` |
| Array with exactly N items | `eachLike(item, { min: N })` | — |
| Value matching regex | `term({ generate, matcher })` | `term({ generate: 'ACTIVE', matcher: 'ACTIVE\|INACTIVE' })` |
| UUID v4 | `term({ generate: '...', matcher: '[0-9a-f]{8}-[0-9a-f]{4}-4[0-9a-f]{3}-[89ab][0-9a-f]{3}-[0-9a-f]{12}' })` | — |
| ISO date | `term({ generate: '2024-01-15', matcher: '\\d{4}-\\d{2}-\\d{2}' })` | — |
| ISO datetime | `term({ generate: '2024-01-15T10:00:00Z', matcher: '\\d{4}-\\d{2}-\\d{2}T.*' })` | — |
| Bearer token | `term({ generate: 'Bearer abc123', matcher: 'Bearer .+' })` | — |
| Content-Type header | `term({ generate: 'application/json', matcher: 'application/json.*' })` | — |
| Integer specifically | `integer(42)` | — |
| Decimal specifically | `decimal(3.14)` | — |

---

## Common Errors and Fixes

**`Error: Interaction already defined` or `Duplicate interaction`**
→ Each interaction's `uponReceiving` string must be globally unique within the test file.
  Make them descriptive and specific.

**`Error: Port XXXX already in use`**
→ Another process or a previous test run is holding the port. Change `port` in the Pact
  constructor, or kill the process with `lsof -ti:8080 | xargs kill`.

**`Error: Body does not match` on provider verification**
→ The provider is returning a field with a type different from the matcher expectation, or
  is missing a field declared in the contract. Check the Pact Broker's diff view for details.

**Test hangs and never exits**
→ Add `--forceExit` to the Jest command. The Pact mock server HTTP server can prevent Jest
  from detecting that all async work is done.

**Contract JSON file is empty or not created**
→ `provider.finalize()` in `afterAll` is responsible for writing the file. Make sure it is
  not missing and that `afterAll` runs (no uncaught exception in `beforeAll`).

**Provider verification fails with `Pending pact`**
→ The contract was published but the provider has not yet added the consumer to their
  verification config. The provider team needs to add the consumer name to `pactBrokerConsumers`
  or equivalent in their build configuration.
