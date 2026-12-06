<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.png" />
  <img src="assets/banner-light.png" width="100%" alt="고우정 · AI Service Developer · 문제를 끝까지 파고드는 개발자. AI 서비스의 3D 파이프라인부터 웹, 백엔드, 배포까지 맡아 왔습니다. 문제가 생기면 제 코드 밖이라도 원인이 보일 때까지 붙잡고, 고친 뒤에는 같은 문제가 다시 나지 않도록 테스트와 자동 검사로 막아 둡니다." />
</picture>

<a href="mailto:kiswj124@gmail.com"><img src="https://img.shields.io/badge/Email-kiswj124@gmail.com-27272A?style=flat-square&labelColor=52525B&logo=gmail&logoColor=white" alt="Email" /></a>

<br />

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/highlights-dark.png" />
  <img src="assets/highlights-light.png" width="100%" alt="Preface 앞뒤 오차 2.94 → 1.74 %IOD · DataMe 프로필 이력 조회 SQL 43 → 1번 · stop-stale-context 에이전트 실수 4/5 → 0/5" />
</picture>

</div>

<br />

## <img src="assets/icons/projects.svg" width="22" height="22" align="absmiddle" alt="" /> Projects

### [Preface](https://github.com/kwoooj/Preface) &nbsp;<sub><mark>🏆 SSAFY 15기 전시발표회 발표 부문 2등 · 자율 프로젝트 대전 2반 1등</mark></sub>

<img src="https://img.shields.io/badge/Planning-27272A?style=flat-square" alt="Planning" /> <img src="https://img.shields.io/badge/AI-27272A?style=flat-square" alt="AI" /> <img src="https://img.shields.io/badge/3D-27272A?style=flat-square" alt="3D" /> <img src="https://img.shields.io/badge/FE-27272A?style=flat-square" alt="FE" /> &nbsp;7 members · 2026.10 – 11

**휴대폰 영상 하나로 내 3D 얼굴을 만들고 원하는 부위를 바꿔 보는 성형 시뮬레이션**

- 서비스 기획 (아이디어 제안)
- 영상 기반 3D 얼굴 복원 파이프라인 설계, 개발 (COLMAP SfM)
- 웹 촬영, 얼굴 편집, 실시간 표정 트래킹 개발 (MediaPipe, Three.js)
- UI/UX 디자인과 프론트엔드 구현 (Next.js)

### [DataMe](https://github.com/kwoooj/DataMe)

<img src="https://img.shields.io/badge/Planning-27272A?style=flat-square" alt="Planning" /> <img src="https://img.shields.io/badge/BE-27272A?style=flat-square" alt="BE" /> &nbsp;6 members · 2026.07 – 08

**카카오톡 대화로 대화 성향 프로필을 만들고 그 프로필로 대화하는 AI**

- 프로필, AI 채팅, 공개 대화, 알림 도메인 REST API 개발
- SSE 기반 AI 응답 스트리밍, Redis Lua로 채팅 동시성 제어
- JPA N+1 제거, OSIV 비활성화로 커넥션 풀 병목 해소
- 목업, 유저 플로우, ERD 설계

### [Journey Builder](https://github.com/kwoooj/JourneyBuilder)

<img src="https://img.shields.io/badge/Infra-27272A?style=flat-square" alt="Infra" /> <img src="https://img.shields.io/badge/CI%2FCD-27272A?style=flat-square" alt="CI/CD" /> &nbsp;5 members · 2026.08 – 09

**자산과 현금 흐름으로 은퇴 준비 상태를 진단하는 AI 재무 서비스**

- GitLab CI/CD 파이프라인 구축 (MR 테스트, master 자동 배포)
- EC2 Docker Compose 운영 환경과 Nginx 리버스 프록시 구성
- 배포 헬스체크와 실패 시 자동 롤백 구현

### [stop-stale-context](https://github.com/kwoooj/stop-stale-context)

<img src="https://img.shields.io/badge/Open_Source-27272A?style=flat-square" alt="Open Source" /> &nbsp;Personal · MIT · 2026.11 –

**AI 코딩 에이전트가 낡은 문서, 주석, 코드를 사실로 믿고 틀리는 문제를 커밋 단계에서 막는 CLI**

