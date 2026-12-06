<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.png" />
  <img src="assets/banner-light.png" width="100%" alt="고우정 · AI Service Developer · 문제를 끝까지 파고드는 개발자. AI 서비스의 3D 파이프라인, 웹, 백엔드, 배포를 맡아 왔습니다. 내 코드 밖에서 생긴 문제도 원인이 보일 때까지 붙잡습니다. 고친 자리에는 다시 생기지 않도록 검사 · 롤백 · 테스트 · 도구를 남깁니다." />
</picture>

<a href="mailto:kiswj124@gmail.com"><img src="https://img.shields.io/badge/Email-kiswj124@gmail.com-27272A?style=flat-square&labelColor=52525B&logo=gmail&logoColor=white" alt="Email" /></a>

<br />

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/highlights-dark.png" />
  <img src="assets/highlights-light.png" width="100%" alt="Preface 앞뒤 오차 2.94 → 1.74 %IOD · DataMe 프로필 이력 조회 SQL 43 → 1번 · stop-stale-context 에이전트 실수 4/5 → 0/5" />
</picture>

</div>

<br />

## Projects

<table>
<tr>
<td width="200" valign="top">

<h3>Preface</h3>
7 members<br />
2026.10 – 11<br /><br />
<img src="https://img.shields.io/badge/AI-27272A?style=flat-square" alt="AI" /> <img src="https://img.shields.io/badge/3D-27272A?style=flat-square" alt="3D" /> <img src="https://img.shields.io/badge/FE-27272A?style=flat-square" alt="FE" />

</td>
<td valign="top">
<img src="assets/spacer.svg" align="right" width="1000" height="1" alt="" />

#### 휴대폰 영상 47초로 내 3D 얼굴을 만들고 원하는 부위를 바꿔 보는 성형 시뮬레이션

<mark>🏆 SSAFY 15기 전시발표회 발표 부문 2등 · 자율 프로젝트 반 1등</mark>

- **3D Pipeline**: 휴대폰 영상을 3D 얼굴로 만드는 과정을 개발해 GPU 워커에 올림. 옆모습 앞뒤 오차 **2.94&nbsp;→&nbsp;1.74 %IOD**
- **Capture · Edit · Tracking**: 웹 촬영, 얼굴 편집 슬라이더, 실시간 표정 트래킹 구현. 트래킹 프레임당 **58&nbsp;→&nbsp;15.8 ms**
- **UI Design**: 메인 · 작업실 · 편집실 화면 디자인과 구현

<a name="preface-end"></a>
</td>
</tr>
</table>

<table>
<tr>
<td width="200" valign="top">

<h3>DataMe</h3>
6 members<br />
2026.07 – 08<br /><br />
<img src="https://img.shields.io/badge/Planning-27272A?style=flat-square" alt="Planning" /> <img src="https://img.shields.io/badge/BE-27272A?style=flat-square" alt="BE" />

</td>
<td valign="top">
<img src="assets/spacer.svg" align="right" width="1000" height="1" alt="" />

#### 카카오톡 대화로 대화 성향 프로필을 만들고 그 프로필로 대화하는 AI

- **AI Chat API**: 프로필로 답하는 AI 대화 API와 SSE 스트리밍. Redis Lua로 중복 요청 차단
- **Performance**: 프로필 이력 조회 SQL **43&nbsp;→&nbsp;1⁠번**. 동시 요청이 10개에서 막히던 원인을 찾아 처리량 약 **3.1⁠배**. 대화 목록 p50&nbsp;**44⁠–⁠52&nbsp;→&nbsp;6⁠–⁠8&nbsp;ms**
- **Planning**: 아이디어, 사용자 흐름, ERD

<a name="datame-end"></a>
</td>
</tr>
</table>

<table>
<tr>
<td width="200" valign="top">

<h3>Journey Builder</h3>
5 members<br />
2026.08 – 09<br /><br />
<img src="https://img.shields.io/badge/Infra-27272A?style=flat-square" alt="Infra" /> <img src="https://img.shields.io/badge/CI%2FCD-27272A?style=flat-square" alt="CI/CD" />

</td>
<td valign="top">
<img src="assets/spacer.svg" align="right" width="1000" height="1" alt="" />

#### 자산·현금 흐름으로 은퇴 준비 상태를 진단하는 AI 재무 서비스

- **CI/CD**: MR마다 테스트, master는 자동 배포. 서버에 빠진 환경 변수는 이름으로 알려 줌
- **Safe Deploy**: API 경로까지 보는 헬스체크, 실패하면 `last-good` 이미지로 자동 롤백

<a name="journey-builder-end"></a>
</td>
</tr>
</table>

<table>
<tr>
<td width="200" valign="top">

<h3>stop-stale-context</h3>
Personal · MIT<br />
2026.11 –<br /><br />
<img src="https://img.shields.io/badge/Open_Source-27272A?style=flat-square" alt="Open Source" />

</td>
<td valign="top">
<img src="assets/spacer.svg" align="right" width="1000" height="1" alt="" />

