# 클래식 카드 게임 컬렉션 (Classic Card Game PWA)

외부 의존성 없이 순수 HTML5 Canvas와 Web Audio API로 구현된 오프라인 지원 클래식 카드 게임 PWA입니다.

## 지원 게임

- **솔리테어 (클론다이크 / Klondike)**
- **프리셀 (FreeCell)**
- **스파이더 (Spider)**
- **유콘 (Yukon)**
- **피라미드 (Pyramid)**
- **트라이픽스 (TriPeaks)**

## 주요 기능

- **클리어 보장 모드**: 해법이 존재하는 덱을 우선 생성합니다.
- **편의 기능**: 실행 취소(`Ctrl+Z`), 힌트(`H`), 자동 완성 기능을 제공합니다.
- **사운드 & 배경음**: Web Audio API 기반 효과음 및 5가지 배경음악 스타일(재즈 라운지, 오르골, 딥 앰비언트, 보사노바, 로파이 칠)을 지원합니다.
- **테마 & 다국어**: 3가지 테이블 색상(에메랄드, 네이비, 버건디)과 한국어/영어 전환(브라우저 언어 자동 감지) 및 게임별 규칙 도움말을 제공합니다.
- **기록 관리**: 게임별 Top 5 클리어 기록을 `localStorage`에 저장합니다.
- **PWA 및 오프라인 지원**: Service Worker(`sw.js`)와 `manifest.webmanifest`를 통해 앱 설치 및 오프라인 플레이가 가능합니다.

## 실행 방법

Service Worker 등록을 위해 로컬 정적 웹 서버로 실행하는 것을 권장합니다.

```bash
python3 -m http.server 8080
```

브라우저에서 `http://localhost:8080` 으로 접속하면 바로 플레이할 수 있습니다.

## 파일 구성

- `index.html`: 게임 로직, Canvas 렌더링, Web Audio 엔진, UI가 포함된 메인 애플리케이션
- `manifest.webmanifest`: PWA 매니페스트 설정
- `sw.js`: 오프라인 캐싱을 위한 Service Worker
- `icons/`: PWA 아이콘 리소스 (`192x192`, `512x512`)

## 라이선스

이 프로젝트는 [MIT License](./LICENSE)를 따릅니다.
