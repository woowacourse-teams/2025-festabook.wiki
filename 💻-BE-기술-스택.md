# 🛠️ 기술 선택


## ✅ 언어 & 프레임워크

### Java 21

<img width="600" alt="image" src="https://github.com/user-attachments/assets/a349311c-e58e-4fdf-93f4-74d8db0870e8" />

- 다른 언어와의 비교
    - TIOBE Index 기준 2025년 7월 현재 Java는 전체 언어 중 4위를 차지하며, 여전히 널리 사용되는 언어 중 하나다.
    - Python은 런타임 성능이 낮아 제외했다.
    - C++과 C는 웹 개발에 필요한 프레임워크나 추상화 수준이 부족해 제외했다.
- Spring Boot, JPA, Gradle 등 다양한 프레임워크와 도구가 잘 구축되어 있어, 초기 개발 속도가 빠르고 문제 해결 시 참고할 자료도 풍부하다.
- 프로젝트 팀원 4명 모두 Java 기반 개발 경험이 많아, 러닝 커브를 줄이고 빠르게 개발을 시작할 수 있다.

### Spring

<img width="600" height="412" alt="image" src="https://github.com/user-attachments/assets/88ed769c-5ccd-4ae3-87fc-7d7e111f870d" />

<img width="600" height="412" alt="image" src="https://github.com/user-attachments/assets/7e695e0a-bc54-4a28-a7a0-1cd14cbbf506" />

- Java를 선택한 현 시점에서, Spring은 Java 기반 웹 애플리케이션에서 사실상 표준 웹 프레임워크로 자리 잡고 있어 선택했다.
- Spring Security, Spring Data 등 다양한 공식 프로젝트가 존재해 보안, 데이터 처리 등 핵심 기능을 손쉽게 확장할 수 있다.

### Spring Boot 3.5.3

- Spring의 MVC, Tomcat 등의 복잡한 설정을 자동으로 구성해 개발 편의성을 크게 높여준다.
- BOM(Bill of Materials)을 통한 통합 버전 관리로 라이브러리 간 충돌을 효과적으로 방지할 수 있다.
- 복잡한 XML 설정 없이도 애플리케이션을 빠르게 실행할 수 있어 초기 개발 속도가 빠르다.

<br>

## ✅ 데이터베이스

### MySQL

<img width="700" alt="웹 프레임워크 트랜드" src="https://github.com/user-attachments/assets/6dccee40-8879-45bd-97f9-62b3c306c02c" />

<img width="600" height="412" alt="image" src="https://github.com/user-attachments/assets/68c467df-690f-44c8-97a4-3ecb0d967076" />
<img width="600" height="412" alt="image" src="https://github.com/user-attachments/assets/2bb776e6-fe9e-428d-bacd-224e18f66f88" />

- 다른 DB와의 비교
    - 본 서비스는 읽기 요청이 중심인 구조로, 쓰기 성능이 비교적 강점인 PostgreSQL보다는 MySQL의 성능 특성과 더 잘 부합한다.
    - MariaDB는 MySQL과 호환되지만 팀 내 사용 경험이 부족해 선택에서 제외했다.
    - Oracle은 상용 라이선스 비용 부담으로 제외했다.
- 이에 따라 초기에는 관계형 데이터베이스인 MySQL을 도입하고, 이후 트래픽 증가 시점에 맞춰 NoSQL 또는 캐싱 시스템(Redis 등)을 함께 도입해 성능을 확장할 계획도 있다.

<br>

## ✅ 개발 도구

### Lombok

- 반복적인 보일러플레이트 코드를 제거할 수 있다.
- 도메인 모델을 간결하고 명확하게 유지할 수 있다.

> 다만, 내부 동작에 대한 이해 부족 시 예기치 못한 버그나 안티패턴 유발 가능성이 존재하므로 주의해서 사용해야 한다.

### Spring Data JPA

- 기본 제공 메서드로 SQL 없이도 핵심 로직 구현이 가능하다.
- 엔티티 기반으로 테이블 자동 생성 가능하여 초기 개발이 간편하다.

