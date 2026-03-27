---
name: pact-contract-generator
description: >
  Automatically generates Pact Consumer-Driven Contract (CDC) tests by analyzing the consumer's
  existing HTTP client code, external OpenAPI/Swagger specs, or manual endpoint descriptions.
  Supports Node.js/TypeScript (@pact-foundation/pact) and Java/Kotlin (au.com.dius.pact).
  Produces ready-to-run test files, step-by-step execution instructions, and guides the developer
  through publishing to the Pact Broker via the company's internal CLI.
  Use this skill whenever the user mentions: contract testing, Pact, Pact Broker, CDC testing,
  consumer/provider tests, integration compatibility, reducing integration bugs, replacing E2E tests,
  or onboarding teams to contract testing. Also trigger when the user wants to test how their service
  integrates with another service's API. Never attempt to generate Pact tests without reading this
  skill first — the output quality depends entirely on following this workflow.
---

# Pact Contract Test Generator

This skill automates the generation of Pact Consumer-Driven Contract tests. It reads the consumer's
codebase to understand exactly which endpoints and fields are used, then produces idiomatic,
production-ready test files with correct matchers, provider states, and publishing instructions
tailored to the company's internal tooling.

---

## Core Concepts (internalize before generating)

### What is a Pact contract?
A Pact contract is a JSON file that captures the *minimum* interaction a consumer needs from a
provider: which endpoint, what request shape, and which response fields the consumer actually uses.
It is not a full API spec — it is a living agreement between two services.

### Consumer-first principle
The contract is always written from the **consumer's perspective**. Never include response fields
that the consumer doesn't use. Never assume what the provider returns — only describe what the
consumer needs. This is what makes contracts resilient to provider-side additions and refactors.

### Matchers over values
Hard-coded values make contracts brittle. Always use matchers so the contract validates *structure
and type*, not exact values. A contract that says `amount` must be a number is far more durable
than one that says `amount` must be `150.00`.

### Provider States
Every interaction must declare a provider state — a human-readable precondition string that tells
the provider team what data must exist for the test to be valid. Good provider states are specific:
`"a payment with id abc-123 exists and is APPROVED"` is better than `"payment exists"`.

---

## Step 1 — Discover the Stack

Scan the project root and infer the stack before doing anything else:

```
package.json present?              → Node.js / TypeScript
pom.xml present?                   → Java + Maven
build.gradle present?              → Java or Kotlin + Gradle
build.gradle.kts present?          → Kotlin + Gradle
*.kt files in src/?                → Kotlin (confirm build tool)
```

If the stack is ambiguous, ask: *"Is this a Node.js or Java/Kotlin project?"*

---

## Step 2 — Identify Consumer and Provider Names

These names are critical — they appear in the generated contract filename and in the Pact Broker.
They must be consistent across all teams. Always use **kebab-case** (e.g., `order-service`).

### Consumer name (the project being worked on)
Look in this order:
1. `package.json` → `name` field
2. `pom.xml` → `<artifactId>`
3. `build.gradle` → `rootProject.name`
4. Directory name as fallback

### Provider name (the service being called)
Look in this order:
1. Environment/config files (`.env`, `application.yml`, `application.properties`) for keys like:
   `PAYMENT_SERVICE_URL`, `services.payment.base-url`, `PROVIDER_BASE_URL`
2. HTTP client class or variable names: `PaymentClient`, `paymentServiceHttp`, `orderApi`
3. Feign client `@FeignClient(name = "...")` annotation
4. README or API documentation references
5. If not found: **ask the developer** — _"What is the name of the service you are calling?"_

---

## Step 3 — Discover Endpoints via Multi-Source Strategy

Use the following sources **in priority order**. Stop at the first source that yields sufficient
data. Multiple sources can complement each other.

### Source 1 (Preferred) — HTTP Client Code in the Consumer Project

This is the most reliable source because it reflects exactly what the consumer uses today.

