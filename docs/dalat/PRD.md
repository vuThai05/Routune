# AI Agent lập và sửa lộ trình road trip bằng xe máy tại Đà Lạt và vùng phụ cận

| **Tài liệu nền** | [Tổng quan tài liệu](tong-quan-tai-lieu.md) |

Ký hiệu **[Đã chốt]** là phạm vi do chủ đề tài quyết định; **[Chờ góp ý]** là phần cần giảng viên cho ý kiến. Các ngưỡng số còn lại là giá trị khởi điểm, sẽ được đo và điều chỉnh trên tập phát triển.

## 1. Tóm tắt

**Bài toán.** Du khách tự đi xe máy tại Đà Lạt và vùng phụ cận phải tự cân đối giờ mở cửa, thời gian di chuyển, ngân sách, giới hạn lái xe, thời tiết và sở thích. Lịch thường phải sửa vì hai nguyên nhân: **sự cố bên ngoài** (mưa, đóng cửa, đường khó đi, trễ) và **người dùng tự đổi ý** (mệt, dậy muộn, muốn thêm hoặc bớt điểm, đổi ngân sách).

**Giải pháp.** Người dùng nhập yêu cầu bằng tiếng Việt. Agent dùng mô hình ngôn ngữ lớn (LLM) để hiểu yêu cầu, gọi công cụ lấy dữ liệu và hỏi lại khi thiếu. Bộ giải OR-Tools CP-SAT tạo lịch trình. Một bộ kiểm tra tất định, độc lập với bộ giải, duyệt mọi kế hoạch trước khi hiển thị. Khi có sự cố hoặc người dùng đổi ý, hệ thống sửa phần còn lại, giữ mục đã chốt và hạn chế thay đổi.

**Trọng tâm nghiên cứu.** So sánh có kiểm soát bốn chiến lược sửa kế hoạch trên cùng dữ liệu Đà Lạt và vùng phụ cận: lập lại toàn bộ, sửa tham lam, LLM tự sửa và tối ưu có phạt thay đổi. Kết quả được báo cáo riêng cho sự cố bên ngoài và cho thay đổi tự phát.

**Kết quả dự kiến.** Website demo; module agent, bộ giải và bộ kiểm tra; benchmark 120 tình huống tiếng Việt; báo cáo đánh giá chạy lại được.

## 2. Tính cấp thiết và khoảng trống

### Vì sao cần làm

- LLM đơn lẻ chưa đáng tin với nhiều ràng buộc. Trên TravelPlanner, GPT-4 chỉ đạt 0,6% kế hoạch thành công [1]. Khi được cấp đủ thông tin, o1-preview cũng chỉ đạt khoảng 10% [2].
- Kết hợp LLM với bộ giải hiệu quả hơn rõ rệt: 93,9% trên TravelPlanner [2]. Tuy nhiên, với yêu cầu do người thật viết, ChinaTravel chỉ ghi nhận 37,0% [3]. Hiểu đúng yêu cầu vẫn là điểm nghẽn.
- Lập lại toàn bộ làm xáo trộn kế hoạch. Một nghiên cứu năm 2026 ghi nhận cách này chỉ giữ khoảng 65% kế hoạch cũ, trong khi sửa theo phân cấp giữ khoảng 93% [4].
- Tỉnh Lâm Đồng đón khoảng 20,68 triệu lượt khách trong 10 tháng năm 2026 [5]. Con số này tính cả tỉnh sau sáp nhập, gồm cả vùng biển Phan Thiết; chưa tìm được số liệu riêng cho Đà Lạt.

### Công trình gần nhất

| Công trình | Đã có | Chưa có so với đề tài |
|---|---|---|
| WHADRO (bản thảo, 12/2026) [6] | Khung giờ, thời tiết, phạt thay đổi gồm bỏ/thêm/đảo thứ tự, giao diện cho LLM | Chỉ một ngày, dữ liệu tổng hợp, đi ô tô; không đánh giá khâu hiểu yêu cầu |
| Replan, Repair, or Edit? (9/2026) [4] | So sánh ba cách sửa trên 700 ca | Sự cố chuyến bay, khách sạn, điểm đến; không có giờ lái hay mưa |
| ROAM (11/2026) [7] | Nhiều ngày, thời tiết, giờ mở cửa, agent sửa theo lời nói | Heuristic; phần đã đọc không nêu mục tiêu giữ ổn định kế hoạch |
| Le và cộng sự (11/2026) [8] | CP-SAT, nhiều ngày, dữ liệu môi trường Việt Nam | Tối ưu phơi nhiễm bụi mịn và nhiệt; không nhận yêu cầu tự nhiên |
| Dự án AIAI (mã nguồn) [9] | Tiếng Việt, LLM + OR-Tools + OSRM, dữ liệu Huế; sửa lịch qua chat và tính lại tuyến trong ngày | Tính lại tuyến không đo hay phạt mức thay đổi, chỉ trong một ngày; không có phương tiện xe máy trong bộ giải; không tìm thấy benchmark so sánh |
| Dự án VISTRA (mã nguồn) [10] | Trợ lý du lịch Việt Nam, benchmark 600 ca Anh–Việt | Tác giả nêu phép kiểm tra cấu trúc không chứng minh lịch trình khả thi |

### Đóng góp của đề tài

Đề tài **không** tuyên bố là hệ thống đầu tiên kết hợp LLM với bộ giải, hoặc đầu tiên phạt thay đổi khi sửa lịch. Ý tưởng giữ ổn định kế hoạch đã có từ lâu trong lập kế hoạch tự động [11] và xếp thời khóa biểu [12]. Đóng góp gồm:

1. **Đánh giá so sánh:** bốn chiến lược sửa dùng chung dữ liệu, kế hoạch ban đầu và bộ chấm. Kết quả cho biết khi nào bộ giải tối ưu đáng dùng hơn một cách sửa tham lam đơn giản.
2. **Mô hình cho xe máy:** lịch nhiều ngày có mục chốt, phần đã đi không đổi, đường cấm xe máy, giới hạn lái và chặng đi bị ảnh hưởng bởi mưa.
3. **Benchmark Đà Lạt và vùng phụ cận công khai:** yêu cầu tiếng Việt có ràng buộc chuẩn, kịch bản sự cố, câu đổi ý tự phát và bộ chấm tất định.
4. **Phân tích lỗi đầu-cuối:** tách lỗi hiểu yêu cầu khỏi lỗi dữ liệu và lỗi lập kế hoạch.

