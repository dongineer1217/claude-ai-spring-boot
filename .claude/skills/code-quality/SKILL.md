---
name: code-quality
description: Java 종합 코드 리뷰 - 클린 코드 원칙, API 계약, null 안전성, 예외 처리, 성능. "코드 리뷰", "리팩토링", "API 확인" 또는 변경사항 병합 전에 사용하세요.
---

# 코드 품질 리뷰 스킬

클린 코드 원칙, API 설계, Java 모범 사례를 결합한 체계적인 코드 리뷰.

## 사용 시기
- "이 코드 리뷰해줘" / "코드 리뷰" / "이 PR 확인해줘"
- "리팩토링" / "이 코드 정리해줘" / "가독성 개선"
- "API 리뷰" / "엔드포인트 확인" / "REST 리뷰"
- PR 병합 전 또는 API 변경 사항 릴리즈 전

## 리뷰 전략

1. **빠른 스캔** - 의도 파악, 범위 식별
2. **체크리스트 통과** - 아래 관련 카테고리 적용
3. **요약** - 심각도별 발견 사항 나열 (심각 → 경미 → 양호)

---

## 클린 코드 원칙

### DRY - Don't Repeat Yourself

**위반:**
```java
// ❌ Duplicated validation logic
public void createUser(UserRequest req) {
    if (req.getEmail() == null || !req.getEmail().contains("@")) {
        throw new ValidationException("Invalid email");
    }
}

public void updateUser(UserRequest req) {
    if (req.getEmail() == null || !req.getEmail().contains("@")) {
        throw new ValidationException("Invalid email");
    }
}
```

**수정:**
```java
// ✅ Single source of truth
public class EmailValidator {
    public void validate(String email) {
        if (email == null || !email.contains("@")) {
            throw new ValidationException("Invalid email");
        }
    }
}
```

### KISS - Keep It Simple

**위반:**
```java
// ❌ Over-engineered
public interface UserFactory {
    User createUser();
}
public class ConcreteUserFactory implements UserFactory {
    public User createUser() { return new User(); }
}
```

**수정:**
```java
// ✅ Simple
public User createUser() { return new User(); }
```

### YAGNI - You Aren't Gonna Need It

**위반:**
```java
// ❌ Premature abstraction
public class ConfigurableUserServiceFactoryProvider { }
```

**수정:**
```java
// ✅ Implement when actually needed
public class UserService { }
```

---

## API 계약 리뷰

### HTTP 동사 의미론

| 동사 | 사용 목적 | 멱등성 | 안전성 |
|------|---------|------------|------|
| GET | 리소스 조회 | Yes | Yes |
| POST | 새 리소스 생성 | No | No |
| PUT | 전체 리소스 교체 | Yes | No |
| PATCH | 부분 업데이트 | No* | No |
| DELETE | 리소스 삭제 | Yes | No |

**일반적인 실수:**
```java
// ❌ POST for retrieval
@PostMapping("/users/search")
public List<User> search(@RequestBody SearchCriteria criteria) { }

// ✅ GET with query params
@GetMapping("/users")
public List<User> search(@RequestParam String name) { }

// ❌ GET for state change
@GetMapping("/users/{id}/activate")
public void activate(@PathVariable Long id) { }

// ✅ POST/PATCH for state change
@PostMapping("/users/{id}/activate")
public ResponseEntity<Void> activate(@PathVariable Long id) { }
```

### API 버전 관리

```java
// ✅ URL path versioning (recommended)
@RestController
@RequestMapping("/api/v1/users")
public class UserControllerV1 { }

// ❌ No versioning
@RequestMapping("/users")  // Breaking changes affect all clients
```

### 응답 상태 코드

| 코드 | 사용 경우 | 예시 |
|------|----------|---------|
| 200 OK | 성공적인 GET/PUT/PATCH | 리소스 조회 |
| 201 Created | 성공적인 POST | 새 리소스 생성 |
| 204 No Content | 성공적인 DELETE | 리소스 삭제 |
| 400 Bad Request | 유효성 검사 실패 | 잘못된 입력 |
| 404 Not Found | 리소스 미존재 | 사용자 없음 |
| 409 Conflict | 상태 충돌 | 이메일 중복 |
| 500 Server Error | 예상치 못한 오류 | 데이터베이스 다운 |

### DTO vs 엔티티 노출

```java
// ❌ Exposing JPA entity
@GetMapping("/{id}")
public User getUser(@PathVariable Long id) {
    return userRepository.findById(id).get();  // Exposes internals, N+1 risk
}

// ✅ Use DTO
@GetMapping("/{id}")
public UserResponse getUser(@PathVariable Long id) {
    return userService.findById(id);  // Returns DTO
}
```

---

## Java 코드 리뷰 체크리스트

### Null 안전성

**확인 사항:**
```java
// ❌ NPE risk
String name = user.getName().toUpperCase();

// ✅ Safe with Optional
String name = Optional.ofNullable(user.getName())
    .map(String::toUpperCase)
    .orElse("");

// ✅ Safe with early return
if (user.getName() == null) return "";
return user.getName().toUpperCase();
```

