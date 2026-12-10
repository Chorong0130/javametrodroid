# javametrodroid 🚇

> 서울 열린데이터광장의 **실시간 지하철 도착 정보 API**를 호출해, 역명과 노선을 입력하면 상행·하행 열차 도착 정보를 한 화면에 보여 주는 Android 앱입니다.

## 주요 기능

- 역명 + 노선을 입력하고 「확인」을 누르면 실시간 도착 정보를 조회합니다.
- 응답을 **상행(내선) / 하행(외선)** 으로 나눠 정리합니다.
- 종착역이 조회한 역인 열차(도착 정보가 의미 없는 열차)는 목록에서 제외합니다.
- 열차별로 열차번호 · 종착역 · 현재 위치 · 도착 예정 시간을 표시합니다.
- `System.out`을 `TextView`로 리다이렉트해, 콘솔 출력 코드를 그대로 화면에 찍습니다.

## 실행 전 준비

`MainActivity`의 API URL에 있는 `APIKEY`를 [서울 열린데이터광장](https://data.seoul.go.kr)에서 발급받은 인증키로 바꿔야 동작합니다.

```java
String apiUrl = "http://swopenapi.seoul.go.kr/api/subway/APIKEY/json/realtimeStationArrival/0/16/" + stationInput;
//                                                     ^^^^^^ 인증키로 교체
```

- 사용 API: `realtimeStationArrival` (실시간 지하철 도착 정보)
- 인증키는 발급 후 사용 가능해지기까지 시간이 걸릴 수 있습니다.

## 지원 노선

1~9호선, 경의중앙선, 공항철도, 경춘선, 수인분당선, 신분당선, 우이신설선, 서해선, 경강선, GTX-A
(`MainActivity` 안 `Main.setStnCode()`의 노선 코드 맵에 정의되어 있습니다)

## 주요 파일

```
app/src/main/java/com/example/javametro/
├── MainActivity.java         화면 구성, 검색 버튼 처리, 노선 코드 맵, API 호출 시작
├── getData.java              OkHttp 요청 → Gson 파싱 → 상·하행 분류
├── metroTimestamp.java       조회한 열차 목록 보관 및 출력
├── train.java                열차 한 대의 정보(열차번호·종착역·현재위치·도착시간)
└── TextViewPrintStream.java  System.out → TextView 출력 연결
```

## 실행 방법

```bash
git clone https://github.com/Chorong0130/javametrodroid.git
```

Android Studio에서 열고 위 인증키를 넣은 뒤 실행합니다. `compileSdk 34`, `minSdk 24`, `targetSdk 34`.
API가 http라 `network_security_config.xml`에서 앱 전체의 평문(http) 통신을 허용해 두었습니다.

## 기술 스택

`Java` · `Android` (AppCompat) · `OkHttp` · `Gson` · 서울 열린데이터광장 Open API

## 라이선스

MIT
