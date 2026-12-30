# Android 로그 분석기 설계

logcat 로그에서 시나리오별 성능과 이벤트 정보를 추출해 JSON, 엑셀, 대시보드 등으로 내보내는 Python 도구의 설계 문서입니다.

> **상태:** 구현 전 설계입니다. 문서의 로그 문구, 태그, ID 이름은 모두 가상의 예시이며 실제 카메라 로그로 검증하지 않았습니다. 구현 전에 확인할 항목은 [8장](#8-실제-로그에서-확인할-것)에 있습니다.

## 1. 요구사항

| # | 요구사항 | 표현 방법 |
|---|---|---|
| R1 | 시작과 끝 로그 사이의 구간을 하나의 시나리오로 수집한다 | 시나리오 클래스의 `start_patterns`, `end_patterns` |
| R2 | 구간 없이 로그 한 줄만으로도 하나의 정보가 된다 | `StandaloneEvent`를 상속한 클래스 ([4.6](#개별-이벤트-정의하기)) |
| R3 | 로그 간 시간 차이나 로그 안의 값으로 성능과 부가정보를 구한다 | `CollectedScenario`의 계산 메서드, `Pattern`의 named group |
| R4 | start/end가 같아도 중간 로그에 따라 다른 시나리오가 된다 | `MidEvent` 필드 + `when` |
| R5 | 무관한 로그가 섞여 들어와도 해당 시나리오의 로그만 골라낸다 | 정규식 → `key` (logcat 태그는 선택, 기본은 사용 안 함) |
| R6 | 진행 중에 start가 다시 들어와도 틀린 값을 내지 않는다 | `key`로 분리. 불가능하면 `ends_in_order`에 따라 `ambiguous`로 처리하거나 순서대로 짝지음 |
| R7 | start가 같은 시나리오들이 각자 수집하고 별도의 결과를 낸다 | 시나리오별로 독립된 구간 |
| R8 | 시나리오와 metric을 분리한다 | 수집 정의와 별도인 metric 정의 + `measure(metric 정의)` |
| R9 | 촬영 → 후처리 → 저장처럼 비동기로 이어지는 단계를 연결한다. ID가 다르거나 없는 경우도 표현할 수 있다 | `ScenarioLink` + `LinkRule(match=조건 함수들)` |
| R10 | 중간 로그들을 하나의 데이터로 묶고 다른 곳에서 재사용한다 | 로그 묶음 클래스 + `MidGroup` 필드 |
| R11 | 출력 형태가 여러 가지일 수 있다 | 수집 결과와 metric 값만 입력받는 출력 함수 |
| R12 | 시나리오 확장과 유지보수가 쉬워야 한다 | 정의와 엔진 분리, 새 시나리오는 정의만 추가 |
| R13 | 로그가 들어오는 동안 수집과 metric 계산을 함께 한다 | `watch` ([4.8](#48-실시간-처리)) |
| R14 | 시작이나 끝을 알리는 로그가 여러 종류일 수 있다 | `start_patterns`, `end_patterns`에 여러 개를 적음. 하나라도 일치하면 됨 |
| R15 | 로그 여러 개가 차례로 찍혀야 시작이나 끝으로 판정할 수 있다 | `PatternSequence` |
| R16 | start가 같고 end 중 하나만 찍히는 시나리오에서, 일어나지 않은 쪽은 결과에 없어야 한다 | `when` + 기준 시나리오 ([4.6](#start가-같고-end가-다른-시나리오)) |
| R17 | 샷투샷처럼 이웃한 두 결과의 간격을 구한다 | `link_neighbors` ([4.6](#이웃한-결과-비교하기-샷투샷)) |

## 2. 전체 구조

```mermaid
flowchart LR
    saved[저장된 로그 파일] --> parse["logcat.py<br/>parse"]
    device[기기의 logcat] --> adb["adb.py<br/>open_logcat"] --> parse
    parse --> watch["live.py<br/>watch"]
    watch -->|CollectedScenario, StandaloneEvent, CollectedScenarioLink| measure
    collection["scenarios/*.py<br/>시나리오 클래스, 개별 이벤트 클래스, 로그 묶음 클래스, ScenarioLink 정의"] -.-> watch
    metrics["metrics/*.py<br/>metric 정의"] -.-> measure
    measure -->|수집 결과 + metric 값| outputs["outputs.py"]
    outputs --> result[JSONL / 엑셀 / 대시보드]
```

저장된 로그와 실시간 로그는 로그 줄을 가져오는 곳만 다르고, `parse`부터는 같은 코드로 처리합니다. 저장된 로그에도 끝나지 않은 촬영이 있을 수 있어 따로 다룰 이유가 없습니다. `cli.py`가 전체 단계를 잇습니다.

| 요소 | 책임 |
|---|---|
| `Pattern` | 로그 한 줄에서 값 추출 |
| `PatternSequence` | 차례로 찍혀야 하는 `Pattern`들과 제한 시간 |
| `Event` | `Pattern`에 일치한 로그 한 줄의 시각과 추출한 값. `PatternSequence`가 완성되면 여러 줄을 하나로 합친 것 |
| 로그 묶음 클래스 | `CollectedEventGroup`을 상속해 여러 줄을 의미 있는 데이터 하나로 조립하는 방법을 정의 |
| `CollectedEventGroup` | 모든 로그 묶음 클래스의 부모. 객체는 묶인 event들과 그것으로 조립한 데이터를 담음 |
| 시나리오 클래스 | `CollectedScenario`를 상속해 한 단계에서 무엇을 수집할지 정의 |
| `MidEvent`, `MidGroup` | 클래스의 필드. 중간 로그나 로그 묶음 클래스에 이름을 붙임 |
| `StandaloneEvent` | 모든 개별 이벤트 클래스의 부모. 온도나 에러처럼 구간이 없는 한 시점의 정보이며, 일치할 때마다 객체가 하나 만들어짐 |
| `ScenarioLink` | 비동기로 동작하는 여러 시나리오와 개별 이벤트를 `LinkRule` 조건으로 연결 |
| `CollectedScenario` | 모든 시나리오 클래스의 부모. 시나리오가 한 번 실행될 때마다 객체가 하나 만들어져 수집된 결과를 담음 |
| `CollectedScenarioLink` | 연결된 `CollectedScenario`와 `StandaloneEvent`들을 묶은 결과 |
| metric 정의 | 어떤 metric을 어떤 값으로 계산할지 지정 |

```
android_log_bench/
  cli.py               # 실행 진입점, 전체 단계 연결
  config.py            # 설정 파일 읽기와 검사
  adb.py               # adb logcat 실행, 실시간 로그 줄 공급
  logcat.py            # 텍스트 → LogLine
  model.py             # Pattern, PatternSequence, MidEvent, CollectedEventGroup, CollectedScenario, StandaloneEvent, ScenarioLink 등
  engine.py            # LogLine + 시나리오와 개별 이벤트 클래스 → CollectedScenario, StandaloneEvent
  link.py              # CollectedScenario, StandaloneEvent + ScenarioLink → CollectedScenarioLink
  live.py              # 로그를 읽으며 수집과 연결을 실행
  outputs.py           # 결과 → JSONL 등
  scenarios/camera.py  # 카메라 수집 정의
  metrics/camera.py    # 카메라 metric 정의
```

### 파이프라인의 동작 방식

파이프라인은 단계마다 있는 작은 반복문을 `yield`로 이은 것입니다. 이 단계들은 모두 한 스레드에서 실행됩니다. 스레드와 큐는 실시간 로그를 큐로 받을 때 `adb.py` 안에서만 씁니다([4.8](#로그를-받는-방식)). 줄이면 다음과 같습니다.

```python
# 파이프라인의 뼈대
for collected in watch(parse(raw_lines), SCENARIOS, STANDALONE_EVENTS, SCENARIO_LINKS):
    print(to_jsonl(collected, collected.measure(metrics_for(collected))))
```

`yield`는 값 하나를 넘기고 그 자리에서 멈췄다가, 다음 요청이 오면 이어서 실행합니다. 그래서 `parse`가 모두 끝난 뒤 `watch`가 시작되는 것이 아니라 한 줄씩 번갈아 진행됩니다. 맨 바깥 반복문이 결과를 요청하면 `watch`가 `parse`에 로그를 요청하고, 결과가 하나 완성될 때까지 이를 반복합니다.

`Engine`은 아직 끝나지 않은 구간을 `open_intervals`에 두었다가 end가 들어오면 내보냅니다. 5장의 예시 로그에서 `Capture`만 따라가면 다음과 같습니다.

| 들어온 로그 | `Engine`이 하는 일 | 끝나지 않은 구간 | 나가는 결과 |
|---|---|---|---|
| `shutter clicked req=7` | 구간 7을 엶 | 7 | - |
| `scan started` | 일치하는 패턴이 없어 버림 | 7 | - |
| `req=7 frame=1 iso=400 exp=10000` | 구간 7에 추가 | 7 | - |
| `shutter clicked req=8` | 구간 8을 엶 | 7, 8 | - |
| `capture done req=7` | 구간 7을 닫음 | 8 | 촬영 7 |
| `capture done req=8` | 구간 8을 닫음 | 없음 | 촬영 8 |

상태를 가지는 곳은 두 곳뿐입니다. `Engine`은 로그를 모아 `CollectedScenario`를 만들고, `LiveLinker`는 `CollectedScenario`를 모아 `CollectedScenarioLink`를 만듭니다. 나머지 단계는 받은 것을 바꿔서 넘기기만 합니다.

#### 결과에 접근할 수 있는 시점

해당 시나리오의 데이터가 다 모여야 결과가 나옵니다. `CollectedScenarioLink`는 [확정 기준](#scenariolink를-확정하는-기준)에 따라 다릅니다.

| 결과 | 나오는 시점 |
|---|---|
| `CollectedScenario`와 그 metric | 구간이 끝나는 즉시. 실패는 `timeout_seconds`가 지난 뒤 |
| `StandaloneEvent`와 그 metric | 로그가 찍힌 즉시 |
| `CollectedScenarioLink`와 그 metric (`wait`) | `root`의 start로부터 `wait_seconds`가 지난 뒤 |
| `CollectedScenarioLink`와 그 metric (`event`) | 종료 이벤트가 찍힐 때 |
| 진행 중인 구간의 중간 값 | 접근할 수 없음 |

로그가 끝나면 남은 결과를 모두 내보냅니다.

### 변경할 때 수정하는 곳

| 변경 | 수정 위치 |
|---|---|
| 새 시나리오나 단계 | `scenarios/`에 정의를 추가하고 `SCENARIOS`에 등록 |
| 새 개별 이벤트 | `scenarios/`에 정의를 추가하고 `STANDALONE_EVENTS`에 등록 |
| 로그 문구 변경 | 해당 `Pattern` |
| 새 연결 조건 | `link.py`에 조건 함수 추가, 한 번만 쓰면 정의 안에 직접 작성 |
| 새 metric | `metrics/`에 정의 추가. 필요한 로그를 아직 수집하지 않으면 시나리오에도 추가 |
| 여러 시나리오에 쓰는 새 기본 계산 | `CollectedScenario`에 메서드 추가 |
| 새 출력 형태 | `outputs.py`에 함수 추가 |
| logcat 포맷 변경 | `logcat.py` |
| 실시간 로그를 받는 방식 선택 | `android_log_bench.toml` |
| `ScenarioLink`를 확정하는 기준 선택 | `android_log_bench.toml` |
| 종료 이벤트의 로그 문구 | 해당 `ScenarioLink.closed_by` |
| 이웃한 결과끼리 비교 추가 | `cli.py`에서 `link_neighbors`로 감싸고 `LINK_METRICS`에 계산 추가 |
| 새로운 받는 방식 추가나 `adb` 옵션 변경 | `adb.py` |
| 실행할 시나리오나 metric 묶음 변경 | `cli.py` |

## 3. 클래스 다이어그램

사람이 작성하는 **정의**마다, 실행할 때 만들어지는 **결과**가 있습니다.

| 정의 | 결과 | 결과가 생기는 단위 |
|---|---|---|
| `Pattern` | `Event` | 일치한 로그 한 줄 |
| `PatternSequence` | `Event`. 단계별 `Event`는 `steps`에 담음 | 모든 단계가 차례로 찍힐 때마다 |
| `ImageMetadataGroup` 같은 로그 묶음 클래스 | 그 클래스의 객체 | `split_by` 값마다 (예: 프레임) |
| `Capture` 같은 시나리오 클래스 | 그 클래스의 객체 | 구간마다 |
| `Temperature` 같은 개별 이벤트 클래스 | 그 클래스의 객체 | 일치할 때마다 |
| `ScenarioLink` | `CollectedScenarioLink` | `root`마다 |

시나리오, 개별 이벤트, 로그 묶음은 **클래스가 설계도이고 객체가 수집 결과**입니다. 같은 필드도 클래스에서는 무엇을 찾을지를, 객체에서는 실제로 수집된 값을 나타냅니다.

| 표현 | 값 |
|---|---|
| `CaptureHdr.hdr_merge` | 찾을 `Pattern`을 가진 `MidEvent` |
| `collected.hdr_merge` | 수집된 `Event` 목록. 로그가 없었으면 빈 목록 |

`Event`는 결과를 이루는 로그라 `Collected`를 붙이지 않습니다.

```text
정의:  ScenarioLink ┄(클래스 참조)┄> 시나리오 클래스 ⊃ 로그 묶음 클래스 ⊃ Pattern
결과:  CollectedScenarioLink ⊃ CollectedScenario ⊃ CollectedEventGroup ⊃ Event
```

```mermaid
classDiagram
    class Pattern {
        +tuple logcat_tags
        +str regex
        +search(message) dict
    }
    class PatternSequence {
        +tuple patterns
        +float within_seconds
    }
    class MidEvent {
        +Pattern pattern
        +str name
    }
    class MidGroup {
        +type group
        +str name
    }
    class LinkRule {
        +type source
        +type destination
        +tuple match
    }
    class ScenarioLink {
        +str name
        +type root
        +tuple rules
        +Callable when
        +float wait_seconds
        +Pattern closed_by
        +scenarios() set
    }
    class LogLine {
        +float timestamp
        +int process_id
        +int thread_id
        +str level
        +str tag
        +str message
    }
    class Event {
        +float timestamp
        +dict fields
        +tuple steps
    }
    class CollectedEventGroup {
        +str split_by$
        +build(fields)$ object
        +str group
        +dict mid_events
        +object data
    }
    class ImageMetadataGroup {
        +MidEvent sensor
        +MidEvent size
        +build(fields)$ object
    }
    class CollectedScenario {
        +tuple start_patterns$
        +tuple end_patterns$
        +str key$
        +float timeout_seconds$
        +bool ends_in_order$
        +when() bool
        +str scenario
        +IntervalStatus status
        +Event start
        +Event end
        +int start_count
        +int end_count
        +dict mid_events
        +dict groups
        +elapsed_ms(from_event, to_event) float
        +value(events, field_name) object
        +measure(metrics) dict
    }
    class StandaloneEvent {
        +tuple patterns$
        +when() bool
        +str event
        +float timestamp
        +dict fields
        +tuple steps
        +measure(metrics) dict
    }
    class Capture {
        +MidGroup image_metadata
    }
    class CaptureHdr {
        +MidEvent hdr_merge
        +when() bool
    }
    class IntervalStatus {
        <<enumeration>>
        OPEN
        OK
        TIMEOUT
        INCOMPLETE
        AMBIGUOUS
    }
    class CollectedScenarioLink {
        +str scenario_link
        +dict stages
        +list missing
        +stage(scenario) list
        +unfinished_stages() dict
        +measure(metrics) dict
    }

    CollectedScenario <|-- Capture
    StandaloneEvent <|-- CameraError
    StandaloneEvent --> "1..*" Pattern : patterns
    Capture <|-- CaptureHdr
    CollectedScenario --> "0..*" Pattern : start_patterns, end_patterns
    CollectedScenario --> "0..*" PatternSequence : start_patterns, end_patterns
    PatternSequence o-- "1..*" Pattern
    Capture *-- MidGroup
    CaptureHdr *-- MidEvent
    MidEvent --> Pattern
    MidGroup --> CollectedEventGroup : 클래스로 참조, 재사용
    CollectedEventGroup <|-- ImageMetadataGroup
    ImageMetadataGroup *-- MidEvent
    ScenarioLink *-- "1..*" LinkRule
    LinkRule ..> CollectedScenario : 클래스로 참조
    LinkRule ..> StandaloneEvent : 클래스로 참조
    CollectedScenario --> IntervalStatus : status
    CollectedScenario *-- "1..*" Event
    CollectedScenario *-- "0..*" CollectedEventGroup : groups
    CollectedEventGroup o-- "1..*" Event : 같은 객체를 참조
    CollectedScenarioLink o-- "0..*" CollectedScenario : 단계별 참조
    CollectedScenarioLink o-- "0..*" StandaloneEvent : 단계별 참조
    ScenarioLink ..> CollectedScenarioLink : LiveLinker
    LogLine ..> Event : Pattern 일치 시
    PatternSequence ..> Event : 모든 단계가 찍혔을 때
```

`$`는 객체마다 다르지 않고 클래스에 정하는 설정입니다. `Capture`, `CaptureHdr`, `CameraError`, `ImageMetadataGroup`은 [4.6](#46-카메라-정의-예시)의 예시입니다.

## 4. 코드 표현

### 4.1 모델

```python
# model.py
import re
from collections.abc import Callable
from dataclasses import dataclass, field
from enum import StrEnum
from typing import ClassVar


@dataclass(frozen=True)
class Pattern:
    logcat_tags: tuple[str, ...]  # 기본은 기록용이며 watch(match_tags=True)일 때만 매칭에 사용
    regex: str

    def search(self, message: str) -> dict[str, str] | None:
        found = re.search(self.regex, message)
        return found.groupdict() if found else None

    def field_names(self):
        return re.compile(self.regex).groupindex.keys()


class PatternSequence:  # 차례로 모두 찍혀야 일치. MidEvent에는 사용할 수 없음
    def __init__(self, *patterns: Pattern, within_seconds: float):
        self.patterns = patterns
        self.within_seconds = within_seconds  # 첫 단계부터 마지막 단계까지의 제한 시간


@dataclass(frozen=True)
class Event:  # Pattern에 일치한 로그 한 줄, 또는 완성된 PatternSequence
    timestamp: float
    fields: dict[str, str]
    steps: tuple["Event", ...] = ()  # PatternSequence의 단계별 Event. Pattern이면 비어 있음


def calculate(metrics, collected):
    values = {}
    for metric_name, calculate_metric in metrics.items():
        try:
            values[metric_name] = calculate_metric(collected)
        except Exception as error:  # metric 하나의 오류로 전체 수집이 멈추지 않게 함
            values[metric_name] = {"error": repr(error)}
    return values


class MidEvent:  # 클래스의 필드. 클래스에서는 자기 자신, 객체에서는 수집된 Event 목록
    def __init__(self, pattern: Pattern):
        self.pattern = pattern

    def __set_name__(self, owner, name):  # 클래스에 적은 필드 이름을 받음
        self.name = name

    def __get__(self, collected, owner):
        return self if collected is None else collected.mid_events.get(self.name, [])


class MidGroup:  # MidEvent와 같으나 객체에서는 로그 묶음 객체의 목록
    def __init__(self, group: type["CollectedEventGroup"]):
        self.group = group

    def __set_name__(self, owner, name):
        self.name = name

    def __get__(self, collected, owner):
        return self if collected is None else collected.groups.get(self.name, [])


def fields_of(cls, field_type):  # 상속받은 것까지 선언한 순서대로
    names = dict.fromkeys(name for base in reversed(cls.__mro__) for name in vars(base))
    return [value for name in names if isinstance(value := getattr(cls, name), field_type)]


# 아래 두 검사는 클래스를 만들 때 실행됨: 잘못된 정의가 조용히 무시되지 않게 함
def check_names(cls, base, field_types):
    for name, value in vars(cls).items():
        if name.startswith("_") or callable(value) or isinstance(value, property):
            continue
        is_reserved = name in base.__dataclass_fields__ or hasattr(base, name)
        if isinstance(value, field_types) == is_reserved:
            raise TypeError(f"{cls.__name__}.{name}: 이미 쓰는 이름이거나 알 수 없는 설정")


def check_extracted(cls, field_name, patterns):
    for pattern in patterns:
        if field_name and field_name not in pattern.field_names():
            raise TypeError(f"{cls.__name__}: 정규식에 {field_name}이(가) 없음: {pattern.regex}")


@dataclass(frozen=True)
class CollectedEventGroup:  # 상속한 클래스가 로그 묶음의 정의, 그 객체가 묶인 결과
    split_by: ClassVar[str | None] = None  # 구간 안에서 여러 개로 나눌 필드 (예: frame)

    group: str  # MidGroup 필드 이름
    mid_events: dict[str, list[Event]]  # 조립에 쓴 로그
    data: object  # build의 결과

    def __init_subclass__(cls):
        check_names(cls, CollectedEventGroup, MidEvent)
        check_extracted(cls, cls.split_by, [mid_event.pattern for mid_event in fields_of(cls, MidEvent)])

    @staticmethod
    def build(fields: dict[str, str]):  # 묶인 로그에서 추출한 값을 데이터 하나로 조립
        return fields


class Boundary(StrEnum):
    START = "start"
    END = "end"


class IntervalStatus(StrEnum):  # 의미는 5.3 참고. JSON에는 값이 그대로 문자열로 출력됨
    OPEN = "open"
    OK = "ok"
    TIMEOUT = "timeout"
    INCOMPLETE = "incomplete"
    AMBIGUOUS = "ambiguous"


@dataclass
class CollectedScenario:  # 상속한 클래스가 시나리오 정의, 그 객체가 수집 결과
    # 클래스에 정하는 설정
    start_patterns: ClassVar[tuple[Pattern | PatternSequence, ...]] = ()  # 필수. 하나라도 일치하면 start
    end_patterns: ClassVar[tuple[Pattern | PatternSequence, ...]] = ()  # 필수. 하나라도 일치하면 end
    key: ClassVar[str | None] = None  # 겹치는 구간을 구분할 필드
    timeout_seconds: ClassVar[float] = 10.0
    ends_in_order: ClassVar[bool] = False  # 같은 key가 겹칠 때 True면 시작한 순서대로 끝난다고 가정, False면 실패 처리
    when: ClassVar[Callable[["CollectedScenario"], bool] | None] = None  # 메서드로 정의하면 참일 때만 결과를 냄

    # 구간마다 수집되는 값
    scenario: str = field(init=False)  # 클래스 이름
    start: Event
    end: Event | None = None
    status: IntervalStatus = IntervalStatus.OPEN
    start_count: int = 1
    end_count: int = 0
    mid_events: dict[str, list[Event]] = field(default_factory=dict)  # 수집된 중간 로그
    groups: dict[str, list[CollectedEventGroup]] = field(default_factory=dict)

    def __init_subclass__(cls):
        check_names(cls, CollectedScenario, (MidEvent, MidGroup))
        if not cls.start_patterns or not cls.end_patterns:
            raise TypeError(f"{cls.__name__}: start_patterns나 end_patterns가 없음. 구간이 없으면 StandaloneEvent를 사용")
        # key가 없는 줄은 어느 구간의 것인지 알 수 없어 버려지므로 모든 정규식에 있어야 함
        boundary_patterns = [
            pattern
            for item in (*cls.start_patterns, *cls.end_patterns)
            for pattern in (item.patterns if isinstance(item, PatternSequence) else (item,))
        ]
        check_extracted(cls, cls.key, [*boundary_patterns, *cls.mid_patterns().values()])

    def __post_init__(self):
        self.scenario = type(self).__name__

    @property
    def started_at(self):
        return self.start.timestamp

    def log_events(self):  # 구간에서 수집한 모든 로그
        mid_events = [event for events in self.mid_events.values() for event in events]
        return [event for event in (self.start, *mid_events, self.end) if event]

    @classmethod
    def mid_patterns(cls):  # mid_events의 키 -> Pattern
        patterns = {mid_event.name: mid_event.pattern for mid_event in fields_of(cls, MidEvent)}
        for mid_group in fields_of(cls, MidGroup):
            for mid_event in fields_of(mid_group.group, MidEvent):
                patterns[f"{mid_group.name}.{mid_event.name}"] = mid_event.pattern
        return patterns

    @staticmethod
    def elapsed_ms(from_event, to_event):  # Event나 Event 목록을 받음. 목록이면 첫 번째 것을 사용
        first_events = [event[0] if isinstance(event, list) and event else event for event in (from_event, to_event)]
        if not all(first_events):
            return None
        return round((first_events[1].timestamp - first_events[0].timestamp) * 1000, 3)

    @staticmethod
    def value(events, field_name, convert=float):
        return convert(events[0].fields[field_name]) if events else None

    def measure(self, metrics):
        if self.status is not IntervalStatus.OK:
            return {}
        return calculate(metrics, self)


@dataclass
class StandaloneEvent:  # 구간이 없는 한 시점의 정보. 상속한 클래스가 정의, 그 객체가 수집 결과
    # 클래스에 정하는 설정
    patterns: ClassVar[tuple[Pattern | PatternSequence, ...]] = ()  # 필수. 하나라도 일치하면 한 건
    when: ClassVar[Callable[["StandaloneEvent"], bool] | None] = None  # 메서드로 정의하면 참일 때만 결과를 냄
    status: ClassVar[IntervalStatus] = IntervalStatus.OK  # 연결에서 구간과 같이 다루기 위한 값. 출력되지 않음

    # 일치할 때마다 수집되는 값
    event: str = field(init=False)  # 클래스 이름
    timestamp: float
    fields: dict[str, str]
    steps: tuple[Event, ...] = ()

    def __init_subclass__(cls):
        check_names(cls, StandaloneEvent, ())
        if not tuple(cls.patterns):  # tuple()은 쉼표를 빠뜨려 Pattern 하나를 적은 경우를 오류로 만듦
            raise TypeError(f"{cls.__name__}: patterns가 없음")

    def __post_init__(self):
        self.event = type(self).__name__

    @property
    def started_at(self):
        return self.timestamp

    def log_events(self):
        return [self]

    def measure(self, metrics):
        return calculate(metrics, self)


Collected = CollectedScenario | StandaloneEvent  # ScenarioLink로 연결할 수 있는 결과


@dataclass(frozen=True)
class LinkRule:
    source: type[Collected]
    destination: type[Collected]
    # (source, destination)을 받는 조건, 모두 참이면 연결
    match: tuple[Callable[[Collected, Collected], bool], ...]


@dataclass(frozen=True)
class ScenarioLink:
    name: str
    root: type[Collected]
    rules: tuple[LinkRule, ...]  # 앞 단계부터 순서대로 선언
    when: Callable[["CollectedScenarioLink"], bool] | None = None
    wait_seconds: float = 60.0  # LinkConfirm.WAIT: root의 start부터 이 시간이 지나면 확정
    closed_by: Pattern | None = None  # LinkConfirm.EVENT: 이 로그가 찍히면 모두 확정. 없으면 로그가 끝날 때

    def scenarios(self):
        return {self.root, *(rule.destination for rule in self.rules)}


class LinkConfirm(StrEnum):
    WAIT = "wait"
    EVENT = "event"


class UnfinishedReason(StrEnum):
    MISSING = "missing"  # 연결된 결과가 없음
    TIMEOUT = IntervalStatus.TIMEOUT.value
    INCOMPLETE = IntervalStatus.INCOMPLETE.value


@dataclass
class CollectedScenarioLink:
    scenario_link: str
    stages: dict[str, list[Collected]]  # 시나리오나 개별 이벤트 클래스 이름 -> 연결된 결과
    missing: list[str]

    def stage(self, scenario):  # 연결에 없는 시나리오면 KeyError
        return self.stages[scenario.__name__]

    def unfinished_stages(self):  # 단계 이름 -> 끝나지 않은 이유
        unfinished = {stage_name: UnfinishedReason.MISSING for stage_name in self.missing}
        for stage_name, stage in self.stages.items():
            for collected in stage:
                if collected.status in (IntervalStatus.TIMEOUT, IntervalStatus.INCOMPLETE):
                    unfinished[stage_name] = UnfinishedReason(collected.status)
        return unfinished

    def measure(self, metrics):
        if any(collected.status is not IntervalStatus.OK for stage in self.stages.values() for collected in stage):
            return {}
        return calculate(metrics, self)
```

### 4.2 로그 파싱

`adb logcat -v threadtime -v epoch` 출력을 기준으로 합니다. 기본 `threadtime`에는 연도와 타임존이 없습니다.

```python
# logcat.py
import re
from collections import Counter
from dataclasses import dataclass

LOGCAT_LINE = re.compile(
    r"\s*(?P<timestamp>\d+\.\d+)\s+(?P<process_id>\d+)\s+(?P<thread_id>\d+)\s+"
    r"(?P<level>[VDIWEF])\s+(?P<tag>.*?)\s*: (?P<message>.*)"
)


@dataclass(frozen=True)
class LogLine:
    timestamp: float
    process_id: int
    thread_id: int
    level: str
    tag: str
    message: str


def parse(raw_lines, line_counts=None):
    line_counts = Counter() if line_counts is None else line_counts
    for raw_line in raw_lines:
        if parsed := LOGCAT_LINE.match(raw_line):
            line_counts["parsed"] += 1
            yield LogLine(
                float(parsed["timestamp"]), int(parsed["process_id"]), int(parsed["thread_id"]),
                parsed["level"], parsed["tag"], parsed["message"],
            )
        elif raw_line.strip() and not raw_line.startswith("---------"):  # 빈 줄과 버퍼 구분선은 정상
            line_counts["skipped"] += 1
```

형식이 맞지 않는 줄은 건너뛰되 `line_counts`에 개수를 남깁니다. logcat 옵션이 다르면 모든 줄이 버려져 결과가 비는데, 이 개수가 없으면 로그에 해당 시나리오가 없는 것과 구분할 수 없습니다.

### 4.3 엔진

로그를 한 줄씩 받아 한 번만 읽으며 `(시나리오 클래스, key 값)`마다 열린 구간을 따로 관리합니다. "병렬 수집"은 논리적인 의미이며 스레드를 쓰지 않습니다.

한 줄마다 모든 개별 이벤트와 시나리오의 모든 정규식을 차례로 검사하고, 일치하는 것을 찾아도 멈추지 않습니다. 그래서 한 줄이 여러 정의에 함께 들어갈 수 있습니다. 시나리오와 일치한 뒤에는 `(시나리오 클래스, key 값)`으로 구간을 바로 찾습니다. 정규식 검사 횟수는 `로그 줄 수 × 전체 정규식 수`입니다. 느려지면 먼저 여러 시나리오가 공유하는 `Pattern`을 한 줄에 한 번만 검사하게 바꾸고, 부족하면 태그별 인덱스를 씁니다. 앞의 방법은 결과가 달라질 위험이 없습니다.

`Pattern.logcat_tags`는 기본적으로 매칭에 쓰지 않습니다. 같은 로그로 `match_tags`를 끄고 켠 결과를 비교해, 켜도 빠지는 로그가 없는지 확인한 뒤 사용 여부를 정합니다.

```python
# engine.py
from collections import defaultdict

from .model import Boundary, Event, IntervalStatus, MidEvent, MidGroup, PatternSequence, fields_of


class Engine:
    def __init__(self, scenarios, standalone_events=(), match_tags=False):
        self.standalone_events = standalone_events
        self.match_tags = match_tags
        self.open_intervals = {}  # (시나리오 클래스, key 값) -> 시작한 순서의 수집 결과 목록
        self.sequence_steps = {}  # (구간 ID, start/end, PatternSequence) -> 지금까지 찍힌 단계의 Event 목록
        # end가 마지막: 한 줄이 중간 event이면서 end여도 중간 event가 먼저 기록됨
        # shortcut: 모든 줄에 모든 정규식을 검사함, 느리면 match_tags를 켜고 태그별 인덱스로 교체
        self.scenario_patterns = [
            (scenario, event_name, patterns)
            for scenario in scenarios
            for event_name, patterns in [
                (Boundary.START, scenario.start_patterns),
                *((name, (pattern,)) for name, pattern in scenario.mid_patterns().items()),
                (Boundary.END, scenario.end_patterns),
            ]
        ]

    def search(self, pattern, log_line):
        if self.match_tags and log_line.tag not in pattern.logcat_tags:
            return None
        return pattern.search(log_line.message)

    def match(self, definition, key, event_name, patterns, log_line):  # 하나라도 일치하면 Event, 아니면 None
        events = []
        for pattern in patterns:  # 먼저 일치해도 멈추지 않음: 나머지 PatternSequence도 이 줄을 봐야 함
            if isinstance(pattern, PatternSequence):
                events.append(self.advance(definition, key, event_name, pattern, log_line))
            elif (fields := self.search(pattern, log_line)) is not None:
                events.append(Event(log_line.timestamp, fields))
        return next(filter(None, events), None)

    def advance(self, definition, key, boundary, sequence, log_line):  # 마지막 단계까지 찍히면 Event, 아니면 None
        for step_index, pattern in enumerate(sequence.patterns):
            fields = self.search(pattern, log_line)
            if fields is None:
                continue
            sequence_id = ((definition, fields.get(key)), boundary, sequence)
            steps = self.sequence_steps.get(sequence_id, ())
            if step_index != len(steps):  # 다음 차례가 아님. 반복된 첫 단계도 무시하므로 처음 것이 남음
                continue
            steps = (*steps, Event(log_line.timestamp, fields))
            if len(steps) < len(sequence.patterns):
                self.sequence_steps[sequence_id] = steps
                return None
            self.sequence_steps.pop(sequence_id, None)
            edge_step = steps[0] if boundary is Boundary.START else steps[-1]  # 구간의 바깥쪽 시각을 사용
            return Event(edge_step.timestamp, merge_fields({boundary: steps}), steps)
        return None

    def tick(self, current_timestamp):
        for sequence_id, steps in list(self.sequence_steps.items()):
            if current_timestamp - steps[0].timestamp > sequence_id[-1].within_seconds:
                del self.sequence_steps[sequence_id]
        for interval_id, unfinished in list(self.open_intervals.items()):
            while unfinished and current_timestamp - unfinished[0].start.timestamp > unfinished[0].timeout_seconds:
                yield from finish(unfinished.pop(0), IntervalStatus.TIMEOUT)
            if not unfinished:
                del self.open_intervals[interval_id]

    def feed(self, log_line):
        yield from self.tick(log_line.timestamp)
        for event_class in self.standalone_events:
            event = self.match(event_class, None, Boundary.START, event_class.patterns, log_line)
            if event is not None:
                collected = event_class(event.timestamp, event.fields, event.steps)
                if not collected.when or collected.when():
                    yield collected
        for scenario, event_name, patterns in self.scenario_patterns:
            event = self.match(scenario, scenario.key, event_name, patterns, log_line)
            if event is None:
                continue
            interval_id = (scenario, event.fields.get(scenario.key))

            if event_name is Boundary.START:
                unfinished = self.open_intervals.setdefault(interval_id, [])
                if not unfinished:  # 구간이 열리기 전에 찍힌 end 단계는 버림
                    for pattern in scenario.end_patterns:
                        self.sequence_steps.pop((interval_id, Boundary.END, pattern), None)
                for collected in unfinished:
                    collected.start_count += 1  # 닫지 않고 겹침만 기록
                if scenario.ends_in_order or not unfinished:
                    start_count = len(unfinished) + 1
                    unfinished.append(scenario(event, start_count=start_count))
            elif interval_id in self.open_intervals:
                unfinished = self.open_intervals[interval_id]
                collected = unfinished[0]
                if event_name is not Boundary.END:
                    collected.mid_events.setdefault(event_name, []).append(event)
                    continue
                collected.end_count += 1
                if scenario.ends_in_order or collected.end_count == collected.start_count:
                    unfinished.pop(0)
                    if not unfinished:
                        del self.open_intervals[interval_id]
                    collected.end = event
                    is_certain = scenario.ends_in_order or collected.start_count == 1
                    status = IntervalStatus.OK if is_certain else IntervalStatus.AMBIGUOUS
                    yield from finish(collected, status)

    def close(self, scenarios=None):  # 시나리오 클래스들을 주면 그 구간만 닫음
        for interval_id, unfinished in list(self.open_intervals.items()):
            if scenarios is None or interval_id[0] in scenarios:
                del self.open_intervals[interval_id]
                for collected in unfinished:
                    yield from finish(collected, IntervalStatus.INCOMPLETE)


def finish(collected, status):
    collected.status = status
    if status is not IntervalStatus.AMBIGUOUS:  # 여러 구간의 로그가 섞였으므로 조립하지 않음
        build_groups(collected)
    if collected.when and (status is IntervalStatus.AMBIGUOUS or not collected.when()):
        return
    yield collected


def build_groups(collected):
    for mid_group in fields_of(type(collected), MidGroup):
        group = mid_group.group
        events_by_split_value = defaultdict(lambda: defaultdict(list))
        for mid_event in fields_of(group, MidEvent):
            for event in collected.mid_events.get(f"{mid_group.name}.{mid_event.name}", []):
                split_value = event.fields.get(group.split_by)
                events_by_split_value[split_value][mid_event.name].append(event)
        collected.groups[mid_group.name] = [
            group(mid_group.name, dict(events), group.build(merge_fields(events)))
            for events in events_by_split_value.values()
        ]


def merge_fields(events_by_name):
    return {
        field_name: value
        for same_name_events in events_by_name.values()
        for event in same_name_events
        for field_name, value in event.fields.items()
        if value is not None
    }
```

#### 같은 구간이 겹칠 때

`key` 값이 다르면 겹쳐도 각각 측정합니다. `key`가 없거나 값이 같은 구간이 겹치면 어느 end가 어느 start의 것인지 로그만으로 알 수 없으므로, 시나리오마다 처리 방법을 선택합니다.

`start → start → end → end`가 0.1초 간격으로 들어온 경우입니다.

| `ends_in_order` | 가정 | 결과 |
|---|---|---|
| `False` (기본) | 없음. 겹치면 실패로 처리 | `ambiguous` 1건, metric 없음 |
| `True` | 먼저 시작한 것이 먼저 끝남 | `ok` 2건, 각각 200ms |

`True`는 큐에서 하나씩 처리하는 작업처럼 순서가 보장될 때만 사용합니다.

- **겹침 표시:** `ok`라도 `start_count`가 2 이상이면 다른 구간과 겹쳐 가정으로 짝지은 값입니다. 통계에서 따로 볼 수 있습니다.
- **중간 event:** 겹친 동안의 중간 event는 가장 먼저 시작한 구간에 넣습니다. 두 구간의 중간 로그가 섞여 찍히면 틀릴 수 있습니다.
- **end 로그가 빠진 경우:** 이후의 짝이 하나씩 밀려 **틀린 값이 `ok`로 나옵니다.** 밀린 구간이 `timeout_seconds`를 넘길 만큼 새 end가 없어야 회복됩니다. 겹침이 계속되면 `start_count`가 계속 2 이상으로 나오므로 의심할 수 있습니다.

#### start와 end를 판정하는 방법

`start_patterns`와 `end_patterns`, `StandaloneEvent`의 `patterns`에는 `Pattern`이나 `PatternSequence`를 여러 개 적을 수 있습니다.

| 판정 조건 | 정의 |
|---|---|
| 여러 로그 중 **하나라도** 찍히면 됨 | `(pattern_a, pattern_b)` |
| 여러 로그가 **차례로 모두** 찍혀야 함 | `(PatternSequence(pattern_a, pattern_b, within_seconds=3),)` |

하나만 적을 때도 `(pattern,)`처럼 쉼표가 있는 튜플로 씁니다. 쉼표를 빠뜨리면 클래스를 만들 때 `TypeError`가 납니다. 여러 줄을 한 정규식으로 합치지 않는 이유는, Python의 정규식에 같은 이름의 그룹을 두 번 쓸 수 없어 `key`의 위치가 다른 문구를 합치기 어렵기 때문입니다.

다음은 아이콘을 누르고 카메라 앱이 열려야 시작으로, 프리뷰가 시작되고 화면이 그려져야 끝으로 판정하는 예입니다.

```python
# 순서로 판정하는 예시: 로그 문구는 모두 가상
class CameraEntry(CollectedScenario):
    start_patterns = (
        PatternSequence(
            Pattern(("Launcher",), r"icon clicked"),
            Pattern(("ActivityManager",), r"camera app opened"),
            within_seconds=3,
        ),
    )
    end_patterns = (
        PatternSequence(
            Pattern(("CameraService",), r"preview started"),
            Pattern(("Renderer",), r"frame drawn"),
            within_seconds=3,
        ),
    )
```

`advance`는 몇 번째 단계까지 찍혔는지를 기억하고, 다음 차례의 로그가 들어올 때마다 한 단계씩 나아갑니다. 단계 사이에 무관한 로그가 끼어도 됩니다.

| 들어온 로그 | 하는 일 |
|---|---|
| 다음 차례의 단계 | 한 단계 나아감. 마지막 단계면 일치한 것으로 봄 |
| 이미 지나간 단계의 반복, 순서에 맞지 않는 단계 | 무시. 진행은 유지 |
| 첫 단계부터 `within_seconds`가 지난 뒤의 로그 | 진행을 버리고 첫 단계부터 다시 찾음 |

| 시각 | 로그 | start 진행 | end 진행 | 구간 |
|---|---|---|---|---|
| 1.000 | `icon clicked` | 1단계 (1.000) | - | - |
| 1.200 | `icon clicked` | 1단계 (1.000), 반복은 무시 | - | - |
| 1.300 | `frame drawn` | 1단계 | 차례가 아니므로 무시 | - |
| 1.500 | `camera app opened` | 완성 | - | 열림, start는 **1.000** |
| 1.600 | `frame drawn` | - | 차례가 아니므로 무시 | 열림 |
| 1.800 | `preview started` | - | 1단계 | 열림 |
| 1.900 | `frame drawn` | - | 완성 | 닫힘, end는 **1.900**, `total_ms=900` |

- **시각:** start와 개별 이벤트는 첫 단계, end는 마지막 단계의 시각입니다. 아이콘을 여러 번 누르면 **첫 클릭**부터 잽니다.
- **단계별 시각:** `collected.start.steps`에 단계별 `Event`가 남으므로, `elapsed_ms(collected.start.steps[0], collected.start.steps[1])`로 아이콘부터 앱이 열릴 때까지의 시간도 구할 수 있습니다.
- **`key`:** 지정하면 모든 단계의 정규식에 있어야 하며, 값마다 따로 진행합니다.

한 줄만으로 판정할 수 있으면 `PatternSequence`를 쓰지 않습니다.

| 로그의 관계 | 정의 |
|---|---|
| 여러 로그 중 하나만 찍힘 | `start_patterns`나 `end_patterns`에 함께 적음 |
| 차례로 찍히며, 바깥쪽 로그(start의 첫 로그, end의 마지막 로그)만으로 판정 가능 | 그 로그를 start나 end로, 나머지는 `MidEvent`로 |
| 차례로 찍히며, `icon clicked`나 `frame drawn`처럼 바깥쪽 로그가 다른 상황에서도 찍힘 | `PatternSequence` |

여러 start가 한 번의 실행에서 **함께** 찍히면 `start_patterns`에 나란히 적지 않습니다. start가 두 번 들어온 것이 되어 구간이 겹치고, end가 하나뿐이면 `timeout`이 됩니다.

### 4.4 수집과 metric의 분리

시나리오 클래스는 어떤 metric이 있는지 알지 못합니다. metric 정의가 시나리오 클래스를 참조하고, 실행 코드가 둘을 `measure`로 연결합니다.

| 질문 | 담당 |
|---|---|
| 무엇을 수집할까 | 시나리오 클래스 |
| 어떤 값이 수집됐나 | 시나리오 클래스의 객체 |
| 어떤 metric을 어떤 값으로 계산할까 | metric 정의 (`metrics/*.py`) |
| 실제 계산 | `CollectedScenario`와 `CollectedScenarioLink`의 메서드 |

- **기본 계산(`elapsed_ms`, `value`):** 어느 시나리오에나 쓸 수 있으므로 `CollectedScenario`의 메서드로 둡니다. 필요한 로그가 없으면 `None`을 반환합니다. 로그 수는 `len(collected.필드)`로 셉니다.
- **특정 시나리오의 metric(`hdr_merge_to_end_ms` 등):** metric 정의에 둡니다. 시나리오 클래스에도 메서드로 넣지 않습니다. 수집할 로그가 바뀔 때와 보고 싶은 값이 바뀔 때 고치는 곳이 달라야 하기 때문입니다.
- **`measure`:** 결과를 반환만 하고 객체에 저장하지 않습니다. 그래서 같은 수집 결과에 다른 metric 정의를 적용할 수 있습니다. 수집에 실패한 구간이면 빈 dict를 반환합니다. metric 함수에서 예외가 나면 그 metric만 `{"error": ...}`로 기록하고 나머지는 계속 계산합니다.

### 4.5 단계 연결

`LinkRule`은 `source`와 `destination`의 수집 결과(`CollectedScenario`나 `StandaloneEvent`) 한 쌍을 받아 참/거짓을 돌려주는 조건들을 갖고, **모두 참이면** 연결합니다. 엔진은 ID나 시간의 의미를 알지 못하므로 새 연결 방식은 조건 함수만 추가하면 됩니다.

| 연결 상황 | `match` |
|---|---|
| 같은 ID가 양쪽에 찍힘 | `(same_id("request_id"), starts_within(10))` |
| 같은 값이지만 필드 이름이 다름 | `(same_id("request_id", "job_id"), starts_within(10))` |
| 여러 ID가 모두 같아야 함 | `(same_id("camera_id"), same_id("request_id"))` |
| ID 없이 시간으로 추정 | `(starts_within(0.5),)` |
| 그 밖의 조건 | `(lambda source, destination: ...,)` |

단계마다 ID가 달라도 **두 ID를 잇는 단서**가 로그 어딘가에 있으면 연결할 수 있습니다. 구체적인 방법은 아래 [연결 단서의 위치](#연결-단서의-위치)에 있습니다. 한 단계에서 여러 단계로 갈라지거나, 여러 `LinkRule`이 같은 `destination`으로 모여도 됩니다.

```python
# link.py
from .model import CollectedScenarioLink, IntervalStatus


def field_values(collected, field_name):
    return {
        event.fields[field_name]
        for event in collected.log_events()
        if event.fields.get(field_name) is not None
    }


def same_id(source_field, destination_field=None):
    def is_same(source, destination):
        source_ids = field_values(source, source_field)
        destination_ids = field_values(destination, destination_field or source_field)
        return bool(source_ids & destination_ids)
    return is_same


def starts_within(seconds):
    return lambda source, destination: 0 <= destination.started_at - source.started_at <= seconds


def is_linked(rule, source, destination):
    return all(condition(source, destination) for condition in rule.match)


def connect_stages(scenario_link, root, collected_by_scenario):
    stages = {scenario_link.root: [root]}
    # shortcut: 모든 후보를 비교함, 로그가 커져 느려지면 시간순 정렬로 후보를 줄임
    for rule in scenario_link.rules:
        linked = stages.setdefault(rule.destination, [])
        linked += [
            candidate for candidate in collected_by_scenario[rule.destination]
            if candidate not in linked
            and any(is_linked(rule, source, candidate) for source in stages[rule.source])
        ]
    stages_by_name = {scenario.__name__: stage for scenario, stage in stages.items()}
    missing = [stage_name for stage_name, stage in stages_by_name.items() if not stage]
    collected_link = CollectedScenarioLink(scenario_link.name, stages_by_name, missing)
    return None if scenario_link.when and not scenario_link.when(collected_link) else collected_link


def link_neighbors(name, scenario, collected_results):  # 받은 결과를 그대로 넘기면서, 이웃한 두 결과를 묶은 것을 끼워 넣음
    previous = None
    for collected in collected_results:
        yield collected
        if type(collected) is scenario and collected.status is IntervalStatus.OK:
            if previous:
                yield CollectedScenarioLink(name, {"previous": [previous], "current": [collected]}, missing=[])
            previous = collected
```

#### 연결 과정

뒤 단계의 결과가 아직 나오지 않았을 수 있으므로, `LiveLinker`는 수집 결과를 모아 두었다가 [확정 기준](#scenariolink를-확정하는-기준)에 이르면 `connect_stages`로 연결합니다. 다음 가상 로그로 과정을 따라가 봅니다. 시나리오 `Upload`, `FileToJob`, `Convert`는 아래 [연결 단서의 위치](#연결-단서의-위치)의 예시와 같습니다.

```text
1.000  1  1 I Uploader: upload begin file=1
1.200  1  1 I JobQueue: map file=1 -> job=11
1.300  1  1 I Uploader: upload end file=1
1.400  1  1 I Converter: convert begin job=11
1.500  1  1 I Converter: convert begin job=12
1.900  1  1 I Converter: convert end job=11
```

**1단계: 로그 → 수집 결과 (`Engine`).** 각 정의가 서로를 모른 채 따로 수집합니다.

| 수집 결과 | 시작 시각 | 가진 ID | 상태 |
|---|---|---|---|
| `Upload` | 1.0 | `file_id={1}` | `ok` |
| `FileToJob` (개별 이벤트) | 1.2 | `file_id={1}`, `job_id={11}` | - |
| `Convert` ① | 1.4 | `job_id={11}` | `ok` |
| `Convert` ② | 1.5 | `job_id={12}` | `incomplete` |

"가진 ID"는 `field_values()`가 start, end, 중간 event(로그 묶음 포함)에서 모은 값의 집합입니다. 개별 이벤트에서는 그 이벤트의 값입니다. 그래서 단서가 구간의 어느 줄에 있든 연결 방법은 같습니다.

**2단계: 수집 결과 → `CollectedScenarioLink` (`connect_stages`).** `root`의 수집 결과마다 `CollectedScenarioLink`를 하나 만들고 `rules`를 선언 순서대로 처리합니다.

```python
ScenarioLink("example", root=Upload, rules=(
    LinkRule(Upload, FileToJob, match=(same_id("file_id"), starts_within(10))),
    LinkRule(FileToJob, Convert, match=(same_id("job_id"), starts_within(10))),
))
```

| 순서 | 비교 | `same_id` | `starts_within(10)` | 결과 |
|---|---|---|---|---|
| 시작 | - | - | - | `Upload`를 담음 |
| 첫 번째 `LinkRule` | `Upload` ↔ `FileToJob` | `{1}∩{1}` 있음 | 0.2초 | 연결 |
| 두 번째 `LinkRule` | `FileToJob` ↔ `Convert` ① | `{11}∩{11}` 있음 | 0.2초 | 연결 |
| 두 번째 `LinkRule` | `FileToJob` ↔ `Convert` ② | `{11}∩{12}` 없음 | - | 제외 |

```mermaid
flowchart LR
    upload["Upload<br/>file_id=1"] -->|file_id 일치| file_to_job["FileToJob<br/>file_id=1, job_id=11"]
    file_to_job -->|job_id 일치| convert_first["Convert ①<br/>job_id=11"]
    file_to_job -.->|job_id 불일치| convert_second["Convert ②<br/>job_id=12"]
```

두 번째 `LinkRule`은 **앞에서 연결된 `FileToJob`만** 출발점으로 삼습니다. `Upload`와 `Convert`에 공통 ID가 없어도 이어지는 이유입니다.

#### 연결 조건

- **`same_id("file_id")`:** 양쪽 `file_id` 값의 집합에 공통 값이 있으면 참입니다. 필드 이름이 다르면 `same_id("file_id", "document_id")`로 씁니다.
- **`starts_within(10)`:** 뒤 단계의 start가 앞 단계의 **start**로부터 0~10초 안이면 참입니다. ID가 재사용될 때 먼 시점의 작업과 연결되는 것을 막습니다. 앞 단계의 start보다 먼저 찍힌 로그는 연결되지 않습니다.
- **직접 작성:** `(앞 수집 결과, 뒤 수집 결과) → bool` 함수면 됩니다. 시작 시각은 시나리오와 개별 이벤트 모두 `started_at`으로 읽습니다. 예를 들어 앞 단계가 끝난 뒤 시작한 것만 연결하려면 `lambda source, destination: source.end is not None and destination.started_at >= source.end.timestamp`로 씁니다.

#### 연결 결과

| 상황 | 결과 |
|---|---|
| 맞는 후보가 여러 개 | 하나를 고르지 않고 모두 `stages`의 리스트에 담음 |
| 맞는 후보가 없음 | 빈 리스트가 되고 `missing`에 기록. 그 단계를 거쳐야 하는 뒤 단계도 함께 빠짐 |
| 연결된 단계 중 `ok`가 아닌 것이 있음 | 연결은 유지하고 `CollectedScenarioLink.measure`는 빈 dict를 반환 |

#### 연결 단서의 위치

`model.py`, `engine.py`, `link.py`는 특정 시나리오나 ID 이름을 알지 못합니다. 이름은 정의에서만 정하므로 아래 방법은 어떤 단계 사이에도 쓸 수 있습니다.

| 단서의 위치 | 표현 방법 |
|---|---|
| 두 ID를 잇는 **별도 로그** | 그 로그를 `StandaloneEvent`로 만들고 `ScenarioLink`의 중간 단계로 넣음 |
| 다음 단계의 **start/end 로그 안** | 해당 정규식에서 두 ID를 모두 추출 |
| 다음 단계의 **중간 로그 안** | 그 단계의 클래스에 `MidEvent`로 추가. 구간을 찾을 `key`도 같은 줄에 있어야 함 |
| ID가 아닌 값 (파일명, 크기 등) | 값을 named group으로 추출해 `same_id`로 비교, 변환이 필요하면 조건 함수를 직접 작성 |

```python
# 연결 예시: 이름과 로그 문구는 모두 가상
class Upload(CollectedScenario):
    start_patterns = (Pattern(("Uploader",), r"upload begin file=(?P<file_id>\d+)"),)
    end_patterns = (Pattern(("Uploader",), r"upload end file=(?P<file_id>\d+)"),)
    key = "file_id"


class Download(CollectedScenario):
    start_patterns = (Pattern(("Downloader",), r"download begin file=(?P<file_id>\d+)"),)
    end_patterns = (Pattern(("Downloader",), r"download end file=(?P<file_id>\d+)"),)
    key = "file_id"


class FileToJob(StandaloneEvent):  # 별도 로그: file_id와 job_id를 잇는 한 줄
    patterns = (Pattern(("JobQueue",), r"map file=(?P<file_id>\d+) -> job=(?P<job_id>\d+)"),)


class Convert(CollectedScenario):
    start_patterns = (Pattern(("Converter",), r"convert begin job=(?P<job_id>\d+)"),)
    end_patterns = (Pattern(("Converter",), r"convert end job=(?P<job_id>\d+)"),)
    key = "job_id"


class Publish(CollectedScenario):
    start_patterns = (Pattern(("Publisher",), r"publish begin publish=(?P<publish_id>\d+)"),)
    end_patterns = (Pattern(("Publisher",), r"publish end publish=(?P<publish_id>\d+)"),)
    key = "publish_id"
    # 중간 로그 안의 단서: job_id를 추출
    input_job = MidEvent(Pattern(("Publisher",), r"publish input publish=(?P<publish_id>\d+) from=(?P<job_id>\d+)"))


# 공통 뒷부분은 한 번만 정의하고, 시작 단계가 다른 ScenarioLink에서 재사용
CONVERT_AND_PUBLISH_RULES = (
    LinkRule(FileToJob, Convert, match=(same_id("job_id"), starts_within(10))),
    LinkRule(Convert, Publish, match=(same_id("job_id"), starts_within(10))),
)
UPLOAD_LINK = ScenarioLink(
    "upload_link",
    root=Upload,
    rules=(
        LinkRule(Upload, FileToJob, match=(same_id("file_id"), starts_within(10))),
        *CONVERT_AND_PUBLISH_RULES,
    ),
)
DOWNLOAD_LINK = ScenarioLink(
    "download_link",
    root=Download,
    rules=(
        LinkRule(Download, FileToJob, match=(same_id("file_id"), starts_within(10))),
        *CONVERT_AND_PUBLISH_RULES,
    ),
)
```

별도 로그가 중간 단계로 남으므로, 연결이 끊기면 `missing`을 보고 연결 로그가 없는지(`FileToJob`부터 빠짐) 다음 단계가 없는지(`Convert`부터 빠짐) 구분할 수 있습니다.

#### 연결을 정의할 때 주의할 점

- **순서:** `rules`는 앞 단계부터 적습니다. 아직 나오지 않은 단계를 `source`로 쓰면 `KeyError`가 발생합니다.
- **등록을 빠뜨림:** 연결할 클래스가 `SCENARIOS`나 `STANDALONE_EVENTS`에 없으면 수집되지 않아 오류 없이 항상 `missing`이 됩니다.
- **`same_id`의 필드 이름 오타:** `key`와 달리 검사하지 않으므로, 오류 없이 항상 `missing`이 됩니다.
- **너무 넓은 단서:** 카메라 번호처럼 여러 작업이 공유하는 값만으로 연결하면 무관한 작업까지 모두 연결됩니다. 작업마다 고유한 값을 씁니다.

### 4.6 카메라 정의 예시

새 시나리오를 추가할 때 작성하는 부분이며, 수집 정의와 metric 정의로 나뉩니다. `request_id`와 `postprocess_id`는 설명용으로 지은 이름이며 실제 로그에는 없습니다. 로그 문구가 `req=`, `ppp=`처럼 축약되어 있어도, 추출하는 필드에는 `request_id`, `postprocess_id`처럼 역할이 드러나는 이름을 붙입니다.

```python
# scenarios/camera.py
from dataclasses import dataclass

from ..link import same_id, starts_within
from ..model import CollectedEventGroup, CollectedScenario, LinkRule, MidEvent, MidGroup, Pattern, ScenarioLink, StandaloneEvent


@dataclass(frozen=True)
class ImageMetadata:
    frame: int | None
    iso: int | None
    exposure_us: int | None
    width: int | None


class ImageMetadataGroup(CollectedEventGroup):  # 프레임마다 여러 로그를 ImageMetadata 하나로 조립
    split_by = "frame"
    sensor = MidEvent(Pattern(("CameraHal",), r"req=(?P<request_id>\d+) frame=(?P<frame>\d+) iso=(?P<iso>\d+) exp=(?P<exposure_us>\d+)"))
    size = MidEvent(Pattern(("ImageReader",), r"req=(?P<request_id>\d+) frame=(?P<frame>\d+) w=(?P<width>\d+)"))

    @staticmethod
    def build(fields):
        def to_int(field_name):
            return int(fields[field_name]) if field_name in fields else None

        return ImageMetadata(to_int("frame"), to_int("iso"), to_int("exposure_us"), to_int("width"))


class Capture(CollectedScenario):  # 조건 없는 기준 시나리오: 전체 촬영 수와 분류 누락 확인에 사용
    start_patterns = (Pattern(("CameraApp",), r"shutter clicked req=(?P<request_id>\d+)"),)
    end_patterns = (Pattern(("CameraApp",), r"capture done req=(?P<request_id>\d+)"),)
    key = "request_id"
    image_metadata = MidGroup(ImageMetadataGroup)


class CaptureHdr(Capture):  # start/end는 물려받고 중간 로그로 구분되는 시나리오
    hdr_merge = MidEvent(Pattern(("HdrEngine",), r"hdr merge req=(?P<request_id>\d+)"))

    def when(self):
        return bool(self.hdr_merge)


class Postprocess(CollectedScenario):  # start가 request_id와 postprocess_id를 잇는 인계 로그 역할을 함
    start_patterns = (Pattern(("PostProc",), r"job start ppp=(?P<postprocess_id>\d+) req=(?P<request_id>\d+)"),)
    end_patterns = (Pattern(("PostProc",), r"job done ppp=(?P<postprocess_id>\d+)"),)
    key = "postprocess_id"


class Save(CollectedScenario):
    start_patterns = (Pattern(("MediaSaver",), r"save start ppp=(?P<postprocess_id>\d+)"),)
    end_patterns = (Pattern(("MediaSaver",), r"save done ppp=(?P<postprocess_id>\d+)"),)
    key = "postprocess_id"


class CameraError(StandaloneEvent):  # 구간이 없는 개별 이벤트
    patterns = (Pattern(("CameraService",), r"error code=(?P<error_code>\d+)"),)


PHOTO_LINK = ScenarioLink(
    "photo",
    root=Capture,
    rules=(
        LinkRule(Capture, Postprocess, match=(same_id("request_id"), starts_within(10))),
        LinkRule(Postprocess, Save, match=(same_id("postprocess_id"), starts_within(30))),
    ),
    closed_by=Pattern(("CameraService",), r"camera closed"),
)

SCENARIOS = [Capture, CaptureHdr, Postprocess, Save]
STANDALONE_EVENTS = [CameraError]
SCENARIO_LINKS = [PHOTO_LINK]
```

```python
# metrics/camera.py
from ..model import CollectedScenario, CollectedScenarioLink
from ..scenarios.camera import PHOTO_LINK, Capture, CaptureHdr, Postprocess, Save


def total_ms(collected: CollectedScenario):
    return collected.elapsed_ms(collected.start, collected.end)


def frame_count(collected: Capture):
    return len(collected.image_metadata)


def hdr_merge_to_end_ms(collected: CaptureHdr):
    return collected.elapsed_ms(collected.hdr_merge, collected.end)


def shutter_to_saved_ms(collected_link: CollectedScenarioLink):
    capture = collected_link.stage(Capture)[0]
    saves = collected_link.stage(Save)
    if not saves:
        return None
    last_saved_timestamp = max(save.end.timestamp for save in saves)
    return round((last_saved_timestamp - capture.start.timestamp) * 1000, 3)


def shot_to_shot_ms(collected_link: CollectedScenarioLink):  # 앞 촬영이 찍힌 때부터 다음 촬영이 찍힌 때까지
    [previous], [current] = collected_link.stages["previous"], collected_link.stages["current"]
    return current.elapsed_ms(previous.end, current.end)


def idle_ms(collected_link: CollectedScenarioLink):  # 앞 촬영이 찍힌 뒤 사용자가 셔터를 누르기까지 기다린 시간
    [previous], [current] = collected_link.stages["previous"], collected_link.stages["current"]
    return max(0.0, current.elapsed_ms(previous.end, current.start))


def postprocess_ms_per_frame(collected_link: CollectedScenarioLink):  # Capture에서 만든 ImageMetadata를 다른 단계의 계산에 재사용
    postprocesses = collected_link.stage(Postprocess)
    frames = collected_link.stage(Capture)[0].image_metadata
    if not postprocesses or not frames:
        return None
    return round(total_ms(postprocesses[0]) / len(frames), 3)


TOTAL_TIME_METRICS = {"total_ms": total_ms}
CAPTURE_METRICS = TOTAL_TIME_METRICS | {"frame_count": frame_count}
CAPTURE_HDR_METRICS = CAPTURE_METRICS | {"hdr_merge_to_end_ms": hdr_merge_to_end_ms}

# 시나리오나 개별 이벤트 클래스 -> metric 이름 -> 계산
SCENARIO_METRICS = {
    Capture: CAPTURE_METRICS,
    CaptureHdr: CAPTURE_HDR_METRICS,
    Postprocess: TOTAL_TIME_METRICS,
    Save: TOTAL_TIME_METRICS,
}
LINK_METRICS = {
    PHOTO_LINK.name: {
        "shutter_to_saved_ms": shutter_to_saved_ms,
        "postprocess_ms_per_frame": postprocess_ms_per_frame,
    },
    "shot_to_shot": {"shot_to_shot_ms": shot_to_shot_ms, "idle_ms": idle_ms},
}
```

#### 개별 이벤트 정의하기

온도, CPU 사용률, 에러처럼 시작과 끝이 없는 정보는 `StandaloneEvent`로 정의합니다. 일치하는 로그가 찍힐 때마다 결과가 한 건씩 바로 나옵니다.

| | `CollectedScenario` | `StandaloneEvent` |
|---|---|---|
| 의미 | 시작해서 끝나는 일 | 한 시점의 사실이나 값 |
| 예 | 촬영, 저장, 카메라 진입 | 온도, CPU 사용률, 에러, 모드 전환 |
| 정의 | `start_patterns`, `end_patterns` 모두 필수 | `patterns` |
| `key`, `timeout_seconds`, `MidEvent` | 사용 | 사용할 수 없음 |
| 등록 | `SCENARIOS` | `STANDALONE_EVENTS` |

```python
# 개별 이벤트 예시: 로그 문구는 모두 가상
class Temperature(StandaloneEvent):
    patterns = (Pattern(("ThermalService",), r"temp sensor=(?P<sensor>\w+) value=(?P<celsius>[\d.]+)"),)


class CpuUsage(StandaloneEvent):
    patterns = (Pattern(("CpuMonitor",), r"cpu total=(?P<percent>[\d.]+)%"),)
```

```json
{"event": "Temperature", "timestamp": 1000.35, "fields": {"sensor": "skin", "celsius": "41.2"}, "steps": [], "metrics": {}}
```

| 잡고 싶은 것 | 정의 | 나오는 시점 |
|---|---|---|
| 구간과 상관없는 이벤트 | `StandaloneEvent` | 로그가 찍힌 즉시 |
| 구간 안에서 일어난 이벤트 | 그 시나리오의 `MidEvent` | 구간이 끝날 때 |
| 구간 안의 이벤트를 즉시 | 같은 `Pattern`을 `MidEvent`와 `StandaloneEvent`에 모두 사용 | 둘 다 |
| 어느 구간에서 일어났는지도 필요한 이벤트 | `StandaloneEvent` + 별도의 `ScenarioLink` | 이벤트는 즉시, 연결은 확정될 때 |
| 여러 로그가 차례로 찍혔다는 사실 | `patterns`에 `PatternSequence` | 마지막 단계가 찍힌 즉시 |

- **일부만 남기기:** `when`에서 `self.fields`의 값으로 거릅니다.
- **집계:** 발생 횟수나 평균은 metric이 아니라 출력 단계에서 `event`별로 계산합니다.
- **차례로 찍힌 이벤트의 실패:** 도중에 끊기면 결과가 없습니다. 실패나 소요 시간도 봐야 하면 첫 로그를 start로, 마지막 로그를 end로 하는 시나리오를 만듭니다.

이벤트를 구간과 연결할 때는 `PHOTO_LINK` 같은 기존 연결에 넣지 않고 따로 만듭니다. 기존 연결에 넣으면 이벤트가 없는 정상 촬영이 모두 `missing`으로 나옵니다.

```python
# 이벤트를 촬영에 연결하는 예시: 로그 문구는 모두 가상
class CaptureError(StandaloneEvent):
    patterns = (Pattern(("CameraService",), r"capture failed req=(?P<request_id>\d+) code=(?P<error_code>\d+)"),)


CAPTURE_ERROR_LINK = ScenarioLink(
    "capture_error",
    root=Capture,
    rules=(LinkRule(Capture, CaptureError, match=(same_id("request_id"), starts_within(10))),),
    when=lambda collected_link: bool(collected_link.stage(CaptureError)),  # 에러가 있는 촬영만 결과로 냄
)
```

온도처럼 촬영의 ID가 없는 값은 시각으로 연결합니다. 다음은 촬영 도중의 최고 온도를 구하는 예입니다.

```python
# 측정값을 촬영에 연결하는 예시
def during(source, destination):  # source는 시나리오여야 함
    return source.end is not None and source.start.timestamp <= destination.started_at <= source.end.timestamp


CAPTURE_TEMPERATURE_LINK = ScenarioLink(
    "capture_temperature",
    root=Capture,
    rules=(LinkRule(Capture, Temperature, match=(during,)),),
    when=lambda collected_link: bool(collected_link.stage(Temperature)),  # 도중에 측정값이 있는 촬영만
)


def max_celsius(collected_link):
    return max(float(temperature.fields["celsius"]) for temperature in collected_link.stage(Temperature))
```

온도가 몇 초마다 찍히면 짧은 촬영 도중에는 값이 없을 때가 많습니다. 촬영 **직전**의 값은 `ScenarioLink`로 연결하지 않고, 출력 단계에서 `Temperature`와 `Capture`의 시각을 비교해 찾습니다. `wait`에서는 `root`보다 먼저 찍힌 결과가 확정 전에 버려지기 때문입니다.

#### start가 같고 end가 다른 시나리오

start가 같은 시나리오들은 각자 구간을 열고, 자기 end가 찍힐 때 따로 닫힙니다. 엔진은 시나리오 사이의 관계를 모르므로 정의할 때 구분해야 합니다.

| end의 관계 | 예 | 정의 |
|---|---|---|
| 모두 찍혀야 정상 | 촬영 완료, 썸네일 표시 | 각각 정의 |
| 하나만 찍힘 | 촬영 완료, 촬영 취소 | 각각 정의하고 `when`을 둠. 멈춤도 잡으려면 기준 시나리오를 추가 |
| 하나만 찍히며, 수집할 로그와 metric도 같음 | 위와 같음 | 시나리오 하나의 `end_patterns`에 모두 적음 |

하나만 찍히는 경우 `when`이 없으면, 정상 완료된 촬영마다 일어나지도 않은 취소가 `timeout`으로 나옵니다. 취소 구간은 취소 로그가 찍히기 전까지 **후보**일 뿐이므로 결과에 없어야 합니다.

```python
# 하나만 찍히는 end의 예시: 로그 문구는 모두 가상
SHUTTER = Pattern(("CameraApp",), r"shutter clicked req=(?P<request_id>\d+)")


class CaptureDone(CollectedScenario):
    start_patterns = (SHUTTER,)
    end_patterns = (Pattern(("CameraApp",), r"capture (?P<result>done) req=(?P<request_id>\d+)"),)
    key = "request_id"

    def when(self):
        return self.end is not None  # 자기 end가 찍힌 경우만 결과로 냄


class CaptureCancel(CollectedScenario):
    start_patterns = (SHUTTER,)
    end_patterns = (Pattern(("CameraService",), r"request (?P<request_id>\d+) (?P<result>aborted) by user"),)
    key = "request_id"

    def when(self):
        return self.end is not None


class CaptureAttempt(CollectedScenario):  # 기준 시나리오: 아무 end도 없는 멈춤을 잡으므로 when을 두지 않음
    start_patterns = (SHUTTER,)
    end_patterns = CaptureDone.end_patterns + CaptureCancel.end_patterns
    key = "request_id"
```

| 실제 상황 | `CaptureAttempt` | `CaptureDone` | `CaptureCancel` |
|---|---|---|---|
| 완료 | `ok`, `result=done` | `ok` | 없음 |
| 취소 | `ok`, `result=aborted` | 없음 | `ok` |
| 멈춤 | `timeout` | 없음 | 없음 |

멈춤을 판정하려면 가능한 end를 모두 아는 곳이 하나는 있어야 하므로, 새 결말을 추가하면 기준 시나리오의 `end_patterns`에도 더합니다. 취소도 `ok`이므로 기준 시나리오의 소요 시간은 `result`별로 나눠 집계합니다.

#### metric이 사용하는 이름

metric은 수집된 값을 문자열이 아니라 **시나리오 클래스에 적은 필드**로 읽습니다. 필드 이름은 시나리오가 정하므로, 같은 `Pattern`이라도 시나리오마다 역할에 맞는 다른 이름을 붙일 수 있습니다.

```text
class CaptureHdr(Capture):
    hdr_merge = MidEvent(Pattern(...))
        → 수집:   collected.mid_events["hdr_merge"] = [Event, ...]
        → metric: collected.hdr_merge
        → JSONL:  "mid_events": {"hdr_merge": [...]}
```

이름을 잘못 쓰면 로그가 없었던 경우와 구분되는 오류가 납니다.

| 잘못 쓴 곳 | 결과 |
|---|---|
| metric에서 필드 이름 오타 (`collected.hdr_marge`) | `AttributeError`. 그 metric만 오류로 기록 |
| 그 시나리오에 없는 필드 (`Capture` 객체의 `hdr_merge`) | 위와 같음 |
| 연결에 없는 시나리오 (`collected_link.stage(CameraError)`) | `KeyError`. 그 metric만 오류로 기록 |
| 시나리오나 개별 이벤트 클래스의 설정 이름 오타 (`timeout_second = 5`) | `TypeError`. 실행을 시작하지 않음 |
| 이미 쓰는 이름의 필드 (`status = MidEvent(...)`) | 위와 같음 |
| 정규식에 없는 `key`나 `split_by` (`key = "request"`) | `TypeError`. 실행을 시작하지 않음 |
| 정규식 필드 이름 오타 (`collected.value(events, "isoo")`) | `KeyError`. 그 metric만 오류로 기록 |

정규식의 named group은 문자열로 남습니다. 값을 자주 쓰는 로그는 `ImageMetadata`처럼 로그 묶음 클래스의 `build`로 객체를 만들어 `collected.image_metadata[0].data.iso`로 읽습니다.

metric 함수의 인자에 `collected: CaptureHdr`처럼 타입을 적으면 편집기의 자동 완성을 쓸 수 있습니다. `lambda`에는 타입을 적을 수 없으므로 필드를 쓰는 metric은 `def`로 작성합니다.

#### 복잡한 metric 작성하기

metric은 성능에 한정되지 않으며, 수집 결과로 계산한 부가정보나 판정(참/거짓)도 될 수 있습니다. `measure`는 수집 결과를 받아 값을 반환하는 함수라면 무엇이든 실행하므로, 계산이 복잡해져도 구조는 바뀌지 않습니다.

| 복잡도 | 방법 |
|---|---|
| 대부분 | 일반 함수(`def`) |
| 기준값만 다른 계산이 반복됨 | 함수를 만들어 주는 함수 |
| 여러 metric이 같은 중간 계산을 씀 | 공통 부분을 일반 함수로 빼서 각각 호출. metric끼리 결과를 참조하면 계산 순서를 관리해야 하므로 피함 |

```python
# 복잡한 metric 예시: 기준값은 임의로 정함
def max_frame_gap_ms(collected: Capture):
    """프레임 사이의 가장 긴 간격. 프레임이 2개 미만이면 None"""
    timestamps = [event.timestamp for image in collected.image_metadata for event in image.sensor]
    if len(timestamps) < 2:
        return None
    gaps = [later - earlier for earlier, later in zip(timestamps, timestamps[1:])]
    return round(max(gaps) * 1000, 3)


def slower_than(calculate_ms, limit_ms):
    def is_slower(collected):
        elapsed_ms = calculate_ms(collected)
        return None if elapsed_ms is None else elapsed_ms > limit_ms
    return is_slower


DETAILED_HDR_METRICS = {
    "total_ms": total_ms,
    "max_frame_gap_ms": max_frame_gap_ms,
    "is_slow": slower_than(total_ms, 150),
    "is_hdr_merge_slow": slower_than(hdr_merge_to_end_ms, 50),
}
```

복잡해진 이유에 따라서는 metric 함수가 아닌 다른 곳에 두는 것이 맞습니다.

| 복잡해진 이유 | 둘 곳 |
|---|---|
| 여러 로그를 짝짓거나 타입을 변환하는 코드가 많음 | 로그 묶음 클래스의 `build` |
| 촬영과 저장처럼 여러 단계의 데이터가 필요함 | `LINK_METRICS` |
| 평균이나 p95처럼 여러 수집 결과가 필요함 | 출력 단계의 집계 |
| 여러 시나리오에서 같은 기본 계산을 반복함 | `CollectedScenario`의 메서드 |

분기나 반복이 있는 함수에는 테스트를 하나씩 둡니다. `Capture(start=Event(...), end=Event(...))`처럼 객체를 직접 만들어 넣으면 로그 없이 테스트할 수 있습니다.

#### 이웃한 결과 비교하기: 샷투샷

샷투샷은 한 촬영이 찍힌 때부터 다음 촬영이 찍힌 때까지의 간격입니다. 독립된 시나리오가 아니라 **이웃한 두 촬영을 비교한 값**이므로, 촬영은 `Capture`로 한 건씩 수집하고 앞뒤를 묶어 계산합니다.

metric은 결과를 한 건만 받아 앞 촬영을 볼 수 없습니다. 그래서 `watch`와 출력 사이에 `link_neighbors`([4.5](#45-단계-연결))를 두어, `ok`인 촬영이 나올 때마다 바로 앞의 `ok`인 촬영과 묶은 `CollectedScenarioLink`를 만듭니다. `ScenarioLink`와 달리 두 단계가 같은 시나리오이므로 단계 이름은 `previous`와 `current`입니다.

```text
촬영 7:  셔터 ──── 찍힘
촬영 8:                    셔터 ──── 찍힘
                  |<-idle->|
                  |<-- shot_to_shot -->|
```

간격에는 사용자가 셔터를 누르지 않고 기다린 시간도 들어가므로 `idle_ms`를 함께 냅니다.

| 상황 | `shot_to_shot_ms` | `idle_ms` |
|---|---|---|
| 앞 촬영이 찍히기 전에 셔터를 누름 | 400 | 0 |
| 앞 촬영이 찍히고 0.1초 뒤에 누름 | 500 | 100 |
| 앞 촬영이 찍히고 5초 뒤에 누름 | 5300 | 5000 |

마지막은 느린 촬영이 아니라 사용자가 기다린 것입니다. 성능 통계에는 `idle_ms`가 작은 것만 쓰고, 기준값은 테스트 방식을 보고 출력 단계에서 정합니다.

셔터와 찍힘 로그에 공통 ID가 없으면 `Capture`에서 `key`를 빼고 `ends_in_order = True`를 씁니다. 누른 순서대로 찍힌다고 가정하는 것이므로, 로그가 빠지면 이후 `idle_ms`가 틀어질 수 있습니다.

### 4.7 실행과 출력

출력 함수는 `(수집 결과, metric 값)` 쌍만 알면 됩니다. 엑셀은 시나리오별 시트와 `image_metadata` 시트를 두고 `request_id`로 연결합니다. 평균이나 p95 같은 집계도 출력 단계나 대시보드에서 계산합니다.

```python
# outputs.py
import json
from dataclasses import asdict


def to_jsonl(collected, metrics):  # 한 건을 한 줄로 출력하므로 실시간에서도 바로 쓸 수 있음
    return json.dumps(asdict(collected) | {"metrics": metrics}, ensure_ascii=False)
```

`cli.py`가 전체 단계를 잇습니다. 파일을 지정하면 저장된 로그로, 지정하지 않으면 `adb logcat`을 직접 실행해 실시간으로 처리합니다. 로그를 받는 방식([4.8](#로그를-받는-방식))과 `ScenarioLink`를 확정하는 기준([4.8](#scenariolink를-확정하는-기준))은 설정 파일에서 고릅니다.

설정 파일은 실행한 폴더의 `android_log_bench.toml`이며, 없으면 기본값을 씁니다.

```toml
# android_log_bench.toml
capture = "file"       # 실시간 로그를 받는 방식: file, queue, queue-file
link_confirm = "wait"  # ScenarioLink를 확정하는 기준: wait, event
```

```python
# config.py
import tomllib  # Python 3.11 이상
from dataclasses import dataclass, fields

from .adb import CaptureMode
from .model import LinkConfirm


@dataclass(frozen=True)
class Config:
    capture: CaptureMode = CaptureMode.FILE
    link_confirm: LinkConfirm = LinkConfirm.WAIT


def load_config(path):
    try:
        with open(path, "rb") as config_file:
            values = tomllib.load(config_file)
    except FileNotFoundError:
        return Config()
    choices_by_name = {config_field.name: config_field.type for config_field in fields(Config)}
    if unknown := values.keys() - choices_by_name.keys():  # 오타가 조용히 무시되지 않게 함
        raise ValueError(f"알 수 없는 설정: {', '.join(sorted(unknown))}")
    for name, value in values.items():
        choices = choices_by_name[name]
        try:
            values[name] = choices(value)  # 문자열은 여기서 enum으로 바꿈
        except ValueError:
            raise ValueError(f"{name}는 {', '.join(choices)} 중 하나여야 함: {value!r}") from None
    return Config(**values)
```

로그를 받는 방식을 한 번만 바꿀 때는 `--capture`를 지정합니다. 우선순위는 `--capture`, 설정 파일, 기본값 순서입니다.

```python
# cli.py
import argparse
import sys
import time
from collections import Counter

from .adb import CaptureMode, open_logcat
from .config import load_config
from .link import link_neighbors
from .live import watch
from .logcat import parse
from .metrics.camera import LINK_METRICS, SCENARIO_METRICS
from .model import CollectedScenarioLink
from .outputs import to_jsonl
from .scenarios.camera import SCENARIO_LINKS, SCENARIOS, STANDALONE_EVENTS, Capture

CONFIG_PATH = "android_log_bench.toml"


def metrics_for(collected):
    if isinstance(collected, CollectedScenarioLink):
        return LINK_METRICS.get(collected.scenario_link, {})
    return SCENARIO_METRICS.get(type(collected), {})


def print_results(collected_results):
    for collected in collected_results:
        print(to_jsonl(collected, collected.measure(metrics_for(collected))), flush=True)
        if isinstance(collected, CollectedScenarioLink) and (unfinished := collected.unfinished_stages()):
            root = collected.stages[next(iter(collected.stages))][0]
            reasons = ", ".join(f"{stage_name}={reason}" for stage_name, reason in unfinished.items())
            print(f"끝나지 않음: {collected.scenario_link} {root.log_events()[0].fields} {reasons}", file=sys.stderr)


def main(arguments=None):
    argument_parser = argparse.ArgumentParser(prog="android_log_bench")
    argument_parser.add_argument("log_file", nargs="?", help="저장된 로그. 없으면 adb logcat을 실행해 실시간으로 처리")
    argument_parser.add_argument("--capture", choices=[mode.value for mode in CaptureMode], help="실시간 로그를 받는 방식. 설정 파일보다 우선")
    options = argument_parser.parse_args(arguments)
    try:
        config = load_config(CONFIG_PATH)
    except ValueError as error:  # TOML 문법 오류도 포함
        argument_parser.error(f"{CONFIG_PATH}: {error}")
    capture = CaptureMode(options.capture) if options.capture else config.capture

    def process_lines(raw_lines):
        log_lines = parse(raw_lines, line_counts)
        collected_results = watch(log_lines, SCENARIOS, STANDALONE_EVENTS, SCENARIO_LINKS, config.link_confirm)
        print_results(link_neighbors("shot_to_shot", Capture, collected_results))

    line_counts = Counter()
    is_disconnected = False
    try:
        if options.log_file:
            with open(options.log_file, encoding="utf-8", errors="replace") as raw_lines:
                process_lines(raw_lines)
        else:
            log_path = time.strftime("logcat-%Y%m%d-%H%M%S.log")
            with open_logcat(capture, log_path) as (raw_lines, process):
                if capture is not CaptureMode.QUEUE:
                    print(f"원본 로그: {log_path}", file=sys.stderr)
                process_lines(raw_lines)
                is_disconnected = True  # 실시간 로그는 스스로 끝나지 않으므로 여기에 오면 끊긴 것
                print(f"logcat이 끊김 (종료 코드 {process.wait()})", file=sys.stderr)
    except KeyboardInterrupt:  # 실시간 처리를 Ctrl+C로 끝내는 것은 정상
        pass
    print(f"처리한 줄 {line_counts['parsed']}, 형식이 달라 건너뛴 줄 {line_counts['skipped']}", file=sys.stderr)
    return 0 if line_counts["parsed"] and not is_disconnected else 1


if __name__ == "__main__":
    sys.exit(main())
```

```sh
# 저장된 로그
python -m android_log_bench.cli capture.log > result.jsonl

# 실시간 로그: 설정 파일의 방식으로 실행
python -m android_log_bench.cli

# 실시간 로그: 이번만 다른 방식으로 실행
python -m android_log_bench.cli --capture queue
```

결과는 표준 출력에, 끝나지 않은 `ScenarioLink`의 알림과 줄 수는 표준 오류에 쓰므로 결과 파일에 섞이지 않습니다. 처리한 줄이 하나도 없거나 실시간 처리 중 logcat이 끊기면 종료 코드 1을 반환합니다. Ctrl+C로 끝내는 것은 정상 종료입니다.

### 4.8 실시간 처리

로그가 들어오는 동안 수집, 연결, 계산을 함께 합니다. 저장된 로그도 `watch`로 처리하므로, 같은 로그와 설정이면 실시간 결과와 재분석 결과가 같습니다.

```mermaid
flowchart LR
    A["open_logcat<br/>또는 저장된 파일"] --> P[parse] --> E["Engine.feed"]
    E -->|CollectedScenario<br/>구간이 끝날 때마다| M[measure]
    E -->|StandaloneEvent<br/>로그가 찍힐 때마다| M
    E --> J["LiveLinker"]
    J -->|CollectedScenarioLink<br/>확정 기준에 이를 때마다| M
    M --> O["to_jsonl"]
```

결과가 나오는 시점은 [2장](#결과에-접근할-수-있는-시점)에 있습니다.

```python
# live.py
from collections import defaultdict

from .engine import Engine
from .link import connect_stages
from .model import LinkConfirm


class LiveLinker:
    def __init__(self, scenario_link):
        self.scenario_link = scenario_link
        self.waiting_roots = []  # 아직 확정하지 않은 root
        self.collected_by_scenario = defaultdict(list)

    def add(self, collected):
        self.collected_by_scenario[type(collected)].append(collected)
        if type(collected) is self.scenario_link.root:
            self.waiting_roots.append(collected)

    def tick(self, current_timestamp):
        def is_expired(collected):
            return current_timestamp - collected.started_at > self.scenario_link.wait_seconds

        confirmed_links = self.confirm([root for root in self.waiting_roots if is_expired(root)])
        self.waiting_roots = [root for root in self.waiting_roots if not is_expired(root)]
        # 남은 root보다 먼저 시작한 결과는 버림
        for scenario, collected_scenarios in self.collected_by_scenario.items():
            self.collected_by_scenario[scenario] = [
                collected for collected in collected_scenarios if not is_expired(collected)
            ]
        return confirmed_links

    def close(self):
        confirmed_links = self.confirm(self.waiting_roots)
        self.waiting_roots = []
        self.collected_by_scenario.clear()
        return confirmed_links

    def confirm(self, roots):
        connected_links = [connect_stages(self.scenario_link, root, self.collected_by_scenario) for root in roots]
        return [collected_link for collected_link in connected_links if collected_link]


def watch(log_lines, scenarios, standalone_events, scenario_links, confirm_by=LinkConfirm.WAIT, match_tags=False):
    engine = Engine(scenarios, standalone_events, match_tags)
    live_linkers = [LiveLinker(scenario_link) for scenario_link in scenario_links]

    def add_to_linkers(collected_scenarios):
        for collected in collected_scenarios:
            for live_linker in live_linkers:
                live_linker.add(collected)
            yield collected

    for log_line in log_lines:
        yield from add_to_linkers(engine.feed(log_line))
        for live_linker in live_linkers:
            scenario_link = live_linker.scenario_link
            if confirm_by is LinkConfirm.WAIT:
                yield from live_linker.tick(log_line.timestamp)
            elif scenario_link.closed_by and engine.search(scenario_link.closed_by, log_line) is not None:
                # 진행 중인 구간도 incomplete로 꺼내야 끝나지 않은 단계로 알릴 수 있음
                yield from add_to_linkers(engine.close(scenario_link.scenarios()))
                yield from live_linker.close()
    yield from add_to_linkers(engine.close())
    for live_linker in live_linkers:
        yield from live_linker.close()
```

#### 로그를 받는 방식

`adb logcat`의 출력을 파이프에서 바로 읽으면, 분석이 느려질 때 파이프가 차서 logcat이 막히고 심하면 연결이 끊깁니다. 그래서 중간에 버퍼를 두며, 세 방식 중 하나를 설정 파일의 `capture`로 고릅니다([4.7](#47-실행과-출력)). 어느 방식이든 `parse`에는 똑같이 로그 줄이 들어갑니다.

| `capture` | 경로 | 원본 파일 | 분석이 밀릴 때 | 적합한 경우 |
|---|---|---|---|---|
| `file` (기본) | `adb` → 파일 → 분석 | 남음 | 디스크에 쌓임 | 대부분의 경우 |
| `queue` | `adb` → 읽기 스레드 → 큐 → 분석 | 없음 | 메모리에 쌓임 | 디스크에 로그를 남길 수 없을 때 |
| `queue-file` | `adb` → 읽기 스레드 → 파일에 기록 후 큐 → 분석 | 남음 | 메모리에 쌓임 | 원본이 필요하면서 `file`의 최대 약 10ms 지연도 피해야 할 때 |

원본은 실행한 폴더에 `logcat-날짜-시각.log`로 저장되며, `cli.py`에 파일로 지정해 다시 분석할 수 있습니다.

```python
# adb.py
import queue
import subprocess
import threading
import time
from contextlib import contextmanager, nullcontext
from enum import StrEnum

LOGCAT_COMMAND = ["adb", "logcat", "-T", "1", "-v", "threadtime", "-v", "epoch"]


class CaptureMode(StrEnum):
    FILE = "file"
    QUEUE = "queue"
    QUEUE_FILE = "queue-file"


@contextmanager
def open_logcat(capture, log_path):  # (로그 줄, adb 프로세스)를 넘기고, 끝나면 adb를 종료
    if capture is CaptureMode.FILE:
        with open(log_path, "xb") as output, open(log_path, "rb") as log_file:
            process = subprocess.Popen(LOGCAT_COMMAND, stdout=output)
            try:
                yield follow(log_file, process), process
            finally:
                stop(process)
        return

    with open(log_path, "xb") if capture is CaptureMode.QUEUE_FILE else nullcontext() as output:
        with subprocess.Popen(LOGCAT_COMMAND, stdout=subprocess.PIPE) as process:
            # shortcut: 큐 크기에 제한이 없음, 분석이 계속 밀려 메모리가 부족해지면 file 방식을 사용
            lines = queue.SimpleQueue()
            reader = threading.Thread(target=read_to_queue, args=(process.stdout, lines, output))
            reader.start()
            try:
                yield read_from_queue(lines), process
            finally:
                stop(process)
                reader.join()


def stop(process):
    if process.poll() is None:
        process.terminate()
    process.wait()


def follow(log_file, process):
    partial_line = b""
    while True:
        has_ended = process.poll() is not None  # 읽기 전에 확인해야 마지막 로그를 놓치지 않음
        partial_line += log_file.readline()
        if partial_line.endswith(b"\n"):
            yield partial_line.decode("utf-8", errors="replace")
            partial_line = b""
        elif has_ended:
            return  # 잘린 마지막 줄은 버림
        else:
            time.sleep(0.01)


def read_to_queue(stream, lines, output):  # 읽기 스레드에서 실행
    end = None
    try:
        for line in stream:
            if output:
                output.write(line)
                output.flush()
            lines.put(line)
    except OSError as error:  # 디스크가 가득 찬 경우 등
        end = error
    lines.put(end)


def read_from_queue(lines):
    while isinstance(line := lines.get(), bytes):
        if line.endswith(b"\n"):  # 잘린 마지막 줄은 버림
            yield line.decode("utf-8", errors="replace")
    if line is not None:
        raise line  # 읽기 스레드의 오류를 분석 쪽에 알림
```

- **끊김:** logcat이 끊기면 이미 받은 로그를 모두 처리한 뒤 이를 알립니다. 이때 마지막 `incomplete`와 `missing`은 앱의 실패가 아니라 로그를 받지 못한 것일 수 있습니다.
- **자동 재연결 없음:** 끊긴 사이의 로그가 빠져 구간이 잘못 짝지어질 수 있으므로 다시 연결하지 않습니다.
- **한계:** 버퍼는 일시적인 지연만 흡수합니다. 평균 분석 속도가 로그 유입 속도보다 느리면 어느 방식이든 결과가 계속 늦어집니다.

#### ScenarioLink를 확정하는 기준

설정 파일의 `link_confirm`으로 고릅니다.

| `link_confirm` | 확정하는 시점 | 적합한 경우 |
|---|---|---|
| `wait` (기본) | `root`마다 `wait_seconds`가 지났을 때 | 촬영마다 결과를 이어서 보고 싶을 때 |
| `event` | `ScenarioLink.closed_by` 로그가 찍혔을 때 한꺼번에 | 카메라를 닫을 때 끝나지 않은 촬영을 확인하고 싶을 때 |

어느 기준이든 끝나지 않은 단계가 있으면 표준 오류로 알리고, 결과에도 `missing`과 `status`로 남깁니다. 다음은 촬영 8의 셔터만 찍히고 카메라가 닫힌 경우입니다.

```text
끝나지 않음: photo {'request_id': '8'} Postprocess=missing, Save=missing, Capture=incomplete
```

- **종료 로그의 순서:** `event`는 종료 로그 뒤에 끝난 단계를 연결하지 않습니다. 카메라를 닫은 뒤에도 후처리나 저장이 계속되면 정상 촬영이 끝나지 않은 것으로 나오므로, 그 작업들이 모두 끝난 뒤 찍히는 로그를 `closed_by`로 써야 합니다.
- **종료 로그가 없을 때:** `closed_by`가 없거나 찍히지 않으면 로그가 끝날 때 확정합니다. 그때까지 결과를 메모리에 모아 둡니다.
- **제한 시간:** `event`에서도 구간의 `timeout_seconds`는 그대로 적용됩니다. 넘긴 구간은 `timeout`으로 남아 종료할 때 함께 알립니다.

#### `wait_seconds` 정하기

`link_confirm`이 `wait`일 때만 씁니다. 로그를 읽는 도중에는 다음 단계의 로그가 아직 안 온 것인지, 영영 안 올 것인지 알 수 없습니다. 한 단계가 몇 번 일어나는지도 모르므로, 단계가 모두 채워져도 바로 확정하지 않고 `wait_seconds`까지 기다립니다.

- `wait_seconds`는 `root`의 start부터 **마지막 단계가 끝날 때까지** 걸리는 시간보다 길어야 합니다. 짧으면 늦게 끝난 단계가 `missing`이 되거나 빠집니다.
- 실패한 단계도 `timeout`으로 연결하려면 그 단계의 `timeout_seconds`까지 포함해야 합니다.
- 각 단계가 항상 한 번만 일어난다고 확인되면, 모두 채워졌을 때 바로 확정하도록 바꿀 수 있습니다.

## 5. 동작 예시

촬영 7(HDR)이 끝나기 전에 촬영 8이 시작되고, 무관한 로그가 섞인 입력입니다.

```text
1000.000  100  101 I CameraApp: shutter clicked req=7
1000.010  900  901 D WifiService: scan started
1000.050  200  201 D CameraHal: req=7 frame=1 iso=400 exp=10000
1000.080  200  201 D CameraHal: req=7 frame=2 iso=800 exp=20000
1000.090  100  102 D ImageReader: req=7 frame=1 w=4000
1000.100  100  101 I CameraApp: shutter clicked req=8
1000.120  300  301 D HdrEngine: hdr merge req=7
1000.150  200  201 D CameraHal: req=8 frame=3 iso=100 exp=5000
1000.200  100  101 I CameraApp: capture done req=7
1000.210  300  302 I PostProc: job start ppp=31 req=7
1000.300  100  101 I CameraApp: capture done req=8
1000.350  200  200 E CameraService: error code=5
1000.610  300  302 I PostProc: job done ppp=31
1000.620  400  401 I MediaSaver: save start ppp=31
1000.700  400  401 I MediaSaver: save done ppp=31
```

4장의 코드로 실행한 결과입니다.

| 수집 결과 | ID | 상태 | metric |
|---|---|---|---|
| `Capture` | req 7 | `ok` | `total_ms=200`, `frame_count=2` |
| `CaptureHdr` | req 7 | `ok` | `total_ms=200`, `frame_count=2`, `hdr_merge_to_end_ms=80` |
| `Capture` | req 8 | `ok` | `total_ms=200`, `frame_count=1` |
| `CameraError` (개별 이벤트) | code 5 | - | 없음 |
| `Postprocess` | ppp 31, req 7 | `ok` | `total_ms=400` |
| `Save` | ppp 31 | `ok` | `total_ms=80` |

| `CollectedScenarioLink` | 빠진 단계 | metric |
|---|---|---|
| `photo` (req 7) | 없음 | `shutter_to_saved_ms=700`, `postprocess_ms_per_frame=200` |
| `photo` (req 8) | `Postprocess`, `Save` | 모두 `None` |
| `shot_to_shot` (req 7 → 8) | 없음 | `shot_to_shot_ms=100`, `idle_ms=0` |

촬영 8은 `Capture`에만 있으므로 HDR이 아니거나 아직 분류되지 않은 촬영입니다. 빠진 단계는 실제 실패, 로그 유실, 패턴 불일치 중 하나이므로 원인을 따로 확인해야 합니다.

### 5.1 구간 수집

한 줄마다 정규식 검사와 열린 구간 찾기를 순서대로 거칩니다.

```mermaid
sequenceDiagram
    participant L as 로그
    participant E as engine
    participant C as Capture 구간
    participant H as CaptureHdr 구간
    participant O as 결과

    L->>E: shutter clicked req=7
    E->>C: 열기 (key=7)
    E->>H: 열기 (key=7)
    L->>E: WifiService 로그
    Note over E: 일치하는 정규식이 없으므로 버림
    L->>E: frame=1 iso=400 (req=7)
    E->>C: 중간 event 추가
    E->>H: 중간 event 추가
    L->>E: hdr merge req=7
    E->>H: 중간 event 추가
    L->>E: capture done req=7
    E->>C: 닫기
    C->>O: Capture(ok)
    E->>H: 닫기
    Note over H: 로그 묶음 조립, when 판정
    alt when이 참
        H->>O: CaptureHdr(ok)
    else when이 거짓
        Note over H: 결과를 내지 않음
    end
```

### 5.2 비동기 단계 연결

`ScenarioLink`는 확정 기준에 이른 뒤 `CollectedScenario`끼리 연결하므로, 단계가 서로 겹치거나 촬영이 끝난 뒤에 진행되어도 됩니다.

```mermaid
sequenceDiagram
    actor U as 사용자
    participant C as 촬영
    participant P as 후처리
    participant S as 저장
    participant J as LiveLinker

    U->>C: 셔터 (request_id=7)
    C-)P: 인계 (request_id=7, postprocess_id=31)
    U->>C: 다음 셔터 가능
    P-)S: 인계 (postprocess_id=31)
    Note over C,S: 각 단계는 독립된 CollectedScenario로 수집됨
    C->>J: Capture (request_id=7)
    P->>J: Postprocess (request_id=7, postprocess_id=31)
    S->>J: Save (postprocess_id=31)
    J->>J: request_id로 연결, postprocess_id로 연결
    Note over J: CollectedScenarioLink(photo)
```

### 5.3 구간의 상태

`ends_in_order=False`(기본)일 때의 상태입니다. `True`이면 겹쳐도 `ambiguous`가 되지 않고 각 구간이 따로 닫힙니다.

```mermaid
stateDiagram-v2
    state "열림" as opened
    state "겹침" as overlapped
    [*] --> opened: start
    opened --> ok: end
    opened --> overlapped: 같은 key의 start
    overlapped --> overlapped: start, 또는 end 수가 부족함
    overlapped --> ambiguous: end 수와 start 수가 같아짐
    opened --> timeout: 제한 시간 초과
    overlapped --> timeout: 제한 시간 초과
    opened --> incomplete: 로그 끝, 종료 이벤트
    overlapped --> incomplete: 로그 끝, 종료 이벤트
    ok --> [*]
    ambiguous --> [*]
    timeout --> [*]
    incomplete --> [*]
```

| 상태 | 의미 | metric |
|---|---|---|
| `ok` | 정상적으로 닫힘 | 계산함 |
| `ambiguous` | 겹친 구간을 구분할 수 없음. 겹친 수는 `start_count`에 남음 | 계산하지 않음 |
| `timeout` | 제한 시간 안에 end가 없음 | 계산하지 않음 |
| `incomplete` | end 전에 로그가 끝나거나 종료 이벤트가 찍힘 | 계산하지 않음 |

## 6. 설계 결정

| 결정 | 이유 |
|---|---|
| 시나리오를 YAML이 아닌 Python으로 정의 | 조건과 계산에 코드가 필요함. 비개발자가 직접 편집해야 한다면 다시 검토 |
| 한 시나리오 안의 `variants` 대신 독립된 시나리오 클래스 + `when` | 서로 영향 없이 추가하고 삭제할 수 있으며, end가 다른 경우도 표현됨. 한 촬영이 여러 시나리오에 해당할 수 있음 |
| 조건 없는 기준 시나리오(`Capture`) 유지 | 어느 종류로도 분류되지 않은 촬영과 중복 분류를 찾을 수 있음 |
| 겹치면 기본적으로 추정하지 않고 `ambiguous`로 표시. 순서가 보장되는 시나리오만 `ends_in_order`로 짝지음 | 잘못된 값이 `ok`로 통계에 섞이는 것보다 측정을 포기하는 편이 안전함 |
| `start_patterns`, `end_patterns`를 튜플로 받고, 순서는 `PatternSequence`로 구분 | "하나라도"와 "차례로 모두"는 다른 조건이라 섞이지 않게 함. 문구가 다른 로그를 한 정규식에 몰아넣지 않아도 됨 |
| `PatternSequence`의 첫 단계가 반복되면 처음 것을 유지 | 사용자가 처음 누른 순간부터 기다린 시간을 재기 위함 |
| start가 같은 시나리오 중 하나가 끝나도 나머지를 자동으로 버리지 않음 | 촬영 완료와 썸네일 표시처럼 모두 끝나야 정상인 경우와 구분할 수 없음. 하나만 일어나는 관계는 `when`으로 정의함 |
| 구간이 없는 정보를 시나리오가 아닌 `StandaloneEvent`로 분리 | 온도나 에러는 시작해서 끝나는 일이 아니므로 `end`, `status`, `start_count`가 의미 없음. `end_patterns`를 필수로 만들어 실수로 빠뜨리면 오류가 나게 함. 연결은 `started_at`과 `log_events()`로 시나리오와 같이 다룸 |
| 샷투샷을 시나리오가 아닌 이웃한 결과의 비교로 계산 | 구간 하나에 속한 값이 아니라 두 촬영 사이의 값임. 연결 결과와 같은 형식이라 metric과 출력을 그대로 재사용함 |
| 실패한 구간도 결과로 남김 | 실패가 빠지면 성능 통계가 실제보다 좋아 보임 |
| 시나리오마다 클래스를 만들고, 클래스를 정의로 객체를 수집 결과로 사용 | 이름을 문자열로 두 번 적지 않아 오타가 로그 없음으로 오해되지 않음. 이름은 시나리오가 정하고 공통 부분은 상속으로 재사용함. 대신 `MidEvent`에 Python의 descriptor가 필요함 |
| 수집과 metric을 완전히 분리 | 수집 결과는 사실이고 metric은 해석이라 바뀌는 시점이 다름. 시나리오를 고치지 않고 metric을 추가하거나 다시 계산할 수 있음 |
| 실시간 처리를 ReactiveX가 아닌 제너레이터로 구성 | 구간 구분과 연결 규칙은 어차피 직접 작성해야 하고, 로그의 시각만 기준으로 삼아 저장된 로그도 같은 코드로 처리함. 여러 기기의 로그를 합치거나 구독하는 화면이 여러 개가 되면 다시 검토 |
| 파이프라인을 `Stage` 같은 공통 클래스 없이 함수 호출로 연결 | 확장성은 단계 사이의 데이터 형식(`LogLine`, `CollectedScenario`, `CollectedScenarioLink`)과 정의의 분리에서 나옴. 새 단계는 같은 형식을 주고받는 제너레이터로 끼워 넣을 수 있고, 단계마다 입출력 타입이 달라 공통 클래스로 감싸도 순서를 자유롭게 바꿀 수 없음. 단계 구성을 코드 수정 없이 바꿔야 하면 다시 검토 |
| 실시간 로그를 받는 방식을 `file`, `queue`, `queue-file` 중에서 고르게 하고 기본은 `file` | 분석이 느려도 logcat이 막히지 않아야 함. `file`은 스레드 없이 원본을 남기고, 분석이 밀려도 메모리를 쓰지 않음 |
| 구간의 상태, 로그를 받는 방식처럼 정해진 값을 문자열이 아닌 `StrEnum`으로 선언 | 가능한 값이 한 곳에 모이고, 이름을 잘못 쓰면 바로 오류가 남. JSON과 설정 파일에서는 문자열 그대로 읽고 씀 |
| 저장된 로그와 실시간 로그를 `watch` 하나로 처리 | 저장된 로그에도 끝나지 않은 촬영이 있어 필요한 처리가 같음. 재분석 결과가 실시간 결과와 어긋나지 않음 |
| `ScenarioLink`를 바로 확정하지 않고 `wait_seconds`나 종료 이벤트까지 기다림 | 단계가 몇 번 일어날지 모르므로, 빨리 확정하면 나머지를 놓쳐 틀린 값이 나옴 |
| 기본 계산은 `CollectedScenario`에, metric 정의는 밖에 둠 | 자기 데이터만 쓰는 계산은 재사용하고, 특정 시나리오의 지식은 공통 클래스에 넣지 않음 |
| 단계를 하나의 긴 구간이 아닌 `ScenarioLink`로 연결 | 비동기 단계는 서로 겹치고 ID도 달라질 수 있음 |
| `LinkRule`의 조건을 고정 필드가 아닌 함수로 받음 | ID 이름, ID 개수, 시간 등 연결 방식이 늘어도 모델과 `connect_stages`를 고치지 않음 |
| `logcat_tags`를 기록만 하고 매칭에는 쓰지 않음 | 태그가 다른 유사 로그를 놓치지 않기 위함. 실제 로그로 검증한 뒤 `match_tags`로 켬 |
| 다른 단계의 데이터를 복사하지 않고 참조 | 원본이 하나라서 값이 어긋나지 않음 |

### 로그 묶음과 시나리오의 선택 기준

- **로그 묶음 클래스:** 항상 구간 안에서 찍히고 구간의 `key`가 함께 찍히는 로그 묶음
- **별도 시나리오 클래스 + `LinkRule`:** 구간이 끝난 뒤에도 찍히거나, 다른 ID만 있거나, 자체 소요 시간을 재야 하는 경우

## 7. 알려진 한계

- **묶인 event의 중복 출력:** 로그 묶음의 `mid_events`는 시나리오의 `mid_events`와 같은 `Event`를 참조하므로, JSONL에는 같은 로그가 두 번 나옵니다. 로그 수는 시나리오의 `mid_events`로 셉니다.
- **조건부 시나리오의 실패:** `when`의 근거 로그가 찍히기 전에 끊긴 구간과 `ambiguous` 구간은 기준 시나리오에만 남습니다.
- **일어나지 않은 시나리오의 `timeout`:** end 중 하나만 찍히는 시나리오에 `when`을 빠뜨리거나, 기준 시나리오의 `end_patterns`에 결말을 빠뜨리면 정상 촬영이 `timeout`으로 나옵니다. 자동으로 검출되지 않습니다. ([4.6](#start가-같고-end가-다른-시나리오))
- **완성되지 않은 `PatternSequence`:** start가 도중에 끊기면 결과가 나오지 않습니다. 아이콘을 눌렀는데 앱이 열리지 않은 실패를 잡으려면 그 사이를 별도 시나리오로 만듭니다. 이때 아이콘 로그만으로 카메라임을 알 수 있어야 합니다.
- **`PatternSequence`가 완성되기 전의 중간 로그:** 구간은 start의 마지막 단계에서 열리므로, 그 전에 찍힌 중간 로그는 버려집니다.
- **첫 단계의 오인:** 첫 단계의 로그가 대상을 구분하지 못하면, `within_seconds` 안에 다른 앱의 아이콘을 먼저 누른 경우 그때부터 잽니다. 가능하면 정규식에 앱 이름을 넣습니다.
- **`PatternSequence`의 제한 시간:** 구간의 `timeout_seconds`도 start의 첫 단계부터 셉니다. start의 `within_seconds`가 더 길면 구간이 열리자마자 `timeout`이 될 수 있습니다.
- **여러 종류의 start:** 시작점이 다르면 소요 시간의 의미도 다릅니다. 정규식에서 종류를 추출해 따로 집계해야 합니다.
- **`Event`에 없는 정보:** 태그, 레벨, PID/TID는 결과에 남지 않고, "E 레벨 로그 전부"처럼 레벨로 수집할 수도 없습니다. 메시지 원문은 정규식에 `(?P<message>.*)`를 넣어 남길 수 있습니다. 필요해지면 `Event`에 `LogLine`을 담되, 출력이 커지고 원문의 개인정보가 결과에 포함됩니다.
- **샷투샷 사이의 실패:** `ok`가 아닌 촬영은 건너뛰므로, 실패한 촬영의 앞뒤가 이웃으로 묶여 간격이 크게 나옵니다. 카메라를 껐다 켠 경우도 같습니다. 결과에 표시되지 않으므로 `idle_ms`와 그 사이의 실패한 `Capture`를 확인해야 합니다.
- **집계:** 전체 촬영 수는 `Capture`로만 세야 합니다. 모든 시나리오를 합하면 중복 집계됩니다.
- **ID가 없는 중간 event와 end:** `key`를 지정한 시나리오에서는 쓸 수 없습니다. 정규식에 `key`가 없으면 클래스를 만들 때 오류가 나고, 선택적으로 추출해 값이 비면 그 줄은 버려집니다.
- **end 뒤에 도착한 중간 event:** 버려집니다. 필요하면 별도 시나리오 클래스로 만들어 연결합니다.
- **반복된 중간 event:** `elapsed_ms`와 `value`는 첫 번째 것만 사용합니다.
- **로그 묶음의 같은 필드:** 여러 로그에 있으면 `MidEvent` 선언 순서상 나중 값이 남습니다. 의미가 다르면 필드 이름을 나눕니다.
- **예약된 이름:** `start`, `end`, `status`처럼 `CollectedScenario`가 이미 쓰는 이름은 필드 이름으로 쓸 수 없습니다. 쓰면 클래스를 만들 때 오류가 납니다.
- **`MidEvent` 공유:** `MidEvent`와 `MidGroup`은 필드마다 새로 만들어야 합니다. 객체 하나를 여러 필드에 쓰면 마지막 이름만 남습니다. `Pattern`과 로그 묶음 클래스는 공유해도 됩니다.
- **클래스 이름:** 클래스 이름이 JSONL의 `scenario`나 `event` 값이 되므로, 이름을 바꾸면 이전 결과와 달라집니다. 한 번에 실행하는 시나리오와 개별 이벤트는 이름이 모두 달라야 합니다.
- **metric 누락:** `SCENARIO_METRICS`에 시나리오나 개별 이벤트를 넣지 않으면 오류 없이 metric이 비어 나옵니다. 시나리오마다 실제 로그 조각으로 결과를 확인하는 테스트가 필요합니다.
- **예외:** metric 함수의 예외는 해당 metric에만 기록되지만, `when`, `match`, `build`에서 예외가 나면 전체 실행이 멈춥니다.
- **실시간에서 로그가 멈춘 경우:** 시간은 로그가 들어올 때만 흐릅니다. 로그가 끊기면 `timeout`과 `CollectedScenarioLink`가 나오지 않으므로, 필요하면 타이머에서 `tick`을 호출해야 합니다.
- **`wait`의 연결 범위:** `root`보다 먼저 시작한 단계는 확정 전에 버려집니다. 그런 단계가 있으면 `link_confirm = "event"`를 사용합니다.
- **여러 카메라:** `closed_by`는 카메라를 구분하지 않습니다. 동시에 여러 카메라를 쓰면 하나만 닫혀도 모든 촬영이 확정됩니다.
- **건너뛴 줄 수:** 실행이 끝날 때만 표시하므로, 실시간 처리 중에는 형식이 달라 결과가 비는 것을 바로 알 수 없습니다.
- **실시간 강제 종료:** Ctrl+C 등으로 중단하면 진행 중이던 구간과 확정 전의 연결은 출력되지 않습니다.
- **원본 로그 파일:** `file`과 `queue-file`의 원본은 자동으로 지우거나 나누지 않습니다. 디스크가 가득 차면 수집이 중단되고, 로그에 개인정보가 있으면 파일에도 남습니다.
- **여러 기기:** `adb`에 기기를 지정하지 않으므로, 여러 대가 연결되어 있으면 환경 변수 `ANDROID_SERIAL`로 골라야 합니다.
- **영역 추가:** `cli.py`가 카메라 정의를 직접 import하므로, 다른 영역을 추가하려면 영역별 정의를 합치거나 인자로 선택하도록 `cli.py`를 고쳐야 합니다.
- **여러 형태로 동시에 출력:** `print_results`는 JSONL만 출력하고, 결과 제너레이터는 한 번만 순회할 수 있습니다. 엑셀 등을 함께 내보내려면 결과 하나를 여러 출력 함수에 넘기도록 고쳐야 합니다.
- **시각:** `epoch`은 벽시계 기준이라 시간 동기화 때 값이 튈 수 있습니다. 정밀 측정에는 `-v monotonic`이나 로그에 찍힌 소요 시간을 사용합니다.
- **태그 미사용:** 다른 모듈이 찍은 같은 문구도 수집됩니다. `error code=`처럼 흔한 문구는 정규식을 더 구체적으로 써야 합니다.
- **시간만으로 연결:** 조건에 맞는 후보가 모두 연결되므로 연사에서는 다른 촬영의 단계가 섞일 수 있고, 결과에 추정이라는 표시도 남지 않습니다.
- **ID 재사용:** 카메라나 프로세스가 재시작되어 번호가 반복되면 `starts_within` 범위 안에서는 잘못 연결될 수 있습니다.

## 8. 실제 로그에서 확인할 것

1. **공통 ID:** 한 시나리오의 start, end, 중간 로그에 같은 ID가 찍히는가? 그 이름과 형식은 무엇인가? 없으면 연사를 구분할 수 없습니다.
2. **연결 단서:** 앞뒤 단계를 잇는 값이 별도 로그나 다음 단계의 로그 안에 있는가? ([4.5](#연결-단서의-위치)) 없으면 시간, 순서, `process_id`/`thread_id`로 추정해야 하며 결과에 추정임을 표시해야 합니다.
3. **메타데이터 위치:** 메타데이터 로그가 촬영 구간 안에서 구간의 `key`와 함께 찍히는가? 아니면 로그 묶음 대신 별도 시나리오 클래스로 만듭니다.
4. **셔터 재입력:** 이전 촬영이 끝나기 전에 셔터를 다시 누를 수 있는가?
5. **start의 고유성:** start로 쓸 로그가 촬영마다 정확히 한 번 찍히는가?
6. **logcat 태그:** 같은 문구가 어떤 태그들로 찍히는가? `match_tags`를 켜도 결과가 같은가?
7. **전체 소요 시간:** 첫 단계의 시작부터 마지막 단계의 끝까지 최대 얼마나 걸리는가? 한 단계가 여러 번 일어나는가? `wait_seconds`를 정하는 기준입니다.
8. **종료 로그:** 카메라가 닫힐 때 찍히는 로그는 무엇인가? 후처리와 저장이 모두 끝난 뒤에 찍히는가? `closed_by`를 정하는 기준입니다.
9. **처리 속도:** 실제 기기의 로그가 들어오는 속도를 따라가는가?
10. **start와 end의 종류:** 시작과 끝을 알리는 로그가 각각 몇 종류인가? 한 번의 실행에서 하나만 찍히는가, 함께 찍히는가?
11. **순서로 판정하는 로그:** 단계가 항상 같은 순서로 찍히는가? 첫 단계부터 마지막 단계까지 최대 얼마나 걸리는가? `within_seconds`를 정하는 기준입니다.
12. **온도와 CPU 정보:** logcat에 찍히는가? 얼마나 자주 찍히는가? 찍히지 않으면 `dumpsys thermalservice`나 `top`을 주기적으로 실행하는 별도 수집이 필요하며, 이 설계에는 포함되지 않습니다.
13. **샷투샷의 기준:** 샷이 찍혔다고 볼 로그는 무엇인가? 셔터와 그 로그에 공통 ID가 있는가? 항상 누른 순서대로 찍히는가?

확인 방법: 촬영 1회의 로그에서 start에 찍힌 ID 값을 검색하고, 같은 줄에 나온 다른 ID로 다시 검색하는 과정을 파일 저장 로그까지 반복합니다. 끊기는 지점이 추정 로직이나 로그 추가가 필요한 곳입니다.
