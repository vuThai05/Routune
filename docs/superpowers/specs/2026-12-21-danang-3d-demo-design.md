# Thiết kế: demo bản đồ 3D Đà Nẵng – Hội An

Trạng thái: đã được chủ đề tài đồng ý ngày 21/12/2026 (cách A, 8 mô hình).

## Mục đích

Một trang HTML để trình bày địa bàn [Đà Nẵng – Hội An](../../danang/PRD.md) cho giảng viên: bấm vào một điểm thì thấy mô hình 3D và thông tin. Đây là lớp hiển thị, **chưa có agent, bộ giải hay lịch trình**.

## Mục tiêu

- Bản đồ nghiêng 3D, nền OpenFreeMap, hiển thị 50 điểm trong [danh sách dự kiến](../../danang/tong-quan-tai-lieu.md).
- Bấm di tích, danh thắng hoặc trung tâm thương mại: bản đồ bay tới, mô hình 3D hiện lên, xoay được, kèm tên, giờ mở cửa, nguồn.
- Bấm quán cà phê hoặc điểm khác: chỉ hiện tên và địa chỉ, không có 3D.
- Bộ lọc theo loại. Một file HTML, cần Internet để tải nền bản đồ.

## Không làm

- Lập lịch, sửa lịch, LLM, OSRM, thời tiết.
- Mô hình 3D cho cả 50 điểm; điểm chưa có mô hình hiện "Chưa có mô hình 3D".
- Dùng mô hình tải về hoặc mua, tải dữ liệu bản quyền.
- Coi mô hình 3D là đóng góp nghiên cứu.

## Hướng làm và lý do

| Cách | Đánh đổi | Kết quả |
|---|---|---|
| **A. Dựng bằng mã three.js** | Hình đơn giản hóa nhưng nhận ra được; không vướng bản quyền; không cần công cụ ngoài | **Chọn** |
| B. Blender + blender-mcp | Đẹp hơn, tốn công hơn nhiều | Không chọn |
| C. Tải hoặc mua mô hình | Thiếu nhiều địa điểm, phong cách không đồng nhất, phải kiểm tra giấy phép | Không chọn |

## Quyết định

- MapLibre GL JS + custom layer three.js theo [ví dụ chính thức](https://maplibre.org/maplibre-gl-js/docs/examples/add-a-3d-model-using-threejs/). Ghim phiên bản; không dùng bản ghi trong ví dụ.
- Dữ liệu điểm nằm trong một file JSON cạnh trang, lấy từ danh sách dự kiến (tên, tọa độ, loại, giờ, nguồn). Giờ chưa xác minh hiển thị là "Cần xác minh".
- 8 mô hình đầu tiên: Cầu Rồng, Nhà thờ Con Gà, chùa Linh Ứng Sơn Trà, Ngũ Hành Sơn, Chùa Cầu, tháp Mỹ Sơn, Cầu Vàng Bà Nà, một trung tâm thương mại. Núi là khối cách điệu.
- Loại hiển thị: `di tích`, `danh thắng`, `trung tâm thương mại` có 3D; `cafe` và `khác` chỉ có địa chỉ.
- Ghi nguồn OpenStreetMap và OpenFreeMap trên trang.

## Việc để người dựng quyết

- Trung tâm thương mại nào được dùng và tọa độ của nó.
- Danh sách cafe: chưa có trong PRD; chỉ lấy một vài điểm từ OpenStreetMap để minh họa, ghi rõ không thuộc lịch trình.
- Cách chia file để mô hình dễ thêm sau.

## Rủi ro

- Máy chủ OpenStreetMap lỗi nên chưa đo được chiều cao tòa nhà quanh trung tâm thương mại; nền 3D có thể thiếu nhà.
- Mô hình dựng bằng mã có thể bị chê là sơ sài; nếu vậy chuyển sang cách B.
