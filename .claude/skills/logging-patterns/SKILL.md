---
name: logging-patterns
description: SLF4J, 구조화 로깅 (JSON), 요청 추적을 위한 MDC를 사용한 Java 로깅 모범 사례. Claude Code 디버깅을 위한 AI 친화적 로그 형식 포함. 로깅, 애플리케이션 흐름 디버깅, 로그 분석에 대해 묻는 경우 사용하세요.
---

# 로깅 패턴 스킬

구조화된 AI 파싱 가능한 형식에 중점을 둔 Java 애플리케이션을 위한 효과적인 로깅.

## 사용 시기
- 사용자가 "로깅 추가" / "로그 개선" / "디버깅"을 말할 때
- 로그에서 애플리케이션 흐름 분석
- 구조화 로깅 (JSON) 설정
- 상관관계 ID를 사용한 요청 추적
- AI/Claude Code가 애플리케이션 동작을 분석해야 할 때

---

## AI 친화적 로깅

> **핵심 인사이트:** JSON 로그는 AI 분석에 더 적합합니다 - 빠른 파싱, 적은 토큰, 직접 필드 접근.

### AI/Claude Code에 JSON이 좋은 이유

```
# Text format - AI must "interpret" the string
2026-01-29 10:15:30 INFO OrderService - Order 12345 created for user-789, total: 99.99

# JSON format - AI extracts fields directly
{"timestamp":"2026-01-29T10:15:30Z","level":"INFO","orderId":12345,"userId":"user-789","total":99.99}
```

| 측면 | 텍스트 | JSON |
|--------|------|------|
| 파싱 | 정규식/해석 | 직접 필드 접근 |
| 토큰 사용 | 높음 (반복 패턴) | 낮음 (구조화됨) |
| 오류 추출 | 스택 추적 텍스트 파싱 | `exception` 필드 |
| 필터링 | grep 패턴 | `jq` 쿼리 |

### AI 지원 개발을 위한 권장 설정

```yaml
# application.yml - JSON by default
logging:
  structured:
    format:
      console: logstash  # Spring Boot 3.4+

# When YOU need to read logs manually:
# Option 1: Use jq
# tail -f app.log | jq .

# Option 2: Switch profile temporarily
# java -jar app.jar --spring.profiles.active=human-logs
```

### AI 분석에 최적화된 로그 형식

```json
{
  "timestamp": "2026-01-29T10:15:30.123Z",
  "level": "INFO",
  "logger": "com.example.OrderService",
  "message": "Order created",
  "requestId": "req-abc123",
  "traceId": "trace-xyz",
  "orderId": 12345,
  "userId": "user-789",
  "duration_ms": 45,
  "step": "payment_completed"
}
```

**AI 디버깅을 위한 핵심 필드:**
- `requestId` - 동일한 요청의 모든 로그 그룹화
- `step` - 흐름을 통한 진행 상황 추적
- `duration_ms` - 느린 작업 식별
- `level` - 오류 빠른 필터링

### AI/Claude Code로 로그 읽기

AI에게 로그 분석을 요청할 때:

```bash
# Get recent errors
cat app.log | jq 'select(.level == "ERROR")' | tail -20

# Follow specific request
cat app.log | jq 'select(.requestId == "req-abc123")'

# Find slow operations
cat app.log | jq 'select(.duration_ms > 1000)'
```

AI는 다음을 수행할 수 있습니다:
1. JSON 직접 파싱 (추측 불필요)
2. requestId를 통한 요청 흐름 추적
3. 오류가 발생한 정확한 위치 식별
4. 단계 간 타이밍 측정

---

## 빠른 설정 (Spring Boot 3.4+)

### 네이티브 구조화 로깅

Spring Boot 3.4+는 내장 지원 - 추가 의존성 불필요!

```yaml
# application.yml
logging:
  structured:
    format:
      console: logstash    # or "ecs" for Elastic Common Schema

# Supported formats: logstash, ecs, gelf
```

### 프로파일 기반 전환

```yaml
# application.yml (default - JSON for AI/prod)
spring:
  profiles:
    default: json-logs

---
spring:
  config:
    activate:
      on-profile: json-logs
logging:
  structured:
    format:
      console: logstash

---
spring:
  config:
    activate:
      on-profile: human-logs
# No structured format = human-readable default
logging:
  pattern:
    console: "%d{HH:mm:ss.SSS} %-5level [%thread] %logger{36} - %msg%n"
```

**사용법:**
```bash
# Default: JSON (for AI, CI/CD, production)
./mvnw spring-boot:run

# Human-readable when needed
./mvnw spring-boot:run -Dspring.profiles.active=human-logs
```

---

## Spring Boot < 3.4 설정

### Logstash Logback Encoder

**pom.xml:**
```xml
<dependency>
    <groupId>net.logstash.logback</groupId>
    <artifactId>logstash-logback-encoder</artifactId>
    <version>7.4</version>
</dependency>
```

**logback-spring.xml:**
```xml
<?xml version="1.0" encoding="UTF-8"?>
<configuration>

    <!-- JSON (default) -->
    <springProfile name="!human-logs">
        <appender name="JSON" class="ch.qos.logback.core.ConsoleAppender">
            <encoder class="net.logstash.logback.encoder.LogstashEncoder">
                <includeMdcKeyName>requestId</includeMdcKeyName>
                <includeMdcKeyName>userId</includeMdcKeyName>
            </encoder>
        </appender>
        <root level="INFO">
            <appender-ref ref="JSON"/>
        </root>
    </springProfile>

    <!-- Human-readable (optional) -->
    <springProfile name="human-logs">
        <appender name="CONSOLE" class="ch.qos.logback.core.ConsoleAppender">
            <encoder>
                <pattern>%d{HH:mm:ss.SSS} %-5level [%thread] %logger{36} - %msg%n</pattern>
            </encoder>
        </appender>
        <root level="INFO">
            <appender-ref ref="CONSOLE"/>
        </root>
    </springProfile>

</configuration>
```

### 커스텀 필드 추가 (Logstash Encoder)

```java
import static net.logstash.logback.argument.StructuredArguments.kv;

// Fields appear as separate JSON keys
log.info("Order created",
    kv("orderId", order.getId()),
    kv("userId", user.getId()),
    kv("total", order.getTotal()),
    kv("step", "order_created")
);

// Output:
// {"message":"Order created","orderId":123,"userId":"u-456","total":99.99,"step":"order_created"}
```

---

## SLF4J 기본 사항

### Logger 선언

```java
import org.slf4j.Logger;
import org.slf4j.LoggerFactory;

@Service
public class OrderService {
    private static final Logger log = LoggerFactory.getLogger(OrderService.class);

    // use `log` directly for logging
}
```

### 파라미터화 로깅

```java
// ✅ GOOD: Evaluated only if level enabled
log.debug("Processing order {} for user {}", orderId, userId);

// ❌ BAD: Always concatenates
log.debug("Processing order " + orderId + " for user " + userId);

// ✅ For expensive operations
if (log.isDebugEnabled()) {
