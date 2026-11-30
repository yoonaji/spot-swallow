# spot-swallow

제비처럼 사라졌다가 다시 돌아오는 스팟 워커. 하지만 메시지는 절대 삼키지 않습니다. (*Never swallows a message.*)

**정합성과 무결성이 깨지면 안 되는 비동기 작업 처리 시스템**을 언제 꺼질지 모르는 스팟 인스턴스 위에서 돌립니다.
특정 업무용이 아니라, "입력을 받아 계산하고 결과를 한 번만 확정하는" 작업이면 어느 분야에나 쓸 수 있는 구조입니다.

- 워커가 아무 때나 죽어도 작업이 유실되거나 중복되지 않아야 합니다.
- 털린 워커가 결과를 바꿀 수 없어야 합니다.
- 그 위에서 복구 시간과 동시 회수를 고려해 여유 워커를 정하는 **적응형 여유 용량 제어**를 연구했습니다.

예시 작업으로는 정합성과 무결성이 가장 엄격하게 요구되는 대중적인 서비스인 **정산**(거래 → 수수료 → 정산금)을 골랐습니다.
돈이 1원이라도 틀리거나 두 번 지급되면 바로 드러나기 때문에, 정합성을 시험하기에 가장 까다로운 기준입니다.
다른 분야에 적용하는 방법은 [다른 분야에 적용하기](#다른-분야에-적용하기)에 있습니다.

> 경희대학교 컴퓨터공학과 2026 졸업프로젝트
> "가변적 복구 시간과 동시 회수를 고려한 스팟 인스턴스 기반 비동기 작업 처리 시스템의 적응형 여유 용량 제어"

**1분 시연**: [docs/demo/demo.mp4](docs/demo/demo.mp4)

- 스팟 3대를 경고 없이 동시에 죽여도 대사 결과는 정상입니다.
- 누가 DB 에서 결과를 1원 바꾸면 대사와 알림이 잡고, 감사 체인에 누가 바꿨는지 남습니다.

## 결론: 서버 복구 시간으로 고른다

회수가 몰리는 기록으로 복구 시간(새 서버가 일할 수 있게 되기까지)을 바꿔 가며 시뮬레이션했습니다.
각 칸은 `위반율 · 비용(온디맨드만 = 1)` 이고, 위반은 5분 안에 못 끝난 작업입니다.

| 복구 시간 | AWS 재조정 (기본) | 고정 여유 2대 (기존 논문식) | 제안 기법 | 고를 것 |
|---|---|---|---|---|
| 1~2.5분 | 0% · 0.35 | 0% · 0.56 | 0% · 0.35 | 같음, AWS 기본으로 충분 |
| 3.75분 | 0% · 0.37 | 0% · 0.56 | 0% · 0.48 | **AWS 기본** (제안은 비용만 더) |
| 5분 | 0.72% · 0.40 | 0.25% · 0.58 | 0.40% · 0.56 | AWS 기본보다는 제안 (고정 여유가 위반은 더 낮음) |
| 7.5분 | 3.52% · 0.43 | 3.79% · 0.62 | **1.70%** · 0.61 | **제안** |
| 10분 | 7.46% · 0.48 | 7.39% · 0.68 | **1.75%** · 0.69 | **제안** |
| 15분 | 14.91% · 0.61 | 13.07% · 0.77 | **3.05%** · 0.73 | **제안** |

![복구 시간에 따른 위반율과 비용](docs/figures/crossover.png)

- **복구 4분 이하**: AWS 기본 기능으로 충분합니다. 서울 c6i.large 실측 복구는 약 15초로 이 영역입니다.
- **5분부터**: 제안 기법이 AWS 기본보다 위반이 적습니다(0.72% → 0.40%, 비용 +40%). 다만 5분에서는 고정 여유 2대가 위반이 더 낮습니다(0.25%).
- **7.5분 이상**: AWS 기본(위반 2~5배 적음, 비용 20~44% 더)과 기존 고정 여유(비슷한 비용에 위반 2~4배 적음) 모두보다 낫습니다. 평균 회수율 기반(Snape식)은 10분에서 8.69% vs 1.75% 였습니다.
- **실제 시스템** (부팅 10분, 회수가 몰린 구간, 정책당 1회): 마감 초과가 AWS 기본 48.8%, 고정 +2 40.3%, 제안 0% 였습니다. 비용도 제안이 가장 낮았습니다($0.347 vs $0.382, $0.357).
- **복구가 길어지는 경우**: 용량이 부족한 GPU, 큰 모델·이미지 적재, 무거운 준비 절차입니다. 적용 예시는 GPU 배치 추론입니다.

고정 여유는 작은 위기에 강하고, 제안 기법은 큰 위기에 강합니다. 고정 여유는 늘 떠 있어 복구가 목표를 살짝 넘는 정도는 바로 메웁니다.
하지만 회수가 몰리면 스팟 여유도 같이 사라집니다. 제안 기법은 그때 필요한 만큼 온디맨드로 옮깁니다.

## 핵심 결과

| 질문 | 결과 | 근거 |
|---|---|---|
| 워커가 아무 때나 죽어도 결과가 맞나 | 경고 없는 강제 종료 1,449회와 커밋 직후 자체 종료 148회, 작업 7,000건에서 유실·중복·금액 불일치 0 | [week3-kill-1000](docs/week3-kill-1000.md) |
| 어디서 죽어도 맞나 | 장애 지점 8종(발행기, 워커 계산 중·커밋 후, 브로커·DB 재시작, 독성 메시지, 동시 대량 회수) × 3회, 작업 9,600건 PASS | [week3-fault-matrix](docs/week3-fault-matrix.md) |
| 환경을 모를 때 설정 하나로 버티나 | 8개 환경(평상시~복구 15분)을 설정 하나로 돌렸습니다. AWS 기본 대비 평상시 비용은 같고(0.37) 최악 위반율은 14.91% → 3.05% (p=0.95). 기존 논문식 스팟 여유 3대 대비 비슷한 비용(0.66 vs 0.65)에 최악 위반율 10.61% → 0.67% (p=0.99) | [week4-hardening](docs/week4-hardening.md) 3절 |
| 위기 뒤 스팟으로 빨리 돌아오면 싸지나 | 공짜로 싸지지 않습니다. 회수 기억을 24시간에서 30분으로 줄이면 p=0.95 는 오히려 비싸지고(0.505 → 0.532) 위반율이 2배가 됩니다. 싸게 가려면 p 를 낮추는 쪽이 낫습니다 | [week4-hardening](docs/week4-hardening.md) 8절 |
| 환경을 미리 알면? | 결과를 본 뒤 그 환경에 맞춘 AWS 혼합 설정(온디맨드 k대 고정)은 제안 기법과 같거나 낫습니다. 하지만 복구 시간과 회수 패턴은 미리 알 수 없어 현실에서는 k 를 고를 수 없습니다 (오라클에 가까운 비교) | [week4-hardening](docs/week4-hardening.md) 3절 |
| 한 달에 얼마인가 | 하루 15만 건 규모, 공개 가격 기준 월 비용: 온디맨드만 $289, AWS 기본 $109, 스팟 여유 3대 $170, 제안 p=0.95 $136, p=0.99 $181 (시뮬레이션) | [cost-report](docs/cost-report.md) |
| 복구 몇 분을 처리 순서로 메울 수 있나 | 급한 작업 우선순위 큐: 워커 3/4 회수 중 급한 작업 마감 초과 68.5% → 0% | [week4-hardening](docs/week4-hardening.md) 4절 |
| 긴 작업이 죽으면 처음부터 다시 하나 | 중간 저장으로 계산 240초 절약, 전체 처리 시간 −16% | [week4-hardening](docs/week4-hardening.md) 5절 |
| 털린 워커가 결과를 바꿀 수 있나 | 워커 계정은 추가만 할 수 있습니다. 관리자 변경, 트리거 우회, 감사 기록 변조, 체인 재계산까지 모두 드러납니다. 보안 시험 23/23 | [threat-model](docs/threat-model.md), [week4-hardening](docs/week4-hardening.md) 6절 |
| 보안이 복구를 늦추나 | Vault 동적 시크릿 부트스트랩 92ms, 복구 시간의 약 1% (EC2 20회) | [tready-ec2](docs/tready-ec2.md) |
| 사람이 모르는 장애를 잡을 수 있나 | GameDay 1회차(원장 변조): 감지 10초, 복구 22초 | [gameday](docs/gameday/report-1.md) |

이론(시뮬레이터)과 실제가 달랐던 점과 다음 설계에서 고려할 점은 [week4-hardening](docs/week4-hardening.md) 7절에 모았습니다.

## 다른 분야에 적용하기

정산은 예시 작업일 뿐이고, 정합성·무결성 장치와 여유 용량 제어는 작업 내용과 무관합니다. 바꿀 곳은 "무엇을 입력으로, 무엇을 계산하나" 세 군데입니다.

| 구성 요소 | 범용 여부 | 다른 분야에 쓸 때 |
|---|---|---|
| Outbox, 수동 Ack, 커밋 후 Ack, DLQ | 그대로 | 그대로 |
| 결과 PK 로 한 번만 확정 (멱등성) | 그대로 | 작업 ID 를 요청 내용에서 정하는 규칙만 정함 |
| 워커 최소 권한, 결과 감사 해시 체인, DB 밖 앵커 | 그대로 | 결과 표 이름만 맞춤 |
| 여유 용량 제어기, 시뮬레이터 | 그대로 | 작업 처리 시간·도착률·복구 시간만 다시 잼 |
| 대시보드, 알림, 런북, 장애 주입 시험 | 그대로 | 그대로 |
| 입력 데이터 (`transactions`) | 바꿈 | 그 분야의 불변 입력 (주문, 이벤트, 원본 파일 등) |
| 계산 (`SettlementCalculator`, `SettlementAccumulator`) | 바꿈 | 그 분야의 계산. 같은 입력이면 같은 결과가 나와야 함 |
| 대사의 재계산 (`/reconciliation`) | 바꿈 | 입력으로 결과를 다시 계산해 비교하는 방법 |

같은 구조가 맞는 예:

| 분야 | 작업 1건 | 틀리면 안 되는 것 |
|---|---|---|
| 결제·정산 (예시) | 가맹점 × 정산일의 정산금 | 금액, 중복 지급 |
| 포인트·쿠폰 | 회원 × 기간의 적립·차감 | 잔액, 이중 적립 |
| 주문·재고 | 주문 1건의 재고 차감·확정 | 재고 수량, 이중 차감 |
| 통신·전력 요금 | 고객 × 월의 사용량 과금 | 청구 금액 |
| 보험·급여 | 청구 1건 / 직원 × 월의 지급액 | 지급액, 중복 지급 |
| 데이터·AI 배치 (GPU 배치 추론 등) | 입력 묶음 1개의 처리 결과 | 결과 누락, 중복 저장 |

마지막 줄처럼 복구가 긴 작업(GPU 확보, 큰 모델 적재)일수록 여유 용량 제어의 효과가 커집니다 (위 결론 표).

## 어떻게 동작하나

### 구조

```
 [안정 영역: 온디맨드]                                        [스팟 영역]
  클라이언트 ─POST─▶ settlement-api ──(1 트랜잭션)──▶ PostgreSQL
                        │  settlement_jobs + outbox      ▲   ▲
                        │                                │   │ 짧은 트랜잭션으로 결과 확정
                   Outbox 발행기 ──Publisher Confirm──▶ RabbitMQ ──수동 Ack──▶ settlement-worker × N
                                                                     (prefetch=1)
  Python 제어기 ──워커 수 결정·교체──▶ (스팟 / 온디맨드 워커)
  Prometheus / Grafana ◀── 지표 (작업 나이, 큐, 워커 수, 대사 불일치, DLQ)   대사 ── 결과 감사 해시 체인 + DB 밖 앵커
```

### 정합성: 어디서 죽어도 결과가 맞게

전달은 최소 한 번(at-least-once), 반영은 정확히 한 번(effectively-once)입니다.

| 장애 상황 | 일어나는 일 | 막는 장치 |
| --- | --- | --- |
| 작업 저장 직후, 큐 발행 전에 API 가 죽음 | 아웃박스에 남아 있어 재시작 후 발행 | Transactional Outbox |
| 브로커 수신 후, 발행 완료 표시 전에 죽음 | 같은 메시지가 한 번 더 발행됨 | 워커 멱등성 |
| 워커가 계산 중 회수됨 | Ack 가 없으므로 다른 워커에게 재전달 | 수동 Ack |
| 워커가 커밋 후, Ack 전 회수됨 | 재전달되지만 PK 충돌로 결과는 한 번만 확정 | `settlement_results.job_id` PK |
| 다시 해도 실패하는 메시지 | DLQ 로 격리, 큐 전체가 막히지 않음 | Dead Letter Queue |
| DB 일시 장애 | 커밋 전이므로 큐로 되돌려 재시도 | 커밋 후 Ack 순서 |
| 털린 워커가 결과를 바꾸려 함 | 권한 거부 (결과·이력은 추가만) | 워커 전용 최소 권한 DB 계정 |
| 관리자가 결과를 몰래 바꿈 | 감사 체인·DB 밖 앵커와 달라 대사가 잡음 | 결과 감사 해시 체인 |

### 여유 용량 제어: 스팟과 온디맨드를 얼마나 섞을까 (`capacity/policies.py`)

1. 주기마다 도착률, 처리율, 큐 길이를 잽니다.
2. 새 서버가 준비되는 시간의 꼬리값(q_p(Tready))과, 그동안 한꺼번에 회수될 비율의 꼬리값(f_p)을 기록에서 구합니다.
3. (스팟 n대, 온디맨드 d대) 중에서 "그만큼 회수돼도 5분 목표를 지키는" 가장 싼 조합을 고릅니다.
4. 평소에는 스팟만 쓰는 조합이 가장 쌉니다. 회수가 몰리면 온디맨드를 섞고, 위험 추정이 내려가면 다시 스팟으로 돌아옵니다. 줄일 때는 10분을 기다립니다.
5. AWS 재조정(회수 경고를 받으면 즉시 교체)과 함께 씁니다. 교체할 때는 새 서버가 준비된 뒤에 기존 서버를 내립니다.

## 실행

필요: JDK 21, Maven, Docker, Python 3

```bash
mvn -q package -DskipTests
docker compose up -d --build --scale settlement-worker=3

python3 scripts/e2e.py --resubmit        # 작업 100건 처리 후 대사 결과 확인
```

| 주소 | 용도 |
| --- | --- |
| http://localhost:8080/reconciliation | 대사 결과 (유실·중복·금액 불일치·감사 체인) |
| http://localhost:15672 | RabbitMQ 관리 화면 (로컬 기본 계정 swallow / swallow) |
| http://localhost:9090 | Prometheus |
| http://localhost:3000 | Grafana |

### 장애 주입

```bash
# 워커가 "커밋 후, Ack 전" 에 30% 확률로 즉시 종료 (kill -9 와 같은 효과)
CHAOS_CRASH_POINT=AFTER_COMMIT_BEFORE_ACK CHAOS_CRASH_PROBABILITY=0.3 scripts/reset.sh 3
python3 scripts/e2e.py

# 계산 중 종료
CHAOS_CRASH_POINT=BEFORE_COMMIT CHAOS_CRASH_PROBABILITY=0.3 scripts/reset.sh 3

# 발행기가 브로커 수신 후, 발행 완료 표시 전에 종료
CHAOS_PUBLISHER_CRASH_PROBABILITY=0.2 scripts/reset.sh 3

# 실행 중인 워커를 4초마다 하나씩 docker kill (스팟 회수 흉내)
scripts/reset.sh 3 && python3 scripts/e2e.py --kill-every 4

python3 scripts/fault_matrix.py          # 장애 지점 8종 × 3회
python3 scripts/security_drill.py        # 워커 최소 권한, 감사 체인, 앵커 (23개 확인)
```

워커는 스스로 재시작하지 않습니다(`restart: "no"`). 그 역할은 `e2e.py` 나 Python 제어기(`controller/main.py`)가 맡습니다.

### 시뮬레이션

```bash
pip install matplotlib pytest
python3 -m pytest -q tests                                 # 제어 알고리즘 단위 테스트
python3 -m sim.run_experiments --only tready_sweep         # 복구 시간별 비교 (결론 표)
python3 -m sim.run_experiments --only frontier robust      # 가장 강한 기준선, 설정 하나로 8개 환경
python3 -m sim.run_experiments --only memory --seeds 20    # 회수 기억 기간
python3 -m sim.plots && python3 -m sim.plots_week4         # 그림과 표
```

### 시연

```bash
mvn -q package -DskipTests
docker compose up -d --build postgres rabbitmq settlement-api prometheus grafana
node scripts/record_demo.js &   # (선택) 녹화. 끝나면 docs/demo/demo.mp4
python3 scripts/demo.py          # 약 5분: 제어기 기동 → 부하 → 스팟 3대 회수 → 교체 → 대사 → 1원 변조 탐지 → 복구
# 브라우저: http://localhost:3000/d/spot-swallow?refresh=5s&from=now-5m&to=now
```

## API (예시 작업: 정산)

| 메서드 | 경로 | 설명 |
| --- | --- | --- |
| POST | `/settlement-jobs` | `{"merchantId":"M0001","settlementDate":"2026-11-01"}` 접수. 새로 접수되면 202, 이미 있으면 200 (멱등) |
| GET | `/settlement-jobs/{jobId}` | 작업 상태와 정산 결과 |
| GET | `/reconciliation` | 대사: 입력 거래로 다시 계산한 금액과 확정 결과, 감사 체인 비교 |
| POST | `/admin/seed` | 실험용 합성 거래 적재 |
| GET, POST | `/admin/dlq`, `/admin/dlq/replay` | DLQ 조회, 재처리 |
| POST | `/admin/audit-anchor` | 감사 체인 끝 해시를 지금 DB 밖에 남김 (평소에는 1분마다) |

## 데이터 모델

`outbox`, `job_events`, `job_checkpoints`, `result_audit` 와 작업·결과 표의 구조는 범용이고, `transactions` 와 결과의 금액 칸이 정산 예시에 맞춘 부분입니다.

- `transactions`: 정산 입력 거래 (불변)
- `settlement_jobs`: 가맹점 × 정산일 = 작업 1건. `job_id` 가 요청에서 결정되어 같은 요청은 두 번 접수되지 않음
- `outbox`: 작업과 같은 트랜잭션으로 기록되는 발행 대기 메시지
- `settlement_results`: 확정 결과. `job_id` PK 가 멱등성의 핵심
- `job_events`: 처리 이력 (접수, 확정, 중복 흡수, DLQ 격리)
- `job_checkpoints`: 긴 작업의 중간 저장 (속도용, 정합성과 무관)
- `result_audit`: 결과 추가·변경·삭제마다 DB 트리거가 남기는 SHA-256 해시 체인 (추가만 가능)

## 문서

| 문서 | 내용 |
|---|---|
| [measurements](docs/measurements.md), [tready-ec2](docs/tready-ec2.md) | 처리 시간, EC2 복구 시간·보안 부트스트랩 실측 |
| [week2-simulation](docs/week2-simulation.md) | 시뮬레이터, 정책 비교, 복구 시간 경계선 |
| [week3-fault-matrix](docs/week3-fault-matrix.md), [week3-kill-1000](docs/week3-kill-1000.md) | 장애 주입 매트릭스, 강제 종료 1,000회 이상 |
| [week4-spot-notice](docs/week4-spot-notice.md), [week4-live-long-boot](docs/week4-live-long-boot.md) | 회수 경고 처리, 부팅 10분 실제 시스템 비교 |
| [week4-hardening](docs/week4-hardening.md) | 교체 순서 수정, 가장 강한 기준선, 마감 등급, 중간 저장, 최소 권한·감사 체인, 이론과 실제의 차이, 회수 기억 기간 |
| [threat-model](docs/threat-model.md) | 위협 모델과 신뢰 경계 |
| [cost-report](docs/cost-report.md) | 월 비용 금액표 |
| [runbook](docs/runbook.md), [gameday](docs/gameday/README.md) | 알림별 대응 절차, GameDay |
| [decisions](docs/decisions.md), [failure-log](docs/failure-log.md) | 설계 결정, 실패와 수정 기록 |

원자료는 `docs/data/`, 그림은 `docs/figures/` 에 있습니다.

## 한계

- 정합성 실험은 로컬 Docker(`docker kill`)에서 했습니다. 실제 EC2 에서는 복구 시간과 보안 부트스트랩 비용만 쟀습니다.
- 여유 용량 제어의 비교는 대부분 시뮬레이션입니다. 실제 시스템으로는 위기 구간 두 곳을 정책마다 1회씩 확인했고, 부팅 지연은 흉내 낸 값입니다.
- 회수 기록은 GPU 4대 클러스터 하나와 CPU 풀 하나뿐입니다 (Can't Be Late, NSDI'24 공개 기록).
- "AWS 재조정"은 단순화한 모델이고, Snape식 기준선은 단순화한 재구현입니다.
- 남은 보안 과제(워커 전용 RabbitMQ 계정, 관리 API 인증, mTLS 등)는 [threat-model](docs/threat-model.md) 5절에 있습니다.

## 진행 상황

- [x] 1주차: 백엔드 뼈대 (Outbox, 수동 Ack, 멱등성, 대사, 장애 주입 훅), 처리 시간 측정, 공개 회수 기록 변환, EC2 복구 시간·보안 부트스트랩 측정
- [x] 2주차: 제어기와 시뮬레이터, 정책 비교, 복구 시간 경계선
- [x] 3주차: Python 제어기 연동, 회수 주입기, Grafana 대시보드·알림, DLQ 재처리, 장애 주입 매트릭스, 강제 종료 1,000회 이상
- [x] 4주차: 회수 경고 처리, 실제 시스템 정책 비교, 가장 강한 기준선, 마감 등급, 중간 저장, 최소 권한·감사 체인, 위협 모델, 비용표, 시연, 회수 기억 기간
- [ ] GameDay 2·3회차 (사람이 대응), 최종 보고서, 발표자료