## 3. Mục tiêu, câu hỏi và phạm vi

### Câu hỏi nghiên cứu

- **RQ1:** Với cùng dữ liệu, LLM kết hợp bộ giải và bộ kiểm tra tạo được nhiều kế hoạch hợp lệ hơn LLM đơn lẻ bao nhiêu?
- **RQ2:** Bốn chiến lược sửa đánh đổi thế nào giữa khả năng sửa thành công, mức giữ kế hoạch cũ, điểm sở thích và thời gian xử lý? Khi nào cách tham lam là đủ? Kết quả có khác nhau giữa sự cố bên ngoài và thay đổi tự phát không?
- **RQ3:** Lỗi còn lại đến từ hiểu yêu cầu, dữ liệu hay bộ giải?

### Mục tiêu sản phẩm

1. Nhập yêu cầu tiếng Việt và nhận lịch 1–3 ngày đã được kiểm tra.
2. Khi có thay đổi, nhận bản sửa kèm so sánh trước/sau và lý do.
3. Chạy lại được toàn bộ đánh giá từ dữ liệu đã chụp.

### Phạm vi

- **[Chờ góp ý]** Địa bàn gồm Đà Lạt và vùng phụ cận trong khoảng 50 km đường đi: Langbiang, Cầu Đất – D'ran, Thác Voi và Pongour. Bảo Lộc, Phan Thiết và Nha Trang nằm ngoài phạm vi.
- **[Đã chốt]** Ưu tiên địa điểm du lịch, di tích và danh lam thắng cảnh. Hệ thống không gợi ý quán ăn hay cà phê.
- **[Đã chốt]** Cân bằng hai nguyên nhân sửa lịch: sự cố bên ngoài và thay đổi tự phát.
- **[Đã chốt]** Xe máy là phương tiện chính. Ô tô là phần mở rộng P1.
- **"Road trip"** ở đây là hành trình tự lái qua nhiều điểm dừng, quay về nơi ngủ cuối ngày. Ít nhất một nửa số ca lập kế hoạch trong benchmark có điểm xa trung tâm như Langbiang, Cầu Đất – D'ran, Thác Voi hoặc Pongour.

### Không làm

- Theo dõi tự động tình trạng đèo. Đèo Prenn và D'ran từng bị đóng vì sạt lở cuối năm 2025 [18], [19], nhưng chưa tìm thấy nguồn dữ liệu đóng đường dạng máy đọc được. Người dùng hoặc kịch bản thử nghiệm báo sự cố; website nhắc kiểm tra thông báo chính thức trước khi qua đèo.
- Đặt phòng, đặt vé, thanh toán, dẫn đường từng chặng, ứng dụng di động, tài khoản người dùng.
- Giao thông trực tiếp; theo dõi vị trí; quét nền hoặc gửi thông báo khi người dùng không mở lịch.
- Gợi ý nơi lưu trú, quán ăn và tìm kiếm địa chỉ tự do.

### Điều coi là thất bại, dù phần mềm vẫn chạy

- Trình bày một kế hoạch chưa qua kiểm tra như thể hợp lệ.
- LLM tự bịa địa điểm, giờ mở cửa hoặc tự đặt giờ.
- Chỉ thắng một baseline bị thiếu dữ liệu.

## 4. Người dùng và kịch bản demo

**Người dùng:** du khách tự túc đi xe máy tại Đà Lạt và vùng phụ cận, 1–3 ngày, đọc được tiếng Việt.

**Kịch bản chính**

1. Người dùng nhập: "Hai người đi xe máy 2 ngày từ hồ Xuân Hương, tối đa 2 triệu chưa tính khách sạn, thích thác và kiến trúc cổ, không lái quá 4 tiếng mỗi ngày, nhất định phải ghé Pongour."
2. Agent hiển thị thẻ ràng buộc, đánh dấu giá trị mặc định. Người dùng sửa nếu cần rồi xác nhận.
3. Hệ thống trả lịch theo ngày và bản đồ. Người dùng chốt Pongour.
4. Người dùng mở lại lịch, hệ thống cảnh báo mưa lớn ở Thác Voi từ 13:00 đến 17:00. Khi demo, sự cố này được kích hoạt bằng nút mô phỏng.
5. Hệ thống thay Thác Voi bằng Bảo tàng Lâm Đồng, giữ Pongour và giải thích từng thay đổi.
6. Người dùng chấp nhận bản mới hoặc giữ bản cũ kèm cảnh báo.
7. Sáng ngày 2, người dùng nhắn: "Hôm nay mệt, đi nhẹ thôi, 5 giờ chiều về." Hệ thống hiển thị cách hiểu (tối đa 3 điểm, về trước 17:00), chờ xác nhận rồi sửa riêng ngày 2.

```text
┌ Ràng buộc ───────────┬ Bản đồ ───────────────────┐
│ 2 ngày · xe máy · 2tr│    ①───②                  │
│ Lái ≤ 4 giờ/ngày     │         \                 │
├ Ngày 1 ──────────────┤          ③                │
│ 08:00 Xuất phát      │                           │
│ 09:15 Pongour    🔒  ├ Có thay đổi? ─────────────┤
│ 11:30 Nghỉ trưa      │ [Mưa lớn] [Đóng cửa]      │
│ 14:00 Th.Voi→Bảo tàng│ [Trễ] [Đường khó] [Đổi ý] │
└──────────────────────┴───────────────────────────┘
```

## 5. Yêu cầu chức năng

**P0** bắt buộc để bảo vệ. **P1** làm nếu đúng tiến độ.

