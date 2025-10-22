_프로젝트 진행에 따라 새롭게 도입되거나 변경되는 기술 스택은 본 문서에 추가 및 업데이트됩니다._

## 한 눈에 보기

구분 | 사용 기술
-- | --
Language | Kotlin, XML, Jetpack Compose
Android API Level | Minimum 28, Target 36
Architecture | MVVM
Network | Retrofit, OkHttp Interceptor
Libraries | NaverMap SDK, Kotlinx Serialization, Coil, ViewPager2, TabLayout, SwipeRefreshLayout, Lottie, Shimmer
Async | Coroutines, Flow, LiveData
Messaging & Push Notification | Firebase Cloud Messaging (FCM)
Logging | Timber, Firebase Analytics, Firebase Crashtics
Test | Junit5, Mockk
Distribution | Google Play Console
Dependency Injection | Metro


## Language

### Kotlin

- **선정 이유**
    
    Android 공식 지원 언어로서, Java 대비 간결한 문법과 Null Safety를 통한 안정성, 그리고 코루틴을 통한 효율적인 비동기 처리를 기본적으로 지원합니다.
    

## Android SDK

### Android API Level (Minimum SDK: API 28, Target SDK: API 36)

 - **Minimum SDK (API 28 - Android 9.0 Pie)**
   
    현재(2025년 7월 기준) 한국 안드로이드 **API 점유율은 API 28 이상이 98%** 를 넘어서는 수준입니다. 또한, 해당 서비스가 20대 사용자를 주 대상으로 한다는 점을 고려할 때, `API 28`을 최소 지원 버전으로 설정함으로써 대부분의 사용자 기기를 커버할 수 있다고 판단했습니다.  

    또한 해당 버전은 카카오톡 안드로이드 SDK와의 호환성을 고려한 버전입니다. 향후 카카오톡 공유 기능 확장을 염두에 두고 있기 때문에, 동일한 최소 SDK 버전을 설정하여 안정적인 연동을 확보하고자 합니다.    


