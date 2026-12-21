# Demo Đà Nẵng – Hội An: bản đồ phẳng + xem 3D khi chọn địa điểm (MVP, một file HTML)

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:executing-plans. Steps use checkbox (`- [ ]`) syntax.

**Goal:** Một file `demo/danang/index.html` có header hai mục (Bản đồ, Gợi ý AI). Bản đồ phẳng; chọn địa điểm thì hiện lớp nổi có mô hình 3D xoay được (di tích, danh thắng, trung tâm thương mại) hoặc địa chỉ và hình minh họa (cafe).

**Architecture:** Một file HTML, mã trong `<script type="module">`, thư viện từ CDN (MapLibre 5.24.2, three 0.170.0), không npm/build. Mô hình dựng bằng mã three.js, hiển thị trong một khung xem 3D riêng (canvas riêng, không tự xoay, kéo chuột để xoay, cuộn để thu phóng), không gắn lên bản đồ. Lớp nổi thông tin dùng chung cho cả hai trang.

**Tech Stack:** MapLibre GL JS, three.js, nền OpenFreeMap (`https://tiles.openfreemap.org/styles/liberty`).

**Spec:** `docs/superpowers/specs/2026-12-21-danang-3d-demo-design.md` (bản này thay đổi và thu hẹp spec: bản đồ phẳng, 8 điểm, thêm trang Gợi ý AI giả lập, không có test tự động).

## Global Constraints

- Thành phẩm: `demo/danang/index.html` và `demo/danang/README.md` (vài dòng).
- Giao diện tiếng Việt; chân trang ghi "© OpenStreetMap contributors, OpenFreeMap".
- Mô hình và hình minh họa cafe vẽ bằng mã (three.js, SVG); không dùng ảnh tải về.
- "AI" chỉ là gợi ý mẫu giả lập (khớp từ khóa), ghi rõ trên giao diện; không gọi LLM, không đăng nhập, không bộ giải.
- Cần Internet khi mở. Mở trực tiếp bằng `file://` đã kiểm chạy được (Edge).

## Review Focus

- Chọn cafe ngay sau điểm 3D: không còn mô hình, khung xem dừng chạy.
- Chọn liên tiếp hai điểm 3D: khung xem chỉ có một mô hình.
- Câu gợi ý không khớp từ khóa nào: hiện thông báo tiếng Việt thay vì danh sách rỗng.
- Quay lại tab Bản đồ sau khi ở trang AI: bản đồ vẫn vẽ đúng kích thước.
- Không tải được thư viện hoặc nền: thông báo tiếng Việt, không trang trắng.

## Dữ liệu 8 điểm

| Tên | lat | lon | Loại | 3D |
|---|---|---|---|---|
| Cầu Rồng | 16.0611 | 108.2278 | Danh thắng | cầu cong, rồng cam |
| Chùa Linh Ứng (Sơn Trà) | 16.1003 | 108.2779 | Danh thắng | tượng Quan Âm + chính điện |
| Chùa Cầu (Hội An) | 15.8772 | 108.3260 | Di tích | cầu gỗ mái ngói |
| Thủy Sơn (Ngũ Hành Sơn) | 16.0043 | 108.2635 | Danh thắng | năm ngọn núi |
| Bà Nà Hills (Cầu Vàng) | 15.9949 | 107.9962 | Danh thắng | lối đi cong + hai bàn tay đá |
| Vincom Plaza Đà Nẵng | 16.0714 | 108.2303 | Trung tâm thương mại | khối kính + biển đỏ |
| Bãi biển Mỹ Khê | 16.0756 | 108.2469 | Danh thắng | cát, biển, dù, dừa |
| LindaCoffee | 16.06028 | 108.20936 | Cafe | không có; địa chỉ 203 Đường Phan Thanh |

Tọa độ Chùa Cầu, Mỹ Khê, Linh Ứng tra OpenStreetMap ngày 21/12/2026; địa chỉ cafe từ OpenStreetMap, chưa xác minh tại chỗ; kích thước và màu mô hình tự chọn.

---

### Task 1: bản đồ phẳng, tìm kiếm, lớp thông tin, khung xem 3D

**Files:** Modify `demo/danang/index.html`

- [ ] **Step 1:** Header có hai nút điều hướng (Bản đồ, Gợi ý AI). Trang Bản đồ: MapLibre phẳng (pitch 0, tắt xoay/nghiêng) đầy vùng dưới header, `fitBounds` ôm cả 8 điểm, chấm màu theo loại.
- [ ] **Step 2:** Lớp nổi tìm kiếm (thu gọn được): ô nhập lọc theo tên, loại, địa chỉ (bỏ dấu); bấm kết quả hoặc chấm → `select(id)`.
- [ ] **Step 3:** Lớp nổi thông tin (thu gọn/đóng được, dùng chung cho hai trang): tên, loại, giờ mở nếu có. Có mô hình → khung xem 3D (canvas riêng, kéo xoay, cuộn thu phóng, camera vừa khung theo hộp bao). Cafe → địa chỉ + SVG ly cà phê.
- [ ] **Step 4:** Chụp ảnh bằng Edge (script ở thư mục tạm, không đưa vào repo) cho 7 điểm 3D và cafe; kiểm Review Focus mục 1, 2, 5 qua `window.__demo`.
- [ ] **Step 5: Commit** `demo/danang/index.html`.

