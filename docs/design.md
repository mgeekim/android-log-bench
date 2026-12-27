# Android 로그 분석기 설계

logcat 로그에서 시나리오별 성능과 이벤트 정보를 추출해 JSON, 엑셀, 대시보드 등으로 내보내는 Python 도구의 설계 문서입니다.

> **상태:** 구현 전 설계입니다. 문서의 로그 문구, 태그, ID 이름은 모두 가상의 예시이며 실제 카메라 로그로 검증하지 않았습니다. 구현 전에 확인할 항목은 [8장](#8-실제-로그에서-확인할-것)에 있습니다.

## 1. 요구사항

| # | 요구사항 | 표현 방법 |
|---|---|---|
| R1 | 시작과 끝 로그 사이의 구간을 하나의 시나리오로 수집한다 | `Scenario(start, end)` |
| R2 | 구간 없이 로그 한 줄만으로도 하나의 정보가 된다 | `end=None`인 `Scenario` |
| R3 | 로그 간 시간 차이나 로그 안의 값으로 성능과 부가정보를 구한다 | metric 함수, `Pattern`의 named group |
| R4 | start/end가 같아도 중간 로그에 따라 다른 시나리오가 된다 | `Scenario.marks` + `Scenario.when` |
| R5 | 무관한 로그가 섞여 들어와도 해당 시나리오의 로그만 골라낸다 | 태그 조회 → 정규식 → `key` |
| R6 | 진행 중에 start가 다시 들어와도 틀린 값을 내지 않는다 | `key`로 분리, 불가능하면 `ambiguous` |
| R7 | start가 같은 시나리오들이 각자 수집하고 별도의 결과를 낸다 | 시나리오별로 독립된 구간 |
| R8 | 시나리오와 metric을 분리한다 | `metrics: dict[이름, 함수]` |
| R9 | 촬영 → 후처리 → 저장처럼 비동기로 이어지는 단계를 ID로 연결한다 | `Flow` + `Link` |
| R10 | 중간 로그들을 하나의 데이터로 묶고 다른 곳에서 재사용한다 | `Group` |
| R11 | 출력 형태가 여러 가지일 수 있다 | `Record`/`FlowRecord`만 입력받는 출력 함수 |
| R12 | 시나리오 확장과 유지보수가 쉬워야 한다 | 정의와 엔진 분리, 새 시나리오는 정의만 추가 |

## 2. 전체 구조

```mermaid
flowchart LR
    LOG[logcat 텍스트] --> P["logcat.py<br/>parse"]
    P -->|LogLine| E["engine.py<br/>run"]
    DEF["scenarios/*.py<br/>Scenario, Group, Flow 정의"] -.-> E
    DEF -.-> J
    M["metrics.py<br/>계산 함수"] -.-> DEF
    E -->|Record| J["flow.py<br/>join"]
    E -->|Record| O["outputs.py"]
    J -->|FlowRecord| O
    O --> X[JSON / 엑셀 / 대시보드]
```

| 요소 | 책임 |
|---|---|
| `Pattern` | 로그 한 줄에서 값 추출 |
| `Group` | 여러 줄을 의미 있는 데이터 하나로 조립 |
| `Scenario` | 한 단계의 시작부터 끝까지 수집 |
| `Flow` | 비동기 단계들을 ID로 연결 |
| metric 함수 | 수집 결과로 값 하나를 계산 |

```
android_log_bench/
  logcat.py            # 텍스트 → LogLine
  model.py             # Pattern, Group, Scenario, Flow, Record 등
  engine.py            # LogLine + Scenario → Record
  flow.py              # Record + Flow → FlowRecord
  metrics.py           # 재사용 계산 함수
  outputs.py           # 결과 → JSON 등
  scenarios/camera.py  # 카메라 정의
```

### 변경할 때 수정하는 곳

| 변경 | 수정 위치 |
|---|---|
| 새 시나리오나 단계 | `scenarios/`에 정의 추가 |
| 로그 문구 변경 | 해당 `Pattern` |
| 새 계산 방식 | `metrics.py`에 함수 추가 |
| 새 출력 형태 | `outputs.py`에 함수 추가 |
| logcat 포맷 변경 | `logcat.py` |

## 3. 클래스 다이어그램

위쪽은 사람이 작성하는 **정의**이고, `Record`와 `FlowRecord`는 실행할 때 만들어지는 **결과**입니다.

```mermaid
classDiagram
    class Pattern {
        +str tag
        +str regex
        +search(msg) dict
    }
    class Group {
        +str name
        +dict marks
        +Callable build
        +str by
    }
    class Scenario {
        +str name
        +Pattern start
        +Pattern end
        +str key
        +dict marks
        +tuple groups
        +Callable when
        +dict metrics
        +float timeout_s
        +all_marks() dict
    }
    class Link {
        +str src
        +str dst
        +str on
        +float within_s
    }
    class Flow {
        +str name
        +str root
        +tuple links
        +Callable when
        +dict metrics
    }
    class LogLine {
        +float ts
        +int pid
        +int tid
        +str level
        +str tag
        +str msg
    }
    class Mark {
        +float ts
        +dict fields
    }
    class Record {
        +str scenario
        +str status
        +Mark start
        +Mark end
        +int starts
        +int ends
        +dict marks
        +dict data
        +dict metrics
    }
    class FlowRecord {
        +str flow
        +dict stages
        +list missing
        +dict metrics
    }

    Scenario *-- "1..*" Pattern : start, end, marks
    Scenario o-- "0..*" Group : 재사용
    Group *-- "1..*" Pattern : marks
    Flow *-- "1..*" Link
    Link ..> Scenario : 이름으로 참조
    Record *-- "1..*" Mark
    FlowRecord o-- "1..*" Record : 단계별 참조
    Scenario ..> Record : engine.run
    Flow ..> FlowRecord : flow.join
    LogLine ..> Mark : Pattern 일치 시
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
    tag: str
    regex: str

    def search(self, msg: str) -> dict[str, str] | None:
        m = re.search(self.regex, msg)
        return m.groupdict() if m else None


@dataclass(frozen=True)
class Group:
    name: str
    marks: dict[str, Pattern]
    build: Callable[[dict[str, str]], object]
    by: str | None = None  # 구간 안에서 여러 개로 나눌 필드 (예: frame)


@dataclass(frozen=True)
class Scenario:
    name: str
    start: Pattern
    end: Pattern | None = None  # None이면 단일 로그 이벤트
    key: str | None = None  # 겹치는 구간을 구분할 필드
    marks: dict[str, Pattern] = field(default_factory=dict)
    groups: tuple[Group, ...] = ()
    when: Callable[["Record"], bool] | None = None
    metrics: dict[str, Callable[["Record"], object]] = field(default_factory=dict)
    timeout_s: float = 10.0

    def all_marks(self) -> dict[str, Pattern]:
        grouped = {f"{g.name}.{n}": p for g in self.groups for n, p in g.marks.items()}
        return self.marks | grouped


@dataclass(frozen=True)
class Link:
    src: str
    dst: str
    on: str  # 두 단계에 공통으로 나타나는 ID 필드
    within_s: float


@dataclass(frozen=True)
class Flow:
    name: str
    root: str
    links: tuple[Link, ...]  # 앞 단계부터 순서대로 선언
    when: Callable[["FlowRecord"], bool] | None = None
    metrics: dict[str, Callable[["FlowRecord"], object]] = field(default_factory=dict)


@dataclass(frozen=True)
class Mark:
    ts: float
    fields: dict[str, str]


@dataclass
class Record:
    scenario: str
    start: Mark
    end: Mark | None = None
    status: str = "open"  # ok | timeout | incomplete | ambiguous
    starts: int = 1
    ends: int = 0
    marks: dict[str, list[Mark]] = field(default_factory=dict)
    data: dict[str, list] = field(default_factory=dict)
    metrics: dict[str, object] = field(default_factory=dict)


@dataclass
class FlowRecord:
    flow: str
    stages: dict[str, list[Record]]
    missing: list[str]
    metrics: dict[str, object] = field(default_factory=dict)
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

로그를 한 번만 읽으며 `(시나리오 이름, key 값)`마다 열린 구간을 따로 관리합니다. "병렬 수집"은 논리적인 의미이며 스레드를 쓰지 않습니다.

```python
# engine.py
from collections import defaultdict

from .model import Mark, Record


def run(lines, scenarios):
    by_tag = defaultdict(list)
    for sc in scenarios:
        # end가 마지막: 한 줄이 mark이면서 end여도 mark가 먼저 기록됨
        for role, pat in [("start", sc.start), *sc.all_marks().items(), ("end", sc.end)]:
            if pat:
                by_tag[pat.tag].append((sc, role, pat))

    opened = {}  # (시나리오 이름, key 값) -> (Scenario, Record)
    for line in lines:
        for slot, (sc, rec) in list(opened.items()):
            if line.ts - rec.start.ts > sc.timeout_s:
                del opened[slot]
                yield from finish(sc, rec, "timeout")

        for sc, role, pat in by_tag.get(line.tag, ()):
            fields = pat.search(line.msg)
            if fields is None:
                continue
            mark = Mark(line.ts, fields)
            slot = (sc.name, fields.get(sc.key))

            if role == "start":
                if slot in opened:
                    opened[slot][1].starts += 1  # 닫지 않고 겹침만 기록
                elif sc.end is None:
                    yield from finish(sc, Record(sc.name, mark), "ok")
                else:
                    opened[slot] = (sc, Record(sc.name, mark))
            elif slot in opened:
                rec = opened[slot][1]
                if role != "end":
                    rec.marks.setdefault(role, []).append(mark)
                    continue
                rec.ends += 1
                if rec.ends == rec.starts:
                    del opened[slot]
                    rec.end = mark
                    yield from finish(sc, rec, "ok" if rec.starts == 1 else "ambiguous")

    for sc, rec in opened.values():
        yield from finish(sc, rec, "incomplete")


def finish(sc, rec, status):
    rec.status = status
    if status != "ambiguous":  # 여러 구간의 로그가 섞였으므로 조립하지 않음
        build_groups(sc, rec)
    if sc.when and (status == "ambiguous" or not sc.when(rec)):
        return
    if status == "ok":
        rec.metrics = {name: calc(rec) for name, calc in sc.metrics.items()}
    yield rec


def build_groups(sc, rec):
    for g in sc.groups:
        buckets = defaultdict(dict)
        for name in g.marks:
            for m in rec.marks.get(f"{g.name}.{name}", []):
                buckets[m.fields.get(g.by)].update({k: v for k, v in m.fields.items() if v is not None})
        rec.data[g.name] = [g.build(f) for f in buckets.values()]
```

### 4.4 metric 함수

`Record`만 입력받으며 엔진과 로그 형식을 알지 못합니다. 필요한 로그가 없으면 `None`을 반환하므로 나머지 metric에는 영향을 주지 않습니다.

```python
# metrics.py
def at(r, name):
    if name in ("start", "end"):
        mark = getattr(r, name)
        return mark.ts if mark else None
    return r.marks[name][0].ts if name in r.marks else None


def elapsed_ms(a, b):
    def calc(r):
        t0, t1 = at(r, a), at(r, b)
        return None if t0 is None or t1 is None else round((t1 - t0) * 1000, 3)
    return calc


def value(mark, field, cast=float):
    return lambda r: cast(r.marks[mark][0].fields[field]) if mark in r.marks else None


def count(mark):
    return lambda r: len(r.marks.get(mark, []))
```

### 4.5 단계 연결

단계마다 ID가 달라도, **두 ID가 함께 찍히는 인계 로그**가 있으면 이을 수 있습니다.

```python
# flow.py
from collections import defaultdict

from .model import FlowRecord


def ids(rec, name):
    marks = [rec.start, *(m for ms in rec.marks.values() for m in ms), rec.end]
    return {m.fields[name] for m in marks if m and m.fields.get(name) is not None}


def join(flow, records):
    by_name = defaultdict(list)
    for r in records:
        by_name[r.scenario].append(r)

    # shortcut: 모든 후보를 비교함, 로그가 커져 느려지면 ID별 인덱스로 교체
    for root in by_name[flow.root]:
        stages = {flow.root: [root]}
        for ln in flow.links:
            stages[ln.dst] = [
                d for d in by_name[ln.dst]
                if any(
                    ids(s, ln.on) & ids(d, ln.on) and 0 <= d.start.ts - s.start.ts <= ln.within_s
                    for s in stages[ln.src]
                )
            ]
        fr = FlowRecord(flow.name, stages, [name for name, recs in stages.items() if not recs])
        if flow.when and not flow.when(fr):
            continue
        if all(r.status == "ok" for recs in stages.values() for r in recs):
            fr.metrics = {name: calc(fr) for name, calc in flow.metrics.items()}
        yield fr
```

### 4.6 카메라 정의 예시

새 시나리오를 추가할 때 작성하는 부분입니다.

```python
# scenarios/camera.py
from dataclasses import dataclass

from ..metrics import count, elapsed_ms
from ..model import Flow, Group, Link, Pattern, Scenario


@dataclass(frozen=True)
class ImageMetadata:
    frame: int | None
    iso: int | None
    exposure_us: int | None
    width: int | None


def to_metadata(f):
    num = lambda k: int(f[k]) if k in f else None
    return ImageMetadata(num("frame"), num("iso"), num("exposure_us"), num("width"))


IMAGE_METADATA = Group(
    "image_metadata",
    marks={
        "sensor": Pattern("CameraHal", r"req=(?P<request_id>\d+) frame=(?P<frame>\d+) iso=(?P<iso>\d+) exp=(?P<exposure_us>\d+)"),
        "size": Pattern("ImageReader", r"req=(?P<request_id>\d+) frame=(?P<frame>\d+) w=(?P<width>\d+)"),
    },
    build=to_metadata,
    by="frame",
)

START = Pattern("CameraApp", r"shutter clicked req=(?P<request_id>\d+)")
END = Pattern("CameraApp", r"capture done req=(?P<request_id>\d+)")
HDR = Pattern("HdrEngine", r"hdr merge req=(?P<request_id>\d+)")
COMMON = {"total_ms": elapsed_ms("start", "end"), "frame_count": count("image_metadata.sensor")}

# 조건 없는 기준 시나리오: 전체 촬영 수와 분류 누락 확인에 사용
CAPTURE = Scenario("capture", START, END, key="request_id", groups=(IMAGE_METADATA,), metrics=COMMON)

# start/end는 같고 중간 로그로 구분되는 시나리오
CAPTURE_HDR = Scenario(
    "capture_hdr", START, END, key="request_id",
    marks={"hdr": HDR},
    groups=(IMAGE_METADATA,),
    when=lambda r: "hdr" in r.marks,
    metrics=COMMON | {"hdr_to_end_ms": elapsed_ms("hdr", "end")},
)

# 후처리 start가 request_id와 ppp_id를 잇는 인계 로그 역할을 함
POSTPROCESS = Scenario(
    "postprocess",
    Pattern("PostProc", r"job start ppp=(?P<ppp_id>\d+) req=(?P<request_id>\d+)"),
    Pattern("PostProc", r"job done ppp=(?P<ppp_id>\d+)"),
    key="ppp_id", metrics={"total_ms": elapsed_ms("start", "end")},
)
SAVE = Scenario(
    "save",
    Pattern("MediaSaver", r"save start ppp=(?P<ppp_id>\d+)"),
    Pattern("MediaSaver", r"save done ppp=(?P<ppp_id>\d+)"),
    key="ppp_id", metrics={"total_ms": elapsed_ms("start", "end")},
)

# 단일 로그 이벤트
ERROR = Scenario("camera_error", Pattern("CameraService", r"error code=(?P<code>\d+)"))


def shutter_to_saved_ms(fr):
    saves = fr.stages["save"]
    if not saves:
        return None
    return round((max(s.end.ts for s in saves) - fr.stages["capture"][0].start.ts) * 1000, 3)


def post_ms_per_frame(fr):  # capture에서 만든 ImageMetadata를 다른 단계의 계산에 재사용
    posts = fr.stages["postprocess"]
    frames = fr.stages["capture"][0].data["image_metadata"]
    if not posts or not frames:
        return None
    return round((posts[0].end.ts - posts[0].start.ts) * 1000 / len(frames), 3)


PHOTO = Flow(
    "photo",
    root="capture",
    links=(
        Link("capture", "postprocess", on="request_id", within_s=10),
        Link("postprocess", "save", on="ppp_id", within_s=30),
    ),
    metrics={"shutter_to_saved_ms": shutter_to_saved_ms, "post_ms_per_frame": post_ms_per_frame},
)

SCENARIOS = [CAPTURE, CAPTURE_HDR, POSTPROCESS, SAVE, ERROR]
FLOWS = [PHOTO]
```

### 4.7 출력

출력 함수는 결과 객체만 알면 됩니다. 엑셀은 시나리오별 시트와 `image_metadata` 시트를 두고 `request_id`로 연결합니다. 평균이나 p95 같은 집계도 출력 단계나 대시보드에서 계산합니다.

```python
# outputs.py
import json
from dataclasses import asdict


def to_json(results):
    return json.dumps([asdict(r) for r in results], ensure_ascii=False, indent=2)
```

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

| `Record` | ID | 상태 | metric |
|---|---|---|---|
| `capture` | req 7 | `ok` | `total_ms=200`, `frame_count=2` |
| `capture_hdr` | req 7 | `ok` | `total_ms=200`, `frame_count=2`, `hdr_to_end_ms=80` |
| `capture` | req 8 | `ok` | `total_ms=200`, `frame_count=1` |
| `camera_error` | code 5 | `ok` | 없음 |
| `postprocess` | ppp 31, req 7 | `ok` | `total_ms=400` |
| `save` | ppp 31 | `ok` | `total_ms=80` |

| `FlowRecord` | 빠진 단계 | metric |
|---|---|---|
| `photo` (req 7) | 없음 | `shutter_to_saved_ms=700`, `post_ms_per_frame=200` |
| `photo` (req 8) | `postprocess`, `save` | 모두 `None` |

촬영 8은 `capture`에만 있으므로 HDR이 아니거나 아직 분류되지 않은 촬영입니다. 빠진 단계는 실제 실패, 로그 유실, 패턴 불일치 중 하나이므로 원인을 따로 확인해야 합니다.

### 5.1 구간 수집

한 줄마다 태그 조회, 정규식 검사, 열린 구간 찾기를 순서대로 거칩니다.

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
    Note over E: 등록되지 않은 태그이므로 버림
    L->>E: frame=1 iso=400 (req=7)
    E->>C: mark 추가
    E->>H: mark 추가
    L->>E: hdr merge req=7
    E->>H: mark 추가
    L->>E: capture done req=7
    E->>C: 닫기
    C->>O: Record(capture, ok)
    E->>H: 닫기
    Note over H: Group 조립, when 판정, metric 계산
    alt when이 참
        H->>O: Record(capture_hdr, ok)
    else when이 거짓
        Note over H: 결과를 내지 않음
    end
```

### 5.2 비동기 단계 연결

`Flow`는 로그를 다 읽은 뒤 `Record`끼리 연결하므로, 단계가 서로 겹치거나 촬영이 끝난 뒤에 진행되어도 됩니다.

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
    Note over C,S: 각 단계는 독립된 Record로 수집됨
    C->>J: capture Record (request_id=7)
    P->>J: postprocess Record (request_id=7, ppp_id=31)
    S->>J: save Record (ppp_id=31)
    J->>J: request_id로 연결, ppp_id로 연결
    Note over J: FlowRecord(photo)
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
| `ambiguous` | 겹친 구간을 구분할 수 없음. 겹친 수는 `starts`에 남음 | 계산하지 않음 |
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
| metric의 계산은 분리하되 선택은 시나리오가 함 | mark 이름에 의존하는 계산을 mark 정의와 같은 곳에서 볼 수 있음 |
| 단계를 하나의 긴 구간이 아닌 `Flow`로 연결 | 비동기 단계는 서로 겹치고 ID도 달라질 수 있음 |
| 다른 단계의 데이터를 복사하지 않고 참조 | 원본이 하나라서 값이 어긋나지 않음 |

### Group과 Scenario의 선택 기준

- **`Group`:** 항상 구간 안에서 찍히고 구간의 `key`가 함께 찍히는 로그 묶음
- **별도 `Scenario` + `Link`:** 구간이 끝난 뒤에도 찍히거나, 다른 ID만 있거나, 자체 소요 시간을 재야 하는 경우

## 7. 알려진 한계

- **조건부 시나리오의 실패:** `when`의 근거 로그가 찍히기 전에 끊긴 구간과 `ambiguous` 구간은 기준 시나리오에만 남습니다.
- **집계:** 전체 촬영 수는 `capture`로만 세야 합니다. 모든 시나리오를 합하면 중복 집계됩니다.
- **ID가 없는 mark와 end:** `key`를 지정한 시나리오에서는 버려집니다.
- **end 뒤에 도착한 mark:** 버려집니다. 필요하면 별도 `Scenario`로 만들어 연결합니다.
- **반복된 mark:** `elapsed_ms`와 `value`는 첫 번째 것만 사용합니다.
- **Group의 같은 필드:** 여러 로그에 있으면 `marks` 선언 순서상 나중 값이 남습니다. 의미가 다르면 필드 이름을 나눕니다.
- **예약된 이름:** `start`와 `end`는 mark 이름으로 쓸 수 없습니다.
- **이름 오타:** metric의 mark 이름이 틀려도 오류 없이 `None`이나 0이 됩니다. 시나리오마다 실제 로그 조각으로 결과를 확인하는 테스트가 필요합니다.
- **시각:** `epoch`은 벽시계 기준이라 시간 동기화 때 값이 튈 수 있습니다. 정밀 측정에는 `-v monotonic`이나 로그에 찍힌 소요 시간을 사용합니다.
- **ID 재사용:** 카메라나 프로세스가 재시작되어 번호가 반복되면 `within_s` 안에서는 잘못 연결될 수 있습니다.

## 8. 실제 로그에서 확인할 것

1. **공통 ID:** 촬영의 start, end, 중간 로그에 같은 `request_id`가 찍히는가? 없으면 연사를 구분할 수 없습니다.
2. **인계 로그:** `request_id`와 `ppp_id`처럼 앞뒤 단계의 ID가 함께 찍히는 로그가 있는가? 없으면 시간, 순서, `pid`/`tid`로 추정해야 하며 결과에 추정임을 표시해야 합니다.
3. **메타데이터 위치:** 메타데이터 로그가 촬영 구간 안에서 `request_id`와 함께 찍히는가? 아니면 `Group` 대신 별도 `Scenario`로 만듭니다.
4. **셔터 재입력:** 이전 촬영이 끝나기 전에 셔터를 다시 누를 수 있는가?
5. **start의 고유성:** start로 쓸 로그가 촬영마다 정확히 한 번 찍히는가?

확인 방법: 촬영 1회의 로그에서 `request_id` 값을 검색하고, 같은 줄에 나온 다른 ID로 다시 검색하는 과정을 파일 저장 로그까지 반복합니다. 끊기는 지점이 추정 로직이나 로그 추가가 필요한 곳입니다.
