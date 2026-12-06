<img src="./assets/header.svg" alt="정현수 | AI · Software — From data to working software" width="100%" />

<div align="center">

### 정현수 · AI / SW

<p>
  <img src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&amp;logo=python&amp;logoColor=white" alt="Python" />
  <img src="https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&amp;logo=typescript&amp;logoColor=white" alt="TypeScript" />
  <img src="https://img.shields.io/badge/React-202B3C?style=for-the-badge&amp;logo=react&amp;logoColor=61DAFB" alt="React" />
  <img src="https://img.shields.io/badge/Kotlin-7F52FF?style=for-the-badge&amp;logo=kotlin&amp;logoColor=white" alt="Kotlin" />
  <img src="https://img.shields.io/badge/Android-23483C?style=for-the-badge&amp;logo=android&amp;logoColor=3DDC84" alt="Android" />
  <img src="https://img.shields.io/badge/Unity-252A34?style=for-the-badge&amp;logo=unity&amp;logoColor=white" alt="Unity" />
  <img src="https://img.shields.io/badge/Git-F05032?style=for-the-badge&amp;logo=git&amp;logoColor=white" alt="Git" />
  <img src="https://img.shields.io/badge/GitHub_Actions-2088FF?style=for-the-badge&amp;logo=githubactions&amp;logoColor=white" alt="GitHub Actions" />
</p>

</div>

**데이터를 수집하고 검증해, 사용자가 쓸 수 있는 서비스로 연결합니다.**

컴퓨터공학을 전공하고 **SSAFY 16기 데이터 트랙**에서 데이터 엔지니어링과 AI 서비스를 개발하고 있습니다. Python과 SQL로 데이터를 수집·검증하고, 검색과 일정 관리처럼 사용자가 직접 쓰는 기능으로 연결합니다.

