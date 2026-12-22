# Shared presence의 cmux projection

`pi-cmux-presence`는 shared presence를 cmux 상태·progress·notification·flash로
**투영**하는 consumer입니다. wire protocol, DTO, consumer activation, retained-state
lifecycle과 terminal batching을 구현하거나 해석하는 권위는 공유 의존성에 있습니다.

![shared presence를 cmux 출력으로 투영하는 이벤트 흐름](diagram/event-flow.svg)

이 이미지는 cmux consumer의 흐름 개요입니다. Mermaid 원본: [`diagram/event-flow.mmd`](diagram/event-flow.mmd)

## 불변 canonical contract

이 패키지가 고정한 의존성 tag의 문서가 shared presence 계약의 유일한 기준입니다.

- [Protocol](https://github.com/spi-ca/pi-presence/blob/v2-20261223-1/docs/protocol.md) — 채널과 strict DTO
- [Lifecycle](https://github.com/spi-ca/pi-presence/blob/v2-20261223-1/docs/lifecycle.md) — producer/consumer activation과 retained state
- [Terminal batches](https://github.com/spi-ca/pi-presence/blob/v2-20261223-1/docs/terminal-batch.md) — live terminal batching

공유 protocol의 parser, registry, receipt, replay, source occupancy와 ordering fence는
이 저장소의 cmux 정책이 아닙니다. 해당 의미를 바꾸는 변경은 이 consumer가 아니라
위 canonical 문서와 `@pi/presence`에서 검토합니다.

## cmux projection과 개인정보 경계

수락된 shared presence는 producer가 보낸 label이나 task 내용을 재사용하지 않고
고정된 local vocabulary와 숫자 집계로 렌더링됩니다. Pi, todo, subagent, input
표시는 각각 cmux presentation의 역할 이름일 뿐 외부 producer를 식별하거나 제어하는
권한이 아닙니다. 사람이 읽는 status·progress·집계 summary는 정체성→상태→필요한 숫자 순서를
따르고, 실행 중 `Running`, 완료 `✓ Completed`, 실패 `✗ Failed`를 사용합니다.
`Blocked`는 수락된 structured reason, `Queued`는 active가 없는 pending count에서만
파생하는 표시 전용 문구이며 wire enum이나 metadata를 바꾸지 않습니다. 세부 표시는
[configuration](configuration.md#local-pi와-interaction-waiting-표시-notification-보존)을 참고하세요.

- assistant response, prompt, raw error, 경로, tool 인수·출력, task text, run ID와
  session ID는 cmux로 복사하지 않습니다.
- input-required projection은 고정 문구 `Pi needs your input`만 사용합니다. 새
  attention만 기존 notification/flash policy를 거치며 retained 표시 갱신은 quiet합니다.
- subagent completion은 이 consumer의 누적 attention 정책으로 한 번의 cmux alert로
  의미 있게 묶을 수 있습니다. cancellation은 status-only이며 notification·flash·log로
  승격하지 않습니다.
- withdrawal로 표시된 retained projection이 사라지면 해당 status를 clear하고 남은
  projection으로 progress와 opt-in meta block을 다시 계산합니다. 이 동작은 새 alert나
  feed를 만들지 않습니다.

## Pi host lifecycle 관찰

`pi-schema`를 포함한 개발 graph는 exact Pi `1.5.1`이며 current compatibility CI는
exact `1.10.0`을 검사합니다. `0.85.1`은 별도 legacy compatibility lane으로 유지합니다. Pi의 `agent_end`는
low-level run의 경계이므로 retry, compaction recovery, queued work 또는
`agent_before_settle` continuation 뒤의 `agent_settled`까지 부모 activity와 usage를
유지합니다. terminal·completion attention·feed `Stop`·final clear는 settlement에서만
한 번 처리하며, hook 지원 여부를 추측하는 `agent_end` fallback은 없습니다.

Pi 1.2의 `before_agent_start`는 user/custom 시작 모두에서 공통 runtime을 활성화합니다.
opt-in feed의 `UserPromptSubmit`은 `messageType: "user"`에만 발행하며 custom 시작에는
발행하지 않습니다. `messageType`이 없는 이전 host 이벤트는 user 시작으로 취급합니다.

Pi `1.1.0`의 `agent_settled.aborted === true`는 마지막 assistant 상태와 무관하게
기존 `cancelled` outcome으로 처리합니다. 필드가 없는 이전 이벤트는 기존 파생 판정을
유지하며, 취소는 여전히 status-only입니다. 부모 취소는 별도 subagent job의 취소
권한이나 shared protocol 변경을 뜻하지 않습니다.

TUI context의 `ui_prompt_start`/`ui_prompt_end`는 `select`·`confirm`·`input`·`editor`와
`custom`의 넓은 UI span을 관찰합니다. nested/overlapping prompt는 host가 하나의 outer
span으로 합치며, custom/overlay도 포함합니다. 이 consumer는 span 동안 기존 고정 waiting
표시를 유지하고 title·kind를 보관·전송하지 않습니다. 이 이벤트만으로 실제 사용자 답변 대기,
component visibility 또는 native `blocked` opt-in 여부를 판별하지 않습니다.

Pi 1.5.1의 `ctx.ui.custom()`은 기본적으로 OSC 7501 `blocked`를 보고하지 않습니다.
답변을 기다리는 UI producer가 별도로 `blocked: { kind, message }`를 opt-in해야 하며,
`kind`는 `question`·`permission`·`auth`입니다. inline 컴포넌트는 현재 보이는 동안만
blocked 후보가 됩니다. overlay도 이 옵션을 지원하며 표시된 시점부터 `done()`까지
`setHidden()`으로 숨거나 다른 overlay에 가려져도 blocked를 유지합니다. 여러 blocking
prompt가 열려 있으면 가장 최근에 표시된 prompt가 `kind`와 `message`를 제공하고,
하나를 닫아도 나머지 prompt의 blocked는 유지됩니다. `/reload`와 세션 전환은 숨은 것을
포함한 모든 extension overlay를 제거·dispose하지만 Pi 자체 overlay는 유지합니다.
이는 [Pi 1.5.1 호스트 계약](https://github.com/earendil-works/pi/blob/v1.5.1/packages/coding-agent/docs/tui.md#use-custom-screens-and-overlays)입니다.
위 observer span은 native `blocked`와 동치가 아니며, 이 consumer는 producer 옵션을
추가·변경하거나 그 권한을 대신 갖지 않습니다.

Pi 자체 OSC 7501 program status는 별도 터미널 기능입니다. 이 consumer는 이를
중복 송신하거나 socket projection을 대체하지 않습니다. tmux/screen 경로에서는 Pi의
자동 보고가 전달되지 않을 수 있으며 강제 활성화를 여기서 수행하지 않습니다.

`parentToolCallId`가 있는 nested `tool_result`의 error는 caller가 처리할 수 있으므로
부모 실패로 누적하지 않습니다. top-level 실패는 최신 low-level run의 fallback에 반영하고, 이후 완료
assistant 응답은 recovery로 처리합니다. tool-only ending은 top-level 실패를 숨기지
않습니다. 이 관찰은 tool 실행·retry authority나 새 개인정보 전송 경로를 추가하지 않습니다.

## authority와 실패 격리

이 extension은 Unix socket으로 cmux를 관찰·표시할 뿐 producer의 실행, cancellation,
result collection, lease, cleanup, focus 또는 target lifecycle을 소유하지 않습니다.
공식 cmux hook이 우선하면 이 consumer의 local lifecycle 및 opt-in fallback 출력도
억제합니다.

공유 event 수락 거부, listener 오류, capability 부재, socket 오류·시간 초과·큐 포화는
observer 출력만 잃게 할 수 있고 Pi 또는 producer 작업을 실패시키지 않습니다. cmux
명령과 socket 안전 조건은 [configuration](configuration.md)을, policy의 정확한 gate는
[configuration](configuration.md#attention-정책과-레거시-flag)을 참고하세요.
