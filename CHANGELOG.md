# 변경 이력

## 미출시

## [2026.1226.1]

- 호환성 CI에서 여덟 Pi 패키지의 exact `1.12.0` 그래프를 검사합니다. Pi `1.5.1` 잠금 기준과 런타임 동작은 유지합니다.

## [2026.1223.2]

- 호환성 CI에서 여덟 Pi 패키지의 exact `1.11.0` 그래프를 검사합니다. Pi `1.5.1` 잠금 기준과 런타임 동작은 유지합니다.

## [2026.1223.1]

- Herdr Core와 기존 소비자를 구분하도록 `@pi/presence`를 `v2-20261223-1`로 맞춥니다. 같은 Pi에서 사용하는 Presence 확장을 함께 업데이트하고 Pi를 완전히 재시작하세요.

## [2026.1212.1]

- 호환성 CI에서 여덟 Pi 패키지의 exact `1.10.0` 그래프를 검사합니다. Pi `1.5.1` 잠금 기준과 런타임 동작은 유지합니다.

## [2026.1205.1]

- 호환성 CI에서 여덟 Pi 패키지의 exact `1.8.0` 그래프를 검사합니다. Pi `1.5.1` 잠금 기준과 런타임 동작은 유지합니다.

## [2026.1129.1]

- 호환성 CI에서 여덟 Pi 패키지의 exact `1.7.0` 그래프를 검사합니다. Pi `1.5.1` 잠금 기준과 런타임 동작은 유지합니다.

## [2026.1121.1]

- 패키지 버전 `2026.1121.1`에 대응하는 릴리스 태그는 `v20261121-1`입니다.
- 개발 의존성·lockfile은 exact Pi `1.5.1`로 맞추고, current compatibility CI에서는 전체 여덟 Pi runtime package를 exact `1.6.0`으로 검사합니다. optional peer·`@pi/presence` Git pin·legacy CI lane은 유지합니다.
- Pi `1.5.1`의 native `blocked` overlay 동작과 TUI 입력 대기 span 관찰의 차이를 문서에 반영했습니다. socket-only 동작과 공유 protocol은 바뀌지 않습니다.

## [2026.1104.2]

- package version을 날짜 기반 SemVer(dateSemVer) `YYYY.MMDD.N` 형식의 `2026.1104.2`로 정규화했습니다. `MMDD`는 선행 0 없는 정수이며, `N`은 해당 날짜의 릴리스 순번입니다. 계획된 GitHub tag는 `v20261104-2`이고, Pi native extension-update reader는 위 SemVer heading을 읽습니다.
- 기존 `0.1.1`과 날짜 tag 이력은 유지합니다. 이번 변경은 버전 메타데이터와 변경 이력만 정규화하며, Pi host dependency graph·runtime·protocol·`@pi/presence` Git pin은 변경하지 않습니다.

## [0.1.1]

- Pi 개발 의존성·lockfile·baseline/current CI graph를 `pi-schema`를 포함한 exact `1.5.0`으로 갱신했습니다. legacy CI lane, optional peer, `@pi/presence` Git pin과 observer-only socket 동작은 유지합니다.
- package version을 `0.1.1`로 올리고 Pi의 native extension-update reader가 인식하는 semver heading을 추가했습니다. 기존 날짜 기반 이력은 유지합니다.
- TUI UI-prompt span은 custom/overlay도 포함하는 넓은 관찰이며 Pi 1.5의 visible inline native `blocked` opt-in과 동치가 아님을 주석과 문서에 명시했습니다. 자체 OSC 전송이나 producer 옵션 변경은 추가하지 않습니다.

## v20261016-1

- Pi 개발 의존성·lockfile·baseline/current CI graph를 exact `1.3.0`으로 갱신했습니다. `@pi/presence` Git pin, shared protocol과 socket-only runtime 동작은 유지합니다.

## v20261013-1

- Pi 개발 의존성·lockfile·현재 CI graph를 exact `1.2.0`으로 갱신하고 현재 graph의 `chord`를 제거했습니다. 구버전 회귀 lane은 유지합니다.
- `before_agent_start`의 custom-message 실행을 `UserPromptSubmit`으로 기록하지 않도록 구분했습니다. 공통 활성화와 구형 host의 사용자 입력 처리는 유지합니다.
- Shared `@pi/presence`를 immutable `v2-20261013-1`로 동기화합니다. socket-only 전송과 V2 protocol·runtime API·ABI는 유지합니다.

## v20261009-1

