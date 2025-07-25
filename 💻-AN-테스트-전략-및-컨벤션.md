# Test Convention

### 테스트 코드 컨벤션

---

- 테스트 라이브러리는 `JUnit5`,  `AssertJ`, `mockK`를 사용한다.
- `Mock` vs `Fake 객체`는 필요한 경우 결정한다.
- UI 테스트는 생략한다.
- 기본적으로 ViewModel, Repository의 테스트만 작성한다
- 눈으로 확인하기 어려운 테스트는 선택적으로 Espresso를 이용하여 UI 테스트를 작성한다. 
- 테스트 메서드 명은 한글로 given, when, then 형식을 지켜서 작성한다.
    - ex) `~일 때 ~이면 ~이다`
- push 시 구현한 부분에 대한 성공하는 테스트를 꼭 포함한다.
- given, when, then을 주석으로 표시한다.
    - given, when, then이 명확하지 않은 경우 , 기호로 한 줄에 같이 표기한다.
    - ex) `// given, when`