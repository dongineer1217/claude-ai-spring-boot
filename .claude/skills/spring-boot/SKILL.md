---
name: spring-boot
description: Spring Boot 3.x 개발 - REST API, JPA, Security, Testing, 클라우드 네이티브 패턴. Spring Boot로 엔터프라이즈 Java 애플리케이션을 구축할 때 사용하세요.
metadata:
  version: "2.0.0"
  domain: backend
  triggers: Spring Boot, Spring Framework, Spring Security, Spring Data JPA, Spring WebFlux, Java REST API, Microservices Java
  role: specialist
  scope: implementation
  output-format: code
---

# Spring Boot 스킬

클린 아키텍처와 프로덕션 준비 코드에 중점을 둔 엔터프라이즈 Spring Boot 3.x 개발.

## 핵심 워크플로우

1. **분석** - 요구사항 파악, 서비스 경계, API, 데이터 모델 식별
2. **설계** - 아키텍처 계획, 코딩 전 설계 확인
3. **구현** - 생성자 주입 및 계층 아키텍처로 빌드
4. **보안** - Spring Security, OAuth2, 메서드 보안 추가; 테스트 통과 확인
5. **테스트** - 단위, 통합 테스트 작성; `./mvnw test` 실행 후 모두 통과 확인
6. **배포** - Actuator를 통한 헬스체크 설정; `/actuator/health`가 UP 반환 확인

## 빠른 시작 템플릿

### 엔티티
```java
@Entity
@Table(name = "products")
public class Product {
    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    @NotBlank
    private String name;

    @DecimalMin("0.0")
    private BigDecimal price;

    // Getters/Setters (no Lombok)
}
```

### 리포지토리
```java
public interface ProductRepository extends JpaRepository<Product, Long> {
    List<Product> findByNameContainingIgnoreCase(String name);
}
```

### 서비스
```java
@Service
@Transactional(readOnly = true)
public class ProductService {
    private final ProductRepository repo;

    public ProductService(ProductRepository repo) {
        this.repo = repo;
    }

    public List<Product> search(String name) {
        return repo.findByNameContainingIgnoreCase(name);
    }

    @Transactional
    public Product create(ProductRequest request) {
        var product = new Product();
        product.setName(request.name());
        product.setPrice(request.price());
        return repo.save(product);
    }
}
```

### REST 컨트롤러
```java
@RestController
@RequestMapping("/api/v1/products")
@Validated
public class ProductController {
    private final ProductService service;

    public ProductController(ProductService service) {
        this.service = service;
    }

    @GetMapping
    public List<Product> search(@RequestParam(defaultValue = "") String name) {
        return service.search(name);
    }

    @PostMapping
    @ResponseStatus(HttpStatus.CREATED)
    public Product create(@Valid @RequestBody ProductRequest request) {
        return service.create(request);
    }
}
```

### DTO (Record)
```java
public record ProductRequest(
    @NotBlank String name,
    @DecimalMin("0.0") BigDecimal price
) {}
```

### 전역 예외 핸들러
```java
@RestControllerAdvice
public class GlobalExceptionHandler {
    @ExceptionHandler(MethodArgumentNotValidException.class)
    @ResponseStatus(HttpStatus.BAD_REQUEST)
    public Map<String, String> handleValidation(MethodArgumentNotValidException ex) {
        return ex.getBindingResult().getFieldErrors().stream()
            .collect(Collectors.toMap(FieldError::getField,
                    error -> error.getDefaultMessage() != null ? error.getDefaultMessage() : "Invalid"));
    }

    @ExceptionHandler(EntityNotFoundException.class)
    @ResponseStatus(HttpStatus.NOT_FOUND)
    public Map<String, String> handleNotFound(EntityNotFoundException ex) {
        return Map.of("error", ex.getMessage());
    }
}
```

### 테스트 슬라이스
```java
@WebMvcTest(ProductController.class)
class ProductControllerTest {
    @Autowired MockMvc mockMvc;
    @MockBean ProductService service;

    @Test
    void createProduct_validRequest_returns201() throws Exception {
        var product = new Product();
        product.setName("Widget");
        when(service.create(any())).thenReturn(product);

        mockMvc.perform(post("/api/v1/products")
                .contentType(MediaType.APPLICATION_JSON)
                .content("""{"name":"Widget","price":10.0}"""))
            .andExpect(status().isCreated())
            .andExpect(jsonPath("$.name").value("Widget"));
    }
}
```

## 참조 가이드

컨텍스트에 따라 상세 패턴을 로드하세요:

