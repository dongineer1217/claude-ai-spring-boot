---
name: jpa-patterns
description: JPA/Hibernate 패턴 및 일반적인 함정 (N+1, 지연 로딩, 트랜잭션, 쿼리). JPA 성능 문제, LazyInitializationException 또는 엔티티 관계 및 페칭 전략에 대해 묻는 경우 사용하세요.
---

# JPA 패턴 스킬

Spring 애플리케이션에서 JPA/Hibernate의 모범 사례와 일반적인 함정.

## 사용 시기
- 사용자가 "N+1 문제" / "쿼리가 너무 많음"을 언급할 때
- LazyInitializationException 오류
- 페칭 전략에 관한 질문 (EAGER vs LAZY)
- 트랜잭션 관리 문제
- 엔티티 관계 설계
- 쿼리 최적화

---

## 빠른 참조: 일반적인 문제

| 문제 | 증상 | 해결책 |
|---------|---------|----------|
| N+1 쿼리 | 많은 SELECT 문 | JOIN FETCH, @EntityGraph |
| LazyInitializationException | 트랜잭션 외부에서 오류 | Open Session in View, DTO 프로젝션, JOIN FETCH |
| 느린 쿼리 | 성능 문제 | 페이지네이션, 프로젝션, 인덱스 |
| 더티 체킹 오버헤드 | 느린 업데이트 | 읽기 전용 트랜잭션, DTO |
| 분실된 업데이트 | 동시 수정 | 낙관적 잠금 (@Version) |

---

## N+1 문제

> JPA 성능 킬러 1위

### 문제점

```java
// ❌ BAD: N+1 queries
@Entity
public class Author {
    @Id private Long id;
    private String name;

    @OneToMany(mappedBy = "author", fetch = FetchType.LAZY)
    private List<Book> books;
}

// This innocent code...
List<Author> authors = authorRepository.findAll();  // 1 query
for (Author author : authors) {
    System.out.println(author.getBooks().size());   // N queries!
}
// Result: 1 + N queries (if 100 authors = 101 queries)
```

### 해결책 1: JOIN FETCH (JPQL)

```java
// ✅ GOOD: Single query with JOIN FETCH
public interface AuthorRepository extends JpaRepository<Author, Long> {

    @Query("SELECT a FROM Author a JOIN FETCH a.books")
    List<Author> findAllWithBooks();
}

// Usage - single query
List<Author> authors = authorRepository.findAllWithBooks();
```

### 해결책 2: @EntityGraph

```java
// ✅ GOOD: EntityGraph for declarative fetching
public interface AuthorRepository extends JpaRepository<Author, Long> {

    @EntityGraph(attributePaths = {"books"})
    List<Author> findAll();

    // Or with named graph
    @EntityGraph(value = "Author.withBooks")
    List<Author> findAllWithBooks();
}

// Define named graph on entity
@Entity
@NamedEntityGraph(
    name = "Author.withBooks",
    attributeNodes = @NamedAttributeNode("books")
)
public class Author {
    // ...
}
```

### 해결책 3: 배치 페칭

```java
// ✅ GOOD: Batch fetching (Hibernate-specific)
@Entity
public class Author {

    @OneToMany(mappedBy = "author")
    @BatchSize(size = 25)  // Fetch 25 at a time
    private List<Book> books;
}

// Or globally in application.properties
spring.jpa.properties.hibernate.default_batch_fetch_size=25
```

### N+1 감지

```yaml
# Enable SQL logging to detect N+1
spring:
  jpa:
    show-sql: true
    properties:
      hibernate:
        format_sql: true

logging:
  level:
    org.hibernate.SQL: DEBUG
    org.hibernate.type.descriptor.sql.BasicBinder: TRACE
```

---

## 지연 로딩

### FetchType 기본 사항

```java
@Entity
public class Order {

    // LAZY: Load only when accessed (default for collections)
    @OneToMany(mappedBy = "order", fetch = FetchType.LAZY)
    private List<OrderItem> items;

    // EAGER: Always load immediately (default for @ManyToOne, @OneToOne)
    @ManyToOne(fetch = FetchType.EAGER)  // ⚠️ Usually bad
    private Customer customer;
}
```

### 모범 사례: 기본적으로 LAZY 사용

```java
// ✅ GOOD: Always use LAZY, fetch when needed
@Entity
public class Order {

    @ManyToOne(fetch = FetchType.LAZY)  // Override EAGER default
    private Customer customer;

    @OneToMany(mappedBy = "order", fetch = FetchType.LAZY)
    private List<OrderItem> items;
}
```

### LazyInitializationException

```java
// ❌ BAD: Accessing lazy field outside transaction
@Service
public class OrderService {

    public Order getOrder(Long id) {
        return orderRepository.findById(id).orElseThrow();
    }
}

// In controller (no transaction)
Order order = orderService.getOrder(1L);
order.getItems().size();  // 💥 LazyInitializationException!
```

### LazyInitializationException 해결책

**해결책 1: 쿼리에서 JOIN FETCH 사용**
```java
// ✅ Fetch needed associations in query
@Query("SELECT o FROM Order o JOIN FETCH o.items WHERE o.id = :id")
Optional<Order> findByIdWithItems(@Param("id") Long id);
```

**해결책 2: 서비스 메서드에 @Transactional 적용**
```java
// ✅ Keep transaction open while accessing
@Service
public class OrderService {

    @Transactional(readOnly = true)
    public OrderDTO getOrderWithItems(Long id) {
        Order order = orderRepository.findById(id).orElseThrow();
        // Access within transaction
        int itemCount = order.getItems().size();
