# Trạm 5 · Operating Dashboard

Cách làm: [docs/07](../docs/07-tram-5-cong-va-dashboard.md). **Chỉ tô màu sau khi đã commit `3-thresholds.md`**, bằng số tháng đầu ở [Khối 2](../docs/08-khoi-2-so-thang-dau.md) (bài D: số giả định, ghi rõ là giả định). Tô theo đúng ngưỡng đã commit, không sửa ngưỡng cho đèn xanh.

Màu viết HOA: `XANH`, `VÀNG`, `ĐỎ`, hoặc `XÁM` khi chưa tính được từ Khối 2 (chỉ số XÁM phải có trong mục "Chưa đo được"). Giữ nguyên chữ trước dấu `:` và tiêu đề cột để script đọc được. Cả trang phải vừa một trang.

- Sản phẩm: Keeply · app AI ghi biên bản họp cho cá nhân
- Loại: B2C
- Cập nhật: 14/12/2026
- ĐÈN BẬT TRƯỚC: L2 · Giữ chân tuần 4 · hiện 20% (đợt 3, proxy mọi người đăng ký) · ĐỎ

## Chỉ số

| Tầng | id | Chỉ số | Hiện | Xanh / Vàng / Đỏ | Nguồn | Báo trước cho | Màu |
|---|---|---|---|---|---|---|---|
| BÁO SỚM | L2 | Giữ chân tuần 4 của người trả tiền | W4: đợt 1 37% · đợt 2 34% · đợt 3 20% (proxy: Khối 2 tính trên mọi người đăng ký, chưa tách người trả tiền) | ≥ 94,4% / 91,6–94,4% / < 91,6% | TỰ TÍNH | G1 | ĐỎ |
| BÁO SỚM | L3 | Tỷ lệ người trả tiền dùng nặng | chưa có: Khối 2 không có chi phí AI theo người | ≤ 11,5% / 11,5–19,5% / > 19,5% | TỰ TÍNH | O3, G2 | XÁM |
| BÁO SỚM | L1 | Kích hoạt 7 ngày | 34% ghi xong biên bản ngày đầu (4.080 ÷ 12.000); chưa có số 7 ngày, chưa có mốc | chưa có mốc | TỰ ĐO | O1 | XÁM |
| VẬN HÀNH | O1 | Chuyển đổi miễn phí → trả tiền 30 ngày | 5,1% (≈ 612 ÷ 12.000, khớp 610 người trả tiền); chu kỳ đo thứ 1 của mốc | chưa có mốc | TỰ ĐO | G1 | XÁM |
| VẬN HÀNH | O2 | CAC mỗi người trả tiền | chưa có: Khối 2 không có chi quảng cáo của tháng | ≤ 422.000đ / 422.000–497.000đ / > 497.000đ | TỰ TÍNH | G1 | XÁM |
| VẬN HÀNH | O3 | Chi phí AI trung bình mỗi người trả tiền | chưa có số thực; Khối 1 giả định 28.000đ | ≤ 29.000đ / 29.000–39.000đ / > 39.000đ | TỰ TÍNH | G2 | XÁM |
| KẾT QUẢ | G1 | Rời bỏ tháng của người trả tiền | chưa có: mới có 610 người trả tiền cuối tháng, chưa có kỳ gia hạn | ≤ 5,6% / 5,6–8,4% / > 8,4% | TỰ TÍNH | — | XÁM |
| KẾT QUẢ | G2 | Biên lãi gộp trên người trả tiền | chưa có hoá đơn; ước tính Khối 1 = 71.000 ÷ 99.000 ≈ 71,7% | ≥ 70,7% / 60,6–70,7% / < 60,6% | TỰ TÍNH | — | XÁM |

