# 과제 테스트 명세서: "Odyssey" E-Commerce 플랫폼 API

## 목차
- [I. 기초 및 핵심 원칙](#i-기초-및-핵심-원칙)
- [II. 도메인 모델링 및 고급 데이터 영속성](#ii-도메인-모델링-및-고급-데이터-영속성)
- [III. 트랜잭션 무결성 및 동시성 제어](#iii-트랜잭션-무결성-및-동시성-제어)
- [IV. 분산 캐싱을 통한 성능 향상](#iv-분산-캐싱을-통한-성능-향상)
- [V. 현대적인 API 아키텍처와 비동기 워크플로우](#v-현대적인-api-아키텍처와-비동기-워크플로우)
- [VI. 운영 준비성: 보안 및 관찰 가능성](#vi-운영-준비성-보안-및-관찰-가능성)
- [VII. 품질 보증 및 고품질 테스트](#vii-품질-보증-및-고품질-테스트)
- [부록: API 엔드포인트 명세](#부록-api-엔드포인트-명세)

## I. 기초 및 핵심 원칙
본 섹션에서는 프로젝트의 기본 규칙을 수립하여 개발자가 견고하고 현대적이며 관례에 맞는 기반 위에서 시작할 수 있도록 보장합니다. 특히 Kotlin과 JPA 사이에서 발생할 수 있는 미묘하지만 중요한 마찰 지점을 명확히 다룹니다.

### 1.1. 프로젝트 개요 및 비전
본 과제의 목표는 "Odyssey"라는 이름의 확장 가능한 신규 E-커머스 플랫폼을 위한 핵심 백엔드 API를 구축하는 것입니다. 이 과제는 단순히 기능 완성을 넘어, 코드의 완성도, 성능에 대한 인식, 그리고 현대적인 모범 사례 준수 여부를 평가하는 데 중점을 둡니다. 평가는 구현의 품질, 코드의 명확성, 그리고 아키텍처 결정의 근거에 초점을 맞출 것입니다. 10시간이라는 제한된 시간 동안, 지원자는 요구사항을 분석하고, 핵심적인 기술적 과제를 해결하며, 완성도 높은 코드를 제출해야 합니다.

### 1.2. 기술 청사진 및 환경 설정
본 프로젝트는 지정된 기술 스택 및 버전을 준수해야 합니다. 개발 환경의 일관성을 보장하기 위해 Docker 및 Docker Compose를 사용한 로컬 개발 환경 구축을 의무화합니다. 아래는 MySQL과 Redis 구동을 위한 docker-compose.yml 예시입니다.

```yaml
version: '3.8'
services:
  mysql:
    image: mysql:8.0
    container_name: odyssey-mysql
    ports:
      - "3306:3306"
    environment:
      MYSQL_ROOT_PASSWORD: rootpassword
      MYSQL_DATABASE: odyssey_db
      MYSQL_USER: user
      MYSQL_PASSWORD: password
    volumes:
      - mysql-data:/var/lib/mysql

  redis:
    image: redis:7.0-alpine
    container_name: odyssey-redis
    ports:
      - "6379:6379"
    command: redis-server --appendonly yes
    volumes:
      - redis-data:/data

volumes:
  mysql-data:
  redis-data:
```
### 1.3. 개발 컨벤션 및 Kotlin-JPA 조화

#### 코드 스타일
일관된 Kotlin 코딩 스타일을 강제하기 위해 ktlint 사용을 의무화합니다. 빌드 프로세스(Maven 또는 Gradle)에는 반드시 ktlintCheck 태스크가 포함되어야 합니다. 이는 코드의 가독성을 높이고 협업의 효율성을 증진시키는 기본 요건입니다.

#### Kotlin/JPA 호환성
이 과제에서 마주할 첫 번째 중요한 허들은 Kotlin과 JPA의 호환성 문제입니다. JPA/Hibernate는 엔티티의 생명주기를 관리하고 지연 로딩(Lazy Loading)과 같은 기능을 활성화하기 위해 리플렉션과 런타임 프록시 생성에 크게 의존합니다. 반면, Kotlin의 클래스와 프로퍼티는 기본적으로    

final이므로, 이러한 Hibernate의 메커니즘과 충돌을 일으킵니다.   

이 문제를 해결하기 위해, 지원자는 kotlin-jpa와 kotlin-allopen 컴파일러 플러그인을 올바르게 설정해야 합니다. all-open 플러그인은 JPA 어노테이션(@Entity, @MappedSuperclass, @Embeddable)이 붙은 클래스와 그 멤버들을 open으로 만들어 상속 및 프록시 생성을 가능하게 합니다. kotlin-jpa 플러그인은 Hibernate가 엔티티 객체를 생성할 때 필요한 인자 없는 생성자(no-arg constructor)를 자동으로 생성해 줍니다.   

단순히 플러그인을 추가하는 것을 넘어, README.md 파일에 이 플러그인들이 왜 필요한지에 대한 설명을 간결하게 작성해야 합니다. 이는 지원자가 프레임워크의 표면적인 사용법을 넘어, ORM의 내부 동작 원리를 이해하고 있음을 증명하는 중요한 척도가 될 것입니다. 이 요구사항은 경험 많은 개발자라도 처음 Kotlin과 JPA를 함께 사용할 때 흔히 겪는 LazyInitializationException이나 프록시 관련 문제를 사전에 방지하고, 문제 해결 능력을 평가하기 위함입니다.

#### 표 1: 기술 및 컨벤션 스택

| 구성 요소 | 버전/표준 | 링크/참고 |
|-----------|-----------|-----------|
| Spring Boot | 3.4+ | 네이티브 구조화 로깅 등 최신 기능 활용 |
| Kotlin | 1.9.23+ | |
| Java | 21 (LTS) | |
| MySQL | 8.0+ | |
| Redis | 7.0+ | |
| 빌드 도구 | Maven 또는 Gradle | 지원자 선택 |
| 코드 스타일 | ktlint | [ktlint 문서](https://pinterest.github.io/ktlint/) |
| Kotlin 플러그인 | kotlin-jpa, kotlin-allopen | 필수 설정 항목 |
이 표는 기술적 요약 정보를 한눈에 제공하여 명확한 기대치를 설정하고, 필요한 환경에 대한 모호함을 제거하는 체크리스트 역할을 합니다.

## II. 도메인 모델링 및 고급 데이터 영속성
이 섹션은 설정 단계를 넘어 핵심 도메인으로 이동하며, 지원자의 JPA 전문성을 테스트하기 위해 고전적인 성능 병목 현상을 즉시 도입합니다.

### 2.1. 엔티티 아키텍처
아래에 명시된 JPA 엔티티들을 설계하고 구현해야 합니다.

- **User**: `id`, `username`, `password`, `email`, `role`
- **Product**: `id`, `name`, `description`, `price`. Review와 일대다(One-to-Many) 관계
- **ProductStock**: `id`, `productId` (일대일, One-to-One), `quantity`
- **Order**: `id`, `userId`, `orderDate`, `totalAmount`. OrderItem과 일대다(One-to-Many) 관계
- **OrderItem**: `id`, `orderId`, `productId`, `quantity`, `price`
- **Review**: `id`, `productId`, `userId`, `rating`, `comment`

제약 조건: 모든 @...ToMany 연관 관계는 기본적으로 FetchType.LAZY로 설정해야 합니다. 이는 의도치 않은 성능 저하를 방지하기 위한 모범 사례이며, 이어지는 N+1 문제 해결 과제의 기반이 됩니다.   

### 2.2. 과제: N+1 문제 해결
컨텍스트: N+1 쿼리 문제는 ORM 기반 애플리케이션에서 흔히 발생하는 심각한 성능 저하의 원인입니다. 부모 엔티티 목록을 조회하는 쿼리 하나(1) 이후, 각 부모 엔티티에 대해 연관된 자식 컬렉션을 조회하기 위해 N개의 추가 쿼리가 발생하는 현상을 말합니다.   

요구사항: 다음 두 개의 API 엔드포인트를 구현해야 합니다.

- `GET /api/products`: 모든 상품 목록을 반환하며, 각 상품에 연관된 리뷰(Review) 목록을 포함해야 합니다.
- `GET /api/orders/{userId}`: 특정 사용자의 모든 주문 목록을 반환하며, 각 주문에 포함된 주문 항목(OrderItem) 목록과 각 항목의 상품명(Product의 name)을 포함해야 합니다.

제약 조건: 위 엔드포인트들의 구현은 N+1 문제를 발생시켜서는 안 됩니다. 지원자는 각 사례에 대해 아래 해결책 중 하나를 선택하여 구현해야 합니다.

JPQL JOIN FETCH: Repository에 커스텀 쿼리를 작성하여 연관된 엔티티를 함께 조회합니다.   

JPA @EntityGraph: 어노테이션을 통해 조회할 엔티티 그래프(Fetch Plan)를 정의합니다.   

제출물:

application.properties에 spring.jpa.properties.hibernate.show_sql=true 및 spring.jpa.properties.hibernate.format_sql=true를 설정하여, 각 엔드포인트 호출 시 단일(또는 상수 개수의) SELECT 문만 실행됨을 증명해야 합니다.   

Repository 메서드에 KDoc 주석 형태로, JOIN FETCH와 @EntityGraph 중 해당 해결책을 선택한 이유를 간결하게 기술해야 합니다. 이 설명에는 생성된 SQL의 차이점(예: JOIN FETCH는 주로 INNER JOIN, @EntityGraph는 LEFT OUTER JOIN을 생성)과 다중 컬렉션 조회 시 발생할 수 있는 카테시안 곱(Cartesian Product) 문제와 같은 잠재적 부작용에 대한 고려가 포함되어야 합니다.   

N+1 문제에는 여러 해결책이 존재하며, '최선'의 방법은 상황에 따라 다릅니다. FetchType.EAGER는 간단해 보이지만 종종 더 큰 문제를 야기하는 함정이 될 수 있습니다. 이 과제는 의도적으로    

LAZY 로딩을 기본으로 설정함으로써, 지원자가 JOIN FETCH와 @EntityGraph의 장단점을 깊이 이해하고 실용적이며 방어 가능한 선택을 하도록 유도합니다. 이는 단순히 패턴을 구현하는 것을 넘어, 성능에 대한 깊이 있는 추론 능력을 평가하기 위함입니다.

## III. 트랜잭션 무결성 및 동시성 제어
이 섹션은 구매와 같이 경합이 심한 작업에서 발생하는 고전적인 E-커머스 문제, 즉 경쟁 상태(Race Condition)를 처리하는 지원자의 능력을 테스트합니다.

### 3.1. 과제: 마지막 상품을 향한 경쟁
컨텍스트: 두 명의 사용자가 동시에 마지막 남은 상품 한 개를 구매하려 시도하는 시나리오를 가정합니다. 적절한 동시성 제어가 없다면, 두 트랜잭션 모두 재고를 '1'로 읽고, 두 주문 모두 처리되어 재고가 '-1'이 되는 '업데이트 손실(Lost Update)' 문제가 발생할 수 있습니다. 이는 비즈니스 규칙을 위반하고 데이터 불일치를 초래합니다.

요구사항: '주문하기' 유스케이스를 서비스 메서드로 구현해야 합니다. 이 메서드는 다음을 수행합니다.

트랜잭션을 시작합니다.

Product와 연관된 ProductStock을 읽습니다.

ProductStock.quantity가 주문 수량에 충분한지 확인합니다.

충분하다면 재고 수량을 차감하고 새로운 Order를 저장합니다.

부족하다면 커스텀 예외를 발생시킵니다.

제약 조건: 재고 업데이트 로직은 반드시 경쟁 상태로부터 보호되어야 합니다. 지원자는 아래의 잠금 전략 중 하나를 선택하여 구현해야 합니다.

낙관적 잠금 (Optimistic Locking): ProductStock 엔티티에 @Version 어노테이션이 붙은 필드를 추가합니다. 애플리케이션은 ObjectOptimisticLockingFailureException 발생 시 이를 포착하여 사용자에게 재시도를 안내하는 등 우아하게 처리할 준비가 되어 있어야 합니다.   

비관적 잠금 (Pessimistic Locking): ProductStock을 읽는 Repository 메서드에 @Lock(LockModeType.PESSIMISTIC_WRITE)를 사용합니다. 이는 트랜잭션이 지속되는 동안 데이터베이스 행을 잠급니다.   

제출물: README.md 파일에 "동시성 제어 전략" 섹션을 생성하고, 다음 내용을 포함해야 합니다.

선택한 잠금 전략을 명시합니다.

선택에 대한 상세한 근거를 제시하며 대안과 비교 설명합니다. 이 설명은 시스템 처리량, 데이터베이스 경합, 사용자 경험(즉각적인 실패 vs. 대기), 구현 복잡성 등의 트레이드오프를 다루어야 합니다.   

낙관적 잠금과 비관적 잠금 사이의 선택은 순수하게 기술적인 결정이 아니라, 비즈니스 및 아키텍처 관점의 결정입니다. 비관적 잠금은 잠재적인 성능 병목을 감수하고 데이터 일관성을 최우선으로 하는 반면, 낙관적 잠금은 충돌이 드물다는 가정 하에 처리량을 우선시합니다. 이 과제는 '마지막 남은 상품'이라는 고전적인 높은 경합 시나리오를 제시하여 선택을 비자명하게 만듭니다. 지원자는 서면 근거를 통해 이러한 복잡한 트레이드오프를 명확히 설명할 수 있어야 합니다. 이는 기술적 옵션을 비즈니스 요구사항에 맞춰 평가하는 시니어 엔지니어의 핵심 역량을 보여줍니다.   

## IV. 분산 캐싱을 통한 성능 향상
이 섹션은 Redis를 사용하여 실용적이고 다층적인 캐싱 전략을 구현하는 지원자의 능력을 평가합니다.

### 4.1. Redis 캐시 설정
컨텍스트: 캐싱은 데이터베이스 부하를 줄이고 API 응답 시간을 개선하는 데 핵심적인 역할을 합니다. 특히 상품 상세 정보처럼 자주 읽히지만 드물게 변경되는 데이터에 효과적입니다.

요구사항: Spring의 Cache Abstraction을 사용하여 Redis를 연동하도록 설정해야 합니다. 이를 위해 RedisCacheManager 빈을 직접 정의해야 합니다.

제약 조건: 단일 설정이 아닌, RedisCacheManagerBuilderCustomizer를 사용하여 최소 두 개의 개별 캐시 설정을 생성해야 합니다.   

product-details-cache: Time-To-Live (TTL) 10분.   

product-search-cache: 더 짧은 TTL 1분.

가이드라인: 이 요구사항은 다양한 유스케이스에 맞춰 캐싱 전략을 조정하는 능력을 보여줍니다. 또한, 상호 운용성과 디버깅 편의성을 위해 캐시 값을 JSON 형식으로 직렬화해야 합니다 (예: GenericJackson2JsonRedisSerializer 사용).

4.2. 과제: 지능적인 캐시 무효화
컨텍스트: 캐싱은 쉽지만, 캐시 무효화는 컴퓨터 과학의 어려운 문제 중 하나입니다. 오래된(stale) 캐시는 캐시가 없는 것보다 더 나쁜 결과를 초래할 수 있습니다. 이 과제는 지원자가 캐시 생명주기를 효과적으로 관리하는 능력을 테스트합니다.

요구사항:

ID로 단일 상품을 조회하는 서비스 메서드에 @Cacheable("product-details-cache") 어노테이션을 적용합니다.   

상품 정보를 업데이트하는 메서드를 구현합니다. 이 메서드가 호출될 때, 캐시에서 특정 상품의 항목을 무효화해야 합니다. 이는 @CacheEvict(value = "product-details-cache", key = "#productId")를 사용하여 달성해야 합니다.   

모든 상품의 가격을 업데이트하는 프로모션과 같은 대량 작업을 위한 엔드포인트를 구현합니다. 이 작업은 product-details-cache의 모든 항목을 제거해야 합니다. 이는 @CacheEvict(value = "product-details-cache", allEntries = true)를 사용하여 달성해야 합니다.   

제출물: 구현 내용은 통합 테스트(VII 섹션에서 다룸)를 통해 검증 가능해야 하며, 개발 중에는 redis-cli를 통해 직접 확인할 수 있어야 합니다.

많은 캐싱 튜토리얼이 @Cacheable에서 멈춥니다. 하지만 시니어 개발자는 데이터 일관성을 유지하기 위해 쓰기/업데이트 경로가 똑같이 중요하다는 것을 이해합니다. 이 과제는 'read-through, write-invalidate' 패턴의 전체 주기를 구현하도록 강제합니다. 단일 항목 캐싱, 키 기반 단일 항목 무효화, 전체 캐시 무효화라는 세 가지 시나리오를 통해 가장 일반적인 캐시 관리 전략을 모두 다루도록 설계되었습니다.

## V. 현대적인 API 아키텍처와 비동기 워크플로우
이 섹션은 지원자가 최신 Kotlin 기능에 얼마나 능숙한지, 그리고 깔끔하고 논블로킹이며 표현력 있는 API를 설계할 수 있는지를 평가합니다.

### 5.1. Sealed Class를 이용한 타입-세이프 API 응답
컨텍스트: 전통적인 API 응답은 성공 또는 실패를 알리기 위해 nullable 필드나 HTTP 상태 코드에만 의존하는 경우가 많습니다. 이는 모호하고 오류를 유발하기 쉬운 클라이언트 측 처리를 야기할 수 있습니다. Kotlin의 Sealed Class는 강력하고 타입-세이프한 대안을 제공합니다.   

요구사항: 모든 API 응답을 감쌀 수 있는 제네릭 ApiResponse<T> sealed class를 정의해야 합니다.

제약 조건: 이 sealed class는 최소한 다음 세 가지 상태를 가져야 합니다.

```kotlin
data class Success<T>(val data: T) : ApiResponse<T>()
data class Error(val message: String, val code: String) : ApiResponse<Nothing>()
data object NotFound : ApiResponse<Nothing>() // 또는 특정 리소스를 찾지 못한 경우를 위한 유사한 상태
```

제출물: 모든 컨트롤러 메서드는 ResponseEntity<ApiResponse<T>>를 반환해야 합니다. 이 패턴은 클라이언트 측(또는 테스트)에서 when 표현식을 사용하여 모든 가능한 결과에 대해 컴파일 타임에 검사되는 완전한(exhaustive) 처리를 보장합니다.   

### 5.2. 과제: Coroutine을 이용한 논블로킹 주문 후처리
컨텍스트: 실제 E-커머스 시스템에서 주문이 완료되면 이메일 발송, 분석 데이터 업데이트, 배송 시스템 알림 등 수많은 부가 작업이 발생합니다. 이러한 작업들은 느릴 수 있으며, 사용자에게 최대한 빨리 응답을 반환해야 하는 메인 스레드를 블로킹해서는 안 됩니다.

요구사항: '주문하기' 서비스에서 주문이 성공적으로 데이터베이스에 저장된 후, 다음 두 가지 비동기 부가 작업이 트리거되어야 합니다.

확인 이메일을 보내기 위한 (모의) EmailService 호출

재고 변경을 알리기 위한 (모의) InventoryNotificationService 호출

제약 조건: 이 두 서비스 호출은 '주문하기' API 엔드포인트의 HTTP 응답을 블로킹하지 않고, 비동기적으로 그리고 병렬로 실행되어야 합니다.

제출물: 이를 위해 Kotlin Coroutine을 사용해야 합니다. 주문 처리를 담당하는 컨트롤러 메서드는 suspend 함수여야 합니다. 서비스 메서드는 coroutineScope를 사용하여 구조화된 동시성(structured concurrency) 범위를 생성하고, async를 사용하여 두 부가 작업을 병렬로 실행해야 합니다. 모의 서비스에는    

delay()를 포함하여 네트워크 지연을 시뮬레이션함으로써, 구현이 논블로킹임을 증명해야 합니다.

단순히 컨트롤러 함수를 suspend로 표시하는 것은 Spring에서 코루틴을 사용하는 시작점에 불과합니다. 진정한 이해도를 테스트하는 것은 독립적인 작업들을 동시에 관리하기 위해 코루틴을 사용하는 것입니다. 이 과제는 coroutineScope, async, await와 같은 구조화된 동시성 패턴을 실제 성능 문제 해결에 적용하도록 하여, 단순히 문법을 아는 개발자와 개념을 적용할 수 있는 개발자를 구별합니다.

## VI. 운영 준비성: 보안 및 관찰 가능성
이 섹션은 모든 운영 시스템에 필수적인 비기능적 요구사항에 초점을 맞춥니다.

### 6.1. JWT를 이용한 인증 및 인가
컨텍스트: 현대적인 API는 견고하고 상태 비저장(stateless) 인증을 요구하며, JWT는 업계 표준입니다.

요구사항: Spring Security를 사용하여 JWT 기반 보안을 구현해야 합니다.

제약 조건:

시스템은 성공적인 로그인 시 수명이 짧은 Access Token과 수명이 긴 Refresh Token을 모두 발급해야 합니다.   

인증을 위한 공개 엔드포인트 /api/auth/login을 생성해야 합니다.

유효한 Refresh Token을 받아 새로운 Access Token을 반환하는 보호된 엔드포인트 /api/auth/refresh를 생성해야 합니다.

역할(Role) 기반으로 API 엔드포인트를 보호해야 합니다 (예: GET /api/products는 공개, POST /api/orders는 ROLE_USER 필요, 가상의 POST /api/products는 ROLE_ADMIN 필요).

가이드라인: jjwt와 같은 잘 알려진 JWT 라이브러리를 사용해야 합니다. Refresh Token 로직은 이 과제를 위해 영구 저장소가 필수는 아니지만, 지원자는 이를 어떻게 구현할 것인지(예: Redis 또는 데이터베이스)에 대해 논의할 준비가 되어 있어야 합니다.

### 6.2. 과제: 컨텍스트를 포함하는 구조화된 로깅
컨텍스트: 운영 환경에서 일반 텍스트 로그는 파싱하고 분석하기 어렵습니다. JSON과 같은 구조화된 로그는 기계가 읽을 수 있으며, Elasticsearch나 Splunk 같은 로그 관리 시스템에서 강력한 쿼리를 가능하게 합니다. 핵심 과제 중 하나는 여러 마이크로서비스나 애플리케이션 계층을 통과하는 단일 사용자 요청을 추적하는 것입니다.

요구사항: 애플리케이션 전반에 걸쳐 Logstash 호환 JSON 형식의 구조화된 로깅을 설정해야 합니다.

제약 조건: 단일 API 요청을 처리하는 동안 생성되는 모든 로그 메시지는 고유한 correlation_id를 포함해야 합니다. 이 ID는 컨트롤러 진입점부터 서비스, 리포지토리에 이르기까지 해당 요청과 관련된 모든 로그에서 일관되어야 합니다.

제출물: @RestController 메서드에 대한 모든 들어오는 요청을 가로채는 Spring AOP @Aspect를 구현해야 합니다.

Aspect의 @Around 어드바이스는 고유 ID(예: UUID.randomUUID().toString())를 생성해야 합니다.

이 ID를 SLF4J의 Mapped Diagnostic Context (MDC)에 MDC.put("correlation_id", id)를 사용하여 저장해야 합니다.

결정적으로, 동일한 스레드에서 처리되는 다른 요청으로 ID가 유출되는 것을 방지하기 위해 finally 블록에서 MDC를 반드시 비워야 합니다(MDC.clear()).   

가이드라인: Spring Boot 3.4+는 구조화된 로깅 형식을 네이티브로 지원하므로 이를 활용해야 합니다. 지원자는    

application.properties에서 logstash 형식을 설정해야 합니다.

컨텍스트 로깅 구현은 횡단 관심사(cross-cutting concerns)에 대한 이해를 보여줍니다. 비즈니스 로직 전반에 MDC.put/remove 호출을 흩뿌리는 것은 나쁜 관행입니다. AOP를 사용하여 이를 깔끔하게 처리하는 것은 관찰 가능성이라는 관심사를 비즈니스 로직과 분리하는 것이며, 이는 좋은 소프트웨어 설계의 핵심 원칙입니다.

## VII. 품질 보증 및 고품질 테스트
이 마지막 섹션은 지원자가 스택의 여러 수준에서 코드를 검증하는 견고하고 신뢰할 수 있는 테스트를 작성할 수 있는지 확인합니다.

### 7.1. MockK를 이용한 핵심 로직 단위 테스트
컨텍스트: 단위 테스트는 전체 애플리케이션 컨텍스트의 오버헤드 없이 비즈니스 로직을 격리하여 검증하는 데 필수적입니다. MockK는 Kotlin에서 모의(mocking)를 위한 관용적인 선택입니다.

요구사항: OrderService의 '주문하기' 메서드(3.1절의 동시성 과제)에 대한 단위 테스트를 작성해야 합니다.

제약 조건: 테스트는 반드시 MockK를 사용하여 ProductStockRepository를 모의해야 합니다.

every {... } returns...를 사용하여 리포지토리의 동작을 정의합니다 (예: findById 호출 시 재고 객체 반환).

verify(exactly = 1) {... }를 사용하여 재고 차감 및 저장 메서드가 올바르게 호출되었는지 확인합니다.

성공 경로와 '재고 부족' 실패 경로를 모두 테스트해야 합니다.

가이드라인: 이 테스트는 어떠한 Spring 컨텍스트도 필요로 하지 않습니다 (@SpringBootTest 사용 금지). MockK를 사용하는 순수한 JUnit5 테스트여야 합니다.   

### 7.2. Testcontainers를 이용한 전체 스택 통합 테스트
컨텍스트: 단위 테스트가 로직에 좋다면, 통합 테스트는 애플리케이션의 모든 계층(컨트롤러, 서비스, 리포지토리, 데이터베이스)이 올바르게 함께 작동하는지 검증하는 데 중요합니다. Testcontainers는 데이터베이스 및 캐시와 같은 외부 의존성의 고품질 임시 인스턴스를 제공합니다.

요구사항: '주문하기' API 엔드포인트(POST /api/orders)에 대한 통합 테스트를 작성해야 합니다.

제약 조건: 테스트는 반드시 Testcontainers를 사용하여 테스트 실행을 위한 실제 임시 MySQL 및 Redis Docker 컨테이너를 구동해야 합니다.

제출물:

테스트 클래스는 @SpringBootTest와 @Testcontainers로 어노테이션되어야 합니다.

MySQLContainer와 GenericContainer(Redis용)에 대한 @Container 필드를 정의해야 합니다.

결정적으로, @DynamicPropertySource로 어노테이션된 정적 메서드를 사용하여 Spring ApplicationContext의 spring.datasource.url, spring.datasource.username, spring.datasource.password 및 spring.data.redis.host/port 속성을 동적으로 재정의해야 합니다. 이 메서드는 실행 중인 컨테이너에서 직접 연결 정보를 가져와야 합니다.   

가이드라인: 이 테스트는 실제 HTTP 클라이언트(예: TestRestTemplate 또는 WebTestClient)를 사용하여 애플리케이션에 요청을 보내고, HTTP 응답과 데이터베이스의 상태(예: 재고가 실제로 감소했는지 확인)를 검증합니다.

Spring 통합 테스트의 발전은 인메모리 데이터베이스(H2 등)에서 Testcontainers로 이동했습니다. 인메모리 DB는 운영 환경의 데이터베이스와 동작 차이가 있기 때문입니다. 시니어 개발자는 이 현대적인 접근 방식에 능숙해야 합니다. 특히 @DynamicPropertySource를 사용하는 방법을 아는 것은 최신 기술 동향을 따라가는 개발자임을 나타내는 핵심 지표입니다. 이 요구사항은 통합 테스트에 대한 현재 모범 사례의 숙련도를 테스트하며, 이는 자신의 기술을 날카롭게 유지하는 개발자의 강력한 신호입니다.

## 부록: API 엔드포인트 명세
#### 표 2: API 엔드포인트 명세

| 엔드포인트 | HTTP 메서드 | 요청 본문 (DTO) | 응답 (ApiResponse 내 DTO) | 인가 | 핵심 과제 |
|------------|-------------|----------------|---------------------------|------|-----------|
| `/api/auth/login` | POST | LoginRequest | LoginResponse(accessToken, refreshToken) | permitAll | JWT |
| `/api/auth/refresh` | POST | RefreshRequest | LoginResponse(accessToken, refreshToken) | permitAll | JWT |
| `/api/products` | GET | - | List\<ProductWithReviewsDto\> | permitAll | N+1 문제 |
| `/api/products/{id}` | GET | - | ProductDetailDto | permitAll | 캐싱 |
| `/api/products/{id}` | PUT | UpdateProductRequest | ProductDetailDto | ROLE_ADMIN | 캐시 무효화 |
| `/api/orders` | POST | CreateOrderRequest | OrderConfirmationDto | ROLE_USER | 동시성, 코루틴 |
| `/api/orders/{userId}` | GET | - | List\<OrderDto\> | ROLE_USER | N+1 문제 |
이 표는 명확하고 모호하지 않은 기능 명세서 역할을 합니다. 지원자가 무엇을 만들어야 하는지 정확히 알려주므로, 10시간 동안 기능적 요구사항을 추측하는 대신 구현 품질과 아키텍처 선택이라는 '어떻게'에 집중할 수 있게 합니다. 또한 각 엔드포인트가 테스트하도록 설계된 특정 기술 과제와 연결되어 있습니다.