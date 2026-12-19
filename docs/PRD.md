# PRD: AI Agent lập và sửa lộ trình road trip tại Hà Nội
- **Tài liệu nền:** [Tổng quan tài liệu](research/2026-12-19-tong-quan-tai-lieu.md)

## 1. Vấn đề và mục đích

Khách tự lái phải tự cân đối ngân sách, số ngày, giờ mở cửa, thời gian di chuyển, giới hạn lái xe, thời tiết và sở thích. Khi có sự cố giữa chuyến, họ lại phải sửa thủ công. LLM dùng một mình tạo lịch trình nghe hợp lý nhưng thường vi phạm ràng buộc cứng.

Hướng LLM kết hợp solver để **lập** kế hoạch đã có người làm. Trọng tâm của đề tài là **sửa** kế hoạch: mức thay đổi nằm ngay trong hàm mục tiêu của solver, trong bài toán tự lái có khung giờ, thời tiết và giới hạn lái xe.

**Câu hỏi nghiên cứu**

- **RQ1:** LLM kết hợp solver và bộ kiểm tra thỏa ràng buộc cứng tốt hơn LLM đơn lẻ bao nhiêu, với cùng dữ liệu?
- **RQ2:** Đưa mức thay đổi vào hàm mục tiêu giúp giữ kế hoạch cũ tốt hơn lập lại toàn bộ bao nhiêu, và phải đánh đổi bao nhiêu điểm sở thích?
- **RQ3:** Lỗi còn lại đến từ khâu nào: LLM hiểu sai yêu cầu, dữ liệu hay solver?

## 2. Mục tiêu và giới hạn

### Mục tiêu

1. Nhập yêu cầu tiếng Việt tự do và nhận lịch trình 1–3 ngày đã được kiểm tra.
2. Khi có thay đổi, nhận bản sửa giữ nguyên mục đã chốt, kèm so sánh trước/sau và lý do.
3. Có benchmark và báo cáo so sánh chạy lại được.

### Không làm trong phiên bản này

- **[Đã chốt]** Địa bàn ngoài Hà Nội. Cung Hạ Long là hướng phát triển sau.
- **[Đã chốt]** Quy tắc vùng phát thải thấp, đến khi có quyết định chính thức mới nhất. Website ghi rõ: "Chưa xét các hạn chế lưu thông theo loại xe".
- Đặt phòng, đặt vé, thanh toán, dẫn đường từng chặng, ứng dụng di động, tài khoản người dùng.
- Giao thông trực tiếp và tự động theo dõi chuyến đi ở chế độ nền. Sự cố do người dùng kích hoạt.
- Tự chọn nơi lưu trú. Người dùng cung cấp điểm xuất phát và nơi ngủ, hoặc chọn từ gợi ý trước khi giải.

### Điều coi là thất bại, dù phần mềm vẫn chạy

- Hiển thị một kế hoạch chưa qua bộ kiểm tra.
- Để LLM tự bịa địa điểm, giờ mở cửa hoặc tự sửa giờ giấc.
- Chỉ so sánh với một baseline bị thiếu dữ liệu.

## 3. Người dùng và tình huống chính

**Người dùng:** du khách tự túc đi **xe máy** trong nội và ngoại thành Hà Nội, 1–3 ngày, đọc được tiếng Việt. **[Đã chốt]** Xe máy là phương tiện ưu tiên; ô tô là phần mở rộng P1.

**Ví dụ:** "Hai người đi xe máy 2 ngày từ Hồ Gươm, tối đa 2 triệu chưa tính khách sạn, thích làng cổ và thiên nhiên, không lái quá 4 tiếng mỗi ngày, nhất định phải ghé Đường Lâm."

```text
Nhập yêu cầu → Xem và sửa thẻ ràng buộc → Xác nhận
            → Lịch theo ngày + bản đồ → Chốt các mục muốn giữ
            → Báo sự cố → Xem bản trước/sau + lý do → Chấp nhận hoặc giữ bản cũ
```

```text
┌ Ràng buộc ───────────┬ Bản đồ ───────────────────┐
│ 2 ngày · xe máy · 2tr│    ①───②                  │
│ Lái ≤ 4 giờ/ngày     │         \                 │
├ Ngày 1 ──────────────┤          ③                │
│ 08:00 Xuất phát      │                           │
│ 09:00 Đường Lâm  🔒  ├ Có thay đổi? ─────────────┤
│ 12:00 Ăn trưa        │ [Mưa lớn] [Đóng cửa]      │
│ 14:00 Ba Vì→Bảo tàng │ [Trễ] [Đường khó] [Đổi ý] │
└──────────────────────┴───────────────────────────┘
```