| Mã | Yêu cầu | Tiêu chí chấp nhận | Ưu tiên |
|---|---|---|---|
| F1 | Trích xuất ràng buộc | Đúng schema ở mục 6; trường không được nhắc đến dùng mặc định và có nhãn "mặc định" | P0 |
| F2 | Hỏi lại | Chỉ hỏi khi thiếu số ngày, thiếu điểm xuất phát, tên địa điểm trùng nhau hoặc yêu cầu mâu thuẫn; tối đa 2 lượt, sau đó cho nhập trực tiếp trên thẻ | P0 |
| F3 | Xác nhận | Sửa được mọi thẻ; bộ giải chỉ chạy sau khi xác nhận | P0 |
| F4 | Chọn điểm xuất phát và nơi ngủ | Chọn địa điểm có sẵn hoặc ghim trên bản đồ trong địa bàn | P0 |
| F5 | Gợi ý địa điểm | Mọi địa điểm có ID trong cơ sở dữ liệu; ID lạ bị loại | P0 |
| F6 | Lập kế hoạch | Trả một trong ba kết quả: lịch đã kiểm tra, vô nghiệm, hoặc hết thời gian chưa kết luận | P0 |
| F7 | Giải thích vô nghiệm | Nêu ràng buộc mà khi nới riêng lẻ thì có lời giải; nếu không tìm thấy, nói rõ cần nới nhiều hơn một | P0 |
| F8 | Hiển thị | Lịch, bản đồ, giờ lái, chi phí, nguồn và ngày xác minh của địa điểm | P0 |
| F9 | Dự báo thời tiết | Lấy dự báo Open-Meteo trong 16 ngày tới, cảnh báo điểm và chặng bị ảnh hưởng; ngày xa hơn ghi "chưa có dự báo" | P0 |
| F10 | Chốt mục | Mục đã chốt giữ nguyên ngày và giờ bắt đầu, trừ khi người dùng mở khóa | P0 |
| F11 | Sửa lịch | Nhận sự cố bên ngoài và thay đổi tự phát theo mục 8; nhận được nhiều thay đổi cùng lúc; thay đổi từ câu tự do phải được xác nhận trước khi sửa | P0 |
| F12 | So sánh và giải thích | Liệt kê mục giữ, dời, bỏ, thêm; lý do lấy từ dữ liệu của bộ giải, LLM chỉ diễn đạt | P0 |
| F13 | Chấp nhận hoặc từ chối | Nếu từ chối, bản cũ vẫn xem được nhưng gắn nhãn "không còn hợp lệ" cùng lý do | P0 |
| F14 | Mở lại bằng liên kết | Mã ngẫu nhiên khó đoán, không cần đăng nhập | P1 |
| F15 | Hỗ trợ ô tô | Profile ô tô của OSRM và hệ số hiệu chỉnh riêng | P1 |
| F16 | Kiểm tra lại khi mở lịch | Chạy bộ kiểm tra với dự báo lưu chung tối đa 15 phút; nếu bị ảnh hưởng thì hiện cảnh báo và nút "Xem phương án sửa"; không gọi LLM và không tự giải lại | P0 |

## 6. Ràng buộc có cấu trúc

| Trường | Loại | Mặc định và cách hiểu |
|---|---|---|
| Ngày đi, số ngày (1–3) | Cứng | Hỏi nếu thiếu số ngày; thiếu ngày đi thì điền ngày mai, đánh dấu mặc định |
| Số người | Cứng | 2 người; mỗi xe chở tối đa 2 người |
| Điểm xuất phát, nơi ngủ | Cứng | Hỏi nếu thiếu điểm xuất phát; nơi ngủ trùng điểm xuất phát |
| Giờ hoạt động mỗi ngày | Cứng | 08:00–21:00, gồm cả thời gian về nơi ngủ |
| Ngân sách cả nhóm | Cứng nếu được nêu | Không giới hạn; gồm vé, tiền ăn, nhiên liệu; không gồm lưu trú |
| Giờ lái tối đa mỗi ngày | Cứng | 4 giờ |
| Lái liên tục tối đa | Cứng | 90 phút; điểm dừng từ 15 phút được tính là nghỉ |
| Đi trong mưa lớn | Cứng | Không chấp nhận |
| Địa điểm bắt buộc / cần tránh | Cứng | Rỗng |
| Nghỉ trưa | Cứng, tắt được | Nghỉ 60 phút tại một điểm dừng, bắt đầu 11:00–13:30 |
| Nghỉ tối | Cứng, tắt được | Nghỉ 60 phút, bắt đầu 17:30–20:00; chỉ áp dụng khi về nơi ngủ sau 20:00 |
| Tiền ăn | Tham số chi phí | 200.000 đồng/người/ngày, người dùng sửa được |
| Nhịp độ | Cứng | Vừa: tối đa 4 điểm tham quan/ngày; thong thả: 3; dày: 5 |
| Sở thích theo nhãn (0–3) | Mềm | 1 cho mọi nhãn |

- Nhãn sở thích lấy từ một danh sách cố định: danh thắng, di tích và kiến trúc, tâm linh, vườn và làng nghề, bảo tàng, chụp ảnh, gia đình. LLM ánh xạ lời người dùng sang trọng số nhãn; hệ thống không để LLM chấm điểm từng địa điểm.
- Chi phí = số người × (vé + tiền ăn mỗi ngày × số ngày) + số xe × quãng đường × đơn giá nhiên liệu. Đơn giá tạm tính 500 đồng/km.
- Giới hạn lái là **ngưỡng an toàn do người dùng đặt**, không phải nghĩa vụ pháp lý của xe cá nhân.
- Lịch chỉ ghi "Nghỉ ăn gần …" để người dùng tự chọn quán. Nếu không có quán ăn nào trên OSM trong 3 km, lịch nhắc mang theo đồ ăn.

## 7. Thiết kế hệ thống

### Phân vai

| Thành phần | Được làm | Không được làm |
|---|---|---|
| LLM | Trích xuất ràng buộc, chọn công cụ, hỏi lại, hiểu mô tả sự cố, diễn đạt lời giải thích | Đặt giờ, tính chi phí, xác nhận hợp lệ, tạo địa điểm |
| Bộ giải CP-SAT | Chọn, sắp thứ tự và đặt giờ điểm dừng | Gọi mạng hoặc LLM |
| Bộ kiểm tra | Tự tính lại mọi ràng buộc cứng từ dữ liệu thô | Dùng chung hàm ràng buộc với bộ giải |
| LangGraph | Điều phối, lưu trạng thái, dừng chờ người dùng | Chứa logic tối ưu |

