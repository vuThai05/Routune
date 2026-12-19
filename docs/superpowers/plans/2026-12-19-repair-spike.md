# Repair Spike (21–27/12/2026) Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Trả lời cổng quyết định 27/12: phạt thay đổi trong CP-SAT (S) có tốt hơn lập lại toàn bộ (B3, `λ = 0`) và sửa tham lam (B4) trên 20 ca gián đoạn hay không.

**Architecture:** Thư viện Python thuần, không LLM, không web, không cơ sở dữ liệu. Dữ liệu địa điểm và di chuyển được chụp thành JSON; solver và bộ kiểm tra cùng đọc kiểu `Problem` nhưng không gọi nhau. Một script chạy 20 ca với nhiều giá trị `λ`, kiểm tra mọi kết quả rồi in PASS/FAIL.

**Tech Stack:** Python 3.11, uv, OR-Tools 9.15, pydantic 2, pytest, osmium (chỉ cho test), OSRM v6.0.0 bằng Docker.

**Spec:** [docs/PRD.md](../../PRD.md), mục 6, 7, 8, 9 và 11. Plan này chỉ phủ tuần 21–27/12; LangGraph, API, website, giải thích vô nghiệm (F7) và baseline LLM có plan riêng sau cổng quyết định.

## Global Constraints

- Không viết mã cho vùng phát thải thấp, ô tô, hoặc địa bàn ngoài Hà Nội.
- Thời gian là số nguyên phút tính từ 00:00 của ngày; tiền là số nguyên VND. Làm tròn **lên** thời gian di chuyển.
- Mặc định: 2 người, xe máy, 08:00–21:00, lái ≤ 240 phút/ngày, lái liên tục ≤ 90 phút, không đi trong mưa lớn.
- Tối đa 4 điểm tham quan mỗi ngày (nhịp độ vừa), tính cả phần đã đi.
- Bữa trưa bắt đầu 11:00–13:30; bữa tối bắt đầu 17:30–20:00.
- Cộng 10 phút gửi xe khi đến mỗi điểm, không tính là thời gian lái. Không cộng khi về điểm cuối ngày.
- Mức phạt thay đổi: bỏ 10, chuyển ngày 5, đảo một cặp 3, lệch giờ 1 cho mỗi 15 phút (làm tròn lên), thêm 2.
- `verifier.py` chỉ import kiểu dữ liệu từ `model.py`. Nó tự tính khung giờ mở cửa và phần đã qua từ dữ liệu thô, không gọi `open_windows`, `frozen` hay `keepable`, để lỗi trong các hàm đó không bị che.
- Chỉ ghi "tối ưu" khi trạng thái là `OPTIMAL`. `UNKNOWN` không phải là vô nghiệm.
- Hằng số tạm thời, phải hiệu chỉnh sau tuần này: hệ số thời gian 1,4; nhiên liệu 500 VND/km cho mỗi xe; một xe cho hai người; nhân 1,3 khi chấp nhận đi mưa.

## Review Focus

1. Sự cố xảy ra khi đang thăm một điểm: điểm đó được giữ nguyên, phần còn lại bắt đầu sau khi thăm xong (Task 4).
2. Mục đã chốt bị đóng cửa: trả vô nghiệm, không âm thầm bỏ hoặc dời mục (Task 4).
3. Trễ đến mức không kịp về trước giờ kết thúc: trả vô nghiệm, không lỗi chương trình (Task 4).
4. OSRM không tìm được đường giữa hai điểm (`null`): cặp đó bị cấm, không thành 0 phút (Task 2).
5. Địa điểm nghỉ theo thứ hoặc nghỉ lễ rơi vào ngày thứ 2 của chuyến đi: tính theo ngày thật, không theo số thứ tự ngày (Task 1).

## File Structure

| File | Trách nhiệm |
|---|---|
| `backend/pyproject.toml` | Gói `routune`, phụ thuộc |
| `backend/src/routune/model.py` | Kiểu dữ liệu, đọc địa điểm, dựng `Problem` |
| `backend/src/routune/travel.py` | Chụp ma trận và tuyến OSRM; tuyến nào cắt khu vực |
| `backend/src/routune/verifier.py` | Kiểm tra độc lập |
| `backend/src/routune/solver.py` | Mô hình CP-SAT cho cả lập và sửa |
| `backend/src/routune/greedy.py` | Baseline B4, sửa tham lam |
| `backend/src/routune/disruptions.py` | Áp sự cố lên `Problem` |
| `backend/src/routune/metrics.py` | Độ ổn định và điểm sở thích |
| `osrm/motorbike.lua`, `osrm/prepare.sh`, `docker-compose.yml` | Định tuyến xe máy |
| `data/spike/{places,travel,cases}.json` | Bản chụp dữ liệu và 20 ca |
| `backend/bench/spike.py` | Chạy so sánh và in cổng quyết định |
| `docs/research/2026-12-27-ket-qua-spike.md` | Kết quả |

