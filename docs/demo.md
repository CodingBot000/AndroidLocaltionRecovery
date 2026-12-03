# 실행 가이드 및 데모

[README](../README.md) · [지도 전체 화면](osm-visual-verification.md) · [Live 위치](live-location.md)

## OL07 시연

남산 터널에서 장시간 GPS 신호가 끊기는 가상 주행입니다. Dead Reckoning(위치 추정)을 시작한 뒤 한도에 도달하면 중단하고, 유효한 GPS 관측이 이어지면 정상 추적으로 돌아가는 흐름을 확인할 수 있습니다.

**1×**는 가상 주행을 실제 시간과 같은 속도로 재생합니다. **5×**는 GPS 관측의 가상 시각과 순서를 유지하면서 이벤트를 전달하는 실제 간격을 줄입니다. 같은 터널 장애를 더 짧은 시간에 반복 검증하기 위한 기능입니다. [배속별 재생 시험 기록](recovery-ui-validation.md#f4--성능과-기능-회귀)

1. 기본 앱의 **대표 사례** 또는 **Demos**에서 **OL07**을 선택해 주세요.
2. 지도 아래의 **1× ▾**를 눌러 **5×**를 선택한 뒤 **재생**을 눌러 주세요. 120초의 가상 주행은 명목상 약 24초이며, 실제 실행 시간은 기기와 처리 지연에 따라 달라집니다.
3. 상태 경계를 자세히 보려면 **일시정지**와 **Step**을 사용해 주세요. **지도 범례**에서 위치 출처별 표식을 확인하고 **진단 보기**에서 판정 로그를 읽습니다. 완료 후 **결과**에서 해당 가상 주행의 평가를 확인합니다.

| 관측한 가상 시각 | 화면과 실제 판정 |
|---:|---|
| 28초 | 정상 추적과 지도 매칭 위치.<br><br><img src="demo/recovery-ui/ol07-tracking.png" width="180" alt="OL07 28초 정상 추적과 지도 매칭 위치"> |
| 54초 | GPS 손실과 경로 기반 DR. 마지막 Fix 이후 6초, 추정 상한까지 9초.<br><br><img src="demo/recovery-ui/ol07-estimating.png" width="180" alt="OL07 54초 GPS 손실과 경로 기반 DR"> |
| 63초 | `DR_LIMIT`로 추정을 멈추고 마지막 확인 위치를 표시.<br><br><img src="demo/recovery-ui/ol07-last-known.png" width="180" alt="OL07 63초 추정 중단과 마지막 확인 위치"> |
| 71초 | 재획득 후보를 확인하는 중.<br><br><img src="demo/recovery-ui/ol07-recovering.png" width="180" alt="OL07 71초 재획득 후보"> |
| 73초 | `SIGNAL_RECOVERED`와 정상 추적 복귀.<br><br><img src="demo/recovery-ui/ol07-recovered.png" width="180" alt="OL07 73초 정상 추적 복귀"> |
| 120초 | 주행 완료. 매칭 정확도·커버리지의 분모와 해당 실행의 복구 지연을 표시.<br><br><img src="demo/recovery-ui/ol07-complete-results.png" width="180" alt="OL07 120초 주행 완료와 평가 결과"> |

## 기본 OSM 데모

기본 ODEMO_LONG(서울 성수동, 가상 180초)을 실행합니다. GPS 점프·신호 손실·재획득·경로 이탈과 복귀를 지도 및 진단 로그에서 확인합니다.

| 시나리오 | 관찰 내용 |
|---|---|
| ODEMO_LONG | 복합 위치 장애와 이탈·복귀 |
| OL02 | 판교 위치 점프 거부 · 32초<br><br><img src="demo/recovery-ui/ol02-jump.png" width="180" alt="OL02 32초 판교 위치 점프 거부"> |
| OL06 / OL07 | 남산 터널의 짧은·긴 손실 |
| OL08 | 수영강 교량 위 정차·손실 |
| OL10 | 삼성동 평행도로의 모호한 매칭 · 첫 관측<br><br><img src="demo/recovery-ui/ol10-ambiguous.png" width="180" alt="OL10 첫 관측에서 삼성동 평행도로의 모호한 매칭"> |
| OL13 | 수서 나들목의 이탈 및 재탐색 권고 44초와 복귀 67초<br><br><img src="demo/recovery-ui/ol13-departure.png" width="140" alt="OL13 44초 경로 이탈 및 재탐색 권고"> <img src="demo/recovery-ui/ol13-return.png" width="140" alt="OL13 67초 경로 복귀"> |

Follow, Overview, Free 및 재생·일시정지·Step·Reset·배속 조작을 지원합니다. [지도 갤러리](osm-visual-verification.md) · [최종 캡처 환경과 실제 판정](recovery-ui-validation.md#f6--실제-화면과-문서)

## 합성 DEMO_LONG 재현 (기존 회귀)

시나리오 선택에서 합성 **DEMO_LONG**을 선택한 뒤 재생을 눌러 주세요. 1×에서 3분, 5×에서 약 36초가 걸립니다. 판정 경계를 정밀하게 확인하려면 일시정지하고 한 단계씩 실행해 주세요.

| 가상 시각 | 화면에서 확인할 내용 |
|---:|---|
| 0–30초 | 도심 구간 가감속·정차·회전 |
| 32–49초 | 좌표 흔들림, 39초 위치 점프 거부, 저품질 관측 |
| 55–80초 | 고속화도로 주행 |
| 84–96초 | 신호 손실 및 DR, 96초 추정 한도 |
| 106–109초 | 첫 불량 관측 거부, 연속 정상 관측으로 재획득 |
| 131–157초 | 계획 외 분기에서 경로 이탈 권고 |
| 157–180초 | 계획 경로 재합류·복귀 판정, 주행 종료 |

카메라 **전체 경로**는 계획 경로 전체를 맞춥니다. 확대·축소 또는 지도 끌기는 수동 탐색으로 전환하고 **차량 추적**은 채택·추정 위치로 돌아옵니다. 지도 테마와 가상 실제 위치 표시는 재생 중에도 바꿀 수 있습니다. 판정과 요약은 **진단 보기** 및 주행 종료 후 **결과**에서 확인합니다.

[장시간 합성 주행 정량 평가](extended-evaluation-report.md) · [합성 지도와 시나리오 설계 이력](map-and-scenarios.md)
