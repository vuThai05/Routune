# Tổng quan tài liệu và dữ liệu: Hà Nội

Tài liệu này hỗ trợ [đề xuất cho Hà Nội](PRD.md). Mục nào chưa kiểm chứng đều được ghi rõ.

## 1. Kết luận nhanh

- **Điểm mạnh:** giàu di tích, đền chùa và bảo tàng nhất trong ba nơi; nhiều chỗ che mưa; có các chuyến ngoại thành dài khiến giờ lái có ý nghĩa.
- **Điểm yếu:** 35 điểm trung tâm nằm sát nhau nên sửa lịch ở đó khá dễ; không có tình huống đóng đèo rõ ràng; quy định phương tiện ở trung tâm đang thay đổi; phải xác minh nhiều điểm nhất.
- **Phù hợp nhất khi** đề tài muốn nhấn mạnh di tích lịch sử, hoặc khi cần đi kiểm chứng tận nơi.

## 2. Nghiên cứu liên quan

Phần này dùng chung cho mọi địa bàn; bảng đầy đủ và mức độ đã đọc nằm ở [tổng quan tài liệu chung](../research/2026-12-19-tong-quan-tai-lieu.md). Các điểm chính:

- LLM đơn lẻ chưa đủ tin cậy khi có nhiều ràng buộc: GPT-4-Turbo chỉ đạt 0,6% trên [TravelPlanner](https://arxiv.org/abs/2402.01622), còn LLM kết hợp bộ giải đạt [93,9%](https://arxiv.org/abs/2404.11891).
- Hiểu câu tự do là điểm nghẽn: [ChinaTravel](https://arxiv.org/abs/2412.13682) chỉ ghi nhận 37,0%. Điều này liên quan trực tiếp đến nhóm "người dùng tự đổi ý".
- Phạt thay đổi khi sửa lịch **đã có** trong [WHADRO](https://arxiv.org/abs/2612.21082), nên không phải điểm mới.
- [Replan, Repair, or Edit?](https://arxiv.org/abs/2609.19654) so sánh ba cách sửa trên 700 ca, nhưng không có giờ lái, mưa hay khung giờ mở cửa.
- Tìm nhanh ngày 20/12/2026 chưa thấy nghiên cứu tối ưu lịch trình riêng cho Hà Nội. Đây là kết quả của một lượt tìm, **chưa đủ để tuyên bố chưa ai làm**.

## 3. Nguồn dữ liệu địa phương

| Nguồn | Nội dung | Mức tin cậy và giới hạn |
|---|---|---|
| [Sở Du lịch Hà Nội](https://sodulich.hanoi.gov.vn/diem-den-du-lich/danh-sach-cac-khu-diem-du-lich-da-duoc-cong-nhan-tren-dia-ban-thanh-pho-ha-noi.html) | Điểm du lịch được công nhận, địa chỉ, số quyết định | Nguồn gốc tốt để chọn điểm. Chưa đọc được trực tiếp vì chứng chỉ bảo mật của trang hết hạn khi kiểm tra ngày 20/12/2026 |
| [Sở Văn hóa và Thể thao](https://sovhtt.hanoi.gov.vn/ha-noi-xep-hang-16-di-tich-lich-su-van-hoa-va-danh-lam-thang-canh-2/) | Các đợt xếp hạng di tích | Chính thức, nhưng chia theo từng đợt. Mới đọc qua kết quả tìm kiếm; chưa mở được trang khi kiểm tra |
| [Nhân Dân](https://nhandan.vn/ocop/infographic-muc-phi-tham-quan-moi-cac-danh-lam-thang-canh-di-tich-lich-su-cua-ha-noi-post786339.html) (12/2023) | Phí Văn Miếu 70.000, đền Ngọc Sơn 50.000, Hỏa Lò 50.000, Hoàng thành 100.000 đồng | Theo nghị quyết của thành phố; phải kiểm tra mức hiện hành |
| [ENO](https://eno.vn/huong-dan/van-mieu-quoc-tu-giam-gia-ve-gio-mo-cua), [Du lịch Free](https://dulichfree.com/lang-co-duong-lam/) | Giờ mở cửa Văn Miếu và Đường Lâm | Trang hướng dẫn; bài về Văn Miếu dẫn trang chính thức của di tích |
| OpenStreetMap | Tọa độ; giờ mở cửa của 18 điểm dự kiến; 1.678 nhà hàng, 1.317 cà phê, 328 trạm xăng có tên | Do cộng đồng nhập, có thể cũ. Nhà hàng, cà phê chỉ dùng để kiểm tra "gần đây có chỗ ăn không" |

Chưa tìm thấy bảng giờ mở cửa chính thức chung cho cả thành phố.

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

Đường đi lấy từ OSRM tự chạy, thời tiết từ Open-Meteo. Chưa kiểm tra điều khoản sử dụng lại của từng trang, nên chỉ nhập từng thông tin kèm nguồn, không sao chép nguyên bảng hay bài viết.

## 4. Thời tiết

Tỷ lệ ngày có tổng mưa từ 5 mm trở lên trong khung 13–18 giờ, từ 12/2023 đến 11/2026, theo dữ liệu lịch sử Open-Meteo tại một tọa độ ở giữa địa bàn:

| T1 | T2 | T3 | T4 | T5 | T6 | T7 | T8 | T9 | T10 | T11 | T12 |
|---|---|---|---|---|---|---|---|---|---|---|---|
| 1% | 0% | 1% | 3% | 16% | 23% | 29% | 26% | 23% | 4% | 2% | 0% |

Mưa chiều tập trung từ tháng 5 đến tháng 9, cao nhất vào tháng 7. Tháng 3 rất ít mưa, nên khi bảo vệ phải dùng ngày mưa cũ hoặc nút mô phỏng. Đây là dữ liệu mô hình cho một điểm, không phải trạm đo, và có thể khác nhiều ở Ba Vì.

## 5. Đường đi và sự cố

- **Vùng phát thải thấp**: thí điểm 1/7–31/12/2026 tại Khu vực 1 và 2 của phường Hoàn Kiếm, hạn chế theo loại xe và khung giờ ([VietnamPlus](https://www.vietnamplus.vn/vung-phat-thai-thap-ha-noi-thuc-hien-thi-diem-tu-17-3112-post1122282.vnp), [Dân Việt](https://danviet.vn/ha-noi-thong-qua-de-an-vung-phat-thai-thap-trong-vanh-dai-1-chi-han-che-phuong-tien-theo-khung-gio-tu-1-7-31-122026-d1435222.html)). Chưa xác minh được khung giờ chính xác và quy định từ 1/1/2027. Nên lưu thành dữ liệu có ngày hiệu lực, không viết cứng trong mã.

**Bổ sung về giai đoạn 2027:** nhiều báo nêu vùng phát thải thấp mở rộng ra ba khu vực (Hoàn Kiếm, Cửa Nam, khoảng 5,7 km²) từ 1/1/2027. Các nguồn mâu thuẫn về xe máy cá nhân và một số nội dung mới là đề xuất ([CafeF](https://cafef.vn/ha-noi-de-xuat-mo-rong-vung-phat-thai-thap-han-che-nhieu-loai-phuong-tien-18826111321044518.chn), [VTV](https://vtv.vn/ha-noi-cam-xe-may-xang-khong-dat-chuan-vao-vanh-dai-1-tu-nam-2028-thi-diem-tu-1-7-2026-100260615171236694.htm)). Cần đối chiếu văn bản chính thức.

- **Ngập ở phía tây:** ngày 17/9/2026, mưa lớn và nước sông Tích dâng làm ngập nhiều đoạn đường ở xã Kiều Phú, có chỗ phải chặn xe ([VietnamPlus](https://www.vietnamplus.vn/ha-noi-nuoc-song-tich-dang-cao-nhieu-khu-vuc-xa-kieu-phu-ngap-sau-post1136703.vnp)). Đây là kịch bản thật cho loại sự cố "đường khó đi"; đề tài không xây dữ liệu ngập toàn thành phố.
- **Sạt lở, đóng đèo:** lượt tìm ngày 20/12/2026 chưa thấy trường hợp rõ ràng ở Ba Vì, Sóc Sơn hay Mỹ Đức.
- **Đường cấm xe máy trên OSM:** khoảng 70 km đường không phải cao tốc mang thẻ cấm, gồm các đoạn của Vành đai 2 và Võ Chí Công.

## 6. Danh sách 70 điểm dự kiến

Khoảng cách và thời gian tính từ Hồ Gươm, theo OSRM ô tô nhân 1,4. Dấu * là tọa độ tạm. Tọa độ Chùa Hương lấy gần bến đò. Cột "Che mưa" do đề tài tự gán, cần kiểm tra lại. Cột giờ là thông tin từ nguồn ở mục 3, **chưa gọi điện xác nhận**; điểm không ghi thứ là mở hằng ngày.

| # | Điểm | Khu vực | Loại | Che mưa | Từ gốc | Giờ tham khảo |
|---|---|---|---|---|---|---|
| 1 | Hồ Hoàn Kiếm | Trung tâm | Danh thắng | Ngoài trời | 2 km / 4 phút | Cần xác minh |
| 2 | Đền Ngọc Sơn | Trung tâm | Tâm linh | Một phần | 1 km / 3 phút | T2–T6 07:00–18:00 |
| 3 | Nhà thờ Lớn | Trung tâm | Tâm linh | Một phần | 1 km / 3 phút | Cần xác minh |
| 4 | Nhà tù Hỏa Lò | Trung tâm | Di tích, kiến trúc | Một phần | 1 km / 3 phút | 08:00–17:00 |
| 5 | Nhà hát Lớn | Trung tâm | Di tích, kiến trúc | Ngoài trời | 1 km / 4 phút | Cần xác minh |
| 6 | Bảo tàng Phụ nữ Việt Nam | Trung tâm | Bảo tàng | Trong nhà | 1 km / 2 phút | 08:00–17:00 |
| 7 | Bảo tàng Lịch sử Quốc gia | Trung tâm | Bảo tàng | Trong nhà | 1 km / 4 phút | T3–CN 08:00–12:00, 13:30–17:00 |
| 8 | Bảo tàng Địa chất | Trung tâm | Bảo tàng | Trong nhà | 1 km / 4 phút | T2–T6 08:00–12:00, 13:00–17:00 |
| 9 | Đền Bạch Mã | Trung tâm | Tâm linh | Một phần | 2 km / 5 phút | T3–CN 08:00–11:00, 14:00–17:00 |
| 10 | Ô Quan Chưởng | Trung tâm | Di tích, kiến trúc | Ngoài trời | 3 km / 6 phút | Cần xác minh |
| 11 | Chợ Đồng Xuân | Trung tâm | Công trình | Một phần | 2 km / 5 phút | 06:00–19:00 |
| 12 | Cầu Long Biên* | Trung tâm | Công trình | Ngoài trời | 8 km / 20 phút | Cần xác minh |
| 13 | Hoàng thành Thăng Long | Trung tâm | Di tích, kiến trúc | Một phần | 3 km / 6 phút | T3–CN 08:00–17:00 |
| 14 | Văn Miếu – Quốc Tử Giám* | Trung tâm | Di tích, kiến trúc | Một phần | 3 km / 6 phút | 08:00–17:00 |
| 15 | Bảo tàng Mỹ thuật Việt Nam | Trung tâm | Bảo tàng | Trong nhà | 2 km / 5 phút | 08:30–17:00 |
| 16 | Lăng Chủ tịch Hồ Chí Minh | Trung tâm | Di tích, kiến trúc | Một phần | 3 km / 8 phút | T3–T5 07:30–10:30; T7–CN 07:30–11:00 |
| 17 | Chùa Một Cột | Trung tâm | Tâm linh | Ngoài trời | 3 km / 8 phút | Cần xác minh |
| 18 | Bảo tàng Hồ Chí Minh | Trung tâm | Bảo tàng | Trong nhà | 3 km / 8 phút | T3–T5 08:00–11:30; T7–CN 14:00–16:30 |
| 19 | Khu di tích Phủ Chủ tịch | Trung tâm | Di tích, kiến trúc | Ngoài trời | 3 km / 6 phút | Cần xác minh |
| 20 | Đền Quán Thánh | Trung tâm | Tâm linh | Một phần | 3 km / 7 phút | Cần xác minh |
| 21 | Chùa Trấn Quốc | Trung tâm | Tâm linh | Một phần | 7 km / 15 phút | 07:30–11:30, 13:30–17:30 |
| 22 | Hồ Tây | Trung tâm | Danh thắng | Ngoài trời | 7 km / 14 phút | Cần xác minh |
| 23 | Phủ Tây Hồ | Trung tâm | Tâm linh | Một phần | 7 km / 16 phút | Cần xác minh |
| 24 | Chùa Kim Liên | Trung tâm | Tâm linh | Một phần | 6 km / 13 phút | Cần xác minh |
| 25 | Bảo tàng Chiến thắng B52 | Trung tâm | Bảo tàng | Một phần | 3 km / 8 phút | Cần xác minh |
| 26 | Hồ Hữu Tiệp, xác máy bay B52 | Trung tâm | Di tích, kiến trúc | Ngoài trời | 5 km / 12 phút | Cần xác minh |
| 27 | Bảo tàng Phòng không – Không quân | Trung tâm | Bảo tàng | Một phần | 5 km / 12 phút | Trừ T6, 08:00–11:00, 13:00–16:00 |
| 28 | Đền Voi Phục | Trung tâm | Tâm linh | Một phần | 7 km / 13 phút | Cần xác minh |
| 29 | Công viên Thủ Lệ | Trung tâm | Khu vui chơi | Ngoài trời | 6 km / 13 phút | 06:00–18:00 |
| 30 | Chùa Láng | Trung tâm | Tâm linh | Một phần | 6 km / 13 phút | Cần xác minh |
| 31 | Gò Đống Đa | Trung tâm | Di tích, kiến trúc | Ngoài trời | 5 km / 10 phút | Cần xác minh |
| 32 | Đền Kim Liên | Trung tâm | Tâm linh | Một phần | 4 km / 8 phút | Cần xác minh |
| 33 | Đền Hai Bà Trưng | Trung tâm | Tâm linh | Một phần | 2 km / 6 phút | Cần xác minh |
| 34 | Công viên Thống Nhất | Trung tâm | Danh thắng | Ngoài trời | 2 km / 5 phút | 06:00–22:00 |
| 35 | Bảo tàng Dân tộc học | Trung tâm | Bảo tàng | Một phần | 7 km / 13 phút | T3–CN 08:30–17:30 |
| 36 | Bảo tàng Hà Nội | Vùng gần | Bảo tàng | Trong nhà | 9 km / 18 phút | T3–CN 08:00–11:30, 13:30–17:00 |
| 37 | Bảo tàng Lịch sử Quân sự Việt Nam | Vùng gần | Bảo tàng | Trong nhà | 13 km / 24 phút | T3–T5, T7–CN 08:00–11:30, 13:00–16:30 |
| 38 | Làng gốm Bát Tràng* | Vùng gần | Làng nghề | Một phần | 15 km / 24 phút | Cần xác minh |
| 39 | Làng lụa Vạn Phúc* | Vùng gần | Làng nghề | Một phần | 12 km / 23 phút | Cần xác minh |
| 40 | Thành Cổ Loa | Vùng gần | Di tích, kiến trúc | Ngoài trời | 15 km / 29 phút | Cần xác minh |
| 41 | Đình Đông Ngạc | Vùng gần | Di tích, kiến trúc | Một phần | 13 km / 26 phút | Cần xác minh |
| 42 | Đền Phù Đổng | Vùng gần | Tâm linh | Một phần | 18 km / 28 phút | Cần xác minh |
| 43 | Làng dát vàng Kiêu Kỵ | Vùng gần | Làng nghề | Một phần | 17 km / 30 phút | Cần xác minh |
| 44 | Làng sơn mài Hạ Thái | Vùng gần | Làng nghề | Một phần | 16 km / 27 phút | Cần xác minh |
| 45 | Làng tiện gỗ Nhị Khê | Vùng gần | Làng nghề | Một phần | 18 km / 29 phút | Cần xác minh |
| 46 | Công viên Yên Sở | Vùng gần | Danh thắng | Ngoài trời | 10 km / 20 phút | Cần xác minh |
| 47 | Thiên đường Bảo Sơn | Vùng gần | Khu vui chơi | Một phần | 17 km / 33 phút | Cần xác minh |
| 48 | Bảo tàng đường Hồ Chí Minh | Vùng gần | Bảo tàng | Trong nhà | 16 km / 30 phút | Cần xác minh |
| 49 | Chùa Trầm | Vùng gần | Tâm linh | Một phần | 23 km / 43 phút | Cần xác minh |
| 50 | Chùa Trăm Gian | Vùng gần | Tâm linh | Một phần | 26 km / 46 phút | Cần xác minh |
| 51 | Chùa Thầy | Phía tây | Tâm linh | Một phần | 30 km / 44 phút | Cần xác minh |
| 52 | Chùa Tây Phương | Phía tây | Tâm linh | Một phần | 34 km / 52 phút | Cần xác minh |
| 53 | Làng mây tre đan Phú Vinh | Phía tây | Làng nghề | Một phần | 27 km / 52 phút | Cần xác minh |
| 54 | Thành cổ Sơn Tây | Sơn Tây – Ba Vì | Di tích, kiến trúc | Ngoài trời | 41 km / 55 phút | Cần xác minh |
| 55 | Đền Và | Sơn Tây – Ba Vì | Tâm linh | Một phần | 45 km / 61 phút | Cần xác minh |
| 56 | Làng cổ Đường Lâm | Sơn Tây – Ba Vì | Di tích, kiến trúc | Một phần | 46 km / 63 phút | 08:00–17:00 |
| 57 | Chùa Mía | Sơn Tây – Ba Vì | Tâm linh | Một phần | 46 km / 61 phút | Cần xác minh |
| 58 | Lăng Ngô Quyền | Sơn Tây – Ba Vì | Di tích, kiến trúc | Ngoài trời | 48 km / 65 phút | Cần xác minh |
| 59 | Làng Văn hóa – Du lịch các dân tộc | Sơn Tây – Ba Vì | Khu vui chơi | Một phần | 48 km / 72 phút | Cần xác minh |
| 60 | Vườn quốc gia Ba Vì* | Sơn Tây – Ba Vì | Danh thắng | Ngoài trời | 59 km / 92 phút | Cần xác minh |
| 61 | Khu du lịch Ao Vua | Sơn Tây – Ba Vì | Danh thắng | Ngoài trời | 59 km / 78 phút | Cần xác minh |
| 62 | Hồ Suối Hai | Sơn Tây – Ba Vì | Danh thắng | Ngoài trời | 58 km / 81 phút | Cần xác minh |
| 63 | Đình Tây Đằng | Sơn Tây – Ba Vì | Di tích, kiến trúc | Một phần | 53 km / 69 phút | Cần xác minh |
| 64 | Đình Chu Quyến | Sơn Tây – Ba Vì | Di tích, kiến trúc | Một phần | 51 km / 70 phút | Cần xác minh |
| 65 | Đền Sóc* | Sóc Sơn | Tâm linh | Một phần | 36 km / 63 phút | Cần xác minh |
| 66 | Tượng đài Thánh Gióng | Sóc Sơn | Công trình | Ngoài trời | 37 km / 67 phút | Cần xác minh |
| 67 | Hồ Đồng Quan | Sóc Sơn | Danh thắng | Ngoài trời | 35 km / 56 phút | Cần xác minh |
| 68 | Làng nón Chuông | Phía nam | Làng nghề | Một phần | 29 km / 49 phút | Cần xác minh |
| 69 | Làng hương Quảng Phú Cầu | Phía nam | Làng nghề | Một phần | 38 km / 54 phút | Cần xác minh |
| 70 | Chùa Hương* | Phía nam | Danh thắng | Một phần | 68 km / 84 phút | Cần xác minh |

Không thấy nhà hàng, cà phê hay đồ ăn nhanh có tên trên OSM trong 3 km (đường chim bay) quanh 15 điểm: Đền Phù Đổng, Nhị Khê, Chùa Trăm Gian, Chùa Thầy, Chùa Tây Phương, Đường Lâm, Chùa Mía, Lăng Ngô Quyền, Làng Văn hóa các dân tộc, Ba Vì, Ao Vua, Đình Chu Quyến, Làng Chuông, Quảng Phú Cầu và Chùa Hương. Thực tế nhiều nơi có thể có quán mà bản đồ còn thiếu, nên cần kiểm tra trước khi nhắc người dùng.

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

- Xác minh giờ mở cửa của 50 điểm còn thiếu và đối chiếu lại 18 điểm lấy từ OSM. Giờ Bảo tàng Hồ Chí Minh trên OSM trông bất thường, cần kiểm tra trước.
- Đọc danh sách điểm du lịch được công nhận của Sở Du lịch khi trang hoạt động bình thường.
- Xác định quy định vùng phát thải thấp áp dụng từ năm 2027.
- Xác nhận các làng nghề và đình có đón khách hằng ngày.
- Đo xem sửa tham lam có đủ tốt ở nhóm điểm trung tâm hay không.

## 9. Câu hỏi xin ý kiến giảng viên

1. Nên chọn địa bàn nào trong ba phương án, hay so sánh hai địa bàn ở mức nhỏ?
2. Việc cân bằng sự cố bên ngoài và thay đổi tự phát có làm rõ hơn đóng góp của đề tài không, hay nên tập trung vào một nguyên nhân?
3. Quy mô 70 điểm du lịch và 120 ca thử đã phù hợp với khóa luận một người chưa?
4. Dữ liệu tự biên soạn có ghi nguồn và ngày kiểm tra có được chấp nhận không, hay cần nguồn chính thức cho mọi điểm?