```text
React + MapLibre ─ FastAPI ─ LangGraph ─┬─ LLM
                                       ├─ Công cụ: địa điểm (PostgreSQL)
                                       ├─ Công cụ: ma trận, tuyến đường (OSRM)
                                       ├─ Công cụ: dự báo (Open-Meteo)
                                       └─ Bộ giải → Bộ kiểm tra → Người dùng
```

### Luồng agent

Hệ thống dùng **một agent**, không dùng nhiều agent trò chuyện với nhau. Ở mỗi lượt, LLM quyết định gọi công cụ tra cứu địa điểm hoặc thời tiết, hỏi lại, đề nghị lập kế hoạch, hoặc đề nghị sửa. Mỗi lượt tối đa 6 lời gọi công cụ.

Các bước sau là cổng cố định mà LLM không thể bỏ qua: `xác nhận của người dùng → chọn ứng viên → bộ giải → bộ kiểm tra`. Nhờ vậy agent linh hoạt khi hiểu yêu cầu nhưng tất định khi bảo đảm ràng buộc.

### Công nghệ

**[Đã chốt]** LangGraph, OR-Tools, OpenStreetMap, OSRM, Open-Meteo, MapLibre, React, PostgreSQL, Python, FastAPI, OpenFreeMap và Docker Compose. Mô hình LLM được chọn bằng thử nghiệm nhỏ trước ngày 10/1; một phiên bản cố định dùng cho mọi hệ thống khi đánh giá.

### Bộ giải

Bài toán thuộc họ orienteering có khung giờ [13], [14]: chọn một tập con điểm dừng để tối đa điểm sở thích trong quỹ thời gian. Lập trình ràng buộc đã được dùng cho lớp bài toán này [15].

- Mỗi ngày là một vòng đi từ điểm đầu đến điểm cuối ngày, với các điểm dừng tùy chọn. Đơn vị thời gian là phút.
- Lọc 20–30 ứng viên bằng quy tắc tất định, có đủ điểm che mưa và đủ loại. Địa điểm bắt buộc và mọi mục trong kế hoạch hiện tại luôn được giữ lại.
- Mục tiêu khi lập: tối đa điểm sở thích, trừ phạt thời gian lái và thời gian chờ.
- Giới hạn 10 giây mỗi lần giải; ghi lại trạng thái. `UNKNOWN` là chưa kết luận, không phải vô nghiệm.
- Vô nghiệm trên tập ứng viên chưa chắc vô nghiệm thật. Hệ thống giải lại với **toàn bộ** địa điểm trước khi báo cho người dùng.
- Khi giải thích vô nghiệm, mỗi lần thử nới một ràng buộc có giới hạn 3 giây.

### Bộ kiểm tra

Đầu vào gồm kế hoạch, ràng buộc đã xác nhận và bản chụp dữ liệu. Đầu ra là danh sách vi phạm có mã lỗi, bao phủ: địa điểm tồn tại và không trùng; không chồng giờ; đủ thời gian di chuyển; giờ mở cửa; ngân sách; giờ lái; mưa; khoảng nghỉ ăn; nhịp độ; địa điểm bắt buộc và cần tránh; mục đã chốt; phần đã đi không đổi; sự cố đang hiệu lực.

Nếu kế hoạch mới có vi phạm, hệ thống ghi log và báo lỗi, không nhờ LLM vá.

### Lưu trữ

Các bảng `places`, `trips`, `plans`, `disruptions` và checkpoint của LangGraph. Mỗi kế hoạch lưu ràng buộc, bản chụp dữ liệu, kết quả kiểm tra và `parent_plan_id` để kiểm tra lại được.

### Yêu cầu phi chức năng

- **Thời gian:** P95 lập ≤ 30 giây, sửa ≤ 15 giây, tính từ lúc xác nhận.
- **Riêng tư:** không yêu cầu tên, số điện thoại hay tài khoản; thông báo rằng nội dung yêu cầu được gửi tới nhà cung cấp LLM.
- **Bảo mật:** khóa API chỉ ở máy chủ; giới hạn tần suất và độ dài đầu vào; đầu ra LLM phải đúng schema; LLM không có công cụ ghi dữ liệu.
- **Khi dịch vụ ngoài lỗi:** mất Open-Meteo vẫn lập được lịch với cảnh báo "không có dữ liệu thời tiết"; mất OSRM thì dừng và báo lỗi, không tự đoán thời gian.

### Chi phí và khả năng mở rộng

"Động" nghĩa là lịch thích ứng khi điều kiện thay đổi, không phải tính lại theo đồng hồ.

- **Bộ nhớ đệm thời tiết dùng chung:** chia địa bàn thành lưới 36 ô, mỗi ô khoảng 10 km. Khi có người mở lịch và dữ liệu đã quá 15 phút, hệ thống lấy lại cả lưới trong một yêu cầu; những người mở cùng lúc dùng chung kết quả. Không ai mở thì không gọi.
- **Giới hạn gọi:** nếu tính mỗi ô là một lượt và lấy 16 ngày dự báo, mức tối đa khoảng 4.000 lượt/ngày và 119.000 lượt/tháng. Mức này dưới hạn miễn phí 10.000/ngày và 300.000/tháng của Open-Meteo, và không tăng theo số người dùng. Gói miễn phí chỉ dành cho mục đích phi thương mại.
- **Khi không lấy được dữ liệu mới:** dùng bản cũ tối đa 3 giờ và ghi rõ thời điểm cập nhật; quá thời gian này thì báo "không có dữ liệu thời tiết".
- **LLM:** chỉ được gọi khi người dùng nhắn tin hoặc xem giải thích. Đây là chi phí API duy nhất tăng theo mức sử dụng.
- **Bộ giải:** là nút thắt khi nhiều lịch cùng bị ảnh hưởng. Chỉ giải khi người dùng bấm xem, xử lý qua hàng đợi có giới hạn số việc chạy đồng thời. Khi quá tải, có thể dùng cách sửa tham lam B4, vẫn qua bộ kiểm tra.
- **Phép đo:** báo cáo thời gian kiểm tra 1.000 lịch và số lượt giải mỗi phút trên máy thử nghiệm. Không tuyên bố số người dùng phục vụ được nếu chưa đo.

