---
title: "[QA 02] 식물 등록 하나로 이해하는 테스트 레벨 5가지 | Test Levels"
description: "잎로그의 식물 등록 기능을 예로 컴포넌트, 컴포넌트 통합, 시스템, 시스템 통합, 인수 테스트를 비교한다."
date: 2026-12-27 09:00:00 +0900
categories: [QA, Testing Fundamentals]
tags: [istqb, test-levels, ios, leaflog]
---

식물을 등록했는데 마지막으로 물을 준 날짜가 다르게 표시된다면 어디부터 확인해야 할까? 앱 안에서 날짜를 전달하는 부분을 볼 수도 있고, 서버에 저장된 값을 다시 조회해 볼 수도 있다. 같은 기능이라도 **어디까지를 테스트 대상으로 삼고 무엇을 확인하려는지**에 따라 테스트 레벨이 달라진다.

ISTQB CTFL v4.0.1은 통합 테스트를 두 가지로 나누어 총 다섯 가지 테스트 레벨을 구분한다. 여기서는 내가 개발한 **잎로그(LeafLog) iOS 앱을 하나의 시스템**으로, Supabase를 외부 서비스로 두었다. 아래 질문은 실제 코드를 바탕으로 설계한 테스트 예시다.

*The same plant registration feature can be tested at five levels. What changes is the scope and purpose of each test. In these examples, the LeafLog iOS app is the system under test and Supabase is an external service. The questions are proposed tests based on the code.*

## 1. 컴포넌트 테스트 · Component Testing

**개별 기능이 독립적으로 잘 동작하는가?**

단위 테스트(Unit Testing)라고도 한다. 주로 개발자가 함수나 클래스 같은 작은 단위를 다른 부분과 분리해 검증한다.