`.gitignore`: `.venv/`, `__pycache__/`, `osrm/data/`.

---

### Task 1: Kiểu dữ liệu và bộ kiểm tra

**Files:**
- Create: `.gitignore`, `backend/pyproject.toml`, `backend/src/routune/{__init__,model,verifier}.py`, `backend/tests/conftest.py`
- Test: `backend/tests/{test_model,test_verifier}.py`

**Interfaces — Produces:**

```python
# model.py — pydantic BaseModel, frozen=True; khoảng thời gian là (start, end), nửa mở
BASE = "base"
Window = tuple[int, int]
class Place:   id: str; name: str; lat: float; lon: float; kind: Literal["sight", "food"]
               tags: list[str]; hours: dict[int, list[Window]]   # 0 = thứ Hai; thiếu khóa = đóng cửa
               closed_dates: list[date]; ticket_vnd: int; spend_vnd: int
               visit_min: int   # validator: >= 15
               indoor: bool; sources: list[HttpUrl]; verified_on: date
class Rain:    day: int; window: Window; places: frozenset[str]; arcs: frozenset[tuple[str, str]]
class Stop:    place_id: str; start: int; end: int; depart: int; locked: bool = False
class DayPlan: depart: int | None; stops: list[Stop]; back: int | None   # None khi ngày trống
class Plan:    days: list[DayPlan]
class Now:     day: int; minute: int
class Problem:
    start_date: date; days: int   # 1..3
    places: dict[str, Place]; drive_min: dict[tuple[str, str], int]; km: dict[tuple[str, str], float]
    people: int = 2; day_start: int = 480; day_end: int = 1260; budget_vnd: int | None = None
    max_drive_min: int = 240; max_leg_min: int = 90; ride_in_rain: bool = False; meals: bool = True; max_sights: int = 4
    must: frozenset[str] = frozenset(); avoid: frozenset[str] = frozenset()
    weights: dict[str, int] = {}; closures: list[tuple[str, int, Window]] = []; rain: list[Rain] = []
    previous: Plan | None = None; now: Now | None = None
    past_drive_min: int = 0   # phút đã lái trong now.day, chốt trước khi áp sự cố
def open_windows(p: Problem, place_id: str, day: int) -> list[Window]   # giờ theo ngày thật, trừ closures
def pref(p: Problem, place_id: str) -> int          # max(weights.get(tag, 1) for tag in tags), cả quán ăn
def frozen(p: Problem) -> list[list[Stop]]          # theo ngày: day < now.day, hoặc start < now.minute trong now.day
# verifier.py
class Violation: code: str; detail: str
def verify(p: Problem, plan: Plan) -> list[Violation]
```

`drive_min` không có khóa nghĩa là không có đường. Mọi điểm dừng dài ≥ 15 phút nên đều là nghỉ; vì vậy giới hạn lái liên tục tương đương với mỗi chặng ≤ `max_leg_min`.

Mã lỗi: `UNKNOWN_PLACE, DUPLICATE, OVERLAP, NO_ROUTE, TRAVEL, CLOSED, DAY_HOURS, BUDGET, DRIVE_DAY, DRIVE_LEG, MEAL, MUST, AVOID, LOCKED, PAST_CHANGED, RAIN_PLACE, RAIN_LEG, PACE`.

Quy tắc mà tên gọi chưa nói rõ:
- Quán ăn chỉ được dùng cho bữa ăn. Khi `meals`, mỗi ngày có đúng một bữa trưa và một bữa tối; khi sửa, miễn bữa nào mà `now.minute` đã qua giờ bắt đầu muộn nhất và chưa ăn. Khi không `meals`, không dùng quán ăn.
- Chi phí = người × (vé + chi tiêu) + ceil(người/2) × 500 × km, gồm cả chặng về.
- Điểm ngoài trời không được giao với mưa trong khoảng từ lúc đến đến `depart`. Lúc đến = `depart` trước + thời gian lái + 10.
- Khi `ride_in_rain`, chặng giao với mưa dài `ceil(1.3 × drive_min)`; nếu không thì là `RAIN_LEG`.
- `LOCKED`: mục chốt trong `previous` phải giữ ngày và `start`. `PAST_CHANGED`: mục trong `frozen` phải giữ ngày, `start`, `end` và thứ tự; riêng `depart` của mục cuối được đổi. Không có `depart` mới nào trước `now.minute`. Không áp `TRAVEL`, `NO_ROUTE`, `CLOSED`, `RAIN_*`, `DRIVE_LEG` cho mục và chặng đã qua; giờ lái của chúng lấy từ `past_drive_min`.

