---
name: design-patterns
description: Java 예시를 갖춘 일반적인 디자인 패턴 (Factory, Builder, Strategy, Observer, Decorator 등). 사용자가 "패턴 구현", "팩토리 사용", "전략 패턴" 또는 확장 가능한 컴포넌트를 설계할 때 사용하세요.
---

# 디자인 패턴 스킬

Java에서 일반적인 디자인 패턴에 대한 빠른 참조 가이드.

## 사용 시기
- 사용자가 특정 패턴 구현을 요청할 때
- 확장 가능하고 유연한 컴포넌트를 설계할 때
- 경직된 코드를 리팩토링할 때

## 빠른 참조: 언제 무엇을 사용할까

| 문제 | 패턴 | 사용 시기 |
|---------|---------|----------|
| 복잡한 객체 생성 | **Builder** | 많은 파라미터, 일부 선택적 |
| 클래스 지정 없이 객체 생성 | **Factory** | 타입이 런타임에 결정 |
| 다중 알고리즘, 런타임 교체 | **Strategy** | 컨텍스트에 따라 동작이 다름 |
| 클래스 변경 없이 동작 추가 | **Decorator** | 동적 구성이 필요 |
| 변경 사항을 여러 객체에 알림 | **Observer** | 일대다 의존성 |
| 호환되지 않는 인터페이스 변환 | **Adapter** | 레거시/서드파티 코드 통합 |

---

## 생성 패턴

### Builder
**문제:** 텔레스코핑 생성자, 많은 선택적 파라미터

```java
// ✅ Builder pattern
public class User {
    private final String name;  // required
    private final String email; // required
    private final int age;      // optional

    private User(Builder builder) {
        this.name = builder.name;
        this.email = builder.email;
        this.age = builder.age;
    }

    public static Builder builder(String name, String email) {
        return new Builder(name, email);
    }

    public static class Builder {
        private final String name;
        private final String email;
        private int age = 0;

        private Builder(String name, String email) {
            this.name = name;
            this.email = email;
        }

        public Builder age(int age) {
            this.age = age;
            return this;
        }

        public User build() {
            return new User(this);
        }
    }
}

// Usage
User user = User.builder("John", "john@example.com")
    .age(30)
    .build();
```

### Factory
**문제:** 구체적인 클래스를 미리 알지 못하고 객체 생성

```java
// ✅ Factory pattern
public interface Notification {
    void send(String message);
}

public class NotificationFactory {
    public static Notification create(String type) {
        return switch (type.toUpperCase()) {
            case "EMAIL" -> new EmailNotification();
            case "SMS" -> new SmsNotification();
            case "PUSH" -> new PushNotification();
            default -> throw new IllegalArgumentException("Unknown: " + type);
        };
    }
}

// Spring version - preferred
@Component
public class NotificationFactory {
    private final Map<String, NotificationSender> senders;

    public NotificationFactory(List<NotificationSender> senderList) {
        this.senders = senderList.stream()
            .collect(Collectors.toMap(
                NotificationSender::getType,
                Function.identity()
            ));
    }

    public NotificationSender get(String type) {
        return Optional.ofNullable(senders.get(type))
            .orElseThrow(() -> new IllegalArgumentException("Unknown: " + type));
    }
}
```

---

## 행동 패턴

### Strategy
**문제:** 동일한 연산에 대한 다중 알고리즘, 런타임에 선택

```java
// ✅ Strategy pattern
public interface PaymentStrategy {
    void pay(BigDecimal amount);
}

public class CreditCardPayment implements PaymentStrategy {
    private final String cardNumber;

    @Override
    public void pay(BigDecimal amount) {
        System.out.println("Paid " + amount + " with card");
    }
}

public class ShoppingCart {
    private PaymentStrategy paymentStrategy;

    public void setPaymentStrategy(PaymentStrategy strategy) {
        this.paymentStrategy = strategy;
    }

    public void checkout(BigDecimal total) {
        paymentStrategy.pay(total);
    }
}

// Usage
cart.setPaymentStrategy(new CreditCardPayment("4111..."));
cart.checkout(new BigDecimal("99.99"));

// Functional variant (Java 8+)
@FunctionalInterface
public interface PaymentStrategy {
    void pay(BigDecimal amount);
}

PaymentStrategy creditCard = amount -> System.out.println("Card: " + amount);
cart.setPaymentStrategy(creditCard);
```

### Observer
**문제:** 상태 변경 시 여러 객체에 알림

```java
// ✅ Spring Events (preferred)
public record OrderPlacedEvent(Order order) {}

@Service
public class OrderService {
    private final ApplicationEventPublisher eventPublisher;

    public void placeOrder(Order order) {
        saveOrder(order);
        eventPublisher.publishEvent(new OrderPlacedEvent(order));
    }
}

@Component
public class InventoryListener {
    @EventListener
    public void handleOrderPlaced(OrderPlacedEvent event) {
        // Reduce inventory
    }
}

@Component
public class EmailListener {
    @EventListener
    @Async
    public void handleOrderPlaced(OrderPlacedEvent event) {
        // Send email
    }
}
```

---

## 구조 패턴

### Decorator
**문제:** 클래스 수정 없이 동적으로 동작 추가

```java
// ✅ Decorator pattern
public interface Coffee {
    String getDescription();
    BigDecimal getCost();
}

public class SimpleCoffee implements Coffee {
    public String getDescription() { return "Coffee"; }
    public BigDecimal getCost() { return new BigDecimal("2.00"); }
}

public abstract class CoffeeDecorator implements Coffee {
    protected final Coffee coffee;
    public CoffeeDecorator(Coffee coffee) { this.coffee = coffee; }
}

public class MilkDecorator extends CoffeeDecorator {
    public MilkDecorator(Coffee coffee) { super(coffee); }

    public String getDescription() {
        return coffee.getDescription() + ", Milk";
    }

    public BigDecimal getCost() {
        return coffee.getCost().add(new BigDecimal("0.50"));
    }
}

// Usage
Coffee coffee = new SimpleCoffee();
coffee = new MilkDecorator(coffee);
coffee = new SugarDecorator(coffee);
```

### Adapter
**문제:** 호환되지 않는 인터페이스를 함께 작동하도록 만들기

```java
// ✅ Adapter pattern
public interface MediaPlayer {
    void play(String filename);
}

// Legacy code
public class LegacyAudioPlayer {
    public void playMp3(String filename) { /* ... */ }
}

// Adapter
public class Mp3PlayerAdapter implements MediaPlayer {
    private final LegacyAudioPlayer legacyPlayer = new LegacyAudioPlayer();

    @Override
    public void play(String filename) {
        legacyPlayer.playMp3(filename);
    }
}

// Usage
MediaPlayer player = new Mp3PlayerAdapter();
player.play("song.mp3");
```

---

## 패턴 선택 가이드

| 상황 | 패턴 |
|-----------|---------|
| 객체 생성이 복잡할 때 | Builder, Factory |
| 동적으로 기능을 추가해야 할 때 | Decorator |
| 알고리즘의 다중 구현이 필요할 때 | Strategy |
| 상태 변경에 반응해야 할 때 | Observer |
| 레거시 코드와 통합할 때 | Adapter |

## 피해야 할 안티패턴

| 안티패턴 | 문제 | 더 나은 접근 |
|--------------|---------|-----------------|
| Singleton 남용 | 전역 상태, 테스트 어려움 | 의존성 주입 |
| Factory 남발 | 과도한 설계 | 타입을 알면 단순 `new` 사용 |
| 깊은 Decorator 체인 | 디버깅 어려움 | 구성 활용, 체인 짧게 유지 |
