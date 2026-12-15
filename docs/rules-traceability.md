# 업무 규칙 ↔ 테스트 추적표

규칙 원본은 [PLAN.md 3장](PLAN.md)입니다. 규칙은 전부 서버(저장 프로시저)에서 검사하고, 화면 검증은 편의 기능입니다.
테스트 수는 자동화 실행 건수이며 Theory는 데이터 행마다 1건으로 셉니다. 기준: 실제 SQL Server 2022 컨테이너(Testcontainers) 실행.

| 층 | 프로젝트 | 건수 | 결과 |
| --- | --- | --- | --- |
| 규칙 테스트 (구현 코드를 보지 않고 별도 세션에서 작성) | `tests/QcTrace.RuleTests` | 81 | 81 통과 |
| 통합 테스트 (SP·트리거·권한·API·화면·자동화) | `tests/QcTrace.IntegrationTests` | 158 | 158 통과 |
| E2E (브라우저) | `tests/e2e` (Playwright) | 시나리오 5 + 화면 2 | 7 통과 |
| 독립 대조 | `tools/Reconcile` | 스냅샷 격리 재계산 | 불일치 0건 |

## 규칙별 대응

| 규칙 | 내용 | 규칙 테스트 (RuleTests/Rules) | 통합 테스트 (이름이 R번호로 시작) | E2E | 화면 |
| --- | --- | --- | --- | --- | --- |
| R1 | 검사 전 물량은 출하 가능 수량에 넣지 않는다 | `R01_UninspectedNotShippableTests` 5건 | 2건 (API 오류 매핑 포함) | 시나리오 1: 부분 검사 중 출하 가능 = 합격분만 | 출하 승인 "출하 가능" 열 |
| R2 | 부분 검사, 네 수량 유지 | `R02_PartialInspectionTests` 6건 | 2건 | 시나리오 1: 60 → 남은 미검사 40 | 검사 입력 잔량 표시 (캡처 04) |
| R3 | 덮어쓰지 않고 이력에 추가 | `R03_AppendOnlyHistoryTests` 19건 | 2건 + 앱 계정 직접 수정 거부 6건, 역할 변경 이력 트리거 1건 | 시나리오 1·2: 원장에 전 과정 기록 | 이력 원장 (캡처 08) |
| R4 | 불합격·보류·정정·반려는 사유 필수 | `R04_ReasonRequiredTests` 10건 | 3건 | 시나리오 1·2: 사유 입력 | 검사 입력·불합격 처리 (캡처 05) |
| R5 | 검사자 본인 승인 금지 | `R05_IndependentApprovalTests` 5건 | 2건 | **시나리오 3**: 버튼 비활성화, 우회 제출도 서버 거절, 타인 승인 성공 | 출하 승인 (캡처 06) |
| R6 | 같은 요청 키는 한 번만 반영 | `R06_IdempotencyTests` 11건 | 5건 + API 재전송 `Idempotent-Replayed`, 키 누락 400 | 폼마다 새 요청 키 | 전 업무 화면 |
| R7 | 출하 ≤ 승인 수량 | `R07_ShipWithinApprovedTests` 8건 | 2건 | 시나리오 1: 승인 95에 100 출하 → 거절, 95 출하 | 출하 실적 (캡처 07) |
| R8 | 동시 요청은 LOT 단위 직렬화 | `R08_ConcurrencyTests` 6건 | 2건 | | |
| R9 | 초과 검사분은 보류로 기록, 삭제하지 않음 | `R09_OverageHeldTests` 5건 | 3건 (대사 '초과 보류' 구분 포함) | | 재고 대사 (캡처 09) |
| R10 | 모든 기록에 작업자·시각·사유 | `R10_AuditTrailTests` 6건 | 1건 | 시나리오 3: 승인자가 검사자와 다름을 원장에서 확인 | 이력 원장 |
| R11 | 합격은 전 검사 항목 측정 + 규격 안 | (단위 6 검증 뒤 추가, 규칙 테스트 범위 밖) | 12건 | 시나리오 1·2: 규격 안·밖 측정값 입력 | 검사 입력 자동 판정 |

## 규칙 외 검증

| 대상 | 테스트 |
| --- | --- |
| 재고 대사 뷰(`vw_LotReconciliation`) | `Admin/ReconciliationTests` 4건: 정상, R9 초과 보류 구분, 수량 조작 불일치, 등식 차이 ≠ 초과분 |
| 독립 대조 앱 | `Admin/IndependentReconcileTests` 8건: 전 과정 일치, R9 초과는 불일치 아님, SP 밖 조작 6종 검출(근거 행 없는 원장, 검사 행과 안 맞는 원장 포함) |
| 재검사 후 상태 | `StoredProcedures/ReinspectStatusTests` 3건 (E2E 시나리오 2에서 발견한 결함, 실사용 피드백 A2 "불합격이 남았는데 출하 완료"의 회귀 테스트) |
| LOT 조회·상세, 원장 표시 | `Screens/LotDetailTests` 9건(역할별 접근·404, 생산 담당이 사유·측정값·다음 할 일을 봄, 검사자 최근 처리 내역, 대시보드 불합격 처리 = DB), `Screens/LedgerTextTests` 12건(원장 행을 한 줄 문장으로) |
| 불량 유형·폐기 권한 | `Defects/DefectAndScrapTests` 5건(유형 이름이 사유, 기타는 사유 필수, 합격·중지 유형 거절, 기존 사유만 호출 유지, 검사자 폐기·관리자 재검사 거절, 폐기 화면·API 권한), E2E 시나리오 5 |
| 검사 일정 협의 | `Schedule/ScheduleTests` 11건(결정된 기한 변경은 결정권자 재확인, 지연 카드 = 목록, 예전 의뢰 키 재전송, 생산 담당 메뉴 통합, 긴급 사유·지난 기한 거절, 회신→수락 기한 확정, 거절→결정권자, 관리자·승인권자만 결정, 회신 조건, 기록 추가만·앱 계정 직접 쓰기 거부, 기한 기준 지연 판단, 화면 권한·긴급 정렬), E2E 시나리오 4 |
| 비밀번호 규칙 | `Api/PasswordPolicyTests` 5건 (데모 비밀번호 `12341234!` 허용, 숫자·특수문자·6자 미만 거절) |
| 역할·권한 | 역할 없는 사용자 403, 역할 변경 이력·사유 필수·자기 관리자 해제 금지 |
| 기준정보 CSV | 전부 반영 또는 전부 거절, 줄 번호 안내, 수식 무력화 |
| 대시보드 API | 관리자 전용, KPI = 원본 테이블 독립 집계, 지연·불일치 조치 순서 |
| 명령 API 확장·환경 일관성 | `Api/CommandApiTests`: LOT 등록 `201 Created`, 일정 협의 API 전체 흐름(`inspection-request` → `propose` → `respond` → `decide`), `Development` 환경 `/api/*` `ProblemDetails` JSON 응답 |
| 자동화 | 08:00 경계, 1회 생성, 엑셀 내용 = 집계 뷰, 지연 알림 1회 기록·수정 불가, 내려받기 경로 조작 404 |

## 실행

```bash
dotnet test                                   # 규칙 81 + 통합 158 (Docker 필요, Testcontainers)
docker compose up -d                          # 앱 기동
cd tests/e2e && npm ci && npx playwright test # E2E (앱이 떠 있어야 함)
dotnet run --project tools/Reconcile          # 독립 대조 (불일치 있으면 종료 코드 1)
```