- [ ] **Step 1:** Tạo dự án bằng `uv init --lib --python 3.11 backend --name routune`, rồi trong `backend` chạy `uv add ortools==9.15.6755 pydantic` và `uv add --dev pytest osmium`.
- [ ] **Step 2: Viết fixture và test.** `conftest.py` có `toy()` trả `Problem` một ngày, thứ Hai 04/01/2027: điểm `A` (trong nhà), `B` và `C` (ngoài trời) thăm 60 phút, mở 08:00–17:00; quán `L` mở 10:00–14:00 và `D` mở 17:00–21:00, ăn 60 phút. Mọi cặp 20 phút, 10 km; vé 50.000, ăn 100.000 mỗi người. `good_plan()`: về gốc lúc 18:50 theo lịch A 08:30–09:30, B 10:00–11:00, L 11:30–12:30, C 13:00–14:00, D 17:30–18:30.

```python
def codes(p, plan): return {v.code for v in verify(p, plan)}

def test_good_plan_passes(toy, good_plan): assert verify(toy, good_plan) == []

def test_hours_follow_calendar_not_day_index(toy):
    p = with_hours(toy, "A", {0: [(480, 1020)]}, days=2)      # chỉ mở thứ Hai
    assert open_windows(p, "A", 0) == [(480, 1020)] and open_windows(p, "A", 1) == []

def test_holiday_closes_place(toy):
    assert open_windows(with_closed_date(toy, "A", date(2027, 1, 4)), "A", 0) == []

def test_closure_splits_window(toy):
    p = toy.model_copy(update={"closures": [("A", 0, (600, 660))]})
    assert open_windows(p, "A", 0) == [(480, 600), (660, 1020)]
```

Thêm `test_verifier_reports(code, problem, plan)` dạng parametrize: mỗi mã trong 18 mã có một cách làm hỏng `good_plan` hoặc `toy`, và assert `code in codes(...)`. Thêm ca ngân sách đúng biên: tổng là `2 × (3 × 50_000 + 2 × 100_000) + 6 × 10 × 500 = 730_000`; `budget_vnd=730_000` đạt, `729_999` báo `BUDGET`.

- [ ] **Step 3:** Chạy `uv run pytest -q` trong `backend`. Kỳ vọng: FAIL do thiếu `routune.model`.
- [ ] **Step 4:** Viết `model.py` và `verifier.py` theo Interfaces. `verify` gom mọi vi phạm, không dừng ở lỗi đầu.
- [ ] **Step 5:** Chạy lại. Kỳ vọng: PASS toàn bộ.
- [ ] **Step 6:** Commit `feat: add plan model and independent verifier`.

### Task 2: OSRM xe máy và bản chụp di chuyển

**Files:**
- Create: `osrm/motorbike.lua`, `osrm/prepare.sh`, `docker-compose.yml`, `backend/src/routune/travel.py`
- Test: `backend/tests/test_travel.py`, `backend/tests/test_osrm_motorbike.py`

**Interfaces — Produces:**

```python
class Region:  lat: float; lon: float; radius_km: float
class Travel:  drive_min: dict[tuple[str, str], int]; km: dict[tuple[str, str], float]
               lines: dict[tuple[str, str], list[tuple[float, float]]]   # (lat, lon)
def parse_table(ids: list[str], body: dict, factor: float = 1.4) -> tuple[dict, dict]
def snapshot(points: dict[str, tuple[float, float]], url: str, out: Path) -> None
def load(path: Path) -> Travel      # khóa JSON dạng "a|b"
def arcs_crossing(t: Travel, r: Region) -> frozenset[tuple[str, str]]
def within(lat: float, lon: float, r: Region) -> bool
```

- [ ] **Step 1: Viết test thuần**

