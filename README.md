<div align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:0d1117,100:1f6feb&height=170&section=header&text=joejaeyoung&fontSize=44&fontColor=e6edf3&desc=Backend%20%C2%B7%20Infra&descSize=17&descAlignY=64&animation=fadeIn" alt="header" />
</div>

# 조재영 · 백엔드 개발자

Java와 Spring Boot로 실시간 서비스와 비동기 작업을 개발합니다. SW마에스트로 17기에서는 3인 팀의 팀장으로 집중 시간 기록 앱의 서버와 앱을 개발했습니다. 서버 코드를 바꿀 때는 사용자에게 보이는 결과뿐 아니라 잠금과 예외 처리도 테스트로 확인합니다.

<div align="center">
  <a href="mailto:whwodud0303@naver.com"><img src="https://img.shields.io/badge/whwodud0303@naver.com-03C75A?style=flat-square&logo=naver&logoColor=white" alt="email" /></a>
  <a href="https://www.linkedin.com/in/jaeyoung-jo-a18447306/"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=flat-square&logo=linkedin&logoColor=white" alt="linkedin" /></a>
  <img src="https://img.shields.io/badge/숭실대학교_컴퓨터학부-0B4DA2?style=flat-square" alt="school" />
  <img src="https://img.shields.io/badge/42Gyeongsan_Lv_11.24-000000?style=flat-square&logo=42&logoColor=white" alt="42" />
  <img src="https://img.shields.io/badge/SW마에스트로_17기-1f6feb?style=flat-square" alt="swm" />
</div>

<br />

## 주요 프로젝트

### cattus · 집중 타이머와 실시간 소셜 공간

