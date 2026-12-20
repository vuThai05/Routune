# Tổng quan tài liệu và dữ liệu: Đà Nẵng – Hội An

Tài liệu này hỗ trợ [đề xuất cho Đà Nẵng – Hội An](PRD.md). Mục nào chưa kiểm chứng đều được ghi rõ.

## 1. Kết luận nhanh

- **Điểm mạnh:** nhiều loại điểm (biển, núi, di tích, bảo tàng, làng nghề), nguồn giờ mở cửa tốt nhất trong ba nơi, các cụm đủ xa nhau để giờ lái có ý nghĩa.
- **Điểm yếu:** mưa tập trung vào T9–T11 và có thể đi kèm bão; một số tuyến có quy định riêng với xe máy; phố cổ Hội An rất dày điểm nên phải gộp.
- **Phù hợp nhất khi** đề tài cần cân bằng sự cố bên ngoài và thay đổi tự phát.

## 2. Nghiên cứu liên quan

Phần này dùng chung cho mọi địa bàn; bảng đầy đủ và mức độ đã đọc nằm ở [tổng quan tài liệu chung](../research/2026-12-19-tong-quan-tai-lieu.md). Các điểm chính:

- LLM đơn lẻ chưa đủ tin cậy khi có nhiều ràng buộc: GPT-4-Turbo chỉ đạt 0,6% trên [TravelPlanner](https://arxiv.org/abs/2402.01622), còn LLM kết hợp bộ giải đạt [93,9%](https://arxiv.org/abs/2404.11891).
- Hiểu câu tự do là điểm nghẽn: [ChinaTravel](https://arxiv.org/abs/2412.13682) chỉ ghi nhận 37,0%. Điều này liên quan trực tiếp đến nhóm "người dùng tự đổi ý".
- Phạt thay đổi khi sửa lịch **đã có** trong [WHADRO](https://arxiv.org/abs/2612.21082), nên không phải điểm mới.
- [Replan, Repair, or Edit?](https://arxiv.org/abs/2609.19654) so sánh ba cách sửa trên 700 ca, nhưng không có giờ lái, mưa hay khung giờ mở cửa.
- Tìm nhanh ngày 20/12/2026 chưa thấy nghiên cứu tối ưu lịch trình riêng cho Đà Nẵng – Hội An. Đây là kết quả của một lượt tìm, **chưa đủ để tuyên bố chưa ai làm**.

## 3. Nguồn dữ liệu địa phương

| Nguồn | Nội dung | Mức tin cậy và giới hạn |
|---|---|---|
| [Trung tâm Xúc tiến Du lịch Đà Nẵng](https://danangfantasticity.com/en/plan-your-da-nang-journey-2026-updated-admission-prices-for-attractions-and-tourist-sites) | Giờ mở cửa và giá vé 2026 của 28 điểm, cùng 30 điểm miễn phí | Nguồn chính cho giờ mở cửa. Trang ghi giá chỉ để tham khảo; một số điểm ở xa hoặc là show diễn |
| [Nghị quyết 98/2026/NQ-HĐND, qua Nhân Dân](https://nhandan.vn/da-nang-dieu-chinh-phi-tham-quan-cac-cong-trinh-van-hoa-va-di-san-post980432.html) | Phí Hội An 20.000 đồng/công trình, Mỹ Sơn 40.000 đồng/lượt, áp dụng từ 10/8/2026 | Ưu tiên khi lệch với bảng trên |
| [Cổng dữ liệu Đà Nẵng](https://opendata.danang.gov.vn/) | Cổng truy cập được | Chưa xác nhận có bộ dữ liệu du lịch |
| OpenStreetMap | Tọa độ; 1.088 nhà hàng, 1.187 cà phê, 71 trạm xăng có tên | Chỉ dùng nhà hàng, cà phê để kiểm tra "gần đây có chỗ ăn không" |

**Giá vé đang lệch nhau:** bảng của trung tâm xúc tiến ghi Hội An 80.000 đồng và Mỹ Sơn 100.000 đồng cho khách Việt, khác với nghị quyết. Có thể bảng đó chưa cập nhật hoặc gồm thêm dịch vụ; phải hỏi lại trước khi nhập.

Đường đi lấy từ OSRM tự chạy, thời tiết từ Open-Meteo. Chưa kiểm tra điều khoản sử dụng lại của từng trang, nên chỉ nhập từng thông tin kèm nguồn, không sao chép nguyên bảng hay bài viết.

## 4. Thời tiết

Tỷ lệ ngày có tổng mưa từ 5 mm trở lên trong khung 13–18 giờ, từ 12/2023 đến 11/2026, theo dữ liệu lịch sử Open-Meteo tại một tọa độ ở giữa địa bàn:

| T1 | T2 | T3 | T4 | T5 | T6 | T7 | T8 | T9 | T10 | T11 | T12 |
|---|---|---|---|---|---|---|---|---|---|---|---|
| 2% | 0% | 4% | 0% | 3% | 16% | 13% | 6% | 22% | 22% | 22% | 8% |

Mùa mưa chiều kéo dài từ tháng 9 đến tháng 11. Mưa trong tháng 1–5 hiếm, nên khi bảo vệ vào tháng 3 phải dùng ngày mưa cũ hoặc nút mô phỏng. Đây là dữ liệu mô hình cho một điểm, không phải trạm đo, và có thể khác nhiều ở vùng núi.

## 5. Đường đi và sự cố

- **Sơn Trà:** tuyến Tiên Sa – Suối Ôm – đỉnh Bàn Cờ không cho xe hộp số tự động; tuyến Yết Kiêu – Bàn Cờ – Bãi Bắc chạy một chiều và không cho xe tay ga; tuyến Bãi Bắc – cây đa di sản chỉ để đi bộ ([Báo Văn hóa](https://baovanhoa.vn/du-lich/den-ban-dao-son-tra-dung-vuot-bien-cam-255661.html)). Vì vậy cây đa không nằm trong danh sách, và đỉnh Bàn Cờ bị loại khi người dùng đi xe tay ga.
- **Phố cổ Hội An:** lõi phố cổ cấm xe máy 9:00–11:00 và 15:00–21:30, mùa đông khung tối kết thúc khoảng 21:00 ([Hội An IT](https://hoianit.com/an-toan-khi-di-xe-may-o-hoi-an/), nguồn tư nhân). Các nguồn chưa thống nhất hoàn toàn. Cách làm an toàn: luôn gửi xe ngoài phố cổ và tính thêm thời gian đi bộ.
- **Đóng đường vì mưa:** tháng 10/2023, các tuyến lên Sơn Trà bị phong tỏa và đèo Hải Vân bị đóng vì sạt lở ([VTC News](https://vtcnews.vn/da-nang-dong-cac-tuyen-duong-du-lich-len-ban-dao-son-tra-thong-xe-deo-hai-van-ar827248.html)). Đây là kịch bản thật để dựng ca thử.
- **Đường cấm xe máy trên OSM:** khoảng 168 km cao tốc và 16 km đường khác có thẻ cấm, gồm các đoạn Quốc lộ 1 và đường Ngô Quyền.

## 6. Danh sách 50 điểm dự kiến

Khoảng cách và thời gian tính từ Cầu Rồng, theo OSRM ô tô nhân 1,4. Dấu * là tọa độ tạm. Tọa độ Bà Nà lấy gần ga cáp treo dưới chân núi. Phố cổ Hội An gồm Chùa Cầu, các hội quán và nhà cổ. Thánh địa Mỹ Sơn gồm cả bảo tàng. Cột "Che mưa" do đề tài tự gán, cần kiểm tra lại. Cột giờ là thông tin từ nguồn ở mục 3, **chưa gọi điện xác nhận**.

| # | Điểm | Khu vực | Loại | Che mưa | Từ gốc | Giờ tham khảo |
|---|---|---|---|---|---|---|
| 1 | Cầu Rồng | Trung tâm | Công trình | Ngoài trời | 0 km / 0 phút | Cần xác minh |
| 2 | Bảo tàng Điêu khắc Chăm | Trung tâm | Bảo tàng | Trong nhà | 2 km / 3 phút | 07:30–17:00 |
| 3 | Bảo tàng Đà Nẵng | Trung tâm | Bảo tàng | Trong nhà | 3 km / 6 phút | 08:00–17:00 |
| 4 | Bảo tàng Mỹ thuật | Trung tâm | Bảo tàng | Trong nhà | 3 km / 7 phút | 08:00–17:00 |
| 5 | Bảo tàng Quân khu 5 và Bảo tàng Hồ Chí Minh | Trung tâm | Bảo tàng | Trong nhà | 4 km / 9 phút | 08:00–16:30 |
| 6 | Thành Điện Hải | Trung tâm | Di tích, kiến trúc | Ngoài trời | 3 km / 6 phút | Cần xác minh |
| 7 | Nhà thờ Chính tòa (Con Gà) | Trung tâm | Tâm linh | Một phần | 2 km / 5 phút | Cần xác minh |
| 8 | Đình làng Hải Châu | Trung tâm | Di tích, kiến trúc | Một phần | 3 km / 6 phút | Cần xác minh |
| 9 | Chùa Nam Sơn | Trung tâm | Tâm linh | Một phần | 10 km / 15 phút | Cần xác minh |
| 10 | Bãi biển Mỹ Khê | Trung tâm | Biển | Ngoài trời | 4 km / 7 phút | Cần xác minh |
| 11 | Bảo tàng tranh 3D Art in Paradise | Trung tâm | Bảo tàng | Trong nhà | 5 km / 7 phút | Cần xác minh |
| 12 | Nhà trưng bày Hoàng Sa | Sơn Trà | Bảo tàng | Trong nhà | 6 km / 9 phút | Cần xác minh |
| 13 | Chùa Linh Ứng Sơn Trà | Sơn Trà | Tâm linh | Một phần | 11 km / 15 phút | Cần xác minh |
| 14 | Bảo tàng Đồng Đình | Sơn Trà | Bảo tàng | Một phần | 10 km / 14 phút | 07:00–17:00 |
| 15 | Đỉnh Bàn Cờ | Sơn Trà | Danh thắng | Ngoài trời | 17 km / 42 phút | Cần xác minh |
| 16 | Làng chài Thọ Quang | Sơn Trà | Làng nghề | Ngoài trời | 8 km / 10 phút | Cần xác minh |
| 17 | Bãi Tiên Sa | Sơn Trà | Biển | Ngoài trời | 10 km / 16 phút | Cần xác minh |
| 18 | Nghĩa trủng Y Pha Nho | Sơn Trà | Di tích, kiến trúc | Ngoài trời | 10 km / 15 phút | Cần xác minh |
| 19 | Thủy Sơn (Ngũ Hành Sơn) | Ngũ Hành Sơn | Danh thắng | Ngoài trời | 9 km / 16 phút | 07:00–17:00 |
| 20 | Động Âm Phủ | Ngũ Hành Sơn | Danh thắng | Một phần | 8 km / 15 phút | 07:00–17:00 |
| 21 | Bảo tàng Phật giáo, chùa Quán Thế Âm | Ngũ Hành Sơn | Bảo tàng | Trong nhà | 9 km / 15 phút | Cần xác minh |
| 22 | Làng đá mỹ nghệ Non Nước | Ngũ Hành Sơn | Làng nghề | Một phần | 9 km / 15 phút | Cần xác minh |
| 23 | Bãi biển Non Nước | Ngũ Hành Sơn | Biển | Ngoài trời | 9 km / 15 phút | Cần xác minh |
| 24 | Hải Vân Quan | Hải Vân | Di tích, kiến trúc | Ngoài trời | 29 km / 42 phút | Cần xác minh |
| 25 | Làng nước mắm Nam Ô | Hải Vân | Làng nghề | Một phần | 16 km / 23 phút | Cần xác minh |
| 26 | Suối Lương | Hải Vân | Danh thắng | Ngoài trời | 23 km / 31 phút | 08:00–17:00 |
| 27 | Sun World Bà Nà Hills | Bà Nà – phía tây | Khu vui chơi | Một phần | 26 km / 37 phút | 08:00–22:00 |
| 28 | Suối khoáng Núi Thần Tài | Bà Nà – phía tây | Khu vui chơi | Ngoài trời | 31 km / 40 phút | 08:30–17:30 |
| 29 | Làng cổ Phong Nam | Bà Nà – phía tây | Di tích, kiến trúc | Ngoài trời | 13 km / 19 phút | Cần xác minh |
| 30 | Đình Túy Loan | Bà Nà – phía tây | Di tích, kiến trúc | Một phần | 16 km / 20 phút | Cần xác minh |
| 31 | Làng chiếu Cẩm Nê | Bà Nà – phía tây | Làng nghề | Một phần | 14 km / 23 phút | Cần xác minh |
| 32 | Phố cổ Hội An | Hội An | Di tích, kiến trúc | Một phần | 32 km / 43 phút | 08:00–17:00 |
| 33 | Bảo tàng Hội An | Hội An | Bảo tàng | Trong nhà | 32 km / 42 phút | Cần xác minh |
| 34 | Làng gốm Thanh Hà | Hội An | Làng nghề | Một phần | 30 km / 40 phút | 08:00–17:30 |
| 35 | Làng rau Trà Quế | Hội An | Làng nghề | Ngoài trời | 23 km / 41 phút | 08:00–18:00 |
| 36 | Làng mộc Kim Bồng | Hội An | Làng nghề | Một phần | 33 km / 48 phút | 08:00–17:30 |
| 37 | Rừng dừa Cẩm Thanh | Hội An | Danh thắng | Ngoài trời | 28 km / 46 phút | 08:00–18:00 |
| 38 | Bãi An Bàng* | Hội An | Biển | Ngoài trời | 22 km / 38 phút | Cần xác minh |
| 39 | Bãi Cửa Đại | Hội An | Biển | Ngoài trời | 25 km / 42 phút | Cần xác minh |
| 40 | Làng Triêm Tây | Hội An | Làng nghề | Ngoài trời | 31 km / 41 phút | Cần xác minh |
| 41 | Khu tưởng niệm Hà My | Hội An | Di tích, kiến trúc | Ngoài trời | 19 km / 32 phút | Cần xác minh |
| 42 | Làng đúc đồng Phước Kiều | Hội An | Làng nghề | Một phần | 26 km / 33 phút | Cần xác minh |
| 43 | Bảo tàng Điện Bàn | Hội An | Bảo tàng | Trong nhà | 24 km / 31 phút | Cần xác minh |
| 44 | VinWonders Nam Hội An | Hội An | Khu vui chơi | Một phần | 39 km / 61 phút | 09:00–19:00 |
| 45 | Làng mắm Cửa Khe | Hội An | Làng nghề | Một phần | 38 km / 60 phút | Cần xác minh |
| 46 | Thánh địa Mỹ Sơn | Mỹ Sơn | Di tích, kiến trúc | Ngoài trời | 43 km / 57 phút | 06:00–18:00 |
| 47 | Đức Mẹ Trà Kiệu | Mỹ Sơn | Tâm linh | Một phần | 36 km / 43 phút | Cần xác minh |
| 48 | Tháp Bằng An | Mỹ Sơn | Di tích, kiến trúc | Ngoài trời | 24 km / 31 phút | Cần xác minh |
| 49 | Khu tưởng niệm Vĩnh Trinh | Mỹ Sơn | Di tích, kiến trúc | Ngoài trời | 43 km / 61 phút | Cần xác minh |
| 50 | Hồ Vĩnh Trinh | Mỹ Sơn | Danh thắng | Ngoài trời | 43 km / 62 phút | Cần xác minh |

Không thấy nhà hàng, cà phê hay đồ ăn nhanh có tên trên OSM trong 3 km (đường chim bay) quanh: Bãi Tiên Sa, Bà Nà, Núi Thần Tài, Đình Túy Loan, Làng mắm Cửa Khe, Đức Mẹ Trà Kiệu, Khu tưởng niệm và Hồ Vĩnh Trinh. Lịch phải nhắc người dùng mang đồ ăn hoặc nghỉ ăn ở nơi khác.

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

- Xác minh giờ mở cửa của 33 điểm còn thiếu, và xác nhận các làng nghề có đón khách hằng ngày.
- Hỏi Ban Quản lý bán đảo Sơn Trà về quy định hiện hành với xe máy.
- Tìm văn bản chính thức về giờ cấm xe ở phố cổ Hội An.
- Xác định giá vé Hội An và Mỹ Sơn đang áp dụng.
- Đo số ca thật sự cần sửa khi trời mưa, vì các điểm trong nhà tập trung ở trung tâm.

## 9. Câu hỏi xin ý kiến giảng viên

1. Nên chọn địa bàn nào trong ba phương án, hay so sánh hai địa bàn ở mức nhỏ?
2. Việc cân bằng sự cố bên ngoài và thay đổi tự phát có làm rõ hơn đóng góp của đề tài không, hay nên tập trung vào một nguyên nhân?
3. Quy mô 50 điểm du lịch và 120 ca thử đã phù hợp với khóa luận một người chưa?
4. Dữ liệu tự biên soạn có ghi nguồn và ngày kiểm tra có được chấp nhận không, hay cần nguồn chính thức cho mọi điểm?