| 주제 | 참조 | 로드 시기 |
|-------|-----------|-------------|
| Web/REST | `references/web.md` | 컨트롤러, 유효성 검사, 예외 처리 |
| 데이터 접근 | `references/data.md` | JPA, 리포지토리, 트랜잭션, 쿼리 |
| 보안 | `references/security.md` | Spring Security 6, OAuth2, JWT, 인증 |
| 클라우드/설정 | `references/cloud.md` | Config 서버, 디스커버리, 복원력 |
| 테스팅 | `references/testing.md` | 단위, 통합, 슬라이스 테스트 |

## 제약 사항

### 반드시 할 것
- 생성자 주입 (필드 주입 금지)
- 모든 요청 바디에 `@Valid`
- 다단계 쓰기에 `@Transactional`
- 읽기에 `@Transactional(readOnly = true)`
- `@ConfigurationProperties`로 타입 안전 설정
- `@RestControllerAdvice`로 전역 예외 처리
- 시크릿 외부화 (환경 변수 사용, properties 파일에 저장 금지)

### 절대 하지 말 것
- 필드 주입 (필드에 `@Autowired`)
- 엔드포인트에서 입력 유효성 검사 생략
- 블로킹과 리액티브 코드 혼합
- application.properties에 시크릿 저장
- 더 이상 사용되지 않는 Spring Boot 2.x 패턴 사용
- URL, 자격 증명, 환경 값 하드코딩

## 아키텍처 패턴

**프로젝트 구조:**
```
src/main/java/pl/piomin/services/
├── controller/     # REST endpoints
├── service/        # Business logic
├── repository/     # Data access
├── model/          # Entities
├── dto/            # Request/Response DTOs
├── config/         # Configuration
└── exception/      # Custom exceptions + handler
```

**레이어링:**
- Controller → Service → Repository
- Controller: HTTP, 유효성 검사 처리
- Service: 비즈니스 로직, 트랜잭션 처리
- Repository: 데이터 영속성 처리

**클린 아키텍처 원칙:**
- 프레임워크와 독립적인 도메인 모델
- 유스케이스 중심 설계
- 의존성 역전 (인터페이스)
- 레이어 간 명확한 경계

## 일반적인 어노테이션

| 어노테이션 | 목적 |
|------------|---------|
| `@RestController` | REST 컨트롤러 (@Controller + @ResponseBody 결합) |
| `@Service` | 비즈니스 로직 컴포넌트 |
| `@Repository` | 데이터 접근 컴포넌트 |
| `@Transactional` | 트랜잭션 관리 |
| `@Valid` | 유효성 검사 트리거 |
| `@ConfigurationProperties` | 클래스에 프로퍼티 바인딩 |
| `@EnableMethodSecurity` | 메서드 보안 활성화 |

## 리액티브 WebFlux 엔드포인트

```java
@RestController
@RequestMapping("/api/v1/orders")
public class OrderController {
    private final OrderService orderService;

    public OrderController(OrderService orderService) {
        this.orderService = orderService;
    }

    @GetMapping("/{id}")
    public Mono<ResponseEntity<OrderDto>> getOrder(@PathVariable UUID id) {
        return orderService.findById(id)
                .map(ResponseEntity::ok)
                .defaultIfEmpty(ResponseEntity.notFound().build());
    }

    @PostMapping
    @ResponseStatus(HttpStatus.CREATED)
    public Mono<OrderDto> createOrder(@Valid @RequestBody CreateOrderRequest request) {
        return orderService.create(request);
    }
}
```

## Spring Security JWT

```java
@Configuration
@EnableMethodSecurity
public class SecurityConfig {
    @Bean
    public SecurityFilterChain filterChain(HttpSecurity http) throws Exception {
        return http
                .csrf(AbstractHttpConfigurer::disable)
                .sessionManagement(s -> s.sessionCreationPolicy(STATELESS))
                .authorizeHttpRequests(auth -> auth
                        .requestMatchers("/actuator/health").permitAll()
                        .anyRequest().authenticated())
                .oauth2ResourceServer(oauth2 -> oauth2.jwt(Customizer.withDefaults()))
                .build();
    }
}
```

## 지식 베이스

Spring Boot 3.x, Java 21, Spring WebFlux, Project Reactor, Spring Data JPA, Spring Security 6, OAuth2/JWT, Hibernate, R2DBC, Spring Cloud, Resilience4j, Micrometer, JUnit 5, TestContainers, Mockito, Maven/Gradle
