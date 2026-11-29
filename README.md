<div align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:0d1117,100:1f6feb&height=170&section=header&text=joejaeyoung&fontSize=44&fontColor=e6edf3&desc=Backend%20%C2%B7%20Infra&descSize=17&descAlignY=64&animation=fadeIn" alt="header" />
</div>

# 조재영 · 백엔드 개발자

Java와 Spring Boot로 백엔드를 개발합니다. SW마에스트로 17기에서 3인 팀을 이끌며 집중 타이머 집중할고양의 서버와 모바일 앱을 만들었습니다.

<div align="center">
  <a href="mailto:whwodud0303@naver.com"><img src="https://img.shields.io/badge/whwodud0303@naver.com-03C75A?style=flat-square&logo=naver&logoColor=white" alt="email" /></a>
  <a href="https://www.linkedin.com/in/jaeyoung-jo-a18447306/"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=flat-square&logo=linkedin&logoColor=white" alt="linkedin" /></a>
  <img src="https://img.shields.io/badge/숭실대학교_컴퓨터학부-0B4DA2?style=flat-square" alt="school" />
  <img src="https://img.shields.io/badge/42Gyeongsan_Lv_11.24-000000?style=flat-square&logo=42&logoColor=white" alt="42" />
  <img src="https://img.shields.io/badge/SW마에스트로_17기-1f6feb?style=flat-square" alt="swm" />
</div>

<br />

## 주요 프로젝트

### 집중할고양 · 집중 타이머와 실시간 소셜 공간

같은 섬에서도 접속한 서버가 다르면 다른 사용자의 이동이 화면에 빠졌습니다. 로컬에서 사용자 10명을 서버 두 대에 나눠 접속시킨 뒤 이동 명령 90건을 보냈습니다. 받아야 할 메시지 900건 중 450건만 도착했습니다.

