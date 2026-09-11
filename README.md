# 박시우 | Siwoo Park

두 번의 졸업작품에서 모두 팀장을 맡아 서버 구축과 AI API 연동을 담당한 신입 백엔드 개발자입니다. 개인 프로젝트는 GCP에 올려 직접 운영했습니다.

- 연락처: [sue020219@gmail.com](mailto:sue020219@gmail.com)
- 학력: 연성대학교 컴퓨터소프트웨어학과 학사(공학사) · 2026.02 졸업 · 4.23 / 4.5
- 수상: 2024 LINC 3.0 캡스톤디자인 경진대회 대상 (연성대학교 교내, 2024.11, Rubato)
- 논문: 한국인터넷정보학회 2024 춘계학술발표대회 학부생 논문 구두 발표 (제1저자, 2024.04) · [실험 코드](https://github.com/deltaomega02/meat-classification)

## 프로젝트

| 프로젝트 | 기간 | 인원 · 역할 | 주요 기술 | 내용 |
| --- | --- | --- | --- | --- |
| [MECHU](https://github.com/deltaomega02/mechu) | 2024년 1학기 | 3인 · 팀장 | Java · Android · SQLite | 채팅으로 메뉴를 추천받는 Android 앱 |
| [Rubato](https://github.com/deltaomega02/rubato) | 2024.06 ~ 2024.11 | 5인 · 팀장 | PHP · MySQL · GCP | 여행 일정 생성과 지도 동선 확인 Android 앱 (전문학사 졸업작품) |
| 코인 자동매매 ([AI 판단](https://github.com/deltaomega02/metis-ai-trader) · [규칙 기반](https://github.com/deltaomega02/metis-rule-trader) · [세대별 기록](https://github.com/deltaomega02/coin-autotrader-history)) | 2024.12 ~ 2026.09 | 개인 | Python · SQLite · GCP | AI 판단 버전과 규칙 기반 버전을 만들어 GCP에서 가동한 자동매매 프로그램 |
| [Orbit](https://github.com/deltaomega02/orbit) | 2025.06 ~ 2025.12 | 3인 · 팀장 | Python · Django REST Framework · MySQL · GCP | 코디 추천과 가상 착용 이미지 생성 모바일 앱 (학사 졸업작품) |
| [LINE 채팅 기반 한·일 언어학습 봇](https://github.com/deltaomega02/line-translator) | 2026.03 ~ 2026.07 | 개인 | Python · GCP Cloud Functions | LINE 대화 번역과 한국어 채점 · 교정 웹훅 봇 |

프로젝트가 이어진 흐름은 다음과 같습니다.

- **MECHU**: 서버 없이 앱이 AI API를 직접 호출
- **Rubato**: 서버를 두고 AI 호출과 데이터 저장을 서버로 이동 (PHP 스크립트, 프레임워크 없음)
- **Orbit**: 파일마다 반복하던 DB 연결과 공통 처리를 Django REST Framework로 통합, AI 응답은 JSON 모드로 받고 서버 코드가 다시 검증

## 사용 기술

| 분류 | 기술 |
| --- | --- |
| 언어 | Python · Java · PHP · JavaScript |
| 서버 | Django REST Framework · Spring · JSP |
| 모바일 | Android · React Native |
| 데이터베이스 | MySQL · Oracle · SQLite |
| AI | TensorFlow |
| 클라우드 플랫폼 | GCP · AWS |
| 운영 환경 | Linux · Apache |
