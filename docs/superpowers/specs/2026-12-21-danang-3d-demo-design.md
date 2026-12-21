# Demo Đà Nẵng – Hội An: bản đồ phẳng và xem 3D khi chọn địa điểm

Ngày: 21/12/2026. Thay thế bản thiết kế trước (bản đồ nghiêng 3D, 50 điểm). Kế hoạch thực hiện: `docs/superpowers/plans/2026-12-21-danang-3d-demo.md`.

## Mục tiêu

Một file HTML minh họa cho đề tài: người dùng tìm hoặc nhận gợi ý địa điểm ở Đà Nẵng – Hội An; chọn một di tích, danh thắng hoặc trung tâm thương mại thì xem được mô hình 3D của nơi đó; chọn cafe thì chỉ xem địa chỉ và một hình minh họa.

## Hình dung

- Header có hai mục: **Bản đồ** và **Gợi ý AI**.
- **Bản đồ**: bản đồ phẳng (OpenFreeMap, MapLibre), không nghiêng, không 3D trên bản đồ. Ô tìm kiếm và lớp thông tin là hai lớp nổi phía trên bản đồ, thu gọn được.
- **Lớp thông tin**: có khung xem 3D riêng (chỉ xoay khi người dùng kéo chuột, cuộn để thu phóng) hoặc địa chỉ cùng hình ly cà phê vẽ bằng SVG. Dùng chung cho cả hai trang.
- **Gợi ý AI**: giả lập. Ô nhập, câu mẫu bấm sẵn, thẻ gợi ý chọn theo từ khóa; ghi rõ "chưa gọi AI thật". Bấm thẻ mở lớp thông tin, có nút "Xem trên bản đồ".

## Phạm vi

- 8 điểm: Cầu Rồng, Chùa Linh Ứng, Chùa Cầu, Ngũ Hành Sơn, Bà Nà Hills (Cầu Vàng), Vincom Plaza, Bãi biển Mỹ Khê (7 điểm có 3D) và LindaCoffee (cafe).
- Mô hình dựng bằng mã three.js, minh họa, không đúng tỷ lệ chi tiết.

## Không làm

Đăng nhập, bộ lọc, lịch trình, gọi LLM thật, OSRM, thời tiết, mô hình tải hoặc mua, ảnh tải về, 3D trên bản đồ, test tự động.

## Cách làm

Một file `demo/danang/index.html`, thư viện nạp từ CDN (MapLibre 5.24.2, three 0.170.0), không npm hay bước build; mở trực tiếp bằng `file://` hoặc đăng lên GitHub Pages. Cần Internet. Phương án dựng mô hình bằng Blender hoặc tải/mua mô hình đã cân nhắc và không chọn (tốn công, rủi ro bản quyền).

## Nguồn dữ liệu

Tọa độ lấy từ OpenStreetMap (đã tra ngày 21/12/2026); địa chỉ cafe từ OpenStreetMap, chưa xác minh tại chỗ; giờ mở cửa lấy từ tài liệu `docs/danang/tong-quan-tai-lieu.md`, chỉ để tham khảo.