## 4. Yêu cầu chức năng

Ưu tiên: **P0** bắt buộc để bảo vệ, **P1** làm nếu đúng tiến độ.

| Mã | Yêu cầu | Tiêu chí chấp nhận | Ưu tiên |
|---|---|---|---|
| F1 | Trích xuất ràng buộc từ tiếng Việt | Kết quả đúng schema ở mục 5; trường không được nhắc đến thì dùng mặc định và đánh dấu "mặc định" | P0 |
| F2 | Hỏi lại khi mơ hồ | Chỉ hỏi khi thiếu số ngày, điểm xuất phát hoặc có mâu thuẫn; tối đa 2 lượt hỏi | P0 |
| F3 | Xác nhận ràng buộc | Người dùng xem và sửa được mọi thẻ; solver chỉ chạy sau khi xác nhận | P0 |
| F4 | Gợi ý địa điểm | Mọi địa điểm đều có ID trong cơ sở dữ liệu; ID lạ bị loại | P0 |
| F5 | Lập kế hoạch | Trả lịch đã qua bộ kiểm tra, hoặc báo vô nghiệm | P0 |
| F6 | Giải thích vô nghiệm | Nêu ràng buộc mà khi nới riêng lẻ thì có lời giải; nếu không có, nói rõ là cần nới nhiều hơn một | P0 |
| F7 | Hiển thị | Lịch theo ngày, bản đồ, thời gian lái, chi phí, nguồn và ngày xác minh của từng địa điểm | P0 |
| F8 | Chốt mục | Mục đã chốt không bị hệ thống tự ý đổi ngày hoặc xóa | P0 |
| F9 | Sửa theo 5 loại sự cố | Theo mục 7; có thể đưa nhiều sự cố cùng lúc | P0 |
| F10 | So sánh và giải thích | Liệt kê mục giữ, dời, bỏ, thêm; lý do sinh từ dữ liệu của solver, LLM chỉ diễn đạt | P0 |
| F11 | Chấp nhận hoặc từ chối bản sửa | Bản cũ còn nguyên cho đến khi người dùng chấp nhận | P0 |
| F12 | Cảnh báo thời tiết khi lập kế hoạch | Dùng dự báo trong 16 ngày tới; xa hơn thì ghi "chưa có dự báo" | P1 |
| F13 | Mở lại kế hoạch bằng liên kết | Liên kết chứa mã ngẫu nhiên khó đoán, không cần đăng nhập | P1 |
| F14 | Hỗ trợ ô tô | Dùng profile ô tô có sẵn của OSRM và hệ số hiệu chỉnh riêng | P1 |

## 5. Ràng buộc có cấu trúc

| Trường | Loại | Mặc định |
|---|---|---|
| Ngày đi, số ngày (1–3) | Cứng | Phải hỏi nếu thiếu số ngày; thiếu ngày đi thì lấy ngày mai và đánh dấu |
| Số người, phương tiện | Cứng | 2 người, xe máy |
| Điểm xuất phát, nơi ngủ | Cứng | Phải hỏi điểm xuất phát; nơi ngủ trùng điểm xuất phát |
| Giờ bắt đầu, kết thúc mỗi ngày | Cứng | 08:00–21:00 |
| Ngân sách cả nhóm, phạm vi tính | Cứng nếu được nêu | Không giới hạn; gồm vé, ăn uống, nhiên liệu; không gồm lưu trú |
| Thời gian lái tối đa mỗi ngày | Cứng | 4 giờ |
| Lái liên tục tối đa | Cứng | 90 phút; mỗi điểm dừng từ 15 phút được tính là nghỉ |
| Chấp nhận đi trong mưa lớn | Cứng | Không |
| Địa điểm bắt buộc, địa điểm tránh | Cứng | Rỗng |
| Bữa trưa và bữa tối | Cứng, người dùng tắt được | Bắt đầu ăn 11:00–13:30 và 17:30–20:00 |
| Sở thích theo nhãn (0–3) | Mềm | 1 cho mọi nhãn |
| Nhịp độ | Mềm | Vừa phải |