## 8. Sửa kế hoạch

### Hàm mục tiêu

`tối đa: điểm lập kế hoạch − λ × mức thay đổi`

| Thay đổi so với bản cũ | Mức phạt khởi điểm |
|---|---|
| Bỏ một mục vẫn còn khả thi | 10 |
| Chuyển sang ngày khác | 5 |
| Đảo thứ tự một cặp trong cùng ngày | 3 |
| Lệch giờ bắt đầu | 1 cho mỗi 15 phút |
| Thêm mục mới | 2; miễn phạt nếu lấp chỗ một mục buộc phải bỏ |

- "Còn khả thi" nghĩa là sau sự cố, mục đó vẫn ghé được riêng lẻ trong đúng ngày cũ.
- `λ` được chọn trên tập phát triển rồi khóa trước khi chạy tập kiểm thử. Báo cáo cả đường cong đánh đổi, không chỉ một điểm.
- Chỉ nói "tối ưu" khi bộ giải trả `OPTIMAL`, và chỉ theo hàm mục tiêu và tập ứng viên này.
- Mục đã qua hoặc đang diễn ra không đổi. Nếu mục đã chốt khiến bài toán vô nghiệm, hệ thống hỏi người dùng muốn mở khóa mục nào.

### Sự cố bên ngoài

| Sự cố | Đầu vào | Tác động |
|---|---|---|
| Mưa lớn | Khu vực, khung giờ; người dùng kích hoạt hoặc từ dự báo | Cấm điểm ngoài trời và chặng xe máy qua khu vực trong khung giờ; có thể chờ ở điểm trong nhà |
| Điểm đóng cửa | Địa điểm, khung giờ | Bỏ khung mở cửa tương ứng |
| Trễ lịch | Số phút, điểm đang ở | Dời mốc bắt đầu của phần còn lại |
| Đường khó đi | Khu vực, mức độ | Cấm các chặng cắt khu vực, hoặc nhân thời gian lên 2 |

### Thay đổi tự phát

LLM chuyển câu nói thành thay đổi trên các trường ở mục 6. Người dùng xác nhận trước khi bộ giải chạy.

| Ví dụ | Trường thay đổi |
|---|---|
| "Dậy muộn rồi, 10 giờ mới đi được" | Mốc bắt đầu của phần còn lại |
| "Mệt quá, chiều đi nhẹ thôi" | Nhịp độ; hỏi lại nếu chưa rõ là bớt điểm hay đi gần hơn |
| "Ở đây thêm một tiếng nữa" | Thời lượng của điểm đang thăm |
| "5 giờ chiều phải về" | Giờ kết thúc ngày |
| "Bỏ chỗ này, thêm một bảo tàng" | Địa điểm cần tránh, trọng số sở thích |
| "Còn 500 nghìn thôi" | Ngân sách còn lại |

Hai nhóm dùng chung bộ giải, hàm phạt và bộ kiểm tra. Khác biệt nằm ở đầu vào: sự cố có tác động đã định sẵn, còn thay đổi tự phát phụ thuộc vào việc hiểu đúng câu nói. Một yêu cầu không thể đáp ứng thì hệ thống nêu ràng buộc gây xung đột, không âm thầm bỏ qua.


- Nếu không thể tránh mưa, hệ thống hỏi người dùng có chấp nhận đi mưa không. Nếu có, thời gian chặng nhân 1,3.
- Quyết định 18/2021/QĐ-TTg [17] phân loại mưa lớn theo tổng lượng trên 50 mm trong 24 giờ; chưa tìm thấy ngưỡng chính thức theo giờ. Đề tài dùng 8 mm/giờ làm **ngưỡng thử nghiệm** cho cảnh báo từ dự báo, không gọi là chuẩn khí tượng. Benchmark cho sẵn khung giờ mưa nên không phụ thuộc ngưỡng này.
- Sự cố đường không tìm tuyến vòng mới. Giới hạn này có thể khiến hệ thống bỏ một điểm vẫn đi vòng được.

## 9. Dữ liệu

- **Quy mô:** **40 điểm du lịch**, tối thiểu 30 nếu chậm; không thu thập quán ăn. Phân bổ: trung tâm 15, vùng gần 11, hướng bắc – tây bắc 4, hướng đông – đông nam 4, hướng nam – tây nam 6. Chỉ tăng lên 50 khi 40 điểm đầu đã xác minh xong. Danh sách dự kiến nằm trong [tổng quan tài liệu](tong-quan-tai-lieu.md).
- **Tiêu chí chọn:** đang đón khách, xe máy tới được, có nguồn kiểm tra được; ưu tiên di tích và danh thắng đã xếp hạng, rồi điểm do cơ quan du lịch giới thiệu, sau đó là điểm có trong ít nhất hai cẩm nang. Không loại nào vượt quá 40%.
- **Khi nào dừng thêm điểm:** nhập theo đợt và chạy lại cùng một bộ yêu cầu; dừng khi số ca có lịch và điểm sở thích gần như không tăng.
- **Trường bắt buộc:** tên, tọa độ, loại, nhãn, giờ mở cửa theo thứ, ngoại lệ ngày lễ, giá vé, thời lượng, trong nhà/ngoài trời, nguồn và ngày xác minh. Các thác và hồ không có giờ mở cửa rõ ràng chỉ được xếp trong khoảng có ánh sáng ban ngày, và phải có nguồn xác nhận đang đón khách.
- **Nguồn giờ mở cửa:** Chưa tìm thấy bảng giờ mở cửa chính thức cho cả khu vực. Một trang khách sạn địa phương có giờ của 13 điểm trong danh sách dự kiến [20]; giá vé giữa các trang lệch nhau, nên mỗi điểm phải đối chiếu hai nguồn hoặc gọi điện. Danh sách gốc lấy từ 14 di tích, danh thắng cấp quốc gia [21]. Không sao chép hàng loạt từ Google Places vì chính sách hạn chế lưu trữ. Địa điểm thiếu nguồn cho giờ mở cửa bị loại, không để LLM điền.
- **Di chuyển:** OSRM tự chạy, nhân hệ số riêng cho nội thành, đường bằng và đường đèo và cộng 10 phút gửi xe mỗi điểm. Hiệu chỉnh bằng khoảng 20 cặp điểm đối chiếu thủ công, ở cả giờ cao điểm và thấp điểm. Kết quả luôn ghi là ước tính.
- **Đường cho xe máy:** dùng profile OSRM riêng, chặn mọi đường cao tốc và đường gắn thẻ cấm xe máy. Đo trên OSM ngày 20/12/2026 có khoảng 38 km cao tốc (tính cả hai chiều) nhưng chỉ 0,1 km đường khác mang thẻ cấm xe máy. Dữ liệu cấm ngoài cao tốc vì vậy có thể còn thiếu và phải kiểm tra tay. Kiểm thử tự động phải xác nhận không tuyến nào đi qua đoạn bị chặn.
- **Giấy phép:** ghi nguồn OpenStreetMap, OpenFreeMap/OpenMapTiles và Open-Meteo. Phần benchmark dẫn xuất từ OSM được công bố theo điều kiện của giấy phép ODbL.

