# 애착 백엔드

반려동물 용품 오픈마켓의 주문·결제·정산과 상품 검수를 처리합니다. 구매자는 여러 스토어의 상품을 한 번에 결제하고, 셀러는 자기 주문만 발송합니다. 운영자는 배송이 늦어진 주문과 검토가 필요한 상품을 찾아 조치합니다.

AI·SW마에스트로 17기 · 2026.04–11 · 3인 팀 · [세 웹의 전체 화면](https://github.com/SOMEHOW-VVORKING/aechak_fe#화면) · [AI 검수 파이프라인](https://github.com/SOMEHOW-VVORKING/aechak_ai)

[모듈 구조](#모듈-구조) · [주문부터 정산까지](#주문부터-정산까지) · [이벤트 전달](#이벤트-전달) · [상품 검수](#상품-검수) · [로컬 실행](#로컬에서-띄우기)

## 모듈 구조

![구매자 웹·셀러센터·관리자 웹에서 API와 배치, MySQL·Redis·Kafka·S3, AI 서버까지의 연결](docs/readme/architecture.png)

Gradle 멀티모듈 프로젝트에서 **API 3개와 배치 1개**를 각각 실행합니다. 네 프로그램이 같은 MySQL과 도메인 코드를 공유합니다. 구매자·셀러·관리자가 같은 주문을 보더라도 허용하는 명령이 달라 HTTP 진입점은 나눴습니다. 스키마 변경은 `api`의 Flyway에서 한 번만 적용합니다.

```text
boot/                        실행 단위
├── api/       :api          8080 · 공통 로그인, 구매, 리뷰, SNS
├── seller/    :seller-api   8081 · 입점 신청, 상품과 재고, 배송, 정산 조회
├── admin/     :admin        8082 · 입점 심사, 상품 검수, 제재, 분쟁 조정
└── batch/     :batch        만료, 배송 상태 갱신, 환불, 정산, 결제 대사

application/                 유스케이스, 트랜잭션, 외부 시스템을 호출하는 인터페이스
domain/                      주문·상품 등 도메인 모델, 상태 전이, 저장소 인터페이스
message/                     Kafka 메시지와 공통 봉투 형식
infra/
├── persistence/             JPA, Elasticsearch
├── client/                  결제, 소셜 로그인, AI, 파일, 메일, 문자, 배송 추적
├── kafka/                   발행, 아웃박스 복구, 소비 오류 처리
└── redis/                   인증·세션 관련 저장소
common/                      오류 코드, 예외 등 공통 규약
web-common/ · web-security/  HTTP 응답, 인증과 접근 제어
pii/                         개인정보 암호화와 검색용 해시
```

- [모듈 등록](settings.gradle.kts)에서 디렉터리와 Gradle 프로젝트 이름을 연결합니다. 예를 들어 `boot/seller`의 빌드 명령은 `./gradlew :seller-api:bootJar`입니다.
- [도메인](domain/build.gradle.kts)은 JPA 매핑을 가진 엔티티를 사용하되 Spring 의존성을 두지 않습니다. [애플리케이션](application/build.gradle.kts)은 유스케이스를 조합하고, DB와 외부 API의 구현은 [infra](infra/)에서 주입합니다. 물리 모듈 사이의 의존은 Gradle이 검사합니다. 같은 모듈 안에서 도메인끼리 참조하는 방식은 [계층 규칙](docs/00-overview.md)을 따릅니다.
- 세 API가 로그인과 토큰 발급 코드를 따로 갖지 않습니다. `api`가 발급한 토큰을 셀러와 관리자 API에서도 검증하고, 각 요청에서 권한과 소유자를 확인합니다.

### 전화번호를 저장하고 검색하는 방법

동일 번호로 가입한 계정이 있는지 확인할 때는 전체 번호가 필요하고, 운영자가 고객을 찾을 때는 끝 네 자리만 알 수도 있습니다. [PhonePiiEncoder](application/src/main/kotlin/com/aechak/application/user/verification/support/PhonePiiEncoder.kt)는 정규화한 번호 하나에서 복원용 암호문과 검색용 HMAC 두 개를 만듭니다. 전체 번호와 끝 네 자리에는 서로 다른 용도 값을 적용합니다. 한 입력을 세 컬럼에 저장하므로 변환은 유스케이스에서 명시적으로 호출하고, 암호화 구현은 [pii 모듈](pii/src/main/kotlin/com/aechak/pii/PiiCryptoAdapter.kt)에 둡니다.

## 주문부터 정산까지

| 두 스토어의 장바구니 | 결제 완료 | 한 결제에 속한 주문 두 건 | 한 스토어의 구매확정 |
|---|---|---|---|
| ![판매자별로 나뉜 상품 세 개](docs/readme/cart.webp) | ![주문그룹 결제 금액 55300원](docs/readme/paid.webp) | ![두 셀러의 주문 내역](docs/readme/orders.webp) | ![애착 스토어 구매확정](docs/readme/confirmed.webp) |

로컬에서 상품 3개를 **55,300원**에 모의 결제한 사례입니다. 멍냥상회 상품 17,900원에 배송비 2,500원이 붙었고, 애착 스토어의 두 상품은 합계 34,900원으로 무료배송 조건을 충족했습니다. 애착 스토어 주문만 발송하고 구매확정하자 수수료 3,769원을 뺀 **31,131원**이 해당 셀러의 정산 대기 목록에 표시됐습니다.

| 셀러가 자기 주문에 송장을 등록 | 구매확정 후 주문별 정산 내역 |
|---|---|
| ![택배사와 운송장 번호 등록](docs/readme/invoice.webp) | ![상품 금액과 수수료, 지급 예정일](docs/readme/ledger.webp) |

화면은 가상 계정과 시연 데이터로 촬영했습니다. 카카오·결제사·배송 추적·모델 호출에는 대역을 사용했습니다. [사진 출처](docs/readme/image-credits.md)

### 결제는 한 번, 배송과 정산은 각각

```text
OrderGroup                         구매자 한 명의 결제 단위
├── Order · 멍냥상회                배송비와 배송 상태를 판매자별로 관리
│   └── OrderItem · 탈취 스프레이
└── Order · 애착 스토어             발주 확인 → 발송 → 배송 완료 → 구매확정
    ├── OrderItem · 공 장난감       구매확정 시 품목별 정산 원장 생성
    └── OrderItem · 고양이 사료
```

| 문제가 생기는 시점 | 처리 방식 | 구현 |
|---|---|---|
| 주문 버튼을 두 번 누름 | 멱등키와 구매자를 먼저 확인합니다. 동시 요청이 모두 통과하면 DB의 유일 제약이 중복 생성을 막고, 충돌한 요청은 트랜잭션 밖에서 첫 결과를 다시 읽습니다. | [OrderFacade](application/src/main/kotlin/com/aechak/application/order/facade/OrderFacade.kt) |
| 서로 다른 구매자가 마지막 재고를 주문함 | 옵션 조합 ID 순서로 차감해 잠금 순서를 맞춥니다. 수량이 충분할 때만 갱신하는 SQL이 0행을 반환하면 재고 부족으로 주문을 롤백합니다. | [OrderService](application/src/main/kotlin/com/aechak/application/order/service/OrderService.kt) · [OptionCombinationRepositoryAdapter](infra/persistence/jpa/src/main/kotlin/com/aechak/infra/persistence/product/option/OptionCombinationRepositoryAdapter.kt) |
| 결제 완료 화면과 웹훅이 동시에 도착함 | 결제사 조회는 DB 트랜잭션 밖에서 합니다. 승인 결과와 주문그룹 전이는 함께 반영하고 이미 처리된 그룹은 결과만 반환합니다. | [PaymentFacade](application/src/main/kotlin/com/aechak/application/payment/facade/PaymentFacade.kt) |
| 결제창을 닫은 채 시간이 지남 | 결제 대기 주문을 만료 대상으로 찾습니다. 결제 확정과 만료가 같은 그룹을 두 번 처리하지 않도록 상태 전이를 조건부로 수행합니다. 만료가 확정되면 선차감한 재고와 적립금을 복구합니다. | [OrderExpiryService](application/src/main/kotlin/com/aechak/application/order/service/OrderExpiryService.kt) |
| 구매자 확정과 자동 확정이 겹침 | 확정, 적립금 지급, 정산 원장 생성을 한 트랜잭션에서 처리합니다. 품목별 원장 키는 `SETTLE:ORDER_ITEM:{id}`입니다. | [OrderConfirmService](application/src/main/kotlin/com/aechak/application/order/service/OrderConfirmService.kt) · [Settlement](domain/src/main/kotlin/com/aechak/domain/settlement/settlement/Settlement.kt) |

구매확정은 `READ_COMMITTED`에서 처리합니다. 확정 처리 중 다른 요청이 클레임을 접수했을 때, 상태를 선점한 뒤의 조회가 그사이 커밋된 클레임을 볼 수 있어야 하기 때문입니다. 기본 지급 예정일은 구매확정일에서 5일 뒤입니다. 배치는 지급 대상 원장을 묶습니다. **은행 송금과 지급 완료 처리까지 연결되지는 않았습니다.**

### 취소·반품·교환과 결제 대사

주문과 클레임은 수명이 다릅니다. 교환을 승인하면 회수와 재배송이 남고, 반품을 승인하면 회수와 환불이 남습니다. 승인 여부와 환불 성공 여부를 별도로 기록해야 CS 담당자가 다음에 처리할 일을 알 수 있습니다.

- [ClaimRefundFacade](application/src/main/kotlin/com/aechak/application/order/claim/facade/ClaimRefundFacade.kt)에서 환불 대상을 먼저 선점하고 결제사 취소를 호출한 뒤 결과를 별도 트랜잭션에서 반영합니다. 요청액과 확정액이 다르면 원장 차감을 보류합니다.
- [PaymentReconciliationClassifier](application/src/main/kotlin/com/aechak/application/payment/reconciliation/service/PaymentReconciliationClassifier.kt)는 결제사 내역과 내부 결제·주문그룹을 대조합니다. 결제사 승인 후 내부 확정이 누락된 건은 자동 복구 후보입니다. 금액 불일치, 내부에서 찾을 수 없는 거래, 이미 취소된 주문의 승인은 수동 확인 대상으로 분류합니다.

<details>
<summary>환불에 실패했을 때 셀러와 운영자가 보는 화면</summary>

로컬 결제 대역에 취소 실패를 설정해 재현했습니다.

| 셀러 클레임 상세 | 관리자 클레임 상세 |
|---|---|
| ![셀러가 확인하는 환불 실패](docs/readme/refund-failed.webp) | ![관리자가 확인하는 환불 상태](docs/readme/admin-refund.webp) |

</details>

## 이벤트 전달

판단 기준은 **후속 작업이 실패하면 원래 요청도 실패해야 하는지**, **커밋 직후 서버가 꺼졌을 때 그 작업을 잃어도 되는지**입니다.

| 전달 방식 | 실제 사용처 | 실패 시 동작 |
|---|---|---|
| 동기 유스케이스 호출 | 주문과 재고 차감, 구매확정과 정산 원장 | 같은 트랜잭션에서 롤백 |
| Spring Application Events | 최근 검색어 저장, 문의·신고 알림, 옵션 변경 후 판매 상태 갱신 | 커밋 뒤 별도 작업으로 실행합니다. 프로세스가 종료되면 미처리 작업은 사라질 수 있습니다. |
| Transactional Outbox + Kafka | 상품 검수 요청, 리뷰 이벤트 | 업무 데이터와 발행할 메시지를 함께 저장합니다. 발행이 늦어지거나 중복될 수 있어 재발행과 소비자 중복 방지를 함께 둡니다. |

### Spring Application Events

[ProductKeywordSearchEventListener](application/src/main/kotlin/com/aechak/application/search/listener/ProductKeywordSearchEventListener.kt)와 [InquiryNotificationListener](application/src/main/kotlin/com/aechak/application/inquiry/listener/InquiryNotificationListener.kt)는 `@TransactionalEventListener(AFTER_COMMIT)`와 `@Async`를 사용합니다. 검색 결과를 보내는 요청이 최근 검색어 저장을 기다릴 필요가 없고, 롤백된 문의에 대해 알림을 보내서도 안 됩니다. [OptionStockEventListener](application/src/main/kotlin/com/aechak/application/product/listener/OptionStockEventListener.kt)는 커밋 이후 DB 변경을 위해 `REQUIRES_NEW`로 새 트랜잭션을 엽니다. 재고 차감 자체는 주문 트랜잭션에서 끝냅니다.

### 발행 누락과 중복을 따로 다룬 이유

상품 저장 직후 프로세스가 종료되면 Kafka에 보낼 내용이 메모리에만 남아 있을 수 있습니다. 반대로 Kafka가 이미 받았는데 발행 완료 표시 직전에 종료되면 같은 이벤트를 두 번 보낼 수 있습니다.

```mermaid
sequenceDiagram
    participant S as 셀러 API
    participant DB as MySQL
    participant K as Kafka
    participant B as 배치
    participant A as AI 서버
    participant C as 구매자 API
    S->>DB: 상품 + 검수 요청 + outbox 행을 함께 커밋
    S->>K: 커밋 직후 발행 시도
    opt PENDING 행이 유예 시간을 넘긴 경우
        B->>DB: FOR UPDATE SKIP LOCKED
        B->>K: 같은 eventId로 재발행
    end
    K->>A: 검수 요청
    A->>K: 판정과 근거
    K->>C: 판정 이벤트
    C->>DB: 중복 확인 + 판정 적용을 함께 커밋
```

1. **저장** · [MessagePublisherAdapter](infra/kafka/src/main/kotlin/com/aechak/infra/kafka/publisher/MessagePublisherAdapter.kt)는 `GuaranteedMessage`를 아웃박스로, `BestEffortMessage`를 직접 발행 경로로 보냅니다. [OutboxMessagePublisher](infra/kafka/src/main/kotlin/com/aechak/infra/kafka/publisher/OutboxMessagePublisher.kt)는 활성 트랜잭션 안에서 `outbox_message`에 이벤트를 기록합니다.
2. **빠른 발행** · 커밋 직후 전송하고 브로커의 응답을 받으면 `PUBLISHED`로 바꿉니다. 실패한 행은 `PENDING`으로 남습니다.
3. **복구** · [OutboxSweepSchedule](boot/batch/src/main/kotlin/com/aechak/batch/outbox/OutboxSweepSchedule.kt)은 작업이 끝나고 5초 뒤 다시 실행합니다. [OutboxSweeper](infra/kafka/src/main/kotlin/com/aechak/infra/kafka/outbox/OutboxSweeper.kt)는 기본 10초 유예가 지난 행을 `FOR UPDATE SKIP LOCKED`로 가져옵니다. 잠금은 배치끼리의 경합을 줄입니다. 즉시 발행과 재발행 사이의 중복 가능성은 남습니다.
4. **중복 방지** · [ContentVerdictConsumer](boot/api/src/main/kotlin/com/aechak/api/consumer/inspection/ContentVerdictConsumer.kt)는 소비자 그룹과 `eventId`로 처리 여부를 표시하고 판정을 같은 트랜잭션에서 반영합니다. 적용이 실패하면 처리 표시도 롤백됩니다. 리뷰는 [ReviewRatingProjectionConsumer](boot/api/src/main/kotlin/com/aechak/api/consumer/review/ReviewRatingProjectionConsumer.kt)와 [ReviewRewardConsumer](boot/api/src/main/kotlin/com/aechak/api/consumer/review/ReviewRewardConsumer.kt)가 서로 다른 그룹에서 받아 평점 집계와 리뷰 적립을 각각 처리합니다.

리뷰 요약 요청([ReviewSummaryRequestedMessage](message/src/main/kotlin/com/aechak/message/review/ReviewSummaryRequestedMessage.kt))은 나중에 다시 계산할 수 있어 직접 발행합니다. 이 경로에는 아웃박스의 재발행 보장이 없습니다.

### 발행 실패와 DLQ

| 위치 | 상태 또는 토픽 | 의미 |
|---|---|---|
| 발행 전 | `PENDING` | 일시적 실패로 다음 배치에서 다시 시도할 수 있습니다. |
| 발행 전 | `DEAD` / `HOLD` | 재시도로 해결되지 않는 오류는 `DEAD`, 허용 지연을 넘긴 행은 `HOLD`로 격리해 수동 확인합니다. |
| 발행 후 | `<원본 토픽>.dlt` | Spring Kafka 소비 단계에서 처리하지 못한 메시지입니다. 예를 들어 판정은 `aechak.verdict.events.dlt`에 격리합니다. |

[KafkaErrorHandlerConfig](infra/kafka/src/main/kotlin/com/aechak/infra/kafka/config/KafkaErrorHandlerConfig.kt)는 재시도 가능한 예외에 1초·2초·4초 간격의 재시도를 설정합니다. 그동안 해당 파티션 처리는 대기합니다. [DeadLetterRecorder](boot/api/src/main/kotlin/com/aechak/api/consumer/deadletter/DeadLetterRecorder.kt)는 원본 토픽, 예외, 메시지 길이와 요약값을 기록합니다. 격리된 메시지를 자동으로 업무 처리에 다시 넣는 경로는 없습니다. Python 검수 소비자는 [별도 오프셋 처리 코드](https://github.com/SOMEHOW-VVORKING/aechak_ai/blob/main/app/kafka/runner.py)를 사용합니다.

## 상품 검수

| 셀러가 확인한 위반 표현 | 설명을 고쳐 재검수를 통과한 두 상품 |
|---|---|
| ![연어 오일의 효능 단정과 수정 제안](docs/readme/seller-finding.webp) | ![셀러 수정으로 종료된 검수 항목](docs/readme/closed.webp) |

- **같은 내용** · [InspectionRequestService](application/src/main/kotlin/com/aechak/application/inspection/service/InspectionRequestService.kt)는 상품, 내용 해시, 정책 버전이 같으면 기존 검수 기록을 재사용합니다.
- **늦게 도착한 결과** · [InspectionFacade](application/src/main/kotlin/com/aechak/application/inspection/facade/InspectionFacade.kt)는 요청과 판정의 내용 해시를 확인합니다. [ProductInspectionGateService](application/src/main/kotlin/com/aechak/application/product/product/service/ProductInspectionGateService.kt)는 상품 행을 잠근 뒤 최신 검수인지 다시 확인합니다. 잠금을 기다리는 사이에 셀러가 상품을 고칠 수 있기 때문입니다.
- **노출과 검수 큐** · `FLAG`가 오면 [ProductReviewQueueService](application/src/main/kotlin/com/aechak/application/inspection/service/ProductReviewQueueService.kt)가 대기 건을 만들거나 갱신합니다. 자동 숨김은 `inspection.gate-enabled`로 제어합니다. 모델 확인 근거가 있는 최신 `PASS`는 대기 건을 종료합니다. 운영자가 확정한 반려는 자동 해제하지 않습니다. `FAILED`는 기존 노출과 큐를 유지합니다.

<details>
<summary>셀러 업무와 관리자 판단, 리뷰 작성과 요약 화면</summary>

| 셀러 대시보드 | 관리자 검수 큐 |
|---|---|
| ![단계별 업무](docs/readme/seller-dashboard.webp) | ![이의 제기와 원문 검토](docs/readme/admin-ai-queue.webp) |

| 구매확정 후 리뷰 작성 | 등록한 리뷰 | 전체와 조건별 요약 |
|---|---|---|
| ![공 장난감의 리뷰 입력](docs/readme/writing.webp) | ![작성 완료 목록](docs/readme/reviewed.webp) | ![고양이 사료의 구매자 리뷰 요약](docs/readme/buyer-review-summary.webp) |

</details>

## 그 밖의 기능

| 영역 | 구현 범위 |
|---|---|
| 회원과 스토어 | 카카오 로그인, 약관·휴대폰 인증, 반려동물과 배송지 관리, 입점 서류 제출·심사, 셀러별 배송 정책 |
| 상품과 탐색 | 카테고리, 가격과 할인, 옵션·재고, 이미지 업로드, 검색, 찜, 최근 검색어. 기본 검색은 DB를 사용하며 Elasticsearch 어댑터를 선택할 수 있습니다. |
| 커뮤니티 | 사진·영상 게시물, 팔로우·탐색·인기 피드, 댓글과 답글, 좋아요·저장·리포스트, 해시태그, 차단·뮤트 |
| 고객 지원과 운영 | 상품 문의·비밀 문의, 셀러 답글, 서비스 문의, 공지 대상과 게시 상태, 신고·제재, 운영자 조치 기록 |
| AI 연동 | 검수와 리뷰 요약은 Kafka를 사용합니다. 상품 등록 초안은 셀러가 입력 중에 결과를 받아야 하므로 내부 HTTP로 요청합니다. |

## 기술 스택

| 영역 | 사용 |
|---|---|
| 언어 · 프레임워크 | Kotlin 2.2, Java 21, Spring Boot 4.0, Spring Data JPA, Spring Batch |
| 데이터 | MySQL 8.4, Redis 7, Kafka 3.8 (KRaft), Elasticsearch(상품 검색), S3 |
| 외부 서비스 | 카카오 로그인, PortOne 결제, CoolSMS 문자, Amazon SES 메일 |
| 테스트 | JUnit 5, Testcontainers(MySQL), Embedded Kafka |
| 배포 | Terraform, AWS ECS · RDS · ElastiCache · CloudFront · Route 53, GitHub Actions |

## 로컬에서 띄우기

JDK 21과 Docker를 준비합니다. 기본 Compose는 인프라만 시작합니다. 아래 환경변수를 준비하고 API부터 순서대로 별도 터미널에서 실행합니다.

```bash
docker compose up -d                                # MySQL 8.4 · Redis 7.2 · Kafka 3.8
SPRING_PROFILES_ACTIVE=local ./gradlew :api:bootRun  # 8080. 스키마를 만들므로 먼저 띄운다
SPRING_PROFILES_ACTIVE=local ./gradlew :seller-api:bootRun   # 8081
SPRING_PROFILES_ACTIVE=local ./gradlew :admin:bootRun        # 8082
SPRING_PROFILES_ACTIVE=local ./gradlew :batch:bootRun        # 예약 작업과 아웃박스 복구
```

`local` 프로필(`boot/*/src/main/resources/application-local.yml`)에 DB·Redis·Kafka 주소, CORS, 웹 로그인 주소, 개발용 암호화 키가 들어 있습니다. 아래 값은 직접 넣습니다.

| 무엇 | 환경변수 | 비고 |
|---|---|---|
| 로그인 토큰 서명 키 | `AUTH_JWT_PRIVATE_KEY` `AUTH_JWT_PUBLIC_KEY` | `api`·`seller-api`·`admin`이 같은 키 쌍을 써야 서로의 토큰을 받는다 |
| 파일 저장소 | `AWS_S3_MEDIA_BUCKET` `AWS_S3_DOCS_BUCKET` `AWS_S3_MEDIA_PUBLIC_BASE_URL` | S3 호환 저장소를 쓰려면 `spring.cloud.aws.s3.endpoint`와 path-style 접근을 함께 설정한다 |
| 카카오 로그인 | `KAKAO_CLIENT_ID` `KAKAO_CLIENT_SECRET` | 카카오 콘솔에 로컬 콜백 주소를 등록해야 한다 |
| 결제 | `PORTONE_STORE_ID` `PORTONE_CHANNEL_KEY` `PORTONE_API_SECRET` `PORTONE_WEBHOOK_SECRET` | PortOne 테스트 채널 |
| 문자 인증 | `COOLSMS_API_KEY` `COOLSMS_API_SECRET` `COOLSMS_FROM` | |
| 상품 등록 초안 | `AECHAK_AI_DRAFT_BASE_URL` `AECHAK_AI_DRAFT_SHARED_SECRET` | AI 서버를 띄웠을 때만 |
| 첫 운영자 | `ADMIN_BOOTSTRAP_ENABLED` `ADMIN_BOOTSTRAP_USER_IDS` | 가입을 마친 회원 번호를 넣고 `admin`을 다시 띄운다 |

배치의 환불·자동 승인·자동 구매확정·정산은 기본으로 꺼져 있습니다. 실제 거래에 영향을 주므로 환경마다 `ORDER_*`·`SETTLEMENT_EXECUTION_ENABLED` 스위치로 켭니다.

## 테스트와 CI

```bash
./gradlew test          # 통합 테스트가 MySQL 컨테이너를 띄우므로 Docker가 필요하다
./gradlew ktlintCheck spotlessCheck   # 코틀린·자바 코드 스타일
```

- PR마다 GitHub Actions가 테스트와 코드 스타일 검사를 돌립니다.
- `develop`에 머지되면 바뀐 모듈만 골라 dev 환경에 배포합니다. 문서만 바뀌면 배포하지 않습니다.

## 문서

| 문서 | 내용 |
|---|---|
| [00-overview](docs/00-overview.md) | 모듈 지도와 계층 규칙 |
| [10-domain](docs/10-domain.md) · [20-application](docs/20-application.md) · [30-boot](docs/30-boot.md) · [40-infra](docs/40-infra.md) | 계층별 규칙 |
| [50-build](docs/50-build.md) · [70-testing](docs/70-testing.md) | 빌드 구성, 테스트 전략 |
| [80](docs/80-product-catalog.md) ~ [83](docs/83-seller-dashboard.md) | 상품 목록, 셀러 주문 조회, 셀러 대시보드 설계 |
| [terraform/README](terraform/README.md) | AWS 인프라 구성 |
| [CONTRIBUTING](CONTRIBUTING.md) | 코드 스타일과 커밋 전 검사 |