Giới hạn lái xe là **ngưỡng an toàn do người dùng đặt**, không mô tả là nghĩa vụ pháp lý của xe cá nhân.

## 6. Thiết kế hệ thống

### Phân vai

| Thành phần | Được làm | Không được làm |
|---|---|---|
| LLM | Trích xuất ràng buộc, hỏi lại, chấm mức hợp sở thích của địa điểm có sẵn, hiểu mô tả sự cố, diễn đạt lời giải thích | Đặt giờ, tính chi phí, xác nhận hợp lệ, tạo địa điểm |
| Solver (CP-SAT) | Chọn, sắp thứ tự và đặt giờ các điểm dừng | Gọi mạng hoặc LLM |
| Bộ kiểm tra | Kiểm tra lại mọi ràng buộc cứng | Dùng chung hàm kiểm tra ràng buộc với solver |
| LangGraph | Điều phối, gọi công cụ, dừng chờ người dùng | Chứa logic tối ưu |

```text
React + MapLibre ─ FastAPI ─ LangGraph ─┬─ LLM
                                       ├─ Công cụ: địa điểm (PostgreSQL)
                                       ├─ Công cụ: ma trận, tuyến đường (OSRM)
                                       ├─ Công cụ: dự báo (Open-Meteo)
                                       └─ Solver → Bộ kiểm tra → Người dùng
```

Một đồ thị với các nút: `trích xuất → (hỏi lại) → chờ xác nhận → chọn ứng viên → lấy dữ liệu → giải → kiểm tra → giải thích`. Nhánh sự cố vào từ `hiểu sự cố` rồi dùng lại các nút từ `lấy dữ liệu`. Không dùng nhiều agent trò chuyện với nhau vì không có việc nào cần đến.

### Công nghệ

**[Đã chốt]** LangGraph, OR-Tools, OpenStreetMap, OSRM, Open-Meteo, MapLibre, React, PostgreSQL.
**[Đề xuất]** Python và FastAPI; OpenFreeMap làm nền bản đồ; Docker Compose để triển khai. Nhà cung cấp LLM chọn ở tuần 1; một mô hình và phiên bản cố định được dùng cho mọi hệ thống khi đánh giá.

### Mô hình solver

- Đơn vị thời gian là phút. Mỗi ngày là một vòng đi từ điểm đầu đến điểm cuối ngày, với các điểm dừng tùy chọn.
- Đầu vào khoảng 20–30 ứng viên, lọc bằng quy tắc tất định rồi xếp hạng theo sở thích. Địa điểm bắt buộc, mục đã chốt và mọi mục trong kế hoạch hiện tại luôn được giữ trong tập ứng viên.
- Mục tiêu khi lập: tối đa điểm sở thích, trừ phạt thời gian lái và thời gian chờ.
- Giới hạn 10 giây, cố định seed. Ghi lại trạng thái `OPTIMAL` hoặc `FEASIBLE`; hết giờ mà chưa có lời giải (`UNKNOWN`) **không** được báo là vô nghiệm.

### Bộ kiểm tra

Đầu vào là kế hoạch, ràng buộc đã xác nhận và bản chụp dữ liệu. Đầu ra là danh sách vi phạm có mã lỗi. Bộ kiểm tra xét: địa điểm tồn tại; không chồng giờ; đủ thời gian di chuyển; mở cửa trong suốt thời gian thăm; ngân sách; giờ lái mỗi ngày và liên tục; không có chặng đi qua vùng mưa lớn khi người dùng không chấp nhận; bữa ăn; địa điểm bắt buộc và cần tránh; mục đã chốt; mục trong quá khứ không đổi; sự cố đang hiệu lực.

Kế hoạch có vi phạm không được hiển thị. Hệ thống ghi log và báo lỗi, không nhờ LLM vá.

### Lưu trữ

Các bảng: `places`, `trips`, `plans`, `disruptions`, cùng bảng checkpoint của LangGraph. Mỗi `plan` lưu ràng buộc, bản chụp dữ liệu đã dùng, kết quả kiểm tra và `parent_plan_id`, nên mọi kế hoạch đều tái kiểm tra được.

## 7. Sửa kế hoạch

### Các cách đã cân nhắc