## 10. Benchmark và đánh giá

### Bộ dữ liệu: 120 tình huống

Cách chia loại sự cố và chỉ số thay đổi thứ tự tham khảo TripTide [16].

| Nhóm | Tổng | Phát triển | Kiểm thử |
|---|---|---|---|
| Lập: khả thi | 45 | 7 | 38 |
| Lập: vô nghiệm | 10 | 2 | 8 |
| Lập: mơ hồ | 15 | 3 | 12 |
| Sửa: sự cố bên ngoài | 21 | 3 | 18 |
| Sửa: thay đổi tự phát | 21 | 3 | 18 |
| Sửa: kết hợp cả hai | 8 | 2 | 6 |
| **Tổng** | **120** | **20** | **100** |

- 20 ca thử nghiệm của tuần 21–27/12 là dữ liệu phát triển **riêng**, không nằm trong 120 ca.
- Ít nhất 30 câu lập kế hoạch do 5–8 người khác viết, không chứa thông tin cá nhân. Kết quả trên câu thật và câu tự soạn được báo cáo tách riêng.
- Câu đổi ý được viết độc lập với mã nguồn; ít nhất một nửa do người khác viết.
- Ràng buộc chuẩn gán tay. Ca vô nghiệm được xây từ một mâu thuẫn ghi rõ bằng lời, rồi mới đối chiếu bằng bộ giải, để tránh lấy chính hệ thống làm đáp án. Ít nhất 6 ca sửa trong tập kiểm thử là vô nghiệm, chia đều cho hai nguyên nhân.
- Mỗi ca có bản chụp địa điểm, di chuyển và thời tiết. Khi đánh giá không gọi OSRM hay Open-Meteo.

### Hệ thống so sánh

| Mã | Lập kế hoạch | Sửa kế hoạch |
|---|---|---|
| **B1** | LLM một lượt, nhận cùng ứng viên và ma trận | LLM một lượt, nhận cùng kế hoạch cũ và thay đổi |
| **B2** | B1 + phản hồi từ bộ kiểm tra, tối đa 3 vòng | B1 + phản hồi, tối đa 3 vòng |
| **B3** | Không áp dụng | Bộ giải lập lại phần còn lại, `λ = 0` |
| **B4** | Không áp dụng | Sửa tham lam: bỏ mục vi phạm, đẩy giờ, bỏ thêm mục điểm thấp nếu cần, rồi chèn điểm tốt nhất còn vừa |
| **S** | Hệ thống đề xuất | Bộ giải với `λ` đã chọn |

- Mọi hệ thống đều phải giữ mục đã chốt và phần đã đi, và nhận cùng kế hoạch ban đầu.
- B4 là đối thủ quan trọng nhất của S: nếu B4 đủ tốt, dùng bộ giải để sửa là không cần thiết.
- S được chạy thêm với ràng buộc chuẩn thay cho đầu ra của LLM để trả lời RQ3.

### Chỉ số

Đầu ra được chấm bằng **ràng buộc chuẩn**, không phải ràng buộc do hệ thống tự trích xuất.

| Chỉ số | Định nghĩa | Mục tiêu của S |
|---|---|---|
| Lập hợp lệ | Ca khả thi có kế hoạch thỏa mọi ràng buộc cứng / tổng ca khả thi; lỗi và hết giờ là thất bại | ≥ 85% |
| Sửa hợp lệ | Như trên, cho ca sửa khả thi; báo cáo riêng theo hai nguyên nhân | ≥ 95% với thay đổi đã chuẩn hóa |
| Thỏa từng ràng buộc | Số ràng buộc cứng được thỏa / tổng số áp dụng | Báo cáo |
| Trích xuất đúng | F1 theo trường ràng buộc | ≥ 0,90 |
| Hiểu đúng thay đổi | F1 theo trường bị thay đổi, chỉ tính câu đổi ý tự phát | ≥ 0,90 |
| Nhận biết vô nghiệm | Số ca lập vô nghiệm được báo đúng; kèm số ca báo nhầm | ≥ 7/8 |
| Hỏi lại đúng | Số ca mơ hồ được hỏi đúng trường thiếu | ≥ 10/12 |
| Điểm sở thích | Tổng điểm nhãn của các điểm được ghé / điểm tốt nhất bộ giải tìm được khi chạy 10 phút | Giảm ≤ 10% so với B3 |
| Tỷ lệ giữ | Mục cũ còn khả thi, không bị chốt, được giữ đúng ngày / tổng số mục như vậy | Cao hơn B3 ≥ 10 điểm % |
| Đổi thứ tự, lệch giờ | Edit distance chuẩn hóa; số phút lệch trung bình của mục được giữ | Thấp hơn B3 |
| Thời gian, chi phí | P50, P95; token và số tiền mỗi lần lập, mỗi lần sửa | Theo mục 7; báo cáo chi phí |

### Bảo đảm kết quả đáng tin

