# Reference: Java / Kotlin — au.com.dius.pact

## Table of Contents
- [Dependencies — Maven](#dependencies--maven)
- [Dependencies — Gradle (Groovy DSL)](#dependencies--gradle-groovy-dsl)
- [Dependencies — Gradle (Kotlin DSL)](#dependencies--gradle-kotlin-dsl)
- [Full Test Template — Java](#full-test-template--java)
- [Full Test Template — Kotlin](#full-test-template--kotlin)
- [Broker Configuration](#broker-configuration)
- [Matcher Quick Reference](#matcher-quick-reference)
- [Common Errors and Fixes](#common-errors-and-fixes)

---

## Dependencies — Maven

Add to `pom.xml`:

```xml
<dependencies>
  <dependency>
    <groupId>au.com.dius.pact.consumer</groupId>
    <artifactId>junit5</artifactId>
    <version>4.6.14</version>
    <scope>test</scope>
  </dependency>
</dependencies>

<build>
  <plugins>
    <!-- Required for publishing contracts to Pact Broker -->
    <plugin>
      <groupId>au.com.dius.pact.provider</groupId>
      <artifactId>maven</artifactId>
      <version>4.6.14</version>
      <configuration>
        <pactBrokerUrl>${env.PACT_BROKER_URL}</pactBrokerUrl>
        <pactBrokerToken>${env.PACT_BROKER_TOKEN}</pactBrokerToken>
        <projectVersion>${project.version}</projectVersion>
        <tags>
          <tag>${env.GIT_BRANCH}</tag>
        </tags>
      </configuration>
    </plugin>
  </plugins>
</build>
```

---

## Dependencies — Gradle (Groovy DSL)

Add to `build.gradle`:

```groovy
dependencies {
  testImplementation 'au.com.dius.pact.consumer:junit5:4.6.14'
}

// Pact publishing configuration
pact {
  publish {
    pactBrokerUrl = System.getenv('PACT_BROKER_URL') ?: ''
    pactBrokerToken = System.getenv('PACT_BROKER_TOKEN') ?: ''
    version = project.version
    tags = [System.getenv('GIT_BRANCH') ?: 'main']
    pactDirectory = 'build/pacts'
  }
}
```

---

## Dependencies — Gradle (Kotlin DSL)

Add to `build.gradle.kts`:

```kotlin
dependencies {
  testImplementation("au.com.dius.pact.consumer:junit5:4.6.14")
}

pact {
  publish {
    pactBrokerUrl = System.getenv("PACT_BROKER_URL") ?: ""
    pactBrokerToken = System.getenv("PACT_BROKER_TOKEN") ?: ""
    version = project.version.toString()
    tags = listOf(System.getenv("GIT_BRANCH") ?: "main")
    pactDirectory = "build/pacts"
  }
}
```

---

## Full Test Template — Java

Filename: `src/test/java/contracts/<ProviderName>ContractTest.java`

```java
package contracts;

import au.com.dius.pact.consumer.MockServer;
import au.com.dius.pact.consumer.dsl.PactDslWithProvider;
import au.com.dius.pact.consumer.junit5.PactConsumerTest;
import au.com.dius.pact.consumer.junit5.PactTestFor;
import au.com.dius.pact.core.model.RequestResponsePact;
import au.com.dius.pact.core.model.annotations.Pact;
import io.pactfoundation.consumer.dsl.LambdaDsl;
import org.junit.jupiter.api.Test;

import java.util.Map;

import static org.assertj.core.api.Assertions.assertThat;
import static org.assertj.core.api.Assertions.assertThatThrownBy;

/**
 * Consumer-driven contract tests for payment-service.
 *
 * Consumer: order-service  (← replace with actual consumer name)
 * Provider: payment-service (← replace with actual provider name)
 *
 * These tests define the minimum API surface that order-service requires
 * from payment-service. They are not a full API spec — only the interactions
 * that order-service actually uses are modeled here.
 */
@PactConsumerTest
@PactTestFor(providerName = "payment-service")   // ← kebab-case, must match Pact Broker
class PaymentServiceContractTest {

    // ─── Interaction: GET /payments/{id} — success ───────────────────────────
    // Each @Pact method defines one or more interactions and returns a RequestResponsePact.
    // The method name is referenced in @PactTestFor(pactMethod = "...") in the test methods.
    @Pact(consumer = "order-service")            // ← kebab-case, must match Pact Broker
    RequestResponsePact getPaymentExists(PactDslWithProvider builder) {
        return builder
            // providerState: a concrete, implementable data condition.
            // The provider team implements this as a setup hook before running verification.
            .given("a payment with id abc-123 exists and is in APPROVED status")
            .uponReceiving("a GET request for payment abc-123")
            .path("/payments/abc-123")
            .method("GET")
            .headers(Map.of("Accept", "application/json"))
            .willRespondWith()
            .status(200)
            .headers(Map.of("Content-Type", "application/json"))
            .body(LambdaDsl.newJsonBody(body -> {
                // RULE: include ONLY the fields order-service actually reads.
                // Use type matchers — never hard-coded values.
                body.stringType("id", "abc-123");        // any string
                body.decimalType("amount", 150.00);       // any decimal
                body.stringType("currency", "BRL");       // any string
                body.stringMatcher(
                    "status",
                    "APPROVED|PENDING|REJECTED",          // regex of valid enum values
                    "APPROVED"                            // example value
                );
            }).build())
            .toPact();
    }

    // ─── Interaction: GET /payments/{id} — not found ─────────────────────────
    @Pact(consumer = "order-service")
    RequestResponsePact getPaymentNotFound(PactDslWithProvider builder) {
        return builder
            .given("no payment with id xyz-999 exists")
            .uponReceiving("a GET request for a non-existent payment xyz-999")
            .path("/payments/xyz-999")
            .method("GET")
            .headers(Map.of("Accept", "application/json"))
            .willRespondWith()
            .status(404)
            .body(LambdaDsl.newJsonBody(body -> {
                body.stringType("error", "Payment not found");
            }).build())
            .toPact();
    }

    // ─── Interaction: POST /payments — success ───────────────────────────────
    @Pact(consumer = "order-service")
    RequestResponsePact createPayment(PactDslWithProvider builder) {
        return builder
            .given("the payment service is available and accepting requests")
            .uponReceiving("a POST request to create a payment")
            .path("/payments")
            .method("POST")
            .headers(Map.of(
                "Content-Type", "application/json",
                "Accept", "application/json"
            ))
            .body(LambdaDsl.newJsonBody(body -> {
                // Request body matchers: validate the consumer sends the correct shape,
                // not exact values (runtime values come from the consumer's actual data).
                body.decimalType("amount", 100.00);
                body.stringType("currency", "BRL");
                body.stringType("orderId", "order-456");
            }).build())
            .willRespondWith()
            .status(201)
            .body(LambdaDsl.newJsonBody(body -> {
                body.stringType("id", "new-payment-id");
                body.stringType("status", "PENDING");
            }).build())
            .toPact();
    }

    // ─── Interaction: POST /payments — validation error ──────────────────────
    @Pact(consumer = "order-service")
    RequestResponsePact createPaymentValidationError(PactDslWithProvider builder) {
        return builder
            .given("the payment service rejects payloads with missing required fields")
            .uponReceiving("a POST request with an invalid payment payload")
            .path("/payments")
            .method("POST")
            .headers(Map.of("Content-Type", "application/json"))
            .body(LambdaDsl.newJsonBody(body -> {
                body.decimalType("amount", 100.00);
                // intentionally missing: currency and orderId
            }).build())
            .willRespondWith()
            .status(400)
            .body(LambdaDsl.newJsonBody(body -> {
                body.stringType("error", "Validation failed");
            }).build())
            .toPact();
    }

    // ─── Tests ───────────────────────────────────────────────────────────────
    // Each @Test references one @Pact method via pactMethod.
    // Use the REAL client class — do not make raw HTTP calls here.

    @Test
    @PactTestFor(pactMethod = "getPaymentExists")
    void shouldGetExistingPayment(MockServer mockServer) {
        // Instantiate the real HTTP client, pointing to the Pact mock server URL
        PaymentClient client = new PaymentClient(mockServer.getUrl());
        Payment payment = client.getPayment("abc-123");

        assertThat(payment.getId()).isNotBlank();
        assertThat(payment.getAmount()).isPositive();
        assertThat(payment.getStatus()).matches("APPROVED|PENDING|REJECTED");
    }

    @Test
    @PactTestFor(pactMethod = "getPaymentNotFound")
    void shouldThrowWhenPaymentNotFound(MockServer mockServer) {
        PaymentClient client = new PaymentClient(mockServer.getUrl());
        assertThatThrownBy(() -> client.getPayment("xyz-999"))
            .isInstanceOf(PaymentNotFoundException.class);
    }

    @Test
    @PactTestFor(pactMethod = "createPayment")
    void shouldCreatePayment(MockServer mockServer) {
        PaymentClient client = new PaymentClient(mockServer.getUrl());
        CreatePaymentRequest request = new CreatePaymentRequest(100.00, "BRL", "order-456");
        Payment created = client.createPayment(request);

        assertThat(created.getId()).isNotBlank();
        assertThat(created.getStatus()).isNotBlank();
    }

    @Test
    @PactTestFor(pactMethod = "createPaymentValidationError")
    void shouldThrowOnValidationError(MockServer mockServer) {
        PaymentClient client = new PaymentClient(mockServer.getUrl());
        assertThatThrownBy(() ->
            client.createPayment(new CreatePaymentRequest(100.00, null, null))
        ).isInstanceOf(PaymentValidationException.class);
    }
}
```

---

## Full Test Template — Kotlin

Filename: `src/test/kotlin/contracts/<ProviderName>ContractTest.kt`

```kotlin
package contracts

import au.com.dius.pact.consumer.MockServer
import au.com.dius.pact.consumer.dsl.PactDslWithProvider
import au.com.dius.pact.consumer.junit5.PactConsumerTest
import au.com.dius.pact.consumer.junit5.PactTestFor
import au.com.dius.pact.core.model.RequestResponsePact
import au.com.dius.pact.core.model.annotations.Pact
import io.pactfoundation.consumer.dsl.LambdaDsl.newJsonBody
import org.assertj.core.api.Assertions.assertThat
import org.assertj.core.api.Assertions.assertThatThrownBy
import org.junit.jupiter.api.Test

@PactConsumerTest
@PactTestFor(providerName = "payment-service")   // ← kebab-case, must match Pact Broker
class PaymentServiceContractTest {

    @Pact(consumer = "order-service")
    fun getPaymentExists(builder: PactDslWithProvider): RequestResponsePact =
        builder
            .given("a payment with id abc-123 exists and is in APPROVED status")
            .uponReceiving("a GET request for payment abc-123")
            .path("/payments/abc-123")
            .method("GET")
            .headers(mapOf("Accept" to "application/json"))
            .willRespondWith()
            .status(200)
            .body(newJsonBody { body ->
                body.stringType("id", "abc-123")
                body.decimalType("amount", 150.00)
                body.stringType("currency", "BRL")
                body.stringMatcher("status", "APPROVED|PENDING|REJECTED", "APPROVED")
            }.build())
            .toPact()

    @Pact(consumer = "order-service")
    fun getPaymentNotFound(builder: PactDslWithProvider): RequestResponsePact =
        builder
            .given("no payment with id xyz-999 exists")
            .uponReceiving("a GET request for a non-existent payment xyz-999")
            .path("/payments/xyz-999")
            .method("GET")
            .willRespondWith()
            .status(404)
            .body(newJsonBody { body ->
                body.stringType("error", "Payment not found")
            }.build())
            .toPact()

    @Pact(consumer = "order-service")
    fun createPayment(builder: PactDslWithProvider): RequestResponsePact =
        builder
            .given("the payment service is available and accepting requests")
            .uponReceiving("a POST request to create a payment")
            .path("/payments")
            .method("POST")
            .headers(mapOf(
                "Content-Type" to "application/json",
                "Accept" to "application/json"
            ))
            .body(newJsonBody { body ->
                body.decimalType("amount", 100.00)
                body.stringType("currency", "BRL")
                body.stringType("orderId", "order-456")
            }.build())
            .willRespondWith()
            .status(201)
            .body(newJsonBody { body ->
                body.stringType("id", "new-payment-id")
                body.stringType("status", "PENDING")
            }.build())
            .toPact()

    @Test
    @PactTestFor(pactMethod = "getPaymentExists")
    fun `should get an existing payment`(mockServer: MockServer) {
        val client = PaymentClient(mockServer.url)
        val payment = client.getPayment("abc-123")

        assertThat(payment.id).isNotBlank()
        assertThat(payment.amount).isPositive()
    }

    @Test
    @PactTestFor(pactMethod = "getPaymentNotFound")
    fun `should throw when payment is not found`(mockServer: MockServer) {
        val client = PaymentClient(mockServer.url)
        assertThatThrownBy { client.getPayment("xyz-999") }
            .isInstanceOf(PaymentNotFoundException::class.java)
    }

    @Test
    @PactTestFor(pactMethod = "createPayment")
    fun `should create a payment successfully`(mockServer: MockServer) {
        val client = PaymentClient(mockServer.url)
        val result = client.createPayment(
            CreatePaymentRequest(amount = 100.00, currency = "BRL", orderId = "order-456")
        )

        assertThat(result.id).isNotBlank()
        assertThat(result.status).isNotBlank()
    }
}
```

---

## Broker Configuration

### `pact-broker.properties` (place at project root)
```properties
# Pact Broker connection
# Never commit real tokens to source control — use environment variables or secrets manager.
pactBrokerUrl=${PACT_BROKER_URL}
pactBrokerToken=${PACT_BROKER_TOKEN}
```

---

## Matcher Quick Reference

| Use case | Java/Kotlin DSL |
|----------|----------------|
| Any string | `body.stringType("field", "example")` |
| Any integer | `body.integerType("field", 42)` |
| Any decimal | `body.decimalType("field", 1.50)` |
| Any boolean | `body.booleanType("field", true)` |
| Regex / enum | `body.stringMatcher("field", "A\|B\|C", "A")` |
| UUID | `body.uuid("field")` |
| ISO date | `body.date("field", "yyyy-MM-dd")` |
| ISO datetime | `body.datetime("field", "yyyy-MM-dd'T'HH:mm:ss")` |
| ISO datetime with TZ | `body.datetime("field", "yyyy-MM-dd'T'HH:mm:ssZ")` |
| Nested object | `body.object("nested") { nested -> nested.stringType(...) }` |
| Array (min 1 item) | `body.minArrayLike("items", 1) { item -> item.stringType(...) }` |
| Array (exact N items) | `body.arrayContaining("items")` |
| Null value allowed | `body.or("field", PactDslJsonRootValue.stringType(), PactDslJsonRootValue.nullValue())` |
| Number type (int or float) | `body.numberType("field", 42)` |

---

## Common Errors and Fixes

**`@Pact method 'X' not found`**
→ The string in `@PactTestFor(pactMethod = "X")` must exactly match the `@Pact` method name.
  These are case-sensitive. Double-check spelling.

**`NullPointerException` when instantiating the client**
→ The HTTP client must accept the base URL as a constructor parameter. Hard-coded URLs in
  client classes will not point to the Pact mock server. Refactor the client to accept the URL.

**Contract not published after running `pactPublish` / `mvn pact:publish`**
→ Check that `PACT_BROKER_URL` and `PACT_BROKER_TOKEN` are set as environment variables before
  running the publish command. Gradle and Maven both read from environment, not from the
  `pact-broker.properties` file directly.

**`PactMismatchesException` during test**
→ The interaction's request matchers are too strict or the client is sending an unexpected header.
  Check the Pact log file (`build/reports/pact/...`) for the exact diff.

**`Unsupported class file major version` on Pact 4.6.x**
→ Pact 4.6.x requires Java 11+. If the project targets Java 8, use Pact 4.1.x and note that
  the DSL API differs slightly (use `PactDslJsonBody` directly instead of `LambdaDsl`).

**`No pacts found` when running provider verification**
→ The provider's build config must reference either the Pact Broker URL or the local pacts
  directory. Ensure `pactBrokerUrl` or `pactSource` is correctly configured in the provider's
  `@Provider` test or `build.gradle` pact block.

**`Interaction ... is not verified`**
→ The provider ran verification but the specific interaction failed. The provider team should
  look at the verification output in the Pact Broker for the exact mismatch detail. This is
  the expected workflow — the Pact Broker shows precisely what changed.