```python
def test_unreachable_pair_is_absent_not_zero():
    body = {"durations": [[0, None], [600, 0]], "distances": [[0, None], [5000, 0]]}
    drive, km = parse_table(["a", "b"], body)
    assert ("a", "b") not in drive and drive["b", "a"] == 14 and km["b", "a"] == 5.0

def test_long_segment_crossing_region_is_detected():     # hai đỉnh đều nằm ngoài
    t = Travel(drive_min={("a", "b"): 10}, km={("a", "b"): 10.0}, lines={("a", "b"): [(21.0, 105.7), (21.0, 105.9)]})
    assert arcs_crossing(t, Region(lat=21.0, lon=105.8, radius_km=1)) == {("a", "b")}
```

- [ ] **Step 2:** Viết `travel.py`. `snapshot` gọi `/table` một lần với `annotations=duration,distance`, rồi `/route` với `overview=full&geometries=geojson` cho từng cặp. Dùng `urllib.request`; lỗi HTTP thì dừng, không ghi file dở. Tính khoảng cách điểm–đoạn trên mặt phẳng cục bộ. Chạy test: PASS.
- [ ] **Step 3: Viết `osrm/motorbike.lua`.** Bọc `car.lua` có sẵn trong image, không chép lại:

```lua
local car = require('car')   -- cùng thư mục /opt trong image
local base_setup, base_way = car.setup, car.process_way
local MAX_KMH = 50

function car.setup()
  local p = base_setup()
  p.access_tags_hierarchy = Sequence { 'motorcycle', 'motor_vehicle', 'vehicle', 'access' }
  p.restrictions = Sequence { 'motorcycle', 'motor_vehicle', 'vehicle' }
  p.access_tag_whitelist['motorcycle'] = true
  p.vehicle_width, p.vehicle_length, p.vehicle_weight = 0.9, 2.0, 200
  p.speeds.highway.trunk, p.speeds.highway.primary, p.speeds.highway.secondary = 50, 45, 40
  p.speeds.highway.tertiary = 35
  return p
end

function car.process_way(profile, way, result, relations)
  local h = way:get_value_by_key('highway')
  -- chặn cả khi OSM gắn motorcycle=yes
  if h == 'motorway' or h == 'motorway_link' or way:get_value_by_key('motorroad') == 'yes' then return end
  base_way(profile, way, result, relations)
  -- thẻ maxspeed có thể đẩy tốc độ vượt bảng trên
  for _, d in ipairs({ 'forward', 'backward' }) do
    local s = result[d .. '_speed']
    if s and s > MAX_KMH then
      result[d .. '_rate'] = result[d .. '_rate'] * MAX_KMH / s
      result[d .. '_speed'] = MAX_KMH
    end
  end
end

return car
```

- [ ] **Step 4: Viết `osrm/prepare.sh` và `docker-compose.yml`.** Image `ghcr.io/project-osrm/osrm-backend:v6.0.0`. Script tải `https://download.geofabrik.de/asia/vietnam-latest.osm.pbf` (khoảng 336 MB) vào `osrm/data/` nếu chưa có, rồi chạy `osrm-extract -p /opt/motorbike.lua`, `osrm-partition`, `osrm-customize`, với `motorbike.lua` mount vào `/opt/motorbike.lua`. Đặt `MSYS_NO_PATHCONV=1` để Git Bash không đổi đường dẫn. Compose chạy `osrm-routed --algorithm mld --max-table-size 200`, cổng `127.0.0.1:5000:5000`.
- [ ] **Step 5: Viết test đường cấm** (`test_osrm_motorbike.py`, bỏ qua khi cổng 5000 không mở). Dùng `osmium` đọc chính file pbf, lấy các cặp nút liên tiếp thuộc way `motorway`, `motorway_link`, `motorroad=yes`, hoặc có `highway` và `motorcycle=no`. Gọi `/route?annotations=nodes` cho các cặp: Hồ Gươm (21.0287,105.8522) đi Nội Bài (21.2187,105.8042), Ba Vì (21.0800,105.3640), Chùa Hương (20.6180,105.7460), Sóc Sơn (21.2900,105.8300), Bát Tràng (20.9760,105.9130), và chiều ngược lại.

```python
assert route["code"] == "Ok"
assert not {frozenset(p) for p in pairwise(nodes)} & blocked_pairs
assert route["distance"] / route["duration"] * 3.6 <= 50
```

- [ ] **Step 6:** Chạy `bash osrm/prepare.sh && docker compose up -d osrm`, rồi `uv run pytest -q`. Kỳ vọng: PASS, không có test bị bỏ qua. Nếu thiếu bộ nhớ khi extract (Docker hiện có khoảng 7,6 GB), dừng lại và báo; không tự đổi cấu hình Docker.
- [ ] **Step 7:** Commit `feat: add motorbike routing and travel snapshot`.