- Tỷ lệ giữ cao hơn B3 là điều dễ đoán vì S được thiết kế để làm vậy. Kết luận phải dựa trên **cả ba** yếu tố: sửa thành công, tỷ lệ giữ và điểm sở thích, so với cả B3 và B4.
- Chỉ số ổn định được tính trên các ca mà mọi hệ thống đang so sánh đều sửa thành công, luôn kèm tỷ lệ sửa thành công.
- Hệ thống dùng LLM chạy 3 lần. Báo cáo khoảng tin cậy bằng bootstrap theo cặp, lấy mẫu theo ca.
- Mỗi nguyên nhân sửa lịch chỉ có 18 ca kiểm thử đơn, nên khác biệt giữa hai nhóm chỉ mang tính mô tả.
- Kiểm tra tay 20 kế hoạch để phát hiện lỗi của chính bộ kiểm tra.
- Đánh giá chính cần khoảng 1.700 lời gọi LLM, chưa kể vòng gọi công cụ. Chi phí được đo trên tập phát triển và đặt trần trước khi chạy chính thức.
- Không chỉnh hệ thống sau khi xem kết quả kiểm thử. Không đạt mục tiêu thì vẫn báo cáo đúng.

**Khảo sát nhỏ (P1):** 8–10 người tự nguyện xem các cặp bản sửa đã ẩn tên hệ thống và chọn bản ít xáo trộn hơn, bản muốn dùng hơn. Mục đích là kiểm tra mức phạt có khớp với cảm nhận của người dùng không. Không thu thập thông tin cá nhân.

## 11. Kế hoạch thực hiện

Kế hoạch hoàn tất vào 7/3/2027, phần còn lại của tháng 3 là dự phòng. Các chương lý thuyết và thiết kế được viết song song từ tháng 1.

| Thời gian | Việc | Kết quả |
|---|---|---|
| 21–27/12 | Bộ giải, sửa kế hoạch, B4, 20 điểm du lịch, 20 ca thử; OSRM xe máy | **Cổng quyết định** |
| 28/12–10/1 | Đủ dữ liệu địa điểm, hoàn thiện bộ kiểm tra, chọn mô hình LLM | Module chạy bằng JSON |
| 11–24/1 | LangGraph, trích xuất, hỏi lại, thời tiết và bộ nhớ đệm; thu thập câu từ người khác | Chạy trọn luồng bằng API |
| 25/1–4/2 | Website, bản đồ, so sánh trước/sau | Demo trọn luồng |
| 5–11/2 | Nghỉ Tết (mùng 1 là 6/2) | Không giao việc |
| 12–21/2 | Hoàn tất và khóa benchmark; B1, B2 | Bộ 120 ca |
| 22–28/2 | Chạy đánh giá, đo tải, phân tích lỗi, khảo sát nhỏ nếu kịp | Bảng và biểu đồ |
| 1–7/3 | Báo cáo, hướng dẫn triển khai, diễn tập | Bản nộp |

**Cổng quyết định ngày 27/12**, trên 20 ca thử:

1. So với B3, S giữ kế hoạch tốt hơn ít nhất 10 điểm phần trăm, điểm sở thích giảm không quá 10%, và P95 thời gian giải không quá 10 giây. Không đạt thì sửa mô hình trước khi làm website.
2. So với B4, S sửa được nhiều hơn ít nhất 2 ca, hoặc có điểm sở thích cao hơn ít nhất 5% trong khi tỷ lệ giữ không thấp hơn quá 5 điểm phần trăm. Không đạt thì đề tài vẫn tiếp tục, nhưng trọng tâm chuyển sang benchmark và kết luận rằng cách tham lam là đủ trong điều kiện đã thử.

**Thứ tự cắt khi chậm:** F15 → F14 → khảo sát nhỏ → giảm còn 30 địa điểm → giảm còn 100 ca. Không cắt bộ kiểm tra, phần sửa kế hoạch, B1, B3 và B4.

## 12. Rủi ro

| Rủi ro | Cách xử lý |
|---|---|
| Đóng góp bị cho là trùng với công trình trước | Nêu rõ WHADRO và các hệ thống tương tự; tập trung vào so sánh trên dữ liệu Đà Lạt và vùng phụ cận và hai nguyên nhân sửa lịch |
| LLM hiểu sai yêu cầu hoặc câu đổi ý mơ hồ | Thẻ xác nhận trên website; trong benchmark đo riêng và không xác nhận hộ |
| Giờ mở cửa sai, nhất là dịp Tết và lễ hội | Nguồn, ngày xác minh, trường ngoại lệ; khuyên người dùng gọi xác nhận |
| Thời gian di chuyển quá lạc quan | Hệ số hiệu chỉnh, thời gian đệm, ghi rõ là ước tính |
| Thẻ cấm xe máy trên OSM thiếu hoặc sai | Luôn chặn cao tốc; kiểm tra tay các tuyến trong benchmark; nhắc người dùng theo biển báo thực tế |
| Không biết ngay khi đèo bị đóng hoặc thông xe | Không tuyên bố có dữ liệu đường trực tiếp; nhập sự cố thủ công, ghi nguồn và ngày; dùng các vụ đóng đèo cũ làm kịch bản |
| Máy phát triển thiếu RAM khi chạy OSRM, cơ sở dữ liệu và website cùng lúc | Xử lý bản đồ riêng một lần; giới hạn số việc giải đồng thời; không đo hiệu năng khi máy đang chạy việc khác |
| Bộ giải chậm với chuyến 3 ngày | Đo ngay tuần đầu; giảm số ứng viên |
| Các điểm trung tâm nằm sát nhau nên sửa lịch quá dễ | Ít nhất một nửa số ca có điểm xa; báo cáo riêng ca trung tâm và ca đi xa |
| Ít bảo tàng để trú mưa ở các hướng xa | Cho phép đổi giờ, đổi ngày hoặc để trống; đo số ca không còn điểm thay |
| Tháng 3 gần như không mưa khi bảo vệ | Demo tình huống tự đổi ý trực tiếp; mưa dùng dữ liệu cũ hoặc nút mô phỏng |
| Một người làm, trùng dịp Tết | Cổng quyết định sớm và thứ tự cắt đã định |

## 13. Sản phẩm bàn giao

