# Rate Limiter Gateway

A Spring Cloud Gateway service that enforces token-bucket rate limiting on API traffic, backed by Redis. Includes a browser-based dashboard for firing test traffic and verifying the limiter's behavior — including a refill-rate verifier that measures whether the bucket actually recovers tokens at the configured rate.

## How it works

```
Client → Gateway (:8080) → TokenBucketRateLimiterFilter → Redis (token state) → Backend API
```

Every request through `/api/**` is checked against a Redis-backed token bucket before being forwarded. If tokens are available, the request passes through (`200`) and a token is consumed; if the bucket is empty, the request is rejected (`429`) without reaching the backend.

## Stack

- **Java 21**, Spring Boot 3.2.0
- **Spring Cloud Gateway** (reactive, Netty-based routing and filters)
- **Redis** (Jedis client) for shared token bucket state
- **Gradle** (wrapper included)

## Project structure

```
src/main/java/com/example/RateLimiting/
├── config/
│   ├── GatewayConfig.java          # Route definitions + CORS
│   ├── RateLimiterProperties.java  # Binds rate-limiter.* config
│   └── RedisProperties.java        # Binds spring.redis.* config
├── controller/
│   └── StatusController.java       # /gateway/health, /gateway/rate-limit/status
├── filter/
│   └── TokenBucketRateLimiterFilter.java  # Gateway filter enforcing the limit
├── service/
│   ├── RateLimiterService.java         # Rate limiter interface
│   └── RedisTokenBucketService.java    # Token bucket logic against Redis
└── RateLimitingApplication.java
```

## Configuration

Set in `src/main/resources/application.properties`:

```properties
server.port=8080

spring.redis.host=localhost
spring.redis.port=6379
spring.redis.timeout=2000

rate-limiter.capacity=10
rate-limiter.refill-rate=5
rate-limiter.api-server-url=http://localhost:8081
rate-limiter.timeout=5000
```

- `capacity` — max tokens the bucket can hold (max burst size allowed)
- `refill-rate` — tokens added back per second
- `api-server-url` — the backend service that `/api/**` requests are proxied to once they pass the limiter

## Running locally

**1. Start Redis**

```bash
docker run -d --name redis -p 6379:6379 redis
```

**2. Start a backend on port 8081**

Anything that responds on the port set in `rate-limiter.api-server-url`. For local testing without a real backend, any simple HTTP server that returns 200 works.

**3. Start the gateway**

```bash
./gradlew bootRun
```

The gateway listens on `http://localhost:8080`. Check it's up:

```bash
curl http://localhost:8080/gateway/health
```

## Endpoints

| Endpoint | Description |
|---|---|
| `GET /api/**` | Proxied route, subject to rate limiting |
| `GET /gateway/health` | Health check |
| `GET /gateway/rate-limit/status` | Returns `{ clientId, capacity, availableTokens }` for the caller's IP |

## Testing with the dashboard

`rate-limiter-dashboard.html` is a standalone, dependency-free HTML file — no build step, no npm install. Open it directly in a browser.

**Enable CORS first**, since the dashboard runs on a different origin than the gateway. `GatewayConfig.java` includes a `CorsWebFilter` bean for this; if you removed it, add it back before testing:

```java
@Bean
public CorsWebFilter corsWebFilter() {
    CorsConfiguration corsConfig = new CorsConfiguration();
    corsConfig.setAllowedOrigins(java.util.List.of("*"));
    corsConfig.setAllowedMethods(java.util.List.of("GET", "POST", "PUT", "DELETE", "OPTIONS"));
    corsConfig.setAllowedHeaders(java.util.List.of("*"));

    UrlBasedCorsConfigurationSource source = new UrlBasedCorsConfigurationSource();
    source.registerCorsConfiguration("/**", corsConfig);
    return new CorsWebFilter(source);
}
```

### What the dashboard does

- **Fire requests** — send a single request or a configurable burst against `/api/test` (or any path you set)
- **Sequential vs. parallel burst** — sequential sends one request at a time; parallel fires them near-simultaneously to stress-test whether the token check-and-decrement in Redis is actually atomic
- **Burst verdict** — after a burst, compares requests allowed against configured capacity and flags a race condition if more got through than should have, with a visual timeline of request overlap
- **Refill rate verifier** — drains the bucket to zero, then samples `availableTokens` over time to plot the real recovery curve and compares the measured tokens/sec against your configured `rate-limiter.refill-rate`

No server or install required for the dashboard — it's a single `.html` file using vanilla JS and `fetch`.

## Notes

- Gradle wrapper is pinned to a version compatible with the Spring Boot 3.2.0 plugin. If you bump the Boot plugin version, check the [Spring Boot Gradle compatibility matrix](https://docs.spring.io/spring-boot/gradle-plugin/) before also bumping Gradle.
- The reactive stack (Spring Cloud Gateway) means standard `@RestController` blocking patterns don't apply in the filter chain — `TokenBucketRateLimiterFilter` and `StatusController` both return `Mono<T>`.