### Task 3: Lập kế hoạch bằng CP-SAT

**Files:**
- Create: `backend/src/routune/solver.py`
- Test: `backend/tests/test_solver_plan.py`

**Interfaces**
- Consumes: `Problem`, `Plan`, `open_windows`, `pref`, `frozen` (Task 1).
- Produces:

```python
class Result: status: Literal["OPTIMAL", "FEASIBLE", "INFEASIBLE", "UNKNOWN"]
              plan: Plan | None; objective: int | None; seconds: float
def solve(p: Problem, lam: int = 0, time_limit: float = 10.0) -> Result
```

**Mô hình:**
- Với mỗi ngày: `AddCircuit` trên nút gốc và ứng viên; vòng tự thân nghĩa là không ghé. Vòng tự thân ở gốc nghĩa là ngày trống. Mỗi điểm được ghé tối đa một lần trong cả chuyến.
- Chỉ tạo cung khi cặp có trong `drive_min` và ≤ `max_leg_min`.
- Biến cho mỗi (ngày, điểm): `arrive ≤ start`, `end = start + visit_min`, `depart ≥ end`. Cung i→j: `arrive_j = depart_i + drive + 10`. Ràng buộc `start`/`end` nằm gọn trong một khung của `open_windows`, chọn bằng biến bool.
- Mưa: với mỗi cung bị ảnh hưởng, chọn "xong trước" hoặc "đi sau"; nếu `ride_in_rain` thêm lựa chọn thứ ba với thời gian × 1,3. Điểm ngoài trời: `[arrive, depart]` nằm hẳn trước hoặc sau cửa sổ mưa.
- Các giới hạn còn lại theo đúng quy tắc ở Task 1.
- Mục tiêu: `maximize 100·Σpref − 2·phút lái − phút chờ − λ·thay đổi`. Phút chờ là `(start − arrive) + (depart − end)`, tính mọi điểm.
- Tham số: `random_seed=0`, `num_workers=8`, `max_time_in_seconds=time_limit`.

- [ ] **Step 1: Viết test**

```python
def test_solver_output_passes_verifier(toy):
    r = solve(toy); assert r.status == "OPTIMAL" and verify(toy, r.plan) == []
    assert ids(r.plan) == {"A", "B", "C", "L", "D"}

def test_prefers_weighted_place_when_budget_allows_one(toy):     # chỉ đủ tiền cho một điểm tham quan
    p = toy.model_copy(update={"budget_vnd": 560_000, "weights": {"nature": 3, "museum": 1}})
    assert ids(solve(p).plan) == {"B", "L", "D"}

def test_impossible_budget_is_infeasible(toy):
    r = solve(toy.model_copy(update={"budget_vnd": 1})); assert r.status == "INFEASIBLE" and r.plan is None

def test_waits_out_rain_instead_of_riding(toy):
    p = with_rain_everywhere(toy, (840, 960)); r = solve(p)
    assert r.plan is not None and verify(p, r.plan) == []

def test_timeout_is_not_reported_as_infeasible(toy):
    assert solve(toy, time_limit=1e-6).status != "INFEASIBLE"
```

`toy` phải gắn nhãn `museum` cho A, `nature` cho B và `craft` cho C. Thêm `test_random_problems_agree_with_verifier`: 30 bài toán sinh với `random.Random(seed)`, 6–8 điểm, 1–2 ngày; mọi kế hoạch trả về phải có `verify == []`, và ít nhất 15 bài phải có kế hoạch.

- [ ] **Step 2:** Chạy test. Kỳ vọng: FAIL do thiếu `routune.solver`.
- [ ] **Step 3:** Viết `solve`. Ánh xạ trạng thái CP-SAT thẳng sang `Result.status`; `MODEL_INVALID` ném `RuntimeError`.
- [ ] **Step 4:** Chạy test. Kỳ vọng: PASS.
- [ ] **Step 5:** Commit `feat: plan itineraries with CP-SAT`.

### Task 4: Sự cố, sửa kế hoạch và chỉ số

**Files:**
- Create: `backend/src/routune/{disruptions,metrics,greedy}.py`
- Modify: `backend/src/routune/solver.py`, `backend/src/routune/model.py`
- Test: `backend/tests/{test_repair,test_metrics,test_greedy}.py`

**Interfaces — Produces:**