1. Website demo theo kịch bản ở mục 4.
2. Module agent, bộ giải và bộ kiểm tra, có kiểm thử cho từng ràng buộc cứng và từng loại sự cố.
3. Benchmark 120 ca, bản chụp dữ liệu, mã của các baseline và script đánh giá chạy bằng một lệnh.
4. Báo cáo đánh giá và tài liệu triển khai bằng Docker Compose.

**Hướng phát triển:** quét thời tiết định kỳ và gửi thông báo; cung Đà Lạt – Nha Trang hoặc Đà Lạt – Phan Rang để thử khả năng tổng quát; sau đó mở rộng ra các tỉnh khác.

## 14. Tài liệu tham khảo

1. J. Xie và cộng sự. *TravelPlanner: A Benchmark for Real-World Planning with Language Agents.* ICML 2024. [arXiv:2402.01622](https://arxiv.org/abs/2402.01622)
2. Y. Hao và cộng sự. *Large Language Models Can Solve Real-World Planning Rigorously with Formal Verification Tools.* NAACL 2025. [arXiv:2404.11891](https://arxiv.org/abs/2404.11891)
3. J.-J. Shao và cộng sự. *ChinaTravel: An Open-Ended Travel Planning Benchmark with Compositional Constraint Validation for Language Agents.* ICLR 2026. [arXiv:2412.13682](https://arxiv.org/abs/2412.13682)
4. X. Yuan và cộng sự. *Replan, Repair, or Edit? A Unified Empirical Evaluation of Travel Agents for Itinerary Revision under Resource Disruptions.* 2026. [arXiv:2609.19654](https://arxiv.org/abs/2609.19654)
5. VietnamPlus. *Lâm Đồng sôi động mùa du lịch cuối năm với chuỗi lễ hội và sắc hoa.* 2026. [Liên kết](https://www.vietnamplus.vn/lam-dong-soi-dong-mua-du-lich-cuoi-nam-voi-chuoi-le-hoi-va-sac-hoa-post1146378.vnp)
6. S. Wishal, C. Silver. *WHADRO: Weather-Uncertainty-Aware, Hotel-Anchored Dynamic Route Optimization for One-Day Tourist Itineraries.* Bản thảo, 2026. [arXiv:2612.21082](https://arxiv.org/abs/2612.21082)
7. Z. Ye, X. Lin. *ROAM: Retrieval-Augmented Optimization for Feasible Multi-Day Itinerary Planning.* Bản thảo, 2026. [arXiv:2611.09407](https://arxiv.org/abs/2611.09407)
8. T. H. Le, A. Ismail, Q. P. Ha. *Ambient-Aware Tourism Itinerary Optimization Using Multi-Source Data: A Case Study of Vietnam.* EIER 2026. [doi:10.3390/engproc2026164016](https://doi.org/10.3390/engproc2026164016)
9. *AI Travel Optimizer (AIAI).* Mã nguồn, phiên bản `44cbd01`, 12/2026. [GitHub](https://github.com/Bthangnguyen/AIAI)
10. *VISTRA: Visual Intelligence System for Travel Recommendation & Agents.* Mã nguồn, 2026. [GitHub](https://github.com/vuog23/visual-Intelligence-system-4-travel-recommendation-agents)
11. M. Fox, A. Gerevini, D. Long, I. Serina. *Plan Stability: Replanning versus Plan Repair.* ICAPS 2006. [AAAI](https://aaai.org/papers/icaps-06-022-plan-stability-replanning-versus-plan-repair/)
12. T. Müller, H. Rudová, R. Barták. *Minimal Perturbation Problem in Course Timetabling.* 2005. [doi:10.1007/11593577_8](https://doi.org/10.1007/11593577_8)
13. P. Vansteenwegen, W. Souffriau, D. Van Oudheusden. *The Orienteering Problem: A Survey.* EJOR, 2011. [doi:10.1016/j.ejor.2010.03.045](https://doi.org/10.1016/j.ejor.2010.03.045)
14. D. Gavalas và cộng sự. *A Survey on Algorithmic Approaches for Solving Tourist Trip Design Problems.* Journal of Heuristics, 2014. [doi:10.1007/s10732-014-9242-5](https://doi.org/10.1007/s10732-014-9242-5)
15. R. Gedik và cộng sự. *A Constraint Programming Approach for the Team Orienteering Problem with Time Windows.* Computers & Industrial Engineering, 2017. [doi:10.1016/j.cie.2017.03.017](https://doi.org/10.1016/j.cie.2017.03.017)
16. P. Karmakar và cộng sự. *TripTide: A Benchmark for Adaptive Travel Planning under Disruptions.* Findings of ACL 2026. [doi:10.18653/v1/2026.findings-acl.2002](https://doi.org/10.18653/v1/2026.findings-acl.2002)
17. Quyết định 18/2021/QĐ-TTg về dự báo, cảnh báo, truyền tin thiên tai và cấp độ rủi ro thiên tai. [LuatVietnam](https://luatvietnam.vn/tai-nguyen/quyet-dinh-18-2021-tt-ttg-du-bao-canh-bao-truyen-tin-thien-tai-va-cap-do-rui-ro-thien-tai-201322-d1.html)
18. VnExpress. *Đèo Prenn và Ngoạn Mục lên Đà Lạt sạt lở.* 2025. [Liên kết](https://vnexpress.net/sat-lo-deo-prenn-4964821.html)
19. Nhân Dân. *Lâm Đồng: Thông đèo D'Ran, các cửa ngõ vào Đà Lạt cơ bản thông suốt.* 2025. [Liên kết](https://nhandan.vn/lam-dong-thong-deo-dran-cac-cua-ngo-vao-da-lat-co-ban-thong-suot-post929492.html)
20. Merperle Dalat Hotel. *Địa điểm du lịch Đà Lạt: giá vé, giờ mở cửa.* 2026. [Liên kết](https://merperle.vn/vi/properties/merperle-dalat-hotel/articles/chon-diem-tham-quan-da-lat-theo-khu-vuc)
21. Wikipedia. *Danh sách Di tích quốc gia Việt Nam*; cần đối chiếu quyết định gốc. [Liên kết](https://vi.wikipedia.org/wiki/Danh_s%C3%A1ch_Di_t%C3%ADch_qu%E1%BB%91c_gia_Vi%E1%BB%87t_Nam)
