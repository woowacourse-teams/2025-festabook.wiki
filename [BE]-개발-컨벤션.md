# 글로벌 코드 컨벤션

### Enum 네이밍

- 관행과는 상관없이 해당 도메인에 어울리는 이름으로 이해하기 쉽게 작성(용어 사전에도 등록)

### 변수명 & 함수명 네이밍 규칙

- **줄임말 절대 금지**: 최대한 명확하고 구체적으로 작성

```java
// o
calculateTotalPrice();

// x
calcTP()
```

### `final` 키워드 사용 정책

- **필드 변수를 제외하고는 사용하지 않는다.**

| 구분 | 내용 |
| --- | --- |
| 장점 | - 변수의 불변성 보장- 코드의 안정성 향상 |
| 단점 | - 가독성 저하 (특히 한 줄에 여러 개 있을 경우)
- Kotlin 도입 시 `val`, `var`로 대체 예정
- 불필요한 코드리뷰 비용 증가
- 줄바꿈 시 시각적 노이즈 증가 |

### 어노테이션 순서

- **컨트롤러는 스웨거를 하단으로 분리(컨트롤러 컨벤션 확인)**
- 위에서 아래로 어노테이션 길이가 짧은 순서대로 배치 (피라미드 구조)

```java
@Slf4j
@RestController
@RequiredArgsConstructor
@RequestMapping("/api/places")
public class PlaceController { ... }
```

### 파라미터 순서

- 실제 사용 순서 기준으로 작성

```java

public PlaceResponse a(String b, String c){
		System.out.println(b);
		System.out.println(c);
}
```

### Bean 주입 방식

| 항목 | 규칙 |
| --- | --- |
| 생성자 주입 | `@RequiredArgsConstructor` 사용으로 통일 |

### 개행

| 항목 | 규칙 |
| --- | --- |
| 빈 Record | 빈 레코드는 한 줄 개행한다. |
| 클래스 | 클래스는 첫 줄 개행한다. |

### 래퍼 타입 vs 원시 타입

- null이 들어오지 않는다는 확신이 생긴다면, primitive type 사용 가능

### 패키지 구조

- 아래 예시를 따라서 작성
- **도메인 기준 분리**
- **레이어 구분**
    
    ```
    festival
    - controller // 컨트롤러
    - service // 서비스
    - domain // 핵심 도메인
    - infrastructure // 구현체들
    - exception // 예외
    - dto // dto
    ```
    

### 예외 처리

- 최상위 예외 `BusinessException` 를 각 도메인에서 상속한 커스텀 예외를 만들어 사용

# Controller 컨벤션

### 응답 컨벤션

- ResponseEntity를 사용하지 않고 @ResponseStatus를 사용하여 Status code 정의
- 200 OK도 명시적으로 작성

### API 엔드포인트 설계

- 도메인별로 명확하게 패키징
- 엔드포인트 구조도 도메인 기반으로 명확히 구분
- 지속적인 PR 리뷰를 통해 유지
- 복수형으로 작성

### 메서드 파라미터 선언부 줄바꿈

| 상황 | 작성 방식 |
| --- | --- |
| 파라미터가 없는 경우 | 그대로 작성 |
| 파라미터가 있는 경우 | **파라미터 선언부부터 줄바꿈** |

```java
// 파라미터 없는 경우
@GetMapping("/search")
public ResponseEntity<List<Place>> searchPlaces() {
}

// 파라미터 있는 경우
@GetMapping("/search")
public ResponseEntity<List<Place>> searchPlaces(
    @RequestParam String keyword,
    @RequestParam int page
) {
}
```

### 어노테이션 순서

아래 순서를 반드시 지키고 같은 분야에서는 글로벌 어노테이션 순서를 따를 것.

- 상단에 컨트롤러 관련 어노테이션
- 하단에 스웨거 관련 어노테이션

# API 문서 컨벤션

### Swagger

