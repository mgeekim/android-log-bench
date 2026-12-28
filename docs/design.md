# Android 로그 분석기 설계

logcat 로그에서 시나리오별 성능과 이벤트 정보를 추출해 JSON, 엑셀, 대시보드 등으로 내보내는 Python 도구의 설계 문서입니다.

> **상태:** 구현 전 설계입니다. 문서의 로그 문구, 태그, ID 이름은 모두 가상의 예시이며 실제 카메라 로그로 검증하지 않았습니다. 구현 전에 확인할 항목은 [8장](#8-실제-로그에서-확인할-것)에 있습니다.

## 1. 요구사항

| # | 요구사항 | 표현 방법 |
|---|---|---|
| R1 | 시작과 끝 로그 사이의 구간을 하나의 시나리오로 수집한다 | `Scenario(start, end)` |
| R2 | 구간 없이 로그 한 줄만으로도 하나의 정보가 된다 | `end=None`인 `Scenario` |
| R3 | 로그 간 시간 차이나 로그 안의 값으로 성능과 부가정보를 구한다 | `CollectedScenario`의 계산 메서드, `Pattern`의 named group |
| R4 | start/end가 같아도 중간 로그에 따라 다른 시나리오가 된다 | `Scenario.mid_events` + `Scenario.when` |
| R5 | 무관한 로그가 섞여 들어와도 해당 시나리오의 로그만 골라낸다 | 정규식 → `key` (logcat 태그는 선택, 기본은 사용 안 함) |
| R6 | 진행 중에 start가 다시 들어와도 틀린 값을 내지 않는다 | `key`로 분리, 불가능하면 `ambiguous` |
| R7 | start가 같은 시나리오들이 각자 수집하고 별도의 결과를 낸다 | 시나리오별로 독립된 구간 |
| R8 | 시나리오와 metric을 분리한다 | 수집 정의와 별도인 metric 정의 + `measure(metric 정의)` |
| R9 | 촬영 → 후처리 → 저장처럼 비동기로 이어지는 단계를 연결한다. ID가 다르거나 없는 경우도 표현할 수 있다 | `Flow` + `Link(match=조건 함수들)` |
| R10 | 중간 로그들을 하나의 데이터로 묶고 다른 곳에서 재사용한다 | `EventGroup` |
| R11 | 출력 형태가 여러 가지일 수 있다 | 수집 결과와 metric 값만 입력받는 출력 함수 |
| R12 | 시나리오 확장과 유지보수가 쉬워야 한다 | 정의와 엔진 분리, 새 시나리오는 정의만 추가 |
| R13 | 로그가 들어오는 동안 수집과 metric 계산을 함께 한다 | `watch` ([4.8](#48-실시간-처리)) |

## 2. 전체 구조

```mermaid
flowchart LR
    LOG[logcat 텍스트] --> P["logcat.py<br/>parse"]
    P -->|LogLine| E["engine.py<br/>run"]
    DEF["scenarios/*.py<br/>Scenario, EventGroup, Flow 정의"] -.-> E
    DEF -.-> J
    E -->|CollectedScenario| J["flow.py<br/>join"]
    E -->|CollectedScenario| C["measure"]
    J -->|CollectedFlow| C
    M["metrics/*.py<br/>metric 정의"] -.-> C
    C -->|수집 결과 + metric 값| O["outputs.py"]
    O --> X[JSON / 엑셀 / 대시보드]
```

| 요소 | 책임 |
|---|---|
| `Pattern` | 로그 한 줄에서 값 추출 |
| `Event` | `Pattern`에 일치한 로그 한 줄의 시각과 추출한 값 |
| `EventGroup` | 여러 줄을 의미 있는 데이터 하나로 조립 |
| `Scenario` | 한 단계의 시작부터 끝까지 수집 |
| `Flow` | 비동기 단계들을 `Link` 조건으로 연결 |
| `CollectedScenario` | 시나리오가 한 번 실행되어 실제로 수집된 결과. 자기 데이터로 계산하는 메서드를 가짐 |
| `CollectedFlow` | 연결된 `CollectedScenario`들을 묶은 결과 |
| metric 정의 | 어떤 metric을 어떤 값으로 계산할지 지정 |

```
android_log_bench/
  logcat.py            # 텍스트 → LogLine
  model.py             # Pattern, EventGroup, Scenario, Flow, CollectedScenario, CollectedFlow 등
  engine.py            # LogLine + Scenario → CollectedScenario
  flow.py              # CollectedScenario + Flow → CollectedFlow
  live.py              # 실시간 수집과 연결
  outputs.py           # 결과 → JSONL 등
  scenarios/camera.py  # 카메라 수집 정의
  metrics/camera.py    # 카메라 metric 정의
```

### 변경할 때 수정하는 곳

| 변경 | 수정 위치 |
|---|---|
| 새 시나리오나 단계 | `scenarios/`에 정의 추가 |
| 로그 문구 변경 | 해당 `Pattern` |
| 새 연결 조건 | `flow.py`에 조건 함수 추가, 한 번만 쓰면 정의 안에 직접 작성 |
| 새 metric | `metrics/`에 정의 추가. 필요한 로그를 아직 수집하지 않으면 시나리오에도 추가 |
| 여러 시나리오에 쓰는 새 기본 계산 | `CollectedScenario`에 메서드 추가 |
| 새 출력 형태 | `outputs.py`에 함수 추가 |
| logcat 포맷 변경 | `logcat.py` |

## 3. 클래스 다이어그램

위쪽은 사람이 작성하는 **정의**이고, `CollectedScenario`와 `CollectedFlow`는 실행할 때 만들어지는 **결과**입니다.

```mermaid
classDiagram
    class Pattern {
        +tuple logcat_tags
        +str regex
        +search(msg) dict
    }
    class EventGroup {
        +str name
        +dict mid_events
        +Callable build
        +str split_by
    }
    class Scenario {
        +str name
        +Pattern start
        +Pattern end
        +str key
        +dict mid_events
        +tuple groups
        +Callable when
        +float timeout_s
        +all_mid_events() dict
    }
    class Link {
        +str src
        +str dst
        +tuple match
    }
    class Flow {
        +str name
        +str root
        +tuple links
        +Callable when
        +float wait_s
    }
    class LogLine {
        +float ts
        +int pid
        +int tid
        +str level
        +str tag
        +str msg
    }
    class Event {
        +float ts
        +dict fields
    }
    class CollectedScenario {
        +str scenario
        +str status
        +Event start
        +Event end
        +int start_count
        +int end_count
        +dict mid_events
        +dict group_data
        +elapsed_ms(a, b) float
        +value(name, field) object
        +count(name) int
        +measure(metrics) dict
    }
    class CollectedFlow {
        +str flow
        +dict stages
        +list missing
        +measure(metrics) dict
    }

    Scenario *-- "1..*" Pattern : start, end, mid_events
    Scenario o-- "0..*" EventGroup : 재사용
    EventGroup *-- "1..*" Pattern : mid_events
    Flow *-- "1..*" Link
    Link ..> Scenario : 이름으로 참조
    CollectedScenario *-- "1..*" Event
    CollectedFlow o-- "1..*" CollectedScenario : 단계별 참조
    Scenario ..> CollectedScenario : engine.run
    Flow ..> CollectedFlow : flow.join
    LogLine ..> Event : Pattern 일치 시
```

## 4. 코드 표현

### 4.1 모델

```python
# model.py
import re
from collections.abc import Callable
from dataclasses import dataclass, field


@dataclass(frozen=True)
class Pattern:
    logcat_tags: tuple[str, ...]  # 기본은 기록용이며 run(match_tags=True)일 때만 매칭에 사용
    regex: str

    def search(self, msg: str) -> dict[str, str] | None:
        m = re.search(self.regex, msg)
        return m.groupdict() if m else None


@dataclass(frozen=True)
class EventGroup:
    name: str
    mid_events: dict[str, Pattern]
    build: Callable[[dict[str, str]], object]
    split_by: str | None = None  # 구간 안에서 여러 개로 나눌 필드 (예: frame)


@dataclass(frozen=True)
class Scenario:
    name: str
    start: Pattern
    end: Pattern | None = None  # None이면 단일 로그 이벤트
    key: str | None = None  # 겹치는 구간을 구분할 필드
    mid_events: dict[str, Pattern] = field(default_factory=dict)  # 수집할 중간 로그
    groups: tuple[EventGroup, ...] = ()
    when: Callable[["CollectedScenario"], bool] | None = None
    timeout_s: float = 10.0

    def all_mid_events(self) -> dict[str, Pattern]:
        grouped = {f"{g.name}.{n}": p for g in self.groups for n, p in g.mid_events.items()}
        return self.mid_events | grouped


@dataclass(frozen=True)
class Link:
    src: str
    dst: str
    match: tuple[Callable[["CollectedScenario", "CollectedScenario"], bool], ...]  # (src, dst)를 받는 조건, 모두 참이면 연결


@dataclass(frozen=True)
class Flow:
    name: str
    root: str
    links: tuple[Link, ...]  # 앞 단계부터 순서대로 선언
    when: Callable[["CollectedFlow"], bool] | None = None
    wait_s: float = 60.0  # 실시간에서 root의 start부터 이 시간이 지나면 확정


@dataclass(frozen=True)
class Event:  # Pattern에 일치한 로그 한 줄
    ts: float
    fields: dict[str, str]


def calculate(metrics, collected):
    values = {}
    for name, calc in metrics.items():
        try:
            values[name] = calc(collected)
        except Exception as e:  # metric 하나의 오류로 전체 수집이 멈추지 않게 함
            values[name] = {"error": repr(e)}
    return values


@dataclass
class CollectedScenario:
    scenario: str
    start: Event
    end: Event | None = None
    status: str = "open"  # ok | timeout | incomplete | ambiguous
    start_count: int = 1
    end_count: int = 0
    mid_events: dict[str, list[Event]] = field(default_factory=dict)  # 수집된 중간 로그
    group_data: dict[str, list] = field(default_factory=dict)  # EventGroup별 조립 결과

    def at(self, name):
        if name in ("start", "end"):
            event = getattr(self, name)
            return event.ts if event else None
        return self.mid_events[name][0].ts if name in self.mid_events else None

    def elapsed_ms(self, a, b):
        t0, t1 = self.at(a), self.at(b)
        return None if t0 is None or t1 is None else round((t1 - t0) * 1000, 3)

    def value(self, name, field, cast=float):
        return cast(self.mid_events[name][0].fields[field]) if name in self.mid_events else None

    def count(self, name):
        return len(self.mid_events.get(name, []))

    def measure(self, metrics):
        if self.status != "ok":
            return {}
        return calculate(metrics, self)


@dataclass
class CollectedFlow:
    flow: str
    stages: dict[str, list[CollectedScenario]]
    missing: list[str]

    def measure(self, metrics):
        if any(c.status != "ok" for stage in self.stages.values() for c in stage):
            return {}
        return calculate(metrics, self)
```

### 4.2 로그 파싱

`adb logcat -v threadtime -v epoch` 출력을 기준으로 합니다. 기본 `threadtime`에는 연도와 타임존이 없습니다.

```python
# logcat.py
import re
from dataclasses import dataclass

LINE = re.compile(
    r"\s*(?P<ts>\d+\.\d+)\s+(?P<pid>\d+)\s+(?P<tid>\d+)\s+"
    r"(?P<level>[VDIWEF])\s+(?P<tag>.*?)\s*: (?P<msg>.*)"
)


@dataclass(frozen=True)
class LogLine:
    ts: float
    pid: int
    tid: int
    level: str
    tag: str
    msg: str


def parse(lines):
    for text in lines:
        if m := LINE.match(text):  # "--------- beginning of main" 등은 건너뜀
            yield LogLine(float(m["ts"]), int(m["pid"]), int(m["tid"]), m["level"], m["tag"], m["msg"])
```

### 4.3 엔진

로그를 한 줄씩 받아 한 번만 읽으며 `(시나리오 이름, key 값)`마다 열린 구간을 따로 관리합니다. "병렬 수집"은 논리적인 의미이며 스레드를 쓰지 않습니다.

`Pattern.logcat_tags`는 기본적으로 매칭에 쓰지 않습니다. 같은 로그로 `match_tags`를 끄고 켠 결과를 비교해, 켜도 빠지는 로그가 없는지 확인한 뒤 사용 여부를 정합니다.

```python
# engine.py
from collections import defaultdict

from .model import Event, CollectedScenario


class Engine:
    def __init__(self, scenarios, match_tags=False):
        self.match_tags = match_tags
        self.opened = {}  # (시나리오 이름, key 값) -> (Scenario, CollectedScenario)
        # end가 마지막: 한 줄이 중간 event이면서 end여도 중간 event가 먼저 기록됨
        # shortcut: 모든 줄에 모든 정규식을 검사함, 느리면 match_tags를 켜고 태그별 인덱스로 교체
        self.patterns = [
            (sc, role, pat)
            for sc in scenarios
            for role, pat in [("start", sc.start), *sc.all_mid_events().items(), ("end", sc.end)]
            if pat
        ]

    def tick(self, now):
        for slot, (sc, rec) in list(self.opened.items()):
            if now - rec.start.ts > sc.timeout_s:
                del self.opened[slot]
                yield from finish(sc, rec, "timeout")

    def feed(self, line):
        yield from self.tick(line.ts)
        for sc, role, pat in self.patterns:
            if self.match_tags and line.tag not in pat.logcat_tags:
                continue
            fields = pat.search(line.msg)
            if fields is None:
                continue
            event = Event(line.ts, fields)
            slot = (sc.name, fields.get(sc.key))

            if role == "start":
                if slot in self.opened:
                    self.opened[slot][1].start_count += 1  # 닫지 않고 겹침만 기록
                elif sc.end is None:
                    yield from finish(sc, CollectedScenario(sc.name, event), "ok")
                else:
                    self.opened[slot] = (sc, CollectedScenario(sc.name, event))
            elif slot in self.opened:
                rec = self.opened[slot][1]
                if role != "end":
                    rec.mid_events.setdefault(role, []).append(event)
                    continue
                rec.end_count += 1
                if rec.end_count == rec.start_count:
                    del self.opened[slot]
                    rec.end = event
                    yield from finish(sc, rec, "ok" if rec.start_count == 1 else "ambiguous")

    def close(self):
        for sc, rec in self.opened.values():
            yield from finish(sc, rec, "incomplete")


def run(lines, scenarios, match_tags=False):
    engine = Engine(scenarios, match_tags)
    for line in lines:
        yield from engine.feed(line)
    yield from engine.close()


def finish(sc, rec, status):
    rec.status = status
    if status != "ambiguous":  # 여러 구간의 로그가 섞였으므로 조립하지 않음
        build_groups(sc, rec)
    if sc.when and (status == "ambiguous" or not sc.when(rec)):
        return
    yield rec


def build_groups(sc, rec):
    for g in sc.groups:
        buckets = defaultdict(dict)
        for name in g.mid_events:
            for e in rec.mid_events.get(f"{g.name}.{name}", []):
                buckets[e.fields.get(g.split_by)].update({k: v for k, v in e.fields.items() if v is not None})
        rec.group_data[g.name] = [g.build(f) for f in buckets.values()]
```

### 4.4 수집과 metric의 분리

수집 정의와 수집 결과는 어떤 metric이 있는지 알지 못합니다. metric 정의가 시나리오를 이름으로 참조하고, 실행 코드가 둘을 `measure`로 연결합니다.

| 질문 | 담당 |
|---|---|
| 무엇을 수집할까 | `Scenario` |
| 어떤 값이 수집됐나 | `CollectedScenario` |
| 어떤 metric을 어떤 값으로 계산할까 | metric 정의 (`metrics/*.py`) |
| 실제 계산 | `CollectedScenario`와 `CollectedFlow`의 메서드 |

- **기본 계산(`elapsed_ms`, `value`, `count`):** 어느 시나리오에나 쓸 수 있으므로 `CollectedScenario`의 메서드로 둡니다. 필요한 로그가 없으면 `elapsed_ms`와 `value`는 `None`, `count`는 0을 반환합니다.
- **특정 시나리오의 metric(`hdr_to_end_ms` 등):** metric 정의에 둡니다. 공통 클래스에 넣으면 무관한 시나리오에도 생기고, metric을 추가할 때마다 공통 클래스를 고쳐야 합니다.
- **`measure`:** 결과를 반환만 하고 객체에 저장하지 않습니다. 그래서 같은 수집 결과에 다른 metric 정의를 적용할 수 있습니다. 수집에 실패한 구간이면 빈 dict를 반환합니다. metric 함수에서 예외가 나면 그 metric만 `{"error": ...}`로 기록하고 나머지는 계속 계산합니다.

### 4.5 단계 연결

`Link`는 `src`와 `dst`의 `CollectedScenario` 한 쌍을 받아 참/거짓을 돌려주는 조건들을 갖고, **모두 참이면** 연결합니다. 엔진은 ID나 시간의 의미를 알지 못하므로 새 연결 방식은 조건 함수만 추가하면 됩니다.

| 연결 상황 | `match` |
|---|---|
| 같은 ID가 양쪽에 찍힘 | `(same_id("request_id"), starts_within(10))` |
| 같은 값이지만 필드 이름이 다름 | `(same_id("request_id", "job_id"), starts_within(10))` |
| 여러 ID가 모두 같아야 함 | `(same_id("camera_id"), same_id("request_id"))` |
| ID 없이 시간으로 추정 | `(starts_within(0.5),)` |
| 그 밖의 조건 | `(lambda s, d: ...,)` |

단계마다 ID가 달라도 **두 ID를 잇는 단서**가 로그 어딘가에 있으면 연결할 수 있습니다. 구체적인 방법은 아래 [연결 단서의 위치](#연결-단서의-위치)에 있습니다. 한 단계에서 여러 단계로 갈라지거나, 여러 `Link`가 같은 `dst`로 모여도 됩니다.

```python
# flow.py
from collections import defaultdict

from .model import CollectedFlow


def ids(rec, name):
    events = [rec.start, *(e for es in rec.mid_events.values() for e in es), rec.end]
    return {e.fields[name] for e in events if e and e.fields.get(name) is not None}


def same_id(src_field, dst_field=None):
    return lambda s, d: bool(ids(s, src_field) & ids(d, dst_field or src_field))


def starts_within(seconds):
    return lambda s, d: 0 <= d.start.ts - s.start.ts <= seconds


def link(flow, root, by_name):
    stages = {flow.root: [root]}
    # shortcut: 모든 후보를 비교함, 로그가 커져 느려지면 시간순 정렬로 후보를 줄임
    for ln in flow.links:
        found = stages.setdefault(ln.dst, [])
        found += [
            d for d in by_name[ln.dst]
            if d not in found and any(all(ok(s, d) for ok in ln.match) for s in stages[ln.src])
        ]
    cf = CollectedFlow(flow.name, stages, [name for name, recs in stages.items() if not recs])
    return None if flow.when and not flow.when(cf) else cf


def join(flow, records):
    by_name = defaultdict(list)
    for r in records:
        by_name[r.scenario].append(r)
    for root in by_name[flow.root]:
        if cf := link(flow, root, by_name):
            yield cf
```

#### 연결 과정

`join`은 로그를 읽는 중이 아니라 **모든 `CollectedScenario`가 만들어진 뒤** 연결합니다. 실시간으로 연결하는 방법은 [4.8장](#48-실시간-처리)에 있습니다. 다음 가상 로그로 과정을 따라가 봅니다. 시나리오 `a`, `a_to_b`, `b`는 아래 [연결 단서의 위치](#연결-단서의-위치)의 예시와 같습니다.

```text
1.000  1  1 I X: A begin a=1
1.200  1  1 I Y: map a=1 -> b=11
1.300  1  1 I X: A end a=1
1.400  1  1 I Z: B begin b=11
1.500  1  1 I Z: B begin b=12
1.900  1  1 I Z: B end b=11
```

**1단계: 로그 → `CollectedScenario` (`engine.run`).** 각 시나리오가 서로를 모른 채 따로 수집합니다.

| `CollectedScenario` | start | 가진 ID | 상태 |
|---|---|---|---|
| `a` | 1.0 | `a_id={1}` | `ok` |
| `a_to_b` | 1.2 | `a_id={1}`, `b_id={11}` | `ok` |
| `b` ① | 1.4 | `b_id={11}` | `ok` |
| `b` ② | 1.5 | `b_id={12}` | `incomplete` |

"가진 ID"는 `ids()`가 start, end, 중간 event(`EventGroup` 포함)에서 모은 값의 집합입니다. 그래서 단서가 구간의 어느 줄에 있든 연결 방법은 같습니다.

**2단계: `CollectedScenario` → `CollectedFlow` (`flow.join`).** `root`의 `CollectedScenario`마다 `CollectedFlow`를 하나 만들고 `links`를 선언 순서대로 처리합니다.

```python
Flow("example", root="a", links=(
    Link("a", "a_to_b", match=(same_id("a_id"), starts_within(10))),
    Link("a_to_b", "b", match=(same_id("b_id"), starts_within(10))),
))
```

| 순서 | 비교 | `same_id` | `starts_within(10)` | 결과 |
|---|---|---|---|---|
| 시작 | - | - | - | `a`를 담음 |
| 첫 번째 `Link` | `a` ↔ `a_to_b` | `{1}∩{1}` 있음 | 0.2초 | 연결 |
| 두 번째 `Link` | `a_to_b` ↔ `b` ① | `{11}∩{11}` 있음 | 0.2초 | 연결 |
| 두 번째 `Link` | `a_to_b` ↔ `b` ② | `{11}∩{12}` 없음 | - | 제외 |

```mermaid
flowchart LR
    A["a<br/>a_id=1"] -->|a_id 일치| M["a_to_b<br/>a_id=1, b_id=11"]
    M -->|b_id 일치| B1["b ①<br/>b_id=11"]
    M -.->|b_id 불일치| B2["b ②<br/>b_id=12"]
```

두 번째 `Link`는 **앞에서 연결된 `a_to_b`만** 출발점으로 삼습니다. `a`와 `b`에 공통 ID가 없어도 이어지는 이유입니다.

#### 연결 조건

- **`same_id("x")`:** 양쪽 `x` 값의 집합에 공통 값이 있으면 참입니다. 필드 이름이 다르면 `same_id("x", "y")`로 씁니다.
- **`starts_within(10)`:** 뒤 단계의 start가 앞 단계의 **start**로부터 0~10초 안이면 참입니다. ID가 재사용될 때 먼 시점의 작업과 연결되는 것을 막습니다. 앞 단계의 start보다 먼저 찍힌 로그는 연결되지 않습니다.
- **직접 작성:** `(앞 CollectedScenario, 뒤 CollectedScenario) → bool` 함수면 됩니다. 예를 들어 앞 단계가 끝난 뒤 시작한 것만 연결하려면 `lambda s, d: s.end is not None and d.start.ts >= s.end.ts`로 씁니다.

#### 연결 결과

| 상황 | 결과 |
|---|---|
| 맞는 후보가 여러 개 | 하나를 고르지 않고 모두 `stages`의 리스트에 담음 |
| 맞는 후보가 없음 | 빈 리스트가 되고 `missing`에 기록. 그 단계를 거쳐야 하는 뒤 단계도 함께 빠짐 |
| 연결된 단계 중 `ok`가 아닌 것이 있음 | 연결은 유지하고 `CollectedFlow.measure`는 빈 dict를 반환 |

#### 연결 단서의 위치

`model.py`, `engine.py`, `flow.py`는 특정 시나리오나 ID 이름을 알지 못합니다. 이름은 정의에서만 정하므로 아래 방법은 어떤 단계 사이에도 쓸 수 있습니다.

| 단서의 위치 | 표현 방법 |
|---|---|
| 두 ID를 잇는 **별도 로그** | 그 로그를 단일 로그 `Scenario`로 만들고 `Flow`의 중간 단계로 넣음 |
| 다음 단계의 **start/end 로그 안** | 해당 정규식에서 두 ID를 모두 추출 |
| 다음 단계의 **중간 로그 안** | 그 단계의 `mid_events`에 추가. 구간을 찾을 `key`도 같은 줄에 있어야 함 |
| ID가 아닌 값 (파일명, 크기 등) | 값을 named group으로 추출해 `same_id`로 비교, 변환이 필요하면 조건 함수를 직접 작성 |

```python
# 연결 예시: 이름과 로그 문구는 모두 가상
A = Scenario("a", Pattern(("X",), r"A begin a=(?P<a_id>\d+)"), Pattern(("X",), r"A end a=(?P<a_id>\d+)"), key="a_id")
D = Scenario("d", Pattern(("X",), r"D begin a=(?P<a_id>\d+)"), Pattern(("X",), r"D end a=(?P<a_id>\d+)"), key="a_id")

# 별도 로그: a_id와 b_id를 잇는 한 줄
A_TO_B = Scenario("a_to_b", Pattern(("Y",), r"map a=(?P<a_id>\d+) -> b=(?P<b_id>\d+)"))
B = Scenario("b", Pattern(("Z",), r"B begin b=(?P<b_id>\d+)"), Pattern(("Z",), r"B end b=(?P<b_id>\d+)"), key="b_id")

# 중간 로그 안의 단서: c 구간의 mid_events에서 b_id를 추출
C = Scenario(
    "c", Pattern(("Z",), r"C begin c=(?P<c_id>\d+)"), Pattern(("Z",), r"C end c=(?P<c_id>\d+)"), key="c_id",
    mid_events={"origin": Pattern(("Z",), r"C input c=(?P<c_id>\d+) from=(?P<b_id>\d+)")},
)

# 공통 뒷부분은 한 번만 정의하고, 시작 단계가 다른 Flow에서 재사용
TAIL = (
    Link("a_to_b", "b", match=(same_id("b_id"), starts_within(10))),
    Link("b", "c", match=(same_id("b_id"), starts_within(10))),
)
FLOW_A = Flow("flow_a", root="a", links=(Link("a", "a_to_b", match=(same_id("a_id"), starts_within(10))), *TAIL))
FLOW_D = Flow("flow_d", root="d", links=(Link("d", "a_to_b", match=(same_id("a_id"), starts_within(10))), *TAIL))
```

별도 로그가 중간 단계로 남으므로, 연결이 끊기면 `missing`을 보고 연결 로그가 없는지(`a_to_b`부터 빠짐) 다음 단계가 없는지(`b`부터 빠짐) 구분할 수 있습니다.

#### 연결을 정의할 때 주의할 점

- **순서:** `links`는 앞 단계부터 적습니다. 아직 나오지 않은 단계를 `src`로 쓰면 `KeyError`가 발생합니다.
- **`dst` 이름 오타:** 오류 없이 항상 `missing`이 됩니다. 연결할 `Scenario`를 `SCENARIOS`에서 빠뜨려도 마찬가지입니다.
- **너무 넓은 단서:** 카메라 번호처럼 여러 작업이 공유하는 값만으로 연결하면 무관한 작업까지 모두 연결됩니다. 작업마다 고유한 값을 씁니다.

### 4.6 카메라 정의 예시

새 시나리오를 추가할 때 작성하는 부분이며, 수집 정의와 metric 정의로 나뉩니다. `request_id`와 `ppp_id`는 설명용으로 지은 이름이며 실제 로그에는 없습니다.

```python
# scenarios/camera.py
from dataclasses import dataclass

from ..flow import same_id, starts_within
from ..model import Flow, EventGroup, Link, Pattern, Scenario


@dataclass(frozen=True)
class ImageMetadata:
    frame: int | None
    iso: int | None
    exposure_us: int | None
    width: int | None


def to_metadata(f):
    num = lambda k: int(f[k]) if k in f else None
    return ImageMetadata(num("frame"), num("iso"), num("exposure_us"), num("width"))


IMAGE_METADATA = EventGroup(
    "image_metadata",
    mid_events={
        "sensor": Pattern(("CameraHal",), r"req=(?P<request_id>\d+) frame=(?P<frame>\d+) iso=(?P<iso>\d+) exp=(?P<exposure_us>\d+)"),
        "size": Pattern(("ImageReader",), r"req=(?P<request_id>\d+) frame=(?P<frame>\d+) w=(?P<width>\d+)"),
    },
    build=to_metadata,
    split_by="frame",
)

START = Pattern(("CameraApp",), r"shutter clicked req=(?P<request_id>\d+)")
END = Pattern(("CameraApp",), r"capture done req=(?P<request_id>\d+)")
HDR = Pattern(("HdrEngine",), r"hdr merge req=(?P<request_id>\d+)")

# 조건 없는 기준 시나리오: 전체 촬영 수와 분류 누락 확인에 사용
CAPTURE = Scenario("capture", START, END, key="request_id", groups=(IMAGE_METADATA,))

# start/end는 같고 중간 로그로 구분되는 시나리오
CAPTURE_HDR = Scenario(
    "capture_hdr", START, END, key="request_id",
    mid_events={"hdr": HDR},
    groups=(IMAGE_METADATA,),
    when=lambda r: "hdr" in r.mid_events,
)

# 후처리 start가 request_id와 ppp_id를 잇는 인계 로그 역할을 함
POSTPROCESS = Scenario(
    "postprocess",
    Pattern(("PostProc",), r"job start ppp=(?P<ppp_id>\d+) req=(?P<request_id>\d+)"),
    Pattern(("PostProc",), r"job done ppp=(?P<ppp_id>\d+)"),
    key="ppp_id",
)
SAVE = Scenario(
    "save",
    Pattern(("MediaSaver",), r"save start ppp=(?P<ppp_id>\d+)"),
    Pattern(("MediaSaver",), r"save done ppp=(?P<ppp_id>\d+)"),
    key="ppp_id",
)

# 단일 로그 이벤트
ERROR = Scenario("camera_error", Pattern(("CameraService",), r"error code=(?P<code>\d+)"))

PHOTO = Flow(
    "photo",
    root="capture",
    links=(
        Link("capture", "postprocess", match=(same_id("request_id"), starts_within(10))),
        Link("postprocess", "save", match=(same_id("ppp_id"), starts_within(30))),
    ),
)

SCENARIOS = [CAPTURE, CAPTURE_HDR, POSTPROCESS, SAVE, ERROR]
FLOWS = [PHOTO]
```

```python
# metrics/camera.py
def shutter_to_saved_ms(fr):
    saves = fr.stages["save"]
    if not saves:
        return None
    return round((max(s.end.ts for s in saves) - fr.stages["capture"][0].start.ts) * 1000, 3)


def post_ms_per_frame(fr):  # capture에서 만든 ImageMetadata를 다른 단계의 계산에 재사용
    posts = fr.stages["postprocess"]
    frames = fr.stages["capture"][0].group_data["image_metadata"]
    if not posts or not frames:
        return None
    return round((posts[0].end.ts - posts[0].start.ts) * 1000 / len(frames), 3)


TOTAL = {"total_ms": lambda c: c.elapsed_ms("start", "end")}
CAPTURE = TOTAL | {"frame_count": lambda c: c.count("image_metadata.sensor")}

# 시나리오 이름 -> metric 이름 -> 계산
SCENARIO_METRICS = {
    "capture": CAPTURE,
    "capture_hdr": CAPTURE | {"hdr_to_end_ms": lambda c: c.elapsed_ms("hdr", "end")},
    "postprocess": TOTAL,
    "save": TOTAL,
}
FLOW_METRICS = {
    "photo": {"shutter_to_saved_ms": shutter_to_saved_ms, "post_ms_per_frame": post_ms_per_frame},
}
```

#### metric이 사용하는 이름

`elapsed_ms`, `value`, `count`가 받는 문자열은 대부분 클래스의 필드가 아니라 **수집을 정의할 때 붙인 이름**입니다. `"start"`와 `"end"`만 `CollectedScenario`의 실제 필드 이름입니다.

| 문자열 | 정체 | 이름을 정하는 곳 |
|---|---|---|
| `"start"`, `"end"` | `CollectedScenario`의 필드 | 모델에 고정됨 |
| `"hdr"` | `mid_events`의 키 | `Scenario.mid_events` |
| `"image_metadata.sensor"` | `mid_events`의 키 (`그룹 이름.로그 이름`) | `EventGroup.name` + `EventGroup.mid_events`의 키 |
| `"iso"` | `Event.fields`의 키 | `Pattern` 정규식의 `(?P<iso>...)` |

이름은 수집 정의에서 수집 결과로 그대로 전달되고, metric은 그 이름으로 값을 찾습니다.

```text
Scenario(mid_events={"hdr": Pattern})
    → CollectedScenario(mid_events={"hdr": [Event, ...]})
    → c.elapsed_ms("hdr", "end")  =  c.end.ts - c.mid_events["hdr"][0].ts

c.value("image_metadata.sensor", "iso", int)
    =  int(c.mid_events["image_metadata.sensor"][0].fields["iso"])
```

이름이 틀리면 다음과 같이 됩니다. 앞의 세 경우는 실제로 로그가 없었던 것과 구분되지 않습니다.

| 틀린 이름 | 결과 |
|---|---|
| `c.elapsed_ms("hrd", "end")` | `None` |
| `c.count("hrd")` | `0` |
| `c.value("hrd", "iso")` | `None` |
| `c.value("image_metadata.sensor", "isoo")` | `KeyError`. `measure`에서는 그 metric만 오류로 기록 |

#### 복잡한 metric 작성하기

metric은 성능에 한정되지 않으며, 수집 결과로 계산한 부가정보나 판정(참/거짓)도 될 수 있습니다. `measure`는 수집 결과를 받아 값을 반환하는 함수라면 무엇이든 실행하므로, 계산이 복잡해져도 구조는 바뀌지 않습니다.

| 복잡도 | 방법 |
|---|---|
| 한 줄 | lambda |
| 조건, 반복, 예외 상황이 있음 | 일반 함수(`def`) |
| 기준값만 다른 계산이 반복됨 | 함수를 만들어 주는 함수 |
| 여러 metric이 같은 중간 계산을 씀 | 공통 부분을 일반 함수로 빼서 각각 호출. metric끼리 결과를 참조하면 계산 순서를 관리해야 하므로 피함 |

```python
# 복잡한 metric 예시: 기준값은 임의로 정함
def max_frame_gap_ms(c):
    """프레임 사이의 가장 긴 간격. 프레임이 2개 미만이면 None"""
    ts = [e.ts for e in c.mid_events.get("image_metadata.sensor", [])]
    if len(ts) < 2:
        return None
    return round(max(b - a for a, b in zip(ts, ts[1:])) * 1000, 3)


def slower_than(a, b, limit_ms):
    def calc(c):
        ms = c.elapsed_ms(a, b)
        return None if ms is None else ms > limit_ms
    return calc


CAPTURE_HDR_METRICS = {
    "total_ms": lambda c: c.elapsed_ms("start", "end"),
    "max_frame_gap_ms": max_frame_gap_ms,
    "is_slow": slower_than("start", "end", 150),
    "is_hdr_slow": slower_than("hdr", "end", 50),
}
```

복잡해진 이유에 따라서는 metric 함수가 아닌 다른 곳에 두는 것이 맞습니다.

| 복잡해진 이유 | 둘 곳 |
|---|---|
| 여러 로그를 짝짓거나 타입을 변환하는 코드가 많음 | `EventGroup.build` |
| 촬영과 저장처럼 여러 단계의 데이터가 필요함 | `FLOW_METRICS` |
| 평균이나 p95처럼 여러 수집 결과가 필요함 | 출력 단계의 집계 |
| 여러 시나리오에서 같은 기본 계산을 반복함 | `CollectedScenario`의 메서드 |

분기나 반복이 있는 함수에는 테스트를 하나씩 둡니다. `CollectedScenario`를 직접 만들어 넣으면 로그 없이 테스트할 수 있습니다.

### 4.7 실행과 출력

출력 함수는 `(수집 결과, metric 값)` 쌍만 알면 됩니다. 엑셀은 시나리오별 시트와 `image_metadata` 시트를 두고 `request_id`로 연결합니다. 평균이나 p95 같은 집계도 출력 단계나 대시보드에서 계산합니다.

```python
# outputs.py
import json
from dataclasses import asdict


def to_jsonl(collected, metrics):  # 한 건을 한 줄로 출력하므로 실시간에서도 바로 쓸 수 있음
    return json.dumps(asdict(collected) | {"metrics": metrics}, ensure_ascii=False)
```

저장된 로그는 수집, 연결, 계산, 출력을 차례로 실행합니다.

```python
# 실행 예시
def metrics_for(item):
    if isinstance(item, CollectedFlow):
        return FLOW_METRICS.get(item.flow, {})
    return SCENARIO_METRICS.get(item.scenario, {})


collected = list(run(parse(lines), SCENARIOS))
flows = [cf for flow in FLOWS for cf in join(flow, collected)]
for item in [*collected, *flows]:
    print(to_jsonl(item, item.measure(metrics_for(item))))
```

### 4.8 실시간 처리

로그가 들어오는 동안 수집, 연결, 계산을 함께 합니다. 수집 정의, metric 정의, `Link` 조건은 저장된 로그와 똑같이 사용합니다.

```mermaid
flowchart LR
    A[adb logcat] --> P[parse] --> E["Engine.feed"]
    E -->|CollectedScenario<br/>구간이 끝날 때마다| M[measure]
    E --> J["LiveJoin"]
    J -->|CollectedFlow<br/>wait_s가 지날 때마다| M
    M --> O["to_jsonl"]
```

| 결과 | 나오는 시점 |
|---|---|
| `CollectedScenario`와 그 metric | 구간이 끝나는 즉시. 실패는 `timeout_s`가 지난 뒤 |
| `CollectedFlow`와 그 metric | `root`의 start로부터 `Flow.wait_s`가 지난 뒤 |

```python
# live.py
from collections import defaultdict

from .engine import Engine
from .flow import link


class LiveJoin:
    def __init__(self, flow):
        self.flow = flow
        self.waiting = []  # 아직 확정하지 않은 root
        self.by_name = defaultdict(list)

    def add(self, c):
        self.by_name[c.scenario].append(c)
        if c.scenario == self.flow.root:
            self.waiting.append(c)

    def tick(self, now):
        def old(c):
            return now - c.start.ts > self.flow.wait_s

        found = self.confirm([c for c in self.waiting if old(c)])
        self.waiting = [c for c in self.waiting if not old(c)]
        for name, cs in self.by_name.items():  # 남은 root보다 먼저 시작한 결과는 버림
            self.by_name[name] = [c for c in cs if not old(c)]
        return found

    def close(self):
        return self.confirm(self.waiting)

    def confirm(self, roots):
        return [cf for root in roots if (cf := link(self.flow, root, self.by_name))]


def watch(lines, scenarios, flows):
    engine = Engine(scenarios)
    joins = [LiveJoin(flow) for flow in flows]

    def collect(records):
        for c in records:
            for j in joins:
                j.add(c)
            yield c

    for line in lines:
        yield from collect(engine.feed(line))
        for j in joins:
            yield from j.tick(line.ts)
    yield from collect(engine.close())
    for j in joins:
        yield from j.close()
```

```python
# 실시간 실행 예시: adb logcat -T 1 -v threadtime -v epoch | python ...
for item in watch(parse(sys.stdin), SCENARIOS, FLOWS):
    print(to_jsonl(item, item.measure(metrics_for(item))), flush=True)
```

#### `wait_s` 정하기

실시간에서는 다음 단계의 로그가 아직 안 온 것인지, 영영 안 올 것인지 알 수 없습니다. 한 단계가 몇 번 일어나는지도 모르므로, 단계가 모두 채워져도 바로 확정하지 않고 `wait_s`까지 기다립니다.

- `wait_s`는 `root`의 start부터 **마지막 단계가 끝날 때까지** 걸리는 시간보다 길어야 합니다. 짧으면 늦게 끝난 단계가 `missing`이 되거나 빠집니다.
- 실패한 단계도 `timeout`으로 연결하려면 그 단계의 `timeout_s`까지 포함해야 합니다.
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

| `CollectedScenario` | ID | 상태 | metric |
|---|---|---|---|
| `capture` | req 7 | `ok` | `total_ms=200`, `frame_count=2` |
| `capture_hdr` | req 7 | `ok` | `total_ms=200`, `frame_count=2`, `hdr_to_end_ms=80` |
| `capture` | req 8 | `ok` | `total_ms=200`, `frame_count=1` |
| `camera_error` | code 5 | `ok` | 없음 |
| `postprocess` | ppp 31, req 7 | `ok` | `total_ms=400` |
| `save` | ppp 31 | `ok` | `total_ms=80` |

| `CollectedFlow` | 빠진 단계 | metric |
|---|---|---|
| `photo` (req 7) | 없음 | `shutter_to_saved_ms=700`, `post_ms_per_frame=200` |
| `photo` (req 8) | `postprocess`, `save` | 모두 `None` |

촬영 8은 `capture`에만 있으므로 HDR이 아니거나 아직 분류되지 않은 촬영입니다. 빠진 단계는 실제 실패, 로그 유실, 패턴 불일치 중 하나이므로 원인을 따로 확인해야 합니다.

### 5.1 구간 수집

한 줄마다 정규식 검사와 열린 구간 찾기를 순서대로 거칩니다.

```mermaid
sequenceDiagram
    participant L as 로그
    participant E as engine
    participant C as capture 구간
    participant H as capture_hdr 구간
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
    C->>O: CollectedScenario(capture, ok)
    E->>H: 닫기
    Note over H: EventGroup 조립, when 판정
    alt when이 참
        H->>O: CollectedScenario(capture_hdr, ok)
    else when이 거짓
        Note over H: 결과를 내지 않음
    end
```

### 5.2 비동기 단계 연결

`Flow`는 로그를 다 읽은 뒤 `CollectedScenario`끼리 연결하므로, 단계가 서로 겹치거나 촬영이 끝난 뒤에 진행되어도 됩니다.

```mermaid
sequenceDiagram
    actor U as 사용자
    participant C as 촬영
    participant P as 후처리
    participant S as 저장
    participant J as flow.join

    U->>C: 셔터 (request_id=7)
    C-)P: 인계 (request_id=7, ppp_id=31)
    U->>C: 다음 셔터 가능
    P-)S: 인계 (ppp_id=31)
    Note over C,S: 각 단계는 독립된 CollectedScenario로 수집됨
    C->>J: capture CollectedScenario (request_id=7)
    P->>J: postprocess CollectedScenario (request_id=7, ppp_id=31)
    S->>J: save CollectedScenario (ppp_id=31)
    J->>J: request_id로 연결, ppp_id로 연결
    Note over J: CollectedFlow(photo)
```

### 5.3 구간의 상태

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
    opened --> incomplete: 로그 끝
    overlapped --> incomplete: 로그 끝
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
| `incomplete` | end 전에 로그가 끝남 | 계산하지 않음 |

## 6. 설계 결정

| 결정 | 이유 |
|---|---|
| 시나리오를 YAML이 아닌 Python으로 정의 | 조건과 계산에 코드가 필요함. 비개발자가 직접 편집해야 한다면 다시 검토 |
| 한 시나리오 안의 `variants` 대신 독립된 `Scenario` + `when` | 서로 영향 없이 추가하고 삭제할 수 있으며, end가 다른 경우도 표현됨. 한 촬영이 여러 시나리오에 해당할 수 있음 |
| 조건 없는 기준 시나리오(`capture`) 유지 | 어느 종류로도 분류되지 않은 촬영과 중복 분류를 찾을 수 있음 |
| 겹치면 추정하지 않고 `ambiguous`로 표시 | 잘못된 값이 `ok`로 통계에 섞이는 것보다 측정을 포기하는 편이 안전함 |
| 실패한 구간도 결과로 남김 | 실패가 빠지면 성능 통계가 실제보다 좋아 보임 |
| 수집과 metric을 완전히 분리 | 수집 결과는 사실이고 metric은 해석이라 바뀌는 시점이 다름. 시나리오를 고치지 않고 metric을 추가하거나 다시 계산할 수 있음 |
| 실시간 처리를 ReactiveX가 아닌 제너레이터로 구성 | 구간 구분과 연결 규칙은 어차피 직접 작성해야 하고, 로그의 시각만 기준으로 삼아 저장된 로그와 같은 결과를 냄. 여러 기기의 로그를 합치거나 구독하는 화면이 여러 개가 되면 다시 검토 |
| 실시간 `Flow`는 `wait_s`까지 기다린 뒤 확정 | 단계가 몇 번 일어날지 모르므로, 빨리 확정하면 나머지를 놓쳐 틀린 값이 나옴 |
| 기본 계산은 `CollectedScenario`에, metric 정의는 밖에 둠 | 자기 데이터만 쓰는 계산은 재사용하고, 특정 시나리오의 지식은 공통 클래스에 넣지 않음 |
| 단계를 하나의 긴 구간이 아닌 `Flow`로 연결 | 비동기 단계는 서로 겹치고 ID도 달라질 수 있음 |
| `Link`의 조건을 고정 필드가 아닌 함수로 받음 | ID 이름, ID 개수, 시간 등 연결 방식이 늘어도 모델과 `join`을 고치지 않음 |
| `logcat_tags`를 기록만 하고 매칭에는 쓰지 않음 | 태그가 다른 유사 로그를 놓치지 않기 위함. 실제 로그로 검증한 뒤 `match_tags`로 켬 |
| 다른 단계의 데이터를 복사하지 않고 참조 | 원본이 하나라서 값이 어긋나지 않음 |

### EventGroup과 Scenario의 선택 기준

- **`EventGroup`:** 항상 구간 안에서 찍히고 구간의 `key`가 함께 찍히는 로그 묶음
- **별도 `Scenario` + `Link`:** 구간이 끝난 뒤에도 찍히거나, 다른 ID만 있거나, 자체 소요 시간을 재야 하는 경우

## 7. 알려진 한계

- **조건부 시나리오의 실패:** `when`의 근거 로그가 찍히기 전에 끊긴 구간과 `ambiguous` 구간은 기준 시나리오에만 남습니다.
- **집계:** 전체 촬영 수는 `capture`로만 세야 합니다. 모든 시나리오를 합하면 중복 집계됩니다.
- **ID가 없는 중간 event와 end:** `key`를 지정한 시나리오에서는 버려집니다.
- **end 뒤에 도착한 중간 event:** 버려집니다. 필요하면 별도 `Scenario`로 만들어 연결합니다.
- **반복된 중간 event:** `elapsed_ms`와 `value`는 첫 번째 것만 사용합니다.
- **EventGroup의 같은 필드:** 여러 로그에 있으면 `mid_events` 선언 순서상 나중 값이 남습니다. 의미가 다르면 필드 이름을 나눕니다.
- **예약된 이름:** `start`와 `end`는 중간 event 이름으로 쓸 수 없습니다.
- **이름 불일치:** metric 정의는 시나리오와 중간 event를 이름으로 참조합니다. 시나리오 이름이 틀리면 metric이 비고, 중간 event 이름이 틀리면 `None`이나 0이 되며 오류는 나지 않습니다 ([4.6](#metric이-사용하는-이름)). 시나리오마다 실제 로그 조각으로 결과를 확인하는 테스트가 필요합니다.
- **예외:** metric 함수의 예외는 해당 metric에만 기록되지만, `when`, `match`, `EventGroup.build`에서 예외가 나면 전체 실행이 멈춥니다.
- **실시간에서 로그가 멈춘 경우:** 시간은 로그가 들어올 때만 흐릅니다. 로그가 끊기면 `timeout`과 `CollectedFlow`가 나오지 않으므로, 필요하면 타이머에서 `tick`을 호출해야 합니다.
- **실시간 연결의 범위:** `root`보다 먼저 시작한 단계는 확정 전에 버려집니다. 그런 단계가 있으면 저장된 로그를 `join`으로 처리합니다.
- **실시간 강제 종료:** 입력이 끝나지 않고 프로세스가 중단되면 진행 중이던 구간과 확정 전의 흐름은 출력되지 않습니다.
- **시각:** `epoch`은 벽시계 기준이라 시간 동기화 때 값이 튈 수 있습니다. 정밀 측정에는 `-v monotonic`이나 로그에 찍힌 소요 시간을 사용합니다.
- **태그 미사용:** 다른 모듈이 찍은 같은 문구도 수집됩니다. `error code=`처럼 흔한 문구는 정규식을 더 구체적으로 써야 합니다.
- **시간만으로 연결:** 조건에 맞는 후보가 모두 연결되므로 연사에서는 다른 촬영의 단계가 섞일 수 있고, 결과에 추정이라는 표시도 남지 않습니다.
- **ID 재사용:** 카메라나 프로세스가 재시작되어 번호가 반복되면 `starts_within` 범위 안에서는 잘못 연결될 수 있습니다.

## 8. 실제 로그에서 확인할 것

1. **공통 ID:** 한 시나리오의 start, end, 중간 로그에 같은 ID가 찍히는가? 그 이름과 형식은 무엇인가? 없으면 연사를 구분할 수 없습니다.
2. **연결 단서:** 앞뒤 단계를 잇는 값이 별도 로그나 다음 단계의 로그 안에 있는가? ([4.5](#연결-단서의-위치)) 없으면 시간, 순서, `pid`/`tid`로 추정해야 하며 결과에 추정임을 표시해야 합니다.
3. **메타데이터 위치:** 메타데이터 로그가 촬영 구간 안에서 구간의 `key`와 함께 찍히는가? 아니면 `EventGroup` 대신 별도 `Scenario`로 만듭니다.
4. **셔터 재입력:** 이전 촬영이 끝나기 전에 셔터를 다시 누를 수 있는가?
5. **start의 고유성:** start로 쓸 로그가 촬영마다 정확히 한 번 찍히는가?
6. **logcat 태그:** 같은 문구가 어떤 태그들로 찍히는가? `match_tags`를 켜도 결과가 같은가?
7. **전체 소요 시간:** 첫 단계의 시작부터 마지막 단계의 끝까지 최대 얼마나 걸리는가? 한 단계가 여러 번 일어나는가? `wait_s`를 정하는 기준입니다.
8. **처리 속도:** 실제 기기의 로그가 들어오는 속도를 따라가는가?

확인 방법: 촬영 1회의 로그에서 start에 찍힌 ID 값을 검색하고, 같은 줄에 나온 다른 ID로 다시 검색하는 과정을 파일 저장 로그까지 반복합니다. 끊기는 지점이 추정 로직이나 로그 추가가 필요한 곳입니다.
