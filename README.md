# 애착 (AECHAK) 백엔드

애착은 보호자가 여러 판매자의 반려동물 용품을 비교해 사고, SNS에서 반려동물의 일상을 사진과 영상으로 나누는 오픈마켓입니다.
이 저장소는 구매자·판매자·운영자 API와 예약 작업(배치)을 담은 Kotlin·Spring Boot 백엔드입니다.

**AI·SW마에스트로 17기** · 2026년 4월~11월 · 3인 팀

| 저장소 | 내용 |
|---|---|
| **aechak_be** (여기) | API 3개와 배치, 데이터 접근, Terraform 배포 구성 |
| [aechak_fe](https://github.com/SOMEHOW-VVORKING/aechak_fe) | 구매자 앱 · 셀러센터 · 어드민 웹 |
| [aechak_ai](https://github.com/SOMEHOW-VVORKING/aechak_ai) | 상품 검수, 리뷰 요약, 상품 등록 초안 (Python · FastAPI) |

## 화면

| 구매자: 상품별 AI 리뷰 요약 | 셀러센터: 처리할 일 모아 보기 | 어드민: AI 검수 결과와 판매자 이의 제기 |
|---|---|---|
| ![전체 리뷰와 비슷한 체중의 고양이 보호자 리뷰를 따로 요약한 화면](docs/readme/buyer-review-summary.webp) | ![신규 주문, 발송 지연, 취소·반품·교환 요청, 미응답 문의 건수](docs/readme/seller-dashboard.webp) | ![검수에 걸린 문장, 수정 제안, 판매자의 이의 제기 사유](docs/readme/admin-ai-queue.webp) |

가상 데이터로 로컬에서 찍은 화면입니다. 더 많은 화면은 [프런트엔드 저장소](https://github.com/SOMEHOW-VVORKING/aechak_fe#화면)에 있습니다. 화면 속 사진의 출처는 [사진 출처](docs/readme/image-credits.md)에 적었습니다.

## 서비스 구성

![웹 3개, 백엔드 실행 모듈 4개, MySQL·Redis·S3·Kafka, AI 서버, 외부 서비스의 연결](docs/readme/architecture.png)

- 웹 3개는 각자 맞는 API를 부릅니다. 로그인은 셀러센터·어드민도 구매자 API(`api`)로 하고, 셀러센터는 카테고리와 파일 업로드 주소도 `api`에서 받습니다.
- 네 실행 모듈은 코드 저장소 하나에서 나온 별도 프로그램이고, 같은 DB를 씁니다. DB 스키마(Flyway)는 `api`가 관리합니다.
- AI 서버는 DB에 접속하지 않습니다. 상품 검수와 리뷰 요약은 Kafka 메시지로 주고받고, 상품 등록 초안만 `seller-api`가 HTTP로 바로 부릅니다.
- 그림의 "정산 지급"은 지급 예정 건을 묶는 단계까지입니다. 실제 송금과 지급 완료 처리는 연결하지 않았습니다.

## 모듈

| 경로 | Gradle 모듈 | 하는 일 |
|---|---|---|
| `boot/api` | `:api` | 구매자 API (8080). 로그인, 상품, 장바구니, 주문·결제, 리뷰, SNS. 스키마 관리 |
| `boot/seller` | `:seller-api` | 셀러센터 API (8081). 입점 신청, 상품 등록, 주문·클레임 처리, 정산 조회 |
| `boot/admin` | `:admin` | 어드민 API (8082). 입점 심사, 회원·셀러 제재, 주문 모니터링, AI 검수 확인 |
| `boot/batch` | `:batch` | 예약 작업. 결제 대기 만료, 배송 상태 갱신, 자동 구매확정, 클레임 환불·자동 승인, 정산, 결제 대사 |
| `domain` · `application` | | 도메인 모델과 유스케이스. 실행 모듈이 함께 쓴다 |
| `infra/*` | `:jpa-persistence` 외 | DB, 검색, 결제(PortOne), 소셜 로그인, S3, 메일, AI 서버 호출 어댑터 |
| `common` · `web-common` · `web-security` · `pii` · `message` | | 공통 규약, 응답 형식, 인증, 개인정보 암호화, Kafka 메시지 형식 |

주문은 `결제 대기 → 결제 완료 → 상품 준비 → 발송 대기 → 배송 중 → 배송 완료 → 구매 확정` 순서로 움직입니다. 취소·반품·교환은 주문과 별도의 클레임으로 다룹니다.

## 기술 스택

| 영역 | 사용 |
|---|---|
| 언어 · 프레임워크 | Kotlin 2.2, Java 21, Spring Boot 4.0, Spring Data JPA, Spring Batch |
| 데이터 | MySQL 8.4, Redis 7, Kafka 3.8 (KRaft), Elasticsearch(상품 검색), S3 |
| 외부 서비스 | 카카오 로그인, PortOne 결제, CoolSMS 문자, Amazon SES 메일 |
| 테스트 | JUnit 5, Testcontainers(MySQL), Embedded Kafka |
| 배포 | Terraform, AWS ECS · RDS · ElastiCache · CloudFront · Route 53, GitHub Actions |

## 로컬에서 띄우기

준비물: Java 17 이상(빌드에 쓰는 JDK 21은 Gradle이 받는다), Docker.

```bash
docker compose up -d                                # MySQL 8.4 · Redis 7.2 · Kafka 3.8
SPRING_PROFILES_ACTIVE=local ./gradlew :api:bootRun  # 8080. 스키마를 만들므로 먼저 띄운다
SPRING_PROFILES_ACTIVE=local ./gradlew :seller-api:bootRun   # 8081
SPRING_PROFILES_ACTIVE=local ./gradlew :admin:bootRun        # 8082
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

배치의 환불·자동 승인·자동 구매확정·정산은 기본으로 꺼져 있습니다. 실제 돈과 되돌릴 수 없는 상태 변화가 걸려 있어서, 환경마다 `ORDER_*`·`SETTLEMENT_EXECUTION_ENABLED` 스위치로 켭니다.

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