[프로젝트](#selected-projects) · [기술 스택](#tech-stack) · [자격증](#certifications) · [개발 경험](#experience)

<br />

## Selected Projects

### 웹툰파인더

웹툰을 검색하고 출처가 있는 답변을 제공하는 SSAFY 개인 프로젝트입니다. 작품 판본과 작가를 대조해 여러 출처의 데이터를 연결하고, RAG 답변에 근거를 표시했습니다. LangGraph로 도구 호출과 재계획 흐름을 구성하고, 작품과 독서 일정을 저장해 Google 캘린더에 등록할 수 있게 했습니다.

동일한 작품·질문·모델에서 색인 유무에 따른 근거 반환을 비교했습니다. Windows 한글 경로에서 Chroma 색인을 다시 열 때 발생한 오류를 재현하고 수정한 뒤 플래너 테스트 14개를 통과했습니다.

`Python` `FastAPI` `LangGraph` `Chroma` `Next.js`

### SSAFY 뉴스 데이터 파이프라인

팀 과제에서 RSS 수집·정제·PostgreSQL 적재를 구현했습니다. URL 고유 제약과 변경 감지 UPSERT로 중복을 막았고, 저장 중 오류가 발생하면 배치 전체를 롤백하도록 구성했습니다. 실제 RSS를 세 번 수집했을 때 신규 적재 후 50행이 유지됐고, PostgreSQL 통합 테스트를 포함한 테스트 12개가 통과했습니다.

후속 팀 배치 과제에서는 정상 입력 83건과 빈 입력 0건을 검증하고, 실행 이력과 재실행 체크섬을 확인해 제출 리포트를 작성했습니다.

`Python` `PostgreSQL` `Docker Compose` `pytest`

<br />

[![LocalHub](./assets/localhub.svg)](https://github.com/Moon-ye-rin/LocalHub)
**서울·경기 지역정보를 검색하고 대화·지도·커뮤니티로 연결하는 협업 프로젝트**

**담당 역할** — 팀 아이디어를 취합해 요구사항을 정리하고, AI 개발 도구에 전달할 구현용 프롬프트를 작성했습니다. 팀원들과 AI를 활용해 공동 개발했습니다. 아래는 팀이 함께 구현한 기능입니다.

| 프로젝트 기능 | 구현 내용 |
| :--- | :--- |
| AI 챗봇 | 대화 이력에서 지역·유형 조건을 이어받는 멀티턴 검색, OpenAI 연동 실패 시 로컬 검색으로 대체 |
| 경로 탐색 | OpenStreetMap·Overpass 도로망 기반 A* 경로 계산, 반복 경로 조회 캐시 |
| 응답 흐름 | 챗봇 응답과 경로 계산을 분리해 외부 경로 API 지연이 대화 응답에 영향을 주는 범위 축소 |
| 지역 데이터 | TourAPI 기반 서울·경기 지역정보, 검색·필터·서버 페이지네이션 |
| 커뮤니티 | 게시글·댓글·북마크, WebSocket 새 게시글 알림, 통계 대시보드 |

`Vue 3` `TypeScript` `FastAPI` `SQLAlchemy` `SQLite` `OpenAI API` `WebSocket`

[**Repository ↗**](https://github.com/Moon-ye-rin/LocalHub) · [챗봇 코드](https://github.com/Moon-ye-rin/LocalHub/blob/master/backend/app/services/chat_service.py) · [경로 탐색 코드](https://github.com/Moon-ye-rin/LocalHub/blob/master/backend/app/services/route_service.py)

<br />

[![AI Study Hub](./assets/ai-study-hub.svg?v=01)](https://ai-study-hub-284828.web.app/)
**SSAFY AI 교안과 실습·과제 풀이를 한곳에서 관리하는 개인 학습 플랫폼**

Jupyter Notebook 자료를 웹 학습 콘텐츠로 변환해, 개념 학습부터 코드 작성·자동 채점·오답 복습까지 하나의 흐름으로 연결했습니다.

| 핵심 영역 | 구현 내용 |
| :--- | :--- |
| 학습 콘텐츠 | Notebook 교안을 설명·그림·코드·실행 결과가 포함된 웹 콘텐츠로 변환하고 LangGraph·LangChain 기초 차시 추가 |
| 문제 풀이 | 실습·과제 10세트의 코드 편집, 공식 답안 기반 자동 채점, 선행 문맥·자동완성 지원 |
| 복습·평가 | 오답·헷갈림 노트, 월평 모의고사와 독립 진도 관리. 개념·시나리오 추론 평가 100문항 추가 |
| 데이터 동기화 | Google 로그인과 Cloud Firestore를 이용한 사용자별 풀이·학습·복습 상태 저장 |
| 빌드·배포 | Notebook 변환·무결성 검사·HTTP 스모크 테스트 후 GitHub Actions에서 Firebase Hosting 자동 배포 |

`Python` `JavaScript` `Jupyter Notebook` `Firebase Auth` `Cloud Firestore` `GitHub Actions`

[**Live Site ↗**](https://ai-study-hub-284828.web.app/) · `Private Repository`

<br />

[![Carbon Neutral Mobile Game](./assets/carbon-game.svg)](https://github.com/MobileGameInha/Capstone-Mobile-Game)
**탄소중립을 타일 게임의 규칙과 시각 효과로 풀어낸 교육형 캐주얼 게임**

- **게임 시스템** — 타일 입력·점수·탄소 게이지, 피버 모드, 조력자·방해자, 스테이지·챌린지
- **서비스 기능** — 경험치·골드 서버 반영, 랭킹, 탄소중립 스토리와 로딩 정보
- **확인된 개인 기여** — 자동 로그인, 아이디 저장, ESC 프롬프트 구현 ([PR #14](https://github.com/MobileGameInha/Capstone-Mobile-Game/pull/14))
- **성과** — 캡스톤 프로젝트 우수상 *(기존 포트폴리오 기재)*

`Unity` `C#` `Mobile Game` `Team Project`

[**Repository ↗**](https://github.com/MobileGameInha/Capstone-Mobile-Game) · [게임 구성·실행 참고](https://github.com/MobileGameInha/Capstone-Mobile-Game/blob/main/README.md)

<br />

[![Car-Give Android](./assets/car-give.svg)](https://github.com/Car-Give/Android)
**Kotlin 기반 Android 팀 프로젝트**

로그인·메인 화면의 Activity 구조와 Android UI 구성을 확인할 수 있는 저장소입니다. 프로젝트 의존성에 Retrofit·OkHttp·Gson·ViewModel이 구성되어 있습니다.

`Kotlin` `Android` `Gradle`

[**Repository ↗**](https://github.com/Car-Give/Android) · [앱 구성](https://github.com/Car-Give/Android/blob/master/app/build.gradle)

<br />

[![Data Next](./assets/data-next.svg?v=04)](https://github.com/yeoroJeong/Data_next)
**데이터·AI·SW 신입 채용 공고를 모으는 채용 보드**

공식 채용 정보를 수집하고, 신입 지원 가능 여부와 마감 상태를 검증해 게시하는 서비스입니다.

| 핵심 영역 | 프로젝트에 구현된 내용 |
| :--- | :--- |
| 데이터 수집 | 공식 채용 API, 채용 페이지, JSON-LD와 사이트맵을 활용한 공고 탐색 |
| 데이터 검증 | 공식 도메인·직무 역량·신입/인턴 조건·마감 상태 확인 |
| 예외 처리 | 원문 접근 실패 시 기존 공고를 즉시 삭제하지 않고 검토 큐에 기록 |
| 운영 자동화 | GitHub Actions로 하루 두 차례 갱신. 사이트 배포와 공고 피드를 분리하고 원격 피드 조회 실패 시 배포 데이터로 대체 |

`Python` `TypeScript` `React` `GitHub Actions`

[**Repository ↗**](https://github.com/yeoroJeong/Data_next) · [수집·검증 코드](https://github.com/yeoroJeong/Data_next/blob/main/automation/update_jobs.py)

<br />

[![Algorithm Study](./assets/algorithm-study.svg?v=05)](https://github.com/yeoroJeong/algorithm-study-code-review)
**풀이 제출부터 리뷰까지 이어지는 알고리즘 스터디**

주차별 문제 풀이와 코드 리뷰를 함께 기록하는 팀 저장소입니다. 개인 풀이와 함께, 반복되는 스터디 운영을 자동화한 구조를 확인할 수 있습니다.

- **문제 해결** — 풀이와 접근 방법을 주차별로 기록. 14주차에는 C++ 스택 문제 풀이를 제출
- **협업 흐름** — PR 템플릿과 리뷰 가이드로 풀이 설명과 피드백을 구조화
- **반복 작업 자동화** — 주차 폴더 생성, 경로·문법·PR 형식 검사, 제출 현황 정리

`Python` `Git` `GitHub Actions` `Code Review`

[**Repository ↗**](https://github.com/yeoroJeong/algorithm-study-code-review) · [자동화 스크립트](https://github.com/yeoroJeong/algorithm-study-code-review/tree/main/scripts) · [리뷰 가이드](https://github.com/yeoroJeong/algorithm-study-code-review/blob/main/docs/review-guide.md) · [14주차 개인 풀이](https://github.com/yeoroJeong/algorithm-study-code-review/pull/83) · [15주차 과제 등록](https://github.com/yeoroJeong/algorithm-study-code-review/pull/85)

<br />

[![Algorithm Pro Tips](./assets/pro-tips.svg?v=06)](https://github.com/yeoroJeong/Algorithm_Pro_Tips)
**문제 조건에서 알고리즘 선택까지 연결하는 학습 가이드**

- 그래프 탐색·최단 경로·Union-Find·구간 질의 등 유형별 판단 기준 정리
- C++ STL의 사용 조건, 시간복잡도, API형 풀이 패턴 비교
- 검색·유형별 탐색·코드 예시 모달을 갖춘 웹 페이지 구성

`HTML` `CSS` `JavaScript` · 학습 주제: `C++` `Algorithms`

[**Repository ↗**](https://github.com/yeoroJeong/Algorithm_Pro_Tips)

<br />

### 그 밖의 SSAFY 프로젝트

- **Race Winter** — 3인 팀에서 Python 주행 후보를 개선하고, 트랙별 주행 로그와 소스 버전을 정리했습니다. 트랙 61의 파일 크기 제한을 충족한 후보는 로컬 5회 완주에서 중앙값 159.062초를 기록했습니다.
- **SSAFY DAY Manager** — 단답형 퀴즈 100문항을 추가하고, 문제 선택·풀이 화면을 분리해 진행자 답안 창과 동기화했습니다.
- **Lucky Notes** — 수신자별로 받은 편지 수에 맞춰 롤링페이퍼의 PDF 인쇄 레이아웃을 조정했습니다.
- **SQLPass** — SQLD 학습 대시보드에 개념별 복습 자료, 즉시 채점, 제한시간 시험, 오답 재풀이를 구현했습니다. [SQLPass 저장소](https://github.com/yeoroJeong/sqlpass)

<br />

## Tech Stack

**프로젝트에서 활용한 기술**

| 영역 | 활용 경험 |
| :--- | :--- |
| AI & Backend | FastAPI·LangGraph·Chroma로 RAG와 실행 흐름 구현. LocalHub에서 SQLAlchemy·SQLite·WebSocket 공동 활용 |
| Data & Automation | Python 기반 수집·정제, PostgreSQL UPSERT와 트랜잭션, Docker Compose·pytest 검증, 정기 실행 워크플로 |
| Web | TypeScript·React·Next.js 서비스 화면, LocalHub의 Vue 3, HTML·CSS·JavaScript 학습 도구 |
| Cloud | Firebase Authentication·Cloud Firestore 사용자 데이터 동기화, Firebase Hosting 배포 |
| Mobile & Game | Kotlin·Android UI 및 REST API 연동, Unity·C# 게임 로직 |
| Collaboration | Git 브랜치, Pull Request, 코드 리뷰, 가이드 문서 |

**학습 중** · Java, MySQL, 자료구조·알고리즘, 배치 데이터 처리

<br />

## Certifications

| 자격 | 발급 기관 | 취득·발급 |
| :--- | :--- | :--- |
| SQL 개발자 (SQLD) | 한국데이터산업진흥원 | 2026.12 |
| 데이터 분석 준전문가 (ADsP) | 한국데이터산업진흥원 | 2026.11 |
| AICE Associate | KT·한국경제신문 | 2026.10 |

## Experience

- **SSAFY 16기 데이터 트랙 · 서울캠퍼스 18반 반장** — 반 학습·행사 운영 및 5인 알고리즘 스터디 운영
- **Android 애플리케이션** — RecyclerView 목록, 화면 전환, 카메라·갤러리, REST API 연동 경험
- **Unity 2D 캡스톤 프로젝트** — 탄소중립 타일 게임 · 자동 로그인, 아이디 저장, ESC 프롬프트 구현 · **캡스톤 프로젝트 우수상**

[기존 포트폴리오 소스 ↗](https://github.com/yeoroJeong/profile/tree/master/Portfolio)

---

<sub>사용자 화면부터 데이터 처리까지, 서비스의 흐름을 이해하며 성장하고 있습니다.</sub>
