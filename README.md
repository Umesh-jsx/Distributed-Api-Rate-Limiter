# Distributed API Rate Limiter — Spring Boot

A production-grade **Distributed API Rate Limiting** system built with Spring Boot 3.2,
Embedded Redis, and a **Sliding Window Counter** algorithm. Runs completely
**out of the box in Eclipse** — no external Redis installation required.

---

## Tech Stack

| Layer          | Technology                                |
|----------------|-------------------------------------------|
| Framework      | Spring Boot 3.2.5, Java 17                |
| Rate Limiting  | Sliding Window Counter (Redis ZSET)       |
| Cache/State    | Embedded Redis (auto-started on port 6370)|
| Persistence    | Spring Data JPA + H2 (in-memory)          |
| Security       | Spring Security + API Key authentication  |
| Docs           | SpringDoc OpenAPI 2.5 (Swagger UI)        |
| Metrics        | Micrometer + Actuator + Prometheus        |
| Build          | Maven                                     |

---

## How to Run in Eclipse

### Prerequisites
- Java 17+ installed
- Eclipse IDE with Maven support (m2e plugin)

### Steps

1. **Import project**
   - File → Import → Existing Maven Projects
   - Browse to the extracted folder → Finish

2. **Wait for dependencies** to download (check Progress view)

3. **Run the application**
   - Right-click `RateLimiterApplication.java`
   - Run As → Java Application

4. **Access the app**
   - Swagger UI : http://localhost:8080/swagger-ui.html
   - H2 Console : http://localhost:8080/h2-console (JDBC URL: `jdbc:h2:mem:ratelimiterdb`)
   - Actuator   : http://localhost:8080/actuator/health

> **No Redis installation needed!** An embedded Redis instance starts automatically on port 6370.

---

## Demo API Keys (seeded on startup)

| API Key                    | Owner    | Type     | Limit         |
|---------------------------|----------|----------|---------------|
| `USER-API-KEY-001`         | Alice    | Standard | 100 req/min   |
| `USER-API-KEY-002`         | Bob      | Standard | 100 req/min   |
| `PREMIUM-API-KEY-001`      | Carol    | Premium  | 500 req/min   |
| `ADMIN-API-KEY-001`        | Admin    | Admin    | 100 req/min   |
| `INTERNAL-SERVICE-KEY-001` | Internal | Whitelist| Unlimited     |

---

## API Endpoints

### Protected Business Endpoints
```
GET  /api/products          → List products      (100 req/min)
GET  /api/products/{id}     → Get product by ID
POST /api/orders            → Place order        (20 req/min)
GET  /api/orders/{orderId}  → Get order status
```

### Rate Limit Config (Admin)
```
GET    /rate-limit/config           → List all policies
GET    /rate-limit/config/{id}      → Get policy
POST   /rate-limit/config           → Create policy
PUT    /rate-limit/config/{id}      → Update policy
DELETE /rate-limit/config/{id}      → Delete policy
DELETE /rate-limit/config/reset/{apiKey} → Reset counters for key
```

### Monitoring
```
GET /rate-limit/status/usage/{apiKey}    → Current request count
GET /rate-limit/status/rejected/{apiKey} → Rejected request logs
GET /rate-limit/status/health            → Redis + app health
GET /actuator/metrics                    → All Micrometer metrics
GET /actuator/prometheus                 → Prometheus scrape endpoint
```

---

## Rate Limit Headers

Every response includes:

| Header                | Description                           |
|-----------------------|---------------------------------------|
| `X-RateLimit-Limit`   | Maximum requests allowed in window    |
| `X-RateLimit-Remaining`| Requests remaining in current window  |
| `X-RateLimit-Reset`   | Unix epoch when the window resets     |

When exceeded — **HTTP 429 Too Many Requests**:
```json
{
  "success": false,
  "message": "Rate limit exceeded. Try again after 1234567890 seconds.",
  "timestamp": "2024-01-15T10:30:00"
}
```

---

## Architecture