**플래그:**
- null 확인 없는 연쇄 호출
- `isPresent()` 없는 `Optional.get()`
- `Optional` 또는 빈 컬렉션 대신 `null` 반환
- public API에 `@Nullable`/`@NonNull` 누락

### 예외 처리

**확인 사항:**
```java
// ❌ Swallowing exceptions
try {
    process();
} catch (Exception e) { }  // Silent failure

// ❌ Losing stack trace
catch (IOException e) {
    throw new RuntimeException(e.getMessage());  // Lost context
}

// ✅ Proper handling
catch (IOException e) {
    log.error("Failed to process file: {}", filename, e);
    throw new ProcessingException("File processing failed", e);
}
```

**플래그:**
- 빈 catch 블록
- `Exception` 또는 `Throwable` 캐치 (너무 광범위)
- 예외 미로깅
- 원래 원인 없이 새 예외 생성

### 리소스 관리

**확인 사항:**
```java
// ❌ Resource leak
FileInputStream fis = new FileInputStream(file);
String content = read(fis);
fis.close();  // Won't execute if read() throws

// ✅ Try-with-resources
try (FileInputStream fis = new FileInputStream(file)) {
    return read(fis);
}  // Auto-closed
```

### 트랜잭션 경계

**확인 사항:**
```java
// ❌ Missing transaction
public void createUser(UserRequest request) {
    User user = new User();
    userRepository.save(user);
    roleRepository.save(new Role(user));  // Two separate transactions
}

// ✅ Proper transaction
@Transactional
public void createUser(UserRequest request) {
    User user = new User();
    userRepository.save(user);
    roleRepository.save(new Role(user));  // Single atomic transaction
}
```

### 명명 규칙

**좋음:**
```java
// ✅ Clear intent
public List<User> findActiveUsersByRole(String role) { }
public boolean isEmailValid(String email) { }
public void activateUser(Long userId) { }
```

**나쁨:**
```java
// ❌ Unclear
public List<User> get(String s) { }
public boolean check(String str) { }
public void doStuff(Long id) { }
```

### 성능

**확인 사항:**
```java
// ❌ N+1 query problem
List<User> users = userRepository.findAll();
for (User user : users) {
    List<Order> orders = orderRepository.findByUserId(user.getId());  // N queries
}

// ✅ Join fetch
@Query("SELECT u FROM User u LEFT JOIN FETCH u.orders")
List<User> findAllWithOrders();

// ❌ Loading all data
List<User> allUsers = userRepository.findAll();  // Could be millions

// ✅ Pagination
Page<User> users = userRepository.findAll(PageRequest.of(0, 20));
```

---

## 리뷰 출력 형식

```markdown
## Code Review: [Component/Feature Name]

### Critical Issues
- **Null safety violation** (UserService.java:42) - `user.getName().toUpperCase()` can NPE. Use Optional or null check.
- **Resource leak** (FileHandler.java:15) - FileInputStream not closed. Use try-with-resources.

### Important Improvements
- **API design** - POST used for idempotent update (UserController.java:28). Use PUT instead.
- **Transaction missing** - Multi-step operation needs @Transactional (OrderService.java:56).
- **N+1 query** - Loop fetches orders individually (line 89). Use JOIN FETCH.

### Code Smells
- **Long method** - extractUserData() is 80 lines. Consider extracting sub-methods.
- **Magic number** - Use named constant instead of `86400` (line 123).
- **Inconsistent naming** - Mix of camelCase and snake_case in variables.

### Good Practices Observed
- ✅ Constructor injection used throughout
- ✅ DTOs properly separate from entities
- ✅ Comprehensive validation on all endpoints
- ✅ Good test coverage (87%)
```

---

## 빠른 참조 플래그

| 카테고리 | 위험 신호 |
|----------|-----------|
| **Null 안전성** | 연쇄 호출, Optional.get(), null 반환 |
| **예외** | 빈 catch, 광범위한 catch, 스택 추적 손실 |
| **리소스** | 수동 close(), try-with-resources 누락 |
| **API 설계** | 잘못된 HTTP 동사, 버전 관리 없음, 엔티티 노출 |
| **트랜잭션** | @Transactional 없는 다단계 쓰기 |
| **성능** | N+1 쿼리, 전체 데이터 로딩, 인덱스 누락 |
| **클린 코드** | 코드 중복, 매직 넘버, 불명확한 이름 |

---

## 심각도 수준

- **Critical (심각)** - 보안, 데이터 손실, 크래시 위험 → 병합 전 반드시 수정
- **Important (중요)** - 성능, 유지보수성, 정확성 → 수정 권장
- **Code Smell (코드 스멜)** - 스타일, 복잡도, 경미한 이슈 → 있으면 좋음
- **Good (양호)** - 좋은 관행을 강화하기 위한 긍정적 피드백