#### AI 코딩 에이전트가 낡은 문서·주석·코드를 사실로 믿고 틀리는 문제를 커밋 단계에서 막는 CLI

- **Research**: 7명 팀 레포에서 실수를 재현하고 낡은 문장만 고친 비교 실험으로 원인 확인. 에이전트 실수 **4/5&nbsp;→&nbsp;0/5**
- **Tool**: LLM 없이 규칙만으로 커밋 · PR에서 낡은 흔적을 경고. 오탐을 걸러 경고 **146&nbsp;→&nbsp;22⁠줄**
- **Applied**: 6명 팀 레포 문서 정리. 에이전트 정답 **19/20&nbsp;→&nbsp;20/20**, 토큰 **−9⁠%**

<a name="stop-stale-context-end"></a>
</td>
</tr>
</table>

<table>
<tr>
<td width="200" valign="top">

<h3>PauseLog</h3>
2 members<br />
2026.05 – 06<br /><br />
<img src="https://img.shields.io/badge/Team_Lead-27272A?style=flat-square" alt="Team Lead" /> <img src="https://img.shields.io/badge/BE-27272A?style=flat-square" alt="BE" /> <img src="https://img.shields.io/badge/AI-27272A?style=flat-square" alt="AI" />

</td>
<td valign="top">
<img src="assets/spacer.svg" align="right" width="1000" height="1" alt="" />

#### 같은 구절을 읽은 다른 독자의 생각을 연결하는 교환 독서 플랫폼

- **Backend · AI**: 인증, 도서 검색, 독서 세션, AI 독서 리포트
- **Reliability**: 외부 도서 API 장애 격리(재조회 호출 **2&nbsp;→&nbsp;0⁠회**), 담당 영역 테스트 **26/26&nbsp;통⁠과**

<a name="pauselog-end"></a>
</td>
</tr>
</table>

<br />

## Tech Stack

| Area | Stack |
|:---|:---|
| **Backend** | ![Java](https://img.shields.io/badge/Java-ED8B00?style=flat-square&logo=openjdk&logoColor=white) ![Spring Boot](https://img.shields.io/badge/Spring_Boot-6DB33F?style=flat-square&logo=springboot&logoColor=white) ![Spring Security](https://img.shields.io/badge/Spring_Security-6DB33F?style=flat-square&logo=springsecurity&logoColor=white) ![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white) ![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white) ![Redis](https://img.shields.io/badge/Redis-DC382D?style=flat-square&logo=redis&logoColor=white) |
| **AI · 3D** | ![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white) ![Spring AI](https://img.shields.io/badge/Spring_AI-6DB33F?style=flat-square&logo=spring&logoColor=white) ![COLMAP](https://img.shields.io/badge/COLMAP-4B5563?style=flat-square) ![MediaPipe](https://img.shields.io/badge/MediaPipe-0097A7?style=flat-square&logo=mediapipe&logoColor=white) ![Three.js](https://img.shields.io/badge/Three.js-000000?style=flat-square&logo=threedotjs&logoColor=white) |
| **Frontend** | ![Next.js](https://img.shields.io/badge/Next.js-000000?style=flat-square&logo=nextdotjs&logoColor=white) ![React](https://img.shields.io/badge/React-149ECA?style=flat-square&logo=react&logoColor=white) ![Vue](https://img.shields.io/badge/Vue_3-4FC08D?style=flat-square&logo=vuedotjs&logoColor=white) ![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white) |
| **Infra** | ![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white) ![Nginx](https://img.shields.io/badge/Nginx-009639?style=flat-square&logo=nginx&logoColor=white) ![GitLab CI](https://img.shields.io/badge/GitLab_CI-FC6D26?style=flat-square&logo=gitlab&logoColor=white) |
| **AI Tools** | ![Claude Code](https://img.shields.io/badge/Claude_Code-27272A?style=flat-square&logo=anthropic&logoColor=white) ![Codex](https://img.shields.io/badge/Codex-412991?style=flat-square&logo=openai&logoColor=white) |

<br />

## Education · Awards · Certificates

<table>
  <tr><th align="left">Category</th><th align="left">Details</th></tr>
  <tr><td rowspan="2"><b>Education</b></td><td>삼성 청년 SW·AI 아카데미(SSAFY) 15기</td></tr>
  <tr><td>SK AI Dream Camp 2025 (초급)</td></tr>
  <tr><td rowspan="2"><b>Awards</b></td><td>SSAFY 15기 전시발표회 발표 부문 2등 (Preface, 2026.11)</td></tr>
  <tr><td>SSAFY 15기 자율 프로젝트 대전 2반 1등 (Preface, 2026.11)</td></tr>
  <tr><td rowspan="4"><b>Certificates</b></td><td>정보처리기사</td></tr>
  <tr><td>빅데이터분석기사</td></tr>
  <tr><td>ADsP</td></tr>
  <tr><td>TOEIC Speaking AL</td></tr>
</table>
