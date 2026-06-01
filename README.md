# ⚡ SENSOR LAB — 피지컬 AI 탐구 실험실

> 고등학교 「센서는 어떻게 판단하는가?」 수업 연계 인터랙티브 실습 앱

[![GitHub Pages](https://img.shields.io/badge/배포-GitHub%20Pages-blue?logo=github)](https://your-username.github.io/sensor-lab)
[![License](https://img.shields.io/badge/license-MIT-green)](LICENSE)

---

## 🖥 앱 미리보기

| 탭 | 기능 |
|---|---|
| **① 센서 시뮬레이터** | 슬라이더로 물리량 조절 → 센서 값 실시간 시각화, ADC 비트 비교, LED ON/OFF |
| **② 임계값 실험실** | 3가지 환경 조건 실험 → 평균값 자동 계산 → 최적 임계값 도출 |
| **③ 실험 기록지** | 모둠 데이터 입력 → 통계 자동 계산 → CSV 다운로드 |
| **④ AI 질문 도우미** | Claude AI에게 수업 관련 질문 (Anthropic API 키 필요) |

---

## 🚀 학생 사용 방법

### 방법 1: 바로 접속 (GitHub Pages)
```
https://your-username.github.io/sensor-lab
```
> 선생님이 공유한 링크를 클릭하면 바로 사용할 수 있어요!

### 방법 2: 로컬 실행
1. 이 저장소를 다운로드하거나 ZIP으로 받기
2. `index.html` 파일을 크롬/엣지 브라우저로 열기
3. 끝! (별도 설치 불필요)

---

## 🤖 AI 질문 도우미 사용법

1. [console.anthropic.com](https://console.anthropic.com) 접속
2. API 키 발급 (학생용은 선생님이 제공)
3. 앱 우측 상단 **「API 설정」** 패널에 키 입력
4. 수업 관련 질문을 자유롭게 입력

> ⚠️ API 키는 브라우저 localStorage에만 저장되며 어디에도 전송되지 않아요.

---

## 📚 수업 연계

| 수업 단계 | 앱 활용 |
|---|---|
| ② 사고확장 (15분) | 센서 시뮬레이터로 물리량→전기신호 변환 확인 |
| ③ 체험활동 (50분) | 임계값 실험실 + 실험 기록지 병행 사용 |
| ⑤ 마무리 (15분) | AI 질문 도우미로 궁금증 해결 |

---

## 🛠 GitHub Pages 배포 방법 (선생님용)

```bash
# 1. 이 저장소를 Fork 하거나 새 저장소 생성
# 2. index.html 업로드

# 3. GitHub 저장소 Settings → Pages
#    Source: Deploy from a branch
#    Branch: main / (root)
#    → Save

# 4. 배포 완료! 링크를 학생들에게 공유
#    https://your-username.github.io/sensor-lab
```

---

## 📁 파일 구조

```
sensor-lab/
├── index.html     ← 앱 전체 (단일 파일)
└── README.md      ← 이 파일
```

단일 HTML 파일로 구성되어 있어 **외부 서버 없이** 어디서든 실행 가능합니다.

---

## 📖 관련 수업 자료

- 강의 PPT: `피지컬AI_센서수업_강의PPT.pptx`
- 수업 스크립트: `sensor_class_script.docx`

### 참고 영상
- [아날로그→디지털 신호 변환](https://www.youtube.com/watch?v=WbdqCRlXOVk)
- [CDS 조도센서 사용법 (에듀이노)](https://www.youtube.com/watch?v=W1Ms9sgFIyQ)
- [틴커캐드 아두이노 강좌](https://www.youtube.com/watch?v=ShOLhjuPxn8)

---

## 📄 라이선스

MIT License — 수업 목적의 자유로운 사용·수정 허용

---

*고등학교 탐구형 찾진&멘토링 | 전기전자·로봇공학 계열*
