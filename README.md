# Hepsijet Integration

A Java client library for the **Hepsijet** cargo REST API. It wraps the shipping operations (creating and cancelling deliveries, labels, tracking, end-of-day reports and address lookups) in typed request and response classes.

## Supported operations

All methods are on `HepsijetClient`. Every call except `getToken` takes the token it returns.

| Area | Methods |
| --- | --- |
| Authentication | `getToken` |
| Deliveries | `sendDeliveryOrderEnhanced`, `deleteDeliveryOrder`, `deliveryUpdate`, `updateDeliveryDesi` |
| Delivery advances | `sendDeliveryAdvance`, `deleteDeliveryAdvance` |
| Labels and barcodes | `barcodesLabel`, `generateZplBarcode` |
| Tracking | `getDeliveryTracking`, `track` |
| Reports | `getEndOfTheDay` |
| Scheduling | `findAvailableDeliveryDates` |
| Address data | `cities`, `towns`, `districts` |

## Tech stack

- Java (Maven project, compiled for Java 1.7)
- OkHttp 3 for HTTP
- Jackson for JSON
- Lombok
- log4j
- JUnit for tests

## Configuration

Endpoint URLs are read from properties files in `src/main/resources`:

- `hepsijet-live.properties`: production (`https://integration.hepsijet.com`)
- `hepsijet-test.properties`: test environment (`https://integration-apitest.hepsijet.com`)

You need your own Hepsijet API account to call these endpoints.

## Usage

```java
HepsijetClient client = new HepsijetClient();

HepsijetToken token = client.getToken("username", "password");
String accessToken = token.getData().getToken();

Cities cities = client.cities(accessToken);
```

`src/test/java/.../HepsijetClientTest.java` has an example call for each operation.

## Build

The `pom.xml` targets Java 1.7, so use JDK 8–19 (JDK 20 and later can't compile for that target).

```bash
mvn clean install -DskipTests
```

## Project structure

```
src/main/java/tr/com/agem/hepsijet/
├── controller/   # HepsijetClient (API calls) and Config (properties loading)
├── enums/        # Status, delivery type and other API enums
├── requests/     # Request DTOs, one package per operation
└── responses/    # Response DTOs, one package per operation
```