같은 섬에 있는 사용자도 서로 다른 서버에 연결되면 상대방의 이동을 놓쳤습니다. 섬마다 이동 상태를 갱신할 서버를 하나로 정하고, 다른 서버에서 받은 이동 명령은 Redis Pub/Sub로 전달했습니다. 로컬에서 사용자 10명을 서버 두 대에 나누고 이동 명령 90건을 보냈을 때, 수신한 메시지가 기대한 900건 중 450건에서 900건으로 늘었습니다. [서버·앱 코드](https://github.com/OneOrThree/phone)

### Coupon Rush · 선착순 쿠폰 발급

쿠폰 중복·초과 발급을 막기 위해 DB 비관적 락, Redis, Redis와 Kafka를 조합한 방식까지 세 가지를 구현했습니다. Kafka 메시지 키를 쿠폰 ID로 정하자 한 쿠폰에 몰린 요청은 같은 파티션에 쌓였습니다. 쿠폰 30개에 요청을 분산한 단일 Mac 실험에서는 파티션과 소비자를 각각 1개에서 3개로 늘렸을 때 DB 저장 완료까지 걸린 시간의 p95가 29.30초에서 14.10초로 줄었습니다. [코드와 실험 기록](https://github.com/joejaeyoung/Project-coupon_rush)

### 아이 발자국 · 어린이 통학차량 승하차 알림

팀장으로 인증, WebSocket, 배포 자동화와 기관용 웹을 맡았습니다. 배포한 웹이 사용자 기기의 `localhost`로 요청을 보내는 문제를 추적해, CI에서 정적 웹을 빌드할 때 API 주소를 주입하도록 수정했습니다. [프로젝트 저장소](https://github.com/rabbit-snake)

## 다른 프로젝트

| 프로젝트 | 구현한 내용 |
| --- | --- |
| [xv6 파일시스템](https://github.com/joejaeyoung/OS_Project-MultiLevelFileSystem) | inode 크기를 유지하면서 블록 인덱싱을 바꿔 최대 파일 크기를 70KB에서 약 1GB로 늘렸습니다. |
| [SAP 구매·자재관리](https://github.com/joejaeyoung/SAP-MaterialManagement) | ABAP으로 구매오더부터 입고와 송장 검증까지 구현했습니다. 취소 시 역분개 문서를 남기고 잔여 수량을 확인해 이중 취소를 막았습니다. |
| [CompatPC](https://github.com/joejaeyoung/CompatPC) | CPU 소켓과 폼팩터 호환성을 비트마스크로 검사하고 충돌 원인과 권장 조치를 표시했습니다. |
| [42stat](https://github.com/42srr/STAT_Server) | 42 API 수집기의 OAuth 인증과 페이지네이션을 구현했습니다. |

## 🛠 쓰는 것

**Backend**

<img src="https://img.shields.io/badge/Java-ED8B00?style=flat-square&logo=openjdk&logoColor=white" /> <img src="https://img.shields.io/badge/Spring_Boot-6DB33F?style=flat-square&logo=springboot&logoColor=white" /> <img src="https://img.shields.io/badge/JPA-59666C?style=flat-square&logo=hibernate&logoColor=white" /> <img src="https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white" /> <img src="https://img.shields.io/badge/MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white" /> <img src="https://img.shields.io/badge/Redis-FF4438?style=flat-square&logo=redis&logoColor=white" /> <img src="https://img.shields.io/badge/Apache_Kafka-231F20?style=flat-square&logo=apachekafka&logoColor=white" />

**Infra · DevOps**

<img src="https://img.shields.io/badge/Terraform-844FBA?style=flat-square&logo=terraform&logoColor=white" /> <img src="https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white" /> <img src="https://img.shields.io/badge/Kubernetes-326CE5?style=flat-square&logo=kubernetes&logoColor=white" /> <img src="https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white" /> <img src="https://img.shields.io/badge/AWS-FF9900?style=flat-square" /> <img src="https://img.shields.io/badge/GCP-4285F4?style=flat-square&logo=googlecloud&logoColor=white" /> <img src="https://img.shields.io/badge/k6-7D64FF?style=flat-square&logo=k6&logoColor=white" /> <img src="https://img.shields.io/badge/Prometheus-E6522C?style=flat-square&logo=prometheus&logoColor=white" /> <img src="https://img.shields.io/badge/Grafana-F46800?style=flat-square&logo=grafana&logoColor=white" />

**System · Mobile**

<img src="https://img.shields.io/badge/C-A8B9CC?style=flat-square&logo=c&logoColor=black" /> <img src="https://img.shields.io/badge/React_Native-61DAFB?style=flat-square&logo=react&logoColor=black" /> <img src="https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white" /> <img src="https://img.shields.io/badge/Swift-F05138?style=flat-square&logo=swift&logoColor=white" /> <img src="https://img.shields.io/badge/Kotlin-7F52FF?style=flat-square&logo=kotlin&logoColor=white" />

<br />

## 🤖 AI를 어떻게 쓰나

코드 초안과 1차 리뷰에는 AI를 씁니다. 조회 계층 47곳을 옮길 때는 기존 테스트가 놓치는 동작을 확인하려고 잠금과 예외 처리를 일부러 바꿨습니다. 이후 테스트 9개를 추가해 잠금·예외·삭제 필터 변경을 검출했습니다.

<div align="center">
  <img src="https://raw.githubusercontent.com/joejaeyoung/joejaeyoung/main/ai-usage.svg" alt="AI pair usage" width="860" />
</div>

<sub>최근 30일 롤링 집계이고, 각 블록에 전체 기간 누적도 함께 적었습니다. 매일 아침 8시에 로컬 launchd가 다시 돌려 갱신합니다. 집계는 <a href="gen_ai_usage.py"><code>gen_ai_usage.py</code></a>, 갱신은 <a href="update-ai-usage.sh"><code>update-ai-usage.sh</code></a>에 있습니다. 비용은 공개 API 단가로 환산한 추정치입니다.</sub>

<br />

## 📈 활동

<div align="center">
  <img src="https://ghchart.rshah.org/1f6feb/joejaeyoung" alt="contributions" width="780" />
</div>

<div align="center">
  <img src="https://github-profile-summary-cards.vercel.app/api/cards/repos-per-language?username=joejaeyoung&theme=github_dark" height="180" />
  <img src="https://github-profile-summary-cards.vercel.app/api/cards/most-commit-language?username=joejaeyoung&theme=github_dark" height="180" />
</div>
