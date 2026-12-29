# QC Trace

[![CI](https://github.com/jeonking80/QC-Trace-Demo/actions/workflows/ci.yml/badge.svg)](https://github.com/jeonking80/QC-Trace-Demo/actions/workflows/ci.yml)

제조 LOT의 검사·출하 이력을 관리하는 사내 운영 시스템 데모입니다. **.NET 8 · ASP.NET Core Razor Pages + Minimal API · SQL Server 2022**로 구성했고, 모든 수량 변경과 핵심 업무 규칙(R1~R11)은 **MS-SQL 저장 프로시저 안의 단일 트랜잭션**에서 강제합니다.

> 제조업 사내 운영 시스템을 가정해 만든 개인 프로젝트입니다. 품목·공정·검사 기준은 전부 가상 데이터이며, 특정 회사의 실제 업무를 반영한 것이 아닙니다.

![운영 대시보드](docs/screenshots/02-dashboard.png)

## 시연 영상 (2분 35초 · AI 음성 해설)

실제 Docker + SQL Server 2022 환경에서 7단계 전체 업무 흐름을 녹화한 한국어 AI 음성 해설 시연 영상입니다(1080p HD).

- **시연 영상 보기**: [▶ Google Drive에서 바로 재생 (2분 35초 · AI 음성 해설)](https://drive.google.com/file/d/1pu8pubFH4eOlXEh4JupOygdOmBzM3Ze_/view?usp=drivesdk) · [웹 플레이어 (GitHub Pages)](https://jeonking80.github.io/QC-Trace-Demo/) · [포트폴리오 PDF (2쪽)](https://jeonking80.github.io/portfolio/pdfs/qc-trace.pdf)
- **수록 흐름**: `producer` LOT 등록(100 EA)·검사 의뢰 → `inspector1` 부분 합격(60/35 EA)·규격 초과 불합격(5 EA) → `admin` 역할 부여·R5 본인 검사 LOT 승인 차단 → `approver` 95 EA 승인 → `shipper` 100 EA 초과 출하 거절(R7)·95 EA 출하 → `admin` 대시보드·불변 원장·재고 대사(불일치 0건)·일일 보고서

## 핵심 설계와 특징

- **DB 레벨 무결성 강제**: 앱은 최소 권한 계정(`qctrace_app`)으로 접속하며 수량·원장·이력 테이블에 직접 쓰기 권한이 없습니다(`DENY`, 오류 229). 모든 변경은 저장 프로시저(`EXECUTE`) 단일 경로만 거치고, 원장·검사·승인·출하 테이블은 트리거로 `UPDATE`/`DELETE`를 차단합니다.
- **수량 보존과 부분 검사·정정**: 검사 완료 전 물량은 출하 승인되지 않으며(R1), 수량을 `미검사 · 합격 · 불합격 · 보류 · 폐기 · 출하 · 출하 예약`으로 분리 관리합니다. 정정은 원 행을 수정하지 않고 역분개 성격의 새 행과 불변 원장에 추가 기록합니다(R2·R3·R10).
- **독립 승인 (직무 분리)**: 해당 LOT을 직접 검사한 사용자는 출하를 승인할 수 없습니다(R5). 역할 변경 자체도 관리자 전용 SP(`usp_SetUserRoles`)로만 허용하며 사유와 이력을 남깁니다.
- **멱등성과 동시성 제어**: 모든 명령은 `Idempotency-Key`와 `SHA2_256` 본문 해시(`UPDLOCK, HOLDLOCK`)로 중복 반영을 막고(R6), `Lots` 행 `UPDLOCK, ROWLOCK`으로 LOT 단위 동시 요청을 직렬화합니다(R8).
- **운영 자동화와 독립 대조**: Hosted Service가 매일 08:00(KST) 엑셀 보고서(ClosedXML)를 생성하고 48시간 초과 미검사 LOT을 기록합니다. 앱 코드와 분리된 콘솔 앱(`tools/Reconcile`)이 스냅샷 격리(`ALLOW_SNAPSHOT_ISOLATION`)로 원장과 근거 행을 재계산해 대조합니다.

## 시스템 아키텍처와 LOT 흐름

```mermaid
flowchart LR
    UI["Razor Pages / 순수 JS 대시보드"] --> App["ASP.NET Core 8 (Identity · Role Policies)"]
    API["Minimal API (/api/lots/**, Idempotency-Key)"] --> App
    App -->|"SELECT (EF Core)"| DB[("SQL Server 2022")]
    App -->|"EXEC SP only (qctrace_app, Table DENY)"| SP["Stored Procedures (UPDLOCK · Transaction · R1~R11)"]
    SP --> Ledger["Append-Only Tables + Trigger (UPDATE/DELETE 차단)"]
    DB -.->|"Snapshot Isolation"| Recon["tools/Reconcile (독립 대조 콘솔 앱)"]
    App --> Worker["QcAutomation (매일 08:00 KST 엑셀 보고서 · 지연 알림)"]
```

```mermaid
stateDiagram-v2
    [*] --> Registered: LOT 등록 (producer)
    Registered --> Waiting: 검사 의뢰 / 긴급·기한 지정
    Waiting --> Inspecting: 부분 검사 입력 (inspector)
    Inspecting --> Inspecting: 잔량 검사 · 정정 · 일정 협의
    Inspecting --> Inspected: 미검사 0 (합격·불합격·보류)
    Inspected --> Waiting: 불합격 재검사 요청 (inspector)
    Inspected --> Shipped: 합격분 전량 출하 & 잔여 불합격/보류 없음 (approver → shipper)
    Shipped --> [*]
```

## 빠른 실행

Docker만 있으면 한 명령으로 실행됩니다.

```bash
git clone https://github.com/jeonking80/QC-Trace-Demo.git
cd QC-Trace-Demo
docker compose up -d
```

- **앱**: http://localhost:8080 (헬스체크: http://localhost:8080/health)
- 첫 실행 시 마이그레이션, `ALLOW_SNAPSHOT_ISOLATION` 설정, 최소 권한 앱 계정(`qctrace_app`), 시드 데이터(품목 5종, LOT 30건)가 자동 적재됩니다.
- DB 비밀번호를 바꾸려면 `.env.example`을 `.env`로 복사해 값을 지정합니다.
- 일일 보고서는 `reports` 볼륨(`/app/reports`)에 저장되며, 앱 기동 후 1분 안에 기준일 보고서 1건이 자동 생성됩니다.
- **Apple Silicon(M1~M4) Mac**: SQL Server 2022 이미지는 `linux/amd64` 기반이므로 Docker Desktop 설정에서 Rosetta 2 에뮬레이션을 활성화한 뒤 실행하세요.

### 데모 계정

비밀번호는 모두 `12341234!`입니다(데모 전용, `Seed:DemoPassword`로 변경 가능). 로그인 화면 하단의 **데모 계정 빠른 입력** 버튼으로 역할을 바꿔 가며 바로 체험할 수 있습니다(`Demo:ShowAccounts=false`로 숨김 가능).

| 역할 | 아이디 | 첫 화면 |
| --- | --- | --- |
| 관리자 | `admin` | 운영 대시보드 |
| 생산 담당 | `producer` | LOT 목록·등록 |
| 검사자 | `inspector1`, `inspector2` | 검사 |
| 승인권자 | `approver` | 출하 승인 |
| 출하 담당 | `shipper` | 출하 실적 |
| 역할 없음 (권한 확인용) | `norole` | 안내 화면 (업무 화면은 403) |

> 검사자 겸 승인권자 계정은 시드에 없습니다. 독립 승인(R5) 차단을 직접 확인하려면 `admin` → **사용자**에서 역할을 추가해 보세요(변경 사유가 `RoleChanges`에 기록됩니다).

## 시연 순서 및 주요 화면

시드의 검사·출하 기록은 지난 15일에 걸쳐 생성되므로, 대시보드의 "오늘" 지표는 아래 순서대로 당일 작업을 수행하면 즉시 반영됩니다.

1. `producer` → LOT 등록 (100 EA) → 검사 의뢰
2. `inspector1` → 검사 입력: 측정값 입력 시 항목별 규격 자동 판정, 60 EA 합격 → 미검사 잔량 40 표시
3. 나머지 35 EA 합격, 5 EA는 규격 밖 측정값으로 불합격(불량 유형 선택·사유 필수)
4. `approver` → 출하 승인: 출하 가능 = 합격 95 (`inspector1`처럼 직접 검사한 사용자는 승인 차단)
5. `shipper` → 100 EA 출하 시도 → 승인 수량 초과 거절, 95 EA 출하
6. `admin` → 운영 대시보드, 이력 원장(필터·CSV), 재고 대사(불일치 0건), 보고서·알림(엑셀 다운로드)

| | |
| --- | --- |
| ![부분 검사](docs/screenshots/04-inspection-partial.png) **04 부분 검사 및 잔량 표시** | ![본인 승인 차단](docs/screenshots/06-approval-self-blocked.png) **06 본인 검사 LOT 승인 차단 (R5)** |
| ![이력 원장](docs/screenshots/08-ledger.png) **08 불변 이력 원장 (필터·CSV)** | ![재고 대사](docs/screenshots/09-reconcile.png) **09 재고 대사 (원장↔현재 수량)** |

<details>
<summary>전체 화면 캡처 17장 보기</summary>

| | |
| --- | --- |
| ![로그인](docs/screenshots/01-login.png) 01 로그인 | ![대시보드](docs/screenshots/02-dashboard.png) 02 운영 대시보드 |
| ![LOT 등록](docs/screenshots/03-lot-register.png) 03 LOT 등록 | ![부분 검사](docs/screenshots/04-inspection-partial.png) 04 부분 검사·잔량 표시 |
| ![불합격 처리](docs/screenshots/05-dispose-reinspect.png) 05 불합격 처리(재검사) | ![본인 승인 차단](docs/screenshots/06-approval-self-blocked.png) 06 본인 검사 LOT 승인 차단 |
| ![승인 초과 출하 거절](docs/screenshots/07-shipment-over-approved.png) 07 승인 초과 출하 거절 | ![이력 원장](docs/screenshots/08-ledger.png) 08 이력 원장 |
| ![재고 대사](docs/screenshots/09-reconcile.png) 09 재고 대사 | ![보고서·알림](docs/screenshots/10-reports.png) 10 보고서·알림 |
| ![LOT 조회](docs/screenshots/11-lot-search.png) 11 LOT 조회 | ![LOT 상세](docs/screenshots/12-lot-detail.png) 12 LOT 상세(불합격 사유·측정값·다음 할 일) |
| ![긴급 의뢰](docs/screenshots/13-urgent-request.png) 13 긴급 의뢰·일정 회신 확인 | ![일정 회신](docs/screenshots/14-schedule-propose.png) 14 검사자 일정 회신 |
| ![일정 결정](docs/screenshots/15-schedule-decide.png) 15 일정 결정(관리자·승인권자) | ![불량 유형](docs/screenshots/16-defect-code.png) 16 불량 유형 선택 |
| ![불합격 폐기](docs/screenshots/17-admin-scrap.png) 17 불합격 폐기(관리자 전용) | |

</details>

## 기술 구성

| 계층 | 선택 |
| --- | --- |
| 런타임 | .NET 8 LTS, C# |
| 웹 | ASP.NET Core Razor Pages + Minimal API (`/api/lots/**`, `Idempotency-Key` 헤더, ProblemDetails) |
| DB | SQL Server 2022 (Docker) |
| DB 접근 | EF Core (조회·마이그레이션), 저장 프로시저 (수량·일정·역할 변경). 앱은 최소 권한 계정으로 접속해 수량·이력 테이블 직접 쓰기 차단 |
| 인증·보안 | ASP.NET Core Identity 쿠키(SecurityStamp 1분 검증), 역할 5개, 보안 응답 헤더, CSV 수식 주입 방어 |
| 대시보드 | 프레임워크 없는 HTML · JavaScript (`fetch` API, 60초 자동 갱신, `innerHTML` 미사용) |
| 보고서 | ClosedXML, Hosted Service (매일 08:00 한국 시간) |
| 테스트 | xUnit, Testcontainers (실제 SQL Server), Playwright |
| CI | GitHub Actions (`.github/workflows/ci.yml`: 빌드·Docker·xUnit/Testcontainers) + 로컬 Docker E2E/대조 |

## 검증

테스트 수는 자동화 실행 건수이며, 실제 SQL Server 2022 컨테이너에서 실행한 결과입니다.

| 층 | 도구 | 결과 |
| --- | --- | --- |
| 규칙 (R1~R10, 구현 코드를 보지 않고 작성) | xUnit + Testcontainers | 81/81 통과 |
| 통합 (SP · 트리거 · 권한 · API · 화면 · 자동화 · R11 · 검사 일정) | xUnit + Testcontainers | 158/158 통과 |
| E2E | Playwright 시나리오 5개 + 화면 확인 2개 | 7/7 통과 |
| 독립 대조 | 별도 콘솔 앱(스냅샷 격리, 원장 합 재계산 + 근거 원본 행 확인) | 불일치 0건 |

- 업무 규칙 R1~R11과 테스트 대응표: [docs/rules-traceability.md](docs/rules-traceability.md)
- 기획서: [docs/PLAN.md](docs/PLAN.md)
- 핵심 저장 프로시저 해설 (`usp_ApplyInspection`): [docs/sp-explainer.md](docs/sp-explainer.md)

```bash
dotnet test                                   # 규칙 · 통합 (Docker 필요)
cd tests/e2e && npm ci && npx playwright test # E2E (앱이 떠 있어야 함, CAPTURE=1이면 docs/screenshots 갱신)
dotnet run --project tools/Reconcile          # 독립 대조 (--all: 전체 LOT 표시, 불일치 있으면 종료 코드 1)
```

### 알아 둘 점

- **불합격률**은 처음 판정 기준입니다. 나중에 정정해도 그날 불합격률은 바뀌지 않습니다(정정 건수는 따로 셉니다).
- **R9 초과 보류**: 생산 수량보다 많이 검사된 분량은 보류로 남고, 그만큼 "생산 = 미검사 + 합격 + 불합격 + 보류 + 폐기" 등식이 어긋납니다. 대사 화면과 독립 대조는 이를 불일치가 아닌 "초과 보류"로 구분합니다.
- **독립 대조의 한계**: 원장 행이 근거 행(검사·승인·출하 행, LOT)과 수량·방향까지 맞는지 보지만, 재검사·폐기는 별도 기록 테이블이 없어 LOT 자체를 근거로 삼습니다. 관리자(`sa`) 권한으로 원장·수량·근거 행을 모두 맞춰 조작하면 잡지 못합니다. 앱 계정은 이 테이블들에 쓸 권한이 없습니다.
- **R11**: 합격은 그 품목의 검사 항목을 모두 측정하고 전부 규격 안이어야 저장됩니다. 검사 항목이 하나도 없는 품목은 측정 없이 합격할 수 있으므로, 품목을 추가하면 검사 항목을 함께 넣어야 합니다(기준정보 화면 안내).

## 개발 방식

요구사항 정의, 업무 규칙(R1~R11), 트랜잭션·권한 경계, 검증 기준을 직접 설계하고 Claude Code를 활용해 구현했습니다. 구현 후 핵심 저장 프로시저와 DB 권한 구조를 점검하고, 구현 세션과 분리된 규칙 테스트·통합 테스트·Playwright E2E·독립 대조 앱으로 교차 검증했습니다.

- 작업 단위별 진행 기록: [docs/claude-code-log.md](docs/claude-code-log.md)
- 핵심 저장 프로시저 해설: [docs/sp-explainer.md](docs/sp-explainer.md)

## 범위 밖

- 실제 계측 장비·바코드 스캐너 연동
- ERP · MES 연계, 메일·메신저 알림 발송(지연 알림은 화면·로그·보고서에만 남김)
- 성능 측정 (하지 않았으므로 수치를 적지 않습니다)
- 상용 환경 운영 실적

## 작성자 및 라이선스

- 작성자: 전우석 (`jeonking80`) · 2026.10
- 라이선스: [MIT License](LICENSE)
