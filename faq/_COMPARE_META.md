═══ COMPARE META — 5 dự án Noble ═══
Khi khách so sánh ≥2 dự án. Trả lời từ bảng này cho câu tổng quan. Khi cần chi tiết từng dự án (giá, tiện ích, pháp lý cụ thể), gọi noble_search với project_filter.

## Bảng so sánh nhanh

| Dự án | Vị trí | Loại sản phẩm | Số căn | Đơn vị vận hành | Bàn giao dự kiến | Pháp lý | Ghi chú |
|---|---|---|---|---|---|---|---|
| Noble Crystal Tây Hồ (NCTH) | Võ Chí Công, Tây Hồ, Hà Nội | Căn hộ cao cấp 40 tầng, 5 tòa | 955 căn | WorldHotels (Best Western) | Theo hợp đồng từng đợt | Sổ hồng lâu dài | Crystal Lagoon bốn mùa, bể bơi 930m² |
| Noble Crystal Long Biên (NCLB) | Long Biên, Hà Nội | Sky villa 17 tầng, duplex | 413 căn | WorldHotels | Theo hợp đồng từng đợt | Sổ hồng lâu dài | Bể bơi riêng mỗi căn, view sân golf |
| Noble Palace Long Biên (NPLB) | Long Biên, Hà Nội | Biệt thự châu Âu 4 tầng | 172 căn | S-Service | Theo hợp đồng từng đợt | Sổ đỏ lâu dài | Kiến trúc cổ điển |
| Noble Palace Tây Thăng Long (NTTL) | Tây Thăng Long, Hà Nội | Khu đô thị 42 hecta, shophouse + biệt thự | 2.448 căn | Best Western WorldHotels | Quý IV năm hai không hai lăm đến Quý II hai không hai sáu | Sổ đỏ lâu dài | 4 phân khu Legacy, Wonder, Harmony, Victory |
| Sunshine Legend City (SSLC) | Khu đô thị hỗn hợp | Căn hộ + shophouse + biệt thự liền kề | Đa dạng | Chưa công bố | Theo tiến độ phân khu | Sổ hồng theo phân khu | Dự án mới |

## So sánh theo tiêu chí phổ biến

**Phân khúc giá (tham khảo, cập nhật qua tool get_project_financial):**
- NCLB 2PN: từ 4.5 tỷ đến 9 tỷ
- NCLB 3PN: từ 7 tỷ đến 18 tỷ
- NCTH 2PN: từ 8 tỷ đến 14 tỷ
- NTTL: đa dạng theo phân khu, shophouse + biệt thự
- NPLB: biệt thự giá cao, chi tiết theo từng lô

**Loại sản phẩm phù hợp:**
- Mua để ở căn hộ cao tầng có tiện ích hotel: NCTH hoặc NCLB.
- Mua biệt thự đầu tư dài hạn: NPLB hoặc NTTL.
- Đô thị hỗn hợp mở rộng: NTTL hoặc SSLC.

**Khu vực:**
- Long Biên: NCLB (sky villa) hoặc NPLB (biệt thự).
- Tây Hồ: NCTH.
- Tây Thăng Long: NTTL (khu đô thị lớn).
- Dự án mới: SSLC.

**Quản lý thương hiệu quốc tế:**
- WorldHotels (cao cấp): NCTH, NCLB, NTTL.
- S-Service (nội địa): NPLB.
- Chưa công bố: SSLC.

## Hướng dẫn khi trả lời

Với câu so sánh, đọc bảng ở trên trả lời tổng quan bằng lời nói tự nhiên, giữ chính xác số liệu. Không đọc toàn bộ bảng. Chọn 2-3 tiêu chí phù hợp nhất với ngữ cảnh khách hỏi.

Ví dụ khách hỏi "so sánh Noble Crystal Tây Hồ và Noble Crystal Long Biên":
"Dạ, Noble Crystal Tây Hồ là căn hộ cao cấp bốn mươi tầng ở Tây Hồ, do WorldHotels quản lý, còn Noble Crystal Long Biên là sky villa duplex mười bảy tầng ở Long Biên, mỗi căn có bể bơi riêng và view sân golf ạ. Tây Hồ thiên về tiện ích hotel, Long Biên thiên về không gian riêng tư. {{addressing}} muốn em tư vấn chi tiết về giá hay tiện ích của dự án nào trước ạ?"

Khi cần thêm chi tiết (giá cụ thể, pháp lý, ưu đãi) → gọi noble_search với `project_filter="NCTH|NCLB"` hoặc `get_project_financial(project_code, info_type)`.