<img width="1280" height="720" alt="StatCounter-android_version-KR-monthly-202406-202506-bar" src="https://github.com/user-attachments/assets/4292bd07-a5ac-46d1-bd63-c3e8e689eaa4" />

     
- **Target SDK (API 36 - Android 16)**
        
    Google Play에 APK를 업로드하기 위해서는 [대상 API 수준 요구사항](https://developer.android.com/google/play/requirements/target-sdk?hl=ko)을 충족해야 합니다. 현재 새로운 앱은 `API 34` 이상을 타겟팅해야 하는 정책을 따르며, Android는 새로운 버전이 출시될 때마다 보안 및 성능이 개선되어 사용자 경험이 향상됩니다. 이에 따라 사용자의 사용자 경험 개선을 위해 최신 API 수준을 타겟팅하는 것을 권고합니다.

    현재(2025년 7월 기준) 최신 개발 버전의 Android API가 `API 36`이기 때문에 해당 버전을 타겟팅했습니다.

## Architecture

### MVVM (Model-View-ViewModel)

- **선정 이유**
    
    UI 로직과 비즈니스 로직의 명확한 분리를 통해 코드의 응집도를 높이고 결합도를 낮출 수 있습니다.
    
    `AAC ViewModel`을 통해 UI의 수명 주기에 안전하게 데이터를 관리할 수 있고, 구성 변경에도 대응하기 용이합니다.
    
## Network

### Retrofit

- **선정 이유**
    
    타입 안전성을 보장하는 강력한 HTTP 클라이언트로, API 인터페이스 정의만으로 네트워크 요청을 쉽게 처리할 수 있습니다.
    
    코루틴 및 다양한 데이터 직렬화 라이브러리와의 뛰어난 통합성을 제공하여 생산성을 크게 향상시킬 수 있습니다.
    

### OkHttp Interceptor

- **선정 이유**
    
    Retrofit의 기반이 되는 OkHttp의 Interceptor 기능을 활용하여, 네트워크 요청/응답에 대한 로깅, 인증 토큰 추가, 캐싱 처리 등 공통적인 네트워크 작업을 중앙에서 효율적으로 처리할 수 있습니다

## Libraries

### Kotlinx Serialization

- **선정 이유**
    
    Kotlin 공식에서 제공하는 라이브러리로서, **Kotlin 언어에 최적화된 Null Safety를 기본 지원**하여 안정적인 데이터 처리가 가능합니다.
    
    리플렉션 없이 **컴파일 타임에 코드를 생성**하므로 런타임 성능 오버헤드를 줄일 수 있습니다.
    
    Retrofit과 같은 다른 라이브러리와의 Converter.Factory를 통한 간편한 통합을 제공합니다.
    

### Coil

- **선정 이유**
    
    Kotlin-first 디자인으로 Coroutines와의 뛰어난 호환성을 제공합니다.
    
    다른 라이브러리 대비 경량화되어 앱 빌드 사이즈 감소가 가능합니다. 

   Kotlin-first 기반의 이미지 로딩 라이브러리를 도입하여, 다른 Kotlin-first 라이브러리 도입 시 학습 곡선을 최소화하고 개발의 연속성을 확보하고자 합니다.

### ViewPager2, TabLayout

- **선정 이유**
    
    RecyclerView 기반으로 효율적인 메모리 관리 및 뷰 재사용이 가능합니다.

    뷰의 생명주기 관리를 자동화합니다.

    스와이프를 통한 화면 전환을 제공합니다.

### SwipeRefreshLayout
- **선정 이유**

    사용자는 리스트를 아래로 끌어내리는 익숙한 제스처를 통해 새 데이터를 불러올 수 있습니다.
   
    RecyclerView와 함께 쉽게 사용 가능하며, 갱신 로직도 간결하게 구현할 수 있습니다.


### NaverMap SDK   
- **선정 이유**
    타 지도 앱 대비 미려한 디자인을 가집니다   
    다양한 커스터마이징 api를 제공하여 간단하게 구현할 수 있습니다

### Lottie, Shimmer
- **선정 이유**
    애니메이션 속성(재생, 정지, 반복 등)을 코드로 유연하게 제어할 수 있습니다.
    
    복잡한 애니메이션도 코드 작성 없이 쉽게 구현 가능합니다.  

## Async Programming

### Coroutines

- **선정 이유**
    
    Android의 비동기 프로그래밍을 위한 공식 권장 솔루션입니다.
    
    콜백 지옥을 피하고 동기 코드처럼 비동기 코드를 작성할 수 있게 하여 코드의 가독성과 유지보수성을 크게 향상시킵니다.
    
    수명 주기 인식을 통해 메모리 누수를 방지할 수 있습니다.

### Flow
- **선정 이유**
    Flow에서 제공하는 debounce 기능을 활용하며, Jetpeck Compose와의 원활한 통합을 위해 사용되하였습니다.

### LiveData
- **선정 이유**
    Android 생명주기를 인식하여 리소스 자동 정리가 가능하며, MVVM의 Observer 패턴을 활용하기 위해 Jetpack에서 공식적으로 제공합니다. 

## Logging

### Timber

- **선정 이유**
    
    클래스 이름을 기반으로 자동으로 tag를 생성하기 때문에 수동으로 생성할 필요가 없습니다.

    APP APK 릴리즈 할 때 로그 출력을 방지할 수 있습니다.

### Firebase Analytics

- **선정 이유**
    
    Google Analytics의 통합, 추후 BigQuery 연동에 대비하여 로그 원시데이터를 별도의 서버 없이 다룰 수 있습니다. 
    Google에서 제공하는 SDK가 강력합니다

### Firebase Crashlytics

- **선정 이유**

    간편한 설정으로 앱이 비정상 종료가 되었을 때 즉시 개발자에게 알릴 수 있으며, 
    비정상 종료가 발생한 사용자의 기종, 여유 RAM, 여유 저장공간 등의 부가적인 정보까지 자동으로 수집합니다

## Messaging & Push Notification
### Firebase Cloud Messaging (FCM)
- **선정 이유** 

    **FCM**은 Google이 제공하는 강력한 클라우드 메시징 솔루션으로, 대규모 사용자에게 안정적이고 효율적인 푸시 알림 전송을 보장합니다.    
    Firebase Analytics 등 다른 Firebase 서비스와의 손쉬운 통합을 통해 개발 편의성을 높이고, 일관된 사용자 경험 분석 및 문제 해결 환경을 제공합니다.    
    Android OS 수준에서 최적화되어 있어, 푸시 알림 수신 시 기기의 배터리 소모를 최소화하여 사용자에게 부담을 주지 않습니다.     
    

## Test

### 단위 테스트 (Unit Test) - JUnit 5, MockK

- **선정 이유**:
    - **JUnit 5**
        
        Kotlin 프로젝트에서 단위 테스트를 작성하기 위한 표준 프레임워크입니다. 유연하고 강력한 테스트 기능을 제공합니다.
        
    - **MockK**
        
        Kotlin 친화적인 모킹 라이브러리로, 테스트 시 외부 의존성을 격리하고 특정 행동을 모의(mock)함으로써, 단위 테스트를 더 쉽고 효과적으로 작성할 수 있게 합니다.


## Distribution

### Google Play Store

- **선정 이유**:   
    
    Android 생태계에서 가장 크며, 유저 MAU, 설치된 사용자 수와 같은 간단한 통계를 제공합니다. 
    자체적으로 제공하는 콘솔에서 간편하게 앱을 배포할 수 있습니다

## Dependecy Injection

### Metro

- **선정 이유**:   

향후 KMP, 혹은 CMP로 마이그레이션을 대비하여 공식적으로 MultiPlatform을 지원하는 라이브러리를 선택했습니다.   
현재 MultiPlatform 환경에서 주로 쓰이는 Koin은 컴파일 타임 검증을 제공하지만 실제 의존성 주입은 런타임에서 수행하는 한계가 있습니다.    
Metro는 Dagger 기반의 라이브러리로, 컴파일 타임에 모든 의존성 주입을 수행합니다.   

또한 Metro는 kapt/ksp를 사용하지 않고 자체 컴파일러 플러그인을 사용하여 Anvil / Kotlin Injection 대비 30-70% 빌드 속도가 더 빠릅니다.   
참고 : https://zacsweers.github.io/metro/latest/performance/

