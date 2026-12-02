<div align="center">

# 사이드포커스 (SideFocus)

**측면 자세 인식 기반 집중 관리 앱**

책상 옆에 세운 스마트폰 하나로 공부 중 거북목을 알려 주고, 공부 시간과 자세를 함께 기록합니다.

건국대학교 2026학년도 2학기 졸업프로젝트 I (3177-003) · 3조

</div>

## 프로젝트 소개

공부 타이머는 공부 시간만 남기고, 자세 교정 앱은 자세만 봅니다. 전용 센서는 정확하지만 기기를 사서 몸에 붙여야 합니다.
사이드포커스는 **추가 장비 없이** 스마트폰 측면 카메라로 자세를 판정하고, 그 결과를 **공부 세션 기록과 함께** 남깁니다.

- **장비 없이**: 스마트폰 카메라로 옆모습을 보고 판정
- **공부 시간과 자세를 함께**: 예) 공부 1시간 중 바른 자세 72%
- **영상은 폰 안에서만**: 카메라 영상은 기기에서 처리하고 서버에는 숫자만 저장

## 주요 기능

| 기능 | 설명 |
| --- | --- |
| 자동 세팅 | 귀·어깨·골반이 보이는 구도로 3초 안정되면 자동으로 공부 시작 |
| 실시간 자세 판정 | 바른 자세 / 거북목 / 자리비움을 폰 안에서 판정하고 화면 색·문구·소리·진동으로 알림 |
| 순수 공부 시간 | 자리비움·일시정지·인식 불안정 구간을 뺀 시간만 집계 |
| 세션 리포트 | 공부 시간, 바른 자세 비율, 알림 횟수, 시간 순 자세 흐름 |
| 일별 통계 | 한국 시간 기준 달력, 날짜별 세션 목록 |
| 서버 동기화 | 회원가입 없는 기기 인증, 판정 기준값 버전 배포, 세션 저장과 통계 |

### 자세 판정 방식

MediaPipe Pose로 옆모습의 골반·귀·코 좌표를 찾아 두 각도를 계산합니다.

1. **골반→귀 기울기** (기준 15°): 머리를 내밀거나 허리를 숙이면 커짐
2. **고개 숙임 (귀→코)** (기준 42°): 허리는 편 채 고개만 숙인 자세를 잡음

최근 5프레임 중앙값으로 흔들림을 줄이고, 최근 2초 중 70% 이상이 같은 판정일 때만 상태를 바꿉니다. 알림은 30초 간격으로 제한합니다.

## 데모

### 시연 영상

세팅 → 공부 중 자세 변화 → 자리비움 → 리포트 → 일별 통계 → 서버 DB 저장까지의 실제 사용 흐름입니다.

<!-- 여기에 시연 영상(mp4)을 끌어다 놓거나 영상 링크를 넣어 주세요. -->

### 앱 화면

| 세팅 | 공부 | 리포트 |
| :---: | :---: | :---: |
| <img src="https://github.com/princess-laundry/frontend/raw/main/docs/demo/01-setup.png" width="220"> | <img src="https://github.com/princess-laundry/frontend/raw/main/docs/demo/02-study.png" width="220"> | <img src="https://github.com/princess-laundry/frontend/raw/main/docs/demo/03-report.png" width="220"> |

| 통계 | 설정 | 서버 연결 |
| :---: | :---: | :---: |
| <img src="https://github.com/princess-laundry/frontend/raw/main/docs/demo/04-statistics.png" width="220"> | <img src="https://github.com/princess-laundry/frontend/raw/main/docs/demo/05-settings.png" width="220"> | <img src="https://github.com/princess-laundry/frontend/raw/main/docs/demo/06-server-connected.png" width="220"> |

### 서버 저장 확인

<img src="https://github.com/princess-laundry/frontend/raw/main/docs/demo/07-server-db.png">

## 시스템 구성

```
┌──────────────────────────┐      세션 요약 (숫자만)      ┌──────────────────────────┐
│  스마트폰 (Kotlin)        │ ───────────────────────────▶ │  서버 (C++ Drogon)        │
│  CameraX 5fps            │                              │  세션 저장 · 일별 통계     │
│  → MediaPipe Pose Lite   │ ◀─────────────────────────── │  판정 기준값 배포 (v2)     │
│  → Kotlin 판정기 → 알림   │        판정 기준값            │  PostgreSQL · Docker      │
│  Room에 먼저 저장         │                              └────────────▲─────────────┘
└──────────────────────────┘                                           │ 새 기준값 등록
                                                          ┌────────────┴─────────────┐
                                                          │  PC 분석 (Python)         │
                                                          │  촬영 영상으로 기준값 결정  │
                                                          └──────────────────────────┘
```

카메라 프레임, 관절 좌표, 각도 값은 폰 메모리에서 판정에만 쓰고 바로 버립니다.

## 레포지토리

| 레포 | 내용 | 기술 스택 |
| --- | --- | --- |
| [frontend](https://github.com/princess-laundry/frontend) | Android 앱 | Kotlin, Jetpack Compose, CameraX, MediaPipe, Room, WorkManager |
| [backend](https://github.com/princess-laundry/backend) | API 서버 | C++17 Drogon, PostgreSQL 16, Docker Compose, JWT |
| [ai](https://github.com/princess-laundry/ai) | 자세 판정기 | Python (분석·평가), Kotlin (앱용 판정 모듈), MediaPipe |

개발 과정은 각 레포의 커밋 이력에서 확인할 수 있습니다:
[frontend](https://github.com/princess-laundry/frontend/commits) · [backend](https://github.com/princess-laundry/backend/commits) · [ai](https://github.com/princess-laundry/ai/commits)

## 중간 검증 결과

팀원이 아닌 외부 테스터 3명의 영상에 기준값(15°·42°)을 고정한 채 평가했습니다.

| 지표 | 목표 | 결과 | 판정 |
| --- | --- | --- | --- |
| 자세별 정확도 | ≥ 85% | 바른 자세 90.4% · 거북목 96.1% (Macro F1 0.953) | 달성 |
| 거북목 미탐률 | ≤ 20% | 0% (거북목 구간 5건 모두 검출) | 달성 |
| 오탐 | ≤ 3회/시간 | 6.6회/시간 (18분 중 2회) | 미달 · 보완 중 |
| 처리 지연 p95 | ≤ 200ms | 측정 코드 연결 완료 | 측정 예정 |

자동 테스트: 서버 단위 71개 · 통합 93개 항목, 앱 39개 통과

## 참여 팀원

| 이름 | 학번 | 역할 |
| --- | --- | --- |
| 이지민 | 202312368 | 백엔드 서버 (backend) |
| 정유빈 | 202312376 | AI 자세 판정 (ai) |
| 신보연 | 202412362 | Android 앱 (frontend) |

컴퓨터공학부 · 지도교수 서재형 교수님

## 개발 기간

2026학년도 2학기 (2026.09 ~ 2026.12)
