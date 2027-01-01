---
type: 학습 노트
tags: [학습, 자동화, 미니실습, Make]
date: 2026-12-20
---

# 학습-자동화-08 Make 무료 가입과 첫 모듈 실행

분류: [[학습-자동화 지도]]
이전/다음: [[학습-자동화-07 1주 돌아보기]] / [[학습-자동화-09 Make 예약 트리거와 데이터 매핑]]
관련: [[학습-자동화-07 1주 돌아보기]] · [[업무 자동화]] · [[학습-자동화-02 도구 지도]] · [[학습-자동화-05 뉴스 1건을 표와 JSON으로]]

## 오늘 이해한 것

- Make는 시나리오 안에 모듈을 놓고 `Run once`로 한 번 실행해 보는 자동화 도구다. 모듈이 한 번 처리하면 1 operation이고, 무료 요금제에서는 1 operation이 1 credit으로 계산된다.
- 모듈은 `Input`(들어온 값)을 받아 `Output`(내보낸 값)을 만든다. 값은 `Bundle 1` 안의 `Collection`(이름: 값 묶음) 모양으로 보이며, 1주차에 배운 JSON의 `{}` 모양과 같다.

## 직접 한 것

2주차 첫날, Make 무료 가입부터 첫 모듈 실행까지 폰으로 직접 했다(2026-12-20 23:03~23:21 KST).

### Make 무료 가입과 화면 탐색

- Make에 무료로 가입하고 `Subscription: Free`(무료 요금제)를 확인했다.
- 왼쪽 메뉴를 둘러봤다: `Dashboard`, `Analytics`, `Teams`, `SSO`, `Users`, `User roles`, `Settings`, `Subscription (Free)`, `Credit usage`, `Payments`.

### 첫 모듈 제작과 실행

- 외부 앱을 연결하지 않고 내장 모듈 `Tools → Set variable`을 직접 추가했다.
- `Variable name`에 `test`, `Variable value`에 `성공`을 입력하고 `Run once (▶)`로 실행해 성공했다.
- 실행 결과: `1 operation · 1 credit · 20.0 B`
  - `Input` — `Bundle 1`, `Collection`: `Variable name: test`, `Variable value: 성공`
  - `Output` — `Bundle 1`, `Collection`: `test: 성공`
- 1주차에서 배운 JSON 데이터 입출력(`{}` Collection, Input → Output)과 크레딧 계산(1 operation = 1 credit)을 실제 화면에서 확인했다.

### 폰 편집 화면 체감

- 세로 화면에서는 오른쪽 일부가 잘렸다.
- `Variable value` 입력 칸을 누르면 Make의 함수·변수 선택 팝업(`General functions`)이 입력 칸을 가렸다.
- `성공`을 적으려 할 때 커서가 위쪽 `Variable name` 칸(`test` 옆)으로 계속 튀어서, 여러 번 시도한 끝에 입력했다.
- 크롬이 아닌 삼성 브라우저에서 열렸고, 앞으로 복잡한 실습에서 막힐 수 있다는 우려가 있었다.

### 기록 한 줄

- 무엇을: 오늘 Make에 가입해서 첫 변수를 만들어 실행해 봄
- 왜: Make 화면 구성과 폰에서 편집 화면이 괜찮은지 직접 확인
- 걸린 시간: 5분
- 막힌 점: 폰 화면이다 보니 입력이 불편한 부분이 있고, 크롬이 아닌 삼성 브라우저에서 실행되어 이대로 하면 막히는 지점이 있을지 모름

## 결과물

- Make 무료 계정(Free 요금제)과 실행에 성공한 `Tools → Set variable` 모듈 1개
- 실행 결과 화면: Input `test` / `성공` → Output `test: 성공`, `1 operation · 1 credit`

## 막힌 점

- 폰 세로 화면에서 편집 화면 오른쪽이 잘리고, 함수 선택 팝업이 입력 칸을 가렸다.
- 커서가 다른 입력 칸으로 튀어 값을 입력하기 어려웠다.
- 삼성 브라우저에서 열려 앞으로 막히는 곳이 있을지 걱정됐다.

## 봇 정리

- 실습 안내와 기록 정리는 봇이 했고, 가입, 모듈 추가, 입력, 실행은 직접 했다.
- 피드백: 입력 칸을 누를 때 뜨는 `General functions` 팝업은 함수를 골라 넣는 기능이라, 그냥 글자를 적을 때는 팝업 바깥을 한 번 눌러 닫으면 입력하기 쉽다.
- 다음 실습 안내: 폰에서는 가로 화면이나 크롬으로 열어 보고, 가능하면 PC 화면도 함께 안내한다. 메뉴 순서는 폰 화면 기준으로 먼저 확인한다.

## 실습 캡처

![[학습-자동화-08-왼쪽메뉴-무료요금제.jpg]]
Make 왼쪽 메뉴와 My Plan의 Subscription이 Free인 화면

![[학습-자동화-08-Tools-모듈-목록.jpg]]
앱 목록에서 Tools를 검색해 찾은 화면

![[학습-자동화-08-Set-variable-설정.jpg]]
Tools의 Set variable 설정 창(Variable name, Variable value)

![[학습-자동화-08-실행결과-Input-Output.jpg]]
실행 결과: 1 operation · 1 credit, Input의 test·성공과 Output의 test: 성공
