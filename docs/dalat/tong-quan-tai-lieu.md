# Tổng quan tài liệu và dữ liệu: Đà Lạt

Tài liệu này hỗ trợ [đề xuất cho Đà Lạt](PRD.md). Mục nào chưa kiểm chứng đều được ghi rõ.

## 1. Kết luận nhanh

- **Điểm mạnh:** nhiều danh thắng, mưa chiều thường xuyên từ tháng 5 đến tháng 10, có các vụ đóng đèo thật để dựng kịch bản, đi được nhiều hướng.
- **Điểm yếu:** 26 điểm trung tâm và vùng gần nằm sát nhau nên sửa lịch ở đó khá dễ; nguồn giờ mở cửa rải rác và giá vé mâu thuẫn.
- **Phù hợp nhất khi** đề tài muốn nhấn mạnh thời tiết và đường đèo.

## 2. Nghiên cứu liên quan

Phần này dùng chung cho mọi địa bàn; bảng đầy đủ và mức độ đã đọc nằm ở [tổng quan tài liệu chung](../research/2026-12-19-tong-quan-tai-lieu.md). Các điểm chính:

- LLM đơn lẻ chưa đủ tin cậy khi có nhiều ràng buộc: GPT-4-Turbo chỉ đạt 0,6% trên [TravelPlanner](https://arxiv.org/abs/2402.01622), còn LLM kết hợp bộ giải đạt [93,9%](https://arxiv.org/abs/2404.11891).
- Hiểu câu tự do là điểm nghẽn: [ChinaTravel](https://arxiv.org/abs/2412.13682) chỉ ghi nhận 37,0%. Điều này liên quan trực tiếp đến nhóm "người dùng tự đổi ý".
- Phạt thay đổi khi sửa lịch **đã có** trong [WHADRO](https://arxiv.org/abs/2612.21082), nên không phải điểm mới.
- [Replan, Repair, or Edit?](https://arxiv.org/abs/2609.19654) so sánh ba cách sửa trên 700 ca, nhưng không có giờ lái, mưa hay khung giờ mở cửa.
- Tìm nhanh ngày 20/12/2026 chưa thấy nghiên cứu tối ưu lịch trình riêng cho Đà Lạt. Đây là kết quả của một lượt tìm, **chưa đủ để tuyên bố chưa ai làm**.

## 3. Nguồn dữ liệu địa phương

| Nguồn | Nội dung | Mức tin cậy và giới hạn |
|---|---|---|
| [Danh sách di tích quốc gia](https://vi.wikipedia.org/wiki/Danh_s%C3%A1ch_Di_t%C3%ADch_qu%E1%BB%91c_gia_Vi%E1%BB%87t_Nam) | 15 di tích, danh thắng trong khoảng 50 km; 14 nằm trong danh sách dự kiến | Nguồn gốc để chọn điểm; là Wikipedia nên phải đối chiếu quyết định |
| [Báo Đầu tư](https://baodautu.vn/lam-dong-so-hoa-du-lieu-di-tich-danh-thang-phuc-vu-bao-ton-khai-thac-d748798.html) (25/11/2026) | Tên các di tích quốc gia và cấp tỉnh | Dùng đối chiếu. Tỉnh đặt mục tiêu số hóa xong vào cuối năm 2028, không kịp cho đề tài |
| [Merperle Dalat](https://merperle.vn/vi/properties/merperle-dalat-hotel/articles/chon-diem-tham-quan-da-lat-theo-khu-vuc) | Giờ mở cửa và giá vé theo khu vực | Trang khách sạn, có giờ của 13 điểm dự kiến |
| [Lâm Đồng Tours](https://lamdongtours.com/ve/) | Giá vé hơn 40 điểm | Không có giờ mở cửa |
| OpenStreetMap | Tọa độ; 333 nhà hàng, 290 cà phê, 63 trạm xăng có tên | Chỉ dùng nhà hàng, cà phê để kiểm tra "gần đây có chỗ ăn không" |

**Giá vé đang lệch nhau** giữa hai trang: Datanla 80.000 và 50.000 đồng; Dinh III 60.000 và 40.000 đồng; Crazy House 80.000 và 60.000 đồng. Khi lệch, phải gọi điện hoặc xem kênh chính thức của điểm đó.

**Dinh I** đã [mở cửa lại](https://www.sggp.org.vn/dinh-1-bao-dai-mo-cua-tro-lai-sau-hon-2-nam-tam-ngung-don-khach-post857458.html) từ 15/6/2026 sau hơn hai năm đóng cửa; một số trang du lịch vẫn ghi là đang đóng.

Đường đi lấy từ OSRM tự chạy, thời tiết từ Open-Meteo. Chưa kiểm tra điều khoản sử dụng lại của từng trang, nên chỉ nhập từng thông tin kèm nguồn, không sao chép nguyên bảng hay bài viết.

## 4. Thời tiết

Tỷ lệ ngày có tổng mưa từ 5 mm trở lên trong khung 13–18 giờ, từ 12/2023 đến 11/2026, theo dữ liệu lịch sử Open-Meteo tại một tọa độ ở giữa địa bàn:

| T1 | T2 | T3 | T4 | T5 | T6 | T7 | T8 | T9 | T10 | T11 | T12 |
|---|---|---|---|---|---|---|---|---|---|---|---|
| 1% | 4% | 3% | 9% | 28% | 31% | 23% | 20% | 44% | 31% | 11% | 2% |

Mưa chiều thường xuyên từ tháng 5 đến tháng 10, cao nhất vào tháng 9. Tháng 3 rất ít mưa, nên khi bảo vệ phải dùng ngày mưa cũ hoặc nút mô phỏng. Đây là dữ liệu mô hình cho một điểm, không phải trạm đo, và có thể khác nhiều ở vùng núi.

## 5. Đường đi và sự cố

- **Đèo Prenn:** sạt lở ngày 17/11/2025 gần thác Datanla, bị đóng ngay; xe được hướng dẫn đi đèo Mimosa. Cùng đợt đó, đèo Ngoạn Mục cũng tạm đóng ([VnExpress](https://vnexpress.net/sat-lo-deo-prenn-4964821.html)).
- **Đèo Mimosa:** xuất hiện điểm sạt lở và cây đổ ngày 19/11/2025 ([VnExpress](https://vnexpress.net/sat-lo-deo-mimosa-da-lat-4965999.html)). Hai tuyến thay thế cho nhau có thể cùng gặp sự cố trong một đợt mưa.
- **Đèo D'ran:** đóng từ cuối tháng 10/2025, hơn 40 ngày mới thông xe ([Nhân Dân](https://nhandan.vn/lam-dong-thong-deo-dran-cac-cua-ngo-vao-da-lat-co-ban-thong-suot-post929492.html)).
- **Ảnh hưởng thật tới lịch:** chỉ các chuyến đi về hướng nam và đông nam mới qua những đèo này. Chuyến trong trung tâm gần như không bị ảnh hưởng.
- **Đường cấm xe máy trên OSM:** khoảng 38 km cao tốc tính cả hai chiều, nhưng chỉ 0,1 km đường khác có thẻ cấm. Con số thấp này có thể do bản đồ thiếu thẻ.

## 6. Danh sách 40 điểm dự kiến

Khoảng cách và thời gian tính từ trung tâm, gần hồ Xuân Hương, theo OSRM ô tô nhân 1,4. Dấu * là tọa độ tạm. (QG) là di tích, danh thắng cấp quốc gia theo danh sách Wikipedia, chưa đối chiếu quyết định gốc. Cột "Che mưa" do đề tài tự gán, cần kiểm tra lại. Cột giờ là thông tin từ nguồn ở mục 3, **chưa gọi điện xác nhận**.

| # | Điểm | Khu vực | Loại | Che mưa | Từ gốc | Giờ tham khảo |
|---|---|---|---|---|---|---|
| 1 | Hồ Xuân Hương (QG) | Trung tâm | Danh thắng | Ngoài trời | 1 km / 2 phút | Cả ngày |
| 2 | Quảng trường Lâm Viên | Trung tâm | Công trình | Ngoài trời | 1 km / 3 phút | 07:00–22:00 |
| 3 | Vườn hoa thành phố | Trung tâm | Vườn, làng nghề | Ngoài trời | 2 km / 4 phút | 06:30–18:00 |
| 4 | Ga Đà Lạt (QG) | Trung tâm | Di tích, kiến trúc | Một phần | 2 km / 5 phút | 06:00–18:00 |
| 5 | Nhà thờ Chính tòa (Con Gà)* | Trung tâm | Tâm linh | Một phần | 1 km / 2 phút | Cần xác minh |
| 6 | Nhà thờ Domaine de Marie | Trung tâm | Tâm linh | Một phần | 2 km / 5 phút | Cần xác minh |
| 7 | Chùa Linh Sơn | Trung tâm | Tâm linh | Một phần | 2 km / 5 phút | Cần xác minh |
| 8 | Thiên Vương Cổ Sát | Trung tâm | Tâm linh | Một phần | 5 km / 7 phút | Cần xác minh |
| 9 | Crazy House | Trung tâm | Di tích, kiến trúc | Một phần | 1 km / 3 phút | 08:30–18:00 |
| 10 | Dinh I | Trung tâm | Di tích, kiến trúc | Trong nhà | 4 km / 9 phút | Cần xác minh |
| 11 | Dinh III | Trung tâm | Di tích, kiến trúc | Trong nhà | 2 km / 6 phút | 07:00–17:30 |
| 12 | Trường Cao đẳng Sư phạm* (QG) | Trung tâm | Di tích, kiến trúc | Ngoài trời | 3 km / 5 phút | Cần xác minh |
| 13 | Bảo tàng Lâm Đồng | Trung tâm | Bảo tàng | Trong nhà | 3 km / 5 phút | Cần xác minh |
| 14 | Nhà lao thiếu nhi (QG) | Trung tâm | Di tích, kiến trúc | Trong nhà | 5 km / 8 phút | Cần xác minh |
| 15 | Thác Cam Ly (QG) | Trung tâm | Danh thắng | Ngoài trời | 2 km / 6 phút | Cần xác minh |
| 16 | Hồ Than Thở (QG) | Vùng gần | Danh thắng | Ngoài trời | 6 km / 11 phút | Cần xác minh |
| 17 | Thung lũng Tình Yêu | Vùng gần | Danh thắng | Ngoài trời | 5 km / 9 phút | 07:00–17:00 |
| 18 | XQ Sử Quán | Vùng gần | Bảo tàng | Trong nhà | 5 km / 9 phút | Cần xác minh |
| 19 | Làng hoa Vạn Thành* | Vùng gần | Vườn, làng nghề | Ngoài trời | 4 km / 8 phút | Cần xác minh |
| 20 | Thác Datanla (QG) | Vùng gần | Danh thắng | Ngoài trời | 6 km / 10 phút | 07:30–16:30 |
| 21 | Thiền viện Trúc Lâm | Vùng gần | Tâm linh | Một phần | 6 km / 13 phút | 07:00–17:00 |
| 22 | Hồ Tuyền Lâm (QG) | Vùng gần | Danh thắng | Ngoài trời | 7 km / 11 phút | 07:00–17:00 |
| 23 | Đường hầm điêu khắc | Vùng gần | Công trình | Ngoài trời | 12 km / 25 phút | Cần xác minh |
| 24 | Thác Prenn (QG) | Vùng gần | Danh thắng | Ngoài trời | 15 km / 18 phút | Cần xác minh |
| 25 | Chùa Linh Phước | Vùng gần | Tâm linh | Một phần | 9 km / 12 phút | 07:00–17:00 |
| 26 | Ga Trại Mát | Vùng gần | Di tích, kiến trúc | Một phần | 9 km / 12 phút | Cần xác minh |
| 27 | Langbiang (QG) | Bắc – Tây Bắc | Danh thắng | Ngoài trời | 13 km / 22 phút | 07:30–17:00 |
| 28 | Làng Cù Lần | Bắc – Tây Bắc | Vườn, làng nghề | Ngoài trời | 23 km / 36 phút | Cần xác minh |
| 29 | Thác Ankroet | Bắc – Tây Bắc | Danh thắng | Ngoài trời | 15 km / 23 phút | Cần xác minh |
| 30 | Hồ Đankia – Suối Vàng | Bắc – Tây Bắc | Danh thắng | Ngoài trời | 24 km / 55 phút | Cần xác minh |
| 31 | Thác Hang Cọp | Đông – Đông Nam | Danh thắng | Ngoài trời | 16 km / 33 phút | Cần xác minh |
| 32 | Đồi chè Cầu Đất | Đông – Đông Nam | Vườn, làng nghề | Ngoài trời | 25 km / 28 phút | 07:30–17:00 |
| 33 | Ga Trạm Hành | Đông – Đông Nam | Di tích, kiến trúc | Ngoài trời | 28 km / 31 phút | Cần xác minh |
| 34 | Ga D'ran | Đông – Đông Nam | Di tích, kiến trúc | Ngoài trời | 36 km / 38 phút | Cần xác minh |
| 35 | Thác Voi (QG) | Nam – Tây Nam | Danh thắng | Ngoài trời | 28 km / 45 phút | Cần xác minh |
| 36 | Chùa Linh Ẩn | Nam – Tây Nam | Tâm linh | Một phần | 28 km / 45 phút | Cần xác minh |
| 37 | Samten Hills | Nam – Tây Nam | Tâm linh | Một phần | 40 km / 58 phút | Cần xác minh |
| 38 | Thác Liên Khương (QG) | Nam – Tây Nam | Danh thắng | Ngoài trời | 37 km / 46 phút | Cần xác minh |
| 39 | Thác Gougah (QG) | Nam – Tây Nam | Danh thắng | Ngoài trời | 40 km / 43 phút | Cần xác minh |
| 40 | Thác Pongour (QG) | Nam – Tây Nam | Danh thắng | Ngoài trời | 51 km / 61 phút | Cần xác minh |

Không thấy nhà hàng, cà phê hay đồ ăn nhanh có tên trên OSM trong 3 km (đường chim bay) quanh: Samten Hills, Thác Gougah và Thác Pongour. Lịch phải nhắc người dùng mang đồ ăn hoặc nghỉ ăn ở nơi khác.

## 7. So sánh ba địa bàn

Mỗi địa bàn lấy theo khung tọa độ tự chọn. Hàng "dự kiến" chỉ tính trên danh sách ở mục 6 của từng tài liệu.

| Tiêu chí | Hà Nội | Đà Nẵng – Hội An | Đà Lạt |
|---|---|---|---|
| Điểm du lịch trên OSM (có giờ mở cửa) | 450 (27) | 207 (16)* | 86 (12) |
| Số điểm dự kiến | 70 | 50 | 40 |
| Điểm dự kiến khác trong 5 km, trung vị | 13,5 | **4** | 11 |
| Điểm dự kiến khác trong 20 phút, trung vị | 22 | **12,5** | 23 |
| Điểm che mưa trong 20 phút, trung vị | **16,5** | 6,5 | 13 |
| Điểm không có chỗ che mưa nào trong 20 phút | **6/70** | 5/50 | 10/40 |
| Thời gian giữa hai điểm, trung vị | **40 phút** | 37 phút | 29 phút |
| Ngày có mưa chiều ≥ 5 mm, tháng cao nhất | 29% (T7) | 22% (T9–T11) | **44% (T9)** |
| Điểm dự kiến có sẵn giờ mở cửa | 20/70, phần lớn từ OSM | **17/50**, từ cơ quan du lịch | 13/40, từ trang khách sạn |

*Con số của Đà Nẵng bị thổi phồng: riêng các phế tích ở Mỹ Sơn (A1, B2, Group C…) chiếm 54 mục.

Thời gian đi lấy từ máy chủ demo OSRM, profile ô tô, nhân 1,4, chưa hiệu chỉnh cho xe máy. Danh sách do đề tài tự chọn nên kết quả phụ thuộc cách chọn.

**Lưu ý:** tổng số điểm trên OSM dễ gây hiểu nhầm rằng Đà Nẵng dày hơn. Trên danh sách dự kiến thì ngược lại: điểm ở trung tâm Đà Lạt nằm rất gần nhau; Đà Nẵng trải theo nhiều cụm cách xa nhau. Hà Nội có 35 điểm trung tâm nằm sát nhau, còn các điểm ngoại thành rất thưa.

**Đề xuất:** Đà Nẵng – Hội An, vì cân bằng hơn giữa sự cố bên ngoài và người dùng tự đổi ý, có nhiều loại điểm và nguồn dữ liệu tốt hơn. Đà Lạt phù hợp hơn nếu muốn nhấn mạnh mưa và đường đèo. Kết luận này dựa trên số liệu địa bàn, **chưa có thử nghiệm bộ giải nào xác nhận**.

## 8. Việc chưa xác minh

- Xác minh giờ mở cửa của 27 điểm còn thiếu.
- Kiểm tra thác Liên Khương, Gougah, Ankroet và Hang Cọp có đang đón khách và đường vào có an toàn cho xe máy không.
- Xác nhận Trường Cao đẳng Sư phạm, nhà ga cũ ở Trạm Hành và D'ran có cho khách vào không.
- Kiểm tra tình trạng các đèo hiện nay với cơ quan quản lý.
- Đo xem sửa tham lam có đủ tốt ở nhóm điểm trung tâm hay không.

## 9. Câu hỏi xin ý kiến giảng viên

1. Nên chọn địa bàn nào trong ba phương án, hay so sánh hai địa bàn ở mức nhỏ?
2. Việc cân bằng sự cố bên ngoài và thay đổi tự phát có làm rõ hơn đóng góp của đề tài không, hay nên tập trung vào một nguyên nhân?
3. Quy mô 40 điểm du lịch và 120 ca thử đã phù hợp với khóa luận một người chưa?
4. Dữ liệu tự biên soạn có ghi nguồn và ngày kiểm tra có được chấp nhận không, hay cần nguồn chính thức cho mọi điểm?