**Patterns to scan — Node.js / TypeScript:**
```
axios.get / axios.post / axios.put / axios.patch / axios.delete
fetch( / node-fetch(
this.http.get / this.http.post  (Angular HttpClient)
httpClient.get / httpClient.post
<clientName>.get / <clientName>.post (named HTTP client instances)
```

**Patterns to scan — Java / Kotlin:**
```
restTemplate.getForObject / postForObject / exchange
webClient.get() / webClient.post()  (Spring WebFlux)
@FeignClient interface method signatures
okHttpClient.newCall(request).execute()
Retrofit @GET / @POST / @PUT annotations
```

For each HTTP call found, extract:
- HTTP method and path template (e.g., `GET /payments/{id}`)
- Path and query parameters
- Request body fields (from what is passed into the call)
- Response fields **actually accessed** after the call (e.g., `response.data.id`, `payment.status`)
- Error handling: which HTTP status codes are caught → these become separate interactions
- Whether an `Authorization` header is sent

### Source 2 (Supplementary) — External OpenAPI/Swagger Spec

If the project references the provider's OpenAPI spec anywhere (`.env`, `README`, config), fetch
it and use it to:
- Fill in missing field types not inferrable from the client code
- Discover enum values for `term()` matchers
- Identify error response schemas

**Important**: only generate tests for endpoints already identified in Source 1. The spec is
a reference, not a list of what to test.

### Source 3 (Fallback) — Developer Description

If Sources 1 and 2 are insufficient, ask the developer:

```
"I couldn't find clear HTTP calls to [provider-name] in the codebase.
Could you describe the endpoints your service uses?

Example format:
  - GET /payments/{id} → fields you use from the response: id, amount, status
  - POST /payments → request body: { amount, currency, orderId } → response fields you use: id, status"
```

---

## Step 4 — Build the Internal Endpoint Map

Construct this map before writing any code. This is the source of truth for generation.

```
endpoint_map = [
  {
    method: "GET",
    path: "/payments/{id}",
    pathParams: { id: "string" },
    queryParams: {},
    requestBody: null,
    requestHeaders: { Accept: "application/json" },
    requiresAuth: false,
    successStatus: 200,
    responseFieldsUsed: {
      id: "string",
      amount: "decimal",
      currency: "string (ISO 4217)",
      status: "enum: APPROVED | PENDING | REJECTED"
    },
    errorInteractions: [
      { status: 404, providerState: "no payment with id xyz-999 exists",
        body: { error: "string" } }
    ]
  },
  {
    method: "POST",
    path: "/payments",
    pathParams: {},
    requestBody: { amount: "decimal", currency: "string", orderId: "string" },
    requestHeaders: { "Content-Type": "application/json" },
    requiresAuth: false,
    successStatus: 201,
    responseFieldsUsed: { id: "string", status: "string" },
    errorInteractions: [
      { status: 400, providerState: "the payment service rejects invalid payloads",
        body: { error: "string" } }
    ]
  }
]
```

**Critical rule**: `responseFieldsUsed` must contain **only** fields the consumer code
explicitly reads or destructures. Never add fields "just in case." Fat contracts are the
#1 reason Pact adoption fails — they break whenever the provider makes any change.

---

## Step 5 — Load the Stack Reference File and Generate

Based on the stack from Step 1, read the **full** reference file before writing a single line of
code:

| Stack              | Reference File                        |
|--------------------|---------------------------------------|
| Node.js/TypeScript | `references/nodejs-typescript.md`     |
| Java + Maven       | `references/java-kotlin.md` § Maven   |
| Java + Gradle      | `references/java-kotlin.md` § Gradle  |
| Kotlin + Gradle    | `references/java-kotlin.md` § Kotlin  |

The reference files contain: exact dependency declarations, full test templates with correct
imports, complete matcher tables, configuration for publishing, and common errors with fixes.

---

## Step 6 — Output File Structure

Produce **all** files below. Never deliver partial output.

