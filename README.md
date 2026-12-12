# 파생상품투자권유자문인력 완강 체크리스트

파생상품투자권유자문인력 자격시험 대비 인강 진도율과 일일 학습 목표를 관리하기 위한 웹 체크리스트입니다.

🔗 **배포 페이지:** https://gud0217.github.io/derivatives-exam/

## 주요 기능
- **학습 시간 기준 진도율 계산:** 전체 53강(총 39시간 9분) 및 기본서 1~4권별 수강 진도율 자동 집계
- **시험일 기반 학습 플래너:** D-Day 계산 및 남은 기간 대비 오늘 목표 수강 시간(분) 안내
- **복습 체크표:** 완료한 강의마다 복습 1~3회를 체크(날짜 자동 기록)하고, 회차별·기본서별 복습 진행률과 오늘 복습 횟수 표시
- **학습 기록 시각화:** 연속 학습일(Streak) 및 최근 14일간 일별 수강 시간 막대그래프 표시
- **멀티 디바이스 실시간 동기화:** Firebase Realtime Database로 PC·모바일 어디서나 같은 진도 확인
- **함께 공부하는 사람별 진도:** 사람마다 진도를 따로 기록하고, 탭으로 서로의 진도를 확인
- **쓰기 권한 제어:** 누구나 진도를 볼 수 있고, 각자 구글 계정으로 로그인했을 때 자기 진도만 수정 가능
- **로컬 백업:** JSON 파일 내보내기 / 가져오기 지원

## 권한 구조
| 사용자 | 가능한 작업 |
|---|---|
| 방문자 (로그인 없음) | 모든 사람의 진도율·그래프·D-Day 보기 |
| 등록된 사람 (구글 로그인) | 자기 진도 체크, 시험일 변경, 가져오기 → 클라우드 저장 |

진도는 Realtime Database의 `users/{UID}`에 사람별로 저장됩니다.
쓰기 제한은 화면이 아니라 Firebase 보안 규칙([database.rules.json](database.rules.json))이 적용합니다.
`index.html`의 `MEMBERS`는 탭 표시용입니다.

## 사람 추가하기
1. 추가할 사람이 배포 페이지에서 구글 로그인을 하면 화면에 UID가 표시됩니다.
2. 그 UID를 `index.html`의 `MEMBERS`와 `database.rules.json`의 쓰기 규칙에 추가합니다.
3. `database.rules.json` 내용을 Firebase 콘솔의 Realtime Database > 규칙에 붙여 넣고 게시합니다.

## Firebase 설정
1. Firebase 콘솔에서 웹 앱을 등록하고 `firebaseConfig` 값을 `index.html`의 `FIREBASE_CONFIG`에 넣습니다.
2. Authentication에서 Google 로그인을 사용 설정하고, 승인된 도메인에 `gud0217.github.io`를 추가합니다.
3. 위의 "사람 추가하기" 순서대로 UID를 등록하고 규칙을 게시합니다.

카카오톡·네이버 앱 안의 브라우저에서는 구글이 로그인을 막으므로, 크롬이나 사파리로 열어야 합니다.

## 기술 스택
- HTML / CSS / Vanilla JavaScript (단일 정적 페이지)
- GitHub Pages (정적 웹 호스팅)
- Firebase Authentication (Google 로그인) + Realtime Database