```
Request
  │
  ▼
RateLimitFilter (OncePerRequestFilter)
  │  ├─ Extracts X-API-Key header
  │  ├─ Checks whitelist
  │  ├─ Resolves effective policy (endpoint + tier)
  │  ├─ Calls RateLimitService → Redis ZSET operations
  │  ├─ Sets X-RateLimit-* headers
  │  └─ Returns 429 if exceeded
  │
  ▼
ApiKeyAuthFilter (OncePerRequestFilter)
  │  └─ Validates key → sets SecurityContext
  │
  ▼
Controller → Service → Repository
```

### Sliding Window Algorithm (Redis ZSET)
```
For each request:
  1. Remove all ZSET members with score < (now - windowMs)
  2. Count remaining members
  3. If count >= limit → REJECT (HTTP 429)
  4. Add new member: score=nowMillis, member=nowMillis:nanoTime
  5. Set key expiry = windowSeconds + 1
```

Benefits: no burst at window boundaries, atomic per-key, works across instances.

### Redis Key Pattern
```
rate_limit:apikey:{apiKey}         → Sliding window ZSET
rate_limit:endpoint:{path}:{bucket} → Endpoint analytics counter
```

---

## Configuration (application.properties)

```properties
# Default limits (overridden by policies in DB)
rate.limiter.default.limit=100
rate.limiter.default.window-seconds=60

# Whitelisted keys (comma-separated)
rate.limiter.whitelist.api-keys=INTERNAL-SERVICE-KEY-001

# Premium multiplier
rate.limiter.premium.multiplier=5
```

---

## Redis Fallback

If Redis becomes unavailable, the system automatically falls back to
an **in-memory counter** (single-node only). A warning is logged:
```
WARN - Redis unavailable — using in-memory fallback for key=...
```

---

## Project Structure

```
src/main/java/com/ratelimiter/
├── RateLimiterApplication.java
├── config/
│   ├── EmbeddedRedisConfig.java     ← auto-starts Redis
│   ├── RedisConfig.java             ← Lettuce + RedisTemplate
│   ├── SecurityConfig.java          ← API key security
│   ├── RateLimitConfig.java         ← config properties
│   ├── OpenApiConfig.java           ← Swagger setup
│   └── DataInitializer.java         ← demo data seeding
├── controller/
│   ├── ProductController.java
│   ├── OrderController.java
│   ├── RateLimitConfigController.java
│   └── RateLimitStatusController.java
├── service/
│   ├── RateLimitService.java (interface)
│   ├── PolicyService.java    (interface)
│   └── impl/
│       ├── RateLimitServiceImpl.java
│       └── PolicyServiceImpl.java
├── repository/
│   ├── RedisRateLimitRepository.java ← core Redis ZSET operations
│   ├── ApiKeyRepository.java
│   ├── RateLimitPolicyRepository.java
│   └── RejectedRequestLogRepository.java
├── filter/
│   ├── RateLimitFilter.java          ← main interceptor
│   └── ApiKeyAuthFilter.java         ← auth
├── entity/
│   ├── ApiKeyEntity.java
│   ├── RateLimitPolicy.java
│   └── RejectedRequestLog.java
├── dto/
│   ├── RateLimitResult.java
│   ├── PolicyRequest.java
│   └── ApiResponse.java
├── exception/
│   ├── GlobalExceptionHandler.java
│   └── ResourceNotFoundException.java
└── metrics/
    └── RateLimitMetrics.java
```

---

## Testing Rate Limits Quickly

Use Swagger UI or the Postman collection. To trigger a 429:
1. Set the limit to 3 requests/min via POST `/rate-limit/config`
2. Hit GET `/api/products` four times with the same API key
3. 4th request returns HTTP 429

Or use cURL:
```bash
# Normal request
curl -H "X-API-Key: USER-API-KEY-001" http://localhost:8080/api/products

# Check headers
curl -v -H "X-API-Key: USER-API-KEY-001" http://localhost:8080/api/products 2>&1 | grep "X-Rate"
```
