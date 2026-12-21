# Demo bản đồ 3D Đà Nẵng – Hội An (bản MVP, một file HTML)

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:executing-plans. Steps use checkbox (`- [ ]`) syntax.

**Goal:** Một file `demo/danang/index.html` hiện bản đồ nghiêng 3D với 8 điểm (7 có 3D, 1 cafe); bấm điểm di tích/danh thắng/trung tâm thương mại thì hiện mô hình 3D, bấm cafe chỉ hiện địa chỉ.

**Architecture:** Một file HTML duy nhất, mã nằm trong thẻ `<script type="module">`, thư viện nạp từ CDN (không cài npm, không bước build). Mô hình dựng bằng mã three.js. Mở trực tiếp bằng trình duyệt hoặc đăng lên GitHub Pages (chỉ cần bật Pages cho thư mục, không cần Actions).

**Tech Stack:** MapLibre GL JS, three.js, nền OpenFreeMap (`https://tiles.openfreemap.org/styles/liberty`).

**Spec:** `docs/superpowers/specs/2026-12-21-danang-3d-demo-design.md` (bản này **thu hẹp** phạm vi của spec: 8 điểm thay vì 50, bỏ bộ lọc, bỏ test tự động, bỏ cấu trúc nhiều file).

## Global Constraints

- Thành phẩm chỉ gồm `demo/danang/index.html` và `demo/danang/README.md` (vài dòng hướng dẫn chạy demo).
- Giao diện tiếng Việt; chân trang ghi nguồn "© OpenStreetMap contributors, OpenFreeMap".
- Mô hình chỉ dựng bằng mã; không dùng ảnh/mô hình tải về.
- Không đăng nhập, không bộ lọc, không AI/bộ giải trong demo.
- Cần Internet khi mở (nền bản đồ và thư viện nạp từ mạng).

## Review Focus

- Bấm cafe ngay sau điểm 3D: mô hình cũ phải biến mất.
- Bấm liên tiếp hai điểm 3D: chỉ còn một mô hình trong cảnh.
- Không tải được nền bản đồ hoặc thư viện: hiện thông báo tiếng Việt thay vì trang trắng.

## Dữ liệu 8 điểm (đặt thẳng trong HTML)

| Tên | lat | lon | Loại | Mô hình |
|---|---|---|---|---|
| Cầu Rồng | 16.0611 | 108.2278 | Danh thắng | cầu cong, rồng cam |
| Chùa Linh Ứng (Sơn Trà) | 16.1003 | 108.2779 | Danh thắng | tượng Quan Âm trắng cao + chùa |
| Chùa Cầu (Hội An) | 15.8772 | 108.3260 | Di tích | cầu gỗ mái ngói |
| Thủy Sơn (Ngũ Hành Sơn) | 16.0043 | 108.2635 | Danh thắng | năm ngọn núi |
| Bà Nà Hills (Cầu Vàng) | 15.9949 | 107.9962 | Danh thắng | lối đi cong + hai bàn tay đá |
| Vincom Plaza Đà Nẵng | 16.0714 | 108.2303 | Trung tâm thương mại | khối kính + biển đỏ |
| LindaCoffee | 16.06028 | 108.20936 | Cafe | không có (địa chỉ: 203 Đường Phan Thanh) |
| Bãi biển Mỹ Khê | 16.0756 | 108.2469 | Danh thắng | dải cát, biển, dù và dừa |

Tọa độ Chùa Cầu, Mỹ Khê, Linh Ứng đã tra OpenStreetMap ngày 21/12/2026. Kích thước và màu mô hình tự chọn (Linh Ứng và Mỹ Khê không có trong spec); địa chỉ cafe từ OpenStreetMap, chưa xác minh tại chỗ.

---

### Task 1: Khung bản đồ và một mô hình (kiểm tra cách nạp thư viện)

**Files:** Create `demo/danang/index.html`

- [ ] **Step 1: Thử nạp.** Viết trang tối thiểu: bản đồ OpenFreeMap nghiêng 60°, đặt Cầu Rồng làm tâm, một hộp three.js tại Cầu Rồng. Thư viện nạp từ CDN bằng `import` trong `<script type="module">` (three, MapLibre; dùng lớp tùy biến `type: 'custom'` của MapLibre, không cần plugin).
- [ ] **Step 2: Kiểm.** Mở bằng Edge headless (`C:\Program Files (x86)\Microsoft\Edge\Application\msedge.exe --headless --screenshot`) cả qua `file://` lẫn qua `python -m http.server`. Mong đợi: thấy hộp trên bản đồ. Nếu `file://` không chạy vì MapLibre bản 6 chỉ có ESM/worker bị chặn, đổi sang MapLibre 5.x (bản có UMD) và ghi lý do vào README; nếu vẫn lỗi thì README hướng dẫn chạy bằng `python -m http.server`.
- [ ] **Step 3: Xác nhận hướng.** Đặt hộp đỏ phía bắc, hộp xanh phía đông của Cầu Rồng, chụp ảnh, kiểm tra đúng hướng rồi xóa hai hộp.
- [ ] **Step 4: Commit** `demo/danang/index.html`.

### Task 2: 8 điểm, bảng thông tin và 7 mô hình

**Files:** Modify `demo/danang/index.html`

- [ ] **Step 1:** Thêm mảng 8 điểm theo bảng trên, vẽ chấm màu theo loại (di tích, danh thắng, trung tâm thương mại, cafe).
- [ ] **Step 2:** Viết 7 hàm dựng mô hình trả về `THREE.Group` đặt đáy ở y=0, kích thước theo spec; nút hoặc bấm điểm → `flyTo` tới điểm, thêm mô hình vào lớp, hiện bảng thông tin (tên, loại, giờ mở nếu có).
- [ ] **Step 3:** Bấm cafe: gỡ mô hình hiện có, bảng chỉ hiện tên và địa chỉ, ghi "Không có mô hình 3D".
- [ ] **Step 4:** Mô hình xoay chậm quanh trục đứng để thấy rõ khối 3D.
- [ ] **Step 5: Kiểm bằng Edge headless:** chụp ảnh sau khi bấm từng điểm (gọi qua `window.__demo.select(id)` để chụp được không cần chuột); xem 8 ảnh, đúng mô hình đúng chỗ, hai ca Review Focus đầu đúng.
- [ ] **Step 6:** Bắt lỗi nạp (nền hoặc thư viện) hiện thông báo tiếng Việt.
- [ ] **Step 7: Commit** `demo/danang/index.html`.

### Task 3: README hướng dẫn demo

**Files:** Create `demo/danang/README.md`

- [ ] **Step 1:** Viết dưới 15 dòng: cách mở (nháy đúp `index.html` hoặc lệnh `python -m http.server` nếu Task 1 yêu cầu), cần Internet, cách thao tác (bấm điểm, xoay bằng chuột phải, thu phóng), 8 điểm, điểm nào có 3D, nguồn dữ liệu, cách đăng lên GitHub Pages (Settings → Pages → nhánh + thư mục chứa `demo/danang`).
- [ ] **Step 2: Commit** `demo/danang/README.md`.