Điểm mù lộ ra khi đọc Khối 2: O3 và G2 không đếm chi phí AI của người dùng miễn phí. Ước tính 9.000 × 2.500đ = 22,5 triệu/tháng, bằng ≈ 52% lãi gộp của 610 người trả tiền (610 × 71.000đ ≈ 43,3 triệu); lãi gộp toàn sản phẩm chỉ còn ≈ (60,39 − 17,08 − 22,5) ÷ 60,39 ≈ 34,5%. Không sửa ngưỡng đã commit; ghi vào "Chưa đo được" để thêm chỉ số ở chu kỳ sau.

## 5 luật (⏹ = luật ngừng)

1. ⏹ NẾU L2 < 91,6% TRONG 2 cohort tuần liên tiếp VÀ mỗi cohort ≥ 100 người trả tiền THÌ đóng băng ngân sách quảng cáo ở mức tuần trước, gọi 15 người bỏ dùng tuần 4 KHÔNG THÌ tăng quảng cáo để bù người mới hay tặng tháng miễn phí.
2. ⏹ NẾU L3 > 19,5% TRONG 2 tuần liên tiếp VÀ ≥ 200 người trả tiền THÌ dừng ghi không giới hạn ở gói 99.000đ (trần 15 giờ/tháng), tách gói Pro KHÔNG THÌ tăng giá cho mọi người hay lặng lẽ hạ mô hình cho tất cả.
3. ⏹ NẾU O2 > 497.000đ TRONG 2 tuần liên tiếp VÀ ≥ 50 người trả tiền mới/tuần THÌ cắt 30% ngân sách kênh CAC cao nhất, tắt nhóm quảng cáo CAC > 600.000đ KHÔNG THÌ tăng ngân sách "cho CAC giảm nhờ quy mô" hay giảm giá gói.
4. NẾU O3 > 39.000đ TRONG 2 tuần liên tiếp VÀ hoá đơn khớp log token ±5% THÌ chuyển họp > 60 phút sang mô hình rẻ hơn, chạy A/B 50 biên bản trước KHÔNG THÌ cắt gói miễn phí hay hạ chất lượng khi chưa có A/B.
5. ⏹ NẾU G1 > 8,4% TRONG 2 tháng liên tiếp VÀ ≥ 300 thuê bao đầu tháng THÌ dừng toàn bộ quảng cáo trả tiền tới khi L2 xanh 2 cohort KHÔNG THÌ chạy khuyến mãi giảm giá hay tăng quảng cáo cho số thuê bao trông vẫn tăng.

- GUARDRAIL: khi đẩy O3 xuống hoặc đặt trần giờ ghi, L2 không được giảm quá 2 điểm % và G1 không vượt 5,6%; khi đẩy O1 lên, cohort đó không được huỷ quá 5,6% trong tháng đầu; vượt thì thay đổi không tính là thắng.
- LUẬT CHẠY ĐẦU TIÊN: Luật 1, vì L2 dưới 91,6% ở 2 đợt liên tiếp (đợt 2 W4 34%, đợt 3 W4 20%) và mỗi đợt ước ≥ 100 người trả tiền (12.000 đăng ký × 5,1% ≈ 612/tháng ≈ 140/tuần). Số là proxy trên mọi người đăng ký nên khoảng cách tới 91,6% bị phóng đại; tín hiệu chắc chắn là xu hướng: W4 37% → 34% → 20% và đợt 3 (sau chiến dịch quảng cáo lớn) chưa đi ngang ở W6 (13%) trong khi đợt 1–2 đi ngang ở 35% / 32%. Các luật khác chưa đủ điều kiện vì chỉ số đều XÁM.

## Cổng 90 ngày

Mỗi cổng đúng **một** chỉ số gác cổng, một ngưỡng có số, bằng chứng phải tồn tại (một file, một báo cáo, một log), và quyết định nếu trượt: FIX, PIVOT hay KILL. Ngày 30 là cổng **học**, không đặt mục tiêu doanh thu. FIX chỉ được dùng một lần cho cùng một vấn đề.

