# 프라이데이 · F.R.I.D.A.Y.

김지호님 전담 AI 비서 — 음성으로 말하고, 음성으로 답하는 웹앱.
GitHub Pages에서 바로 열 수 있도록 서버 없이(정적 호스팅) 동작하도록 만든 버전입니다.

## 쓰는 법
1. 휴대폰 크롬에서 https://hyr738-rgb.github.io/friday-assistant/ 접속
2. 주소창 옆 자물쇠 → 마이크 **허용**
3. 크롬 메뉴 → **홈 화면에 추가** (앱처럼 실행)
4. 화면 가운데 오브를 누르고 말하면 됩니다. "프라이데이" 호출 대기도 지원.

## 되는 것 (서버 없이)
| 기능 | 동작 방식 |
| --- | --- |
| 음성 인식 | Chrome `SpeechRecognition` (https + Android Chrome 필요, iOS 크롬 미지원) |
| 음성 답변 | `speechSynthesis` (한국어 보이스 자동 선택, 톤 3종) |
| 날씨·브리핑 | Open-Meteo (충남 아산시 용화동 좌표) |
| 검색·개념 풀이 | 한국어 위키백과 API |
| PPT | PptxGenJS (CDN) → 실패 시 HTML 슬라이드 파일 |
| 사진 화질 개선 | Canvas 2배 업스케일 + 샤프닝 |
| 메모·연락처·기억 | 브라우저 localStorage |
| 타이머·계산·112 비상 | 오프라인에서도 동작 |
| 3D 홀로데스크·타깃 스캔·드론 | Canvas |

## 개인정보
- 서버가 없고, 저장되는 값(메모·연락처·기억·API 키)은 이 브라우저 안(localStorage)에만 남습니다.
- API 키를 넣어도 이 저장소나 서버로 전송되지 않습니다.
- 112 비상 버튼은 `tel:112` 링크를 여는 것까지만 합니다.

## 파일
- `index.html` — 앱 전체 (단일 파일)
- `manifest.webmanifest`, `icon.svg` — 홈 화면 추가용 아이콘/이름
