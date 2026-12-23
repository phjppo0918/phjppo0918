## 🌱 Open Source Contributions · 오픈소스 기여

[![Ktor](https://img.shields.io/badge/Ktor-7F52FF?style=flat-square&logo=ktor&logoColor=white)](https://github.com/ktorio/ktor)
[![Apache Camel](https://img.shields.io/badge/Apache%20Camel-E97826?style=flat-square&logo=apache&logoColor=white)](https://github.com/apache/camel)
[![Hibernate Reactive](https://img.shields.io/badge/Hibernate%20Reactive-59666C?style=flat-square&logo=hibernate&logoColor=white)](https://github.com/hibernate/hibernate-reactive)
[![Apache ActiveMQ Artemis](https://img.shields.io/badge/ActiveMQ%20Artemis-D22128?style=flat-square&logo=apache&logoColor=white)](https://github.com/apache/artemis)
[![Apache Amoro](https://img.shields.io/badge/Apache%20Amoro-2F5D9E?style=flat-square&logo=apache&logoColor=white)](https://github.com/apache/amoro)

**21 merged pull requests across 5 projects** (Ktor 6 · Apache Camel 11 · Hibernate Reactive 2 · ActiveMQ Artemis 1 · Apache Amoro 1)  
**5개 프로젝트에서 PR 21개 머지**

### ✨ Highlights · 주요 기여

**Ktor: explicit `HEAD` routes ignored under `AutoHeadResponse`** ([#6057](https://github.com/ktorio/ktor/pull/6057), KTOR-398)  
**Ktor: `AutoHeadResponse` 사용 시 직접 정의한 `HEAD` 라우트가 무시되던 문제**
- Fixed a bug open since 2020: with `AutoHeadResponse` installed, every `HEAD` request was rewritten to `GET`, so a route declared with `head(...)` never ran.
- The plugin now checks whether the request resolves to an explicit `HEAD` route in a dedicated pipeline phase that runs right before routing, so it sees the same call state as routing regardless of plugin installation order.
- No changes to `ktor-server-core`, and no extra cost for applications without `HEAD` routes. Covered plugin interactions such as `XHttpMethodOverride` and `IgnoreTrailingSlash`.

- 2020년부터 열려 있던 버그 수정: `AutoHeadResponse`를 설치하면 모든 `HEAD` 요청이 `GET`으로 바뀌어, `head(...)`로 정의한 라우트가 실행되지 않았음.
- 라우팅 직전에 실행되는 전용 파이프라인 단계에서 요청이 명시적 `HEAD` 라우트로 해석되는지 확인하도록 변경. 플러그인 설치 순서와 관계없이 라우팅과 같은 호출 상태를 기준으로 판단.
- `ktor-server-core` 변경 없이 해결했고, `HEAD` 라우트가 없는 앱에는 추가 비용 없음. `XHttpMethodOverride`, `IgnoreTrailingSlash` 등 다른 플러그인과의 상호작용까지 검증.

**Apache Camel: end-to-end security tests for camel-kafka** ([#32147](https://github.com/apache/camel/pull/32147), CAMEL-17914 · [#32166](https://github.com/apache/camel/pull/32166), CAMEL-28583)  
**Apache Camel: camel-kafka 보안 프로토콜 통합 테스트**
- Added integration tests for the `SSL` and `SASL_SSL` protocols (a `help-wanted` ticket open since 2022). Key and trust stores are generated at runtime with `keytool`, and the broker certificate has SANs, so the tests keep default hostname verification and include mutual TLS and negative cases.
- Found that the `SASL_PLAINTEXT` integration tests had been silently skipped: their two enabling conditions could never both hold, and the broker did not start because the listener override dropped the KRaft `CONTROLLER` listener. Fixed the root cause and made the tests run on CI again.

- 2022년부터 `help-wanted`로 남아 있던 티켓으로, `SSL`·`SASL_SSL` 프로토콜 통합 테스트 추가. 키/트러스트 스토어를 실행 시점에 `keytool`로 생성하고 브로커 인증서에 SAN을 넣어, 호스트명 검증을 끄지 않고 mTLS와 실패 케이스까지 검증.
- `SASL_PLAINTEXT` 통합 테스트가 아무도 모르게 항상 건너뛰어지던 문제 발견: 실행 조건 두 개가 동시에 성립할 수 없었고, 리스너 설정을 덮어쓰면서 KRaft `CONTROLLER` 리스너가 빠져 브로커가 뜨지 않았음. 근본 원인을 고쳐 CI에서 다시 실행되도록 함.

**Hibernate Reactive: `StatementObserver` support** ([#4708](https://github.com/hibernate/hibernate-reactive/pull/4708) + [#4728](https://github.com/hibernate/hibernate-reactive/pull/4728), #4683)  
**Hibernate Reactive: `StatementObserver` 지원**
- Reactive sessions now call the `StatementObserver` configured with `hibernate.statement_observer` or passed as a session option, as Hibernate ORM does, through a new connection wrapper.
- Implementation, tests and documentation were carried over unchanged into #4728, where the maintainer added further tests.

- Hibernate ORM처럼, `hibernate.statement_observer` 설정이나 세션 옵션으로 지정한 `StatementObserver`를 reactive 세션에서도 호출하도록 새 커넥션 래퍼 추가.
- 구현·테스트·문서 커밋이 수정 없이 #4728에 그대로 포함됐고, 메인테이너가 테스트를 보강함.

**Ktor: combined retry conditions in `HttpRequestRetry`** ([#6118](https://github.com/ktorio/ktor/pull/6118), KTOR-5792)  
**Ktor: `HttpRequestRetry` 재시도 조건 결합**
- Calling `retryIf` more than once used to replace the earlier condition. Conditions are now combined with OR, while keeping the default behavior when no custom condition is set.

- `retryIf`를 여러 번 호출하면 앞의 조건이 덮어써지던 문제를 OR로 결합하도록 수정. 사용자 조건이 없을 때의 기본 동작은 유지.

### 📋 Merged Pull Requests · 머지된 PR

#### [Ktor](https://github.com/ktorio/ktor)
| PR | Description | 설명 |
|---|---|---|
| [#6057](https://github.com/ktorio/ktor/pull/6057) | KTOR-398: Prefer explicit `HEAD` routes when `AutoHeadResponse` is installed | `AutoHeadResponse` 설치 시 명시적 `HEAD` 라우트 우선 처리 |
| [#6115](https://github.com/ktorio/ktor/pull/6115) | KTOR-10258: Don't throw from `CountedByteWriteChannel.totalBytesWritten` after cancellation | 취소 후 `totalBytesWritten`에서 예외가 나지 않도록 수정 |
| [#6116](https://github.com/ktorio/ktor/pull/6116) | KTOR-5571: Deprecate `Input.asStream()` (sign-extended bytes) in favor of kotlinx-io `asInputStream()` | 음수 바이트를 잘못 읽던 `Input.asStream()`을 deprecate하고 kotlinx-io `asInputStream()`으로 대체 |
| [#6117](https://github.com/ktorio/ktor/pull/6117) | KTOR-10236: Don't close a descriptor twice when the native selector fails | Native 셀렉터 실패 시 파일 디스크립터를 두 번 닫지 않도록 수정 |
| [#6118](https://github.com/ktorio/ktor/pull/6118) | KTOR-5792: Combine retry conditions in `HttpRequestRetry` instead of replacing them | `HttpRequestRetry` 재시도 조건을 덮어쓰지 않고 결합 |
| [#6124](https://github.com/ktorio/ktor/pull/6124) | KTOR-10301: Fix `GMTDate.dayOfYear` on Native and JS/wasmJs | Native, JS/wasmJs의 `GMTDate.dayOfYear` 값 수정 |

#### [Apache Camel](https://github.com/apache/camel)
| PR | Description | 설명 |
|---|---|---|
| [#32146](https://github.com/apache/camel/pull/32146) | CAMEL-28369: camel-telegram, add the `telegram:application-json` DataType transformer | Telegram 객체를 JSON으로 바꾸는 DataType 변환기 추가 |
| [#32147](https://github.com/apache/camel/pull/32147) | CAMEL-17914: camel-kafka, add integration tests for the `SSL` and `SASL_SSL` protocols | camel-kafka `SSL`·`SASL_SSL` 통합 테스트 추가 |
| [#32166](https://github.com/apache/camel/pull/32166) | CAMEL-28583: camel-kafka, run the `SASL_PLAINTEXT` integration tests again and fix their broker | 항상 건너뛰어지던 `SASL_PLAINTEXT` 통합 테스트 복구 및 테스트 브로커 수정 |
| [#32263](https://github.com/apache/camel/pull/32263) + [#32286](https://github.com/apache/camel/pull/32286) | CAMEL-28753: camel-sql, JDBC idempotent repositories use the `dataSource` property | JDBC 멱등 저장소가 `dataSource` 설정만으로 동작하도록 수정 |
| [#32264](https://github.com/apache/camel/pull/32264) + [#32287](https://github.com/apache/camel/pull/32287) | CAMEL-28769: camel-kafka, records of plain `Iterable` elements use the partition, key and timestamp of the message | `Iterable` 본문의 일반 원소 레코드에도 메시지의 파티션·키·타임스탬프 적용 |
| [#32265](https://github.com/apache/camel/pull/32265) + [#32288](https://github.com/apache/camel/pull/32288) | CAMEL-28727: camel-support, `toD` with a repeated query parameter no longer sends `p1=[foo, bar]` | `toD`에서 반복된 쿼리 파라미터가 `p1=[foo, bar]`로 전송되던 문제 수정 |
| [#32266](https://github.com/apache/camel/pull/32266) + [#32289](https://github.com/apache/camel/pull/32289) | CAMEL-28768: camel-core, `${originalBody}` resets the original `StreamCache` before returning it | `${originalBody}`가 이미 읽힌 스트림 대신 처음부터 다시 읽을 수 있게 수정 |

#### [Hibernate Reactive](https://github.com/hibernate/hibernate-reactive)
| PR | Description | 설명 |
|---|---|---|
| [#4707](https://github.com/hibernate/hibernate-reactive/pull/4707) | Pass the parameters in `ProxyConnection#select(String, Object[])` | `ProxyConnection#select`가 파라미터를 전달하지 않던 문제 수정 |
| [#4708](https://github.com/hibernate/hibernate-reactive/pull/4708) + [#4728](https://github.com/hibernate/hibernate-reactive/pull/4728) | Support the `StatementObserver` API | `StatementObserver` API 지원 |

#### [Apache ActiveMQ Artemis](https://github.com/apache/artemis)
| PR | Description | 설명 |
|---|---|---|
| [#7052](https://github.com/apache/artemis/pull/7052) | ARTEMIS-6433: Fix the MQTT 5 `PUBLISH` remaining length calculation | MQTT 5 `PUBLISH` 패킷의 길이(remaining length) 계산 오류 수정 |

#### [Apache Amoro](https://github.com/apache/amoro)
| PR | Description | 설명 |
|---|---|---|
| [#4614](https://github.com/apache/amoro/pull/4614) | AMORO-4413: Accept bracketed IPv6 endpoints (`[::1]:9092`) in connection validation | 연결 검증에서 대괄호 IPv6 엔드포인트(`[::1]:9092`)를 포트 오류 없이 처리 |