- AI 코딩 에이전트 오류 원인 분석과 재현 실험 설계
- LLM 없는 규칙 기반 정적 분석 CLI 개발 (커밋 단계 검사)
- 6인 팀 레포 적용, 도입 전후 비교 검증

### [PauseLog](https://github.com/kwoooj/Pause-Log)

<img src="https://img.shields.io/badge/Team_Lead-27272A?style=flat-square" alt="Team Lead" /> <img src="https://img.shields.io/badge/Planning-27272A?style=flat-square" alt="Planning" /> <img src="https://img.shields.io/badge/BE-27272A?style=flat-square" alt="BE" /> <img src="https://img.shields.io/badge/FE-27272A?style=flat-square" alt="FE" /> <img src="https://img.shields.io/badge/AI-27272A?style=flat-square" alt="AI" /> &nbsp;2 members · 2026.05 – 06

**같은 구절을 읽은 다른 독자의 생각을 연결하는 교환 독서 플랫폼**

- 팀 리딩, 서비스 기획 (아이디어 제안)
- Spring Security 기반 JWT 인증과 OAuth 로그인 구현
- 도서 검색, 독서 세션 REST API와 Vue 화면 개발
- LLM 연동 AI 독서 리포트 비동기 생성

<br />

## <img src="assets/icons/stack.svg" width="22" height="22" align="absmiddle" alt="" /> Tech Stack

<div align="center">

**Backend**<br />
![Java](https://img.shields.io/badge/Java-ED8B00?style=flat-square&logo=openjdk&logoColor=white) ![Spring Boot](https://img.shields.io/badge/Spring_Boot-6DB33F?style=flat-square&logo=springboot&logoColor=white) ![Spring Security](https://img.shields.io/badge/Spring_Security-6DB33F?style=flat-square&logo=springsecurity&logoColor=white) ![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white) ![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white) ![Redis](https://img.shields.io/badge/Redis-DC382D?style=flat-square&logo=redis&logoColor=white)

**AI · 3D**<br />
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white) ![Spring AI](https://img.shields.io/badge/Spring_AI-6DB33F?style=flat-square&logo=spring&logoColor=white) ![COLMAP](https://img.shields.io/badge/COLMAP-4B5563?style=flat-square) ![MediaPipe](https://img.shields.io/badge/MediaPipe-0097A7?style=flat-square&logo=mediapipe&logoColor=white) ![Three.js](https://img.shields.io/badge/Three.js-000000?style=flat-square&logo=threedotjs&logoColor=white)

**Frontend**<br />
![Next.js](https://img.shields.io/badge/Next.js-000000?style=flat-square&logo=nextdotjs&logoColor=white) ![React](https://img.shields.io/badge/React-149ECA?style=flat-square&logo=react&logoColor=white) ![Vue](https://img.shields.io/badge/Vue_3-4FC08D?style=flat-square&logo=vuedotjs&logoColor=white) ![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)

**Infra**<br />
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white) ![Nginx](https://img.shields.io/badge/Nginx-009639?style=flat-square&logo=nginx&logoColor=white) ![AWS EC2](https://img.shields.io/badge/AWS_EC2-FF9900?style=flat-square&logo=amazonec2&logoColor=white) ![GitLab CI](https://img.shields.io/badge/GitLab_CI-FC6D26?style=flat-square&logo=gitlab&logoColor=white)

**AI Tools**<br />
![Claude Code](https://img.shields.io/badge/Claude_Code-27272A?style=flat-square&logo=anthropic&logoColor=white) ![Codex](https://img.shields.io/badge/Codex-412991?style=flat-square&logo=openai&logoColor=white)

</div>

<br />

## <img src="assets/icons/education.svg" width="22" height="22" align="absmiddle" alt="" /> Education · Awards · Certificates

#### Education
- 삼성 청년 SW·AI 아카데미(SSAFY) 15기
- SK AI Dream Camp 2025 (초급)

#### Awards
- SSAFY 15기 전시발표회 발표 부문 2등 (Preface, 2026.12)
- SSAFY 15기 자율 프로젝트 대전 2반 1등 (Preface, 2026.11)

#### Certificates
- 정보처리기사
- 빅데이터분석기사
- ADsP
- TOEIC Speaking AL