| Cách | Đánh đổi |
|---|---|
| **CP-SAT giải lại, khóa mục và phạt thay đổi** | Đo và tối ưu được; phải tự mô hình hóa |

### Hàm mục tiêu

`tối đa: điểm lập kế hoạch − λ × mức thay đổi`

| Thay đổi so với bản cũ | Mức phạt khởi điểm |
|---|---|
| Bỏ một mục vẫn còn khả thi | 10 |
| Chuyển sang ngày khác | 5 |
| Đảo thứ tự một cặp trong cùng ngày | 3 |
| Lệch giờ bắt đầu | 1 cho mỗi 15 phút |
| Thêm mục mới | 2; miễn phạt nếu lấp chỗ một mục buộc phải bỏ |

- `λ = 0` chính là baseline "lập lại toàn bộ" trên cùng mô hình. Quét nhiều giá trị `λ` trên tập phát triển cho đường cong đánh đổi giữa độ ổn định và sở thích, sau đó khóa một giá trị trước khi chạy tập kiểm thử.
- Chỉ được nói "tối ưu" khi solver trả `OPTIMAL`, và chỉ theo hàm mục tiêu này, trên tập ứng viên này.
- Mục đã qua hoặc đang diễn ra bị khóa hoàn toàn. Mục đã chốt giữ nguyên ngày và giờ bắt đầu. Nếu vì thế mà vô nghiệm, hệ thống hỏi người dùng muốn mở khóa mục nào.

### Năm loại sự cố

| Sự cố | Đầu vào | Tác động lên mô hình |
|---|---|---|
| Mưa lớn | Khu vực, khung giờ; mô phỏng hoặc từ dự báo | Cấm điểm ngoài trời và cấm chặng xe máy cắt khu vực trong khung giờ; được phép chờ tại điểm trong nhà. Nếu người dùng chấp nhận đi mưa, chặng được phép nhưng nhân thời gian lên 1,3 |
| Điểm đóng cửa | Địa điểm, khung giờ | Bỏ khung mở cửa tương ứng |
| Trễ lịch | Số phút, vị trí hiện tại | Dời mốc bắt đầu của phần còn lại |
| Đường khó đi | Khu vực, mức độ | Cặp điểm có tuyến cắt khu vực bị cấm hoặc nhân thời gian lên 2 |
| Người dùng đổi ý | Câu tự do | Cập nhật ràng buộc hoặc sở thích, có xác nhận |

Nếu cấm chạy trong mưa khiến bài toán vô nghiệm, hệ thống hỏi người dùng có chấp nhận đi mưa không, không tự nới. Ngưỡng mưa lớn khởi điểm là 8 mm/giờ, cần đối chiếu nguồn khí tượng trước khi khóa. Sự cố đường không tìm tuyến vòng mới; đây là giới hạn được công bố.

## 8. Dữ liệu

- **Địa điểm:** 100 mục gồm khoảng 60 điểm tham quan và 40 quán ăn/cà phê; tối thiểu 70 nếu chậm tiến độ. Phân bổ ở nội thành, Ba Vì – Sơn Tây, Sóc Sơn, Mỹ Đức và các làng nghề.
- **Trường bắt buộc:** tên, tọa độ, loại, nhãn sở thích, giờ mở cửa theo thứ, ngoại lệ ngày lễ, giá vé, chi phí ước tính, thời lượng thăm, trong nhà/ngoài trời, URL nguồn, ngày xác minh.
- **Lý do tự biên soạn:** chỉ 24/345 điểm tham quan trên OSM tại Hà Nội có giờ mở cửa. Không sao chép hàng loạt từ Google Places vì chính sách hạn chế lưu trữ.
- **Thiếu giờ mở cửa:** không đưa vào tập 100 mục. Không để LLM điền.
- **Thời gian di chuyển:** OSRM tự chạy, nhân hệ số nội thành/ngoại thành và cộng 10 phút gửi xe mỗi điểm. Hiệu chỉnh hệ số bằng khoảng 20 cặp điểm đối chiếu thủ công. Kết quả luôn ghi là ước tính.
- **Xe máy (P0):** dùng profile OSRM riêng, sửa từ `car.lua`: chặn mọi đường cao tốc, tôn trọng thẻ cấm xe máy (`motorcycle=no`) và giới hạn tốc độ theo loại đường cho xe máy.
  - Không chỉ dùng tùy chọn loại cao tốc. Đo trên OSM ngày 19/12/2026, Hà Nội còn khoảng 70 km đường đang khai thác **không phải** cao tốc nhưng có đoạn gắn thẻ cấm xe máy, như Vành đai 2, Võ Chí Công, Võ Nguyên Giáp và Phạm Văn Đồng.
  - Khoảng 36 km gắn loại cao tốc nhưng cho phép xe máy cũng bị chặn để an toàn; tuyến có thể dài hơn thực tế.
  - Tiêu chí chấp nhận: kiểm thử tự động xác nhận không tuyến nào đi qua đoạn bị chặn.