섬마다 서버 한 대가 이동을 처리하도록 바꾸고, 다른 서버로 들어온 명령은 Redis Pub/Sub로 그 서버에 전달했습니다. 같은 조건에서 900건을 모두 받았습니다. [서버·앱 코드](https://github.com/OneOrThree/phone)

### Coupon Rush · 선착순 쿠폰 발급

DB 비관적 락, Redis 단독, Redis와 Kafka 조합으로 선착순 쿠폰 발급을 각각 구현했습니다. Kafka에서는 쿠폰 ID를 메시지 키로 썼습니다. 한 쿠폰에 요청이 몰리면 모두 같은 파티션으로 가서 소비자를 늘려도 일을 나눌 수 없었습니다.

Mac 한 대에서 쿠폰 30개에 요청을 나눠 보냈습니다. 파티션과 소비자를 각각 1개에서 3개로 늘리자 요청부터 DB 저장까지 걸린 시간의 95번째 백분위수(p95)가 29.30초에서 14.10초로 줄었습니다. [코드와 실험 기록](https://github.com/joejaeyoung/Project-coupon_rush)

### 아이 발자국 · 어린이 통학차량 승하차 알림

팀장으로 인증, WebSocket 연결, 배포 자동화와 기관용 웹을 맡았습니다. 배포 후 기관용 웹에서 API를 호출하면 브라우저가 사용자 기기의 `localhost`로 요청을 보냈습니다. 정적 웹을 빌드할 때 배포 환경의 API 주소를 넣도록 CI 설정을 고쳤습니다. [프로젝트 저장소](https://github.com/rabbit-snake)

## 다른 프로젝트

| 프로젝트 | 구현한 내용 |
| --- | --- |
| [xv6 파일시스템](https://github.com/joejaeyoung/OS_Project-MultiLevelFileSystem) | inode 크기를 유지하면서 블록 인덱싱을 바꿔 최대 파일 크기를 70KB에서 약 1GB로 늘렸습니다. |
| [SAP 구매·자재관리](https://github.com/joejaeyoung/SAP-MaterialManagement) | ABAP으로 구매오더부터 입고와 송장 검증까지 구현했습니다. 취소 시 역분개 문서를 남기고 잔여 수량을 확인해 이중 취소를 막았습니다. |
| [CompatPC](https://github.com/joejaeyoung/CompatPC) | CPU 소켓과 폼팩터 호환성을 비트마스크로 검사하고 충돌 원인과 권장 조치를 표시했습니다. |
| [42stat](https://github.com/42srr/STAT_Server) | 42 API 수집기의 OAuth 인증과 페이지네이션을 구현했습니다. |

## 기술 스택

**Backend**

<img src="https://img.shields.io/badge/Java-ED8B00?style=flat-square&logo=openjdk&logoColor=white" /> <img src="https://img.shields.io/badge/Spring_Boot-6DB33F?style=flat-square&logo=springboot&logoColor=white" /> <img src="https://img.shields.io/badge/JPA-59666C?style=flat-square&logo=hibernate&logoColor=white" /> <img src="https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white" /> <img src="https://img.shields.io/badge/MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white" /> <img src="https://img.shields.io/badge/Redis-FF4438?style=flat-square&logo=redis&logoColor=white" /> <img src="https://img.shields.io/badge/Apache_Kafka-231F20?style=flat-square&logo=apachekafka&logoColor=white" />

**Infra · DevOps**

<img src="https://img.shields.io/badge/Terraform-844FBA?style=flat-square&logo=terraform&logoColor=white" /> <img src="https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white" /> <img src="https://img.shields.io/badge/Kubernetes-326CE5?style=flat-square&logo=kubernetes&logoColor=white" /> <img src="https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white" /> <img src="https://img.shields.io/badge/AWS-FF9900?style=flat-square" /> <img src="https://img.shields.io/badge/GCP-4285F4?style=flat-square&logo=googlecloud&logoColor=white" /> <img src="https://img.shields.io/badge/k6-7D64FF?style=flat-square&logo=k6&logoColor=white" /> <img src="https://img.shields.io/badge/Prometheus-E6522C?style=flat-square&logo=prometheus&logoColor=white" /> <img src="https://img.shields.io/badge/Grafana-F46800?style=flat-square&logo=grafana&logoColor=white" />

**System · Mobile**

<img src="https://img.shields.io/badge/C-A8B9CC?style=flat-square&logo=c&logoColor=black" /> <img src="https://img.shields.io/badge/React_Native-61DAFB?style=flat-square&logo=react&logoColor=black" /> <img src="https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white" /> <img src="https://img.shields.io/badge/Swift-F05138?style=flat-square&logo=swift&logoColor=white" /> <img src="https://img.shields.io/badge/Kotlin-7F52FF?style=flat-square&logo=kotlin&logoColor=white" />

<br />

## 하네스 엔지니어링으로 얻을 수 있는 것

AI가 코드를 작성하고 검증하는 환경을 규칙, 도구, 권한, 피드백 루프로 구성합니다.

### 코드 품질과 일관성

- `AGENTS.md`와 `CLAUDE.md`에 기술 스택, 아키텍처, 코딩 규칙을 기록해 작업 기준을 공유합니다.
- 코드 작성 후 린터, 정적 분석, 테스트를 실행합니다. 실패하면 AI가 로그를 읽고 수정한 뒤 다시 검증하도록 연결합니다.

### 보안과 사고 예방

- 샌드박스와 실행 권한으로 파일 접근, 네트워크 연결, 명령 실행 범위를 제한합니다.
- 입력과 출력 단계에서 기밀·개인정보와 정책 위반 여부를 검사해 유출 위험을 줄입니다.

### 개발 속도와 리뷰 부담

- 필요한 문서와 MCP 도구를 연결해 AI가 작업에 필요한 정보를 찾고 결과를 검증하도록 돕습니다.
- 자동 검사로 잡을 수 있는 오류를 먼저 수정해, 개발자가 설계와 동작 검토에 집중할 시간을 확보합니다.

### 팀 지식의 축적과 협업

- 반복한 실수를 규칙과 검증 훅으로 남겨 다음 작업에서도 확인합니다.
- 여러 에이전트가 공통 규칙과 검증 절차를 사용하고, 작업 상태를 공유하도록 구성합니다.

<br />

### 토큰 사용량

<div align="center">
  <img src="https://raw.githubusercontent.com/joejaeyoung/joejaeyoung/main/ai-usage.svg" alt="AI pair usage" width="860" />
</div>

<sub>그래프에는 최근 30일 사용량과 전체 누적 사용량을 표시합니다. 매일 오전 8시에 갱신합니다. 집계는 <a href="gen_ai_usage.py"><code>gen_ai_usage.py</code></a>, 갱신은 <a href="update-ai-usage.sh"><code>update-ai-usage.sh</code></a>에 있습니다. 비용은 공개 API 단가로 환산한 추정치입니다.</sub>

<br />

## 📈 활동

<div align="center">
  <img src="https://ghchart.rshah.org/1f6feb/joejaeyoung" alt="contributions" width="780" />
</div>

<div align="center">
  <img src="https://github-profile-summary-cards.vercel.app/api/cards/repos-per-language?username=joejaeyoung&theme=github_dark" height="180" />
  <img src="https://github-profile-summary-cards.vercel.app/api/cards/most-commit-language?username=joejaeyoung&theme=github_dark" height="180" />
</div>