- Shared `@pi/presence`를 immutable `v2-20261009-1`로 동기화했습니다. peeled commit·V2 protocol·ABI는 기존 `v2-20261004-1`과 같습니다.
- Pi 개발 의존성·lockfile·현재 CI graph를 exact `1.1.0`으로 갱신했습니다.
- `agent_settled.aborted`를 기존 취소 outcome에 반영해 마지막 assistant가 완료됐더라도 취소를 성공·attention으로 승격하지 않습니다. OSC 7501은 Pi 자체 기능으로 유지합니다.

## v20261004-1

- Shared `@pi/presence`를 immutable `v2-20261004-1`로 동기화했습니다. 기존 release와 peeled commit·V2 protocol·ABI는 같습니다.

- 개발 의존성·lockfile·current CI graph를 exact Pi `1.0.2`로 동기화했습니다. socket-only presence와 최종 settlement 계약은 유지합니다.

## v20261001-1

### Pi 0.99.2 호환성

- installed Pi host와 개발 의존성·lockfile·current CI graph를 exact `0.99.2`로 정렬했습니다. 현재 runtime의 `chord`, `pi-codemode`, `pi-mcp`를 포함하고 더 이상 runtime dependency가 아닌 `pi-client`/`pi-protocol`은 current graph에서 제외합니다. `0.85.1`은 별도 legacy CI lane으로 유지하며 runtime shim을 추가하지 않습니다.
- `agent_end` fallback을 제거해 retry·compaction·queued work·`agent_before_settle` continuation 동안 완료를 잘못 발행하지 않습니다. 최종 terminal·attention·feed `Stop`·sidebar clear는 `agent_settled`에서만 처리합니다.
- `parentToolCallId`가 있는 nested tool error는 부모 실패로 누적하지 않습니다. top-level 실패는 최신 low-level run의 tool-only ending에서 유지하고, 이후 완료 assistant 응답과 continuation은 이전 error flag에서 recovery할 수 있습니다.
- idle low-level ending, continuation의 exactly-once terminal/notification/feed와 usage 누적, multi-depth nested 실패를 처리한 성공 부모 및 실패 부모의 회귀를 추가했습니다. socket-only, fixed/private presentation과 producer authority 경계를 유지하며 Herdr 기능은 추가하지 않습니다.

## v20260907-3 — 2026-09-07

### 신뢰성

- assistant tool error 뒤의 더 늦은 완료 응답을 terminal `completed`로 판정해, 복구된 turn이 `error`로 남지 않게 했습니다.
- `BoundedSocketQueue`는 포화 시 primary 출력을 대기 feed보다 앞에 넣고 가장 최근의 displaceable feed만 교체하며, 남은 feed의 FIFO 순서를 유지합니다.
- consumer-side `pi-presence:withdraw:v2`을 추가해 수락된 외부 source의 retained status를 철회하고, 공유 generation/sequence tombstone fence를 유지한 채 progress와 opt-in meta block을 다시 계산합니다. exact `subagent` remove는 pending terminal 집계를 무효화하고 보류된 local parent attention을 고정 fallback으로 복원합니다.
- `settled` notification policy를 추가했습니다. 기본값은 계속 `background`이며, settled는 local success/error와 external error를 허용하고 generic external info/success는 억제합니다. 성공 부모 settlement와 exact `subagent` 성공 집계의 병합은 finalized local completion으로 허용합니다.
- local Pi sidebar/notification을 canonical fixed wording으로 통일하고, terminal sidebar clear와 cmux notification retention의 소유권을 분리했습니다.
- 고정 `interaction` source의 strict V2 `waiting` state와 구조화된 `input_required` attention을 consumer-only `Pi needs your input` 표시로 처리합니다. `occurrence: "new"`만 기존 attention gate를 따르고 retained replay는 status-only입니다. producer payload를 복사하거나 새 protocol, consumer activation behavior, producer lifecycle authority를 추가하지 않습니다.
- 실제 post-connect fingerprint가 미해결인 동안 request write 전의 unsolicited data/end/close/error를 hard reject하고 queue를 fail-close합니다. runtime 공유 fingerprint lease gate는 stale lease가 실제 settle할 때까지 session replacement를 포함한 모든 runtime transport의 새 fingerprint를 거부하며 late release를 fence하지만, transport는 항상 module-intrinsic `safeSocketFingerprint`를 직접 실행합니다. standalone transport도 자체 gate를 사용합니다. 연결 전 connect error/timeout과 두 fingerprint 완료 뒤의 일반 응답 timeout은 계속 다음 요청을 막지 않습니다. startup resolver도 늦은 epoch 결과를 재사용하지 않고 settle 전에는 새 검증을 시작하지 않습니다.
- 공식 cmux hook probe를 소켓 해석 전에 `PI_CMUX_PRESENCE_TIMEOUT_MS` 및 session epoch abort로 제한했습니다. timeout·abort·오류와 non-regular 또는 64 KiB 초과 hook source는 official-hook authority를 fail-close하며, 미해결 underlying probe는 하나만 유지하고 늦은 결과가 새 session의 native lifecycle/opt-in integration을 되살리지 못하게 fence합니다.
- 정상 `session_shutdown`이 기존의 bounded runtime cleanup을 반환·await하도록 변경해 process 종료 전에 owned status clear를 시도합니다. observer 오류는 계속 Pi 작업에 전파하지 않으며 session start는 detached로 유지합니다. crash·`SIGKILL`은 보호하지 않고 persisted cross-process stale-status reconciliation도 아직 구현하지 않았습니다.
- todo의 untrusted `params`·`error`는 합산 1,024 visited values, object/array identity 추적으로 검증해 cycle·반복 alias를 fail-closed로 거부합니다. 성공한 non-todo tool result는 local ordinal·todo provenance 조회를 생략하되 failed-tool 상태 처리는 유지합니다.
- client별 status·progress·meta lane은 동일한 encoded V1 write와 성공한 clear acknowledgement를 공유합니다. 실패한 write는 재시도 가능하고 stale failure는 뒤의 lane 값을 지우지 않으므로 정상 teardown이 확인된 clear I/O를 중복하지 않습니다.