- **Ghi nguồn:** hiển thị ghi nguồn OpenStreetMap, OpenFreeMap/OpenMapTiles và Open-Meteo.

## 9. Benchmark và đánh giá

### Bộ dữ liệu: 120 tình huống **[Đề xuất]**

| Nhóm | Số ca | Thành phần |
|---|---|---|
| Lập kế hoạch | 70 | 45 khả thi, 10 vô nghiệm, 15 mơ hồ |
| Gián đoạn | 50 | 8 ca cho mỗi loại trong 5 loại, 10 ca kết hợp |

- Tập phát triển 20 ca (12 lập, 8 gián đoạn); tập kiểm thử 100 ca, khóa trước lần chạy chính thức.
- Ít nhất 30 câu lập kế hoạch do 5–8 người khác viết, không dùng tên hay thông tin cá nhân. Truy vấn mẫu dễ hơn truy vấn thật nên kết quả được báo cáo tách riêng.
- Mỗi ca có ràng buộc chuẩn gán tay, bản chụp địa điểm, ma trận di chuyển và thời tiết. Khi chạy benchmark không gọi OSRM hay Open-Meteo.
- Mọi hệ thống trong nhóm gián đoạn nhận **cùng một kế hoạch ban đầu**.

### Hệ thống so sánh

| Mã | Hệ thống | Trả lời câu hỏi |
|---|---|---|
| B1 | LLM đơn lẻ, nhận cùng dữ liệu ứng viên và ma trận trong prompt | RQ1 |
| B2 | LLM có phản hồi từ bộ kiểm tra, tối đa 3 vòng | RQ1, cách A |
| B3 | Hệ thống đề xuất với `λ = 0` | RQ2 |
| S | Hệ thống đề xuất | Tất cả |

S được chạy thêm với ràng buộc chuẩn thay cho đầu ra của LLM, để tách lỗi hiểu ngôn ngữ khỏi lỗi lập kế hoạch (RQ3).

### Chỉ số

Mọi đầu ra được chấm bằng **ràng buộc chuẩn**, không phải ràng buộc do hệ thống tự trích xuất.

| Chỉ số | Định nghĩa | Mục tiêu của S |
|---|---|---|
| Kế hoạch hợp lệ | Số ca khả thi có kế hoạch thỏa mọi ràng buộc cứng / tổng số ca khả thi; lỗi và hết giờ tính là thất bại | ≥ 85% |
| Trích xuất đúng | F1 theo từng trường ràng buộc | ≥ 0,90 |
| Nhận biết vô nghiệm | Số ca báo đúng / số ca vô nghiệm; báo cáo kèm tỷ lệ báo nhầm | ≥ 90% |
| Hỏi lại đúng | Số ca mơ hồ được hỏi đúng trường thiếu | ≥ 80% |
| Điểm sở thích | Điểm đạt được / điểm tốt nhất solver tìm được khi chạy ngoại tuyến với giới hạn 10 phút | Giảm ≤ 10% so với B3 |
| Tỷ lệ giữ | Mục cũ còn khả thi được giữ đúng ngày / tổng mục cũ còn khả thi | Cao hơn B3 ≥ 10 điểm % |
| Đổi thứ tự, lệch giờ | Edit distance chuẩn hóa; số phút lệch trung bình của mục được giữ | Thấp hơn B3 |
| Thời gian | P50, P95 từ lúc xác nhận đến khi có kết quả | P95 lập ≤ 30 giây, sửa ≤ 15 giây |
| Chi phí | Token và số tiền cho mỗi lần lập, mỗi lần sửa | Báo cáo |

