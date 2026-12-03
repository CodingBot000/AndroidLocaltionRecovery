# Location Recovery Lab

**Android 위치 복구 엔진 · 오프라인 지도 렌더링 · 성능 최적화**

apk download link: [Download APK](https://github.com/CodingBot000/AndroidLocaltionRecovery/releases/latest/download/location-recovery-lab.apk)

GPS 이상치와 신호 손실 상황에서 언제 위치를 채택하고, 어디까지 추정하며, 언제 복구할지를 판단하는 Android 위치 처리 엔진입니다. Kotlin·Jetpack Compose로 구현했으며, 외부 지도 SDK 없이 국내 OpenStreetMap 10개 지역의 실제 도로망을 렌더링합니다.

Kotlin · Jetpack Compose · MVVM · Coroutines / StateFlow · Gradle Multi-Module · Macrobenchmark / Perfetto

[상세 아키텍처](docs/architecture.md#전체-9개-모듈) · [위치 알고리즘](docs/algorithm.md) · [성능 최적화](docs/refactor-performance.md) · [장애 분석](docs/stability-investigation.md)

## 핵심 성과

| **81.7%** 도로 매칭 처리 시간 감소 | **95.3%** Native Heap PSS 최대 관측값 감소 |
|---|---|
| GPS 관측 1건당 42.30 → 7.73µs · 서울 성수동 도로망을 주행 방향별로 나눈 18,490개 구간에서 JVM 7회 교대 측정한 중앙값 · 기존 판정 일치. [Spatial Grid 측정](docs/refactor-performance.md#jvm-도로-매칭) | 336,244 → 15,834KiB · Android 8의 앱 Heap 한도 48MiB에서 Streaming JSON Parsing만 적용한 빌드와 렌더링 수정 빌드의 최대 관측값 비교(각 13·12개 표본). [OOM 해결](docs/stability-investigation.md#핵심-사례-저메모리-지도-oom) |
| **83개** JVM·Android 단위 테스트 통과 | **9개** Gradle 모듈 · 의존성 자동 검사 |
| 최종 빌드의 위치 평가 결과 파일 5종이 기존 평가 결과와 바이트 단위로 일치. [자동화 검증](docs/verification.md#최신-구현-검증-요약) | 순수 Kotlin 코어, Compose 표현 계층, Android 위치 어댑터, 독립 HTTP 실험과 Benchmark 분리. [모듈 설계](docs/architecture.md#전체-9개-모듈) |

성능 수치는 각 최적화 당시의 명시된 환경과 비교 빌드에서 측정한 결과입니다.

## 시연 영상

**[▶ 시연 영상 보기 · YouTube](https://youtu.be/nnhd8XwGwLA)**

<a href="https://youtu.be/nnhd8XwGwLA"><img src="https://i.ytimg.com/vi/nnhd8XwGwLA/hqdefault.jpg" width="320" alt="Location Recovery Lab 시연 영상 썸네일"></a>

## 대표 시연 · 남산 터널 OL07

<p align="center">
  <a href="docs/demo/recovery-ui/ol07-tracking.png"><img src="docs/demo/recovery-ui/ol07-tracking.png" width="220" alt="OL07 28초 정상 추적 및 도로 매칭 위치"></a>
  <a href="docs/demo/recovery-ui/ol07-estimating.png"><img src="docs/demo/recovery-ui/ol07-estimating.png" width="220" alt="OL07 54초 GPS 신호 손실 및 DR 추정"></a>
  <a href="docs/demo/recovery-ui/ol07-recovered.png"><img src="docs/demo/recovery-ui/ol07-recovered.png" width="220" alt="OL07 73초 SIGNAL_RECOVERED 및 정상 추적 복귀"></a>
</p>
<p align="center">28초 정상 추적 &nbsp; | &nbsp; 54초 GPS 신호 손실·위치 추정 &nbsp; | &nbsp; 73초 정상 추적 복귀</p>

남산 터널의 실제 도로망을 바탕으로 가상 주행 중 GPS 신호가 장시간 끊기는 상황을 재현했습니다. 위치 추정 한도에 도달하면 추정을 중단하고, 유효한 GPS 관측이 이어지면 정상 추적으로 복귀하는 흐름을 실제 앱에서 검증했습니다.

시연은 **대표 사례(Demos) → OL07 → 5× → 재생(Play)** 으로 실행할 수 있습니다. **1×**는 가상 주행을 실제 시간과 같은 속도로, **5×**는 같은 GPS 입력을 가상 시각과 순서를 유지한 채 5배 빠르게 재생합니다. 배속 기능을 쓰면 같은 장애 상황을 더 짧은 시간에 반복 검증할 수 있습니다.

| 63초 추정 중단 | 71초 재획득 후보 | 주행 평가 결과 |
|:---:|:---:|:---:|
| <img src="docs/demo/recovery-ui/ol07-last-known.png" width="220" alt="OL07 63초 추정 중단"> | <img src="docs/demo/recovery-ui/ol07-recovering.png" width="220" alt="OL07 71초 재획득 후보"> | <img src="docs/demo/recovery-ui/ol07-complete-results.png" width="220" alt="OL07 주행 평가 결과"> |

[시연 및 다른 장애 시나리오](docs/demo.md) · [국내 10개 지도 스크린샷 기반 갤러리](docs/osm-visual-verification.md)

## 핵심 기술 성과

| 기술 영역 | 문제 해결 및 구현 |
|---|---|
| **위치 처리 엔진** | 위치가 갑자기 튀거나 이전 시각의 관측이 늦게 들어오거나 같은 관측이 반복되면 사용할 데이터를 선별합니다. GPS 위치 주변의 도로를 격자로 검색하고, 방향과 연결성을 비교해 Map Matching(도로 매칭)을 수행합니다. 신호가 끊기면 Dead Reckoning(위치 추정)으로 최대 15초간 위치를 추정하고, 분기가 모호하거나 한도에 도달하면 중단합니다. 유효한 관측이 연속으로 들어오면 위치를 다시 확인합니다. [알고리즘](docs/algorithm.md) |
| **지도·메모리 최적화** | 위치 판정용 도로망과 화면 표시용 도로 형상을 분리했습니다. 화면에 보이는 영역만 그리고 확대 수준에 따라 상세도를 조절하며, 미리 만든 도로 경로를 재사용합니다. Android 8의 앱 Heap 한도 48MiB 환경에서 메모리 부족과 운영체제의 앱 종료를 재현하고, Streaming JSON Parsing과 Software Canvas의 화면 영역 비트맵 재사용으로 대응했습니다. [렌더링 설계](docs/korea-map-design.md) · [저메모리 RCA](docs/stability-investigation.md#핵심-사례-저메모리-지도-oom) |
| **성능 계측·원인 분석** | Macrobenchmark·Perfetto·FrameTimeline으로 기동·지도 전환·주행을 분리 측정했습니다. 지도가 화면에 처음 표시된 시점과 UIAutomator가 접근성 정보로 지도 준비 완료를 감지한 시점을 따로 측정하고 캐시 대조 실험으로 지연 구간을 확인했습니다. 별도 렌더러 A/B에서는 기동·주행까지 비교해 수용 기준을 충족하지 못한 후보를 기각했습니다. [지도 전환 RCA](docs/recovery-ui-switch-rca.md) · [렌더러 선택](docs/rendering-memory-rca.md) |
| **Android 플랫폼·안정성** | LocationManager와 위치 Foreground Service를 연동하고, 현재 세션의 위치 콜백만 처리하도록 했습니다. SM-G975N에서 위치 서비스 시작·종료 20회를 반복해 서비스와 `LocationListener` 해제를 확인했습니다. Debug 장애 하네스로 ANR·Crash를 재현하고 ApplicationExitInfo·trace로 진단했습니다. Compose 계측에서 백그라운드 스레드의 UI 갱신 오류와 이후 화면 종료 중 발생한 내부 상태 오류를 구분해 테스트 실행 스레드와 UI 준비 조건을 수정했습니다. [Live 설계](docs/live-location.md) · [장애 분석](docs/stability-investigation.md) · [Compose RCA](docs/compose-slot-table-rca.md) |
| **네트워크 신뢰성** | 독립 JVM HTTP 경로 요청 실험에서 OkHttp로 타임아웃, 대기 간격을 조정하는 제한된 재시도, 요청 취소를 구현했습니다. 현재 요청과 경로 버전에 맞는 응답만 반영해 늦게 도착한 응답이 최신 경로를 덮어쓰지 않게 했습니다. MockWebServer 기반 테스트 17개로 장애 계약을 검증했습니다. [네트워크 설계·테스트](docs/network-reliability.md) |
| **회귀 테스트 및 CI** | JVM·Android 단위 테스트 83개, API 26·31·33·34·36 에뮬레이터의 플랫폼 계측, TalkBack 및 소형 화면 검증. 가상 주행에서 독립 평가와 앱의 위치 판정 결과를 대조하고 모듈 경계·APK·지도 및 주행 테스트 데이터·Lint·테스트를 GitHub Actions로 검증합니다. [검증 및 재현](docs/verification.md) · [CI](https://github.com/CodingBot000/AndroidLocaltionRecovery/actions) |

## 아키텍처

순수 Kotlin 코어와 Android 플랫폼·Compose UI를 분리했습니다. 기본 앱은 위치·인터넷 권한 없이 가상 주행을 재생합니다. 별도 Android 앱에서 실제 위치 수신과 위치 서비스 시작·종료를 검증하고, HTTP 장애는 독립 JVM 모듈에서 시험합니다. 가상 차량의 기준 위치는 오차 평가에 쓰고, 단순화한 도로 형상은 화면 표시에 씁니다.

**[9개 모듈의 상세 의존성 다이어그램과 데이터 흐름 →](docs/architecture.md#전체-9개-모듈)**

## 실행 검증

| 확인한 기능 | 검증 |
|---|---|
| 위치 판단·재생 | 남산 터널 가상 주행에서 GPS 신호 손실, 위치 추정 중단, 정상 추적 복귀를 검증했습니다. 기존 평가는 위치 판정 사례 84개와 데이터 로딩 오류 3개를 포함하며, 최종 빌드의 평가 파일 5종은 기존 결과와 바이트 단위로 일치했습니다. |
| Android 호환성 | Android 8·앱 Heap 한도 48MiB 환경에서 성수동 지도 기동 및 전환·재생 20회, API 31·33·34·36의 플랫폼 계측 |
| 실기기 기능 내구 | SM-G975N에서 성수동 지도 180초 가상 주행과 상태 초기화 10회, 지도 전환·재생 20회, 위치 서비스 시작·종료 20회 |

기능 검증과 별도로, PR #9 최종 빌드의 에뮬레이터 주행 성능은 PASS, 실기기 성능·메모리·실제 GPS 검증은 미확정으로 기록했습니다. [검증 근거와 환경별 측정 기록](docs/verification.md) · [최종 판정과 잔여 위험](docs/recovery-ui-final-acceptance.md)

## Quick Start

JDK 17, Android SDK 36, API 26 이상 기기 또는 에뮬레이터에서 기본 앱을 실행합니다.

```bash
./gradlew :app:assembleDebug
adb install -r app/build/outputs/apk/debug/app-debug.apk
adb shell am start -n lab.recovery.app/.MainActivity
```

[Live APK 실행](docs/live-location.md#실행-방법) · [테스트 및 재현 명령](docs/verification.md) · [전체 기술 문서](docs/index.md)

© OpenStreetMap contributors · 지도 파생 데이터 ODbL 1.0. [데이터 출처와 라이선스](data/osm/README.md)