### 테스트

- locked baseline과 current Pi compatibility matrix, package tarball registration smoke를 GitHub Actions CI에 추가했습니다.
- 포화된 queue에서 primary 출력이 가장 최근 feed를 교체하고, 앞선 feed들이 FIFO로 dispatch되는 회귀를 검증합니다.
- shared V2 runtime의 strict DTO/receipt, fixed source strings, structured attention, terminal channel, withdrawal tombstone, exact status clear, progress/meta 재계산, `subagent` pending invalidation과 local fallback 복원을 검증합니다.
- `settled` config trim/case, policy matrix·kill switch, canonical local formatter의 static/no-payload byte bound, idle settlement의 exactly-once local notification과 final sidebar clear를 검증합니다.
- 실제 post-connect validation 중 unsolicited data/close의 hard gate, stale fingerprint lease의 late-release fence, runtime session churn/transport replacement의 공유 validation 상한, 연결 error/timeout·post-write timeout 뒤 queue 복구, 응답 없이 종료되는 소켓과 지연된 다수 status 정리 경로를 검증합니다.
- 검토한 exact child profile, local·`pi-subagent` cancellation의 무attention, active-parent 고정 window·10초 fence, official-hook marker/부재/override, non-regular·64 KiB 초과 source, timeout·반복 epoch·late-result fence, capability 독립성, privacy canary, replacement/shutdown fence 및 notification failure 격리를 fake Unix socket acceptance로 검증합니다.
- 실제 단기 Bun child process가 fake Unix socket에서 shutdown `clear_status`를 받은 뒤에만 정상 종료하는 통합 회귀를 추가했습니다.

### 문서

- transport-state 다이어그램에 포화 queue의 primary 우선 삽입, 최신 feed 교체와 남은 feed FIFO 경로를 반영했습니다.
- shared runtime dependency의 V2 fixed source strings, structured attention, live terminal channel, exact `consumer.activate` ready/replay order, withdrawal tombstone과 event-flow를 문서화합니다.
- settled policy matrix와 merged finalized-local 예외, precedence, focus polling 부재와 cmux의 focused-banner/notification retention 소유권, canonical local wording·privacy boundary를 문서화합니다.
- capability negotiation, 공식 hook 우선순위, usage delta 및 다이어그램·릴리스 이력을 문서화합니다.
- `PI_CMUX_PROFILE=subagent-child-v1`의 exact channel suppression, producer lifecycle 경계, 고정 450ms/100ms terminal window, 공식 hook probe의 64 KiB bounded read·fail-closed authority와 제한된 consumer-side static/fake-socket acceptance 범위를 문서화합니다.
- `interaction`의 strict structured-attention profile, 고정 private 문구, new-occurrence gate와 retained status-only replay, 모든 Pi input wait를 주장하지 않는 authority 경계를 문서화합니다.
- 정상 shutdown의 awaited bounded cleanup, crash/`SIGKILL` 잔여 한계, persisted cross-process reconciliation 부재와 구현되지 않은 lease/TTL·owner recovery 설계 선택지를 문서화합니다.

## v0.1.0 — 2026-07-25

- 초기 릴리스.