```python
# disruptions.py — union phân biệt bằng trường `type`
class HeavyRain:    type: "rain"; day: int; window: Window; region: Region
class Closed:       type: "closed"; place_id: str; day: int; window: Window
class Late:         type: "late"; minutes: int
class BadRoad:      type: "road"; region: Region; blocked: bool     # False -> thời gian × 2
class ChangeOfMind: type: "change"; weights: dict[str, int] = {}; must: list[str] = []; avoid: list[str] = []
def apply(p: Problem, plan: Plan, now: Now, events: list[Disruption], travel: Travel) -> Problem
# model.py (solver và metrics cùng dùng)
def keepable(p: Problem) -> set[str]     # mục cũ chưa qua, vẫn ghé được riêng lẻ trong NGÀY CŨ
# metrics.py
class Stability: kept: int; keepable: int; order_distance: float; mean_shift_min: float
def stability(p: Problem, new: Plan) -> Stability      # bỏ các mục đã chốt khỏi kept và keepable
def pref_score(p: Problem, plan: Plan) -> int      # bỏ các mục frozen
# greedy.py — không import solver.py
def repair_greedy(p: Problem) -> Result      # Result chuyển vào model.py; status là FEASIBLE hoặc UNKNOWN
```

**B4 (`repair_greedy`)**, tất định: (1) bỏ mục không chốt, không thuộc `keepable`; (2) giữ thứ tự cũ, tính lại giờ sớm nhất nhưng không sớm hơn giờ cũ; (3) còn vi phạm thì bỏ mục không chốt có `pref` thấp nhất, hòa thì bỏ mục muộn hơn, rồi thử lại; (4) thiếu bữa thì chèn quán hợp lệ làm tăng thời gian lái ít nhất; (5) lần lượt chèn điểm có `pref` cao nhất vào vị trí hợp lệ làm tăng thời gian lái ít nhất, đến khi không chèn được. Dùng `verify` để thử tính hợp lệ. Không tìm được thì trả `UNKNOWN`, vì tham lam không chứng minh được vô nghiệm.

**Ngữ nghĩa sửa:**
- `apply` đặt `previous`, `now` và `past_drive_min` (tính bằng `drive_min` trước sự cố), không đổi `p` gốc. `Late` cộng `minutes` vào `now.minute`.
- Mục trong `frozen` không vào mô hình. Phần còn lại của `now.day` xuất phát từ mục frozen cuối (hoặc gốc), sớm nhất lúc `max(now.minute, end của mục đó)`. Trừ chi phí và giờ lái đã dùng. `must` và bữa ăn đã xong được tính là thỏa.
- `avoid` mới của người dùng làm mục cũ không còn thuộc `keepable`. Mục đã chốt mà cũng nằm trong `avoid` cho kết quả vô nghiệm.
- Thay đổi chỉ tính trên `keepable`: bỏ 10, khác ngày 5; nếu cùng ngày thì cộng đảo cặp 3 và lệch giờ. Thêm mục: `2 × max(0, số mục mới − số mục cũ không còn keepable)`.
- `order_distance` là Levenshtein chuẩn hóa theo ngày rồi lấy trung bình, trên các mục được giữ đúng ngày. `mean_shift_min` là 0 khi không giữ mục nào.

- [ ] **Step 1: Viết test.** Hàm phụ `repair(p, plan, now, *events, lam=20)` trả `(problem, Result)`. Mọi test có kế hoạch đều assert `verify(problem, result.plan) == []`.

```python
def test_no_event_keeps_everything(toy, good_plan):
    q, r = repair(toy, good_plan, Now(day=0, minute=480), lam=80)
    s = stability(q, r.plan); assert s.kept == s.keepable == 5 and s.order_distance == 0

def test_visit_in_progress_is_kept(toy, good_plan):          # đang ở B
    _, r = repair(toy, good_plan, Now(day=0, minute=630), Closed(place_id="C", day=0, window=(0, 1440)))
    b = stop(r.plan, "B"); assert (b.start, b.end) == (600, 660) and b.depart >= 660
    assert "C" not in ids(r.plan)

def test_locked_closed_place_is_infeasible(toy, good_plan):
    _, r = repair(toy, lock(good_plan, "C"), Now(day=0, minute=630), Closed(place_id="C", day=0, window=(0, 1440)))
    assert r.status == "INFEASIBLE"

def test_too_late_to_get_home_is_infeasible(toy, good_plan):
    _, r = repair(toy, good_plan, Now(day=0, minute=660), Late(minutes=600)); assert r.status == "INFEASIBLE"

def test_closed_place_leaves_denominator(toy, good_plan):
    q, _ = repair(toy, good_plan, Now(day=0, minute=480), Closed(place_id="C", day=0, window=(0, 1440)))
    assert "C" not in keepable(q)
```