<br>

## ✅ 테스트 도구

### RestAssured

- 실제 API 환경을 시뮬레이션하는 테스트에 적합하다.
- given - when - then 구조의 가독성 높은 문법으로 테스트 흐름을 읽기 쉽게 표현할 수 있다.
- 컨트롤러 단위 테스트가 아닌 실제 서버 환경 기반 테스트 제공한다.

<br>

## ✅ 인프라 구성

### Ubuntu

- 서버 운영체제로 Ubuntu를 사용해 안정성, 가벼운 환경 구성, 높은 호환성을 확보했다.
- 커뮤니티가 크고 레퍼런스가 많아 운영 및 문제 해결이 용이하다.

### Nginx

- 백엔드와 안드로이드로 구성된 우리 팀은 학생회 페이지(React)를 빠르게 구현해야 했고, 현재 한 크루의 개인 컴퓨터에서 서버를 운영하고 있다. 서비스가 EC2에 배포하지 않은 상태에서 다른 호스트에 있는 CloudFront 인스턴스를 사용하게 된다면 도메인을 동일하게 가져갈 수 없었고 비교적 많은 설정이 필요한 서비스보다, 간단하게 정적 파일을 서빙할 수 있는 Nginx가 상황에 더 적합하다고 판단해 선택했다.

<br>

## ✅ CI/CD 도구

### Git Actions

- GitHub와 통합된 워크플로우 기반 CI/CD 도구로, 테스트, 빌드, 배포 자동화를 처리한다.
- 별도 서버 없이 빠르게 파이프라인을 구성할 수 있어 선택했다.

<br>

## ✅ 알림 서비스

### FCM (Firebase Cloud Messaging)

<img width="250" alt="image" src="https://github.com/user-attachments/assets/c10c6f61-951e-4b6b-9f41-3e4a34a127dc" />

- FCM은 Android, iOS, Web 등 다양한 플랫폼을 지원하는 범용 푸시 알림 서비스이다. 현재 서비스는 Android 기반이지만, 향후 iOS 확장도 고려하고 있어 iOS 전용인 APNs, 웹 전용 Web Push, IoT 특화 MQTT, 네이티브 구현이 필요한 WebSocket 등은 방향성과 맞지 않았다.
- 또한 FCM은 단순한 Token 방식 외에도 Topic 기능을 제공해, 사용자 그룹을 주제별로 구분하고 선택적으로 메시지를 보낼 수 있다. 이를 통해 특정 대학교나 부스를 구독한 사용자에게만 알림을 전송하는 구조를 구현할 수 있다.

<br>

## ✅ 문서화 도구

### Swagger

- Spring API 명세를 자동으로 문서화하여 초기 개발 속도를 향상시킬 수 있다.
- API 문서화를 통해 백엔드와 안드로이드간 소통과 API 테스트를 간편화한다.

<br>

## ✅ 코드 품질 관리

### CodeRabbit

- PR 생성 시 자동으로 코드 리뷰를 수행해, 기초적인 코드 품질과 일관성을 자동으로 확보할 수 있다.
- 팀 컨벤션에 어긋나는 코드 스타일을 사전에 감지 및 관리하여, 불필요한 리뷰 소요 시간을 줄이고 리뷰 효율을 높인다.
- 개발자가 놓치기 쉬운 오타, 실수, 누락된 처리 등을 자동으로 검출하여 리뷰 품질을 높이고, 팀원 간 리뷰 부담을 줄인다.
- 팀원들이 예상치 못한 개선 사항을 공유하고 학습할 기회를 제공하여, 전체적인 기술 수준 향상에 기여한다.
- CodeRabbit의 Global 설정을 통해 팀 고유의 학습 및 리뷰 기준을 반영할 수 있어, 지속적인 리뷰 품질 개선과 개발 생산성 향상으로 이어진다.
- 일정 수준의 코드 품질을 자동으로 유지함으로써 리뷰어의 부담을 줄이고, 더 중요한 논의에 집중할 수 있는 환경을 만든다.