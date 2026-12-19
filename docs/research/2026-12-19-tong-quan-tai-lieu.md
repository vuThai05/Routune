# Tổng quan tài liệu: agent lập và sửa lộ trình road trip Hà Nội

Ngày tra cứu: 19/12/2026. Mục nào chưa đọc toàn văn hoặc chưa kiểm chứng đều được ghi rõ.

## 1. Nghiên cứu liên quan

| Công trình | Nội dung chính | Ý nghĩa với đề tài | Mức đã đọc |
|---|---|---|---|
| [TravelPlanner](https://arxiv.org/abs/2402.01622) (2024) | GPT-4-Turbo chỉ đạt 0,6% kế hoạch thỏa mọi ràng buộc (chế độ hai giai đoạn) | Động cơ: LLM đơn lẻ không đủ | Tóm tắt gốc |
| [LLM + Z3](https://arxiv.org/abs/2404.11891) (NAACL 2025) | LLM dịch yêu cầu thành bài toán ràng buộc, solver giải; đạt 93,9% trên TravelPlanner | Chứng minh hướng LLM + solver | Tóm tắt gốc |
| [ChinaTravel](https://arxiv.org/abs/2412.13682) (ICLR 2026) | Với truy vấn do người thật viết, neuro-symbolic chỉ đạt 37,0%, khoảng 10 lần LLM thuần | Hiểu yêu cầu tự do khó hơn nhiều so với truy vấn mẫu | Tóm tắt gốc |
| [TripTide](https://arxiv.org/abs/2510.21329) (ACL Findings 2026) | 1.000 truy vấn kèm gián đoạn, LLM tự sửa; đo độ lệch ngữ nghĩa, không gian, thứ tự | Mượn cách phân loại gián đoạn và chỉ số edit distance theo thứ tự | Khoảng 40% toàn văn |
| [Replan, Repair, or Edit?](https://arxiv.org/abs/2609.19654) (9/2026) | 700 ca gián đoạn, so sánh ba chiến lược | Gần đề tài nhất, xem mục 2 | Toàn văn |
| [TREK](https://arxiv.org/abs/2607.26977) (2026) | 800 nhiệm vụ, 267 nhiệm vụ chứng minh được là vô nghiệm, bộ chấm tất định | Benchmark cần có cả ca vô nghiệm | Tóm tắt gốc |
| [WHADRO](https://arxiv.org/abs/2612.21082) (bản thảo, 12/2026) | Lộ trình một ngày có khung giờ và thời tiết; phạt thay đổi gồm bỏ, thêm, đảo thứ tự; có giao diện cho LLM | **Trùng trực tiếp với ý phạt thay đổi**, xem mục 2 | Toàn văn |
| [ROAM](https://arxiv.org/abs/2611.09407) (bản thảo, 11/2026) | Nhiều ngày, thời tiết, giờ mở cửa, agent sửa theo lời nói; dùng heuristic | Hệ thống tương tự, không có CP-SAT | Tóm tắt gốc |
| [Le và cộng sự](https://doi.org/10.3390/engproc2026164016) (EIER 2026) | CP-SAT nhiều ngày với dữ liệu môi trường Việt Nam, 200 kịch bản, 29 điểm | CP-SAT cho du lịch Việt Nam đã có | Một phần toàn văn |
| [AIAI](https://github.com/Bthangnguyen/AIAI), [VISTRA](https://github.com/vuog23/visual-Intelligence-system-4-travel-recommendation-agents) (mã nguồn) | Trợ lý lập lịch tiếng Việt; VISTRA công bố benchmark 600 ca Anh–Việt | Sản phẩm và benchmark tiếng Việt đã có | AIAI: mã nguồn phần liên quan; VISTRA: README |

Về mô hình toán, bài toán thuộc họ Tourist Trip Design Problem / Team Orienteering Problem with Time Windows: chọn tập con điểm tham quan có điểm thưởng, trong quỹ thời gian và khung giờ mở cửa. Xem [khảo sát 2025](https://arxiv.org/abs/2512.16865). Survey của Gavalas et al. (2014), Gunawan et al. (2016) và bài constraint programming của Gedik et al. (2017) cần được đọc trước khi viết chương cơ sở lý thuyết.

## 2. Khoảng trống

"Replan, Repair, or Edit?" đo được đánh đổi sau ở ca một gián đoạn:

| Chiến lược | Thành công tổng | Giữ nguyên kế hoạch | Số chỉnh sửa TB |
|---|---|---|---|
| Lập lại toàn bộ (LLM + Z3) | 97,0% | 65,35% | 6,628 |
| Sửa theo phân cấp (IPyHOPPER) | 96,8% | 92,67% | 1,000 |
| LLM sửa cục bộ (iTIMO) | 87,8% | 92,59% | 1,003 |

Với gián đoạn kép: 93,0% / 89,0% / 67,0% (iTIMO dùng Gemini; dùng DeepSeek đạt 75,5%).

Bài này **không** tối ưu độ giống kế hoạch cũ trong solver, không chứng minh được sửa tối thiểu, và không có giới hạn giờ lái, thời tiết hay khung giờ mở cửa.

**Đính chính (19/12/2026, sau lượt tìm thứ hai):** phạt thay đổi trong hàm mục tiêu **không phải điểm mới**. WHADRO đã làm cho lộ trình du lịch; trước đó có [plan stability](https://aaai.org/papers/icaps-06-022-plan-stability-replanning-versus-plan-repair/) (ICAPS 2006) và [minimal perturbation](https://doi.org/10.1007/11593577_8) (2005). Cũng đã có benchmark du lịch tiếng Việt, nên không tuyên bố "đầu tiên".

WHADRO cho tín hiệu ban đầu về đánh đổi: khi tăng trọng số phạt từ 0 lên 0,3, độ xáo trộn giảm từ 0,56 xuống 0,37 và lợi ích không khác biệt có ý nghĩa so với kế hoạch tĩnh; mức phạt từ 1 trở lên làm giảm lợi ích. Kết quả này chỉ trên dữ liệu tổng hợp, một ngày, đi ô tô.

Đóng góp có thể bảo vệ: **so sánh có kiểm soát bốn chiến lược sửa trên dữ liệu Hà Nội, cho chuyến xe máy nhiều ngày, kèm benchmark tiếng Việt và phân tích lỗi đầu-cuối**. Khi CP-SAT trả `OPTIMAL`, mức thay đổi là tối ưu theo mô hình; khi chỉ trả `FEASIBLE` thì không được tuyên bố như vậy ([tài liệu CP-SAT](https://developers.google.com/optimization/cp/cp_solver)).

### So sánh với AIAI

Đọc mã nguồn phiên bản `44cbd01` (13/12/2026), không chạy thử.

| Khía cạnh | AIAI | Đề tài |
|---|---|---|
| Kiến trúc LLM + OR-Tools + OSRM | Có | Có, **không phải điểm khác biệt** |
| Sửa lịch qua chat, tính lại tuyến từ vị trí hiện tại | Có, trong ngày hiện tại | Có, trên phần còn lại của cả chuyến |
| Mức thay đổi so với lịch cũ | Không thấy đo hay đưa vào mục tiêu | Có trong mục tiêu và chỉ số |
| Giờ mở cửa và mục bắt buộc khi tính lại | `layer4_client.re_route` không gửi `time_window` và `is_locked` | Là ràng buộc cứng |
| Kiểm tra cuối | Kiểm tra chất lượng trước khi chèn giờ nghỉ và tính lại giờ; chủ yếu là cảnh báo | Kiểm tra độc lập trên kế hoạch cuối, chặn nếu vi phạm |
| Giờ mở cửa | Một khung cho mỗi địa điểm | Theo thứ và ngày lễ |
| Phương tiện trong bộ giải | Đi bộ, taxi, xe buýt | Xe máy, có đường cấm |
| Mưa | Nút "Trời mưa" trên ứng dụng; dữ liệu thời tiết hiển thị là dữ liệu giả | Dự báo Open-Meteo; mưa cấm cả điểm và chặng đường |
| Đánh giá | Kiểm thử phần mềm; không tìm thấy benchmark so sánh | 120 ca, bốn chiến lược sửa |

## 3. Dữ liệu và công cụ

**OpenStreetMap, đo trực tiếp qua Overpass ngày 19/12/2026** (địa giới `VN-HN`, chỉ tính đối tượng có tên):

| Nhóm | Số lượng | Có giờ mở cửa | Ngoài lõi đô thị* |
|---|---|---|---|
| Điểm tham quan, di tích | 345 | 24 (7%) | 108 |
| Nhà hàng | 1.604 | 335 (21%) | 99 |
| Cà phê | 1.247 | 251 (20%) | 79 |
| Đồ ăn nhanh | 290 | 49 (17%) | 17 |
| Lưu trú | 786 | 37 (5%) | 68 |
| Trạm xăng | 221 | 7 (3%) | 122 |

*Ngoài khung 20,95–21,10°N, 105,75–105,92°E (khung tự chọn, chỉ để ước lượng). Chỉ 20/345 điểm tham quan có thẻ `fee`, 5/345 có `charge`.

Hệ quả: OSM đủ làm nền bản đồ và tọa độ, **không đủ** làm nguồn giờ mở cửa hay giá vé. Cần tập địa điểm tự biên soạn, mỗi trường có nguồn và ngày xác minh.

- **Google Places** không thay thế được bằng cách tải hàng loạt: chỉ place ID được lưu vô thời hạn, tọa độ tối đa 30 ngày ([chính sách](https://developers.google.com/maps/documentation/places/web-service/policies)).
- **OSRM**: `table` trả ma trận thời gian (giây) và quãng đường (mét) ([API](https://project-osrm.org/docs/v5.24.0/api/)). Tài liệu không nói có giao thông trực tiếp, nên coi là thời gian tĩnh và cần hệ số theo khung giờ cùng thời gian đệm. Không tìm thấy profile xe máy dựng sẵn; cần profile Lua riêng và một bộ dữ liệu xử lý riêng ([tài liệu profile](https://project-osrm.org/docs/v26.6.1/profiles)).
- **Open-Meteo**: dự báo tối đa 16 ngày, có mưa và xác suất mưa theo giờ, gió giật, nhiều tọa độ trong một lời gọi ([docs](https://open-meteo.com/en/docs)). Miễn phí cho mục đích phi thương mại, 10.000 lời gọi/ngày, bắt buộc ghi nguồn ([điều khoản](https://open-meteo.com/en/terms)).
- **Nền bản đồ**: OpenFreeMap không cần khóa, dùng được với MapLibre, bắt buộc ghi nguồn, không có SLA ([trang chủ](https://openfreemap.org/)).
- **LangGraph**: `interrupt()` dừng để hỏi người dùng rồi chạy tiếp, cần checkpointer; có bản lưu bằng PostgreSQL ([interrupts](https://docs.langchain.com/oss/python/langgraph/interrupts), [checkpointers](https://docs.langchain.com/oss/python/langgraph/checkpointers)).

## 4. Quy định ảnh hưởng đến mô hình

- **Giờ lái xe**: mức 4 giờ liên tục, 10 giờ/ngày, 48 giờ/tuần áp dụng cho xe kinh doanh vận tải và vận tải nội bộ, không bắt buộc với xe cá nhân ([VOV](https://vov.vn/o-to-xe-may/quy-dinh-tai-xe-lai-xe-lien-tuc-4-gio-phai-nghi-nhung-doi-tuong-nao-buoc-phai-ap-post1309525.vov)). Trong đề tài, đây là ngưỡng an toàn do người dùng đặt, không phải "luật bắt buộc". Điều 64 có thể đã được sửa năm 2025; chưa đối chiếu văn bản gốc.
- **Vùng phát thải thấp**: thí điểm 1/7–31/12/2026 tại Khu vực 1 và 2 của phường Hoàn Kiếm, hạn chế theo loại xe và khung giờ ([VietnamPlus](https://www.vietnamplus.vn/vung-phat-thai-thap-ha-noi-thuc-hien-thi-diem-tu-17-3112-post1122282.vnp), [Dân Việt](https://danviet.vn/ha-noi-thong-qua-de-an-vung-phat-thai-thap-trong-vanh-dai-1-chi-han-che-phuong-tien-theo-khung-gio-tu-1-7-31-122026-d1435222.html)). Chưa xác minh được khung giờ chính xác và quy định từ 1/1/2027. Nên lưu thành dữ liệu có ngày hiệu lực, không viết cứng trong mã.

**Bổ sung về giai đoạn 2027:** nhiều báo nêu vùng phát thải thấp mở rộng ra ba khu vực (Hoàn Kiếm, Cửa Nam, khoảng 5,7 km²) từ 1/1/2027. Các nguồn mâu thuẫn về xe máy cá nhân và một số nội dung mới là đề xuất ([CafeF](https://cafef.vn/ha-noi-de-xuat-mo-rong-vung-phat-thai-thap-han-che-nhieu-loai-phuong-tien-18826111321044518.chn), [VTV](https://vtv.vn/ha-noi-cam-xe-may-xang-khong-dat-chuan-vao-vanh-dai-1-tu-nam-2028-thi-diem-tu-1-7-2026-100260615171236694.htm)). Cần đối chiếu văn bản chính thức.

## 5. So sánh địa bàn

Đo ngày 19/12/2026. OSM dùng cùng bộ lọc như mục 3. Hà Nội và Quảng Ninh tính theo địa giới tỉnh; Ninh Bình và Hà Giang tính theo khung tọa độ tự chọn (20,10–20,45°N, 105,70–106,05°E và 22,75–23,40°N, 104,90–105,60°E), nên số tuyệt đối không so sánh được hoàn toàn. Thời gian lái lấy từ máy chủ demo OSRM, profile ô tô, không tính ùn tắc.

| Địa bàn | Điểm tham quan (có giờ mở cửa) | Nhà hàng (có giờ mở cửa) | Lưu trú | Từ Hồ Gươm, một chiều |
|---|---|---|---|---|
| Hà Nội | 345 (24) | 1.604 (335) | 786 | Ba Vì 66 phút, Chùa Hương 60, Sóc Sơn 37 |
| Quảng Ninh | 71 (1) | 54 (13) | 119 | Hạ Long 109 phút / 152 km |
| Ninh Bình | 67 (4) | 182 (30) | 230 | Tràng An 98 phút / 102 km |
| Hà Giang | 91 (1) | 111 (11) | 224 | TP Hà Giang 213 phút / 286 km |

OSRM tính Yên Minh – Đồng Văn 46 km hết 38 phút, tức trung bình khoảng 73 km/h trên đường núi. Con số này nhiều khả năng quá lạc quan, nên cung đèo cần hiệu chỉnh riêng.

Tàu du lịch vịnh Hạ Long đã bị tạm dừng vì bão trong tháng 7/2026 ([Thanh Niên](https://thanhnien.vn/tau-du-lich-tam-dung-hoat-dong-tren-vinh-ha-long-de-tranh-bao-185260703150313694.htm)) và tháng 8/2026 ([Dân trí](https://dantri.com.vn/du-lich/dung-tour-khong-dua-khach-vao-noi-lu-quet-sat-lo-de-du-lich-20260824040244112.htm)).