Thêm `test_blocked_road_behind_us_is_ignored`: đang ở B, đường A→B bị cấm, kế hoạch sửa vẫn hợp lệ. Thêm một test cho mỗi sự cố còn lại: mưa loại điểm ngoài trời trong vùng nhưng không loại điểm ngoài vùng; `BadRoad(blocked=True)` xóa cung, `False` nhân đôi; `ChangeOfMind(avoid=["B"])` bỏ B. Test `λ`: trên cùng ca, mức thay đổi tại `lam=80` không lớn hơn tại `lam=0` khi cả hai đều `OPTIMAL`. Trong `test_metrics.py`, tính tay một ca giữ 3/4 mục, đảo một cặp, lệch 0, 15 và 30 phút: `mean_shift_min == 15`.

- [ ] **Step 2:** Chạy test. Kỳ vọng: FAIL do thiếu module.
Trong `test_greedy.py`: ca C đóng cửa trả kế hoạch `verify == []`, không có C và giữ A, B, L, D; mục chốt bị đóng cửa trả `UNKNOWN`; gọi hai lần cho cùng kết quả.

- [ ] **Step 3:** Viết `disruptions.py`, `metrics.py`, `greedy.py`, rồi thêm phần frozen và phạt thay đổi vào `solver.py`.
- [ ] **Step 4:** Chạy toàn bộ test. Kỳ vọng: PASS.
- [ ] **Step 5:** Commit `feat: repair plans with change penalties`.

### Task 5: 25 địa điểm thật

**Files:** Create `data/spike/places.json`, `data/spike/travel.json`; Test: `backend/tests/test_spike_data.py`

Gốc: Hồ Gươm (21.0287, 105.8522). Danh sách dự kiến:
- **17 điểm tham quan:** Văn Miếu, Hoàng thành Thăng Long, Nhà tù Hỏa Lò, Bảo tàng Dân tộc học, Bảo tàng Phụ nữ, Bảo tàng Lịch sử Quốc gia, Chùa Trấn Quốc, Làng gốm Bát Tràng, Làng lụa Vạn Phúc, Thành Cổ Loa, Làng cổ Đường Lâm, Thành cổ Sơn Tây, Vườn quốc gia Ba Vì, Chùa Thầy, Chùa Tây Phương, Đền Sóc, Chùa Hương.
- **8 quán ăn:** 4 ở nội thành, 2 ở Sơn Tây – Ba Vì, 1 ở Sóc Sơn, 1 ở Mỹ Đức.

- [ ] **Step 1: Viết test:** đúng 25 mục, 17 `sight` và 8 `food`; ID không trùng; tọa độ trong 20.53–21.39°N, 105.28–106.03°E; mỗi mục có ít nhất một nguồn và `verified_on`; mọi mục đi được từ và về gốc trong `travel.json`.
- [ ] **Step 2:** Thu thập dữ liệu từ trang chính thức hoặc cơ quan quản lý trước, báo chí sau. Không chép từ Google Maps. Mục thiếu nguồn cho giờ mở cửa thì thay bằng điểm khác cùng khu vực, không đoán.
- [ ] **Step 3: Chủ đề tài kiểm tra** bảng 25 dòng (tên, giờ, giá, nguồn) và xác nhận. Đây là bước của người, không tự đánh dấu hoàn thành.
- [ ] **Step 4:** Chạy `snapshot` để tạo `travel.json`. Chạy test: PASS.
- [ ] **Step 5:** Commit `data: add 25 verified spike places`.

### Task 6: 20 ca và cổng quyết định

**Files:** Create `data/spike/cases.json`, `backend/bench/spike.py`, `docs/research/2026-12-27-ket-qua-spike.md`; Test: `backend/tests/test_spike_bench.py`

**Interfaces — Produces:**

```python
class Case: id: str; trip: str; now: Now; locked: list[str]; events: list[Disruption]
class Row:  case_id: str; system: Literal["solver", "greedy"]; lam: int | None; status: str; seconds: float; kept: int; keepable: int
            order_distance: float; mean_shift_min: float; pref: int; violations: int
class Gate: vs_replan: bool; vs_greedy: bool; lam: int | None; reasons: list[str]
def gate(rows: list[Row]) -> Gate
```