Độ ổn định được tính trên các ca mọi hệ thống đang so sánh đều sửa thành công, và luôn đi kèm tỷ lệ thành công. Hệ thống có LLM chạy 3 lần; báo cáo khoảng tin cậy bằng bootstrap theo cặp. Không chỉnh hệ thống sau khi đã xem kết quả tập kiểm thử.

Các mục tiêu trên là giả thuyết. Không đạt thì vẫn báo cáo đúng kết quả.

## 10. Kế hoạch thực hiện

Ngày nộp cụ thể chưa rõ, nên kế hoạch hoàn tất vào 7/3 và để phần còn lại của tháng 3 làm dự phòng. Viết các chương lý thuyết và thiết kế song song từ tháng 1.

| Thời gian | Việc | Kết quả |
|---|---|---|
| 21–27/12 | Thử nghiệm cách B với 25 địa điểm, 20 ca gián đoạn; dựng OSRM với profile xe máy và thử các cặp điểm qua đường cấm | **Cổng quyết định** |
| 28/12–10/1 | Dữ liệu địa điểm, solver hoàn chỉnh, bộ kiểm tra | Module chạy bằng JSON |
| 11–24/1 | LangGraph, trích xuất, hỏi lại, thời tiết; thu thập câu từ người khác | Chạy trọn luồng bằng API |
| 25/1–4/2 | Website, bản đồ, so sánh trước/sau | Demo trọn luồng |
| 5–11/2 | Tết (mùng 1 là 6/2) | Nghỉ, không giao việc |
| 12–21/2 | Hoàn tất và khóa benchmark, viết baseline | Bộ 120 ca |
| 22–28/2 | Chạy đánh giá, phân tích lỗi | Bảng và biểu đồ |
| 1–7/3 | Báo cáo, hướng dẫn triển khai, diễn tập | Bản nộp |

**Cổng quyết định ngày 27/12:** trên 20 ca thử, cách B phải giữ kế hoạch tốt hơn `λ = 0` ít nhất 10 điểm phần trăm, điểm sở thích giảm không quá 10%, và P95 thời gian giải không quá 10 giây. Không đạt thì xem lại mô hình hoặc câu hỏi nghiên cứu trước khi làm website.

**Thứ tự cắt khi chậm:** F14 → F13 → F12 → giảm còn 70 địa điểm → giảm còn 100 ca. Không cắt bộ kiểm tra, phần sửa kế hoạch, baseline B1 và B3.

## 11. Rủi ro

| Rủi ro | Cách xử lý |
|---|---|
| LLM hiểu sai yêu cầu tự do | Thẻ xác nhận trên website; trong benchmark đo riêng và không xác nhận hộ |
| Giờ mở cửa sai, nhất là dịp Tết và lễ hội | Nguồn và ngày xác minh; trường ngoại lệ; khuyên người dùng gọi xác nhận |
| Thời gian di chuyển quá lạc quan | Hệ số hiệu chỉnh, thời gian đệm, ghi rõ là ước tính |
| Thẻ cấm xe máy trên OSM thiếu hoặc sai | Luôn chặn cao tốc; kiểm tra tay các tuyến trong dữ liệu; ghi rõ người dùng phải theo biển báo thực tế |
| Solver chậm khi có 3 ngày | Giảm số ứng viên; đo ngay ở tuần 1 |
| Tính thử thách "road trip" yếu trong Hà Nội | Có ca tuyến ngoại thành dài và giới hạn lái chặt; báo cáo số ca mà giới hạn lái thật sự ảnh hưởng |
| Lộ khóa API hoặc bị lạm dụng | Khóa chỉ ở máy chủ, giới hạn tần suất và độ dài đầu vào |
| Đầu vào chứa chỉ dẫn độc hại | Đầu ra LLM phải đúng schema; LLM không có công cụ ghi dữ liệu |

## 12. Sản phẩm bàn giao

1. Website demo với đầy đủ luồng ở mục 3.
2. Module agent, solver và bộ kiểm tra, có kiểm thử cho từng ràng buộc cứng và từng loại sự cố.
3. Benchmark 120 ca, bản chụp dữ liệu, script chạy và chấm điểm bằng một lệnh.
4. Báo cáo đánh giá và tài liệu triển khai bằng Docker Compose.

**Hướng phát triển:** quy tắc vùng phát thải thấp khi có quyết định chính thức; cung Hà Nội – Hạ Long để thử khả năng tổng quát; sau đó mở rộng toàn quốc.