| Cổng | Chỉ số | Ngưỡng | Bằng chứng | Nếu trượt |
|---|---|---|---|---|
| Ngày 30 (13/01/2027) | L2 · Giữ chân tuần 4 của người trả tiền (tách khỏi người miễn phí) | Có L2 tách người trả tiền cho ≥ 2 cohort, mỗi cohort ≥ 100 người, và L2 ≥ 91,6% | File xuất bảng cohort (sự kiện ghi âm ghép bảng thanh toán) + bảng tỷ lệ huỷ của người không dùng tuần 4 | FIX một lần: sửa onboarding để người trả tiền ghi được cuộc họp định kỳ (nhắc theo lịch), quảng cáo vẫn đóng băng |
| Ngày 60 (12/02/2027) | O3 · Chi phí AI trung bình mỗi người trả tiền | ≤ 29.000đ/tháng trong tháng 01/2027 | Hoá đơn nhà cung cấp mô hình tháng 01/2027 + log token theo user_id | FIX: bật trần 15 giờ/tháng và tách gói Pro (Luật 2), đổi mô hình cho họp dài (Luật 4) |
| Ngày 90 (14/03/2027) | G1 · Rời bỏ tháng của người trả tiền | ≤ 5,6% trong tháng 02/2027 | Báo cáo huỷ / không gia hạn từ cổng thanh toán và app store tháng 02/2027 | PIVOT: thôi bán gói đại trà, chỉ bán cho nhóm họp định kỳ hằng tuần (nhóm giữ đường đi ngang 32–35% ở đợt 1–2) |

- KILL CRITERIA: Nếu đến ngày 14/03/2027 G1 vẫn > 8,4% hai tháng liên tiếp (01 và 02/2027) và L2 người trả tiền vẫn < 91,6%, thì dừng hẳn quảng cáo trả tiền và đóng đăng ký gói 99.000đ cho người mới, chỉ phục vụ người đang trả tiền.

## Chưa đo được

| Chỉ số | Cần gì để đo | Khi nào có số |
|---|---|---|
| L2 · Giữ chân tuần 4 (chỉ người trả tiền) | Ghép sự kiện ghi âm với bảng thanh toán theo ngày trả tiền đầu; Khối 2 hiện chỉ có đợt mọi người đăng ký | 11/01/2027 (cohort trả tiền từ 14/12/2026 đủ 4 tuần) |
| L3 · Tỷ lệ người trả tiền dùng nặng | Cộng dồn log token 30 ngày theo user_id, lọc gói trả tiền | 28/12/2026 |
| L1 · Kích hoạt 7 ngày | Gắn sự kiện `summary_completed` kèm độ dài ghi âm; đo 2 cohort tuần để có mốc | 28/12/2026 |
| O1 · Chuyển đổi miễn phí → trả tiền | Có số tháng đầu 5,1%; cần chu kỳ thứ 2 để lấy mốc | 12/02/2027 |
| O2 · CAC mỗi người trả tiền | Xuất chi quảng cáo theo tuần từ tài khoản quảng cáo, gắn nguồn cho người trả tiền mới | 21/12/2026 |
| O3 · Chi phí AI trung bình mỗi người trả tiền | Tách hoá đơn nhà cung cấp mô hình theo gói (trả tiền / miễn phí) qua log token | 21/12/2026 |
| G1 · Rời bỏ tháng | Chờ kỳ gia hạn đầu tiên của 610 người trả tiền, xuất báo cáo huỷ từ cổng thanh toán | 14/01/2027 |
| G2 · Biên lãi gộp người trả tiền | Hoá đơn nhà cung cấp mô hình tháng 12/2026 + doanh thu thuê bao | 05/01/2027 |
| Chi phí AI người dùng miễn phí trên mỗi người trả tiền (điểm mù, chưa có trên bảng) | Log token gói miễn phí ÷ người trả tiền; ước tính hiện ≈ 22,5 triệu ÷ 610 ≈ 36.900đ/người trả tiền/tháng | 21/12/2026, thêm vào bảng ở chu kỳ sau |