잎로그의 [PlantDBManager.swift](https://github.com/Jooslin/LeafLog/blob/main/LeafLog/LeafLog/Network/Supabase/PlantDBManager.swift)에는 급수 주기를 검사하는 코드가 있다.

```swift
guard (1...365).contains(input.wateringIntervalDays) else {
    throw AuthError.plantFailed("급수 주기는 1일 이상 365일 이하로 입력해 주세요.")
}
```

이 조건을 별도 함수로 분리한다면 서버 연결 없이도 경계값을 확인할 수 있다.

| 급수 주기 | 기대 결과 |
| --- | --- |
| 0일 | 거부 |
| 1일, 365일 | 허용 |
| 366일 | 거부 |

개발 중 발견한 결함은 바로 수정해 별도 보고서를 생략하기도 한다. 기록 여부는 팀의 정책에 따라 달라진다.

**TDD(Test-Driven Development)**는 개발 방식이다. 실패하는 테스트를 먼저 작성하고(Red), 통과하는 최소한의 코드를 구현한 뒤(Green), 동작을 유지하면서 코드를 개선한다(Refactor). 구현 후에 단위 테스트를 작성할 수도 있으므로 모든 단위 테스트가 TDD에 해당하지는 않는다.

*Component testing checks one unit in isolation. Extracting the interval check would let us test 0, 1, 365 and 366 days without a server. Separate defect reports depend on team policy. TDD describes how we develop the code in a repeating cycle of writing a failing test, making it pass and refactoring.*

## 2. 컴포넌트 통합 테스트 · Component Integration Testing

**앱 내부의 구성 요소들이 데이터를 올바르게 주고받는가?**

통합 테스트를 설계할 때 아키텍처를 검토하는 이유는 어떤 구성 요소가 어느 데이터를 주고받는지 파악하기 위해서다.

잎로그의 [PlantService.registerPlant](https://github.com/Jooslin/LeafLog/blob/main/LeafLog/LeafLog/Service/Plant/PlantService.swift)는 식물을 저장한 뒤, 반환받은 식물 ID로 물 주기 기록을 저장한다.

- 식물 저장 결과로 받은 ID가 물 주기 기록에도 그대로 전달되는가?
- 사용자가 입력한 마지막 물 주기 날짜가 해당 식물의 기록에 전달되는가?

여기서는 앱 내부의 서비스와 데이터 관리 모듈 사이에 초점을 둔다. 외부 서버의 응답은 테스트용으로 대체할 수 있다.

*Component integration testing checks interactions inside the app. Does the service pass the ID returned by the plant module and the selected watering date to the care record module?*

## 3. 시스템 테스트 · System Testing

**앱 전체가 요구사항대로 동작하는가?**

통합된 앱을 대상으로 기능뿐 아니라 성능, 사용성 같은 비기능적 특성도 확인한다. 예를 들어 다음과 같은 사용자 흐름을 처음부터 끝까지 검증할 수 있다.

1. 식물 이름과 마지막 물 주기 날짜를 입력하고 등록한다.
2. 홈 화면에서 새 식물을 선택한다.
3. 앱을 다시 실행한 뒤에도 해당 식물에 입력한 날짜가 표시되는지 확인한다.

*System testing evaluates the whole app, including functional and non-functional characteristics. After registering a plant and reopening the app, does the correct watering date still appear for that plant?*

## 4. 시스템 통합 테스트 · System Integration Testing

**앱과 외부 서비스가 약속한 방식으로 데이터를 주고받는가?**

이번에는 잎로그와 Supabase의 연결을 확인한다. 앱에서 급수 주기를 7일로 설정해 등록했을 때, Supabase의 `plants` 테이블에 7일로 저장되고 앱이 서버의 응답을 `MyPlant` 객체로 읽어 들일 수 있는지 검증한다.

같은 저장 기능이라도 **앱 내부 모듈 간의 전달**을 보면 컴포넌트 통합 테스트, **앱과 Supabase 간의 요청과 응답**을 보면 시스템 통합 테스트다.

*System integration testing checks the boundary between the app and an external service. Does Supabase store the seven-day interval, and can LeafLog decode the response into a `MyPlant` object?*

## 5. 인수 테스트 · Acceptance Testing

**사용자가 실제 목적을 달성할 수 있고, 제품을 사용할 준비가 되었는가?**

인수 테스트는 사용자나 고객의 필요를 충족하는지 확인하고 인수 또는 배포 여부를 판단하는 데 도움을 준다. 시스템 테스트와 같은 화면을 보더라도 판단 기준이 달라진다.

| 구분 | 마지막 물 주기 날짜를 확인하는 이유 |
| --- | --- |
| 시스템 테스트 | 입력한 날짜가 올바른 식물에 표시되는지 검증한다. |
| 사용자 인수 테스트 | 여러 화분을 관리하는 사용자가 기록을 보고 어떤 화분에 언제 물을 줬는지 구분할 수 있는지 확인한다. |

*Acceptance testing evaluates whether the product meets user needs and is ready for deployment. A system test checks that the date is displayed correctly. A user acceptance test asks whether someone managing several plants can tell which plant they watered and when.*

### 알파 테스트와 베타 테스트 · Alpha and Beta Testing

둘 다 정식 출시 전에 사용자 피드백을 받을 수 있는 인수 테스트의 유형이다. 이름은 그리스 문자의 첫 번째 글자 α와 두 번째 글자 β에서 왔다. 일반적으로 알파가 먼저지만 베타만 진행할 수도 있다.

| 유형 | 테스트 환경 | 잎로그에 적용한다면 |
| --- | --- | --- |
| 알파(α) | 개발 조직이 마련한 환경 | 초대한 사용자나 독립 테스트 팀이 준비된 기기에서 식물을 등록한다. |
| 베타(β) | 사용자의 실제 환경 | 사용자가 TestFlight로 앱을 받아 자신의 아이폰에서 식물을 관리한다. |

*Alpha testing takes place in an environment provided by the developer organization. Beta testing takes place in users’ own environments. The names follow the first two Greek letters, but a beta test can take place without an earlier alpha test.*

## 참고 자료 · References

- [ISTQB CTFL Syllabus v4.0.1](https://istqb.org/wp-content/uploads/2024/11/ISTQB_CTFL_Syllabus_v4.0.1.pdf) — §2.1.3, §2.2.1
- [ISTQB CTFL Syllabus v3.1.1](https://istqb.org/wp-content/uploads/2024/11/ISTQB-CTFL_Syllabus_2018_v3.1.1.pdf) — §2.2.4, Alpha and beta testing
- [LeafLog · GitHub](https://github.com/Jooslin/LeafLog)

