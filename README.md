# 이재우 | 백엔드 엔지니어

분산 메시징, 데이터 정합성, 산업 제어 시스템

게임 클라이언트를 8년 개발한 뒤 백엔드로 옮겼습니다. 2025년 10월부터 PLC 장비부터 웹까지 이어지는 Kafka 기반 서비스 10개를 설계하고 운영하고 있습니다. 주력 언어는 TypeScript 와 C# 입니다.

이 페이지는 제 포트폴리오 저장소 네 개를 잇는 첫 화면입니다. 각 저장소에 실제로 들어 있는 것만 적었고, AI 도구(Claude Code)로 작성한 부분은 저장소마다 어디까지인지 밝혀 두었습니다.

---

## 저장소 한눈에 보기

| 저장소 | 무엇인가 | 상태 |
|---|---|---|
| [production-iot-backend](https://github.com/1985jwlee/production-iot-backend) | 회사에서 운영 중인 도로 살수 제어 시스템의 구조, 결정 근거, 장애 기록. 핵심 장치는 예제 코드와 시험으로 다시 구현 | 운영 중인 시스템의 기록 |
| [portpolio_backend](https://github.com/1985jwlee/portpolio_backend) | 설계부터 먼저 끝내고 구현하는 개인 백엔드 프로젝트 | 진행 중, 아직 공개 사이트 없음 |
| [portpolio_react](https://github.com/1985jwlee/portpolio_react) | 백엔드 전환을 준비하며 독학하던 시기의 React 상태 관리 실험 | 완료 |
| [portpolio_vampiresurvival](https://github.com/1985jwlee/portpolio_vampiresurvival) | 게임 클라이언트 경력의 코드 예시. Unity 2D 생존 액션 게임 | 완료 |

처음 보신다면 production-iot-backend 부터 보시길 권합니다. 지금 하는 일과 가장 가깝습니다.

---

## 1. production-iot-backend: 실무 시스템 기록

도로 표면 상태와 기상을 보고 현장의 펌프와 밸브를 돌려 물을 뿌리는 시스템을, PLC 중심 구조에서 Kafka 기반 서비스 10개로 옮긴 기록입니다. 설계와 구현 대부분을 맡았고 지금 운영 중입니다.

- 살수 명령이 빠지거나 두 번 실행되지 않게 한 장치: 처리 완료 기준 커밋, 멱등 키, Outbox, 조건부 상태 전이
- 메시지 서명(HMAC-SHA256)을 도입하다 겪은 장애 두 건과 그 뒤에 바꾼 기동 검사, 전환 절차, 알람
- 구조나 절차를 바꾸게 한 장애 여섯 건과 "조용한 실패"를 잡는 알람
- 서비스별 언어(TypeScript, C#, Go, Python)로 다시 구현한 예제와 시험

이 저장소에는 회사 코드가 없습니다. 구조와 결정 근거는 제가 글로 정리했고, [examples](https://github.com/1985jwlee/production-iot-backend/tree/main/examples) 의 예제 코드는 Claude Code 로 작성했습니다. 어떤 장치를 어떤 시험으로 보일지는 제가 정했습니다. 실제 시스템에서도 Go 와 Python 서비스는 Claude Code 로 작성하고, 계약 준수와 시험 결과를 중심으로 제가 검토하고 운영합니다.

## 2. portpolio_backend: 설계 먼저, 구현은 진행 중

방명록, 실시간 이벤트 시각화, 모의 결제 같은 기능을 직접 눌러 볼 수 있는 사이트로 만들려는 개인 프로젝트입니다. 2026년 11월에 시작했고 아직 공개 사이트는 없습니다.

지금 볼 수 있는 것 (2026-12-17 기준)

- 결정 기록 [ADR 54건](https://github.com/1985jwlee/portpolio_backend/blob/main/docs/adr/README.md): 고른 이유와 기각한 대안
- [명세](https://github.com/1985jwlee/portpolio_backend/blob/main/specs/portfolio-site.spec.md)와 구현 수준 설계 문서
- 기반 골격(모듈 경계, DB 트랜잭션, 이벤트와 감사, 설정, 로그)과, 설계 규칙을 어기면 실패하는 CI 검사
- 첫 기능인 identity: 익명 세션, GitHub 로그인과 로그아웃, 관리자 판정, 요청 가드 체인
- 구현하다 설계가 틀렸다고 드러난 사례를 모은 [편차 로그](https://github.com/1985jwlee/portpolio_backend/blob/main/docs/deviation-log.md)

스택은 Bun, ElysiaJS, PostgreSQL, Drizzle ORM 입니다.

결정은 제가 하고, 설계 초안과 코드 작성은 Claude Code 가 맡는 방식으로 만들고 있습니다. 커밋마다 누가 썼는지 표시합니다. `Authorship: A` 는 AI 가 쓰고 제가 읽고 고친 것, `Authorship: G` 는 AI 가 쓰고 제가 검토만 한 것이고, 제가 직접 쓴 코드는 코드 안에 `직접 작성(H)` 로 표시했습니다.

## 3. portpolio_react: React 상태 관리 실험

2024년 6월부터 2025년 10월까지 백엔드와 프론트엔드를 독학하던 시기의 결과물입니다. 화면에서 오브젝트를 추가하고 지우고 설정값을 바꾼 뒤, 그 상태를 JSON 으로 저장했다가 그대로 복원합니다. 이름 붙인 스냅샷으로 여러 상태를 오갈 수도 있습니다.

- React 19, TypeScript, Zustand, Vite, Tailwind CSS
- 상태를 한 저장소에 모으고, 화면은 그 상태를 그리기만 하게 나눔
- 저장소 안에 시연 영상이 있습니다

## 4. portpolio_vampiresurvival: 게임 클라이언트 코드

2D 생존 액션 게임의 Unity 클라이언트 코드입니다. 8년간 게임 클라이언트를 만들며 쓰던 구조를 보여 주는 예시입니다.

- 게임 오브젝트를 Entity 계층으로 관리하고 게임 로직과 화면을 나눈 구조
- 적마다 다른 공격 패턴을, 선딜레이, 공격, 후딜레이를 나눈 공통 타이밍 상태 머신 위에 구현
- C#, Reflex(의존성 주입), UniRx, UniTask
- 저장소에는 스크립트와 플레이 영상만 있어서 Unity 프로젝트로 바로 열어 실행할 수는 없습니다

---

## 경력

| 기간 | 회사 | 일 |
|---|---|---|
| 2025.10 ~ 재직 중 | (주)영신 | 도로 살수 제어 백엔드, 현장 제어기 펌웨어 |
| 2024.06 ~ 2025.10 | 독학 | TypeScript 서버, React, Kafka, Redis |
| 2023.01 ~ 2024.06 | 쿼드러쳐주식회사 | Unity 콘텐츠, AI 추론 서버 연동 |
| 2014.02 ~ 2023.01 | 게임 회사 7곳 | Unity 모바일 게임 클라이언트 |

## 기술

| 분야 | 기술 |
|---|---|
| 백엔드 | TypeScript (Bun, ElysiaJS, Node.js), C# (.NET 10), Go 와 Python (Claude Code 로 작성) |
| 메시징과 데이터 | Kafka, Redis, MySQL, PostgreSQL, TimescaleDB (Drizzle ORM), MinIO |
| 프론트엔드 | Next.js, React |
| 인프라와 운영 | Docker, nginx, Jenkins, OpenTelemetry, Tempo, Loki, Prometheus, Grafana |
| 산업 제어와 임베디드 | Modbus TCP (NModbus), PLC, LoRaWAN, Arduino (C++), ESP32 (ESP-IDF, 아키텍처 설계) |
| 게임 | Unity (C#) |

## 연락처

- GitHub: [@1985jwlee](https://github.com/1985jwlee)
- Email: leejae.w.jl@icloud.com

최종 갱신 2026-12-18