| 항목 | 규칙 |
| --- | --- |
| 작성 대상 | Controller, DTO만 작성 (인터페이스 분리하지 않음) |
| 작성 방식 | `@Tag`, `@Operation` 사용 |

# DTO 컨벤션

### 네이밍

| 항목 | 네이밍 규칙 |
| --- | --- |
| 요청 DTO | `~Request` (`ex. PlaceCreateRequest`) |
| 응답 DTO | `~Response` (`ex. PlaceResponse`) |
| 리스트 응답 DTO | `~Responses`로 감싸는 클래스 사용 (`ex. PlaceResponses`) |

### 선언

| 항목 | 규칙 |
| --- | --- |
| DTO 선언 방식 | `record` 사용으로 통일 |
| 필드 개행 여부 | 각 필드마다 줄바꿈하여 선언 |
| 정적 팩토리 메서드 | DTO 내부에서 `정팩메` 사용 |

# Entity 컨벤션


### Equals HashCode 여부

| 항목 | 결정 사항 |
| --- | --- |
| `@EqualsAndHashCode` 사용 여부 | 기본적으로 사용하지 않음 |

### ID 타입 전략

| 항목 | 규칙 |
| --- | --- |
| ID 값 타입 | 래퍼 객체(Primitive Wrapper or VO) 사용 |

### 생성자 규칙

- Builder 패턴 사용 금지
- id 없는 생성자를 직접 만들어서 사용

### DB 컬럼 타입

| 항목 | 기본 선택 |
| --- | --- |
| 문자열 타입 | `VARCHAR` 사용, 추후 문제가 생긴다면 `TEXT`  학습 후  고려 |

### Repository 네이밍

| 항목 | 네이밍 규칙 |
| --- | --- |
| Repository 클래스 명 | **`~JpaRepository`** 로 통일 (`ex. PlaceJpaRepository`) |

# 테스트 코드 컨벤션


### 작성 대상 유형

| 테스트 유형 | 대상 |
| --- | --- |
| 단위 테스트 | 서비스, 레포지토리, 도메인 로직 |
| 인수 테스트 | 전체 기능 흐름 검증 |

### 테스트 코드 작성 컨벤션

| 항목 | 규칙 |
| --- | --- |
| `@DisplayName` 사용 여부 | 사용하지 않음 |
| 테스트 메서드 이름 | 한글 사용 권장 (`ex. 부스를_조회한다`) |
| 숫자로 시작 시 | 맨 앞 `_` 사용 가능 (`ex. _1000원_초과시_오류가 발생한다`) |
| 언더바를 제거해주는 어노테이션 사용 | 테스트 클래스에 `@DisplayNameGeneration(DisplayNameGenerator.ReplaceUnderscores.class)` 추가 |
| `@Nested` 사용 여부 | 모든 계층(Service, Repository, 인수 테스트)에 사용 |
| `Nested` 클래스명 | 대상 메서드명 그대로 (`class getEventDays`) |
| 테스트 메서드명 | 클래스: 명사, 메서드: 동사 |
| 예시 | - `성공`
- `성공 - 조건`
- `예외 - 사유` |
| 테스트 결과 값, 기댓값 변수 네이밍 (when 절) | expected - result |
| 모킹 | mock() 메서드 대신 `@Mock`, `@InjectMock` 사용 |

# application 설정 정보 컨벤션


### 설정 파일 포맷

- `application.yml` 사용 (vs properties는 사용하지 않음)

# 운영/테스트 환경 컨벤션


### 환경 분리 전략

- **현재**: 통합 환경 사용
- **추후**: 테스트 / 운영 환경 분리 예정

### AWS 인프라 도입 시점

- **가능한 빠르게** 도입 권장

### 설정 정보 관리 방법(.env)

- 처음에는 .env로 관리하고
- 이후 Spring Cloud Config 고려

# 기술 스택 유지 전략

- **1단계**: 기능 구현 우선
- **2단계**: 이후 리팩토링 및 최적화

→ 기술 도입 문서화