### Node.js / TypeScript
```
<project-root>/
├── src/
│   └── __tests__/
│       └── <provider-name>.pact.spec.ts    ← Main test file
└── .env.pact                                ← Broker credentials template
```

### Java / Kotlin
```
<project-root>/
├── src/
│   └── test/
│       └── java/ (or kotlin/)
│           └── contracts/
│               └── <ProviderName>ContractTest.java (or .kt)
└── pact-broker.properties                   ← Broker config template
```

---

## Step 7 — Execution and Publishing Instructions

Always include these as a numbered summary at the end of your output.

### 7.1 — Run the test (generates the Pact JSON file)

**Node.js:**
```bash
npm run test:pact
# or: npx jest --testPathPattern=pact.spec --forceExit
```

**Java/Kotlin (Gradle):**
```bash
./gradlew test --tests "*ContractTest*"
```

**Java (Maven):**
```bash
mvn test -Dtest="*ContractTest"
```

The Pact JSON file will be generated at:
- Node.js → `./pact/pacts/<consumer>-<provider>.json`
- Gradle  → `./build/pacts/<consumer>-<provider>.json`
- Maven   → `./target/pacts/<consumer>-<provider>.json`

**Confirm the file was created before proceeding.** If it is missing, something is wrong
with the test setup — do not attempt to publish an empty or non-existent contract.

### 7.2 — Publish via the internal CLI

```bash
# NOTE TO SKILL MAINTAINER: replace [[CLI_PUBLISH_COMMAND]] with the real internal CLI
# command before distributing this skill to development teams.
# The CLI is already available in the developer's PATH — no installation required.

[[CLI_PUBLISH_COMMAND]] <path-to-pact-file.json>

# Example (adjust to the actual CLI signature):
# company-cli pact publish ./pact/pacts/order-service-payment-service.json
```

### 7.3 — Confirm and notify

1. Open the Pact Broker UI — verify the contract appears with the correct consumer version
2. Share the contract URL with the provider team
3. The provider team must run their verification and report the result
4. **The contract is only useful once the provider verifies it — always close the loop**

---

## Non-Negotiable Generation Rules

1. **Always use matchers** — every field in `willRespondWith.body` must use a matcher.
   The only value that can be hard-coded is the HTTP status code.

2. **One interaction per scenario** — success and each error case are separate interactions
   with separate `providerState` strings.

3. **One test file per provider** — if the consumer calls two providers, generate two files.

4. **Use the real HTTP client** — the test must instantiate and call the existing client
   class/function, not make raw HTTP calls. This ensures the contract exercises the real
   integration code path.

5. **Provider states must be actionable** — the string must describe a concrete data condition
   the provider team can implement as a setup hook.
   Bad: `"payment exists"` | Good: `"a payment with id abc-123 exists in APPROVED status"`

6. **Always cover authentication** — if the consumer sends an `Authorization` header, include
   it in `withRequest.headers` using a regex matcher. Never include a real token value.

7. **Always cover error paths** — every 4xx the consumer handles (try/catch, `.catch()`) must
   have a corresponding Pact interaction. This is where most integration bugs live.

8. **Kebab-case names only** — consumer and provider names must be kebab-case in all files.

---

## Quality Checklist

Verify every item before delivering output:

- [ ] Stack detected correctly and matching reference file loaded
- [ ] Consumer name matches project identifier (kebab-case)
- [ ] Provider name is correct and consistent (kebab-case)
- [ ] One interaction per endpoint × scenario (success + each error)
- [ ] Every interaction has a specific, actionable `providerState`
- [ ] No hard-coded values in response body — only matchers
- [ ] All 4xx responses handled by the consumer are covered
- [ ] Authorization header modeled correctly if present in client code
- [ ] Test uses the real HTTP client class, not raw HTTP calls
- [ ] Generated Pact JSON output path is documented
- [ ] `[[CLI_PUBLISH_COMMAND]]` placeholder is present and clearly marked
- [ ] Developer is reminded to confirm Broker publication before notifying provider team