- 4 chuyến gốc: 1 ngày nội thành; 1 ngày Sơn Tây – Ba Vì; 2 ngày; 3 ngày. Kế hoạch ban đầu được giải một lần với `lam=0`, kiểm tra, rồi dùng chung cho mọi `λ`.
- 20 ca: 3 ca cho mỗi loại sự cố, 5 ca kết hợp. Ít nhất 5 ca có mục chốt. Sự cố phải chạm vào phần chưa qua của kế hoạch; test xác nhận kế hoạch cũ vi phạm ít nhất một ràng buộc, trừ loại `change` chỉ đổi trọng số.
- `λ ∈ {0, 1, 5, 10, 20, 40, 80}`. `λ = 1` cho biết bao nhiêu lợi ích chỉ đến từ việc phá hòa giữa các lời giải ngang nhau.

**Cổng 1, so với B3:** chỉ tính ca thành công ở cả `λ` đang xét và `λ = 0`. Đạt khi tồn tại `λ > 0` thỏa mọi điều kiện:
1. Số ca có kế hoạch không ít hơn `λ = 0`, và không có vi phạm nào.
2. Tỷ lệ giữ (`Σkept / Σkeepable`) cao hơn `λ = 0` ít nhất 10 điểm phần trăm.
3. Tổng điểm sở thích giảm không quá 10%.
4. P95 thời gian giải ≤ 10 giây, và ít nhất 80% ca là `OPTIMAL` hoặc `INFEASIBLE`.

**Cổng 2, so với B4:** với `λ` được chọn ở cổng 1, đạt khi S sửa được nhiều hơn ít nhất 2 ca; **hoặc** trên các ca cả hai cùng thành công, điểm sở thích của S cao hơn ít nhất 5% và tỷ lệ giữ không thấp hơn quá 5 điểm phần trăm. Không đạt thì đề tài vẫn tiếp tục nhưng đổi trọng tâm theo PRD mục 11.

Chạy với `time_limit=30`. Nếu đặt giới hạn 10 giây, điều kiện P95 ≤ 10 giây sẽ luôn đạt và không chứng minh được gì. Nếu nhiều `λ` đạt, chọn giá trị có tỷ lệ giữ cao nhất, hòa thì lấy `λ` nhỏ hơn.

- [ ] **Step 1: Viết test cho `gate`** bằng `Row` dựng tay: một ca đạt; bốn ca trượt cổng 1, mỗi ca do đúng một điều kiện; biên đúng 10 điểm phần trăm là đạt. Với cổng 2: một ca đạt nhờ số ca sửa được, một ca đạt nhờ điểm sở thích, một ca trượt.
- [ ] **Step 2:** Chạy test. Kỳ vọng: FAIL do thiếu `gate`.
- [ ] **Step 3:** Viết `spike.py`, chạy tuần tự để thời gian đo không bị nhiễu, ghi CSV vào `data/spike/results.csv` và in bảng theo `λ`. Chạy test: PASS.
- [ ] **Step 4:** Viết 20 ca **trước khi** xem kết quả so sánh. Sau đó không sửa ca để đạt cổng; ca lỗi thời thì ghi lý do sửa.
- [ ] **Step 5:** Chạy `uv run python bench/spike.py` khi máy không chạy việc nặng khác.
- [ ] **Step 6:** Viết kết quả: bảng theo `λ` và B4, từng ca trượt, số ca mà giới hạn lái thật sự chặt, và kết luận ĐẠT/KHÔNG ĐẠT. Ghi rõ `λ` được chọn trên chính 20 ca này nên con số lạc quan hơn tập kiểm thử.
- [ ] **Step 7:** Commit `bench: report repair spike gate`.
- [ ] **Step 8:** Báo chủ đề tài. Nếu không đạt cổng 1, dừng; không bắt đầu website hay agent. Nếu chỉ trượt cổng 2, hỏi chủ đề tài về việc đổi trọng tâm.

---

## Phủ yêu cầu

| PRD | Task |
|---|---|
| Mục 6, ràng buộc cứng và mềm | 1, 3 |
| Mục 7, solver và bộ kiểm tra độc lập | 1, 3 |
| Mục 8, hàm phạt và 5 sự cố | 4 |
| Mục 9, dữ liệu và profile xe máy | 2, 5 |
| Mục 10–11, B3, B4 và cổng quyết định | 6 |
| F1–F5, F7–F9, F12–F16, B1, B2, giải lại với toàn bộ địa điểm, benchmark chính thức | Ngoài tuần này |