### Task 2: trang Gợi ý AI giả lập

**Files:** Modify `demo/danang/index.html`

- [ ] **Step 1:** Trang Gợi ý AI: ô nhập, nút "Gợi ý", 4 câu mẫu bấm sẵn, nhãn "Gợi ý mẫu (giả lập, chưa gọi AI thật)". Mỗi địa điểm có danh sách từ khóa (bỏ dấu); điểm khớp = số từ khóa nằm trong câu; hiện tối đa 4 thẻ có điểm > 0 (tên, loại, mô tả ngắn, nút "Xem 3D" hoặc "Xem địa chỉ"). Không khớp → thông báo tiếng Việt.
- [ ] **Step 2:** Bấm thẻ mở lớp thông tin; lớp này có nút "Xem trên bản đồ" (chỉ hiện khi đang ở trang AI) → chuyển sang tab Bản đồ, `map.resize()`, bay tới điểm.
- [ ] **Step 3:** Kiểm bằng Edge: câu mẫu ra đúng thẻ; câu vô nghĩa ra thông báo; "Xem trên bản đồ" đúng; Review Focus mục 3, 4.
- [ ] **Step 4: Commit** `demo/danang/index.html`.

### Task 3: tab Lịch trình với tình huống mẫu (thời tiết, sự cố, thay đổi tự phát)

**Files:** Modify `demo/danang/index.html`

- [ ] **Step 1:** 4 lịch gốc để chọn (Biển và thắng cảnh; Bà Nà Hills cả ngày; Mua sắm và cà phê; Di sản và biển), mỗi lịch có điểm áp dụng riêng cho tình huống đóng cửa, kẹt xe, ở lại lâu. Lịch gốc đầu tiên một ngày (5 điểm: Linh Ứng, Mỹ Khê, Ngũ Hành Sơn, Chùa Cầu, Cầu Rồng; xuất phát 08:00; nghỉ ăn 60 phút từ 11:30; kết thúc trước 18:00). Dữ liệu mẫu: thời lượng, giờ mở cửa, trong nhà hay ngoài trời; thời gian di chuyển ước tính từ khoảng cách đường chim bay x 1,4 và 30 km/h.
- [ ] **Step 2:** 7 tình huống bấm chồng được: Mưa lớn 13:00–17:00, Nắng nóng 11:00–14:00 (thời tiết); Ngũ Hành Sơn tạm đóng cửa, Kẹt xe thêm 45 phút đi Hội An (sự cố bên ngoài); Dậy muộn 1 giờ, Ở lại Mỹ Khê thêm 60 phút, Về sớm lúc 15:00 (thay đổi tự phát). Không gọi dịch vụ thời tiết.
- [ ] **Step 3:** Sửa lịch từng phần: mục vi phạm (đóng cửa, ngoài giờ, trùng khung giờ xấu, quá giờ kết thúc) chọn cách rẻ nhất trong dời giờ (1 mỗi 15 phút), thay bằng điểm trong nhà (5), bỏ (10); mục đã khóa không bị đổi, nếu vi phạm thì báo xung đột. Hiện nhãn Giữ nguyên / Dời giờ / Thay bằng / Bỏ, lý do, tổng mức thay đổi; vẽ tuyến lên bản đồ. Nút "Đặt lại" và "Chốt lịch này".
- [ ] **Step 4:** Kiểm bằng Edge: từng tình huống cho kết quả đúng như tính tay (mưa: Chùa Cầu và Cầu Rồng được thay; đóng cửa: Ngũ Hành Sơn được thay; về sớm: Cầu Rồng bị bỏ; khóa một mục vi phạm: báo xung đột); chồng "Dậy muộn" và "Kẹt xe" thì Cầu Rồng bị bỏ.
- [ ] **Step 5: Commit** `demo/danang/index.html`.

### Task 4: dựng lại giao diện theo skill html-anything (kiểu map-atlas)

**Files:** Modify `demo/danang/index.html`

- [ ] **Step 1:** Cài skill: `npx skills add clockless-org/html-anything -a claude-code -y --copy` (thư mục `.claude/skills/` và `skills-lock.json` không đưa vào commit). Dùng token Clockless, bố cục map-atlas (khung bản đồ, ngăn chi tiết, danh sách điểm, chip), responsive, focus rõ, `prefers-reduced-motion`. Giữ bản đồ trực tuyến vì đề bài cần bản đồ thật (khác khuyến nghị mặc định của skill).
- [ ] **Step 2:** Kiểm desktop 1280 và điện thoại 390 px, không tràn ngang, mọi chức năng cũ còn chạy.
- [ ] **Step 3: Commit** `demo/danang/index.html`.

### Task 5: README

**Files:** Create `demo/danang/README.md`

- [ ] **Step 1:** Dưới 15 dòng: cách mở (nháy đúp `index.html`, cần Internet), cách thao tác, 8 điểm và điểm nào có 3D, ghi chú gợi ý AI là giả lập, nguồn dữ liệu, cách đăng GitHub Pages (Settings → Pages → chọn nhánh và thư mục).
- [ ] **Step 2: Commit** `demo/danang/README.md` và file kế hoạch.
